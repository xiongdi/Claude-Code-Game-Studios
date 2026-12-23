---
name: sprint-plan
description: "New or updated sprint plan from the current milestone, completed work, and available capacity."
argument-hint: "[new|update|status] [--review full|lean|solo]"
user-invocable: true
allowed-tools: Read, Glob, Grep, Write, Edit, Agent, AskUserQuestion, Bash(bash "*/.claude/skills/sprint-plan/../../hooks/yaml-helper.sh" resolve_config *), Bash(ls production/sprints/*)
model: sonnet
---

!`bash "${CLAUDE_SKILL_DIR}/../../hooks/yaml-helper.sh" resolve_config --keys review_mode,automation,story_granularity,workflow`

已在上方解析——直接使用；`--review` 会覆盖 `review_mode`。若无配置块 →
使用 `.claude/docs/config-resolution.md` 中的默认值。

# Sprint Plan


## 现有 Sprint

!`ls production/sprints/ 2>/dev/null || echo "(no production/sprints/ directory yet)"`

在本技能运行前已解析——用它来在阶段 1 中识别上一个 sprint，而不是重新执行 glob。

---

## 阶段 0：解析参数

提取模式参数（`new`、`update` 或 `status`）。

完整的检查模式见 `.claude/docs/director-gates.md`。各个 gate 的定义位于 `.claude/docs/director-gates/[gate-id].md`——被派生的 agent 会读取它自己的 gate 文件；不要在父会话中读取它。


每次 `AskUserQuestion` 调用都遵循 `.claude/docs/automation-modes.md`
（collaborative 总是询问 · guided 仅询问重大事项 · autonomous 记录并继续；
`automation_always_ask` 类别始终提示）。

**`story_granularity`**——它决定每个 sprint 分配多少个 story，并按 velocity 缩放：**2–4** 个（`coarse`，默认值，通过 `rigor: minimal`）、**6–10** 个（`balanced`，`rigor: standard`）、**15–25** 个（`fine`）。Ready 状态的 backlog 若小于该范围，则整体规划——绝不用编造的 story 填充。

**Review 模式检查**（在 gate 运行之前）：
- 使用上方解析块中的 review 模式（`--review` 会覆盖本次运行的值）——不要重新解析它，也不要询问它。若未配置任何内容，则遵循 `modes.rigor`：`minimal` 时为 `solo`，`standard` 时为 `lean`。
- **绝不写入 review 模式**——不写入 `project.yaml`，也不写入 `production/review-mode.txt`。`modes.review_mode` 是 `modes.rigor` 所前置的旋钮之一：在 `project.yaml` 中固定它会遮蔽 rigor 展开，而遗留文件位于该展开*之上*，因此任何一种写入都会永久冻结 director-review 的深度。`--review` 用于一次性覆盖。如果用户希望不同的深度持久生效，请指引他们修改 `modes.rigor`（`/project-settings modes.rigor=<minimal|standard|full>`），或有意地通过 `/project-settings --local modes.review_mode=<full|lean|solo>` 固定它（在 `project.local.yaml` 中的个人覆盖）。

---

## 阶段 1：收集上下文

1. **读取当前 milestone**，从 `production/milestones/` 中读取，**如果它存在**。
   没有任何技能会写入该目录——它由人工依据
   `.claude/docs/templates/milestone-definition.md` 编写。在大多数项目中
   它并不存在，这是正常状态，而非缺口：注明“未定义 milestone——仅依据 story backlog 进行规划”并继续。绝不要因此阻塞 sprint 规划，也绝不要从 sprint 文件中推断 milestone。

2. **读取上一个 sprint**（如果有），从 `production/sprints/` 中读取，以了解 velocity 和 carryover。在 `new` 模式下：
   - 新 sprint 的编号 `[N]` 是“现有 Sprint”列表中最大的 `sprint-NNN.md` 加一（若没有则为 `001`）。它就是计划标题、QA 计划路径和写入询问中的 `[N]`。
   - 上一个 sprint 中所有未处于 `Complete` 状态的 story——依据其在 `production/sprint-status.yaml` 中的状态，否则依据其 story 文件的 Status 行——都进入 Carryover 表，并附上 Reason 和 New Estimate。它只出现在那里，绝不再作为新的 Must Have / Should Have / Nice to Have 工作出现。

3. **查找要规划的 story**——这是实际的 backlog，也是本阶段唯一不可或缺的输入：
   ```
   Glob production/epics/**/story-*.md
   Grep pattern="^> \*\*Status\*\*" glob="production/epics/**/story-*.md" output_mode="content"
   ```
   Story 位于 `production/epics/[epic-slug]/story-NNN-[slug].md`——这是 `/create-stories` 写入它们的位置，也是 `/dev-story` 查找它们的位置。从标记为 `Ready` 的 story 进行规划。使用 grep 而不是逐个读取 story：在此阶段你只需要状态和标题，不需要正文。

   如果 glob 没有返回任何结果：“在 `production/epics/` 下未找到 story。请先运行 `/create-stories`（在 `standard`/`full` 下，之前还需运行 `/create-epics`）。”
   不要继续编造工作项——引用了不存在的 story 的 sprint 计划无法实施。结论：**BLOCKED**——没有可规划的 story。

4. **扫描设计文档**，在 `design/gdd/` 中查找这些 story 所实现功能的额外上下文。按章节读取：用 Grep 工具（pattern `^#`，content 模式）找到需要的标题，再用 offset 和 limit 读取这些范围。在 `workflow: minimal` 下没有按系统的 GDD——改用 `design/game-brief.md`，并且不要把缺失的 GDD 视为缺失的工作。（注意：`/sprint-plan` 在 `minimal` 下是**可选的**——brief 的 Build order 本身就是计划。）

5. **检查风险登记册**，位于 `production/risk-register/`，**如果它存在**。
   与上面的 milestone 一样，没有任何技能会写入它——条目由人工依据
   `.claude/docs/templates/risk-register-entry.md` 编写。如果该目录不存在，说明一次（“无风险登记册——仅依据 sprint 内容评估风险”），而不是静默跳过风险评估。

---

## 阶段 2：生成输出

对于 `new`：

**生成 sprint 计划**，遵循以下格式并呈现给用户。此时不要请求写入——gate 阶段先运行，并且可能在文件写入前要求修订：producer 可行性 gate（阶段 4，仅在 `full` review 模式下派生——在 `lean`/`solo` 下跳过）和 QA 计划检查（阶段 5，所有模式）。

```markdown
# Sprint [N] — [Start Date] to [End Date]

## Sprint Goal
[One sentence describing what this sprint achieves toward the milestone]

## Goal Prerequisites
| Needed to show the goal | Status |
|-------------------------|--------|

## Capacity
- Total days: [X]
- Buffer (20%): [Y days reserved for unplanned work]
- Available: [Z days]

## Tasks

### Must Have (Critical Path)
| ID | Task | Agent/Owner | Est. Days | Dependencies | Acceptance Criteria |
|----|------|-------------|-----------|-------------|-------------------|

### Should Have
| ID | Task | Agent/Owner | Est. Days | Dependencies | Acceptance Criteria |
|----|------|-------------|-----------|-------------|-------------------|

### Nice to Have
| ID | Task | Agent/Owner | Est. Days | Dependencies | Acceptance Criteria |
|----|------|-------------|-----------|-------------|-------------------|

## Carryover from Previous Sprint
| Task | Reason | New Estimate |
|------|--------|-------------|

## Risks
| Risk | Probability | Impact | Mitigation |
|------|------------|--------|------------|

## Dependencies on External Factors
- [List any external dependencies]

## Definition of Done for this Sprint
- [ ] All Must Have tasks completed
- [ ] All tasks pass acceptance criteria
- [ ] QA plan exists (`production/qa/qa-plan-[sprint-slug]-[date].md`, from `/qa-plan sprint`)
- [ ] All Logic/Integration stories have passing unit/integration tests
- [ ] Smoke check passed (`/smoke-check sprint`)
- [ ] QA sign-off report: APPROVED or APPROVED WITH CONDITIONS (`/team-qa sprint`)
- [ ] No S1 or S2 bugs in delivered features
- [ ] Design documents updated for any deviations
- [ ] Code reviewed and merged
```

### 检查目标的先决条件

在呈现 `new` 计划之前，检查其目标能否在 sprint 结束时展示为可运行状态。一个目标可能需要没有任何 story 构建的东西：playtest 需要一个可运行的场景。此检查只报告，绝不阻塞。它不增加任何问题，也不增加任何自己的 story。

1. **确定目标。** 若有 milestone 则引用其目标；否则根据所选 story 写一句话。
2. **列出展示它所需的东西。** 玩家能看到或游玩的目标（可玩的循环、端到端可用的功能、playtest）需要它运行所在的场景或关卡，以及启动它的设置：`project.godot` 中的 `run/main_scene`、Unity 的 `ProjectSettings/EditorBuildSettings.asset` 中的场景列表，或 Unreal 的 `Config/DefaultEngine.ini` 中的 `GameDefaultMap`。添加任何被选 story 的验收标准、备注或依赖所提及、且没有任何被选 story 创建的文件、场景或系统。没有可运行或展示内容的目标（仅逻辑和测试）不需要任何东西。
3. **逐一检查。** 当它存在于项目中或某个被选 story 构建它时，即为已覆盖。按引擎的场景文件查找场景（`project.yaml` 中的 `engine.name`）：Godot 用 `*.tscn`，Unity 用 `Assets/**/*.unity`，Unreal 用 `Content/**/*.umap`。其他任何东西按 story 使用的路径或名称查找。若未设置引擎，则仅按名称检查，并说明场景搜索未运行。
4. **填写 Goal Prerequisites 部分**：每个需求标注 `exists`、`built by [story ID]` 或 **missing**，或单行“None: the goal has nothing to run or show”。将每个缺失项复制到 Risks 中。呈现计划时，指出每个缺失项以及用户可选的三种修复方式：引入构建它的 Ready story（指出它，并说明这是否会使 sprint 超出其 `story_granularity` 范围或需要它所依赖的 story）、先用 `/create-stories` 为它编写 story，或改写目标以只承诺 sprint 能展示的内容。将它们作为计划的一部分给出，而不是作为一个问题：写入询问仍是唯一的问题，想要修复的用户在回复它时说明即可。**报告缺口；不要解决它。** 缺失的先决条件在本计划中保持缺失，无论它看起来多小（一个平坦的测试关卡、一个输入映射）：不要为它规划任务，也不要将其任何工作放入被选 story 中，哪怕是作为设置。它的工作需要先有一个 story，这是 `/create-stories` 的职责。绝不要添加 backlog 中不存在的 story，也绝不要扩大被选 story 或编辑 story 文件来覆盖该缺口。

对于 `update`：

**更新现有的 sprint 计划**：

1. 从 `production/sprints/` 读取最近的 sprint 计划。
2. 呈现当前 story 列表及其在 `production/sprint-status.yaml` 中的当前状态。
3. 询问用户要更改什么：要添加、移除、重新排优先级或重新估算的 story。使用 `AskUserQuestion` 收集更改。
4. 应用更改并重新呈现完整的修订计划以供审阅。如果目标或 Must Have story 发生了变化，先再次检查目标的先决条件。
5. 对修订后的计划重新运行 producer 可行性 gate（阶段 4）。
6. 一起写入更新后的 markdown 计划和 yaml（与 `new` 模式相同的批准）。

注意：`update` 模式不会重置 story 状态。已标记为 `in-progress` 或 `done` 的 story 保持其状态。只有 `backlog` 和 `ready-for-dev` 的 story 可以自由移除或重新排优先级。

对于 `status`：

**生成状态报告**：

```markdown
# Sprint [N] Status -- [Date]

## Progress: [X/Y tasks complete] ([Z%])

### Completed
| Task | Completed By | Notes |
|------|-------------|-------|

### In Progress
| Task | Owner | % Done | Blockers |
|------|-------|--------|----------|

### Not Started
| Task | Owner | At Risk? | Notes |
|------|-------|----------|-------|

### Blocked
| Task | Blocker | Owner of Blocker | ETA |
|------|---------|-----------------|-----|

## Burndown Assessment
[On track / Behind / Ahead]
[If behind: What is being cut or deferred]

## Emerging Risks
- [Any new risks identified this sprint]
```

---

## 阶段 3：准备 Sprint 状态文件

生成新的 sprint 计划后，还要准备 `production/sprint-status.yaml` 的内容。
这是 story 状态的机器可读事实来源——由 `/sprint-status`、`/story-done` 和 `/next-step` 读取，无需解析 markdown。

**此时不要写入 yaml**——将其保留在上下文中。producer 可行性 gate（阶段 4，仅 `full` review 模式）可能修订 story 列表；QA 计划检查（阶段 5）在所有模式下运行。两个文件在阶段 5 之后通过一次写入批准一起写入。

格式：

```yaml
# Auto-generated by /sprint-plan. Updated by /story-done and /dev-story.
# DO NOT edit manually — use /story-done to update story status.
#
# Status value mapping (yaml ↔ story file Status field):
#   backlog        ↔  Not Started
#   ready-for-dev  ↔  Ready
#   in-progress    ↔  In Progress
#   review         ↔  In Review
#   done           ↔  Complete
#   blocked        ↔  Blocked

sprint: [N]
goal: "[sprint goal]"
start: "[YYYY-MM-DD]"
end: "[YYYY-MM-DD]"
generated: "[YYYY-MM-DD]"
updated: "[YYYY-MM-DD]"

stories:
  - id: "[epic-story, e.g. 1-1]"
    name: "[story name]"
    file: "[production/epics/[epic-slug]/story-NNN-[slug].md]"   # the real path, verbatim from the Glob above
    priority: must-have        # must-have | should-have | nice-to-have
    status: ready-for-dev      # backlog | ready-for-dev | in-progress | review | done | blocked
    owner: ""
    estimate_days: 0
    blocker: ""
    completed: ""
```

从 sprint 计划的任务表初始化每个 story：
- Must Have 任务 → `priority: must-have`，`status: ready-for-dev`
- Should Have 任务 → `priority: should-have`，`status: backlog`
- Nice to Have 任务 → `priority: nice-to-have`，`status: backlog`
- Carryover 行 → 该 story 之前的 `priority`，以及它当前具有的 `status`

对于 `update`：读取现有的 `sprint-status.yaml`，为未变化的 story 沿用状态，添加新 story，移除被丢弃的 story。

---

## 阶段 4：Producer 可行性 Gate

**Review 模式检查**——在派生 PR-SPRINT 之前应用：
- `solo` → 跳过。注明：“PR-SPRINT skipped — Solo mode.” 继续到阶段 5（QA 计划 gate）。
- `lean` → 跳过（不是 PHASE-GATE）。注明：“PR-SPRINT skipped — Lean mode.” 继续到阶段 5（QA 计划 gate）。
- `full` → 照常派生。

在最终确定 sprint 计划之前，通过 `Agent` 使用 gate **PR-SPRINT**（`.claude/docs/director-gates/pr-sprint.md`）派生 `producer`。

传入：拟议的 story 列表（标题、估算、依赖）、团队总容量（小时/天）、上一个 sprint 的任何 carryover、milestone 约束和截止日期，以及任何缺失的目标先决条件。

呈现 producer 的评估。

如果 UNREALISTIC：修订 story 选择（将 story 推迟到 Should Have 或 Nice to Have）并重新呈现更新后的计划，然后继续到阶段 5。

如果 NOT ASSESSED：指出缺失的输入——它不是 REALISTIC。补充该输入并重新运行 PR-SPRINT，或在计划头部记录 `NOT ASSESSED — [missing input]` 用于 PR-SPRINT（`.claude/docs/director-gates.md`）并继续到阶段 5，在写入询问时重复它。

如果 CONCERNS，使用 `AskUserQuestion`：
- 提示：“Producer 对该 sprint 计划提出了担忧。你希望如何继续？”
- 选项：
  - `[A] 按计划继续——我接受该风险`
  - `[B] 调整范围——推迟一些 Should Have story`
  - `[C] 延长 sprint 时间线`

如果 [A]：继续到阶段 5。
如果 [B]：修订 story 列表，重新呈现更新后的计划，然后继续到阶段 5。
如果 [C]：调整 sprint 日期和容量，重新呈现更新后的计划，然后继续到阶段 5。

处理完 producer 的结论后，继续到阶段 5。写入发生在其末尾，因此你批准的文件已经包含阶段 5 添加的所有内容。

---

## 阶段 5：QA 计划 Gate

在结束 sprint 计划之前，检查该 sprint 是否存在 QA 计划。

使用 `Glob` 查找 `production/qa/qa-plan-*.md`——`/qa-plan` 写入 `qa-plan-[sprint-slug]-[date].md`——并保留一个文件名或内容引用了此 sprint 编号的文件。

**如果找到 QA 计划**：在 sprint 计划输出中注明——"QA Plan: `[path]`"——然后继续。

**如果不存在 QA 计划**：不要静默继续。明确地提出这一点：

> “此 sprint 没有 QA 计划。没有 QA 计划的 sprint 计划意味着测试需求未定义——开发者不会知道从 QA 角度看‘完成’是什么样子，而且没有它，该 sprint 无法通过 Production → Polish gate。
>
> 现在就在开始任何实现之前运行 `/qa-plan sprint`。它只需一次会话，并产出每个 story 所需的测试用例需求。”

使用 `AskUserQuestion`：
- 提示：“未找到此 sprint 的 QA 计划。你希望如何继续？”
- 选项：
  - `[A] 现在运行 /qa-plan sprint——我会在开始实现之前完成（推荐）`
  - `[B] 暂时跳过——我理解 QA 签核将在 Production → Polish gate 被阻塞`

在下面的写入询问之前等待此回答——两者是独立的问题。
此处的回答绝不是写入的批准，即使是“是的，继续”或“计划写完后再说”：
接下来询问写入问题，并且只有在得到肯定回答后才写入。

如果 [A]：在计划中注明“QA plan: run `/qa-plan sprint` before implementation begins.”
如果 [B]：向 sprint 计划文档添加警告块：

```markdown
> ⚠️ **No QA Plan**: This sprint was started without a QA plan. Run `/qa-plan sprint`
> before the last story is implemented. The Production → Polish gate requires a QA
> sign-off report, which requires a QA plan.
```

### 写入计划

询问：“我可以将 sprint 计划写入 `production/sprints/sprint-NNN.md`（`[N]` 补零至三位）和 `production/sprint-status.yaml` 吗？”即使之前的回答听起来像是肯定，也要询问。如果是，写入两个文件（按需创建目录）。结论：**COMPLETE**——sprint 计划和状态文件已创建。如果否：结论：**BLOCKED**——用户拒绝写入。

写入后，添加：

> **Scope check:** 如果此 sprint 包含超出原始 epic 范围添加的 story，请在开始实现之前运行 `/scope-check [epic]` 以检测范围蔓延。

如果用户在阶段 5 选择了 `Run /qa-plan sprint now`，以“Sprint 计划已写入。接下来运行 `/qa-plan sprint`——然后开始实现。”结束。

---

## 阶段 6：后续步骤

在 sprint 计划写入且 QA 计划状态解决之后：

- `/qa-plan sprint`——**在开始实现之前必需**——为每个 story 定义测试用例，使开发者依据 QA 规范实现，而不是从空白开始
- `/story-readiness [story-file]`——在开始某个 story 之前验证它已就绪
- `/dev-story [story-file]`——开始实现第一个 story
- `/sprint-status`——在 sprint 中期检查进度
- `/scope-check [epic]`——在开始实现之前验证没有范围蔓延

**Review 模式配置：** 所有 director gate（producer 可行性、QA 审查、代码审查）都遵循项目 review 模式，该模式在本技能顶部的块中解析（`--review` 标志 → `project.local.yaml` → `project.yaml` 中的 `modes.review_mode` → `production/review-mode.txt` → `modes.rigor` 展开，在 standard rigor 下产生 `lean`，在 minimal 下产生 `solo`）。本技能从不询问或写入它；阶段 0 说明了对于想要不同深度的用户应指向何处。该模式是以下之一：
- `lean`——跳过非 phase-gate 的 director gate（`rigor: standard` 的值）
- `full`——作为派生的子 agent 运行所有 director gate
- `solo`——无条件跳过所有 gate 派生（单人开发者，无审查）

`project.yaml` 中的 `modes.review_mode` 是主要来源；`production/review-mode.txt` 是遗留回退。两者都由 `/sprint-plan`、`/story-readiness`、`/story-done` 以及其他使用 gate 的技能在启动时读取。
