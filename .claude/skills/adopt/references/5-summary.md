# /adopt — 阶段 5：展示摘要并请求写入

> 属于 `/adopt` 的一部分。`SKILL.md` 说明了何时读取本文件；它所解析的设置以及其后续标题下的规则在此仍然适用。

## 阶段 5：展示摘要并请求写入

在写入之前展示一份简洁的摘要：

```
## Adoption Audit Summary
Phase detected: [phase]
Engine: [configured / NOT CONFIGURED]
GDDs audited: [N] ([X] fully compliant, [Y] with gaps)
ADRs audited: [N] ([X] fully compliant, [Y] with gaps)
Stories audited: [N]

Gap counts:
  BLOCKING: [N] — template skills will malfunction without these fixes
  HIGH:     [N] — unsafe to run /create-stories or /story-readiness
  MEDIUM:   [N] — quality degradation
  LOW:      [N] — optional improvements

Estimated remediation: [X blocking items × ~Y min each = roughly Z hours]
```

在请求写入之前，展示一份**缺口预览**：
- 将每个 BLOCKING 缺口列为一行项目符号，描述实际问题
  （例如 `systems-index.md: 3 rows have parenthetical status values`、
  `adr-0002.md: missing ## Status section`）。不要只给数量——展示实际条目。
- HIGH / MEDIUM / LOW 仅以数量展示（例如 `HIGH: 4, MEDIUM: 2, LOW: 1`）。

这能让用户在决定写入文件之前有足够的上下文来判断范围。

如果在阶段 1 中检测到先前的采用计划，请添加一条说明：
> "A previous plan exists at `docs/adoption-plan-[prior-date].md`. The new plan will
> reflect current project state — it does not diff against the prior run."

使用 `AskUserQuestion`：
- "Ready to write the migration plan?"
  - "Yes — write `docs/adoption-plan-[date].md`"
  - "Show me the full plan preview first (don't write yet)"
  - "Cancel — I'll handle migration manually"

如果用户选择 "Show me the full plan preview"，请将完整计划作为围栏式 Markdown 代码块输出。然后以相同的三个选项再次询问。

---
