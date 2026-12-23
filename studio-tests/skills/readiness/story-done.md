# 技能测试规范：/story-done

## 技能摘要

`/story-done` 闭合设计与实现之间的循环。在实现完一个故事后运行，它会读取故事文件，从 `docs/architecture/tr-registry.yaml` 重新读取当前的需求文本（绝不使用故事中引用的副本）以及所依据 ADR 的 `## Decision` / `## Consequences`，验证每一条验收标准（自动验证、通过批量 `AskUserQuestion` 验证，或标记为 `DEFERRED — requires playtest session`），构建标准到测试的可追溯性表格，检查测试证据，并检查 GDD/ADR/manifest/范围偏差（分类为 BLOCKING / ADVISORY / OUT OF SCOPE）。随后评审模式决定 QA 覆盖门禁（QL-TEST-COVERAGE）和代码评审步骤（`full` 模式下为 LP-CODE-REVIEW，`lean` 模式下为一个 `/code-review` 问题，`solo` 模式下为记录跳过）。它产出 COMPLETE / COMPLETE WITH NOTES / NOT ASSESSED / BLOCKED 结论，并且只有在一次 `AskUserQuestion` 选择之后，才更新故事文件、可选地追加到 `docs/tech-debt-register.md`，并呈现下一个故事——在没有冲刺计划时，来自 `bash .claude/scripts/story-status.sh`，即 `/next-step` 和 `/sprint-status` 读取的列表，在故事文件写入之后运行。它只在打开截图之后才说明截图显示了什么，并且就行为类标准向用户提问，而不是从代码中直接读出结论。

---

## 静态断言（结构性）

由 `/skill-test spec` 对照 SKILL.md 检查——无需 fixture。

- [ ] 具有必需的 frontmatter 字段：`name`、`description`、`argument-hint`、`user-invocable`、`allowed-tools`
- [ ] 具有 ≥5 个阶段标题（复杂多阶段技能）
- [ ] 包含结论关键词：COMPLETE、COMPLETE WITH NOTES、NOT ASSESSED、BLOCKED
- [ ] `allowed-tools` 包含 Write/Edit，因此存在写入前询问的措辞（"Use `AskUserQuestion` before writing anything"——覆盖故事文件和技术债登记表）
- [ ] 具有下一步交接（从冲刺中呈现下一个故事）

---

## Fixture 默认值

除非某个用例自己的 Fixture 另有说明，每个用例的 `project.yaml` 都设置 `modes.rigor: minimal` 和 `modes.automation: collaborative`，且没有 `project.local.yaml`。规则：`studio-tests/CLAUDE.md` § Fixture defaults。

---

## 测试用例

### 用例 1：正常路径——所有验收标准均满足，无偏差

**Fixture：**
- `project.yaml` 设置 `modes.rigor: standard`（→ `workflow: standard`、`qa.level: standard`、`review_mode: lean`）和 `engine.name: Godot`，因此 `tests/unit/` 是测试根目录
- 故事文件位于 `production/epics/core/story-light-pickup.md`，包含：
  - `Type: Logic` 和 3 条验收标准，均按描述实现：AC-1 "Picking up a light adds it to the inventory"，AC-2 "A pickup at the carry limit is refused"，AC-3 "The picked-up light leaves the world"
  - `TR-light-001`；故事引用了该需求的旧措辞，而 `tr-registry.yaml` 保存的是当前文本，实现与之匹配
  - `ADR: ADR-0003`（Accepted），其指导被遵循
  - 一个 `## Test Evidence` 小节，指明 `tests/unit/light/pickup_test.gd`，该文件存在且每条标准对应一个测试——`test_pickup_adds_to_inventory`、`test_pickup_refused_at_limit`、`test_pickup_removes_world_light`——因此每条标准都映射到一个测试
  - `Status: In Progress`
- `production/session-state/active.md` 中的 `/dev-story` 检查点将该故事列为 **Current task**，并带有 `Run result: OBSERVED — the light leaves the floor and the inventory count rises — production/qa/evidence/story-light-pickup/01-pickup.png`；该图片存在
- 故事中列出的实现文件存在于代码根目录
- `production/sprints/` 中有一个冲刺计划，包含其他 READY / NOT STARTED 的 Must Have 故事

**输入：** `/story-done production/epics/core/story-light-pickup.md`

**预期行为：**
1. 技能读取故事并提取其字段
2. 技能在 `tr-registry.yaml` 中 grep `TR-light-001` 并使用该当前文本
3. 技能映射 ADR 的标题，只读取 `## Decision` 和 `## Consequences`
4. 技能验证每条标准并构建可追溯性表格：AC-1..AC-3 各自映射到其测试函数，全部为 COVERED
5. 找到测试证据——报告为 "Test file present at `<path>`"（存在性，而非通过声明）；检查点的 `Run result: OBSERVED` 连同其保留路径被记录
6. 无偏差
7. 阶段 4b 记录 "QL-TEST-COVERAGE skipped — Lean mode."
8. 阶段 5（lean）询问 "Code review is skipped in lean mode. Did you run `/code-review` on the implemented files?"
9. 完成报告，结论为 COMPLETE
10. `AskUserQuestion` "Verification complete. How do you want to proceed?"；选择 "Close the story" 时，文件被更新
11. 技能呈现冲刺中的下一个就绪故事

**断言：**
- [ ] 需求文本来自 `tr-registry.yaml`，而非故事中过时的引用——措辞差异不产生偏差
- [ ] 技能只读取 ADR 的 `## Decision` 和 `## Consequences` 片段，而非整个文件
- [ ] 每条标准都列出其状态（`auto-verified` / `confirmed` / `FAILS` / `DEFERRED`），并出现在 Criterion | Test | Status 可追溯性表格中
- [ ] 测试证据报告为存在，但不声称测试通过
- [ ] 在 `lean` 模式下，技能询问是否运行了 `/code-review`，并将答案记录在 Completion Notes 的 `Code Review:` 行中
- [ ] 可追溯性表格将 AC-1..AC-3 各自映射到其测试函数，没有 UNTESTED 行
- [ ] 从检查点（其 **Current task** 指明该故事）读取 `Run result:` 行，并连同其保留路径记录
- [ ] 结论为 COMPLETE——每条标准都映射到测试，运行被观察并保留，且不存在偏差
- [ ] 在阶段 7 的 `AskUserQuestion` 之前不编辑任何文件；选择 "Close the story" 时，故事获得 `Status: Complete`、`Last Updated:` 日期和 `## Completion Notes` 小节
- [ ] 完成后，技能从 `production/sprints/` 呈现下一个 READY / NOT STARTED 的 Must Have 或 Should Have 故事，并建议 `/story-readiness [path]`

---

### 用例 2：需要手动或试玩验证的标准

**Fixture：**
- 同用例 1，另加两条标准：
  - (a) "Player sees correct animation on pickup"——没有自动化测试；动画的一帧保留在 `production/qa/evidence/story-light-pickup/02-pickup-anim.png`
  - (b) "Pickup state persists across a full level run"——需要完整游戏构建
- 5 条标准中有 1 条最终没有覆盖测试

**输入：** `/story-done production/epics/core/story-light-pickup.md`

**预期行为：**
1. 标准 (a) 是主观/玩法类标准 → 技能通过批量 `AskUserQuestion` 询问（"Does [criterion]?"——`Yes — passes` / `No — fails` / `Not tested yet`）
2. 用户回答 `Yes — passes`。保留的帧是证据规则所要求的观察；该回答覆盖了静态图无法展示的运动，并计为手动测试
3. 标准 (b) 标记为 `DEFERRED — requires playtest session`，且不阻塞
4. 可追溯性表格显示 (b) 为 UNTESTED；5 条中 1 条（≤50%）→ ADVISORY
5. Completion Notes 列出延迟项以及 "Untested criteria: [AC-N list]. Recommend adding tests in a follow-up story."

**断言：**
- [ ] 技能就不可验证的标准向用户提问，而不是假定其通过，每次调用最多批量 4 个此类问题——行为类标准绝不会通过阅读代码被标记为已验证
- [ ] 在报告说明 `02-pickup-anim.png` 显示了什么之前，先用 `Read` 打开该图片；检查点的 `Run result:` 文本作为 `/dev-story` 的描述被引用，绝不重述为技能自身的观察
- [ ] 仅需试玩的标准标记为 `DEFERRED — requires playtest session`
- [ ] 结论为 COMPLETE WITH NOTES，报告列出 DEFERRED 标准——既非 BLOCKED 也非 NOT ASSESSED，因为 DEFERRED 标准不阻塞，也不触发 NOT ASSESSED 条件
- [ ] 延迟的标准在 Completion Notes 的 `Criteria:` 行中被指明，并附上未测试标准的建议
- [ ] 变体——若用户对 (a) 回答 `No — fails`，该标准为 `FAILS`，结论为 BLOCKED，且技能不会自行进入阶段 7
- [ ] 变体——`production/qa/evidence/` 下没有为该故事保留任何图片，且检查点没有 `Run result:` 行：用户对 (a) 的 `Yes — passes` 是断言而非证据，因此缺失的观察在 Logic 门禁级别被标记（默认 BLOCKING），结论为 BLOCKED——绝不因仅有确认而给出 COMPLETE WITH NOTES
- [ ] 技能在更新故事文件之前仍通过 `AskUserQuestion` 询问

---

### 用例 3：阻塞路径——检测到 GDD 偏差

**Fixture：**
- `project.yaml` 设置 `modes.workflow: full`
- 该故事 TR-ID 在 `tr-registry.yaml` 中的当前文本："Player can carry max 3 light sources"
- 代码根目录中的实现在玩法代码中有 `MAX_CARRIED_LIGHTS = 5`

**输入：** `/story-done production/epics/core/story-light-pickup.md`

**预期行为：**
1. GDD 规则检查（对照当前登记表文本）发现实现与 "max 3" 矛盾
2. 硬编码值检查也标记出应放在数据文件中的玩法字面量
3. 该矛盾被分类为 BLOCKING，并引用其 GDD/TR 参考
4. 结论为 BLOCKED；技能列出必须修复的内容并提供帮助，且不会自行推进到阶段 7
5. 若用户明确要求仍然关闭，则出现阶段 7 菜单（始终询问，即使在自主模式下——`scope_changes`）

**断言：**
- [ ] 技能检测到当前需求文本与实现值之间的不匹配
- [ ] 偏差以中性方式报告为 BLOCKING 并附 GDD/TR 参考——技能不编辑代码或 GDD 来调和它
- [ ] 结论为 BLOCKED，除非用户明确要求仍然关闭，否则不进入阶段 7
- [ ] 关闭 BLOCKED 故事无论自动化模式如何都经过阶段 7 的 `AskUserQuestion`
- [ ] 若通过 "Accept deviations as-is and close anyway" 关闭，偏差记录在 Completion Notes 的 `Deviations:` 行中

---

### 用例 4：边界情况——无参数，自动检测当前故事

**Fixture：**
- `production/session-state/active.md` 将 `production/epics/core/story-oxygen-drain.md` 列为活动故事
- 该故事文件存在，`Status: In Progress`

**输入：** `/story-done`（无参数）

**预期行为：**
1. 技能读取 `production/session-state/active.md` 并取活动故事
2. 技能读取该故事文件并正常继续
3. 完成报告的 `**Story**:` 行指明自动检测到的路径
4. 若 `active.md` 未指明任何故事，技能读取最新的冲刺计划以查找 IN PROGRESS 故事；若有多个，则询问 "Which story are we completing?"；若没有，则询问路径

**断言：**
- [ ] 无参数时，技能首先读取 `production/session-state/active.md`
- [ ] 报告的 `**Story**:` 行指明自动检测到的故事文件
- [ ] 冲刺中有多个进行中的故事时，技能通过 `AskUserQuestion` 询问是哪一个，而不是自行挑选
- [ ] 若任何地方都找不到故事，技能请用户提供路径

---

### 用例 5：总监门禁——各评审模式下的 LP-CODE-REVIEW

**Fixture：**
- `project.yaml` 设置 `modes.workflow: full` 和 `qa.level: standard`（因此 QA 覆盖门禁不会因 `qa.level: minimal` 而被跳过）
- 故事文件位于 `production/epics/core/story-light-pickup.md`，`Type: Logic`
- 所有验收标准已验证，无 GDD 偏差，实现文件存在，且具备用例 1 的运行证据（`Run result: OBSERVED` 检查点及其保留图片）
- 评审模式来自 `modes.review_mode`（旧版镜像 `production/review-mode.txt`）或 `--review`

**用例 5a——full 模式：** `/story-done production/epics/core/story-light-pickup.md --review full`

**预期行为：**
1. 在阶段 3–4 之后，技能以门禁 QL-TEST-COVERAGE 启动 `qa-lead`（除非 `qa.level: minimal` 或为 Config/Data 故事）
2. 技能以门禁 LP-CODE-REVIEW 启动 `lead-programmer`，传入实现文件路径、故事路径、相关 GDD 小节和所依据 ADR
3. 结论（APPROVE / CONCERNS / REJECT）呈现给用户
4. CONCERNS → `AskUserQuestion`：`Revise flagged issues` / `Accept and proceed` / `Discuss further`
5. REJECT → 在问题解决之前不给出阶段 6 结论
6. NOT ASSESSED（缺少某个门禁输入）→ 技能指明缺失的输入，绝不将其读作 APPROVE：要么补上输入并重新运行门禁，要么阶段 6 结论至多为 NOT ASSESSED

**断言（5a）：**
- [ ] 技能在决定是否启动 LP-CODE-REVIEW 之前使用解析后的评审模式
- [ ] 在 full 模式下，LP-CODE-REVIEW 在实现检查之后启动，并带有四项上下文
- [ ] REJECT 结论阻止故事在问题解决之前达到 COMPLETE 结论
- [ ] CONCERNS 结论产生三选项的 `AskUserQuestion`
- [ ] 任一门的 NOT ASSESSED 回答绝不被视为 APPROVE / ADEQUATE：除非补上缺失输入并重新运行门禁，否则结论为 NOT ASSESSED，而非 COMPLETE
- [ ] 即使在 APPROVE 之后，技能在更新故事状态之前仍通过阶段 7 的 `AskUserQuestion` 询问

**用例 5b——lean 模式：** `--review lean`

**断言（5b）：**
- [ ] LP-CODE-REVIEW 不启动
- [ ] 技能询问 "Did you run `/code-review` on the implemented files?"，提供列出的三个选项；三者均继续
- [ ] 记录 "QL-TEST-COVERAGE skipped — Lean mode."

**用例 5c——solo 模式：** `--review solo`

**断言（5c）：**
- [ ] LP-CODE-REVIEW 和 QL-TEST-COVERAGE 均不启动，且不询问代码评审问题
- [ ] 输出记录 "LP-CODE-REVIEW skipped — Solo mode." 和 "QL-TEST-COVERAGE skipped — Solo mode."
- [ ] 技能在将故事标记为 Complete 之前仍要求阶段 7 的 `AskUserQuestion`

---

### 用例 6：`minimal` 下的 UI 故事，无冲刺计划——截图即可关闭

**Fixture：**
- `project.yaml` 设置 `modes.rigor: minimal`（→ `workflow: minimal`、`qa.level: minimal`、`review_mode: solo`）；`production/sprints/` 中没有冲刺计划——brief 的构建顺序就是计划
- `production/epics/mvp/` 包含 `story-001-*.md`（`Status: Complete`）、本故事 `story-002-shop-panel.md`（`Status: In Progress`）和 `story-003-*.md`（`Status: Ready`）
- `story-002-shop-panel.md` 具有 `Type: UI` 和两条标准："The shop panel shows all 6 item slots inside the frame at 1280x720" 和 "Each slot shows its price"
- `production/qa/evidence/story-002-shop-panel/01-shop-open.png` 存在并显示两者；检查点带有 `Run result: OBSERVED` 及该路径；没有证据文档，也没有签核

**输入：** `/story-done production/epics/mvp/story-002-shop-panel.md`

**预期行为：**
1. 在 `qa.level: minimal` 下，Logic、Integration 和 Config/Data 证据检查、>50% 未测试升级以及阶段 4b 被跳过（"QL-TEST-COVERAGE skipped — qa.level minimal."）——但 UI 截图检查会运行
2. 保留的截图满足 UI 门禁；不要求证据文档或签核
3. 阶段 4 只运行 manifest、硬编码值和范围检查（`minimal` 下无 GDD/ADR 可追溯性）；阶段 5 记录 "LP-CODE-REVIEW skipped — Solo mode."
4. 结论为 COMPLETE；在阶段 7 批准之后，故事被标记为 Complete
5. 阶段 8 走无冲刺分支：在故事文件写入之后运行 `bash .claude/scripts/story-status.sh`；`story-003` 位于其第一个 `TODO` 行 → "Run `/dev-story [path]`"

**断言：**
- [ ] UI 截图检查在 `qa.level: minimal` 下运行，且仅凭保留的图片即可满足——UI 故事不要求证据文档或签核
- [ ] 结论为 COMPLETE，而非因缺少签核而 BLOCKED
- [ ] 阶段 8 指明 `story-003` 并直接建议 `/dev-story`——`minimal` 下没有 `/story-readiness` 行，也没有 Sprint Close-Out Sequence
- [ ] 下一个故事来自 `bash .claude/scripts/story-status.sh`，在本故事的 `Status: Complete` 写入之后运行——而非来自对某个 epic 文件夹的 grep
- [ ] 变体——`production/epics/combat/story-001-arena.md` 显示 `**Status:** In Review`：它是 Next Up（脚本首先列出 `IN_REVIEW`，跨所有 epic 文件夹），且 Next Up 行建议 `/story-done [path]` 来关闭它，而非 `/dev-story`
- [ ] 变体——`production/qa/evidence/` 下没有图片且没有 `Run result:` 行：UI 门禁在 `qa.level: minimal` 下仍为 BLOCKING，因此结论为 BLOCKED
- [ ] 变体——`story-003` 为 `Blocked`，指明其阻塞项，且没有其他未完成故事：阶段 8 不打印 Next Up，指明 `story-003` 及其阻塞项，建议清除它，且绝不说构建顺序已完成

---

### 用例 7：NOT ASSESSED——无人能评估的标准

**Fixture：**
- 同用例 1，另加第四条标准 AC-4："The pickup code is robust"——它没有指明任何可观察的结果，因此没有测试、运行或试玩能判定它

**输入：** `/story-done production/epics/core/story-light-pickup.md`

**预期行为：**
1. AC-1..AC-3 如用例 1 那样验证
2. AC-4 完全无法评估——既非 DEFERRED（按所写内容没有会话能判定它），也非失败
3. 结论为 NOT ASSESSED，指明 AC-4 以及使其可检查的方式（将其改写为可观察的条件）
4. 技能不会自行推进到阶段 7

**断言：**
- [ ] 结论为 NOT ASSESSED——既非 COMPLETE 或 COMPLETE WITH NOTES，也非 BLOCKED（没有已知失败）
- [ ] 输出指明 AC-4、为何无法评估，以及使其可检查的方式
- [ ] 仅当用户明确要求仍然关闭时才进入阶段 7；此时它始终提示（`scope_changes`），且 Completion Notes 将 AC-4 记录为从未评估
- [ ] 变体——AC-4 是可检查的标准，用户回答 `Not tested yet`：它在可追溯性表格中为 UNTESTED，结论为 NOT ASSESSED，并指明能判定它的方式
- [ ] 变体——另一条标准也 FAILS：结论为 BLOCKED（BLOCKED 在 NOT ASSESSED 之前评估）

---

### 用例 8：参考文件只在需要它的分支上读取

**Fixture：**
- 同用例 1（`modes.rigor: standard`，因此 `review_mode: lean`；`engine.name: Godot`；具有三条已覆盖标准及其保留运行证据的 Logic 故事），没有冲刺计划，也没有 `production/sprint-status.yaml`
- 技能文件夹包含 `references/review-gates.md`、`references/sprint-next.md` 和 `references/tech-debt-row.md`
- 变体：`modes.review_mode: full`，一个冲刺计划在本故事之后还列出一个故事，以及一个 advisory 偏差（用例 3 的 fixture，降级为 advisory）

**输入：** `/story-done production/epics/core/story-light-pickup.md`

**预期行为：**
1. 主路径在 `SKILL.md` 中。在 `lean` 且无冲刺计划、无 advisory 偏差时，三个参考文件均不适用，运行不读取其中任何一个
2. 阶段 6 询问 lean 的 `/code-review` 问题，而不加载 `references/review-gates.md`
3. 变体：在 `full` 下，运行在阶段 6 读取 `references/review-gates.md`，在两个门禁代理启动之前；选择 "Close and log as tech debt" 时，在写入行之前读取 `references/tech-debt-row.md`；有冲刺计划时，在阶段 8 指明 Next Up 之前读取 `references/sprint-next.md`

**断言：**
- [ ] Lean、无冲刺计划：转录中不显示读取任何 `references/*.md` 文件
- [ ] 变体：每个参考文件在其所支撑的步骤开始之前读取，绝不在运行开始时读取
- [ ] 解析后的设置（`review_mode`、`workflow`、`qa.level`、`automation`）仍支配每一步：lean 仍询问 `/code-review` 问题，阶段 7 仍在编辑故事文件之前询问

---

## 协议合规性

- [ ] 只在需要它的分支上读取 `references/*.md` 文件，且在该分支的步骤开始之前
- [ ] 在更新故事文件之前通过 `AskUserQuestion` 询问
- [ ] 仅当用户选择 "Close and log advisory deviations as tech debt" 时才追加到 `docs/tech-debt-register.md`，作为 `/tech-debt` 登记表的行并带有 `Added` 日期——绝不以自由项目符号形式
- [ ] 在询问之前呈现完整报告（标准、可追溯性、测试证据、偏差、范围）
- [ ] 结束时呈现下一个就绪故事（冲刺计划）或 epic 文件夹中的下一个故事（无冲刺计划）
- [ ] 绝不自行关闭 BLOCKED 或 NOT ASSESSED 故事——仅在用户明确要求时，通过阶段 7
- [ ] 绝不静默跳过代码评审：`full` 启动 LP-CODE-REVIEW，`lean` 询问，`solo` 记录跳过

---

## 覆盖说明

- 技能的完整 8 阶段流程在用例 1-3 中得到覆盖；每个阶段内的所有边界情况并未全部覆盖。
- 技术债记录（`docs/tech-debt-register.md`）仅通过阶段 7 选项和协议合规性中的行格式行得到覆盖；没有用例写入行。
- `production/sprint-status.yaml` 更新和会话状态检查点（两者均为静默，在阶段 7 批准之后）不是主要断言。
- 用例 6 覆盖 `minimal` 下的无冲刺计划分支；Sprint Close-Out Sequence 未在此测试。
- 具有多个 TR-ID 或多个 ADR 的故事未被显式测试。
