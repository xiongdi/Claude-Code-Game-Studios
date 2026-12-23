# 阶段 6：在 review 模式 full 下的评审关卡

仅当 `review_gate` 行显示 `skill-gates=run` 时才阅读。在阶段 7 报告之前运行两个关卡。每个 agent 读取各自的关卡文件；不要在此处读取。

## QL-TEST-COVERAGE

在 `qa.level: minimal` 时跳过（注明 `QL-TEST-COVERAGE skipped — qa.level minimal`），对于 Config/Data 类型的故事也跳过（没有代码测试）。

将评审交给 `qa-lead` agent，关卡为 **QL-TEST-COVERAGE**。简报：

- **目标：** 判断故事的测试是否覆盖了所规定的内容，而不仅仅是文件是否存在。
- **提供给它：** 故事路径和类型；阶段 4 找到的测试文件（确切路径，或“未找到”）；故事的 `## QA Test Cases` 和 `## Acceptance Criteria`；GDD 中该系统的验收标准和边界情况，或“该系统没有 GDD”（在 `workflow: minimal` 下，故事自身的标准即为规范）。
- **返回：** ADEQUATE、GAPS、INADEQUATE，或 NOT ASSESSED 并指明缺失的输入，同时列出缺口。
- **边界：** 它不写入任何文件。

根据裁决采取行动：

- **ADEQUATE：** 继续。
- **GAPS：** 建议性 — “QA lead 发现覆盖缺口：[列表]。故事可以关闭；在后续故事中处理这些缺口。”
- **INADEQUATE：** 阻塞性 — “关键逻辑未经测试：[列表]。”
- **NOT ASSESSED：** 绝不视为 ADEQUATE。补充输入并重新运行，或将其带入裁决，此时故事最多保持 NOT ASSESSED。

## LP-CODE-REVIEW

尚无实现文件：跳过，注明 `LP-CODE-REVIEW skipped — no implementation files found`，且 Reviewed by 为 `self, no independent review`。

将评审交给 `lead-programmer` agent，关卡为 **LP-CODE-REVIEW**。简报：

- **目标：** 对照故事的 GDD 章节和适用的 ADR 评审其实现。
- **提供给它：** 实现文件路径、故事路径、GDD 路径和章节、ADR 路径。它按章节读取 GDD 和 ADR，绝不读取全文。
- **返回：** APPROVE、CONCERNS、REJECT，或 NOT ASSESSED 并指明缺失的输入。
- **边界：** 它不编辑任何文件。

根据裁决采取行动：

- **APPROVE：** Reviewed by 为 `lead-programmer`。
- **CONCERNS：** 询问：“lead programmer 提出了顾虑。你希望如何继续？”选项：修改被标记的问题 / 接受并继续 / 进一步讨论。
- **REJECT：** 在问题修复之前，不得给出 COMPLETE 裁决。
- **NOT ASSESSED：** 绝不视为 APPROVE。补充输入并重新运行，或将其带入裁决，此时故事最多保持 NOT ASSESSED。
