---
name: quick-design
description: "Lightweight spec for small changes — tuning adjustments, minor mechanics. Embeds directly into stories; skips full GDD."
argument-hint: "[brief description of the change]"
user-invocable: true
allowed-tools: Read, Glob, Grep, Write, Edit, AskUserQuestion, Bash(bash "*/.claude/skills/quick-design/../../hooks/yaml-helper.sh" resolve_config *)
model: sonnet
---

!`bash "${CLAUDE_SKILL_DIR}/../../hooks/yaml-helper.sh" resolve_config --keys automation,workflow`



# 快速设计

这是针对不需要完整 GDD 的变更的**轻量级设计路径**。
通过 `/design-system` 编写完整 GDD 是重量级路径。对于大约一周以内的实现工作——调参调整、细微的行为调整、对现有系统的小幅补充，或小到不值得编写完整文档的独立功能——请使用本技能。大多数调整只需数小时；一周的上限是“新小型系统”的界限（见下方分类）。

**输出：** `design/quick-specs/[name]-[date].md`

**何时运行：** 当某项变更小到不适合 `/design-system`，但又重要到不能在没有书面理由的情况下实现时，随时运行。

---

每次 `AskUserQuestion` 调用都遵循 `.claude/docs/automation-modes.md`
（协作模式始终询问 · 引导模式仅重大事项询问 · 自主模式记录并继续；
`automation_always_ask` 类别始终提示）。

## 1. 对变更进行分类

首先，读取参数并确定此变更属于哪个类别：

- **调参（Tuning）**——更改现有系统中的数值或平衡值，不产生行为变化（最精简的路径）。示例：“将跳跃高度从 5 单位提高到 6 单位”、“将敌人巡逻速度降低 10%”。
- **微调（Tweak）**——对现有系统的小幅行为变更，不引入新的状态、分支或系统。示例：“让冲刺在第 1 帧无敌”、“允许连招取消进入翻滚”。
- **补充（Addition）**——向现有系统添加一个小机制，可能引入 1-2 个新状态或交互。示例：“为格挡机制添加招架窗口”、“为普通攻击添加蓄力变体”。
- **新小型系统（New Small System）**——一个独立功能，小到没有现有 GDD，且实现工作量大约在一周以内。示例：“成就弹窗系统”、“简单的昼夜视觉循环”。

如果该变更不符合这些类别——它引入了一个具有显著跨系统依赖的新系统、需要超过一周的实现工作，或从根本上改变现有系统的核心规则——请停止并重定向到 `/design-system`。结论：**已重定向**——对此变更使用 `/design-system`。

如果没有参数，请让用户描述该变更（纯文本提示），然后使用上述标准对其进行分类。

使用 `AskUserQuestion` 呈现推断出的分类：
- 提示：“我已将其归类为 **[推断类型]**——[简要理由]。这样正确吗？”
- 选项：
  - `[A] 是——[推断类型] 正确`
  - `[B] 调参——仅更改数值或平衡值`
  - `[C] 微调——对现有系统的小幅行为变更`
  - `[D] 补充——向现有系统添加一个小机制`
  - `[E] 新小型系统——独立功能，工作量一周以内`
  - `[F] 这太大了——将我重定向到 /design-system`

如果选择 [F]：停止。结论：**已重定向**——对此变更使用 `/design-system`。
否则：继续使用所选类型。

---

## 2. 上下文扫描

在起草任何内容之前，先阅读相关上下文。按章节阅读 GDD 和系统索引：使用 Grep 工具查找所需的标题（模式 `^#`，内容模式），并使用 offset 和 limit 读取这些范围。

- 在 `design/gdd/` 中搜索与此变更最相关的 GDD。阅读此变更会影响的章节。如果没有 GDD 涵盖此系统——通常在 `workflow: minimal` 下就是这种情况，此时 `design/game-brief.md` 和故事就是设计记录——则改为阅读简报中关于它的行以及此变更涉及的故事，报告“没有 [系统] 的 GDD——使用简报和 [故事路径]”，并将简报作为规范的 GDD 参考。
- 检查 `design/gdd/systems-index.md` 是否存在。如果存在，阅读它以了解此系统在依赖图中的位置以及它属于哪个层级。如果不存在，注明“未找到系统索引——跳过依赖层级检查。”并继续。
- 检查 `design/quick-specs/` 中是否有任何先前涉及此系统的快速规范——避免与之矛盾。
- 如果这是调参变更，还要检查 `assets/data/`（Web 游戏中的 `data/config.json`）中保存相关数值的数据文件，并在规范中写入该文件的路径以替代 `assets/data/[file]`。

报告发现的内容：“在 [路径] 找到 GDD。相关章节：[章节名称]。此系统的先前快速规范：[每个路径，以及它与本变更一致还是冲突——或“无”]。”即使先前规范一致也要指出其名称——仅说“无冲突”与“无先前规范”读起来是一样的。

---

## 3. 起草快速设计规范

根据变更类别使用适当的规范格式。

### 对于调参变更

生成单个表格：

```markdown
# Quick Design Spec: [Title]

**Type**: Tuning
**System**: [System name]
**GDD Reference**: `design/gdd/[filename].md` — Tuning Knobs section
**Date**: [today]

## Change

| Parameter | Old Value | New Value | Rationale |
|-----------|-----------|-----------|-----------|
| [param]   | [old]     | [new]     | [why]     |

## Tuning Knob Mapping

Maps to GDD Tuning Knob: [knob name and its documented range].
New value is [within / at the edge of / outside] the documented range.
[If outside: explain why the range should be extended.]

## Acceptance Criteria

- [ ] [Parameter] reads [new value] from `assets/data/[file]`
- [ ] Behavior difference is observable in [specific context]
- [ ] No regression in [related behavior]
```

### 对于微调和补充变更

```markdown
# Quick Design Spec: [Title]

**Type**: [Tweak / Addition]
**System**: [System name]
**GDD Reference**: `design/gdd/[filename].md`
**Date**: [today]

## Change Summary

[1-2 sentences describing what changes and why.]

## Motivation

[Why is this change needed? What player experience problem does it solve?
Reference the relevant MDA aesthetic or player feedback if applicable.]

## Design Delta

Current GDD says (quoting `design/gdd/[filename].md`, [section]):

> [exact quote of the relevant rule or description]

This spec changes that to:

[New rule or description, written with the same precision as a GDD Detailed
Rules section. A programmer should be able to implement from this text alone.]

## New Rules / Values

[Full unambiguous statement of the replacement content. If this introduces
new states, list them. If it introduces new parameters, define their ranges.]

## Affected Systems

| System | Impact | Action Required |
|--------|--------|-----------------|
| [system] | [how it is affected] | [update GDD / update data file / no action] |

## Acceptance Criteria

- [ ] [Specific, testable criterion 1]
- [ ] [Specific, testable criterion 2]
- [ ] [Specific, testable criterion 3]
- [ ] No regression: [the original behavior this must not break]

## GDD Update Required?

[Yes / No]
[If yes: which file, which section, and what the update should say.]
```

### 对于新小型系统变更

使用精简的 GDD 结构。仅包含直接必要的章节——除非系统特别需要，否则跳过玩家幻想、完整公式和边缘情况。

```markdown
# Quick Design Spec: [Title]

**Type**: New Small System
**Scope**: [1-2 sentence description of what this system does and doesn't do]
**Date**: [today]
**Estimated Implementation**: [hours]

## Overview

[One paragraph a new team member could understand. What does this system do,
when does it activate, and what does it produce?]

## Core Rules

[Unambiguous rules for the system. Use numbered lists for sequential behavior
and bullet lists for conditions. Be precise enough that a programmer can
implement without asking questions.]

## Tuning Knobs

| Knob | Default | Range | Category | Rationale |
|------|---------|-------|----------|-----------|
| [name] | [value] | [min–max] | [feel/curve/gate] | [why this default] |

All values must live in `assets/data/[appropriate-file].json`, not hardcoded.

## Acceptance Criteria

- [ ] [Functional criterion: does the right thing]
- [ ] [Functional criterion: handles the edge case]
- [ ] [Experiential criterion: feels right — what a playtest validates]
- [ ] [Regression criterion: does not break adjacent system]

## Systems Index

This system is not currently in `design/gdd/systems-index.md`.
[If it should be added: suggest which layer and priority tier.]
[If it is too small to track: state "This system is below systems-index
tracking threshold — quick spec is sufficient."]
```

---

## 4. 批准与归档

向用户完整呈现草稿。然后使用 `AskUserQuestion`：
- 提示：“这是快速设计规范草稿。你希望如何继续？”
- 选项：
  - `[A] 批准——按所示内容写入`
  - `[B] 修订——我会描述要更改的内容`
  - `[C] 这变得太大了——改为重定向到 /design-system`

如果选择 [B]：收集所请求的更改，修订草稿，并重新呈现此控件。
如果选择 [C]：停止。结论：**已重定向**——对此变更使用 `/design-system`。

如果选择 [A]：询问“我可以将此快速设计规范写入
`design/quick-specs/[kebab-case-title]-[YYYY-MM-DD].md` 吗？”

在文件名中使用今天的日期。标题应为变更的 kebab-case 描述
（例如 `jump-height-tuning-2026-03-10`、
`parry-window-addition-2026-03-10`）。

如果同意，若 `design/quick-specs/` 目录不存在则创建它，然后写入文件。

如果需要更新 GDD（在规范中标记），请在写入快速规范后单独询问：

“此规范修改了 [系统名称] 中的规则。我可以更新
`design/gdd/[filename].md`——具体是 [章节名称] 章节吗？”

在询问之前展示将要更改的确切文本（旧 vs. 新）。未经明确批准，不要进行 GDD 编辑。

---

## 5. 交接

写入文件后，输出：

```
Quick Design Spec written to: design/quick-specs/[filename].md
Type: [Tuning / Tweak / Addition / New Small System]
System: [system name]
GDD update: [Required — pending approval / Applied / Not required]

Next step: This spec is ready for `/story-readiness` validation before
implementation (at `workflow: minimal`, go straight to `/dev-story`). Reference this spec in the story's GDD Reference field.
```

### 流水线说明

结论：**完成**——快速设计规范已写入，可供实现。

快速设计规范按设计**绕过** `/design-review` 和 `/review-all-gdds`。
它们适用于小型、低风险、范围明确的变更，此时完整审查流水线的成本超过变更本身的风险。

如果以下任一情况为真，请重定向到完整流水线：
- 该变更添加了一个应纳入系统索引的新系统
- 该变更显著改变了跨系统行为或系统与其他系统的契约
- 该变更引入了影响游戏 MDA 美学平衡的新的面向玩家的机制
- 实现工作可能超过一周

在这些情况下：“此变更已超出快速规范的范围。我建议使用 `/design-system` 为此编写完整 GDD。”

---

## 推荐的后续步骤

- 运行 `/story-readiness [story-path]` 在实现开始前验证故事（在 `rigor: minimal` 时跳过——直接使用 `/dev-story`）——在故事的 GDD Reference 字段中引用此规范
- 故事通过就绪检查后，运行 `/dev-story [story-path]` 进行实现
- 如果变更比预期更大，运行 `/design-system [system-name]` 改为编写完整 GDD
