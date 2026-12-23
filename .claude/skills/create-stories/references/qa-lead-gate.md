# 阶段 5：QA 负责人审查（QL-STORY-READY）

仅当 `review_gate` 行显示 `skill-gates=run`（`review_mode: full`）时才阅读。
在故事起草完成之后、阶段 6 的写入询问之前运行此步骤。

**先检查已有的 QA 计划。** 查找最新的 `production/qa/qa-plan-*.md`。如果其
Automated Tests Required 部分包含本史诗中故事的规格（按标题或 slug 匹配），
它们可以代替智能体生成的规格。若两者存在差异，询问：
"这些故事应携带哪些测试规格？" 选项：QA 计划的 / QA 负责人的 / 暂无。
选择"暂无"会写入
`*Test cases not yet defined — run /qa-plan to generate them.*`。这绝不会增加
第二次交接。

**将审查交给 `qa-lead` 智能体一次**，门禁为 **QL-STORY-READY**。该智能体
读取自己的门禁文件；不要在此处读取它。一份报告同时包含判定结果和规格：
绝不要为规格再交给它第二项任务。

简报：
- **目标：** 评判每个已起草故事的验收标准是否可测试，并为通过的故事编写
  测试规格。
- **提供给它：** 完整的故事列表（内联提供，因为尚无故事文件，故事本身代替
  门禁的路径），每个故事包含其验收标准、类型，以及来自 `tr-registry.yaml`
  的 TR-ID 及其需求文本；以及史诗 GDD 的验收标准供参考。
- **返回：** 对每个故事给出 ADEQUATE、GAPS、INADEQUATE 或 NOT ASSESSED
  （并指明缺失的输入）。对每个 ADEQUATE 的故事，按以下格式给出其规格块：
  Logic 和 Integration 每条标准一个 Given/When/Then，Visual/Feel 和 UI
  使用手动步骤。
- **边界：** 它不写入任何文件。

根据每个故事的判定结果采取行动：

- **ADEQUATE：** 保留其规格。
- **GAPS：** 询问："你希望如何处理被标记的标准？" 选项：修订它们 / 接受并
  继续 / 进一步讨论。在得到答复之前不做任何修订。选择修订：起草新的标准，
  展示它们，并在一次后续简报中仅将这些故事发回给智能体。选择接受：标准
  保持不变，该故事的 QA Test Cases 写为
  `*Test cases not yet defined — run /qa-plan to generate them.*`
- **INADEQUATE：** 该故事按现状无法编写。与用户一起修订其标准（起草、展示、
  确认），然后向智能体索取其规格。如果用户不愿修订，则将其从本次运行中
  移除，并在阶段 6 列表中将其列为已移除。
- **NOT ASSESSED：** 不算 ADEQUATE。指明缺失的输入，然后补充它并再次询问，
  或者在不带规格的情况下编写该故事（使用 `/qa-plan` 行），并在阶段 6 列表
  中标记为 `QL-STORY-READY: NOT ASSESSED — [input]`。

故事只有在达到 ADEQUATE 时才携带规格：不可测试的标准无法被正确构建。规格
写入故事的 `## QA Test Cases`；用户依据它们进行构建，而不自行发明新的规格。

Logic 和 Integration：

```
Test: [criterion text]
  Given: [precondition]
  When: [action]
  Then: [expected result]
  Edge cases: [boundary values or failure states]
```

Visual/Feel 和 UI：

```
Manual check: [criterion text]
  Setup: [how to reach the state]
  Verify: [what to look for]
  Pass condition: [an unambiguous pass]
```
