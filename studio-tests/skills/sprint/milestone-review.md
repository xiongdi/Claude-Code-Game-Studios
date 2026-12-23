# 技能测试规范：/milestone-review

## 技能摘要

`/milestone-review` 依据 `production/milestones/` 中的里程碑定义（若存在）以及 `production/sprints/` 中的冲刺报告，审查里程碑的进展：功能完成度、质量指标、代码健康度、风险、速度、范围建议以及 Go/No-Go 建议（NOT ASSESSED / GO / CONDITIONAL GO / NO-GO）。被阻塞的故事及其阻塞项来自 `production/sprint-status.yaml` 和故事文件，未关闭的缺陷来自 `production/qa/bugs/`。在生成任何报告之前，它会将每个输入记录为 FOUND 或 ABSENT；输入缺失的章节显示为 `NOT ASSESSED — NO DATA`，如果所有必需输入都缺失，则以此作为整个结论并停止。在完整审查模式下，它会在生成 Go/No-Go 建议之前以 PR-MILESTONE 门禁启动 `producer`；producer 的结论（ON TRACK / AT RISK / OFF TRACK）会内联显示，而 AT RISK 或 OFF TRACK 会触发一个 `AskUserQuestion`，询问如何表述该建议。在 lean 和 solo 模式下，该门禁会被跳过并附上说明。该技能在持久化之前会询问“May I write this to `production/milestones/[milestone-name]-review.md`?”。结论：COMPLETE（审查已保存）、BLOCKED（拒绝写入）或 `NOT ASSESSED — NO DATA`（完全没有输入）。

---

## 静态断言（结构性）

由 `/skill-test spec` 对照 SKILL.md 检查——无需 fixture。

- [ ] 具有必需的 frontmatter 字段：`name`、`description`、`argument-hint`、`user-invocable`、`allowed-tools`
- [ ] 具有 ≥2 个阶段标题
- [ ] 包含结论关键词：COMPLETE、BLOCKED、NOT ASSESSED
- [ ] 包含 Go/No-Go 建议取值：GO、CONDITIONAL GO、NO-GO
- [ ] 包含“May I write”措辞（该技能会写入审查文档）
- [ ] 具有下一步交接（`/gate-check`、`/sprint-plan`）

---

## Director 门禁检查

| 门禁 ID       | 触发条件                              | 模式保护                |
|---------------|------------------------------------------------|---------------------------|
| PR-MILESTONE  | 在生成 Go/No-Go 建议之前 | 仅 full（不适用于 lean/solo） |

PR-MILESTONE 结论：ON TRACK / AT RISK / OFF TRACK——或 NOT ASSESSED [missing input]（`.claude/docs/director-gates.md`），在此情况下该技能绝不会建议 GO。

---

## Fixture 默认值

除非某个用例自己的 Fixture 另有说明，否则每个用例的 `project.yaml` 都设置 `modes.rigor: minimal` 和 `modes.automation: collaborative`，且没有 `project.local.yaml`。规则：`studio-tests/CLAUDE.md` § Fixture defaults。

---

## 测试用例

### 用例 1：正常路径——接近完成的里程碑，有一个功能被推迟

**Fixture：**
- `production/milestones/milestone-03.md` 存在（里程碑定义模板），其 Feature List 中有 8 个功能
- 7 个功能具有 `Status: Complete`
- 1 个功能具有 `Status: Deferred`（推迟到 milestone-04）
- `production/sprints/sprint-007.md` 到 `sprint-009.md` 存在，并带有 `/sprint-plan` 写入的标题
- 这些功能对应的故事存在于 `production/epics/` 下；没有一个是 `Blocked`
- `project.yaml` 设置 `modes.review_mode: full`
- producer 返回 ON TRACK

**输入：** `/milestone-review milestone-03`

**预期行为：**
1. 技能读取 `milestone-03.md`，对冲刺报告执行 glob（N = 3）并 grep 其章节，然后 grep 故事文件中的 Blocked 状态（没有）
2. 技能汇总审查：7 个功能列在 Fully Complete 下；被推迟的功能不计为完成
3. 技能以 PR-MILESTONE 启动 `producer`，传入里程碑名称和目标日期、完成百分比、被阻塞故事数（0）、速度数据和削减候选
4. producer 的 ON TRACK 结论内联显示在 Go/No-Go 章节中；不会提出表述问题
5. 技能呈现审查并询问“May I write this to `production/milestones/milestone-03-review.md`?”
6. 用户批准；文件被写入；结论为 COMPLETE

**断言：**
- [ ] 被推迟的功能未列在 Fully Complete 下，且未在完成百分比中计为完成（8 个中的 7 个）
- [ ] 在完整模式下，PR-MILESTONE 在 Go/No-Go 建议之前被启动，并传入完成百分比和被阻塞故事数
- [ ] producer 的 ON TRACK 结论内联出现在 Go/No-Go 章节中，且不会提出表述性的 `AskUserQuestion`（只有 AT RISK 和 OFF TRACK 才会提出）
- [ ] 技能在写入前询问“May I write”，并指明 `production/milestones/milestone-03-review.md`
- [ ] 写入后结论为 COMPLETE

---

### 用例 2：被阻塞的里程碑——producer 返回 OFF TRACK

**Fixture：**
- `production/milestones/milestone-03.md` 列出 5 个功能
- 2 个功能具有 `Status: Complete`
- 3 个功能具有 `Status: Blocked`；每个功能在 `production/epics/[its epic]/` 下有一个故事，其文件带有 `> **Status**: Blocked` 以及一条指明其阻塞项的 `BLOCKED:` 备注
- 冲刺报告存在于 `production/sprints/`；其中未指明任何阻塞项
- `project.yaml` 设置 `modes.review_mode: full`
- producer 返回 OFF TRACK

**输入：** `/milestone-review milestone-03`

**预期行为：**
1. 技能读取里程碑和冲刺报告，然后 grep 故事文件中的 `Blocked` 状态和 `BLOCKED:` 备注；在 Blocked 表中汇总这 3 个被阻塞的功能及其阻塞项
2. 技能启动 PR-MILESTONE，传入 40% 的完成百分比和 3 的被阻塞故事数
3. 在 OFF TRACK 时，技能通过 `AskUserQuestion` 询问：“Producer verdict: OFF TRACK. The milestone is in jeopardy. This review will recommend NO-GO. How do you want to proceed?”，选项为 [A] Accept NO-GO、[B] Override to CONDITIONAL GO、[C] Stop
4. 用户选择 [A]；Go/No-Go 建议为 NO-GO
5. 技能呈现审查，询问“May I write”，并在批准后写入

**断言：**
- [ ] 每个被阻塞的功能都在 Blocked 表中连同其阻塞项一起列出，阻塞项取自其故事的 `BLOCKED:` 备注——冲刺报告不包含任何阻塞项，因此未从故事文件读取的阻塞项即为编造
- [ ] PR-MILESTONE 收到被阻塞故事数（3），该数字从故事文件统计得出
- [ ] OFF TRACK 在生成建议之前触发 `AskUserQuestion`，选项为 Accept NO-GO / Override to CONDITIONAL GO / Stop
- [ ] 选择 [A] 后，建议为 NO-GO——技能不会在 OFF TRACK 结论下给出 GO
- [ ] 在文件写入之前仍会出现“May I write”提示

---

### 用例 3：完整模式——PR-MILESTONE 因范围漂移返回 AT RISK

**Fixture：**
- `production/milestones/milestone-03.md` 列出 6 个已完成功能，其中 2 个不在原始定义中（在里程碑中期添加）
- 冲刺报告存在于 `production/sprints/`
- `project.yaml` 设置 `modes.review_mode: full`
- producer 返回 AT RISK，指出这 2 个新增功能属于范围漂移，并列出缓解措施

**输入：** `/milestone-review milestone-03`

**预期行为：**
1. 技能汇总审查
2. PR-MILESTONE 返回 AT RISK 并附缓解措施
3. 技能通过 `AskUserQuestion` 询问：“Producer verdict: AT RISK. Milestone may slip. How should the Go/No-Go section be framed?”，选项为 [A] CONDITIONAL GO、[B] NO-GO、[C] GO
4. 用户选择 [A]；Go/No-Go 章节显示 CONDITIONAL GO 并列出 producer 的条件
5. 技能呈现审查，询问“May I write”，并在批准后写入

**断言：**
- [ ] producer 的 AT RISK 评估（包括其范围漂移发现）内联显示在 Go/No-Go 章节中——未被压制
- [ ] AT RISK 在文件写入之前触发 `AskUserQuestion`，选项为 CONDITIONAL GO / NO-GO / GO
- [ ] 选择 [A] 后，建议为 CONDITIONAL GO，且其 Conditions 列表包含 producer 的条件
- [ ] 只有在“May I write”被批准后才会写入审查

---

### 用例 4：边界情况——没有里程碑定义也没有冲刺数据

**Fixture：**
- `production/milestones/` 不存在
- `production/sprints/` 不存在
- `production/risk-register/` 不存在
- 代码根目录下不存在任何源文件
- 没有故事文件、没有 `production/sprint-status.yaml`，也没有 `production/qa/bugs/`
- `project.yaml` 设置 `modes.review_mode: full`

**输入：** `/milestone-review current`

**预期行为：**
1. 技能列出其输入并将每个输入记录为 FOUND 或 ABSENT
2. 每个必需输入都是 ABSENT，因此技能停止并报告 `NOT ASSESSED — NO DATA` 作为整个结论
3. 报告指明缺失了什么以及它们来自何处：冲刺报告由 `/sprint-plan` 写入；里程碑定义依据 `.claude/docs/templates/milestone-definition.md` 手工编写
4. 不编造里程碑定义，不启动门禁，不写入文件

**断言：**
- [ ] 技能不会崩溃，也不会用估算值填充审查模板
- [ ] 结论为 `NOT ASSESSED — NO DATA`——不是 GO，也不是 COMPLETE
- [ ] 输出指明缺失的输入以及每个输入的来源（冲刺报告来自 `/sprint-plan`；里程碑来自里程碑定义模板）
- [ ] 不启动 PR-MILESTONE，也不出现“May I write”提示

---

### 用例 5：Lean/Solo 模式——跳过 PR-MILESTONE 门禁

**Fixture：**
- `production/milestones/milestone-03.md` 列出 5 个功能，全部为 `Status: Complete`
- 冲刺报告存在于 `production/sprints/`
- `production/qa/bugs/` 不存在——没有通过 `/bug-report` 提交过缺陷
- `project.yaml` 设置 `modes.review_mode: solo`

**输入：** `/milestone-review milestone-03`

**预期行为：**
1. 技能从注入的配置块中读取 `review_mode`——`solo`
2. 技能汇总审查；由于没有缺陷文件，Quality Metrics 的缺陷行显示为 `NOT ASSESSED — NO DATA`
3. 跳过 PR-MILESTONE；输出注明“PR-MILESTONE skipped — Solo mode.”
4. Go/No-Go 章节在没有 producer 结论的情况下呈现
5. 技能询问“May I write this to `production/milestones/milestone-03-review.md`?”
6. 用户批准；审查文件被写入；结论为 COMPLETE

**断言：**
- [ ] 在 solo 模式下不调用 PR-MILESTONE 门禁
- [ ] 输出包含“PR-MILESTONE skipped — Solo mode.”
- [ ] Go/No-Go 章节不包含 producer 结论（没有归因于 producer 的 ON TRACK / AT RISK / OFF TRACK）
- [ ] Quality Metrics 的缺陷行显示为 `NOT ASSESSED — NO DATA`——而不是“0”——同时有输入的章节仍会生成
- [ ] 写入前仍需要用户批准
- [ ] 写入后结论为 COMPLETE

---

### 用例 6：由 Rigor 推导出的 Lean 模式——跳过 PR-MILESTONE 并附 Lean 说明

**Fixture：**
- `production/milestones/milestone-03.md` 列出 4 个功能，全部为 `Status: Complete`
- 冲刺报告存在于 `production/sprints/`
- `project.yaml` 设置 `modes.rigor: standard` 且未固定审查模式，因此注入的配置块显示为 `review_mode: lean (rigor:standard)`

**输入：** `/milestone-review milestone-03`

**预期行为：**
1. 技能从注入的配置块中读取 `review_mode`——`lean`
2. 技能汇总审查
3. 跳过 PR-MILESTONE；输出注明“PR-MILESTONE skipped — Lean mode.”
4. Go/No-Go 章节在没有 producer 结论的情况下呈现
5. 技能询问“May I write”，在批准后写入；结论为 COMPLETE

**断言：**
- [ ] 在 lean 模式下不调用 PR-MILESTONE 门禁
- [ ] 输出包含“PR-MILESTONE skipped — Lean mode.”——而不是 Solo 说明
- [ ] Go/No-Go 章节不包含 producer 结论
- [ ] 写入前仍需要用户批准，写入后结论为 COMPLETE

---

### 用例 7：门禁返回 NOT ASSESSED——绝不给出 GO

**Fixture：**
- `production/milestones/milestone-03.md` 列出 5 个功能，全部为 `Status: Complete`，但未给出 Target Date
- 冲刺报告存在于 `production/sprints/`；故事存在于 `production/epics/` 下且没有一个是 `Blocked`
- `project.yaml` 设置 `modes.review_mode: full`
- producer 返回 NOT ASSESSED——没有可用于判断的目标日期
- 被询问日期时，用户没有可提供的日期

**输入：** `/milestone-review milestone-03`

**预期行为：**
1. 技能汇总审查并启动 PR-MILESTONE；它返回 NOT ASSESSED
2. 技能指明缺失的输入（目标日期），并将该结果视为既非 ON TRACK，也不构成建议 GO 的理由
3. 审查自身的发现中没有任何内容要求 CONDITIONAL GO 或 NO-GO，因此 Go/No-Go 建议显示为 NOT ASSESSED，并指明缺失的目标日期
4. 技能询问“May I write”，在批准后写入；结论为 COMPLETE

**断言：**
- [ ] Go/No-Go 建议为 NOT ASSESSED——绝不是 GO——尽管每个功能都是 Complete
- [ ] 缺失的目标日期在 Go/No-Go 章节中被指明
- [ ] 对于 NOT ASSESSED 不会提出 AT RISK 和 OFF TRACK 的表述问题
- [ ] 在文件写入之前仍会出现“May I write”

---

## 协议合规性

- [ ] 在生成报告之前将每个输入记录为 FOUND 或 ABSENT；当所有必需输入都缺失时报告 `NOT ASSESSED — NO DATA`，对于任何输入缺失的单个章节也同样如此
- [ ] 在完整模式下，在生成 Go/No-Go 建议之前启动 PR-MILESTONE，并在询问是否写入之前呈现完整审查
- [ ] 在写入审查文档之前始终询问“May I write”
- [ ] PR-MILESTONE 门禁仅在完整模式下运行；跳过消息会出现在 lean 和 solo 输出中
- [ ] 结论明确陈述——COMPLETE、BLOCKED（拒绝写入）或 `NOT ASSESSED — NO DATA`——且 Go/No-Go 建议为 NOT ASSESSED / GO / CONDITIONAL GO / NO-GO 之一

---

## 覆盖说明

- `production/milestones/` 缺失而冲刺报告存在的情况（技能会说明这一点并仅依据冲刺报告进行审查）未被测试。
- `current` 选择跳过以 `-review.md` 结尾的文件的情况未被测试。
- 拒绝写入路径（结论 BLOCKED）未被测试。
- 速度计算的具体细节（故事点与故事数量）在此未验证；它们是审查汇总阶段的实现细节。
