# /adopt — 阶段 7：提供首个行动

> 属于 `/adopt` 的一部分。`SKILL.md` 说明了何时读取本文件；它所解析的设置以及其后续标题下的规则在此仍然适用。

## 阶段 7：提供首个行动

写完计划后，不要就此停下。挑选优先级最高的单个缺口，并使用 `AskUserQuestion` 提议立即处理它。选择第一个适用的分支：

**如果阶段 2g 发现了一个需要迁移的 v1.0 项目：** 提供那里所述的转换器运行 — 报告试运行列出的内容，并询问“我可以运行转换器吗？它会写入 `project.yaml` 和 `production/migration-report.md`。”其他所有修复都通过它读取配置，因此它排在第一位。

**如果 systems-index.md 中存在带括号的状态值：**
使用 `AskUserQuestion`：
- “最紧急的修复是 `systems-index.md` — [N] 行带有带括号的状态值（例如 `Needs Revision (see notes)`），这些值现在会破坏 /gate-check、/create-stories 和 /architecture-review。我可以就地修复这些。”
  - “立即修复 — 编辑 systems-index.md”
  - “我自己来修复”
  - “完成 — 把计划留给我就行”

**如果 ADR 缺少 `## Status`（且没有带括号的问题）：**
使用 `AskUserQuestion`：
- “最紧急的修复是为 [N] 个 ADR 添加 `## Status`：[列出文件名]。没有它，/story-readiness 会静默通过所有 ADR 检查。从 [第一个受影响的文件名] 开始？”
  - “是 — 现在为 [第一个受影响的文件名] 补上”
  - “逐个补上全部 [N] 个 ADR”
  - “我自己来处理 ADR”

**如果 GDD 缺少验收标准（且上述没有阻塞性问题）：**
使用 `AskUserQuestion`：
- “最紧急的缺口是 [N] 个 GDD 缺少验收标准：[列出文件名]。没有它们，/create-stories 无法生成故事。从 [优先级最高的 GDD 文件名] 开始？”
  - “是 — 现在为 [GDD 文件名] 添加验收标准”
  - “逐个处理全部 [N] 个 GDD”
  - “我自己来处理 GDD”

**否则，如果仍存在任何 BLOCKING 或 HIGH 缺口**（上述分支均未提及的缺口 — 例如缺少 TR 注册表）：
使用 `AskUserQuestion`：
- “最紧急的剩余缺口是 [计划中第一个 BLOCKING 或 HIGH 项] — [用一行说明它会破坏什么]。现在开始处理它？”
  - “是 — 开始处理 [项]”
  - “先给我看看那个计划项”
  - “完成 — 把计划留给我就行”

**如果不存在 BLOCKING 或 HIGH 缺口：**
使用 `AskUserQuestion`：
- “没有阻塞性缺口 — 此项目与模板兼容。接下来做什么？”
  - “带我了解中优先级的改进项”
  - “运行 /project-stage-detect 进行更全面的健康检查”
  - “完成 — 我会按自己的节奏处理计划”

> **采用计划已保存至 `docs/adoption-plan-[date].md`。** 你可以随时重新运行 `/adopt`，在完成各项后重新检查剩余缺口。

---
