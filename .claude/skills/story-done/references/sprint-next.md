# 阶段 8：存在冲刺计划时的下一个故事

仅当 `production/sprints/` 中存在冲刺计划时才阅读。

1. 阅读 `production/sprints/` 中最新的冲刺计划。
2. 找出处于 Ready 或 Not Started 状态、不等待未完成故事、且属于 Must Have 或 Should Have 层级的故事。

```
### Next Up
The following stories are ready to pick up:
1. [Story name] — [one line] — Est: [estimate]
2. [Story name] — [one line] — Est: [estimate]

Run `/story-readiness [path]` to confirm a story is ready before starting.
```

**所有 Must Have 故事均为 Complete 或 Blocked：** 打印收尾序列。

```
### Sprint Close-Out Sequence
All Must Have stories are complete. QA sign-off is required before advancing.
1. `/smoke-check sprint` — the critical path still works end to end
2. `/team-qa sprint` — test case execution, bug triage, sign-off report
3. `/retrospective` — what went well, what didn't, action items
4. `/gate-check` — only when advancing a stage, after `/team-qa` returns
   APPROVED or APPROVED WITH CONDITIONS
5. `/sprint-plan new` — the next sprint
```

Should Have 故事仍未开始：将它们列在序列旁边，以便用户现在关闭冲刺或引入更多工作。

**没有就绪的故事，Must Have 故事仍在进行中：** “没有更多可开始的故事——[N] 个 Must Have 故事仍在进行中。在冲刺收尾前先完成这些。”

检查点的 **Next step** 指明向用户展示的同一个故事或步骤。
