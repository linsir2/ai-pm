# PM Studio 面试准备包（14 篇）

> 目标：下午面试前 1 小时能扫完，被追问时能回到代码细节。
> 建议顺序：**00 → 01 → 04 → 03 → 05 → 12**，其余按面试官方向翻。

| 篇 | 内容 | 什么时候看/用 |
|---|---|---|
| [00-导览与口播稿](computer:///workspace/interview-prep/00-导览与口播稿.md) | 60 秒 / 3 分钟口播、数字速查表 | **先看这篇**，建立总叙事 |
| [01-项目全景与主闭环](computer:///workspace/interview-prep/01-项目全景与主闭环.md) | 痛点、主闭环、四条不变式、为什么做 | "介绍下你的项目" |
| [02-架构分层与守卫](computer:///workspace/interview-prep/02-架构分层与守卫.md) | 六层、依赖规则、18 个守卫、为什么不用微服务 | "架构怎么设计的" |
| [03-编排层](computer:///workspace/interview-prep/03-编排层.md) | LangGraph 状态图、Round 聚合、lease、恢复、三个 Runner | "多 Agent 怎么编排 / 挂了怎么办" |
| [04-Agent 体系](computer:///workspace/interview-prep/04-Agent体系.md) | **重点**：11 个 Agent、信封、三档归一化、失败分类、agentic 循环、MCP | Agent 专场 |
| [04b-Agent 单次调用代码走读](computer:///workspace/interview-prep/04b-Agent单次调用代码走读.md) | 以席位为例，从输入到落库的完整调用链 | "挑一个 Agent 讲一遍" |
| [05-归因系统](computer:///workspace/interview-prep/05-归因系统.md) | 八类出处、E 编号、known_eids、可追溯、补交代 | "怎么防幻觉 / 怎么可追溯" |
| [06-受控写入与版本](computer:///workspace/interview-prep/06-受控写入与版本.md) | Proposal、唯一写入路径、乐观基线、版本/diff/回滚 | "AI 凭什么不能直接写" |
| [07-RAG 检索与上下文预算](computer:///workspace/interview-prep/07-RAG检索与上下文预算.md) | pg_search BM25、pgvector、凸组合、预算与投影、评测数字 | "检索怎么做的 / 效果" |
| [08-记忆层与上下文工程](computer:///workspace/interview-prep/08-记忆层与上下文工程.md) | 五层记忆、M6 硬约束、−48%/−78% 裁剪 | "多轮上下文怎么管" |
| [09-工程化与安全可观测](computer:///workspace/interview-prep/09-工程化与安全可观测.md) | 部署、PG/PgBouncer/Redis、argon2、限流、留样、混沌 | "这是不是玩具" |
| [10-全链路数据流](computer:///workspace/interview-prep/10-全链路数据流.md) | 一次输入从 HTTP 到版本的完整时序 + 表清单 | "走一遍完整流程" |
| [11-简历逐条核对](computer:///workspace/interview-prep/11-简历逐条核对.md) | 每条简历 → 代码证据 → 答法 → 坑 | **面试前 10 分钟** |
| [12-面试拷打与应答](computer:///workspace/interview-prep/12-面试拷打与应答.md) | 40 个高压问题 + 反问清单 + 白板顺序 | 自测 / 临场 |

---

## 三个"必须记住"的锚点

1. **一句话**：多 Agent 受控文档工作台——AI 只出草案，人确认才写入，每条内容可追溯。
2. **一张图**：输入 → 复述 → 席位 fan-out/fan-in → 问卷/草案 → 确认 → 版本。
3. **一个数字**：两轮闭环 14 次调用 0 失败；检索词面 r5 .889 / 改述 .929。

## 面试前 5 分钟 checklist

- [ ] 能不看稿说完 00 篇的 60 秒口播
- [ ] 能说出四条不变式 + 各一个代码落点
- [ ] 能解释"为什么图不挂 checkpointer"
- [ ] 能解释"三档归一化"和"七类失败分类"
- [ ] 能解释"known_eids 为什么不是全账本"
- [ ] 记得 eval 是 **11 条**（简历写 10 是笔误）
- [ ] 准备 2 个反问
