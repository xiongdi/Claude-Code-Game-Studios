# /design-system — 阶段 3：创建文件骨架

> 属于 `/design-system` 的一部分。`SKILL.md` 说明了何时阅读本文件；它所解析的设置以及其后续标题下的规则在此仍然适用。

## 3. 创建文件骨架

**本文件内容：**

- 在已解析的层级下需要搭建哪些章节
- GDD 骨架
- 写入文件，然后更新会话状态

一旦用户确认，**立即**创建带有空章节标题的 GDD 文件。这确保增量写入有目标可写。

**仅搭建已解析层级所要求的章节**（§1）：在 `standard` 层级下，省略 Player Fantasy 和 Tuning Knobs（并且仅当系统未定义任何数值规则时才省略 Formulas——见 §1；类别只是提示，而非判断依据）；在 `full` 层级下，搭建全部 8 个章节。
**仅跳过 §1 指明要省略的章节**——不要为这些章节留下空的 `[To be designed]` 占位符。模板中的其他每个章节都要连同其占位符一起搭建，包括 §4 尚未决定的那些章节。
本句仅约束上述三种层级省略（Player Fantasy、Tuning Knobs，以及不存在数值规则时的 Formulas），别无其他：它不是因为某个章节看起来可选就将其删去的许可，而且 §4 无法填充 §3 从未创建的章节。

使用 `.claude/docs/templates/game-design-document.md` 中的模板结构：

```markdown
# [System Name]

> **Status**: In Design
> **Author**: [user + agents]
> **Last Updated**: [today's date]
> **Last Verified**: [today's date]
> **Implements Pillar**: [from context]

## Summary

[To be designed]

> **Quick reference** — Layer: `[Foundation | Core | Feature | Presentation]` · Priority: `[MVP | Vertical Slice | Alpha | Full Vision]` · Key deps: `[System names or "None"]`

## Overview

[To be designed]

## Player Fantasy

[To be designed]

## Detailed Design

### Core Rules

[To be designed]

### States and Transitions

[To be designed]

### Interactions with Other Systems

[To be designed]

## Formulas

[To be designed]

## Edge Cases

[To be designed]

## Dependencies

[To be designed]

## Tuning Knobs

[To be designed]

## Visual/Audio Requirements

[To be designed]

## Game Feel

[To be designed]

## UI Requirements

[To be designed]

## Cross-References

[To be designed]

## Acceptance Criteria

[To be designed]

## Open Questions

[To be designed]
```

询问：“我可以在 `design/gdd/[system-name].md` 创建骨架文件吗？”

如果用户拒绝：停止并给出以下消息：
> “Verdict: **BLOCKED** — 已拒绝创建骨架。没有骨架文件，设计会话无法继续，因为所有后续阶段都以它为基础。准备好创建文件时，请重新运行 `/design-system [system]`。”
不要继续进入 Section A。

写入后，更新 `production/session-state/active.md`：
- 使用 Glob 检查该文件是否存在。
- 如果它**不存在**：使用 **Write** 工具创建它。绝不要对可能不存在的文件尝试 Edit。
- 如果它**已存在**：使用 **Edit** 工具更新相关字段。

文件内容：
- Task: Designing [system-name] GDD
- Current section: Starting (skeleton created)
- File: design/gdd/[system-name].md

---
