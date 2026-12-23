---
name: sprint-status
description: "Fast, concise sprint snapshot — burndown and emerging risks for situational awareness. 'How is the sprint going?'"
argument-hint: "[sprint-number or blank for current]"
user-invocable: true
allowed-tools: Read, Glob, Grep, Bash(bash "*/.claude/skills/sprint-status/../../hooks/yaml-helper.sh" resolve_config *), Bash(bash "*/.claude/skills/sprint-status/../../scripts/story-status.sh"), Bash(bash .claude/scripts/story-status.sh*)
model: haiku
---

!`bash "${CLAUDE_SKILL_DIR}/../../hooks/yaml-helper.sh" resolve_config --keys story_granularity,workflow`



# 冲刺状态

这是一次快速的态势感知检查，而非冲刺评审。它读取当前冲刺计划和故事文件，扫描状态标记，并在 30 行以内生成一份简洁快照。如需详细的冲刺管理，请使用 `/sprint-plan update` 或 `/milestone-review`。

**此技能是只读的。** 它从不提议更改，从不要求写入文件，并且最多给出一条具体建议。

**`story_granularity`** —— 它设定燃尽读取的粒度：`coarse` 时为**功能级**块（默认，通过 `rigor: minimal`），`balanced` 时为**任务级**（`rigor: standard`），`fine` 时为**验收标准级**。

---

## 1. 查找冲刺

**参数：** `$ARGUMENTS`（留空 = 使用当前冲刺）

- 如果给出了参数（例如 `/sprint-status 3`），在 `production/sprints/` 中搜索匹配 `sprint-003.md`、`sprint-03.md`、`sprint-3.md` 或类似名称的文件（`/sprint-plan` 写入三位数字）。报告找到了哪个文件。
- 如果未给出参数，找到 `production/sprints/` 中最近修改的文件，并将其视为当前冲刺。
- 如果 `production/sprints/` 不存在或为空：
  - **在 `workflow: minimal` 下，按设计就没有冲刺** —— 简报的构建顺序就是计划，故事文件承载它。改为通过它报告进度，然后停止：
    1. 下面的列表已由 `.claude/scripts/story-status.sh` 在你阅读此技能之前打印：每个未完成故事一行，已按路线顺序排列（`IN_REVIEW`、`IN_PROGRESS`，然后是 `TODO` —— 即 `Ready` 或 `Not Started` 故事 —— 按构建顺序），然后是 `BLOCKED`、`OTHER`、`NO_STATUS` 以及 `COMPLETE` 计数：

!`bash "${CLAUDE_SKILL_DIR}/../../scripts/story-status.sh"`

    2. 在 15 行以内打印：根据 `COMPLETE` 行输出 `Build order: [N] of [M] stories complete`（只统计 `Complete` 和 `Done` 故事 —— `In Review` 不算完成），然后输出 **Next**：第一条 `IN_REVIEW`、`IN_PROGRESS` 或 `TODO` 行上的故事。该列表已是最新；不要再次运行脚本，也不要重新排序故事文件 —— `In Review` 故事会先于 `In Progress` 故事继续之前关闭：它的工作已经写完。对 `IN_REVIEW` 推荐 `/story-done [path]`，对 `IN_PROGRESS` 或 `TODO` 推荐 `/dev-story [path]`。列出任何 `BLOCKED` 故事及其阻塞项；它永远不会是 Next。
    3. 所有故事均为 `Complete`（或 `Done`）→ "Build order done: [M] of [M] stories complete." 提供三种后续方式：试玩构建；用 `/create-stories` 从简报中添加后续故事；或用 `/project-settings` 提高 `modes.rigor`（如果游戏已超出一页简报的规模）。
    4. `STORIES none` —— 完全没有故事文件 → "No stories yet. Run `/create-stories` to turn the brief's build order into stories."
    5. 没有 `IN_REVIEW`、`IN_PROGRESS` 或 `TODO` 行，但 `COMPLETE` 行少于总数 —— 每个未完成故事都是 `BLOCKED`、`OTHER`（例如 `Draft`）或 `NO_STATUS`。此时**没有 Next**，构建顺序也**未完成**：绝不能说它已完成。打印 `Build order` 行，然后列出每个 `BLOCKED` 故事及其阻塞项 —— 从其故事文件中读取，通常是 `BLOCKED:` 注释 —— 以及每个其他故事及其所写状态。推荐一个步骤：第一个阻塞项需要什么，或者完成第一个 `Draft` 或无状态故事并将其 Status 设为 `Ready`。
  - **在 `standard` 或 `full` 下**，报告："No sprint files found. Start a sprint with `/sprint-plan new`." 然后停止。

完整读取冲刺文件。提取：
- 冲刺编号和目标
- 开始日期和结束日期
- 所有故事或任务条目及其优先级（Must Have / Should Have / Nice to Have）、负责人和估算

---

## 2. 计算剩余天数

使用今天的日期和冲刺文件中的冲刺结束日期，计算：
- 冲刺总天数（结束减开始）
- 已过天数
- 剩余天数
- 已消耗时间百分比

如果冲刺文件未包含明确日期，注明 "Sprint dates not found — burndown assessment skipped."

---

## 3. 扫描故事状态

**首先：检查 `production/sprint-status.yaml`。**

如果存在，直接读取它 —— 它是权威的事实来源。提取每个故事的 `status`，以及设置时的 `priority`、`owner` 和 `blocker` —— 它们填充状态表的列。无需扫描 Markdown。使用其 `sprint`、`goal`、`start`、`end` 字段，而不是重新解析冲刺计划。

**如果 `sprint-status.yaml` 不存在**（旧版冲刺或首次设置），回退到 Markdown 扫描：

1. 如果条目引用了故事文件路径，检查该文件是否存在。读取该文件并扫描状态标记：DONE、COMPLETE、IN PROGRESS、BLOCKED、NOT STARTED（不区分大小写）。
2. 如果条目没有文件路径（冲刺计划中的内联任务），扫描冲刺计划本身，查找该条目旁的状态标记。
3. 如果未找到状态标记，归类为 NOT STARTED。
4. 如果引用了文件但不存在，归类为 MISSING 并注明。

使用回退方式时，在输出底部添加注释：
"⚠ No `sprint-status.yaml` found — status inferred from markdown. Run `/sprint-plan update` to generate one."

可选（仅快速检查 —— 不要做深度扫描）：在代码根目录中 grep 与故事系统 slug 匹配的目录或文件名，以检查实现证据。这仅是提示，不是确定状态。

### 陈旧故事检测

收集所有故事的状态后，检查每个 IN PROGRESS 故事是否陈旧：

- 用**一次跨故事集的 grep 解析日期，而不是逐个读取故事** —— 日期只有一行，为了找到它而打开每个进行中的故事正是此检查的全部成本：
  ```
  Grep pattern="\*{0,2}(Last Updated|Updated|last-updated|updated_at)\*{0,2}[[:space:]]*:" glob="production/epics/**/story-*.md" output_mode="content"
  ```
  该模式接受所有字段名变体。没有匹配的故事**没有日期**，这与陈旧不同 —— 将其报告为 "never stamped"，并且不要为其计算年龄。

> **`\*{0,2}` 包装正是此模式能生效的原因。** `/create-stories` 输出 `> **Last Updated**: …`，因此要求单词后紧跟 `:` 的模式匹配不到任何故事。结合上面直接给出的 "no match = never stamped" 规则，该失败是静默的：每个进行中的故事都报告为 never stamped，陈旧故事检测永远不会触发。不要使用裸 `Updated:` 锚点。
- 使用今天的日期计算自该日期以来的天数。
- 如果日期超过 4 天前，将该故事标记为 **STALE**。（4 天阈值考虑了周末 —— 周五最后修改的故事要到周三才会显示为陈旧。）
- 如果故事文件中未找到日期字段，注明 "no timestamp — cannot check staleness."
- 如果故事没有引用文件（内联任务），注明 "inline task — cannot check staleness."

STALE 故事会包含在输出表中，并收集到 "Attention Needed" 部分（见第 5 阶段输出格式）。

**陈旧故事升级**：如果任何 IN PROGRESS 故事被标记为 STALE（4 天以上无进展），燃尽结论至少升级为 **At Risk** —— 即使完成百分比处于正常的 On Track 窗口内。记录此升级原因："At Risk — [S] stale story(ies): [title] ([D] days)[, …]" —— [S] 是 STALE 故事的数量，每个故事都以其自己的 [D] 命名，即自其自身 Last Updated 日期以来的天数（不是最老年龄，也不是平均值）。

---

## 4. 燃尽评估

计算：
- 已完成任务（DONE 或 COMPLETE）
- 进行中任务（IN PROGRESS）
- 被阻塞任务（BLOCKED）
- 未开始任务（NOT STARTED 或 MISSING）
- 完成百分比：(complete / total) * 100

通过比较完成百分比与已消耗时间百分比来评估燃尽：

- **On Track**：完成百分比在已消耗时间百分比的 10 个百分点以内或领先
- **At Risk**：完成百分比落后已消耗时间百分比 10-25 个百分点
- **Behind**：完成百分比落后已消耗时间百分比超过 25 个百分点

如果日期不可用，跳过燃尽评估并报告 "On Track / At Risk / Behind: unknown — sprint dates not found."

---

## 5. 输出

保持输出简洁。故事状态表是必需的 —— 不要截断它。目标为总计 50 行以内；如果没有发现值得注意的内容，省略 Emerging Risks 部分。使用此格式：

```markdown
## Sprint [N] Status — [Today's Date]
**Sprint Goal**: [from sprint plan]
**Days Remaining**: [N] of [total] ([% time consumed])

### Progress: [complete/total] tasks ([%])

| Story / Task         | Priority   | Status      | Owner   | Blocker        |
|----------------------|------------|-------------|---------|----------------|
| [title]              | Must Have  | DONE        | [owner] |                |
| [title]              | Must Have  | IN PROGRESS | [owner] |                |
| [title]              | Must Have  | BLOCKED     | [owner] | [brief reason] |
| [title]              | Should Have| NOT STARTED | [owner] |                |

### Attention Needed
| Story / Task         | Status      | Last Updated   | Days Stale | Note           |
|----------------------|-------------|----------------|------------|----------------|
| [title]              | IN PROGRESS | [date or N/A]  | [N days]   | [STALE / no timestamp — cannot check staleness / inline task — cannot check staleness] |

*(Omit this section entirely if no IN PROGRESS stories are stale or have timestamp concerns.)*

### Burndown: [On Track / At Risk / Behind]
[1-2 sentences. If behind: which Must Haves are at risk. If on track: confirm
and note any Should Haves the team could pull.]

### Must-Haves at Risk
[List any Must Have stories that are BLOCKED or NOT STARTED with less than
40% of sprint time remaining. If none, write "None."]

### Emerging Risks
[Any risks visible from the story scan: missing files, cascading blockers,
stories with no owner. If none, write "None identified."]

### Recommendation
[One concrete action, or "Sprint is on track — no action needed."]
```

---

## 6. 快速升级规则

在输出前应用这些规则，如果触发，将标记放在输出**顶部**（状态表上方）：

**严重标记** —— 如果 Must Have 故事为 BLOCKED 或 NOT STARTED，且冲刺时间剩余不足 40%：

```
SPRINT AT RISK: [N] Must Have stories are not complete with [X]% of sprint
time remaining. Recommend replanning with `/sprint-plan update`.
```

**完成标记** —— 如果所有 Must Have 故事均为 DONE：

```
All Must Haves complete. Team can pull from Should Have backlog.
```

**缺失故事标记** —— 如果任何引用的故事文件不存在：

```
NOTE: [N] story files referenced in the sprint plan are missing.
Run `/story-readiness sprint` to validate story file coverage.
```

---

## 协作协议

此技能是只读的。它报告磁盘文件中观察到的事实。

- 它不更新冲刺计划
- 它不更改故事状态
- 它不提议削减范围（那是 `/sprint-plan update` 的职责）
- 每次运行最多给出一条建议

如需某个故事的更多细节，用户可以直接读取故事文件或运行 `/story-readiness [path]`。

如需重新规划冲刺，请使用 `/sprint-plan update`。
如需冲刺结束回顾，请使用 `/retrospective`。
