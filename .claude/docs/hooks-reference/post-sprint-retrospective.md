# Hook: post-sprint-retrospective

## 触发条件

在每个冲刺结束时手动触发（通常由 producer agent 或人类开发者调用）。

## 目的

通过分析冲刺数据自动生成回顾的起点：计划了什么与完成了什么、速度变化、缺陷趋势以及常见阻碍。这不是 git hook，而是通过 `producer` agent 调用的工作流 hook。

## 实现

这是一个工作流 hook，而不是 git hook。通过运行以下命令调用：

```
@producer Generate sprint retrospective for Sprint [N]
```

producer agent 应当：

1. **读取冲刺计划**，来源为 `production/sprints/sprint-[N].md`
2. **计算指标**：
   - 计划任务数与已完成任务数
   - 计划故事点数与已完成故事点数（如使用）
   - 上一冲刺遗留的结转项
   - 冲刺中途新增的任务
   - 平均任务完成时间
3. **分析模式**：
   - 最常见的阻碍
   - 哪个 agent/领域未完成的工作最多
   - 哪些估算最不准确
4. **生成回顾**：

```markdown
# Sprint [N] Retrospective

## Metrics
| Metric | Value |
|--------|-------|
| Tasks Planned | [N] |
| Tasks Completed | [N] |
| Completion Rate | [X%] |
| Carryover from Previous | [N] |
| New Tasks Added | [N] |
| Bugs Found | [N] |
| Bugs Fixed | [N] |

## Velocity Trend
[Sprint N-2]: [X] | [Sprint N-1]: [Y] | [Sprint N]: [Z]
Trend: [Improving / Stable / Declining]

## What Went Well
- [Automatically detected: tasks completed ahead of estimate]
- [Facilitator adds team observations]

## What Went Poorly
- [Automatically detected: tasks that were carried over or cut]
- [Automatically detected: areas with significant estimate overruns]
- [Facilitator adds team observations]

## Blockers
| Blocker | Frequency | Resolution Time | Prevention |
|---------|-----------|----------------|-----------|

## Action Items for Next Sprint
| # | Action | Owner | Priority |
|---|--------|-------|----------|

## Estimation Accuracy
| Area | Avg Planned | Avg Actual | Accuracy |
|------|------------|-----------|----------|
```

5. **保存**到 `production/sprints/sprint-[N]-retro.md`
