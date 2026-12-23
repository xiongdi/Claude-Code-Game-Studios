# /adopt — 阶段 3：对缺口进行分类并确定优先级

> 属于 `/adopt` 的一部分。`SKILL.md` 指明了何时读取本文件；它所解析的设置以及其后续标题下的规则在此仍然适用。

## 阶段 3：对缺口进行分类并确定优先级

将所有审计中发现的每个缺口归入四个严重程度层级：

**BLOCKING（阻塞）** — 会*立即*导致模板技能在无提示的情况下产生错误结果。
示例：ADR 缺少 Status 字段、systems-index 中括号内的状态值、存在 ADR 时引擎未配置。

**HIGH（高）** — 会导致生成的故事缺少安全检查，或导致基础设施引导失败。
示例：ADR 缺少 Engine Compatibility、GDD 缺少 Acceptance Criteria（无法据此生成故事）、缺少 tr-registry.yaml。

**MEDIUM（中）** — 会降低质量和流水线跟踪能力，但不会破坏功能。
示例：GDD 缺少 Tuning Knobs 或 Formulas 章节、故事缺少 TR-ID、缺少 sprint-status.yaml。

**LOW（低）** — 属于锦上添花但并非紧急的追溯性改进。
示例：故事缺少 Manifest Version 标记、GDD 缺少 Open Questions 章节。

统计每个层级的缺口总数。如果 BLOCKING 和 HIGH 缺口均为零：报告该项目与模板兼容，仅剩建议性改进。

---
