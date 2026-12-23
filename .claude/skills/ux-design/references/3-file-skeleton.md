# /ux-design — 第 3 节：创建文件骨架

> 属于 `/ux-design` 的一部分。`SKILL.md` 说明了何时阅读本文件；它所解析的设置以及其后续标题下的规则在此仍然适用。

## 3. 创建文件骨架

**本文件内容：**

- UX 规格（界面或流程）的骨架
- HUD 设计的骨架
- 交互模式库的骨架
- 无障碍需求的骨架

一旦用户确认，**立即**创建带有空章节标题的输出文件。这确保增量写入有目标，且工作成果在中断后仍能保留。

询问：“我可以在 `design/ux/[filename].md` 创建骨架文件吗？”——但在 `accessibility` 模式下，路径为 `design/accessibility-requirements.md`（参见第 1 节的模式表；它有意不放在 `design/ux/` 下）。

---

### UX 规格（界面或流程）的骨架

```markdown
# UX Spec: [Screen/Flow Name]

> **Status**: In Design
> **Author**: [user + ux-designer]
> **Last Updated**: [today's date]
> **Journey Phase(s)**: [from context]
> **Platform Target**: [target platforms and input methods from 2h]
> **Template**: UX Spec

---

## Purpose & Player Need

[To be designed]

---

## Player Context on Arrival

[To be designed]

---

## Navigation Position

[To be designed]

---

## Entry & Exit Points

[To be designed]

---

## Layout Specification

### ASCII Wireframe

[To be designed]

### Layout Zones

[To be designed]

### Component Inventory

[To be designed]

### Information Hierarchy

[To be designed]

---

## States & Variants

[To be designed]

---

## Interaction Map

[To be designed]

---

## Data Requirements

[To be designed]

---

## Events Fired

[To be designed]

---

## Transitions & Animations

[To be designed]

---

## Input Method Completeness Checklist

[To be designed]

---

## Accessibility

[To be designed]

---

## Localization Considerations

[To be designed]

---

## Acceptance Criteria

[To be designed]

---

## Open Questions

[To be designed]
```

---

### HUD 设计的骨架

```markdown
# HUD Design

> **Status**: In Design
> **Author**: [user + ux-designer]
> **Last Updated**: [today's date]
> **Platform Targets**: [target platforms and input methods from 2h]
> **Template**: HUD Design

---

## HUD Philosophy

[To be designed]

---

## Information Architecture

### Full Information Inventory

[To be designed]

### Categorization

[To be designed]

---

## Layout Zones

[To be designed]

---

## HUD Element Specifications

[To be designed]

---

## HUD States by Gameplay Context

[To be designed]

---

## Information Hierarchy

[To be designed]

---

## Visual Budget

[To be designed]

---

## Feedback & Notification Systems

[To be designed]

---

## Platform Adaptation

[To be designed]

---

## Accessibility

[To be designed]

---

## Tuning Knobs

[To be designed]

---

## Acceptance Criteria

[To be designed]

---

## Open Questions

[To be designed]
```

---

### 交互模式库的骨架

```markdown
# Interaction Pattern Library

> **Status**: In Design
> **Author**: [user + ux-designer]
> **Last Updated**: [today's date]
> **Template**: Interaction Pattern Library

---

## Overview

[To be designed]

---

## Pattern Catalog

[To be designed]

---

## Patterns

[Individual pattern entries added here as they are defined]

---

## Gaps & Patterns Needed

[To be designed]

---

## Open Questions

[To be designed]
```

---

### 无障碍需求的骨架

章节列表与 `.claude/docs/templates/accessibility-requirements.md` 保持一致——如果模板增加或删除了某个章节，此骨架随之调整，而不是反过来。

```markdown
# Accessibility Requirements

> **Status**: In Design
> **Author**: [user + ux-designer]
> **Last Updated**: [today's date]
> **Template**: Accessibility Requirements

## Accessibility Tier Definition

[To be designed]

---

## Visual Accessibility

[To be designed]

---

## Motor Accessibility

[To be designed]

---

## Cognitive Accessibility

[To be designed]

---

## Auditory Accessibility

[To be designed]

---

## Platform Accessibility API Integration

[To be designed]

---

## Per-Feature Accessibility Matrix

[To be designed]

---

## Accessibility Test Plan

[To be designed]

---

## Known Intentional Limitations

[To be designed]

---

## Audit History

[To be designed]

---

## External Resources

[To be designed]

---

## Open Questions

[To be designed]
```

> **等级承诺是受门禁约束的部分。** `gate-pre-production.md` 要求该文件存在*且已承诺无障碍等级*，而 `gate-production.md` 会检查该等级是否在每个关键界面规格中得到处理。一个等级定义仍为 `[To be designed]` 的骨架虽然满足 glob 匹配，但不满足门禁——请先撰写该章节。

---

写入骨架后，更新 `production/session-state/active.md`，内容为：
- 任务：设计 [界面/流程名称] UX 规格
- 当前章节：开始（已创建骨架）
- 文件：design/ux/[filename].md（或在 `accessibility` 模式下为 `design/accessibility-requirements.md`）

---
