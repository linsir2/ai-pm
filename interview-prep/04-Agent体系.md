# 04 · Agent 体系（重点篇）

> 面试重点。建议按"**有哪些 → 怎么声明 → 怎么说话 → 话说不清怎么办 → 怎么调工具 → 职责边界**"六段讲。

---

## 一、口播版（90 秒）

> 系统有 **11 个 Agent**，全部声明式：身份（agent_id）、用途（purpose）、报文种类（kind）、提示词模板（prompt）、输出 schema（packet）、提示词槽位（slots）都收在 `definitions.py` 一个文件里，Agent 类只引用声明。这样"系统有哪些 Agent"只有一个真相源。
>
> Agent 之间只传**统一信封**，不传自然语言：packet_id / run_id / kind / produced_by / basis / payload。业务只认校验后的 `packet`——payload 是模型说的，packet 是我们认的。
>
> 模型输出不可靠，我用三层兜：① **瘦 schema** + 紧凑 JSON 进提示词；② **三档归一化**（严格、截断、宽松）处理"多余字段/超限/占位符"；③ **每个 Agent 最多重装一次**，把上次错在哪写回 `validation_error`，最后一次对"引用不存在的编号"降级为"摘掉依据但保留正文"。
>
> 另外两条路：结构化单发（`call_structured`，所有"一问一答"的 Agent 都走这条）和 agentic 工具循环（`run_tool_loop`，研究专用，≤6 轮/单轮 ≤5 次/全程 ≤12 次），工具执行通过 Protocol 注入，MCP SDK 只出现在 infrastructure——harness 连 MCP 都不知道。

---

## 二、11 个 Agent 一览（能背出 8 个就够）

| agent_id | purpose / kind | 干什么 | 输出报文 |
|---|---|---|---|
| `analyzer` | claims | 切分输入 → 主张（七类标签 + 去处）+ 挑席位 + 找互斥对子 + 提名联网 | `ClaimsPacket` |
| `seat_reviewer` | seat_review | 领域席位出意见（疑问/判断 + because + 依据编号） | `SeatPacket` |
| `integrator` | integration | 把意见组装成问卷题 / 草案提案 / 清单项；一包两用 | `IntegrationPacket` |
| `inquirer` | inquiry | 探索：以潜在用户视角推演可证伪假设与盲区 | `InquiryPacket` |
| `discusser_say` | discussion | 讨论角色接话（反方/用户之声/类比者） | `DiscussionReply` |
| `discusser_cards` | discussion_cards | 把讨论总结成 1–3 张灵感卡 | `CardsPacket` |
| `discusser_synthesis` | discussion_synthesis | 一轮讨论后的总结 | `DiscussionSynthesis` |
| `memory_curator` | memory_curation | 每轮结束提议"哪几条值得记进长期记忆" | `MemoryPacket` |
| `sim_inquiry` | sim_inquiry | 模拟调研：推演处境切片/假设/盲区 | `SimInquiryPacket` |
| `sim_review` | sim_review | 模拟评测：以 5 个 persona 走查文档功能，出摩擦点 | `SimReviewPacket` |
| `researcher` | research | 研究综合：把工具循环收回的来源写成结论 + 开放问题 | `ResearchPacket` |

> 面试官问"为什么 11 个 Agent 而不是 3 个通用 Agent？"
> 答：因为**职责边界就是产品边界**。席位只出"专业意见"（疑问或判断），整合者专门"把意见变成形状"（题目/提案），分析者专门"把输入变成主张"。如果让一个 Agent 既切分又判断又写文档，提示词会互相干扰，而且归因会变成"模型自己说它是什么"。拆开之后，"席位提供内容、整合者提供形状"这条职责分离是可测的。

---

## 三、声明式 Agent：一个文件说清"有哪些 Agent"

`application/agents/definitions.py`：

```python
ANALYZER = AgentDefinition(
    agent_id="analyzer",
    purpose="claims",          # 遥测/留样归类
    kind="claims",             # 信封的 kind
    prompt="analyzer",         # harness/prompts/analyzer.md
    packet=ClaimsPacket,       # 输出 schema
    slots=(...),               # 这个 Agent 认识哪些提示词槽位
)
ALL_AGENTS = (ANALYZER, SEAT_REVIEWER, INTEGRATOR, INQUIRER, DISCUSSER_SAY,
              DISCUSSER_CARDS, DISCUSSER_SYNTHESIS, MEMORY_CURATOR,
              SIM_INQUIRY, SIM_REVIEW, RESEARCHER)
```

**收益**：
- "系统有哪些 Agent / 某个 id 对应哪个声明"只有一处可查；
- 加 Agent 不用改基类，只加一个声明 + 一个 `Agent` 子类；
- 槽位表让"提示词里能出现哪些变量"显式化（拼错槽位 → 渲染时报缺键，而不是静默空串）。

**基类只做两件事**（`harness/agents/agent.py`）：

1. `_call()`：从声明构造 `StructuredCall` → `call_structured`；
2. `_make_packet_id()`：`pkt-{run}-{kind}-{produced_by}-{slot}`，格式只在这里写一次。

> 为什么 packet_id 由协调者（用例层）给 slot？因为 Agent 不知道"这是第几趟第几次重试"——那是用例层重试环的状态。**信封装不猜自己的身份**。

---

## 四、统一信封：智能体之间只传信息包

`harness/model/envelope.py`：

| 字段 | 含义 |
|---|---|
| `packet_id` | 这一包的身份证（格式由 `make_packet_id` 唯一决定） |
| `run_id` | 属于哪一轮/哪一趟（`round_id` / `exploration_id` / `discussion_id`） |
| `kind` | 报文种类（claims / seat_review / integration…） |
| `produced_by` | 谁产出的（analyzer / seat.xxx） |
| `basis` | 模型的"我读了什么才这么说"（没有就空，**不替它编**） |
| `payload` | 模型吐的原始形状（补壳后、归一化前） |
| `packet` | **校验后**的报文（业务只认它） |
| `overflow` / `discarded` | 这一趟没进卡片的条目（留痕用，一条都不许默默丢） |

两条设计取舍（能讲出来就是加分）：

1. **刻意没有 `confidence` / `emitted_refs`**：设计文档删了，代码不许再长出来——置信度是个不可校准的数，引用由 refs 承担。
2. **刻意没有 `raw` / `usage` / `model`**：它们与 `model_calls` 留样表逐字同源，而留样表连"空回包/非 JSON"都记，是更完整的一份。信封里再存一份就是第二真相源，且活不过一次请求。

---

## 五、提示词工程：槽位顺序也是性能设计

`harness/prompts/*.md` 是模板，`$slot` 是变量。三个细节值得讲：

### 1. 静态块必须排在最前（为了上下文缓存）

- 供应商按**前缀**命中缓存；11 份模板原来可缓存前缀短的只有 9 个字符；
- 整合者提示词 20,016 字里 8,816 字（44%）是静态块，全排在动态内容后面，一个字符都命不中；
- 现在 `$schema_json` / `$labels` / `$sections` / `$limits` 这些静态槽连续成块放最前，动态内容在后；
- `validation_error` 必须排最后（只在重试时出现）；
- 守卫 `tests/contracts/test_prompt_slot_order.py` 钉死：静态块被冲断要红。

> 这是"没有测试就会悄悄退化"的典型——没人会注意到缓存没了，只会觉得模型慢/贵。

### 2. 瘦 schema

`structured.py::_LeanSchemaGenerator` 把 pydantic 自动生成的 `title` / 模型级 `description` 剥掉（实测 21,064 字符的 schema 里 6,132 字是这类"机器话"）。

- **只剥"描述一个 BaseModel"的节点**（有 `properties` 兄弟键的）；
- **字段级 description 一个字都不删**——它是模型正在读的填表说明；
- 曾经按键名无差别 pop，把真实字段 `QuestionDraft.title` 一起删了 → 模型把题干写进 `why` → 整包校验失败 → 草案 0 条功能内容（真跑回归）。

### 3. 紧凑 JSON

`schema_json` 用 `separators=(",", ":")` 序列化，9 个报文省约 1,650 字符——它逐字进提示词也逐字进 `prompt_sha`。

---

## 六、模型输出不可靠怎么办：三档归一化

`harness/model/normalize.py`。三档不是"宽松程度"，是**三种不同语义**：

| 档 | 谁用 | 规则 | 超限/坏元素 |
|---|---|---|---|
| `parse_strict` | 少数必须严格的报文 | 严格校验 | 抛错（带"给了几条/上限几条"供重装指引） |
| `parse_trimmed` | 超限可截断的报文 | 只有当**所有**报错都是 `too_long` 才截断，别的错照旧抛 | 保留模型给的前 N 条，溢出报 `Overflow` |
| `parse_lenient` | 席位/整合/模拟（重试到最后） | 截断 + **摘掉容器里根本不是对象的元素** | 溢出 `Overflow` + 摘除 `Discarded`，逐条上报 |

**三条共同口径**（`02 §11.0.9`）：

1. 列表字段收 `null` → `[]`；
2. `list[str]` 收单个字符串 → 单元素列表；
3. 非 Optional 且有默认值的字段收 `null` → 用默认值（**不猜内容**）。

**黑名单字段例外**：`op` / `entry_id` / `form` 三个决定"写改删/改哪条/疑问还是判断"，用默认值会**悄悄改语义**，一律不许兜底。

**另外两个真跑救回来的机制**：

- **补壳**：模型把整包回成一个数组（留样 15/66），按容器签名唯一归位后补外层对象；归不了位照旧判死。
- **摘占位符**：`opinions[1]` 是字符串 `"O2_placeholder"`（模型自己写的占位符），以前整轮判死；现在摘掉那一条 + 报 `Discarded`，整轮照跑。

> 面试官问"这样会不会把模型的错掩盖掉？"
> 答：不会——**每一条被丢掉的都要上报**（Overflow/Discarded → Round.dropped），界面能看到"这一趟少了 2 条，为什么"。宽松不等于静默。

---

## 七、重试环：为什么在用例层，不在 harness

`call_structured` **只做一次尝试**。重试在 `use_cases._review_one` 等调用点，原因是：

- 重试与事务、`attest`、留痕耦合；
- 搬进 harness 就得把事务也搬进来，违反"模型调用一律在事务外"（守卫 `test_no_await_in_uow.py`）；
- 不同 Agent 的重试策略不同（席位"先重装再截断"、整合"先重装再降级"、记忆"重装一次"）。

**统一的形状**（以席位为例）：

```
for attempt in 1..2:
    try: outcome = await reviewer.review(..., validation_error=上次的错, lenient=(最后一次))
    except PacketParseError:
        if 最后一次: raise          # → 整轮失败 或 该席位记名跳过
        validation_error = repair_note(error); continue
    if 有 discarded 且不是最后一次: 重装（告诉它第几条不是对象）
    if 有 overflow 且不是最后一次: 重装（"你给了 13 条，上限 12"）
    break
```

**repair_note 的纪律**：只说"错在哪"，**不回喂模型写错的原串**——回喂等于给它一个可以照抄的模板（learnings L20）。

**最后一次的宽松（lenient）**：引用不存在的编号不再判死整轮，而是把那几个编号从该条意见上摘掉、写进 `basis_note`、报 `SalvagedRef` 留痕。口径：**一个幻觉编号不该把整轮打掉，但必须可见**。

---

## 八、失败分类：全仓唯一的重试判据

`harness/model/failure.py`。七类：

| FailureKind | 含义 | 重试？ |
|---|---|---|
| `TRANSIENT` | 连接失败/超时/限流/5xx/供应商间歇拒收结构化输出 | ✅ 退避重试 |
| `TIMEOUT` | 超时 | ✅ |
| `QUOTA` | 配额/账单 | ❌（退避解决不了账单） |
| `CANCEL` | asyncio 取消 | ❌（不是失败） |
| `POLICY` | 鉴权/权限/内容被拦 | ❌ |
| `VALIDATION` | 请求不合法（含 PacketParseError） | ❌（重试多少次都一样） |
| `UNKNOWN` | 认不出 | ❌ |

**关键设计**：先按**异常类型**判（直接 `isinstance` litellm 的真实异常类），认不出才用消息词兜底。

- 为什么不用纯消息匹配？假阴性（`ServiceUnavailableError: upstream overloaded` 里没有 503 字样）与假阳性（`schema mismatch, expected 500 items` 命中裸数字 500）都真实发生过。
- 为什么绑 litellm 而不是按类名？litellm 改类名时，**导入期就报错**，漂移无处可藏。
- 顺序有讲究：配额先于抖动（额度用完常被当成 429）、策略先于校验、校验先于抖动（`BadRequestError` 的 MRO 带着 `APIError`）。

> 面试官问"两套判据会不会打架？"
> 答：曾经会。M4b 之前有 `is_transient`（消息）和 `classify`（类型+消息）两套，交叉语料上结论相反（实测 4 条）。现在决策入口只有 `classify()`，消息判据降为私有兜底，测试断言"不再相反"。

---

## 九、Agentic 工具循环（研究场景）

`harness/model/agentic.py::run_tool_loop`：

```
for turn in 1..6:
    reply = 模型(带 tools)
    if 没有 tool_calls: 收尾
    先回灌 assistant 轮（协议要求：tool_calls 必须出现在 tool 结果之前）
    逐个执行工具（单轮 ≤5、全程 ≤12，超了不执行但**照实回灌**）
    每个结果以 role="tool" + tool_call_id 回灌
```

**上限设计**：

| 上限 | 值 | 为什么 |
|---|---|---|
| 轮数 | 6 | 3 轮正常 + 3 轮容错；与"一轮最多 3 次席位轮"同一条纪律 |
| 单轮调用 | 5 | 防"执着"的模型一轮发几十次真实外部请求 |
| 全程调用 | 12 | 轮数管不了次数，最坏 6×N；这条钉死总次数 |

**到上限的处置**：不静默截断——把"已达上限，剩余未执行"写进给调用方的文本，并记 `hit_turn_limit`。

**工具失败**：抛 `ToolCallFailed`，循环把它**回灌给模型**（"工具 X 调用失败：原因"），模型自己决定换工具或收尾。为什么不直接判死？因为工具失败 ≠ 模型失败；但也不能伪装成正常结果（"失败必须是失败"）。

**工具协议**：`harness/tools/invoker.py::ToolInvoker` 是 Protocol；harness 只依赖 pydantic/litellm/pybreaker，**MCP SDK 落不进来**。MCP 实现放在 `infrastructure/mcp/`，由 bootstrap 注入。

**MCP 细节**（被问才讲）：
- 支持 stdio 与 streamable HTTP 两种传输；
- 一个 server 起不来 → 它的工具不出现，其他 server 照常，日志点名；
- 单次 `tools/call` 超时 30s（模型 150s 是另一个量级；不沿用，否则卡死一个 server 会占住一整轮）；
- `tools` 与 `response_format` **互斥**：agentic 路径永不带 response_format，降级重发时也不带。

---

## 十、职责边界与"空意见不等于没意见"

### 席位只出一件事：专业意见

- 形态只有两种：`question`（缺一个只有用户能给的信息）/ `judgment`（应该是什么 + 依据）；
- 席位**不决定**这些意见写进哪个字段、要不要问用户——那是 Integrator 的活；
- 席位在 v1 **不能新增 feature 子树**（要新建功能 → 出题问用户，因为"新建子树会改变文档结构，只有用户能拍板"）。

### 空意见必须给理由（learnings L2）

- 既没意见、也没写 `basis` → `PacketParseError`（防"没收到任务返回我准备好了"被当成"该专家无意见"）；
- 有意见但没写 basis → 标注"模型未说明读了什么"后继续；
- 某条意见既没依据也没写 why → 按"它提议的"处理（最低权威，默认不勾），并在 `basis_note` 写明。

> 一句话：**空意见 ≠ 没意见**。静默的空返回会让文档悄悄缺一整个专业面。

### 引用解析：只认账本里有的

- 席位把 `E8` 写成 `E08` / `e8` / 全角 → `normalize_ref` 归一；
- 把问卷题号 `q3` 当出处 → 机械翻译成答案的 E 编号（`answer_eids`）；
- 把席位地址（`seat.x:O1`）或提案编号（`r-...#08`）当出处 → 那是另一个命名空间，判死并说清楚；
- 写错的给"数字差 ≤1"的候选（`candidates_for`），让重装指引具体。

### 可引用集合 = 看得见的 ∩ 账本（这条最重要）

`known_eids = document_window.visible_eids ∪ visible(claims/answered/material) ∩ 账本`。

为什么不给全账本？真跑实测 955 个席位引用里 **9 个是纯幻觉**（提示词里根本没有该编号，模型在编号空间上外推），全账本当 known 就全都放行了。

---

## 十一、Agent 的产出怎么落库（事务纪律）

以席位为例（`_review_one`）：

1. 模型调用（事务外，可能 2 次尝试）；
2. `with self._uow:` 里：
   - `get_for_update(round_id)` 重读；
   - **趟已翻页** → 丢弃（`seat_round_count != pass_index`）；
   - **用户跳过了这个席位** → 整包丢弃 + 记 `USER_SKIPPED`；
   - **同席同趟重复交回** → 丢弃；
   - `round.attest(review, packet_id)`；
   - 挂载联网申请（只挂载、不执行）；
   - 截断/摘除写 `dropped` 留痕；
   - `round_writer.save`。

**为什么每席位一个事务**：一个席位失败不影响别的席位已交回的意见；崩溃后重进只补 `pending_seats` 里缺的。

---

## 十二、遥测与留样：Agent 的每次调用都能复盘

`model_calls` 表（`infrastructure/postgres/model_calls.py`）记：

- `trace_id`（中立键：call_structured 注入 run_id）、`purpose`、`model`、`prompt_sha`、`prompt_text`、`reply_text`、`usage`、`duration_ms`、`attempt`、`ok`、`error`。

**每一次尝试都留样**（包括"重试后成功"的失败尝试）——否则一次 120 秒的调用会看起来像一次慢成功。

两条"回包本身有问题"也留样：空回包、非 JSON 回包（带 `finish_reason`，能一眼看出是"输出被截断"还是"没按格式答"）。

> 这是面试时很好的"工程成熟度"证据：**可观测性不是日志，是能复现的证据链**。

---

## 十三、代码位置

| 主题 | 文件 |
|---|---|
| Agent 声明 | `application/agents/definitions.py` |
| Agent 基类 | `harness/agents/agent.py` |
| 结构化调用 | `harness/model/structured.py` |
| 信封 | `harness/model/envelope.py` |
| 归一化 | `harness/model/normalize.py` |
| 失败分类 | `harness/model/failure.py` |
| 韧性（熔断/隔离舱/预算） | `harness/model/resilience.py` |
| agentic 循环 | `harness/model/agentic.py` |
| 工具协议 | `harness/tools/invoker.py` / `spec.py` |
| MCP | `infrastructure/mcp/{client,manager,projector}.py` |
| 网关 | `harness/model/providers/litellm.py` |
| 提示词 | `harness/prompts/*.md` |
| 槽位顺序守卫 | `tests/contracts/test_prompt_slot_order.py` |

---

## 十四、可能的追问（Agent 专场）

**Q：为什么 Agent 之间传 JSON 包而不是自然语言？**
A：自然语言无法校验、无法归因、无法路由。信息包有 schema（形状可验）、有 kind（路由依据）、有 basis（依据可查）、有 refs（归因可查）。

**Q：11 个 Agent 会不会互相干扰？**
A：不会，因为它们不共享对话历史。每个 Agent 的输入是**确定性组装**的槽位（文档态、claims、记忆、材料），不是上一个 Agent 的完整输出。这保证同一输入可复现，也避免"上下文越滚越脏"。

**Q：模型说要调工具但它编了一个工具名？**
A：`run_tool_loop` 回灌"没有这个工具：xxx"，不执行、记 failure；下一次它自己会改。这也是"失败是失败，但不判死整轮"的体现。

**Q：为什么 `tools` 不能和 `response_format` 同时给？**
A：部分供应商直接拒收；而且 agentic 要的是"自由文本 + tool_calls"，给它 schema 会让它回一段 JSON 当最终答复。网关里 `kwargs.pop("response_format")`，降级重发路径也保持这条。

**Q：怎么防止 Agent 越权写文档？**
A：它拿不到写能力。Agent 只返回领域对象（SeatReview / Draft 的原料），写入能力只有 `ProposalCommitter` 持有，Agent 层连 `DocumentWriter` 这个符号都 import 不到（守卫）。

**Q：如果模型一直返回空呢？**
A：网关把空回包翻译成 `ModelCallFailed`（带 hint："上次你什么都没返回"），不是 `PacketParseError`——重试由网关退避负责；如果两次都空，整轮失败可重试，不会写半份文档。
