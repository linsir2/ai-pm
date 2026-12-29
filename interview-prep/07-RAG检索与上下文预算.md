# 07 · RAG：混合检索与上下文预算

> 这一篇讲"材料怎么进提示词"。两条线：**检索质量**（找到对的块）与**预算**（带得下的块）。

---

## 一、口播版（50 秒）

> 材料检索是混合检索：词法走 PostgreSQL 的 **pg_search BM25**（中文用 jieba 分词，索引是 generated column），向量走 **pgvector HNSW**（bge-small-zh-v1.5，512 维）。
>
> 融合不是 RRF，是**凸组合**：词法先取 200 个候选 → 用**全语料**的 N/avgdl/df 做 Robertson BM25 重排 → 取前 50 → 和向量 KNN 按 α=0.4 融合，词法分先做 pivot 归一化。RRF 我实测过，在这个语料上倒退，所以弃用了。
>
> 融合出来的不是"前 K 条直接塞进去"，而是进**证据池**，每个编排步骤按需投影：手勾材料有 60% 预算上限、每份材料最多 2 个槽，剩下的按 2-gram 相关度填满 4000 字预算。**编号只发给真正进提示词的块**。

---

## 二、为什么是混合检索（而不是纯向量）

| 方案 | 问题 |
|---|---|
| 纯向量 | 中文专有名词、编号、字段名不可靠；"订单导出"这种短 query 容易被语义漂移 |
| 纯 BM25 | 改述（"下单后能不能退" vs "退款流程"）召不回 |
| **混合**（选了） | 词法保精确、向量保语义；融合后取长补短 |

**实测依据**：冻结语料上，词面 r5 **0.889**、改述 r5 **0.929**；跨块证据完整率 6/15。

---

## 三、词法路：pg_search + Robertson 重排

### 1. 索引

- `material_chunks.search_text`：`index_text`（标题 + 章节链 + 正文原样）；
- `search_tokens`：**generated column**，`pmstudio_tokens(search_text)`（pg_search 的 jieba 分词）；
- BM25 索引：`USING bm25 (chunk_id, search_text)`；
- 查询：`search_text ||| tokens::text[]` 取候选，`pdb.score` 排序。

### 2. 为什么还要在应用层重排

pg_search 的 `pdb.score` 够用但不可控；我们要的是**可复现的 Robertson BM25**：

```
1. pg_search 取 200 个候选（_FTS_CANDIDATE_LIMIT）
2. 用全 project/owner 语料算 N / avgdl / df
3. 对候选逐块算 BM25：k1=1.2, b=0.75
4. idf 只在 df >= N-1（高频词/小语料）钳到 0+1e-9，其余保留 Robertson raw（可为负）
5. 分数整体平移为正（最小 1e-6）
6. 取前 50 进融合（_FTS_CANDIDATES）
```

> **那个 `df >= N-1` 的钳制值得讲**：2026-10-28 曾经把所有负 IDF 一律钳 0，结果常见词的区分度也被压平，融合更依赖向量幅度，改述 top1/MRR 退化（R15）。现在只钳"出现在所有块里"的词，其余按原式降权——这是 Robertson 的小语料钳制，**不是换成 Lucene 的 BM25**（IDF 公式不同）。

### 3. 子串兜底

`ILIKE` 兜底（用户搜一个精确短语时，分词可能把它切碎）。

---

## 四、向量路：bge-small-zh + HNSW

- 模型：`BAAI/bge-small-zh-v1.5`，512 维，MIT，~90MB；
- 运行时：`fastembed`（ONNX，无 torch），**懒加载**——不碰检索的进程永远不下载模型；
- 索引：`vector(512)` 列 + HNSW（`vector_cosine_ops`）；
- 口径：`EMBED_PROFILE = "BAAI/bge-small-zh-v1.5/natural"`（标题+章节链+正文**原样不分词**；分词串会把自然语言退化成词袋，实测改述 recall@5 85%→95%）；
- **写入不在任何写事务里**：ONNX 推理 ~20ms/块，持锁是基线写操作的百倍，`write()` 自己开一小段事务。

**两个工程细节**：

1. **token 上限要自己留闸**：bge 官方明说超 512 直接截断，fastembed 的截断是**静默的**（实测尾部加独特标记词，向量余弦 1.000000）。所以 `fit_to_window` 在自家层先截到 480（512−32 余量）。
2. **profile 变更要清空重建**：新旧口径的向量混在一张表里，检索结果不可复现。用 advisory lock + `reembed_missing()` 按批补算。

---

## 五、融合：凸组合，不是 RRF

```python
score = α * vec_score + (1-α) * (lexical / (lexical + pivot))
α = 0.4
```

- 词法分先 pivot 归一化（因为 BM25 分是无界的，向量余弦在 [-1,1]）；
- 每份材料在融合结果里最多 **2 个槽**（`_MATERIAL_SLOTS`）——保证多样性，不让一份长文档霸榜；
- **RRF 试过，倒退，弃用**：`_reciprocal_rank_fusion` 函数还在（留作对照与复算），但生产走 `_fuse_by_score`。

> 面试官问"为什么 RRF 会倒退？"
> 答：RRF 只看排名不看分数差。这个语料里词法分的"头部差距"很大（第一名 BM25 可能是第二名的 3 倍），RRF 把它压成 1/rank 后信息丢了；凸组合保留了分数幅度。当然这是**在这份冻结语料上量的**，换个语料可能要重标 α。

---

## 六、检索的三个阶段（stage）

| stage | 什么时候 | query 怎么来 |
|---|---|---|
| `SEED` | 开轮（StartRound） | **用户原话** |
| `SEAT` | 每趟席位轮前 | 待跑席位的职责 + 本轮主张 + 阻塞题 + 就绪度缺口 |
| `INTEGRATE` | 整合前 | 就绪度缺口（blocker 优先）+ 轮内未决队列 + 互斥对子 + **未被本趟意见引用**的主张 |

`build_stage_query` 是**纯函数**，去重保序、截 300 字——它只是检索的输入，不该变成第二份上下文。

**每阶段有独立检索配额**（SEAT 3 次、INTEGRATE 3 次），不共用一本账——共用一个 3 会把最后一次整合饿死。

---

## 七、投影：不是"前 K 条"，是"按预算选块"

`application/context_pool.py::select_projection`（纯函数）。选块顺序：

1. **手动带进的块**（用户点"带进本轮"）：先装，装不下留痕；
2. **每份手勾材料至少一块**（地板）——没有这一步，第一份长文会吃满 cap，第二份永远进不来；
3. **手勾材料**按与 query 的相关度取；
4. **本步检索命中**（按检索分数）；
5. **池里其余**按 2-gram 相关度填满。

**60% 规则**：手勾来源（手勾材料 + 手动带料）合计最多占可用预算的 60%——**但只在池里存在能装进余量的自动候选时生效**；没有自动候选时手勾可以用满（不人为留一段空预算）。

**为什么需要 60%**：实测过长文场景里手勾吃满 4000 字、自动段为 0——用户手勾了 13 篇，等于把 RAG 关掉了。

**预算**：

| 内容 | 预算 | 依据 |
|---|---|---|
| 材料块 | 4000 字 | integration 提示词已 ~20k 字符、实测最慢 201s，再加风险大 |
| 联网结果 | 2000 字 | Tavily 单条 ≈1.1k 字符，还要再截 |
| 研究来源卡 | 派生 = 5×(800+编号行)+分隔符 ≈ 4048 | 上限一改自动跟着走，不另立旋钮 |

---

## 八、编号与投影的强绑定

> **编号只发给真正选中进提示词的块。**

`RoundContextPreparer.prepare`：

1. 检索（事务外）；
2. 一个 UoW：`get_for_update` 重读 → 池 = 所有 trace 命中 ∪ 已投影 ∪ 手动带料 ∪ 手勾材料的全部块 → `select_projection` → **只给选中的块 `ledger.record`** → 写 `RetrievalTrace` + `Round.materials`；
3. 渲染成文本（每块前一行 `[E12] 第 3 页`）。

**为什么**：

- 账本不会因为"传了一份 500 页 PDF"膨胀；
- `known_eids` 与"看得见的编号"天然一致（不变量：模型看不见的编号，校验就不该放行）；
- 用户点 E 编号能跳到"它当时看到的那一块"，而不是整份文件。

**幂等**：同一 `(stage, pass_index)` 重入不重查、不重发号——恢复/重试/另一个 worker 先完成，都复用同一份 trace。

---

## 九、两条隔离（研究来源与联网材料）

1. **联网材料（web_search）不进材料池**：它一条一个号、走 `WEB_BUDGET`，混进材料投影会破"编号==进提示词的块"；
2. **研究来源（web_research）不入 RAG 池**：检索四路（词法/向量/子串/语料统计）全部排除 `origin='web_research'`——它们已经有编号与来源卡，能挂到轮次，再被自动召回就是同一份内容两个入口。但**人用的全局搜索可见**（`include_research_sources=True`），因为用户在材料库里看得见它。

---

## 十、评测：怎么证明检索没退化

`backend/scripts/retrieval_quality_bench.py` + `tests/fixtures/retrieval/`：

- 冻结语料（646 块 / 400 宽）；
- 指标：r5（前 5 命中率）、top1、MRR、跨块证据完整率；
- 三组：词面 query / 改述 query / 跨块 query；
- 300 宽只作对照。

**当前数字（M2，400/16000）**：

| 指标 | 词面 | 改述 |
|---|---|---|
| r5 | **.889** | **.929** |
| top1 | .422 | .357 |
| MRR | .584 | .556 |
| 跨块完整率 | 6/15 | — |

**held-out synthetic（20 条）**：top1 .850 / r5 1.000 / MRR .910。

> 面试官问"为什么词面 MRR 反而低于旧基线？"
> 答：旧基线 .689、现在 .584——这是**如实记的退步**。原因是重排把一些"词面完全命中但不是最佳答案"的块排后面了。跨块从 7 降到 6、假阳性 8/8 也都记在设计文档里。检索评测最怕只报好消息。

---

## 十一、代码位置

| 主题 | 文件 |
|---|---|
| 材料仓储 + 检索 | `infrastructure/postgres/materials.py` |
| BM25 重排 | 同文件 `_robertson_scores` |
| 融合 | 同文件 `_fuse_by_score` / `FUSION_ALPHA` |
| 向量 | `infrastructure/postgres/embedding.py` / `vector_index.py` |
| 分词 | `infrastructure/postgres/tokenize.py` |
| 池与投影 | `application/context_pool.py` |
| 每步准备 | `application/round_context.py` |
| 预算/渲染 | `application/context.py` |
| 评测 | `backend/scripts/retrieval_quality_bench.py` |

---

## 十二、可能的追问

**Q：为什么不用 Milvus / Elasticsearch？**
A：单机单库，PG 一个实例同时给 BM25 与向量，省一套运维；pg_search 是 ParadeDB 官方镜像，BM25 是真正的 BM25 不是 ts_rank。数据量（单项目几千块）远没到需要专用检索引擎。

**Q：chunk 怎么切的？**
A：解析器按段落/页切，控制在 ~400 字（bench 里 300 只作对照）。块 id 在盖章时改写（`local-text#c00` → `m-xxxx#c00`），只此一处。

**Q：为什么每个材料最多 2 个槽？**
A：多样性。不限制的话一份 200 页的规范会占满所有槽，其它材料一条都进不来。

**Q：手勾材料为什么要 60% 上限？用户明明想让它优先。**
A：实测反例：13 篇手勾吃满 4000 字，自动段 0，等于用户把 RAG 关了。60% 保证"至少留 40% 给检索"，同时保留"没有自动候选时手勾可用满"的出口。

**Q：检索失败（连不上/模型没下载）会怎样？**
A：检索是增强项——`_retrieve` 捕获异常，把错误写进 `RetrievalTrace.error`，`ok=False`，整轮照跑。**但"没查"与"查了零命中"要分开**：没接线/到上限返回 `attempted=False`，不写 trace。
