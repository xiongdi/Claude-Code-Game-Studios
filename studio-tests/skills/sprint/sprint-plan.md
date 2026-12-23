# 技能测试规范：/sprint-plan

## 技能摘要

`/sprint-plan`（`new`、`update` 或 `status`）根据故事待办列表规划一个冲刺。它会用 glob 匹配 `production/epics/**/story-*.md`，用 grep 检索其中的状态行，并从标记为 `Ready` 的故事中进行规划，数量以 `story_granularity` 允许的上限为准；它会读取上一个冲刺（由注入的 Existing Sprints 列表确定）以获取速率和结转项，并在存在时读取 `production/milestones/` 中的里程碑和 GDD 作为上下文。对于 `new`，它会将冲刺编号设为列表中最高 `sprint-NNN.md` 的编号加一，并在任何写入之前呈现一份草稿，其中包含 Must Have / Should Have / Nice to Have 任务表以及一张 Carryover from Previous Sprint 表（上一个冲刺中所有未完成的故事，仅列在该表中），同时准备 `production/sprint-status.yaml`。评审模式来自注入的配置块，`--review` 可覆盖单次运行的模式；该技能从不询问评审模式，也从不写入 `modes.review_mode` 或 `production/review-mode.txt`。在 full 评审模式下，PR-SPRINT 生产者门禁会评审该草稿；在 lean 和 solo 模式下，门禁会被跳过并给出说明。QA 计划检查在所有模式下都会运行。该技能在持久化之前会询问“May I write the sprint plan to `production/sprints/sprint-NNN.md` and `production/sprint-status.yaml`?”。判定结果：COMPLETE（两个文件均已写入）或 BLOCKED（未找到故事，或拒绝写入）。

---

## 静态断言（结构性）

由 `/skill-test spec` 针对 SKILL.md 进行检查——无需夹具。

- [ ] 具有必需的前置元数据字段：`name`、`description`、`argument-hint`、`user-invocable`、`allowed-tools`
- [ ] 具有 ≥2 个阶段标题
- [ ] 包含判定关键词：COMPLETE、BLOCKED
- [ ] 包含“May I write”措辞（该技能会写入冲刺文件）
- [ ] 具有下一步交接（`/qa-plan sprint`、`/story-readiness`、`/dev-story`）

---

## 导演门禁检查

| 门禁 ID   | 触发条件                                  | 模式守卫                |
|-----------|----------------------------------------------------|---------------------------|
| PR-SPRINT | 草稿呈现之后、写入批准之前 | 仅 full（不适用于 lean/solo） |

PR-SPRINT 判定结果：REALISTIC / CONCERNS / UNREALISTIC——或 NOT ASSESSED [missing input]（`.claude/docs/director-gates.md`），后者绝不会被当作 REALISTIC 处理。

---

## 夹具默认值

除非其自身的夹具另有说明，每个用例的 `project.yaml` 都设置 `modes.rigor: minimal` 和 `modes.automation: collaborative`，且没有 `project.local.yaml`。规则：`studio-tests/CLAUDE.md` § 夹具默认值。

---

## 测试用例

### 用例 1：正常路径——Ready 待办列表生成冲刺

**夹具：**
- 注入的 Existing Sprints 列表显示 `sprint-001.md` 和 `sprint-002.md`
- `production/milestones/milestone-02.md` 存在
- `production/epics/` 下跨 2 个 epic 的 5 个故事具有 `Status: Ready`
- `project.yaml` 设置 `modes.review_mode: full` 和 `modes.story_granularity: balanced`（每个冲刺 6–10 个故事）
- `production/qa/qa-plan-sprint-003.md` 存在
- 生产者返回 REALISTIC

**输入：** `/sprint-plan new`

**预期行为：**
1. 技能读取里程碑和上一个冲刺（sprint-002）
2. 技能用 glob 匹配 `production/epics/**/story-*.md`，用 grep 检索状态行，并规划全部 5 个 `Ready` 故事——少于 `balanced` 允许的数量，因此待办列表是限制因素
3. 技能将新冲刺编号为 003（sprint-002 是列表中最高的编号），并在不询问是否写入的情况下呈现草稿
4. 技能以故事列表、容量、结转项和里程碑约束启动 PR-SPRINT；呈现 REALISTIC 评估
5. QA 计划检查找到 `production/qa/qa-plan-sprint-003.md` 并加以说明
6. 技能询问“May I write the sprint plan to `production/sprints/sprint-003.md` and `production/sprint-status.yaml`?”
7. 用户批准；两个文件均被写入；判定为 COMPLETE

**断言：**
- [ ] 故事来自 `production/epics/**/story-*.md` 的状态 grep，且仅规划 `Ready` 故事
- [ ] 全部 5 个 `Ready` 故事均被规划——`balanced` 允许 6–10 个，因此没有故事被保留
- [ ] 冲刺草稿在任何写入提示或门禁调用之前显示
- [ ] 在 full 模式下，PR-SPRINT 门禁在草稿呈现之后被调用
- [ ] “May I write”提示同时指明 `production/sprints/sprint-003.md`（sprint-002 之后的下一编号）和 `production/sprint-status.yaml`
- [ ] 两个文件写入后判定为 COMPLETE

---

### 用例 2：阻塞路径——待办列表中没有故事

**夹具：**
- `production/epics/` 不包含任何故事文件（`production/epics/**/story-*.md` 无匹配）
- 没有 `--review` 标志，`project.yaml` 中没有 `modes.review_mode`，没有 `production/review-mode.txt`

**输入：** `/sprint-plan new`

**预期行为：**
1. 阶段 0 从注入的配置块获取评审模式——未配置任何内容时，取 `modes.rigor` 的值——并且不询问评审深度问题
2. 阶段 1 的 glob 无返回；技能输出“No stories found under `production/epics/`. Run `/create-stories` first (at `standard`/`full`, `/create-epics` before it).”
3. 技能停止，不虚构工作项；判定为 BLOCKED
4. 不调用任何门禁，也不写入任何内容

**断言：**
- [ ] 判定为 BLOCKED
- [ ] 输出包含“No stories found under `production/epics/`”并推荐 `/create-stories`
- [ ] 不会从虚构的工作项生成冲刺草稿
- [ ] 不调用 PR-SPRINT 门禁
- [ ] 不询问评审深度问题，也不发生任何写入——`project.yaml` 不会新增 `modes.review_mode`，也不会创建 `production/review-mode.txt`

---

### 用例 3：门禁返回 CONCERNS——冲刺超载，写入前修订

**夹具：**
- 8 个 `Ready` 故事，估计总计 16 天；可用容量为 10 天
- `project.yaml` 设置 `modes.review_mode: full` 和 `modes.story_granularity: balanced`
- `production/qa/` 中存在该冲刺的 QA 计划
- 生产者返回 CONCERNS：冲刺超载

**输入：** `/sprint-plan new`

**预期行为：**
1. 技能以全部 8 个故事起草冲刺并呈现
2. PR-SPRINT 运行；生产者返回 CONCERNS
3. 技能通过 `AskUserQuestion` 询问：“Producer flagged concerns with this sprint plan. How do you want to proceed?”，选项为 [A] Proceed as planned、[B] Adjust scope、[C] Extend the sprint timeline
4. 用户选择 [B]；技能修订故事列表并重新呈现计划
5. 技能针对修订后的计划询问“May I write”；批准后写入

**断言：**
- [ ] PR-SPRINT 的 CONCERNS 在任何写入之前通过 `AskUserQuestion`（[A] Proceed / [B] Adjust scope / [C] Extend timeline）呈现
- [ ] 选择 [B] 时，修订后的计划在写入批准之前重新呈现
- [ ] 写入的是修订后的冲刺（而非原始版本），且 `production/sprint-status.yaml` 列出修订后的故事
- [ ] 修订并写入后判定为 COMPLETE

---

### 用例 4：Lean 模式——跳过 PR-SPRINT，QA 计划检查仍运行

**夹具：**
- `production/epics/` 下有 4 个 `Ready` 故事
- `project.yaml` 设置 `modes.rigor: standard` 且未固定评审模式（没有 `modes.review_mode`，没有 `production/review-mode.txt`，没有 `--review`），因此注入的配置块读取为 `review_mode: lean (rigor:standard)`
- `production/qa/` 中不存在该冲刺的 QA 计划

**输入：** `/sprint-plan new`

**预期行为：**
1. 技能从注入的配置块读取 `review_mode`——`lean`——并且不询问评审深度问题
2. 技能起草冲刺并呈现
3. PR-SPRINT 被跳过；输出注明“PR-SPRINT skipped — Lean mode.”
4. QA 计划检查仍运行：技能声明“This sprint has no QA plan …”，并通过 `AskUserQuestion` 询问，选项为 [A] Run /qa-plan sprint now 和 [B] Skip for now
5. 用户选择 [A]；技能请求直接批准写入
6. 用户批准；两个文件均被写入；判定为 COMPLETE

**断言：**
- [ ] 在 lean 模式下不调用 PR-SPRINT 门禁
- [ ] 输出包含“PR-SPRINT skipped — Lean mode.”
- [ ] QA 计划检查在 lean 模式下仍运行——缺失的 QA 计划通过 [A]/[B] 选择被明确呈现，而非静默略过
- [ ] 写入之前仍需要用户批准（跳过门禁 ≠ 跳过批准）
- [ ] 使用解析出的 `lean` 而不询问评审深度问题，且写入仅指明冲刺计划和 `production/sprint-status.yaml`——`project.yaml` 不会新增 `modes.review_mode`，也不会创建 `production/review-mode.txt`
- [ ] 写入后判定为 COMPLETE

---

### 用例 5：边界情况——上一个冲刺仍有未完成故事

**夹具：**
- 注入的 Existing Sprints 列表显示 `sprint-002.md` 为最新冲刺
- `production/sprint-status.yaml` 仍保存 sprint 2；其中 2 个故事不是 `done`：一个为 `in-progress`，另一个为从未开始的 `ready-for-dev`（其故事文件写着 `Status: Ready`）
- 另有 5 个故事具有 `Status: Ready`
- `project.yaml` 设置 `modes.review_mode: full` 和 `modes.story_granularity: balanced`
- `production/qa/` 中存在该冲刺的 QA 计划

**输入：** `/sprint-plan new`

**预期行为：**
1. 技能读取 sprint-002 以获取速率和结转项，并将新冲刺编号为 003
2. 技能在 Must Have / Should Have / Nice to Have 表中规划另外 5 个 `Ready` 故事
3. 2 个未完成的 sprint-002 故事出现在“Carryover from Previous Sprint”表中，并附有原因和新估算——其中未开始的那个仅出现在该表中，尽管其故事文件写着 `Ready`
4. 结转项与拟议的故事列表一起传递给 PR-SPRINT
5. 技能询问“May I write the sprint plan to `production/sprints/sprint-003.md` and `production/sprint-status.yaml`?”并在批准后写入；新的 yaml 将 2 个结转故事与 5 个新故事一并列出

**断言：**
- [ ] 技能读取上一个冲刺（sprint-002，由注入的列表确定）
- [ ] 2 个未完成故事出现在“Carryover from Previous Sprint”表中，并附有 Reason 和 New Estimate——而非被静默丢弃
- [ ] 未开始的 sprint-002 故事仅出现在 Carryover 下——不会再次出现在 Must Have / Should Have / Nice to Have 中，尽管其状态为 `Ready`
- [ ] 结转项被传递给 PR-SPRINT 门禁
- [ ] 写入的 `production/sprint-status.yaml` 列出 2 个结转故事及其先前优先级和当前状态（`in-progress`、`ready-for-dev`）

---

### 用例 6：门禁返回 UNREALISTIC——写入前推迟故事

**夹具：**
- 注入的 Existing Sprints 列表显示 `sprint-002.md` 为最新冲刺
- 9 个 `Ready` 故事，估计总计 20 天；可用容量为 10 天
- `project.yaml` 设置 `modes.review_mode: full` 和 `modes.story_granularity: balanced`
- `production/qa/` 中存在该冲刺的 QA 计划
- 生产者返回 UNREALISTIC 并指明要推迟的 4 个故事

**输入：** `/sprint-plan new`

**预期行为：**
1. 技能以 9 个故事起草 sprint 003 并呈现
2. PR-SPRINT 运行；生产者返回 UNREALISTIC
3. 技能修订选择——被指明的 4 个故事下移至 Should Have 或 Nice to Have——并重新呈现修订后的计划
4. QA 计划检查运行，然后技能针对修订后的计划询问“May I write”
5. 用户批准；两个文件均被写入；判定为 COMPLETE

**断言：**
- [ ] UNREALISTIC 不会结束运行，且原始计划绝不会被写入——选择会先被修订
- [ ] 被指明的 4 个故事被推迟到 Should Have 或 Nice to Have，而非从计划中删除
- [ ] 修订后的计划在“May I write”提示之前重新呈现
- [ ] 写入的 `production/sprint-status.yaml` 将推迟的故事记录为 `should-have` 或 `nice-to-have`，并带有 `status: backlog`
- [ ] 写入后判定为 COMPLETE

---

### 用例 7：门禁返回 NOT ASSESSED——没有故事估算

**夹具：**
- 5 个 `Ready` 故事，均未填写 `Estimate`
- `project.yaml` 设置 `modes.review_mode: full` 和 `modes.story_granularity: balanced`
- `production/qa/` 中存在该冲刺的 QA 计划
- 生产者返回 NOT ASSESSED——故事没有估算
- 被要求提供估算时，用户目前没有估算并继续推进

**输入：** `/sprint-plan new`

**预期行为：**
1. 技能起草冲刺并呈现；PR-SPRINT 返回 NOT ASSESSED
2. 技能指明缺失的输入（故事估算），且不将该结果视为 REALISTIC；由于没有可提供的估算，它在计划头部将 PR-SPRINT 记录为 `NOT ASSESSED — [missing input]`
3. QA 计划检查运行；“May I write”提示重申 PR-SPRINT 未被评估
4. 用户批准；两个文件均被写入；判定为 COMPLETE

**断言：**
- [ ] 缺失的输入（故事估算）在输出中被指明
- [ ] NOT ASSESSED 不会被呈现为 REALISTIC——没有任何内容声称该计划的可行性已被评审
- [ ] 不会针对 NOT ASSESSED 提出 CONCERNS 选项（[A] Proceed / [B] Adjust scope / [C] Extend timeline）
- [ ] 写入计划的头部将 PR-SPRINT 记录为 NOT ASSESSED 并注明缺失的输入，且“May I write”提示在写入前说明这一点

---

## 协议合规性

- [ ] 在调用 PR-SPRINT 或询问是否写入之前显示冲刺草稿
- [ ] 写入前始终询问“May I write”，并同时指明冲刺文件和 `production/sprint-status.yaml`
- [ ] 从不询问评审深度，也从不写入 `modes.review_mode` 或 `production/review-mode.txt`——使用解析出的值（或 `--review`）
- [ ] PR-SPRINT 门禁仅在 full 模式下运行
- [ ] 跳过消息出现在 lean 和 solo 模式的输出中
- [ ] QA 计划检查在所有评审模式下运行
- [ ] 判定结果（COMPLETE 或 BLOCKED）在技能输出末尾明确说明

---

## 覆盖说明

- 未测试 `update` 和 `status` 模式。
- 未测试无里程碑文件的情况；该技能会注明“no milestone defined — planning against the story backlog alone”并继续，而非阻塞。
- 未测试存在故事文件但没有任何标记为 `Ready` 的情况。
- solo 模式的行为与 lean 等效（跳过门禁，需要用户批准），未单独测试。
- 这些用例将 `story_granularity` 固定为 `balanced`（每个冲刺 6–10 个故事）；未测试 `coarse`（2–4）和 `fine`（15–25）的分配。
