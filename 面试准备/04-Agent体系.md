# 04 · Agent 体系（重点篇）

> 面试重点。按"**有哪些 → 怎么声明 → 怎么说话 → 话说不清怎么办 → 怎么调工具 → 职责边界**"六段讲。

---

## 一、口播版（90 秒）

> 系统有 **11 个 Agent**，全部声明式：身份（agent_id）、用途（purpose）、报文种类（kind）、提示词模板（prompt）、输出 schema（packet）、提示词槽位（slots）都收在 `definitions.py` 一个文件里，Agent 类只引用声明。这样"系统有哪些 Agent"只有一个真相源。
>
> Agent 之间只传**统一信封**，不传自然语言：packet_id / run_id / kind / produced_by / basis / payload。业务只认校验后的 `packet`——payload 是模型说的，packet 是我们认的。
>
> 模型输出不可靠，我用三层兜：① **瘦 schema** + 紧凑 JSON 进提示词；② **三档归一化**（严格、截断、宽松）处理"多余字段/超限/占位符"；③ **每个 Agent 最多重装一次**，把上次错在哪写回 `validation_error`，最后一次对"引用不存在的编号"降级为"摘掉依据但保留正文"。
>
> 两条路：结构化单发（`call_structured`，所有"一问一答"的 Agent 走这条）和 agentic 工具循环（`run_tool_loop`，研究专用，≤6 轮/单轮 ≤5 次/全程 ≤12 次）；工具执行通过 Protocol 注入，MCP SDK 只出现在 infrastructure——harness 连 MCP 都不知道。

---

## 二、11 个 Agent 一览（能背 8 个就够）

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
| `sim_review` | sim_review | 模拟评测：5 个 persona 走查功能，出摩擦点 | `SimReviewPacket` |
| `researcher` | research | 研究综合：把工具循环收回的来源写成结论 + 开放问题 | `ResearchPacket` |

> 追问"为什么 11 个而不是 3 个通用 Agent？"
> 答：**职责边界就是产品边界**。席位只出"专业意见"，整合者专门"把意见变成形状"，分析者专门"把输入变成主张"。合起来会让提示词互相干扰，归因变成"模型自己说它是什么"。拆开后"席位提供内容、整合者提供形状"可测。

---

## 三、声明式 Agent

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

**收益**：Agent 清单只有一处；加 Agent 只加声明 + 子类；槽位表让"提示词里能出现哪些变量"显式化（拼错槽位渲染时报缺键，不静默空串）。

**基类只做两件事**（`harness/agents/agent.py`）：

1. `_call()`：从声明构造 `StructuredCall` → `call_structured`；
2. `_make_packet_id()`：`pkt-{run}-{kind}-{produced_by}-{slot}`，格式只在这里写一次。

> packet_id 由协调者给 slot，因为 Agent 不知道"第几趟第几次重试"——那是用例层重试环的状态。**信封装不猜自己的身份**。

---

## 四、统一信封

`harness/model/envelope.py`：

| 字段 | 含义 |
|---|---|
| `packet_id` | 身份证（格式由 `make_packet_id` 唯一决定） |
| `run_id` | 属于哪一轮/哪一趟 |
| `kind` | 报文种类 |
| `produced_by` | 谁产出的 |
| `basis` | 模型的"我读了什么才这么说"（没有就空，不替它编） |
| `payload` | 模型吐的原始形状（补壳后、归一化前） |
| `packet` | **校验后**的报文（业务只认它） |
| `overflow` / `discarded` | 没进卡片的条目（留痕用，一条都不许默默丢） |

两条取舍：

1. **刻意没有 `confidence` / `emitted_refs`**：置信度不可校准；引用由 refs 承担。
2. **刻意没有 `raw` / `usage` / `model`**：它们与 `model_calls` 留样表逐字同源，留样表连"空回包/非 JSON"都记，更完整；信封里再存一份就是第二真相源。

---

## 五、提示词工程：槽位顺序也是性能设计

### 1. 静态块必须排最前（上下文缓存）

- 供应商按**前缀**命中缓存；11 份模板原来可缓存前缀最短只有 9 个字符；
- 整合者提示词 20,016 字里 8,816 字（44%）是静态块，原来全排在动态内容后，一个字符都命不中；
- 现在 `$schema_json` / `$labels` / `$sections` / `$limits` 连续成块放最前，动态在后；`validation_error` 必须最后；
- 守卫 `tests/contracts/test_prompt_slot_order.py`：静态块被冲断要红。

> 典型"没测试就悄悄退化"——没人会注意到缓存没了，只会觉得模型慢/贵。

### 2. 瘦 schema

`_LeanSchemaGenerator` 剥掉 pydantic 自动生成的 `title` / 模型级 `description`（21,064 字符 schema 里 6,132 字是这类"机器话"）。

- 只剥"描述 BaseModel"的节点（有 `properties`）；
- **字段级 description 不删**——那是模型正在读的填表说明；
- 曾按键名无差别 pop，把真实字段 `QuestionDraft.title` 一起删了 → 题干写进 `why` → 整包失败 → 草案 0 条功能内容（真跑回归）。

### 3. 紧凑 JSON

`separators=(",", ":")`，9 个报文省约 1,650 字符——逐字进提示词也逐字进 `prompt_sha`。

---

## 六、三档归一化

`harness/model/normalize.py`。三档不是宽松程度，是三种语义：

| 档 | 谁用 | 规则 | 超限/坏元素 |
|---|---|---|---|
| `parse_strict` | 少数必须严格的报文 | 严格校验 | 抛错（带"给了几条/上限几条"） |
| `parse_trimmed` | 超限可截断 | 只有**所有**报错都是 `too_long` 才截断 | 保留前 N 条，报 `Overflow` |
| `parse_lenient` | 席位/整合/模拟（最后一次） | 截断 + 摘掉容器里不是对象的元素 | `Overflow` + `Discarded`，逐条上报 |

**三条共同口径**：① 列表收 `null`→`[]`；② `list[str]` 收字符串→单元素列表；③ 非 Optional + 有默认值的字段收 `null`→默认值（不猜内容）。

**黑名单**：`op` / `entry_id` / `form` 决定写改删/改哪条/疑问还是判断，用默认值会悄悄改语义，不许兜底。

**两个真跑救回来的机制**：

- **补壳**：整包回成数组（留样 15/66），按容器签名唯一归位后补外层对象；
- **摘占位符**：`opinions[1]` 是 `"O2_placeholder"`，以前整轮判死；现在摘掉 + 报 `Discarded`。

> 追问"会不会掩盖错误？"——不会，**每条被丢的都上报**（Overflow/Discarded → Round.dropped），界面能看到"少了 2 条，为什么"。

---

## 七、重试环：在用例层，不在 harness

`call_structured` **只做一次尝试**。重试在 `use_cases._review_one` 等调用点：

- 重试与事务、`attest`、留痕耦合；搬进 harness 就得搬事务，违反"模型调用在事务外"；
- 不同 Agent 策略不同（席位"先重装再截断"、整合"先重装再降级"、记忆"重装一次"）。

**统一形状**（席位）：

```
for attempt in 1..2:
    调 review(validation_error=上次的错, lenient=(最后一次))
    形状错 → 最后一次 raise；否则记下错误重装
    discarded / overflow → 先重装
    break
```

**repair_note 纪律**：只说"错在哪"，**不回喂模型写错的原串**（回喂等于给它一个照抄模板，learnings L20）。

**最后一次的 lenient**：引用不存在的编号 → 摘掉 + 写 `basis_note` + `SalvagedRef` 留痕。**一个幻觉编号不该打掉整轮，但必须可见**。

---

## 八、失败分类：全仓唯一重试判据

`harness/model/failure.py`。七类：

| FailureKind | 含义 | 重试？ |
|---|---|---|
| `TRANSIENT` | 连接失败/超时/限流/5xx/供应商间歇拒收结构化输出 | ✅ 退避重试 |
| `TIMEOUT` | 超时 | ✅ |
| `QUOTA` | 配额/账单 | ❌ |
| `CANCEL` | asyncio 取消 | ❌（不是失败） |
| `POLICY` | 鉴权/权限/内容被拦 | ❌ |
| `VALIDATION` | 请求不合法（含 PacketParseError） | ❌ |
| `UNKNOWN` | 认不出 | ❌ |

**关键设计**：先按**异常类型**判（直接 isinstance litellm 真实异常类），认不出才消息兜底。

- 纯消息匹配：假阴性（`ServiceUnavailableError: upstream overloaded` 没有 503 字样）、假阳性（`schema mismatch, expected 500 items` 命中裸数字 500）都真实发生过；
- 绑 litellm：改类名在**导入期就报错**，漂移无处可藏；
- 顺序：配额先于抖动（额度常被当 429）、策略先于校验、校验先于抖动（`BadRequestError` 的 MRO 带 `APIError`）。

> 追问"两套判据打架吗？"——曾经会。M4b 前 `is_transient`（消息）与 `classify`（类型+消息）交叉语料结论相反（实测 4 条）。现在决策入口只有 `classify()`，消息判据降为私有兜底。

---

## 九、Agentic 工具循环

`harness/model/agentic.py::run_tool_loop`：

```
for turn in 1..6:
    reply = 模型(带 tools)
    if 没有 tool_calls: 收尾
    先回灌 assistant 轮（协议要求：tool_calls 必须在 tool 结果之前）
    逐个执行工具（单轮 ≤5、全程 ≤12，超了不执行但照实回灌）
    每个结果以 role="tool" + tool_call_id 回灌
```

| 上限 | 值 | 为什么 |
|---|---|---|
| 轮数 | 6 | 3 轮正常 + 3 轮容错；与"最多 3 次席位轮"同一条纪律 |
| 单轮调用 | 5 | 防"执着"的模型一轮发几十次真实外部请求 |
| 全程调用 | 12 | 轮数管不了次数，最坏 6×N；这条钉死总次数 |

**到上限**：不静默截断——把"已达上限，剩余未执行"写进文本，记 `hit_turn_limit`。

**工具失败**：抛 `ToolCallFailed`，循环回灌给模型（"工具 X 调用失败：原因"），模型自己决定换工具或收尾。不判死，但也不伪装成功。

**工具协议**：`ToolInvoker` 是 Protocol；harness 只依赖 pydantic/litellm/pybreaker，**MCP SDK 落不进来**。MCP 实现放 `infrastructure/mcp/`，由 bootstrap 注入。

**MCP 细节**：
- stdio 与 streamable HTTP；
- 一个 server 起不来 → 它的工具不出现，其他照常，日志点名；
- 单次 `tools/call` 超时 30s（模型 150s 是另一个量级）；
- `tools` 与 `response_format` **互斥**：agentic 路径永不带 response_format。

---

## 十、职责边界与"空意见不等于没意见"

### 席位只出一件事：专业意见

- 两种形态：`question`（缺一个只有用户能给的信息）/ `judgment`（应该是什么 + 依据）；
- 席位**不决定**写进哪个字段、要不要问用户——那是 Integrator；
- 席位 v1 **不能新增 feature 子树**（新建功能 → 出题问用户）。

### 空意见必须给理由（learnings L2）

- 既没意见也没 `basis` → `PacketParseError`（防"没收到任务返回我准备好了"被当成"该专家无意见"）；
- 有意见没 basis → 标注后继续；
- 既没依据也没写 why → 按"它提议的"（默认不勾），`basis_note` 写明。

> **空意见 ≠ 没意见**。静默空返回会让文档悄悄缺一整个专业面。

### 引用解析：只认账本里有的

- `E8`/`E08`/`e8`/全角 → 归一；
- `q3`（问卷题号）→ 机械翻译成答案的 E 编号；
- 席位地址（`seat.x:O1`）、提案编号（`r-...#08`）→ 另一个命名空间，判死并说清；
- 写错给"数字差 ≤1"的候选（`candidates_for`）。

### 可引用集合 = 看得见的 ∩ 账本

`known_eids = document_window.visible_eids ∪ visible(claims/answered/material) ∩ 账本`。

不给全账本的原因：真跑 955 个席位引用里 **9 个是纯幻觉**（提示词里根本没有该编号，模型在编号空间上外推），全账本当 known 就全放行了。

---

## 十一、Agent 产出怎么落库

席位（`_review_one`）：

1. 模型调用（事务外，最多 2 次尝试）；
2. 一个 UoW：
   - `get_for_update` 重读；
   - **趟已翻页** → 丢弃（`seat_round_count != pass_index`）；
   - **用户跳过该席位** → 整包丢弃 + 记 `USER_SKIPPED`；
   - **同席同趟重复交回** → 丢弃；
   - `round.attest(review, packet_id)`；
   - 挂载联网申请（只挂载不执行）；
   - 截断/摘除写 `dropped`；
   - `round_writer.save`。

**为什么每席位一个事务**：一个席位失败不影响别人已交回的意见；崩溃后只补 `pending_seats`。

---

## 十二、遥测与留样

`model_calls` 表记：`trace_id`、`purpose`、`model`、`prompt_sha`、`prompt_text`、`reply_text`、`usage`、`duration_ms`、`attempt`、`ok`、`error`。

- **每次尝试都留样**（包括"重试后成功"的失败尝试）——否则一次 120 秒调用会看起来像一次慢成功；
- 空回包、非 JSON 回包也留样（带 `finish_reason`，能看出是截断还是没按格式答）；
- `GET /rounds/{id}/calls` 给界面看。

> 可观测不是日志，是能复现的证据链。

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
| 韧性 | `harness/model/resilience.py` |
| agentic 循环 | `harness/model/agentic.py` |
| 工具协议 | `harness/tools/invoker.py` / `spec.py` |
| MCP | `infrastructure/mcp/{client,manager,projector}.py` |
| 网关 | `harness/model/providers/litellm.py` |
| 提示词 | `harness/prompts/*.md` |
| 槽位守卫 | `tests/contracts/test_prompt_slot_order.py` |

---

## 十四、可能的追问

**Q：为什么 Agent 之间传 JSON 包而不是自然语言？**
A：自然语言无法校验、归因、路由。包有 schema（形状可验）、kind（路由）、basis（依据）、refs（归因）。

**Q：11 个 Agent 会互相干扰吗？**
A：不会，它们不共享对话历史。每个 Agent 的输入是**确定性组装**的槽位，不是上一个 Agent 的完整输出。同一输入可复现，也避免上下文越滚越脏。

**Q：模型编了一个工具名？**
A：回灌"没有这个工具：xxx"，不执行、记 failure；下一轮它会改。

**Q：为什么 tools 不能和 response_format 同时给？**
A：部分供应商直接拒收；agentic 要的是"自由文本 + tool_calls"，给 schema 会让它回一段 JSON 当最终答复。网关 `kwargs.pop("response_format")`，降级路径也保持。

**Q：怎么防止 Agent 越权写文档？**
A：它拿不到写能力。Agent 只返回领域对象，写入只有 `ProposalCommitter` 持有，Agent 层连 `DocumentWriter` 符号都 import 不到。

**Q：模型一直返回空？**
A：网关翻译成 `ModelCallFailed`（带 hint："上次你什么都没返回"），不是 `PacketParseError`；两次都空 → 整轮失败可重试，不写半份文档。
