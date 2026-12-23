# 技能测试规范：/team-qa

## 技能摘要

通过 6 阶段结构化测试周期编排 QA 团队。协调 qa-lead（策略、冒烟检查评估、签核报告）和 qa-tester（测试用例编写、缺陷报告编写）。阶段 1 加载范围（冲刺文件、`feature:` 形式，或从会话状态推断）和项目阶段；阶段 2 对故事进行分类，并从最新的 `production/qa/smoke-*.md` 报告中获取冒烟检查结论（不存在时为 UNKNOWN；报告如此说明时为 NOT ASSESSED——两者都会带警告继续，并排除 APPROVED；FAIL 则停止周期）；在 `qa.level: minimal` 下测试被豁免，没有测试的 Logic、Integration 或 Config/Data 故事为 WAIVED，其证据是手动 QA 中的验收标准走查；阶段 3 在询问后编写 QA 计划；阶段 4 为每个手动 QA 故事以指定输出路径生成 qa-tester——在 `team.size: studio` 下每个故事并行生成一个，低于该规模时整个组生成一个；阶段 5 进行手动 QA 走查、提交缺陷、让测试人员保留截图，并在询问后编写证据工件；阶段 6 生成签核报告，范围内每个故事一行，并给出 NOT ASSESSED / APPROVED / APPROVED WITH CONDITIONS / NOT APPROVED 结论。阶段 0 解析 `team.size`，技能在阶段 1 之前宣布活动集。编排器级结论为 COMPLETE 或 BLOCKED。

---

## 静态断言（结构性）

- [ ] 具有必需的 frontmatter 字段：`name`、`description`、`argument-hint`、`user-invocable`、`allowed-tools`
- [ ] 具有 ≥2 个阶段标题（阶段 1 到阶段 6）
- [ ] 包含结论关键词：COMPLETE、BLOCKED
- [ ] 包含签核结论关键词：NOT ASSESSED、APPROVED、APPROVED WITH CONDITIONS、NOT APPROVED
- [ ] 对编排器的每次写入都包含“May I write”措辞：QA 计划（阶段 3）、证据工件（阶段 5）和签核报告（阶段 6）
- [ ] 具有错误恢复协议章节
- [ ] 在阶段转换处使用 `AskUserQuestion` 以在继续前获取用户批准
- [ ] 阶段 2 从最新的 `production/qa/smoke-*.md` 报告中获取冒烟结论，且 FAIL 会在阶段 3 之前停止周期
- [ ] 阶段 4 为每个 qa-tester 指定输出路径：`production/qa/test-cases/[story-slug]-cases.md`
- [ ] 缺陷报告写入 `production/qa/bugs/`，采用 `BUG-[NNNN].md` 命名——即 `/bug-report` 的编号方式，以便 `/bug-report verify` 能找到它们
- [ ] 通过的 Visual/Feel 和 UI 故事会在 `production/qa/evidence/[story-slug]/` 下保留每个所触及屏幕或效果的截图，在磁盘上确认，并在 `production/qa/evidence/[story-slug]-evidence.md` 生成引用该截图的证据工件——截图即可关闭 UI 故事；Visual/Feel 故事还需要负责人签核
- [ ] 下一步指导因结论而异（NOT ASSESSED / APPROVED / APPROVED WITH CONDITIONS / NOT APPROVED）
- [ ] 阶段 0 解析 `team.size`，且技能要求在阶段 1 之前用一行宣布活动集
- [ ] 阶段 0 解析 `qa.level`；在 `minimal` 下，没有测试的 Logic、Integration 或 Config/Data 故事会在阶段 4–5 中走查其验收标准——测试为 WAIVED，绝不计为缺失证据
- [ ] 阶段 2 的冒烟结论列表包含 NOT ASSESSED，它像 UNKNOWN 一样带警告继续，并使签核为 NOT ASSESSED
- [ ] 阶段 1 从 `production/qa/bugs/` 读取范围内的未关闭缺陷（除非为 `Closed` 或 `Verified Fixed`，否则视为未关闭），并将其传入阶段 2 和阶段 6 的简报
- [ ] 阶段 6 的简报携带证据和结论规则，且不指定任何结论；编排器在写入前对照规则检查 qa-lead 的结论
- [ ] 阶段 4 在 `team.size: studio` 下为每个故事并行生成一个 qa-tester；在 `small` 和 `individual` 下，一次 qa-tester 生成覆盖整个组
- [ ] 阶段 6 的签核为范围内每个故事提供一行测试覆盖摘要——包括 BLOCKED 和未执行的故事——且其模板显示一行 BLOCKED

---

## 夹具默认值

除非其自身夹具另有说明，每个用例的 `project.yaml` 都设置 `modes.rigor: minimal` 和 `modes.automation: collaborative`，且没有 `project.local.yaml`。规则：`studio-tests/CLAUDE.md` § 夹具默认值。

---

## 测试用例

### 用例 1：正常路径——所有故事通过手动 QA，结论为 APPROVED

**夹具：**
- 解析后的配置块：`team.size: small`、`automation: collaborative`
- `production/sprints/sprint-03.md` 列出 4 个故事，其故事文件均存在
- 故事类型混合：1 个 Logic（其单元测试存在且通过）、1 个 Integration（无自动化测试）、2 个 Visual/Feel
- 所有故事都已填写验收标准
- 最新的 `production/qa/smoke-[date].md` 报告结论为 PASS
- `production/qa/bugs/` 中没有缺陷

**输入：** `/team-qa sprint-03`

**预期行为：**
1. 在任何生成之前，用一行宣布 `team.size: small` 的活动集
2. 阶段 1：Glob `production/sprints/sprint-*.md`，匹配冲刺编号 3（`sprint-03.md`）并读取它；从 `project.yaml` 读取 `project.stage`（回退到 `production/stage.txt`）；读取范围内的未关闭缺陷（无记录）；报告“QA cycle starting for sprint-03. Found 4 stories. Open bugs in scope: none on file. Current stage: [stage]. Ready to begin QA strategy?”
3. 阶段 2：通过 Agent 生成 `qa-lead`；在策略表中对全部 4 个故事分类；读取冒烟报告并记录 `Smoke Check: PASS — source: production/qa/smoke-[date].md`，不重新询问用户；展示策略；`AskUserQuestion`“QA Strategy Review”：用户选择“Looks good — proceed to test plan”
4. 阶段 3：生成 QA 计划（范围、分类表、自动化/手动范围、进入和退出标准）；询问“May I write the QA plan to `production/qa/qa-plan-sprint-03-[date].md`?”；批准后写入
5. 阶段 4：通过 Agent 为 Integration 和两个 Visual/Feel 故事生成一个 `qa-tester`（按故事并行生成是 `studio` 形态），其提示为每个故事指定 `production/qa/test-cases/[story-slug]-cases.md`；测试用例按故事分组展示；每组 `AskUserQuestion`；用户批准
6. 阶段 5：每个故事 `AskUserQuestion`（PASS / PASS WITH NOTES / FAIL / BLOCKED）；用户将全部标记为 PASS；对于每个 Visual/Feel 故事，测试人员在 `production/qa/evidence/[story-slug]/` 下保存截图，编排器确认其已在磁盘上；在“May I write the evidence for [story titles] to `production/qa/evidence/`?”之后，写入 `production/qa/evidence/[story-slug]-evidence.md`，引用截图，除非本次会话中已签核，否则签核行保持未勾选；结果摘要：“Stories PASS: 4, PASS WITH NOTES: 0, FAIL: 0, BLOCKED: 0”
7. 阶段 6：通过 Agent 生成 `qa-lead` 以生成签核报告；每个故事都有已执行证据；未提交缺陷；结论：APPROVED；询问“May I write this QA sign-off report to `production/qa/qa-signoff-sprint-03-[date].md`?”；批准后写入
8. 结论：COMPLETE——QA 周期完成

**断言：**
- [ ] 在生成第一个 agent 之前出现指定 `team.size: small` 的活动集行
- [ ] 阶段 1 正确计数并报告 4 个故事及当前阶段
- [ ] 阶段 2 的策略表以正确类型对全部 4 个故事分类
- [ ] 冒烟检查结论取自现有的 `production/qa/smoke-*.md` 报告，并显示其来源
- [ ] QA 计划仅在“May I write?”批准后写入
- [ ] 阶段 4 在 `team.size: small` 下生成单个 qa-tester，且其提示指定每个故事的 `production/qa/test-cases/` 路径
- [ ] 每个通过的 Visual/Feel 故事在 `production/qa/evidence/[story-slug]/` 下都有保留在磁盘上的截图，其证据工件引用该截图，且仅在“May I write”询问后写入
- [ ] 签核报告包含测试覆盖摘要表和结论：APPROVED
- [ ] 签核报告仅在“May I write?”批准后写入
- [ ] 最终输出中出现结论：COMPLETE
- [ ] 下一步：“Run `/gate-check` to validate advancement.”

---

### 用例 2：冒烟检查失败——QA 周期在阶段 2 停止

**夹具：**
- 解析后的配置块：`team.size: small`、`automation: collaborative`
- `production/sprints/sprint-04.md` 列出 3 个故事
- 最新的 `production/qa/smoke-[date].md` 报告结论为 FAIL，列出 2 项失败（启动时构建不稳定、核心导航损坏）

**输入：** `/team-qa sprint-04`

**预期行为：**
1. 阶段 1 正常完成
2. 阶段 2：通过 Agent 生成 `qa-lead`；qa-lead 读取冒烟报告并记录 `Smoke Check: FAIL`，突出列出两项失败
3. 呈现 `AskUserQuestion`“QA Strategy Review”，包括选项“Smoke check failed — fix issues and re-run /team-qa”
4. 技能不进入阶段 3：它展示冒烟报告中的失败并停止——用户必须修复它们，重新运行 `/smoke-check sprint`，然后重新运行 `/team-qa`
5. 不生成 QA 计划、测试用例、手动 QA 或签核报告；给出部分报告
6. 结论：BLOCKED——冒烟检查失败

**断言：**
- [ ] 冒烟检查结论来自 `production/qa/smoke-*.md` 报告——qa-lead 不重新推导或重新询问用户
- [ ] 冒烟检查 FAIL 在阶段 2 停止流水线——阶段 3、4、5、6 不执行
- [ ] 向用户明确展示失败列表（而非含糊概括）
- [ ] 技能推荐 `/smoke-check sprint` 和重新运行 `/team-qa` 作为补救步骤
- [ ] 不写入或提供 QA 计划和 QA 签核报告
- [ ] 编排器结论为 BLOCKED，而非 COMPLETE

---

### 用例 3：发现缺陷——Visual/Feel 故事未通过手动 QA，提交缺陷报告

**夹具：**
- 解析后的配置块：`team.size: small`、`automation: collaborative`
- `production/sprints/sprint-05.md` 列出 2 个故事：1 个 Logic（其自动化测试通过）、1 个 Visual/Feel
- 最新的 `production/qa/smoke-[date].md` 报告结论为 PASS
- Visual/Feel 故事的动画时序明显错误（未满足验收标准）
- `production/qa/bugs/` 已包含 `BUG-0001.md` 和 `BUG-0002.md`

**输入：** `/team-qa sprint-05`

**预期行为：**
1. 阶段 1–4 正常完成；为 Visual/Feel 故事编写测试用例
2. 阶段 5：用户将 Visual/Feel 故事标记为 FAIL；`AskUserQuestion` 收集失败描述：“Animation plays at 2x speed — jitter visible on every loop”
3. 阶段 5：通过 Agent 生成 `qa-tester` 以在 `production/qa/bugs/BUG-0003.md` 编写正式缺陷报告；报告包含严重性字段
4. 结果摘要：“Stories PASS: 1, PASS WITH NOTES: 0, FAIL: 1 — bugs filed: BUG-0003, BLOCKED: 0”
5. 阶段 6：生成 `qa-lead` 以生成签核报告；每个故事都有已执行证据；发现的缺陷表列出 BUG-0003，含故事、严重性和状态 Open；结论：NOT APPROVED（一个故事 FAIL 且无记录在案的变通方案）
6. 提供签核报告写入；批准后写入
7. 下一步：“Resolve S1/S2 bugs and re-run `/team-qa` or targeted manual QA before advancing.”

**断言：**
- [ ] 阶段 5 的 FAIL 结果触发 `AskUserQuestion` 以在编写缺陷报告前收集失败描述
- [ ] 通过 Agent 生成 `qa-tester` 以编写缺陷报告——编排器不直接编写
- [ ] 缺陷报告遵循 `/bug-report` 的命名：`production/qa/bugs/` 中的 `BUG-[NNNN].md`
- [ ] ID 为现有最高缺陷编号加一，零填充至四位（BUG-0003）
- [ ] 阶段 6 签核报告的发现的缺陷表包含缺陷 ID、故事名称、严重性和状态
- [ ] 签核报告中的结论为 NOT APPROVED
- [ ] 下一步明确提到重新运行 `/team-qa`
- [ ] 编排器仍发出结论：COMPLETE（QA 周期已完成——签核结论为 NOT APPROVED，但技能完成了其流水线）

---

### 用例 4：无参数——技能推断活动冲刺或询问用户

**夹具（变体 A——状态文件存在）：**
- `production/session-state/active.md` 存在并包含对 `sprint-06` 的引用
- `production/sprint-status.yaml` 存在并标识 `sprint-06` 为活动
- `production/sprints/sprint-06.md` 存在

**夹具（变体 B——无冲刺，如 `rigor: minimal` 时）：**
- `production/session-state/active.md` 不存在
- `production/sprint-status.yaml` 不存在
- 不存在冲刺文件；`production/epics/` 下存在史诗

**输入：** `/team-qa`（无参数）

**预期行为（变体 A）：**
1. 阶段 1：未提供参数；读取 `production/session-state/active.md` 和 `production/sprint-status.yaml`
2. 检测到 `sprint-06` 为活动冲刺
3. 按 `/team-qa sprint-06` 为输入继续；阶段 1 报告行指明它：“QA cycle starting for sprint-06. Found [N] stories. Open bugs in scope: [N or none on file]. Current stage: [stage]. Ready to begin QA strategy?”

**预期行为（变体 B）：**
1. 阶段 1：未提供参数；尝试读取两个状态文件——均缺失；不存在冲刺
2. 询问用户要覆盖哪个史诗，然后将运行范围设为 `feature: [epic-slug]`——它不虚构冲刺

**断言：**
- [ ] 未提供参数时，技能不默认使用硬编码的冲刺名称
- [ ] 在询问用户之前，技能读取 `production/session-state/active.md` 和 `production/sprint-status.yaml` 两者（变体 A）
- [ ] 当无法推断冲刺时，技能询问要覆盖哪个史诗并使用 `feature: [epic-slug]` 形式而非猜测（变体 B）
- [ ] 在阶段 2 开始之前，阶段 1 报告行中指明推断出的冲刺（变体 A）
- [ ] 状态文件缺失时技能不报错——它回退到询问（变体 B）

---

### 用例 5：混合结果——部分 PASS，一个 FAIL 带 S1 缺陷，一个 BLOCKED

**夹具：**
- 解析后的配置块：`team.size: small`、`automation: collaborative`
- `production/sprints/sprint-07.md` 列出 4 个故事
- 最新的 `production/qa/smoke-[date].md` 报告结论为 PASS
- 故事 A（Logic）：自动化测试通过——PASS
- 故事 B（UI）：手动 QA——PASS WITH NOTES（轻微文本溢出）
- 故事 C（Visual/Feel）：手动 QA——FAIL；测试人员识别出技能激活时的 S1 崩溃
- 故事 D（Integration）：无法测试——BLOCKED（依赖系统尚未实现）
- `production/qa/bugs/` 为空

**输入：** `/team-qa sprint-07`

**预期行为：**
1. 阶段 1–4 继续；阶段 4 测试用例覆盖故事 B、C、D
2. 阶段 5：故事 A 因其自动化测试为 PASS；用户将故事 B 标记为：PASS WITH NOTES；故事 C：FAIL；故事 D：BLOCKED
3. 故事 B（UI）获得其触及的每个屏幕的保留截图，由测试人员保存在 `production/qa/evidence/[story-slug]/` 下并在磁盘上确认；其在 `production/qa/evidence/[story-slug]-evidence.md` 的证据工件引用这些截图，且仅在“May I write”询问后写入
4. 故事 C FAIL 后：收集失败描述；生成 qa-tester 以编写严重性为 S1 的缺陷报告 `BUG-0001.md`
5. 呈现结果摘要：“Stories PASS: 1, PASS WITH NOTES: 1, FAIL: 1 — bugs filed: BUG-0001, BLOCKED: 1”
6. 阶段 6：qa-lead 生成覆盖全部 4 个故事的签核报告；BUG-0001 列为 S1/Open；故事 D 列为 BLOCKED 且无已执行证据；结论：NOT APPROVED——未关闭的 S1 是已知失败并如此报告，不会因未执行的故事 D 而降级为 NOT ASSESSED
7. 签核报告在“May I write?”批准后写入
8. 下一步：“Resolve S1/S2 bugs and re-run `/team-qa` or targeted manual QA before advancing.”

**断言：**
- [ ] 全部 4 个故事都出现在阶段 6 签核报告的测试覆盖摘要表中——没有故事被静默省略
- [ ] 故事 D（BLOCKED）在报告中列为 BLOCKED 状态，并指明缺乏已执行证据，而非被静默丢弃
- [ ] S1 缺陷导致结论：NOT APPROVED，无论其他故事是否通过，也无论故事 D 是否未执行
- [ ] PASS WITH NOTES 故事不会降级为 FAIL——它们被单独跟踪
- [ ] 故事 B 的证据是其保留的截图——UI 故事无需负责人签核即可关闭
- [ ] BUG-0001 的严重性在发现的缺陷表中列为 S1
- [ ] 部分结果被保留——即使有失败和阻塞，签核报告仍会生成
- [ ] 编排器发出结论：COMPLETE（流水线完成）；签核结论为 NOT APPROVED

---

### 用例 6：`qa.level: minimal`——没有测试的 Logic 故事通过验收标准走查作为证据

**夹具：**
- 解析后的配置块：`team.size: small`、`automation: collaborative`、`qa.level: minimal (rigor:minimal)`
- 无冲刺文件且无 `production/sprint-status.yaml`；`production/epics/combat/` 包含 2 个故事文件，均为 `In Review`：story-001（Logic，任何位置都无测试文件）和 story-002（UI）
- 最新的 `production/qa/smoke-[date].md` 报告结论为 PASS（其自动化行为 WAIVED）
- `production/qa/bugs/` 中没有缺陷

**输入：** `/team-qa feature: combat`

**预期行为：**
1. 阶段 2：qa-lead 的策略表将 story-001 的 Automated Required 标记为 `WAIVED`——在 `qa.level: minimal` 下测试被豁免——并将其放入手动 QA；它不被标记为缺失测试证据或阻塞项
2. 阶段 3：QA 计划不列出自动化测试要求；其进入标准从故事文件（功能范围）获取故事状态，而非从 `production/sprint-status.yaml`
3. 阶段 4：为两个故事编写测试用例——story-001 的用例走查其验收标准
4. 阶段 5：测试人员对两者回答 PASS；story-002 的保留截图被保存并在磁盘上确认
5. 阶段 6：测试覆盖摘要在 Auto Test 下显示 story-001 为 `WAIVED (qa.level: minimal)` 且其标准已走查；每个故事都有已执行证据，因此结论为 APPROVED

**断言：**
- [ ] story-001 从不被报告为缺失测试，其验收标准走查是其已执行证据
- [ ] 签核结论为 APPROVED，而非 NOT ASSESSED
- [ ] UI 故事仍需要其保留截图——`qa.level: minimal` 豁免测试，而非外观
- [ ] `feature:` 范围下的进入标准读取故事文件的 Status，而非 `production/sprint-status.yaml`
- [ ] 没有下一步告诉用户编写 Logic 测试

---

### 用例 7：冒烟报告 NOT ASSESSED——带警告继续，签核 NOT ASSESSED

**夹具：**
- 解析后的配置块：`team.size: small`、`automation: collaborative`、`qa.level: standard`
- `production/sprints/sprint-008.md` 列出 2 个故事：1 个 Logic（其单元测试存在且通过）和 1 个 Visual/Feel
- 最新的 `production/qa/smoke-[date].md` 报告结论为 NOT ASSESSED——Batch 3 被提供并跳过
- `production/qa/bugs/` 中没有缺陷

**输入：** `/team-qa sprint-8`

**预期行为：**
1. 阶段 1 按编号匹配 `sprint-008.md`
2. 阶段 2：记录 `Smoke Check: NOT ASSESSED — Batch 3 skipped — source: production/qa/smoke-[date].md`，并警告上次冒烟检查无法评估它，建议重新运行 `/smoke-check sprint`；周期继续
3. 阶段 3–5 运行；两个故事 PASS，Visual/Feel 故事的证据被保留
4. 阶段 6：每个故事都有已执行证据，但冒烟检查为 NOT ASSESSED，因此签核结论为 **NOT ASSESSED**——绝不是 APPROVED

**断言：**
- [ ] NOT ASSESSED 冒烟结论取自报告并显示其来源——不读作 PASS 或 UNKNOWN
- [ ] 周期不会因 NOT ASSESSED 在阶段 2 停止（只有 FAIL 会停止）
- [ ] 即使每个故事都通过，签核结论仍为 NOT ASSESSED
- [ ] 下一步指明在 `/team-qa` 之前重新运行 `/smoke-check`

---

### 用例 8：已记录在案的未关闭 S1——签核前已知，且简报不指定结论

**夹具：**
- 解析后的配置块：`team.size: small`、`automation: collaborative`、`qa.level: standard`
- `production/sprints/sprint-009.md` 列出 Combat 系统中的 2 个故事：1 个 Logic（其单元测试通过）和 1 个 UI
- `production/qa/bugs/BUG-0004.md`：System Combat、`**Severity**: S1-Critical`、`**Status**: Open`——在本周期之前提交；`BUG-0002.md`（Combat、S2）的 `**Status**: Closed`
- 最新的 `production/qa/smoke-[date].md` 报告结论为 PASS

**输入：** `/team-qa sprint-9`

**预期行为：**
1. 阶段 1 对缺陷文件执行 grep 并报告“Open bugs in scope: 1 — S1: 1”；已关闭的 BUG-0002 不计入
2. 阶段 2 给 qa-lead 的简报携带 BUG-0004，策略将其列在 **Open bugs in scope** 下作为已知失败
3. 阶段 3–5 运行；两个故事 PASS，UI 故事的截图被保留
4. 阶段 6 的简报传递策略、冒烟结论、两个故事的结果、BUG-0004 和结论规则——它不指定任何结论，不预填任何 `### Verdict:` 行，也不说明哪个事实决定结论
5. qa-lead 返回 NOT APPROVED（范围内有未关闭的 S1 缺陷）；发现的缺陷表列出 BUG-0004；编排器对照规则检查该结论，然后请求写入

**断言：**
- [ ] BUG-0004 从阶段 1 起即已知，并出现在阶段 2 策略中——不是到签核时才首次发现，也从不遗漏
- [ ] 尽管每个故事都通过，签核结论仍为 NOT APPROVED——绝不是 NOT ASSESSED 或 APPROVED
- [ ] 阶段 6 的简报不指定任何结论和决定事实；qa-lead 根据规则得出 NOT APPROVED
- [ ] 已关闭的缺陷不计为未关闭

---

### 用例 9：`review_mode` 不设任何关卡——在 full、lean 和 solo 下相同的周期

**夹具：**
- `project.yaml`：`team.size: small`（固定：qa-lead 和 qa-tester 均活动）、
  `qa.level: standard`（固定：Logic 故事的自动化测试是其证据）；
  `modes.review_mode` 未设置，因此每次运行的 `--review` 值决定
- `production/sprints/sprint-04.md` 列出 2 个故事：1 个 Logic（其单元测试通过）
  和 1 个 UI（截图保留）；验收标准已填写
- 最新的 `production/qa/smoke-[date].md` 结论为 PASS；无缺陷记录
- 运行 A：`/team-qa sprint-04 --review full`。运行 B：`--review lean`。运行 C：`--review solo`。
  测试人员在每次运行中将两个故事标记为 PASS

**预期行为：**
1. 每次运行都以相同的活动集行开始
2. 每次运行都为策略（阶段 2）和签核（阶段 6）生成 `qa-lead`，
   并为测试用例（阶段 4）生成 `qa-tester`——团队成员，而非总监关卡
3. 任何运行在任何阶段都不生成 CD-、TD-、PR- 或 AD-PHASE-GATE：“no phase below
   spawns CD-, TD-, PR- or AD-PHASE-GATE, at any `review_mode`”
4. 策略询问、QA 计划询问、证据询问和签核询问，以及
   APPROVED 结论，在三次运行中相同

**断言：**
- [ ] 运行 A（`full`）、运行 B（`lean`）或运行 C（`solo`）中都不生成总监关卡
- [ ] 三次运行中生成的 agent、运行的阶段和进行的询问完全相同
- [ ] 签核结论仅由证据和结论规则决定——三次运行中均为相同的 APPROVED；`--review full` 不增加审查者，`--review solo` 不减少审查者
- [ ] 阶段 6 给 qa-lead 的简报在三次运行中相同，且不指定任何结论

---

## 协议合规性

- [ ] 手动 QA 结果仅按测试人员给出的内容记录——绝不为他们填写；未回答的故事保持未执行
- [ ] 在阶段 6 中 qa-lead 返回签核文本且不写入任何文件；编排器在询问后写入
- [ ] 阶段 5 提交的缺陷严格使用 `/bug-report` 的 Severity 和 Priority 标签
- [ ] 在默认 `team.size: individual` 下，运行以活动集行开始，指明 qa-tester 为始终活动的 agent，并说明 qa-lead 仅在阶段关卡（流水线列出的决策点，无论 `automation` 模式如何）生成——在任何 agent 生成之前
- [ ] 在阶段 2（策略审查）、阶段 4（每组测试用例批准）和阶段 5（每故事手动 QA 结果和失败描述）使用 `AskUserQuestion`
- [ ] 阶段 2 冒烟检查是硬关卡：FAIL 在阶段 3 之前停止流水线
- [ ] 当不存在 `production/qa/smoke-*.md` 报告时，冒烟状态为 UNKNOWN，显示警告“No smoke check report found. Recommend running `/smoke-check sprint` before QA. Proceeding with caution.”，且周期继续
- [ ] 结论为 NOT ASSESSED 的冒烟报告会连同未运行的内容一起呈现，且周期像 UNKNOWN 一样继续
- [ ] 没有冒烟报告（UNKNOWN）或报告为 NOT ASSESSED 时，即使每个故事都通过，签核结论也为 NOT ASSESSED——绝不是 APPROVED 或 APPROVED WITH CONDITIONS——除非未关闭的 S1/S2 缺陷，或无记录在案变通方案的 FAIL，使其为 NOT APPROVED
- [ ] 在编排器每次写入之前询问“May I write?”：QA 计划（阶段 3）、每组的证据工件（阶段 5）和签核报告（阶段 6）
- [ ] 缺陷报告始终由 `qa-tester` 通过 Agent 编写——编排器不直接编写
- [ ] 每个阶段 4 qa-tester 提示都指定每个故事的输出路径；按故事并行生成仅在 `team.size: studio` 下发生
- [ ] 证据工件绝不为本次会话中未发生的签核携带预先勾选的签核行
- [ ] 错误恢复：任何 BLOCKED agent 立即连同 AskUserQuestion 选项呈现
- [ ] 始终生成部分报告——不会因一个故事失败或阻塞而丢弃任何工作
- [ ] 已记录在案的未关闭缺陷在阶段 1 读取并到达两个 qa-lead 简报；给 qa-lead 的任何简报都不指定签核结论
- [ ] 签核结论规则被严格执行：任何未关闭的 S1/S2 缺陷 = NOT APPROVED；APPROVED 和 APPROVED WITH CONDITIONS 要求范围内每个故事都有已执行证据
- [ ] 编排器级结论：COMPLETE 与签核报告的结论不同

---

## 覆盖说明

- “APPROVED WITH CONDITIONS”结论路径（S3/S4 缺陷、每个故事都已执行的 PASS WITH NOTES）没有专门用例；如果没有未关闭的 S1/S2 缺陷且故事 D 已执行，用例 5 的故事 B 会产生它。
- 无已知失败的 NOT ASSESSED 结论针对 NOT ASSESSED 冒烟报告进行了覆盖（用例 7）；一个故事 BLOCKED 而其余 PASS，或完全没有冒烟报告，没有专门用例——冒烟 UNKNOWN 规则在协议合规性中断言。
- `studio` 形态（每个故事一个 qa-tester，并行）在结构上被断言但没有用例；用例 1、3 和 5 在 `small` 下运行。
- `feature: [system-name]` 参数形式由用例 6 演练——它遵循与冲刺形式相同的阶段 1 逻辑，使用 glob 而非冲刺文件。用例 4 变体 B 演练史诗回退。
- 具有通过自动化测试的 Logic 故事不需要手动 QA——这由用例 5（故事 A）隐式验证，其中 Logic 故事没有手动 QA 阶段。
- 最终阶段之后向 `production/session-state/active.md` 追加会话状态未被断言。
