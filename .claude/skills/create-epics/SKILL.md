---
name: create-epics
description: "Turns the GDDs and architecture into epics, one per architectural module. Use when the user wants to break the game into epics or plan the work before writing stories. Not for splitting one epic into stories."
argument-hint: "[system-name | layer: foundation|core|feature|presentation | all] [--review full|lean|solo]"
user-invocable: true
allowed-tools: Read, Glob, Grep, Write, Edit, Agent, AskUserQuestion, Bash(bash "*/.claude/skills/create-epics/../../hooks/yaml-helper.sh" resolve_config *), Bash(bash .claude/scripts/gdd-structure-check.sh*), Bash(bash .claude/scripts/adr-status.sh*), Bash(bash .claude/scripts/md-section.sh *), Bash(bash .claude/scripts/write-guard.sh overwrite *)
model: sonnet
---

!`bash "${CLAUDE_SKILL_DIR}/../../hooks/yaml-helper.sh" resolve_config --keys review_mode,review_gate,automation,workflow,docs.density,engine_values,system_overrides`

以上已解析——直接使用；`--review` 会覆盖 `review_mode`。无配置块 →
使用 `.claude/docs/config-resolution.md` 中的默认值。

使用提问工具提问。若没有提问工具，则将选项编号列出并结束本轮以等待回答。
被跳过或关闭的提问不算回答：请用纯文本再次提问。

# 创建史诗

史诗是针对一个架构模块的有界工作体：**构建什么**，以及哪些决策约束它。如何构建则留给故事。每进入一个层级时运行一次：在核心层接近完成之前编写的功能层史诗，所描述的设计届时已经发生变化。

**写入：** 每个史诗的 `production/epics/[epic-slug]/EPIC.md` 及其在 `production/epics/index.md` 中的一行，各自在获得自己的同意后写入。
**下一步：** 每个史诗运行 `/create-stories [epic-slug]`。本技能从不编写故事。

提问遵循 `.claude/docs/automation-modes.md`（collaborative 始终提问，guided 在重大选择时提问，autonomous 记录并继续；`automation_always_ask` 类别始终提问）。

检查清单（复制并逐项勾选）：

```
- [ ] Phase 1: scope and tier
- [ ] Phase 2: inputs loaded and reported
- [ ] Phase 3: each epic shown, "Shall I create Epic: …?" asked one at a time
- [ ] Phase 4: producer review run, or its skip noted
- [ ] Phase 5: each EPIC.md and index row written after its own yes
- [ ] Phase 6: closing block printed
```

## 阶段 1：范围与层级

技能名之后输入的文本，去掉任何 `--review <mode>` 对：

- `all`：所有系统，按层级顺序。
- `layer: foundation`（或 `core`、`feature`、`presentation`）：仅该层级。
- 系统名称：仅该系统。
- 无内容：若请求本身的措辞指明了层级或系统（"foundation 和 core"），则使用该措辞；否则询问"您希望为哪个层级或系统创建史诗？"

**层级。** 项目的 `workflow` 值决定所需内容（阶段 2）。每个在范围内的系统自身的 GDD 门槛来自其 `system_overrides` 行（若有）。

**在 `minimal` 层级，先告知用户：** 此步骤在该层级是可选的，因为 `/create-stories` 会自行从 `design/game-brief.md` 构建史诗。然后在他们要求创建史诗时继续。

## 阶段 2：加载输入

### `minimal`：简报

读取 `design/game-brief.md`。不存在：停止，"没有 `design/game-brief.md`——请先运行 `/start` 或 `/brainstorm`。" 绝不索要 GDD、系统索引、架构文档、ADR、TR 注册表或控制清单，也绝不先让用户去运行 `/design-system`、`/map-systems` 或 `/create-architecture`：该层级按设计就没有这些。

先逐字报告：

```
Loaded: design/game-brief.md · engine [name version from the engine_values line]
At minimal this step is optional: /create-stories builds the epic from the brief by itself.
```

史诗来自简报的 Features 列表（旧版简报中为 MVP），按其 **Build order** 排列。简短的简报就是一个史诗，其 slug 取自简报的工作标题（即未输入任何内容时 `/create-stories` 使用的 slug）。当用户要求对工作进行分组时，为每组一同交付的功能创建一个史诗。每个史诗都要说明其 slug，因为 `/create-stories` 需要输入它。

### `standard` 和 `full`：设计与架构

1. **系统 GDD。** `bash .claude/scripts/gdd-structure-check.sh` 会列出每个系统 GDD；游戏概念、系统索引、支柱、交叉评审及其他非系统文档已为您排除。其数量为 **N**。N 为 0：停止，"在 `design/gdd/` 中未找到系统 GDD——请先运行 `/design-system`。"
2. **范围内的内容。** 每个 GDD 的 `## Summary` 快速参考给出其层级和优先级。没有 Summary 的 GDD（较旧的 GDD 早于该节）从 `design/gdd/systems-index.md` 获取其层级。绝不要把缺失的 `## Summary` 当作缺失的系统：它绝不会将系统移出范围。
3. **架构。** `docs/architecture/architecture.md` 在两个层级都是必需的：缺失则停止，提示"没有 `docs/architecture/architecture.md`——请先运行 `/create-architecture`。" 绝不臆造模块边界。
4. **仅针对范围内的系统**，按节读取，绝不整篇读取：
   - 每个 GDD 的 Overview 和 Acceptance Criteria
     （`bash .claude/scripts/md-section.sh extract design/gdd/<file>.md "Overview"`）；
   - `bash .claude/scripts/adr-status.sh` 获取每个 ADR 的状态、层级和缺失章节；然后读取覆盖范围内系统的 ADR 的 GDD Requirements Addressed、Decision 和 Engine Compatibility 章节；
   - `docs/architecture/tr-registry.yaml`：其中 `system:` 为范围内系统的条目；
   - 控制清单的 `Manifest Version` 行（`standard` 层级若存在则读取，`full` 层级必需）；
   - `docs/engine-reference/<engine>/VERSION.md` 获取引擎的风险等级。

在定义任何内容之前报告，并给出真实状态：

```
Loaded: [N] system GDDs, [n] in scope ([names]) · [M] ADRs ([A] Accepted, [P] Proposed) · manifest v[date | absent] · engine [name version from the engine_values line]
```

在 `full` 层级，每个范围内的 GDD 需要全部 8 个章节和 Approved 状态，且 TR 注册表和控制清单为必需。在 `standard` 层级，GDD 需要其 5 个必需章节，且仅预期关键（Foundation 层）ADR。

## 阶段 3：定义每个史诗，一次询问一个

按层级处理：Foundation，然后 Core、Feature、Presentation；同一层级内按系统索引顺序（`minimal` 层级按简报的 Build order）。对每个系统，其模块来自 `architecture.md`（`minimal` 层级为简报的功能组）。

**需求覆盖**（`minimal` 层级除外）。系统的每个 TR-ID：

- 当有 **Accepted** ADR 处理它时，为**已覆盖**；
- 否则为**未追踪**。仅由 `Proposed`（或任何其他状态）ADR 处理的需求属于未追踪，绝不算已覆盖：其行显示 `❌ No ADR (ADR-NNNN Proposed)`，以便 `/create-stories` 仍能看到该 ADR 并阻塞其故事。

未追踪的需求列在 **Untraced Requirements** 下。下方的 ⚠️ 警告在 `full` 层级针对每个未追踪需求，在 `standard` 层级仅针对未追踪的 Foundation 层需求；`standard` 层级其他任何未追踪需求仅作为信息列出，不加警告。

```
## Epic: [System Name]
**Layer**: [Foundation | Core | Feature | Presentation]
**GDD**: design/gdd/[file].md   (at minimal: design/game-brief.md, Features [list])
**Architecture Module**: [module]
**Governing ADRs**: [Accepted ADRs, or "none"]
**Engine Risk**: [LOW | MEDIUM | HIGH — the highest among governing ADRs, else VERSION.md's]
**Requirements covered by Accepted ADRs**: [n / total]
**Untraced Requirements**: [TR-IDs with why, or "None"]
```

警告（适用时）："⚠️ [system] 中有 [N] 个需求没有 Accepted ADR。其故事将在没有约束性 ADR 的情况下编写，或因 Proposed ADR 而被阻塞。若它们需要决策，请先运行 `/architecture-decision`，或继续并接受该缺口。"

然后**仅针对此史诗**询问："是否创建史诗：[name]？" 选项：是，创建它 / 跳过此史诗 / 暂停——我需要先编写 ADR。仅在得到此回答后才展示并询问下一个史诗。绝不将多个史诗合并到一个问题中。

一个"是"只覆盖它所回答的那个史诗，且仅此一个，即使其措辞针对全部（"全部都要"、"全都继续"）：史诗是见即批准。展示下一个史诗的区块并再次询问，直到范围内每个史诗都已展示并得到回答。

## 阶段 4：制作人评审

读取上方的 `review_gate` 行。`skill-gates=skip`（solo 或 lean）：不调用 agent；在回复和结束块中注明 `PR-EPIC skipped — [Solo | Lean] mode`。
`skill-gates=run`：读取 `references/pr-epic-gate.md` 和 `.claude/docs/director-gates.md`，并在范围内每个史诗定义完毕之后、任何写入之前立即运行。跳过时不要加载它。

## 阶段 5：写入每个史诗

按顺序对用户说"是"的每个史诗：

**已有 `EPIC.md`：** 绝不覆盖它。询问"已有 [name] 的 EPIC.md。原地更新，还是跳过？" 选项：原地更新 / 跳过此史诗。
更新仅编辑本技能拥有的内容（除 Stories 外的头部字段、Overview、Governing ADRs、GDD Requirements、Definition of Done），并保持 `**Stories**` 行和任何 `## Stories` 表格原样：它们由 `/create-stories` 写入，重置它们会使已存在的故事成为孤儿。

**新建：** 询问"我可以写入 `production/epics/[epic-slug]/EPIC.md` 并将其行添加到 `production/epics/index.md`[，创建该文件]吗？" 这是它自己的询问，每个史诗一次，在阶段 3 的"是"之后：那个"是"批准的是史诗，不是写入。仅在对该询问明确回答"是"时才写入。写入前立即运行 `bash .claude/scripts/write-guard.sh overwrite production/epics/[epic-slug]/EPIC.md`。它总是打印一行 `checked`；若返回 `OVERWRITE` 行，说明文件其实已存在，因此不要写入，改为询问更新问题。

`docs.density` 决定 Overview 的深度（`terse` 为要点，`balanced` 为短段落，`thorough` 为包含 ADR 理由和风险的完整散文）；表格在任何密度下都保持完整。

```markdown
# Epic: [System Name]

> **Layer**: [Foundation | Core | Feature | Presentation]
> **GDD**: design/gdd/[file].md
> **Architecture Module**: [module]
> **Status**: Ready
> **Stories**: Not yet created — run `/create-stories [epic-slug]`

## Overview

[What this epic implements, from the GDD Overview and the module's responsibilities]

## Governing ADRs

| ADR | Decision Summary | Engine Risk |
|-----|------------------|-------------|
| ADR-NNNN: [title] | [one line] | LOW/MEDIUM/HIGH |

## GDD Requirements

| TR-ID | Requirement | ADR Coverage |
|-------|-------------|--------------|
| TR-[system]-001 | [requirement text from the registry] | ADR-NNNN ✅ |
| TR-[system]-002 | [requirement text] | ❌ No ADR (ADR-NNNN Proposed) |

## Definition of Done

- Every story implemented, reviewed and closed with `/story-done`
- Every acceptance criterion of design/gdd/[file].md verified
- Logic and Integration stories have passing tests in the test root
- Visual/Feel and UI stories have retained screenshots in `production/qa/evidence/`
  (a lead sign-off too for Visual/Feel)
```

在 `minimal` 层级，GDD 行写明 `design/game-brief.md`，省略 Governing ADRs 和 GDD Requirements 表格，并用一个 **Scope** 列表按 Build order 列出该史诗的 Features 项。

**`production/epics/index.md`：** 每个史诗一行。已有行的史诗保留其行：原地更新，绝不添加第二行，绝不重置其 Stories 单元格。

```markdown
# Epics Index

Last Updated: [date]
Engine: [name version]

| Epic | Layer | System | GDD | Stories | Status |
|------|-------|--------|-----|---------|--------|
| [name] | [layer] | [system] | [file] | Not yet created | Ready |
```

## 阶段 6：收尾

在 `standard` 和 `full` 层级，一旦 Foundation 和 Core 史诗存在，添加："Foundation 和 Core 史诗是 Pre-Production → Production 关卡所需的。`/gate-check production` 会检查就绪状态。" 绝不在 `minimal` 层级添加。

每个史诗的内容都来自 GDD、ADR 和架构文档（`minimal` 层级来自简报）；没有任何内容是臆造的。

**本次运行的最终回复以该块结尾**（若之前已展示过则重复）：

```
Verdict: COMPLETE — [N] epics written: [slugs]
Review: [PR-EPIC skipped — Solo mode | skipped — Lean mode | its verdict]
Index: production/epics/index.md [created | updated]
Next step: /create-stories [first-epic-slug]
```

当用户跳过或拒绝了所有史诗：`Verdict: BLOCKED — no epic written ([why])`。未找到范围内系统：`Verdict: BLOCKED — no eligible systems in [scope]`。
