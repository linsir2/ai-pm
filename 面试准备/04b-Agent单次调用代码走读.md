# 04b · Agent 单次调用代码走读（以席位为例）

> 面试官说"挑一个 Agent，从输入到落库讲一遍"时用这篇。函数名都能在代码里指出来。

---

## 一、全景

一个席位的一次调用，跨 5 个文件：

```
use_cases.RunSeatRound._review_one        ← 协调者：重试环 + 落库
  ├─ context.render_prior_opinions         ← 历史意见（指针式）
  ├─ agents.seat.SeatReviewer.review       ← Agent：拼槽位 + 调模型
  │    └─ harness.agents.Agent._call
  │         └─ harness.model.structured.call_structured
  │              ├─ prompts.render(...)     ← 模板 + 瘦 schema
  │              ├─ gateway.complete(...)   ← LiteLLM（韧性/降级/留样）
  │              └─ normalize.load_shell / parse_lenient_from
  ├─ agents.seat.review_from_packet        ← 报文 → 领域对象（引用校验）
  └─ UoW: round.attest + note_dropped + save
```

---

## 二、第 1 步：协调者准备输入（`_review_one`）

模型调用**之前**：

1. **历史意见分流**：`render_prior_opinions(reviews, seat_id=...)`
   - 本席位自己的历史：逐字一行一条（带双身份 `席位条目 seat.x:O1 · 出处编号 E12`）；
   - 其它席位：压成一行点名 `seat.permissions（3 条）、seat.export（2 条）`。
2. **可引用编号补齐**：`_seat_known_eids(known_eids, previous, project_memory, observations_index, ledger)`
   - 基础来自文档窗口 + claims + 已答 + 材料；
   - 再补"本席位上一趟引用过的 / 记忆里的 / 观察索引里的"——这些看得见，不补会被误杀。
3. **渲染 allowed_eids**：一行 `E1、E3、E7…`。

> 纪律：**看得见才可引用**，不是"账本里有就随便引"。

---

## 三、第 2 步：Agent 拼提示词并调模型

`application/agents/seat.py::SeatReviewer.review`：

```python
outcome = await self._call(
    slots={
        "seat_title": seat.title,          # 「状态机与流转」
        "seat_focus": seat.focus,          # 「对象有哪些状态、谁能改…」
        "document_state": document_state,
        "claims": claims,
        "opinions_so_far": previous,
        "answered": answered,
        "project_memory": project_memory,
        "project_context": project_context,
        "observations_index": observations_index,
        "external_material": external_material,
        "allowed_eids": allowed_eids,
        "validation_error": validation_error,   # 重装时才有内容
    },
    metadata={"seat_id": seat.seat_id, "round_id": ...},
    packet_id=self._make_packet_id(run_id, seat.seat_id, slot=f"p{pass_index}a{attempt}"),
    run_id=..., produced_by=seat.seat_id,
)
```

### `call_structured` 里发生什么

1. **瘦 schema**：`model_json_schema(schema_generator=_LeanSchemaGenerator)`；
2. **渲染模板**：静态块（schema/硬规矩）在前，动态在后——前缀缓存；
3. **调网关**：`ModelRequest(purpose, messages, response_schema, metadata={trace_id})`；
4. **补壳 + 归一化**：`load_shell`（整包数组补对象）→ `parse_lenient_from`（收 null/单元素/默认值/截断/摘非对象）；
5. **装信封**：`Envelope(packet_id, run_id, kind, produced_by, basis, payload, packet, overflow, discarded)`。

---

## 四、第 3 步：报文 → 领域对象（`review_from_packet`）

三条规则都用真跑事故换来的：

1. **空意见判死**：既没 opinions 也没 basis → `PacketParseError`；
2. **有意见没 basis**：标注"（模型未说明读了什么…）"后继续；
3. **没依据**：`basis_note` 写明"按纯专业判断处理，草案里会归到『它提议的』"——不伪装成有依据。

**引用校验**：

```python
raw_refs = [answer_eids.get(ref, ref) for ref in draft.evidence_refs]  # q3 → E7
if lenient:
    resolved = resolve_refs_lenient(raw_refs, known=seat_known, ...)   # 摘掉不认识的
else:
    refs = resolve_evidence_refs(raw_refs, known=seat_known, ...)      # 抛错重装
```

`Opinion` 构造还过领域校验：`form=judgment` 无 refs → `AGENT_PROPOSED`；`form=question` → 不进账本（会变成题）。

---

## 五、第 4 步：重试环（协调者）

```python
for attempt in 1..2:
    outcome = await reviewer.review(..., validation_error=..., lenient=(attempt == 2))
    except PacketParseError:
        if attempt == 2: raise
        validation_error = repair_note(error); continue
    if outcome.discarded and attempt < 2: 重装（"第 2 条不是对象"）
    if outcome.overflow and attempt < 2:  重装（"你给了 13 条，上限 12"）
    break
```

`repair_note` 只给"错在哪 + 怎么改"，不回喂错误原串。

最后一次 lenient：引用不存在的编号 → 摘掉 + `SalvagedRef(local_id, dropped)`。

---

## 六、第 5 步：落库（每席位一个事务）

```python
with self._uow:
    round_ = self._rounds.get_for_update(round_id)     # 重读
    if round_.seat_round_count != pass_index: return   # 趟已翻页
    if review.seat_id in round_.skipped_seats: ...     # 用户跳过了
    if 同席同趟已交回: return
    round_.attest(review, packet_id=envelope.packet_id)
    round_.attach_web_requests(...)                    # 只挂载，不执行
    round_.note_dropped(_truncation_items(...))        # 超限留痕
    self._round_writer.save(round_)
```

**为什么每席位一个事务**：一个席位挂了不影响别人已交回的；崩溃后只补 `pending_seats`。

**汇合点发号**：所有席位交回后 `EvidenceAssigner.assign_opinions` 统一发 E 号（幂等：同轮同席位同 `local_id` 复用第一次的号）。

---

## 七、同一套骨架的三种变体

### 变体 A：整合者（一包两用 + 两段式）

- 一次调用返回 `IntegrationPacket`：可能只有题、只有提案、或都有；
- 第一段：报文校验（2 次尝试）；
- **第二段：归因补交代**——小调用问"哪些意见你没采用"，并回原报文，不重写整包；
- 装配是**纯函数**（`assembly.assemble`），可离线测。

### 变体 B：记忆整理（fail-open）

- `MemoryCurator` 挂在整合之后：成功 → `memory_proposals`；失败 → **草案照出**，只留一行痕；
- 因为"记忆是旁路能力，不是交付的一部分"。

### 变体 C：研究（agentic 工具循环）

- 不是单发 JSON，而是 `run_tool_loop`：模型自己决定搜什么、抓哪个 URL；
- 循环结束拿 brief → 再用 `researcher` 做一次结构化综合（结论 + 开放问题，必须点名 S1..S5）；
- 落库**全有或全无**：零来源/综合失败/形状错都不留孤儿。

---

## 八、被要求描述"一次调用的实际内容"时

> 一次席位调用：身份（你是状态机席位）→ 静态块（schema、硬规矩）→ 本轮主张（带 E 编号）→ 历史意见（指针式）→ 当前文档 → 项目上下文 → 观察索引 → 已答题 → 记忆 → 材料 → 可引用编号 → 输出要求。
>
> 模型返回 `SeatPacket`：`basis` + `opinions[]`（local_id / form / about / claim / because / evidence_refs）+ `web_requests[]`。
>
> 校验每条 opinion 的引用能落回 `allowed_eids`，然后 `Round.attest` 存进聚合，汇合点发 E 号。

---

## 九、代码位置（按调用顺序）

1. `application/use_cases.py::RunSeatRound._review_one`
2. `application/context.py::render_prior_opinions`
3. `application/agents/seat.py::SeatReviewer.review`
4. `harness/agents/agent.py::Agent._call`
5. `harness/model/structured.py::call_structured`
6. `harness/model/providers/litellm.py::LiteLLMGateway.complete`
7. `harness/model/normalize.py::load_shell / parse_lenient_from`
8. `application/agents/seat.py::review_from_packet`
9. `application/evidence_refs.py::resolve_evidence_refs / resolve_refs_lenient`
10. `domain/services/assigner.py::assign_opinions`

---

## 十、可能的追问

**Q：为什么 Agent 不自己重试？**
A：重试与事务、留痕、attest 耦合；不同 Agent 策略不同。Agent 只做"一次调用 + 解析"。

**Q：为什么 `review_from_packet` 不放在 pydantic 校验里？**
A：pydantic 只管形状；"空意见必须给理由""引用必须落回账本"是领域规则，要报成 `PacketParseError` 走重装。

**Q：`packet_slot` 干什么？**
A：信封身份的一部分：`p{趟}a{第几次}`。重试得到不同 packet_id，但幂等键仍是 `round + 席位 + local_id`，不会重复发号。

**Q：`about` 和 `claim` 的区别？**
A：`about` 是"关于什么"（主题），`claim` 是"结论"。整合者用 about 生成题目标题，用 claim 生成草案正文。
