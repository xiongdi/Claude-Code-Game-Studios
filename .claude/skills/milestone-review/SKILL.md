---
name: milestone-review
description: "Milestone progress review — completeness, quality metrics, risk, go/no-go recommendation. At checkpoints or before a deadline."
argument-hint: "[milestone-name|current] [--review full|lean|solo]"
user-invocable: true
allowed-tools: Read, Glob, Grep, Write, Agent, AskUserQuestion, Bash(bash "*/.claude/skills/milestone-review/../../hooks/yaml-helper.sh" resolve_config *)
model: sonnet
---

!`bash "${CLAUDE_SKILL_DIR}/../../hooks/yaml-helper.sh" resolve_config --keys review_mode,automation,workflow`

以上为解析结果——直接使用；`--review` 会覆盖本次运行的 `review_mode`。若无
配置块 → 使用 `.claude/docs/config-resolution.md` 中的默认值。

# 里程碑评审



## 输入不足——在生成任何报告之前先检查此项

**如果本技能所需的输入不存在，答案就是"无法运行"——而不是一份填好的报告。**
先检查，若检查失败则停止。

1. 列出本技能读取的输入（数据文件、既往报告、profiler 输出、测试结果、注册表、源代码）。
2. 对每一项记录 `FOUND` 或 `ABSENT`——而不是"假定存在"。
3. 如果某个章节所需的任何输入为 ABSENT，该章节即为
   **`NOT ASSESSED — NO DATA`**。不要估算它，不要从相邻产物推断它，也不要留下一个
   待填的必填单元格让下一个读模板的人去填。
4. 如果**所有**必需输入均为 ABSENT，则停止，并将
   **`NOT ASSESSED — NO DATA`** 作为整个结论报告，同时说明缺失了什么以及由哪个技能
   产出它。

**`NOT ASSESSED` 的结论是一种成功。** 当没有数据时，它是对"数据说明了什么？"这一
问题的正确且有价值的回答。它防止的失败模式很具体：一份结论枚举中没有"无法运行"
状态的报告会产生**虚假的通过**——例如资产审计在一个既无资产也无标准的项目上返回
COMPLIANT，或者性能剖析在零 profiler 数据、从未设定预算的情况下报告"相对 16.67ms
预算有 >99% 余量"。

**没有证据永远不等于证据表明不存在。** 一次扫描因为没有文件可扫描而找不到匹配项，
并没有验证任何东西。要说明发生了这两种情况中的哪一种——读者无法从一个绿色的结果
中分辨出来。

---

## 阶段 0：解析参数

提取里程碑名称（`current` 或某个具体名称）。

完整的检查模式见 `.claude/docs/director-gates.md`。各个门禁的定义位于
`.claude/docs/director-gates/[gate-id].md`——被派生的 agent 会读取它自己的门禁文件；
不要在父会话中读取它。


每次 `AskUserQuestion` 调用都遵循 `.claude/docs/automation-modes.md`
（collaborative 总是询问 · guided 仅重大事项询问 · autonomous 记录并继续；
`automation_always_ask` 类别总是提示）。

---

## 阶段 1：加载里程碑数据

如果 `production/milestones/` 存在，则从中读取里程碑定义。如果参数为 `current`，
使用最近修改的里程碑文件。

> **没有任何技能会写入 `production/milestones/`**——定义是依据
> `.claude/docs/templates/milestone-definition.md` 手工编写的，因此大多数项目都没有
> 该目录。当该目录不存在或为空时，请说明这一点，并仅依据 sprint 报告进行评审；
> 不要编造定义。对 `current` 要小心：本技能会将自己的输出写为
> `[milestone-name]-review.md`，因此最近修改的匹配项可能是先前的*评审*而非
> 定义。选择时跳过以 `-review.md` 结尾的文件。

从 `production/sprints/` 收集属于该里程碑的各个 sprint 的 sprint 报告。
先确定分母（用 glob 列出它们，计数为 **N**），然后扫描里程碑评审实际汇总的章节，
而不是通读每份报告：

```
Grep pattern="^## (Sprint Goal|Capacity|Tasks|Carryover|Risks|Progress|Burndown Assessment|Emerging Risks|Definition of Done)" glob="production/sprints/sprint-*.md" output_mode="content" -A 12
```

> **这些备选标题是 `/sprint-plan` 实际输出的标题**（`## Sprint Goal`，
> 而不是 `## Goal`）——并非里程碑评审可能预期的标题。一个只匹配到一个真实标题的
> 模式仍会返回非零计数，因此下面的零匹配逃生通道永远不会触发，评审只会汇总每份
> 报告的一小部分，却声称覆盖完整。

当某份 sprint 报告被扫描的章节指向其自身之外，或当它什么都没匹配到时，请完整读取
该报告——零匹配的报告早于模板，必须读取，绝不能悄悄地从里程碑历史中丢弃。
报告任何未贡献内容的 sprint：一份悄悄遗漏某个 sprint 的里程碑总结会同时低估工作量
和进度延误。

**被阻塞的故事**——Blocked 表以及传给 PR-MILESTONE 的被阻塞故事计数——不在 sprint
报告被扫描的章节中。请在它们被记录的地方读取：`production/sprint-status.yaml` 中
`status: blocked` 的故事（连同其 `blocker` 字段），以及对于该 sprint 之外的故事，
执行一次 grep：

```
Grep pattern="^> \*\*Status\*\*: Blocked|BLOCKED:" glob="production/epics/**/story-*.md" output_mode="content"
```

每个被阻塞的故事都放入 Blocked 表中，归在其 epic 文件夹所实现的功能之下，并附上其
阻塞原因（yaml 的 `blocker` 字段或故事中的 `BLOCKED:` 说明）。若既无故事文件也无
`sprint-status.yaml`，则 Blocked 表和被阻塞故事计数为 `NOT ASSESSED — NO DATA`，
而不是零。

---

## 阶段 2：扫描代码库健康状况

- 扫描指示未完成工作的 `TODO`、`FIXME`、`HACK` 标记
- 从 `production/qa/bugs/` 按严重程度统计未关闭的 bug 以用于质量指标（对
  `**Severity**` 和 `**Status**` 行执行一次 grep，与 `/bug-triage` 的做法相同）；
  若没有 bug 文件，则 bug 相关行是 `NOT ASSESSED — NO DATA`，而不是零
- 如果 `production/risk-register/` 存在，检查风险登记册（依据
  `.claude/docs/templates/risk-register-entry.md` 手工编写；没有技能会写入它，
  因此缺失是正常的——请注明这一点，而不是悄悄跳过风险评估）

---

## 阶段 3：生成里程碑评审

```markdown
# Milestone Review: [Milestone Name]

## Overview
- **Target Date**: [Date]
- **Current Date**: [Today]
- **Days Remaining**: [N]
- **Sprints Completed**: [X/Y]

## Feature Completeness

### Fully Complete
Only a feature whose Status is `Complete` goes here or counts toward the completion percentage; a Deferred feature stays in its denominator, named with the milestone it moved to.

| Feature | Acceptance Criteria | Test Status |
|---------|-------------------|-------------|

### Partially Complete
| Feature | % Done | Remaining Work | Risk to Milestone |
|---------|--------|---------------|------------------|

### Blocked
A started feature whose stories are Blocked goes here, not under Partially
Complete — name the blocker, so the review says why it stalled, not only that
the count moved.

| Feature | Blocked Stories | Blocker | Next Action / Owner |
|---------|----------------|---------|---------------------|

### Not Started
| Feature | Priority | Can Cut? | Impact of Cutting |
|---------|----------|----------|------------------|

## Quality Metrics
- **Open S1 Bugs**: [N] -- [List]
- **Open S2 Bugs**: [N]
- **Open S3 Bugs**: [N]
- **Test Coverage**: [X%]
- **Performance**: [Within budget? Details]

## Code Health
- **TODO count**: [N across codebase]
- **FIXME count**: [N]
- **HACK count**: [N]
- **Technical debt items**: [List critical ones]

## Risk Assessment
| Risk | Status | Impact if Realized | Mitigation Status |
|------|--------|-------------------|------------------|

## Velocity Analysis
- **Planned vs Completed** (across all sprints): [X/Y tasks = Z%]
- **Trend**: [Improving / Stable / Declining]
- **Adjusted estimate for remaining work**: [Days needed at current velocity]

## Scope Recommendations
### Protect (Must ship with milestone)
- [Feature and why]

### At Risk (May need to cut or simplify)
- [Feature and risk]

### Cut Candidates (Can defer without compromising milestone)
- [Feature and impact of cutting]

## Go/No-Go Assessment

**Recommendation**: [NOT ASSESSED / GO / CONDITIONAL GO / NO-GO]

**Conditions** (if conditional):
- [Condition 1 that must be met]
- [Condition 2 that must be met]

**Rationale**: [Explanation of the recommendation]

## Action Items
| # | Action | Owner | Deadline |
|---|--------|-------|----------|
```

---

## 阶段 3b：Producer 风险评估

**评审模式检查**——在派生 PR-MILESTONE 之前应用：
- `solo` → 跳过。注明："PR-MILESTONE skipped — Solo mode." 呈现 Go/No-Go 章节，但不含
  producer 结论。
- `lean` → 跳过（不是 PHASE-GATE）。注明："PR-MILESTONE skipped — Lean mode." 呈现
  Go/No-Go 章节，但不含 producer 结论。
- `full` → 照常派生。

在生成 Go/No-Go 建议之前，通过 `Agent` 使用门禁 **PR-MILESTONE**
（`.claude/docs/director-gates/pr-milestone.md`）派生 `producer`。

传入：里程碑名称与目标日期、当前完成百分比、被阻塞故事计数、来自 sprint 报告的
速度数据（若有）、可裁剪候选清单。

在 Go/No-Go 章节内联呈现 producer 的评估。producer 的结论（ON TRACK / AT RISK /
OFF TRACK）会影响总体建议。

若为 OFF TRACK，在生成建议之前使用 `AskUserQuestion`：
- 提示："Producer verdict: OFF TRACK. The milestone is in jeopardy. This review will recommend NO-GO. How do you want to proceed?"
- 选项：
  - `[A] Accept NO-GO — generate the full review with that recommendation`
  - `[B] Override to CONDITIONAL GO — I'll document the accepted risks myself`
  - `[C] Stop — I want to address blockers before generating the review`

若为 AT RISK，使用 `AskUserQuestion`：
- 提示："Producer verdict: AT RISK. Milestone may slip. How should the Go/No-Go section be framed?"
- 选项：
  - `[A] CONDITIONAL GO — include producer's conditions in the review`
  - `[B] NO-GO — conditions cannot be met in time`
  - `[C] GO — I accept the risk and want to proceed`

若为 NOT ASSESSED：指出缺失的输入——它不是 ON TRACK，绝不要据此建议 GO。补充该
输入并重新运行 PR-MILESTONE，或者建议 NOT ASSESSED——或者在评审自身的发现要求时
建议 CONDITIONAL GO / NO-GO（等级见 `.claude/docs/director-gates.md`）。

不要针对 OFF TRACK 结论给出 GO；仅当用户明确选择上述 [B] 时才给出 CONDITIONAL GO。

---

## 阶段 4：保存评审

向用户呈现评审。

询问："May I write this to `production/milestones/[milestone-name]-review.md`?"

若同意，写入该文件，必要时创建目录。结论：**COMPLETE**——里程碑评审已保存。

若不同意，在此停止。结论：**BLOCKED**——用户拒绝写入。

---

## 阶段 5：后续步骤

- 如果该里程碑标志着一个开发阶段边界，运行 `/gate-check` 以获得正式的阶段门禁结论。
- 运行 `/sprint-plan`，依据上述范围建议调整下一个 sprint（在 `workflow: minimal` 下
  没有 sprint，改为调整 brief 的构建顺序）。
