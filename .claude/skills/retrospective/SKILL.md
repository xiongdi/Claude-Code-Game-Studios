---
name: retrospective
description: "Sprint or milestone retrospective from completed work, velocity, blockers. Actionable insights for the next iteration."
argument-hint: "[sprint-N|milestone-name]"
user-invocable: true
allowed-tools: Read, Glob, Grep, Write, AskUserQuestion, Bash(bash "*/.claude/skills/retrospective/../../hooks/yaml-helper.sh" resolve_config *), Bash(git log *)
model: sonnet
---

!`bash "${CLAUDE_SKILL_DIR}/../../hooks/yaml-helper.sh" resolve_config --keys automation,workflow,qa.level`

# 回顾



每次 `AskUserQuestion` 调用都遵循 `.claude/docs/automation-modes.md`
（协作模式始终询问 · 引导模式仅询问重大事项 · 自主模式记录并继续；
`automation_always_ask` 类别始终提示）。

## 输入不足——在生成任何报告之前先检查这一点

**如果本技能所需的输入不存在，答案就是"无法运行"——而不是一份填好的报告。**
先检查，如果检查失败就停止。

1. 列出本技能读取的输入（数据文件、先前的报告、分析器输出、
   测试结果、注册表、源代码）。
2. 对每一项记录 `FOUND` 或 `ABSENT`——而不是"假定存在"。
3. 如果某个章节所需的任何输入为 ABSENT，该章节就是
   **`NOT ASSESSED — NO DATA`**。不要估算它，不要从相邻的产物推断它，
   也不要留下一个规定好的单元格等着下一个读模板的人来填。
4. 如果**所有**必需输入都为 ABSENT，就停止，并将
   **`NOT ASSESSED — NO DATA`** 作为整个结论报告，同时说明缺少了什么以及
   哪个技能会产出它。

**`NOT ASSESSED` 的结论是一种成功。** 当没有数据时，它是对
"数据说明了什么？"这一问题的正确且有价值的回答。它防止的失败模式很具体：
一份结论枚举中没有"无法运行"状态的报告会产生
**虚假的干净通过**——一个资产审计在一个既没有资产也没有标准的项目上返回 COMPLIANT，
或者一份性能分析报告在零分析器数据、从未设定预算的情况下报告
"相对 16.67ms 预算有 >99% 的余量"。

**没有证据永远不等于没有问题的证据。** 一次扫描因为没有文件可扫描而找不到匹配项，
并没有验证任何东西。要说明发生的是这两种情况中的哪一种——读者无法从
一个绿色的结果中分辨出来。

---

## 阶段 1：解析参数

确定这是冲刺回顾（`sprint-N`）还是里程碑回顾（`milestone-name`）。

---

## 阶段 1b：检查是否存在已有的回顾

在加载任何数据之前，先用 glob 查找已有的回顾文件：

- 对于冲刺回顾：`production/retrospectives/retro-[sprint-slug]-*.md`
  （同时检查 `production/sprints/sprint-[N]-retrospective.md` 作为备用位置）
- 对于里程碑回顾：`production/retrospectives/retro-[milestone-name]-*.md`

如果找到匹配的文件，使用 `AskUserQuestion`：
- 提示："发现已有的回顾：[filename]。你希望如何继续？"
- 选项：
  - `[A] 更新已有文件——加载它，并用新数据添加/修订章节`
  - `[B] 重新开始——生成一份新的回顾（归档旧的那份）`

如果选 [A]：读取已有文件并沿用其内容，用新数据修订各章节。
如果选 [B]：以空白状态继续阶段 2。在写入新文件之前，用 `-archived-[date]` 后缀重命名已有文件。该重命名也是一次写入：它发生在阶段 5，且只有在阶段 5 的询问（其中会指明该重命名）获得批准之后才执行。

---

## 阶段 2：加载冲刺或里程碑数据

从适当的位置读取冲刺或里程碑计划：

- 冲刺计划：`production/sprints/`
- 里程碑定义：`production/milestones/`

**同时检查 `production/sprint-status.yaml`**：如果它存在，就与冲刺计划一起读取。它是实际故事完成状态的权威来源（status: done、完成日期、阻塞项）。在阶段 3 中将其作为完成度指标的主要来源。仅当该 yaml 不存在时才回退到 markdown 扫描。记录 yaml 与冲刺计划之间的差异（例如，yaml 中有但计划中没有的故事，或反之）。

**如果文件不存在或为空**，输出：

> "未找到 [sprint/milestone] 的冲刺数据。运行 `/sprint-plan new` 创建一个
> 冲刺（`/sprint-status` 只读取一个），或手动提供冲刺详情。"

在 `workflow: minimal`（已在上面解析）下没有冲刺：改为提议回顾目前
已关闭的故事（`production/epics/*/story-*.md` 中 `Status: Complete` 的）。
在 `qa.level: minimal`（已在上面解析）下测试被豁免，因此一个没有测试就关闭的
故事不算问题；但一个 Visual/Feel 或 UI 故事在没有保留截图的情况下关闭仍然算。

然后使用 `AskUserQuestion` 呈现这些选项（[C] 仅在 `workflow: minimal` 时提供）：

- **[A] 手动提供数据**——请用户粘贴或描述冲刺
  任务、日期和结果；将其作为回顾的事实来源。
- **[B] 停止**——中止该技能。结论：**BLOCKED**——没有可用的冲刺数据。
- **[C] 回顾已关闭的故事**——使用带有
  `Status: Complete` 的故事作为已完成工作的记录。

如果用户选择 [A]，收集数据并使用他们提供的内容继续阶段 3。
如果用户选择 [B]，在此停止。
如果用户选择 [C]，读取那些故事并继续阶段 3。需要冲刺数据的章节
（计划 vs 实际、速度、遗留、估算准确度）
为 `NOT ASSESSED — NO DATA`。

提取：计划任务、估算工作量、负责人和目标。

运行冲刺期间的 git log，以了解实际提交了什么以及何时提交。使用 Bash 工具（在 Windows 上使用 Git Bash——`2>/dev/null` 是 bash 语法，不是 PowerShell）：

```
Bash: git log --oneline --since="4 weeks ago" 2>/dev/null || git log --oneline -20
```

如果从冲刺计划中得知冲刺时长，调整 `--since` 日期以匹配。

---

## 阶段 3：分析完成情况与趋势

通过将计划与实际交付物进行比较，扫描已完成和未完成的任务。检查：

- 按计划完成的任务
- 已完成但与计划有修改的任务
- 遗留的任务（未完成）
- 冲刺中途新增的任务（计划外工作）
- 移除或缩减范围的任务

`production/sprint-status.yaml` 中每个 `status: blocked` 的故事都归入
遇到的阻塞项，以其 `blocker` 字段作为阻塞项，并在下一迭代的行动项中
获得一个行动项。

扫描代码库中的 TODO/FIXME 趋势：

- 统计当前的 TODO/FIXME/HACK 注释数量
- 如果可用，与之前的冲刺计数比较（检查先前的回顾）
- 记录技术债务是在增长还是在减少

读取先前的回顾（如果有）从 `production/retrospectives/`，以检查：

- 先前的行动项是否已处理？
- 同样的问题是否反复出现？
- 速度趋势如何？

如果没有更早的冲刺或回顾，速度趋势只保留当前
冲刺的那一行并显示 `NOT ASSESSED — NO DATA`，而先前行动项
跟进就是那一行——不编造更早的行，不留空表。

---

## 阶段 4：生成回顾

```markdown
## Retrospective: [Sprint N / Milestone Name]
Period: [Start Date] -- [End Date]
Generated: [Date]

### Metrics

| Metric | Planned | Actual | Delta |
|--------|---------|--------|-------|
| Tasks | [X] | [Y] | [+/- Z] |
| Completion Rate | -- | [Z%] | -- |
| Story Points / Effort Days | [X] | [Y] | [+/- Z] |
| Bugs Found | -- | [N] | -- |
| Bugs Fixed | -- | [N] | -- |
| Unplanned Tasks Added | -- | [N] | -- |
| Commits | -- | [N] | -- |

### Velocity Trend

| Sprint | Planned | Completed | Rate |
|--------|---------|-----------|------|
| [N-2] | [X] | [Y] | [Z%] |
| [N-1] | [X] | [Y] | [Z%] |
| [N] (current) | [X] | [Y] | [Z%] |

**Trend**: [Increasing / Stable / Decreasing — or `NOT ASSESSED — NO DATA` with no earlier sprint to compare]
[One sentence explaining the trend]

### What Went Well
- [Observation backed by specific data or examples]
- [Another positive observation]
- [Recognize specific contributions or decisions that paid off]

### What Went Poorly
- [Specific issue with measurable impact -- e.g., "Feature X took 5 days
  instead of estimated 2, blocking tasks Y and Z"]
- [Another issue with impact]
- [Do not assign blame -- focus on systemic causes]

### Blockers Encountered

| Blocker | Duration | Resolution | Prevention |
|---------|----------|------------|------------|
| [What blocked progress] | [How long] | [How it was resolved] | [How to prevent recurrence] |

### Estimation Accuracy

| Task | Estimated | Actual | Variance | Likely Cause |
|------|-----------|--------|----------|--------------|
| [Most overestimated task] | [X] | [Y] | [+Z] | [Why] |
| [Most underestimated task] | [X] | [Y] | [-Z] | [Why] |

**Overall estimation accuracy**: [X%] of tasks within +/- 20% of estimate

[Analysis: Are we consistently over- or under-estimating? For which types of
tasks? What adjustment should we apply?]

### Carryover Analysis

| Task | Original Sprint | Times Carried | Reason | Action |
|------|----------------|---------------|--------|--------|
| [Task that was not completed] | [Sprint N-X] | [N] | [Why] | [Complete / Descope / Redesign] |

### Technical Debt Status
- Current TODO count: [N] (previous: [N])
- Current FIXME count: [N] (previous: [N])
- Current HACK count: [N] (previous: [N])
- Trend: [Growing / Stable / Shrinking]
- [Note any areas of concern]

### Previous Action Items Follow-Up

| Action Item (from Sprint N-1) | Status | Notes |
|-------------------------------|--------|-------|
| [Previous action] | [Done / In Progress / Not Started] | [Context] |

### Action Items for Next Iteration

| # | Action | Owner | Priority | Deadline |
|---|--------|-------|----------|----------|
| 1 | [Specific, measurable action] | [Who] | [High/Med/Low] | [When] |
| 2 | [Another action] | [Who] | [Priority] | [When] |

### Process Improvements
- [Specific change to how we work, with expected benefit]
- [Another improvement -- keep it to 2-3 actionable items, not a wish list]

### Summary
[2-3 sentence overall assessment: Was this a good sprint/milestone? What is
the single most important thing to change going forward?]
```

---

## 阶段 5：保存回顾

向用户呈现回顾和主要发现（完成率、速度趋势、最主要的阻塞项、最重要的行动项）。

询问："我可以将其写入 `production/retrospectives/retro-sprint-[N]-[date].md` 吗？"（对于里程碑回顾则为 `production/retrospectives/retro-[milestone-name]-[date].md`）

在阶段 1b 选择"重新开始"之后，同一个询问还会指明重命名："……并将
`[old file]` 重命名为 `[old file name]-archived-[date].md`？" 若同意，先重命名，再
写入；若不同意，两者都不执行。

若同意，写入文件，必要时创建 `production/retrospectives/` 目录。结论：**COMPLETE**——回顾已保存。

若不同意，在此停止。结论：**BLOCKED**——用户拒绝写入。

---

## 阶段 6：后续步骤

在 `workflow: minimal`（已在上面解析）下没有冲刺，跳过此问题：
指向回顾文件，并说明其行动项会进入简报的构建
顺序。

否则，使用 `AskUserQuestion`：
- 提示："回顾完成。行动项和速度数据已就绪。你希望现在就用这些预加载的数据开始冲刺规划吗？"
- 选项：
  - `[A] 是——打开冲刺规划，预先填充回顾行动项和速度变化`
  - `[B] 否——我准备好时会手动参考回顾文件`

如果用户选择 [A]：继续调用 `/sprint-plan new`，传入回顾文件路径以及行动项和速度变化的摘要，以便冲刺规划器可以引用它们。

- 如果这是一次里程碑回顾，运行 `/gate-check` 以正式评估进入下一阶段的准备情况。

### 指南

- 要诚实且具体。含糊的回顾（"沟通可以更好"）会产生含糊的改进。使用数据和例子。
- 关注系统性问题，而不是个人责任。
- 将行动项限制在 3-5 个。更多会分散注意力。
- 每个行动项都必须有负责人和截止日期。
- 检查先前的行动项是否已完成。反复出现且未处理的行动项是一种流程异味。
- 如果这是一次里程碑回顾，还要评估里程碑目标是否达成，以及这对整体项目时间线意味着什么。
