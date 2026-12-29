# PM Studio 面试速查（单文件版）

> 本环境每轮会重置工作区（未提交/已提交文件都会丢），所以内容以对话内为准；此文件仅供本轮内临时查看。

## 一、一句话 & 60 秒口播

**一句话**：给产品经理用的多 Agent 受控文档工作台——AI 只出草案，人确认才写入，每条内容可追溯，版本可 diff/回滚。

**60 秒**：
> 这个项目叫 PM Studio，面向产品经理。它解决两件事：想法是散的、写成结构化 PRD 成本高；直接让 AI 写又没人敢信——哪句是用户说的、哪句是 AI 编的分不清。
> 所以我做了三块：
> ① 多 Agent 编排：输入被分析者切成带标签和去处的主张，再从 10 个领域席位里提名 2–6 个并行出意见，整合者组装成问卷或草案。LangGraph 只做路由，state 只放 round_id，真相源是 Round 聚合。
> ② 受控写入：AI 永远不直接写文档，只出待写入清单；用户逐条勾选后由唯一写入路径落笔；每条内容带全局递增的 E 编号，确认时校验 refs→derived_from 能回溯到用户输入/问卷答案，回溯不到就降级成"它提议的"、默认不勾。
> ③ 自研 harness 控制平面：统一信封、三档归一化、七类失败分类（绑定 litellm 异常）、熔断+隔离舱+重试预算+抖动退避，所有失败留痕不静默降级。
> 工程：FastAPI + PG18（pg_search BM25 + pgvector）+ Redis + Docker/Caddy；18 个架构守卫、11 条真模型 eval + 12 条结构断言；检索词面 r5 .889 / 改述 .929。

## 二、数字速查

| 项 | 值 |
|---|---|
| Agent | 11 个声明式（definitions.py::ALL_AGENTS） |
| 席位 | 10 个 TOML（状态机/业务规则/集成/权限/技术方案/通知/前端交互/数据规模/导入导出/合规） |
| 席位轮上限 | 3 轮（MAX_SEAT_ROUNDS） |
| 每轮意见 | ≤12 条 |
| 每批问卷 | ≤5 题 |
| 主张上限 | 20 条 |
| 单 Agent 尝试 | 2 次（最后一次 lenient） |
| 网关重试 | 3 次，退避 1s/3s ±50% 抖动 |
| 单次模型超时 | 150s（真跑 p99 131s / max 143s） |
| Agentic | ≤6 轮 / 单轮 ≤5 / 全程 ≤12 |
| MCP 调用超时 | 30s |
| 材料/联网预算 | 4000 / 2000 字；研究来源卡派生 ~4048 |
| 检索 | pg_search 200 候选 → 全语料 Robertson BM25 → 50 → 与向量 α=0.4 凸组合；每材料 2 槽 |
| 检索验收 | 词面 r5 .889、改述 .929、跨块 6/15；词面 MRR .584（旧基线 .689，如实记退步） |
| 真模型闭环 | 两轮 14 次调用 0 失败 121.5s |
| 守卫 | 18 个测试文件（含守卫自测） |
| eval | 11 用例 + 12 断言（简历写 10 是笔误） |
| 记忆 | 60 条上限、每条 ≤2 行 |
| 裁剪 | 一行一条 −48%（22,259 字）；指针式 −78%（8038→1836 字） |
| lease | TTL 90s、心跳 30s |
| worker | PMSTUDIO_WORKERS 默认 1，负载门按 4 验过 |
| 登录限流 | 失败锁 (ip,user) 5 次→15 分钟；IP 20 次/60s；用户名同窗 |
| argon2 | 信号量 4 并发 + 线程池 |

## 三、四条不变式

1. **AI 不写文档**：只出 `Draft.proposals`；`ProposalCommitter` 唯一持有 `DocumentWriter`；`test_write_path.py` 白名单为空；手改/回滚也走同一 writer。
2. **统一入口**：进文档都走切分→定性（七类标签 fact/need/goal/constraint/preference/guess/decision）→人确认；没走的只能进开放问题。
3. **先有编号再有内容**：主张落账本发 E 号；`Proposal` 空 refs 抛 `ProposalWithoutRefs`。
4. **可追溯**：refs→derived_from 传递闭包必须落到 `TERMINAL_KINDS`（user_input / card_answer / manual）；到不了降级成 proposed（默认不勾）；确认时 `UntraceableContent` 整批拒绝。

## 四、架构（六层 + 守卫）

```
api → application → domain；infrastructure 实现端口；harness 最内层控制平面；bootstrap 唯一组装点
```

依赖白名单：harness 只许自己；domain 只许自己（连 json/sqlite3 都不行）；application 可 imp domain/harness；infrastructure/api 可 imp application/domain/harness；bootstrap 全部。

守卫（18）：domain_imports、harness_imports、layers、write_path、no_await_in_uow、graph_state、no_fakes_in_production、no_sqlite、owner_columns、exact_write_lock_order、route_identity、section_tables、container_assets、resource_paths、doc_directory_map、readme_links、parse_entry_points、guard_coverage（守卫自己有效）。

为什么 DDD：domain 纯函数可离线测；不确定性隔离在 harness/infrastructure；写路径可守卫。

## 五、编排（LangGraph + Round 聚合 + lease）

- 图只路由：`RoundState` 只有 command/round_id/view 三键；**不挂 checkpointer**（否则两个真相源）；`COMMAND_ROUTES` 13 命令；`RESUME_ROUTES` 按 step 续跑。
- 状态推进靠 `Round.step`（8 值）+ `LEGAL_ADVANCES` + `advance()`；`waiting_on` 等人在看时不许推进。
- 并发：进程内 `_running_rounds` + PG 行级 lease（TTL 90s/心跳 30s）；失租 cancel 在途调用 → 409 RoundLeaseLost；取消只停调用不写状态。
- **事务铁律：模型调用一律在事务外**（守卫扫 `with self._uow:` 里 await）；事务外读、写锁内 `get_for_update` 重读；幂等靠 `RetrievalTrace(stage, pass_index)`。
- 失败三档：网关类 → 网关重试 3 次仍败整轮 failed 可 retry（只补 pending_seats）；内容类 → 重装一次（validation_error），第二次能降级就降级；部分席位失败 → 记名跳过继续。
- 三个 Runner：RoundRunner（图）、ExplorationRunner（顺序调用无路由）、DiscussionRunner（同线程串行不排队）。共性：先占位再 await、任务登记、取消不写状态。
- 轮内动作（sim_inquiry/sim_review/attach_materials/decide_web_request/recover_web_request）不碰 step，跑完 END，界面读回投影。
- `dig`：清未确认草案、问卷闸门与席位轮额度各 +1、回 seats_running；**席位不重跑**（pending 已空），只花一次整合调用把轮内队列的题端出来。

主闭环：start→analyze→opening→seat_round→integrate→(answers→seat_round→integrate)*→commit。
答案回来后**重跑缩编席位轮**，不是消费选项。

## 六、Agent 体系（重点）

11 个 Agent：analyzer、seat_reviewer、integrator、inquirer、discusser_say、discusser_cards、discusser_synthesis、memory_curator、sim_inquiry、sim_review、researcher。

- 声明式：`AgentDefinition(agent_id,purpose,kind,prompt,packet,slots)`；基类只做 `_call()`（→call_structured）和 `_make_packet_id()`（`pkt-{run}-{kind}-{produced_by}-{slot}`）。
- **统一信封**：packet_id/run_id/kind/produced_by/basis/payload/packet/overflow/discarded；业务只认 packet；刻意没有 confidence/raw/usage/model（与 model_calls 留样同源）。
- 提示词：静态槽（schema/labels/sections/limits）连续排最前（前缀缓存）；validation_error 最后；守卫 `test_prompt_slot_order.py`。瘦 schema 剥 pydantic 机造 title/模型级 description，**字段级 description 不删**。紧凑 JSON separators=(",",":")。
- **三档归一化**：strict（抛错）/ trimmed（只有全是 too_long 才截断，报 Overflow）/ lenient（截断+摘非对象，报 Discarded）。共同口径：null→[]、str→[str]、有默认值收 null→默认值；黑名单 op/entry_id/form 不兜底。补壳：整包数组按容器签名归位。每条丢的都上报。
- **重试在用例层**：call_structured 只做一次；`repair_note` 不回喂错误原串；最后一次 lenient 摘掉不存在的编号 + basis_note + SalvagedRef 留痕。
- **七类失败分类**（failure.classify，全仓唯一判据）：TRANSIENT/TIMEOUT 可重试；QUOTA/CANCEL/POLICY/VALIDATION/UNKNOWN 不重试。先 isinstance litellm 异常类型，认不出才消息兜底。顺序：配额→超时→策略→校验→抖动。
- **韧性**：熔断（只计依赖失败 TRANSIENT/TIMEOUT/QUOTA，pybreaker 累计失败语义非滑动窗口，minimum_samples=5，恢复 30s）、隔离舱（capacity=4，queue_wait 5s）、重试预算（ratio 0.25，burst 2）、抖动退避 ±50%。
- **网关**：json_schema→json_object 降级（稳定拒收时，不退避不占次数）；tools 与 response_format 互斥；num_retries=0；每次尝试都留样（含失败、空回包、非 JSON + finish_reason）。
- **agentic**：run_tool_loop ≤6 轮/单轮 ≤5/全程 ≤12；先回灌 assistant 轮；超限不执行但照实回灌；工具失败回灌"工具 X 失败：原因"不判死整轮；ToolInvoker 是 Protocol，MCP SDK 只在 infrastructure。
- 空意见必须给理由（既没意见也没 basis → PacketParseError）；有意见没 basis 标注后继续；没依据 → 按 proposed。
- **known_eids = 提示词里看得见的 ∩ 账本**（真跑 955 引用里 9 个纯幻觉被拦）。
- 引用解析：E08/e8/全角归一；q3→答案 E 号；seat.x:O1 / r-…#08 判死；写错给数字差 ≤1 候选。
- 席位只出 question/judgment；不决定写哪；不能新增 feature 子树（出题问用户）。
- 席位并行 fan-out：`asyncio.gather(..., return_exceptions=True)`；每席位一个事务（attest + 留痕 + save）；汇合点 `EvidenceAssigner.assign_opinions` 统一发号（幂等：round+pass 精确匹配，防跨轮串号）。

## 七、归因

八类出处：user_input / card_answer / manual（终点）；agent_derived（要 rationale + derived_from）/ agent_proposed / system_default / external / simulated（**不是终点**）。

账本规则：E 号只增不复用；revise 发新号+supersedes（旧号只许修订一次）；引用必须已存在且不自引用；**材料门**（user_input 的 derived_from 只能引 external/simulated）。

发号点：assign_claims、assign_opinions（只有判断进账本）、RoundContextPreparer.prepare（只给选中进提示词的块）、SubmitAnswers、跳过的题 system_default、WebResearch、StartWebResearch、assign_sim_review（按需）、EditEntry、IntegrateRound。

可追溯：装配时按账本算来源（不可追溯→proposed）；确认时逐条验链（USER/DERIVED）；卡片三组：你说的 / 它替你判断的 / 它提议的（默认不勾）。
归因补交代：unaccounted → 小调用点名问 → 并回原报文不重写整包 → 最多 2 次、点名后没见少就停 → 失败不判死。

## 八、受控写入与版本

- 确认端点只传 proposal_id，内容以 Round 为准。
- `ProposalCommitter.commit` 一个 UoW：前置条件 → 按 id 取提案 → 文档行锁 → `assert_write_preconditions` 三段码（baseline_missing / proposal_stale / batch_conflict）→ 合并重复 remove → 逐条验可追溯 → ScopeGuard 提示不拦 → `copy(document)` 试写 → 候选树全量校验 → 查新增重复 → save → 记忆同事务 → round.confirm。
- 候选树防"写得进去读不出来"（真跑回滚墓碑重叠 DuplicateBlockId）。
- 重复 remove 事故（P30 F28）：第二条 remove 时条目没了→整批 422 45 条没写；merge_duplicate_removes 只合 remove，写入端保底再合。
- 版本只增：Version(version_no+1, trigger=CONFIRM/MANUAL/ROLLBACK, summary, changed_block_ids, snapshot)；回滚产生新版本并重算墓碑；diff 纯函数按 entry_id。
- 手改走同一 writer，trigger=MANUAL，盖手改章；后续 AI replace/remove 被 BlockManuallyEdited 拦（除非 allow_manual_override，模拟评测减提案用）。
- ScopeGuard 只提示不拦；硬约束在领域层（不得离开 13 章、不得新增未授权功能、不得写不存在条目）。
- 就绪度：只有结构缺失是 blocker，语义条款 warn。

## 九、RAG

- 词法：pg_search BM25 + jieba（search_tokens generated）；200 候选 → 全语料 Robertson BM25（k1=1.2 b=.75；df>=N-1 才钳 0，其余保留负 IDF）→ 前 50。
- 向量：bge-small-zh-v1.5 / 512 维 / fastembed ONNX 懒加载 / HNSW cosine；profile=模型/natural；token 上限自己截 480（fastembed 静默截断）。
- 融合：α=0.4 凸组合（词法 pivot 归一化）；每材料 2 槽；RRF 实测倒退弃用（函数留作对照）。
- 三阶段：SEED（用户原话）/ SEAT / INTEGRATE；`build_stage_query` 纯函数 ≤300 字；每阶段独立配额 3 次。
- 投影：手动带料 → 每份手勾至少一块 → 手勾按相关度 → 本步命中 → 池里其余；手勾 ≤60%（仅当有可行自动候选）。
- 编号只发给真正选中进提示词的块。
- 隔离：联网材料不进材料池；研究来源不入 RAG 池（但人用全局搜索可见）。
- 评测：冻结语料 646 块/400 宽；held-out 20 条 top1 .850/r5 1.000/MRR .910。

## 十、记忆与上下文

五层：L1 项目上下文（现算不落库）/ L2 观察 / L3 灵感（仅 integrator）/ L4 摘要（仅 integrator）/ M6 跨轮记忆（教训/已定口径/已否掉，60 条，≤2 行）。

M6 两条硬约束：每条必须带账本里存在的出处（否则 UntraceableMemory）；只有人的确认能改（Curator 只出提议；确认与文档同事务；唯一例外 ForgetMemory）。
- screen_changes（提议侧丢+留痕）与 apply（写入侧整批抛）共用 `_reject`；
- 机械回填出处（模型不写 refs 时用本轮真实编号 ≤3 个）；
- 60 条到顶必须合并/删除；只做完全重复判重；未命中现算（10 轮）只标待复核，不自动删。

裁剪：opinions_so_far 占 60.3%，claims 只占 2.2%；11,029 条意见只有 42 条（0.4%）被跨席位引用；10 轮老项目 90 秒×3 超时。→ 一行一条 −48%；指针式（本席位逐字、其它一行点名）−78%。

文档窗口：analyzer 看摘要；seat/integrator 全文或按信号窄化；无信号不猜；窄化照实说；超过 7 章回落全文。

## 十一、工程化与安全

- 部署：dev_stack.sh（本机）/ docker compose（backend+PG18+PgBouncer+Redis+Caddy）；跨容器反代必须给 PMSTUDIO_FORWARDED_ALLOW_IPS（在 dev.py 不在 settings）。
- PgBouncer transaction mode；init/maintenance/backup 直连；4 worker 负载门 0 错/0 超时/55P03/57014，HTTP p95 88ms。
- argon2id（RFC 9106 LOW_MEMORY）信号量 4 + 线程池；三维登录限流（失败锁 5 次→15 分钟；IP 20/60s；用户名同窗；键用元组防 | 注入；尝试闸不因成功清零；三表各限 1024 键）。
- 越权 404；SSE 按 owner（事件带 owner_id 直接比，没带才查库）；Cookie HttpOnly/SameSite=Lax/生产 Secure，滑动 30 天/绝对 90 天。
- 可观测：model_calls（每次尝试都留样）、tool_calls、usage、chaos_matrix（5 类故障）、eval 11 用例+12 断言。
- 备份：pg_dump -Fc / pg_restore --no-owner + TRUNCATE sessions；绝不 cp 运行中的数据目录。
- 配置只从环境变量读；缺 model/key/app URL 起不来；生产无 fake 开关。

## 十二、高频拷打（简答）

- 图为什么不用 checkpointer：两个真相源；恢复粒度是 step 不是图节点。
- 为什么模型调用不能在事务里：p50 18.5s/p99 131s，长事务持锁打爆连接池。
- 并行编号怎么不撞：席位不发号，汇合点统一发，幂等键 round+pass。
- 模型编编号：known_eids = 可见∩账本；严格重装，最后一次 lenient 摘掉+留痕。
- 空返回 vs 没意见：区分不了所以判死（PacketParseError）。
- 为什么凸组合不用 RRF：RRF 只看排名丢幅度，这份语料实测倒退。
- 为什么手勾限 60%：实测 13 篇吃满 4000 字自动段 0，等于关掉 RAG。
- 为什么不用 UUID 当 E 号：要给人看给模型抄，短 30 倍，抄错率低一个量级。
- 为什么确认只传 id：防篡改，勾的是"同意"不是"改内容"。
- 10 条第 10 条过期：一条不写（写前全量基线校验）。
- 行锁 vs 乐观锁：行锁管同时只一个写；基线管提案还是不是对的。
- 为什么不回放历史：撑爆/无出处/过时污染。
- 记忆和文档冲突：听文档，且席位被要求"记忆不成立照样提出来"。
- 模型升级容错白做？：格式问题变少，但引用真实/可追溯/失败可见是产品约束。
- 是不是套壳：60% 代码处理模型不可靠（归一化/重装/降级/留痕/恢复/可追溯）。
- 14 次 0 失败运气好？：只当链路通证据，质量靠 eval 断言与检索验收，失败路径有混沌矩阵。

## 十三、白板顺序

主闭环五步 → 席位 fan-out/fan-in → 三层+harness → 竖线标事务边界 → 唯一写入路径+版本。

## 十四、反问（备 2 个）

1. 你们 Agent 失败率多少？主要错在格式、工具还是语义？
2. 怎么评测 Agent？有冻结集还是靠人看？
3. 上下文成本占多少？做过裁剪量化吗？
