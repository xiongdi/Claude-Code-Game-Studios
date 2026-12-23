# 阶段 4：制作人评审（PR-EPIC）

仅当 `review_gate` 行显示 `skill-gates=run`（`review_mode: full`）时才阅读此内容。
在范围内每个史诗都已定义之后、任何写入之前运行一次。该 agent 会读取其
自己的门控文件；不要在此处读取它。

将评审交给 `producer` agent，门控为 **PR-EPIC**。简报：

- **目标：** 判断本层的史诗结构是否切实可行地交付。
- **提供给它：** 阶段 3 中定义的每个史诗及其范围摘要和主导 ADR 数量、正在处理的层、里程碑时间线以及团队容量（来自 `production/milestones/` 和 `project.yaml` 的 `team.size`，或“未记录”）。
- **返回：** REALISTIC、CONCERNS、UNREALISTIC，或 NOT ASSESSED 并指出缺失的输入，附上理由。
- **边界：** 它不写入任何文件。

根据裁决采取行动：

- **REALISTIC：** 进入阶段 5。
- **CONCERNS：** 询问“制作人对史诗结构提出了担忧。你希望如何继续？”选项：按计划继续——我接受这些担忧 / 修改史诗边界 / 停止——我想重新考虑范围。修改：更改史诗，再次展示它们，并再次运行评审。停止：`Verdict: BLOCKED — user is rethinking the epic scope`。
- **UNREALISTIC：** 提议拆分范围过大的史诗或合并范围过小的史诗，展示修订后的史诗，并在写入之前再次运行评审。
- **NOT ASSESSED：** 它不算 REALISTIC。指出缺失了什么，然后补充它并再次运行；或者，当用户选择在没有它的情况下继续时，进入阶段 5，并在回复和结束块中声明 `PR-EPIC: NOT ASSESSED — [input]`。

在评审解决之前，不要写入任何史诗。
