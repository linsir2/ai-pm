# 03 · Agent 体系（重点）

## 一、口播（90 秒）

> 系统有 **11 个 Agent**，全部声明式：agent_id / purpose / kind / 提示词模板 / 输出 schema / 提示词槽位都收在 `definitions.py`，Agent 类只引用声明——"系统有哪些 Agent"只有一个真相源。
>
> Agent 之间只传**统一信封**，不传自然语言：packet_id / run_id / kind / produced_by / basis / payload。业务只认校验后的 `packet`——payload 是模型说的，packet 是我们认的。
>
> 模型输出不可靠，三层兜：① 瘦 schema + 紧凑 JSON；② 三档归一化（严格/截断/宽松）处理超限、占位符、整包数组；③ 每个 Agent 最多重装一次，把上次错在哪写回 `validation_error`，最后一次对"引用不存在编号"降级为"摘依据保正文"。
>
> 两条路：结构化单发 `call_structured`（所有一问一答 Agent）和 agentic 工具循环 `run_tool_loop`（研究专用，≤6 轮/单轮 ≤5/全程 ≤12）；工具执行通过 Protocol 注入，MCP SDK 只出现在 infrastructure——harness 连 MCP 都不知道。

## 二、11 个 Agent

| agent_id | 干什么 | 报文 |
|---|---|---|
| analyzer | 切分输入 → 主张（七类标签+去处）+ 挑席位 + 互斥对子 + 联网提名 | ClaimsPacket |
| seat_reviewer | 领域席位出意见（疑问/判断 + because + 依据编号） | SeatPacket |
| integrator | 意见 → 问卷题/草案提案/清单项（一包两用） | IntegrationPacket |
| inquirer | 探索：潜在用户视角推演可证伪假设与盲区 | InquiryPacket |
| discusser_say | 讨论角色接话 | DiscussionReply |
| discusser_cards | 讨论总结成 1–3 张灵感卡 | CardsPacket |
| discusser_synthesis | 一轮讨论总结 | DiscussionSynthesis |
| memory_curator | 提议"哪几条值得记进长期记忆" | MemoryPacket |
| sim_inquiry | 模拟调研：处境切片/假设/盲区 | SimInquiryPacket |
| sim_review | 模拟评测：persona 走查功能，出摩擦点 | SimReviewPacket |
| researcher | 研究综合：来源 → 结论 + 开放问题 | ResearchPacket |

> 为什么不是 3 个通用 Agent：**职责边界就是产品边界**。席位只出意见，整合者只出形状，分析者只切输入。合起来提示词互相干扰，归因变成"模型自己说它是什么"。

## 三、声明式

```python
ANALYZER = AgentDefinition(
    agent_id="analyzer", purpose="claims", kind="claims",
    prompt="analyzer", packet=ClaimsPacket, slots=(...),
)
ALL_AGENTS = (ANALYZER, SEAT_REVIEWER, INTEGRATOR, INQUIRER, DISCUSSER_SAY,
              DISCUSSER_CARDS, DISCUSSER_SYNTHESIS, MEMORY_CURATOR,
              SIM_INQUIRY, SIM_REVIEW, RESEARCHER)
```

收益：清单一处；加 Agent 只加声明 + 子类；槽位表让"提示词能出现哪些变量"显式化（拼错渲染时报缺键，不静默空串）。

基类只做两件事：`_call()`（声明 → StructuredCall → call_structured）和 `_make_packet_id()`（`pkt-{run}-{kind}-{produced_by}-{slot}`）。slot 由协调者给，因为 Agent 不知道"第几趟第几次"。

## 四、统一信封

| 字段 | 含义 |
|---|---|
| packet_id | 身份证（格式唯一） |
| run_id | 哪一轮/哪一趟 |
| kind | 报文种类 |
| produced_by | 谁产出 |
| basis | "我读了什么才这么说"（没有就空，不替它编） |
| payload | 模型原始形状（补壳后、归一化前） |
| packet | **校验后**报文（业务只认它） |
| overflow/discarded | 没进卡片的条目（留痕，一条不许默默丢） |

两个刻意缺失：没有 `confidence`/`emitted_refs`（不可校准/由 refs 承担）；没有 `raw`/`usage`/`model`（与 `model_calls` 留样逐字同源，再存一份是第二真相源）。

## 五、提示词：槽位顺序也是性能

1. **静态块排最前**：供应商按前缀命中缓存；11 份模板原来可缓存前缀最短 9 字符；整合者 20,016 字里 8,816 字（44%）静态块全在动态后面，一个字符都命不中。现在 schema/labels/sections/limits 连续成块在前，`validation_error` 最后；守卫 `test_prompt_slot_order.py` 钉死。
2. **瘦 schema**：剥掉 pydantic 机造的 title / 模型级 description（21,064 字符里 6,132 字）；**字段级 description 不删**（模型正在读的填表说明）。曾误删真实字段 `QuestionDraft.title` → 题干写进 why → 整包失败 → 草案 0 条功能内容。
3. **紧凑 JSON**：`separators=(",", ":")`，9 个报文省 ~1,650 字符。

## 六、三档归一化

| 档 | 规则 | 超限/坏元素 |
|---|---|---|
| strict | 严格 | 抛错（带"给几条/上限几条"） |
| trimmed | 只有全部报错都是 too_long 才截断 | 保留前 N，报 Overflow |
| lenient | 截断 + 摘容器里非对象元素 | Overflow + Discarded，逐条上报 |

共同口径：列表收 null→[]；list[str] 收字符串→单元素；非 Optional+有默认值收 null→默认值。黑名单 `op`/`entry_id`/`form` 不许兜底（会改语义）。

两个真跑机制：**补壳**（整包回数组，按容器签名归位）；**摘占位符**（`"O2_placeholder"` 不再打掉整轮）。

> 宽松不等于静默：每条被丢的都上报，界面能看到"少了 2 条，为什么"。

## 七、重试环在用例层

`call_structured` 只做一次尝试。重试在 `_review_one` 等调用点：与事务、attest、留痕耦合；不同 Agent 策略不同。

统一形状：调用 → 形状错最后一次 raise，否则 `repair_note` 重装 → discarded/overflow 先重装 → break。

**repair_note 不回喂错误原串**（回喂等于给照抄模板）。

**最后一次 lenient**：引用不存在的编号 → 摘掉 + `basis_note` + `SalvagedRef` 留痕。

## 八、七类失败分类

| kind | 重试？ |
|---|---|
| TRANSIENT（连接/超时/限流/5xx/间歇拒收结构化输出） | ✅ 退避 |
| TIMEOUT | ✅ |
| QUOTA / CANCEL / POLICY / VALIDATION / UNKNOWN | ❌ |

先按 **litellm 异常类型** isinstance，认不出才消息兜底。纯消息：假阴性 `ServiceUnavailableError: upstream overloaded`；假阳性 `schema mismatch, expected 500 items`。绑真实类型让改类名在导入期报错。顺序：配额先于抖动、策略先于校验、校验先于抖动。

## 九、Agentic 工具循环

```
for turn in 1..6:
    reply = 模型(带 tools)
    if 没有 tool_calls: 收尾
    先回灌 assistant 轮（协议要求）
    逐个执行（单轮 ≤5、全程 ≤12，超了不执行但照实回灌）
    结果 role="tool" + tool_call_id 回灌
```

到上限不静默截断：写"已达上限，剩余未执行" + `hit_turn_limit`。
工具失败抛 `ToolCallFailed`，回灌"工具 X 失败：原因"，模型自己决定；不判死但不伪装成功。
`ToolInvoker` 是 Protocol；MCP SDK 只在 infrastructure；stdio/HTTP；一个 server 坏了不拖累别人；`tools/call` 超时 30s；`tools` 与 `response_format` 互斥（agentic 永不带）。

## 十、职责边界与空意见

- 席位只有 `question`（缺只有用户能给的信息）/ `judgment`（应该是什么 + 依据）；不决定写哪、要不要问；v1 不能新增 feature 子树（新建 → 出题问用户）。
- **空意见必须给理由**：既没意见也没 basis → `PacketParseError`（防"没收到任务返回我准备好了"）；有意见没 basis → 标注后继续；没依据没 why → 按"它提议的"（默认不勾）。
- 引用解析：E08/e8/全角归一；q3 → 答案 E 号；`seat.x:O1`/`r-...#08` 判死；写错给数字差 ≤1 候选。
- **known_eids = 看得见的 ∩ 账本**：真跑 955 引用里 9 个纯幻觉，全账本放行是错的。

## 十一、单次调用走读（席位）

```
_run_one
 ├ render_prior_opinions（本席位逐字 / 其它一行点名）
 ├ SeatReviewer.review → Agent._call → call_structured
 │   ├ 瘦 schema → prompts.render（静态块在前）
 │   ├ gateway.complete（韧性/降级/留样）
 │   └ load_shell + parse_lenient_from
 ├ review_from_packet（三条规则 + 引用校验）
 └ UoW: get_for_update → 趟翻页? → 跳过? → 重复? → attest → 挂联网申请 → 留痕 → save
```

汇合点 `assign_opinions` 统一发号（幂等：同轮同席位同 local_id 复用第一次的 E 号）。

## 十二、遥测

`model_calls` 记 trace_id/purpose/model/prompt_sha/prompt_text/reply_text/usage/duration_ms/attempt/ok/error。**每次尝试都留样**（含重试后成功的失败尝试）；空回包、非 JSON 也留样（带 finish_reason）；`GET /rounds/{id}/calls` 给界面。

## 十三、追问

**Q：为什么传 JSON 包？** 自然语言无法校验、归因、路由。
**Q：11 个会互相干扰？** 不共享对话历史，输入是确定性槽位。
**Q：模型编工具名？** 回灌"没有这个工具"，不执行、记 failure。
**Q：tools 为什么不能和 response_format 同给？** 部分供应商拒收；agentic 要自由文本 + tool_calls。
**Q：怎么防越权写文档？** Agent 拿不到写能力，写入只有 committer 持有。
**Q：模型一直空？** 网关转 `ModelCallFailed`（带 hint），两次都空整轮失败可重试，不写半份。
