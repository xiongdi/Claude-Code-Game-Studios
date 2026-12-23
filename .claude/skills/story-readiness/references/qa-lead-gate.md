# 阶段 5：QA 负责人评审（QL-STORY-READY）

仅当 `review_gate` 行显示 `skill-gates=run`（`review_mode: full`）时才阅读本节。

将评审交给 `qa-lead` 代理，每个故事一次，门禁为
**QL-STORY-READY**。该代理会读取自己的门禁文件；不要在此处读取它。

简报：
- **目标：** 判断本故事的验收标准是否足够可测试，以便据此进行实现。
- **提供给它：** 故事路径；其类型（Logic / Integration / Visual/Feel / UI /
  Config/Data），门禁会据此分支；每一条验收标准，逐字提供；
  它所覆盖的需求（TR-ID 及文本）；每个依赖项及其状态
  （存在、Draft、缺失）；本次运行的结论。
- **返回：** ADEQUATE、GAPS 并附列表、INADEQUATE 并附列表，或 NOT
  ASSESSED 并指明缺失的输入。
- **边界：** 它读取故事以及简报中指定的文件；它不做任何编辑。

根据其报告采取行动：

- **ADEQUATE**：故事通过。
- **GAPS**：展示缺口，然后询问：“你希望如何处理这些？”选项：
  起草修复 / 接受并继续 / 进一步讨论。
- **INADEQUATE**：故事未达到 READY。结论至少变为 NEEDS WORK
  （BLOCKED 保持 BLOCKED）。列出缺口，重述结论，然后询问是
  起草修复还是仍然继续。如果用户选择继续，结论保持不变，
  报告写明“proceeding despite QL-STORY-READY: INADEQUATE (user override)”。
  绝不静默给出 READY。
- **NOT ASSESSED**：门禁未作出任何判断；绝不可将其解读为 ADEQUATE。指明
  缺失的输入，并提出补充该输入并重新运行门禁。否则，READY
  结论变为 NOT ASSESSED；NEEDS WORK 和 BLOCKED 保持不变。
