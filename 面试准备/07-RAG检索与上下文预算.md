# 07 · RAG：混合检索与上下文预算

> 讲"材料怎么进提示词"：**检索质量**（找到对的块）与**预算**（带得下的块）。

---

## 一、口播版（50 秒）

> 材料检索是混合检索：词法走 PostgreSQL 的 **pg_search BM25**（中文 jieba 分词，索引是 generated column），向量走 **pgvector HNSW**（bge-small-zh-v1.5，512 维）。
>
> 融合不是 RRF，是**凸组合**：词法先取 200 个候选 → 用**全语料**的 N/avgdl/df 做 Robertson BM25 重排 → 取前 50 → 和向量 KNN 按 α=0.4 融合，词法分先做 pivot 归一化。RRF 我实测过，在这个语料上倒退，所以弃用了。
>
> 融合出来的不是"前 K 条直接塞进去"，而是进**证据池**，每个编排步骤按需投影：手勾材料有 60% 预算上限、每份材料最多 2 个槽，剩下的按 2-gram 相关度填满 4000 字预算。**编号只发给真正进提示词的块**。

---

## 二、为什么混合检索

| 方案 | 问题 |
|---|---|
| 纯向量 | 中文专有名词、编号、字段名不可靠；"订单导出"短 query 容易语义漂移 |
| 纯 BM25 | 改述（"下单后能不能退" vs "退款流程"）召不回 |
| **混合**（选了） | 词法保精确、向量保语义 |

**实测**：冻结语料词面 r5 **0.889**、改述 r5 **0.929**；跨块证据完整率 6/15。

---

## 三、词法路：pg_search + Robertson 重排

### 1. 索引

- `material_chunks.search_text`：`index_text`（标题 + 章节链 + 正文原样）；
- `search_tokens`：**generated column**，`pmstudio_tokens(search_text)`（pg_search 的 jieba 分词）；
- BM25 索引：`USING bm25 (chunk_id, search_text)`；
- 查询：`search_text ||| tokens::text[]` 取候选，`pdb.score` 排序。

### 2. 为什么应用层重排

要可复现、可调、可评测：

```
1. pg_search 取 200 个候选（_FTS_CANDIDATE_LIMIT）
2. 用全 project/owner 语料算 N / avgdl / df
3. 对候选逐块算 BM25：k1=1.2, b=0.75
4. idf 只在 df >= N-1（高频词/小语料）钳到 0+1e-9，其余保留 Robertson raw（可为负）
5. 分数整体平移为正（最小 1e-6）
6. 取前 50 进融合（_FTS_CANDIDATES）
```

> **`df >= N-1` 的钳制**：2026-10-28 曾把所有负 IDF 一律钳 0，常见词区分度被压平，融合更依赖向量幅度，改述 top1/MRR 退化（R15）。现在只钳"出现在所有块里"的词，其余按原式降权——这是 Robertson 的小语料钳制，**不是换成 Lucene 的 BM25**（IDF 公式不同）。

### 3. 子串兜底

`ILIKE` 兜底（用户搜精确短语时，分词可能把它切碎）。

---

## 四、向量路：bge-small-zh + HNSW

- 模型 `BAAI/bge-small-zh-v1.5`，512 维，MIT，~90MB；
- `fastembed`（ONNX，无 torch），**懒加载**；
- 索引：`vector(512)` + HNSW（`vector_cosine_ops`）；
- 口径 `EMBED_PROFILE = "BAAI/bge-small-zh-v1.5/natural"`（标题+章节链+正文原样不分词；分词串会把自然语言退化成词袋，实测改述 recall@5 85%→95%）；
- **写入不在任何写事务里**：ONNX 推理 ~20ms/块，持锁是基线写操作的百倍，`write()` 自己开一小段事务。

**两个工程细节**：

1. **token 上限自己留闸**：bge 超 512 直接截断，fastembed 的截断是**静默的**（实测尾部加独特标记词，向量余弦 1.000000）。`fit_to_window` 先截到 480（512−32 余量）。
2. **profile 变更清空重建**：新旧口径向量混在一张表里，检索不可复现。advisory lock + `reembed_missing()` 按批补算。

---

## 五、融合：凸组合，不是 RRF

```python
score = α * vec_score + (1-α) * (lexical / (lexical + pivot))
α = 0.4
```

- 词法分先 pivot 归一化（BM25 无界，余弦在 [-1,1]）；
- 每份材料最多 **2 个槽**（`_MATERIAL_SLOTS`）——保证多样性；
- **RRF 试过，倒退，弃用**：`_reciprocal_rank_fusion` 还在（留作对照与复算），生产走 `_fuse_by_score`。

> 追问"RRF 为什么倒退？"——它只看排名不看分数差。这份语料词法头部差距大（第一名 BM25 可能是第二名 3 倍），RRF 压成 1/rank 后信息丢了；凸组合保留幅度。当然这是**在这份冻结语料上量的**。

---

## 六、检索三个阶段

| stage | 什么时候 | query 怎么来 |
|---|---|---|
| `SEED` | 开轮 | **用户原话** |
| `SEAT` | 每趟席位轮前 | 待跑席位职责 + 本轮主张 + 阻塞题 + 就绪度缺口 |
| `INTEGRATE` | 整合前 | 就绪度缺口（blocker 优先）+ 轮内未决队列 + 互斥对子 + **未被本趟意见引用**的主张 |

`build_stage_query` 是**纯函数**，去重保序、截 300 字——它只是检索输入，不该变成第二份上下文。

**每阶段独立配额**（SEAT 3 次、INTEGRATE 3 次），不共用一本账——共用一个 3 会把最后一次整合饿死。

---

## 七、投影：不是"前 K 条"，是"按预算选块"

`context_pool.py::select_projection`（纯函数）。顺序：

1. **手动带进的块**：先装，装不下留痕；
2. **每份手勾材料至少一块**（地板）——否则第一份长文吃满 cap，第二份永远进不来；
3. **手勾材料**按 query 相关度；
4. **本步检索命中**；
5. **池里其余**按 2-gram 相关度填满。

**60% 规则**：手勾来源合计最多占可用预算 60%——**但只在池里存在能装进余量的自动候选时生效**；没有自动候选时手勾可用满。

**为什么**：实测长文场景手勾吃满 4000 字、自动段 0——用户手勾 13 篇，等于把 RAG 关掉。

**预算**：

| 内容 | 预算 | 依据 |
|---|---|---|
| 材料块 | 4000 字 | integration 提示词已 ~20k 字符、最慢 201s |
| 联网结果 | 2000 字 | Tavily 单条 ≈1.1k 字符 |
| 研究来源卡 | 派生 = 5×(800+编号行)+分隔符 ≈ 4048 | 上限一改自动跟着走 |

---

## 八、编号与投影强绑定

> **编号只发给真正选中进提示词的块。**

`RoundContextPreparer.prepare`：

1. 检索（事务外）；
2. 一个 UoW：`get_for_update` 重读 → 池 = trace 命中 ∪ 已投影 ∪ 手动带料 ∪ 手勾材料 → 投影 → **只给选中的块发号** → 写 `RetrievalTrace` + `Round.materials`；
3. 渲染文本（每块前 `[E12] 第 3 页`）。

**为什么**：账本不会因"传了一份 500 页 PDF"膨胀；`known_eids` 与"看得见的编号"天然一致；用户点编号能跳到"它当时看到的那一块"。

**幂等**：同一 `(stage, pass_index)` 重入不重查、不重发号。

---

## 九、两条隔离

1. **联网材料（web_search）不进材料池**：一条一个号、走 `WEB_BUDGET`；
2. **研究来源（web_research）不入 RAG 池**：检索四路（词法/向量/子串/语料统计）全部排除 `origin='web_research'`——已有编号与来源卡，再被召回就是同一内容两个入口。但**人用的全局搜索可见**（`include_research_sources=True`）。

---

## 十、评测

`scripts/retrieval_quality_bench.py` + `tests/fixtures/retrieval/`：

- 冻结语料（646 块 / 400 宽），指标 r5、top1、MRR、跨块完整率；
- 三组 query：词面 / 改述 / 跨块；300 宽只作对照。

**当前（M2，400/16000）**：

| 指标 | 词面 | 改述 |
|---|---|---|
| r5 | **.889** | **.929** |
| top1 | .422 | .357 |
| MRR | .584 | .556 |
| 跨块完整率 | 6/15 | — |

**held-out synthetic（20 条）**：top1 .850 / r5 1.000 / MRR .910。

> 追问"词面 MRR 为什么低于旧基线？"——旧 .689、现在 .584，**如实记的退步**：重排把一些"词面完全命中但不是最佳答案"的块排后了。跨块从 7 降到 6、假阳性 8/8 也都记在文档里。检索评测最怕只报好消息。

---

## 十一、代码位置

| 主题 | 文件 |
|---|---|
| 材料仓储 + 检索 | `infrastructure/postgres/materials.py` |
| BM25 重排 | 同文件 `_robertson_scores` |
| 融合 | 同文件 `_fuse_by_score` / `FUSION_ALPHA` |
| 向量 | `postgres/embedding.py` / `vector_index.py` |
| 分词 | `postgres/tokenize.py` |
| 池与投影 | `application/context_pool.py` |
| 每步准备 | `application/round_context.py` |
| 预算/渲染 | `application/context.py` |
| 评测 | `backend/scripts/retrieval_quality_bench.py` |

---

## 十二、可能的追问

**Q：为什么不用 Milvus / ES？**
A：单机单库，PG 一个实例给 BM25 与向量，省运维；pg_search 是 ParadeDB 官方镜像，BM25 是真 BM25 不是 ts_rank。单项目几千块远没到专用引擎。

**Q：chunk 怎么切？**
A：解析器按段落/页切，~400 字（bench 300 只作对照）。块 id 在盖章时改写（`local-text#c00` → `m-xxxx#c00`），只此一处。

**Q：为什么每材料最多 2 槽？**
A：多样性。不限制的话一份 200 页规范占满所有槽，其它材料一条进不来。

**Q：手勾为什么限 60%？**
A：实测 13 篇手勾吃满 4000 字、自动段 0，等于把 RAG 关了。60% 保证至少 40% 给检索，同时保留"没有自动候选时可用满"的出口。

**Q：检索失败会怎样？**
A：检索是增强项——捕获异常写 `RetrievalTrace.error`，`ok=False`，整轮照跑。但"没查"与"查了零命中"要分开：没接线/到上限返回 `attempted=False`，不写 trace。
