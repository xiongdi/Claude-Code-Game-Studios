> 门禁定义。生成技能会将此文件的路径传递给主管代理；由该 AGENT 读取它——父会话不应读取。

# TD-ARCHITECTURE — 架构签核

代理：`technical-director` | 模型层级：Opus | 领域：架构、引擎风险、性能

**触发条件**：在主架构文档起草完成后（`/create-architecture` 第 7 阶段），以及任何重大架构修订之后

**需传递的上下文**：
- 架构文档路径（`docs/architecture/architecture.md`）
- 技术需求基线（TR-ID 及数量）
- 带状态的 ADR 列表
- 引擎知识缺口清单

**提示词**：
> “审查这份主架构文档的技术合理性。检查：(1) 基线中的每一条技术需求是否都有对应的架构决策覆盖？(2) 所有 HIGH 风险的引擎领域是否都已明确处理，或被标记为待解决问题？(3) API 边界是否清晰、最小化且可实现？(4) Foundation 层的 ADR 缺口是否已在实施开始前解决？返回 APPROVE、CONCERNS [列表] 或 REJECT [编码开始前必须解决的阻塞项]。”

**判定结果**：APPROVE / CONCERNS / REJECT
