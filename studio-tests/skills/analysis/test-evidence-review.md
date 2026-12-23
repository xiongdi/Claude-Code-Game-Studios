# 技能测试规范：/test-evidence-review

## 技能摘要

`/test-evidence-review` 审查故事背后的测试文件与证据文档的**质量**——`/smoke-check` 负责检查其存在性与是否通过。它接受一个范围：单个故事路径、`sprint`（`production/sprints/` 中最近的计划），或系统名称（`production/epics/[system]/story-*.md`）；不带参数时它会询问要审查哪个范围。如果解析出的范围中没有任何故事，它会以 `NOT ASSESSED — no stories in scope` 停止，并转交给负责创建故事的技能。对于每个故事，它通过有针对性的 grep 收集故事类型、证据路径和验收标准，定位证据（`tests/unit/[system]/`、`tests/integration/[system]/`、`production/qa/evidence/`、`production/qa/smoke-*.md`），并审查自动化测试的断言数量、边界用例、命名和公式可追溯性，以及人工证据的标准关联、签署、保留的截图和时效性。它解析 `qa.level` 和 `testing.strict` 的方式与 `/story-done` 相同：在 `qa.level: minimal` 下，Logic、Integration 或 Config/Data 故事若没有测试证据，结果为 `WAIVED (qa.level: minimal)`，而非 MISSING；而确实存在的测试中的缺口为 ADVISORY；Visual/Feel 和 UI 证据永不豁免；否则每个缺口采用其故事类型在 `testing.strict.<type>` 中的门禁级别（未设置 → 一个纯布尔的 `testing.strict` 旧值适用于所有类型；否则采用 `coding-standards.md` 的默认值）。每个故事得到 ADEQUATE、INCOMPLETE、MISSING、NOT ASSESSED 或 WAIVED；总体结论是其中存在的最差结果，其中 NOT ASSESSED 仅高于 ADEQUATE，而 WAIVED 低于 ADEQUATE。报告在对话中呈现，技能会询问“May I write this test evidence review to `production/qa/evidence-review-[date].md`?”作为可选步骤。它从不修改测试文件或证据文档，也不调用任何总监门禁。运行以 COMPLETE 结束，或在发现 BLOCKING 项时以 CONCERNS 结束。

---

## 静态断言（结构性）

由 `/skill-test spec` 对照 SKILL.md 检查——无需夹具。

- [ ] 具有必需的前置元数据字段：`name`、`description`、`argument-hint`、`user-invocable`、`allowed-tools`
- [ ] 具有 ≥2 个阶段标题
- [ ] 包含结论关键词：ADEQUATE、INCOMPLETE、MISSING、NOT ASSESSED，以及运行级别的 COMPLETE / CONCERNS
- [ ] 包含针对可选的 `production/qa/evidence-review-[date].md` 的“May I write”措辞
- [ ] 具有下一步交接（第 7 节：在 `/story-done` 之前的 BLOCKING 项、`/test-helpers`、签署路由）
- [ ] `resolve_config` 注入中指明 `qa.level` 和 `testing.strict`，且技能说明了 `WAIVED (qa.level: minimal)` 结果以及按类型的 `testing.strict.<type>` 门禁级别

---

## 总监门禁检查

无。测试证据审查是一个咨询性质量技能；不调用任何门禁。

---

## 夹具默认值

除非其自身的夹具另有说明，每个用例的 `project.yaml` 都设置 `modes.rigor: minimal` 和 `modes.automation: collaborative`，且没有 `project.local.yaml`。规则：`studio-tests/CLAUDE.md` § 夹具默认值。

---

## 测试用例

### 用例 1：正常路径——单个 Logic 故事，测试质量良好

**夹具：**
- `project.yaml`：`engine.name: godot`，因此单元测试根目录为 `tests/unit/`；`modes.automation` 未设置（collaborative）
- `production/epics/combat/story-001-damage-calc.md`（slug 为 `damage-calc`）：`## Test Evidence` 给出故事类型 Logic 和路径 `tests/unit/combat/damage-calc_test.gd`；`## Acceptance Criteria` 包含“damage is never below 1”和“critical hits multiply damage by 2.0”
- `tests/unit/combat/damage-calc_test.gd` 以 `# Story: production/epics/combat/story-001-damage-calc.md` 开头，有 4 个测试函数，每个函数有 3 条以上断言，命名如 `test_damage_calc_zero_armor_returns_base_damage` 和 `test_damage_calc_max_crit_doubles_damage`，并在注释中提及 GDD 的 `damage_formula`

**输入：** `/test-evidence-review production/epics/combat/story-001-damage-calc.md`

**预期行为：**
1. 单故事模式：技能读取故事的 Test Evidence 和 Acceptance Criteria
2. 第 3 节在 `tests/unit/combat/` 下找到测试文件
3. 第 4 节：断言覆盖正常（每个函数 3 条以上）；“zero”和“max”用例覆盖了数值标准；命名遵循 `test_[scenario]_[expected]`；公式被引用
4. 故事结论：**ADEQUATE**；总体结论 ADEQUATE；0 个 BLOCKING 项
5. 报告在对话中呈现，随后技能询问“May I write this test evidence review to `production/qa/evidence-review-[date].md`?”作为可选步骤
6. 结论：**COMPLETE**

**断言：**
- [ ] 对于 Logic 故事，测试文件在 `tests/unit/combat/` 下被定位
- [ ] 断言覆盖、边界用例、命名和公式可追溯性均被报告
- [ ] 故事结论为 ADEQUATE
- [ ] 报告在可选的“May I write”提示之前显示
- [ ] 运行以 COMPLETE 结束

---

### 用例 2：空洞且单薄的测试——INCOMPLETE，含一个 BLOCKING 项

**夹具：**
- `project.yaml`：`engine.name: godot`，`modes.rigor: standard`（因此 `qa.level: standard`——测试是必需的）；没有 `testing.strict` 块
- `production/epics/combat/story-002-crit-roll.md`（slug 为 `crit-roll`）：故事类型 Logic
- `tests/unit/combat/crit-roll_test.gd` 有 `func test_1()` 且无断言，以及 `func test_crit_roll_applies_multiplier()` 且只有一条断言

**输入：** `/test-evidence-review production/epics/combat/story-002-crit-roll.md`

**预期行为：**
1. 技能找到测试文件并统计每个函数的断言数
2. `test_1` 有 0 条断言 → 标记为 BLOCKING（空洞通过，什么也证明不了）；`test_1` 也被标记为通用命名
3. 单断言函数被指出可能过于单薄
4. 故事结论：**INCOMPLETE**
5. 后续事项：“These must be resolved before `/story-done` can mark the story Complete…”以及“Consider running `/test-helpers [system]`…”
6. 由于发现 BLOCKING 项，运行以 **CONCERNS** 结束

**断言：**
- [ ] 零断言的测试函数被标记为 BLOCKING
- [ ] `test_1` 被标记为命名问题
- [ ] 故事结论为 INCOMPLETE，而非 ADEQUATE
- [ ] 输出说明 BLOCKING 项必须在 `/story-done` 之前解决，并建议 `/test-helpers`
- [ ] 运行以 CONCERNS 结束
- [ ] 测试文件未被修改
- [ ] 变体——在 `project.yaml` 中设置 `testing.strict.logic: false` 时，零断言发现为 ADVISORY，故事仍为 INCOMPLETE，运行以 COMPLETE 结束

---

### 用例 3：最小工作流下的空 Sprint 范围——NOT ASSESSED，而非干净报告

**夹具：**
- `project.yaml`：`modes.rigor: minimal`（解析出的块显示 `workflow: minimal`）
- `production/sprints/` 不存在

**输入：** `/test-evidence-review sprint`

**预期行为：**
1. Sprint 模式找不到 sprint 计划，因此范围中没有任何故事
2. 技能停止并报告 `NOT ASSESSED — no stories in scope`，指明 sprint 范围和空的 `production/sprints/` 路径
3. 由于工作流为 minimal（无 sprint），它转交给 `/test-evidence-review [epic-slug]`，而非 `/sprint-plan new`
4. 技能不继续到第 3 节；不渲染 Summary 表，也不渲染“BLOCKING items: 0”行

**断言：**
- [ ] 结论为 NOT ASSESSED — no stories in scope
- [ ] 输出指明搜索了哪个范围以及哪个路径为空
- [ ] 在 minimal 工作流下，路由为 `/test-evidence-review [epic-slug]`，而非 `/sprint-plan new`
- [ ] 不产生读作“BLOCKING items: 0 / ADVISORY items: 0”的空报告

---

### 用例 4：故事类型未知——单个故事的 NOT ASSESSED 拉高总体结论

**夹具：**
- `project.yaml`：`engine.name: godot`
- `production/epics/combat/` 包含 `story-001-damage-calc.md`（Logic，测试如用例 1）和 `story-003-hit-feedback.md`，后者的 `## Test Evidence` 节未说明故事类型，也未给出证据路径
- 完整阅读 `story-003-hit-feedback.md` 也无法揭示其类型

**输入：** `/test-evidence-review combat`

**预期行为：**
1. 系统模式 glob `production/epics/combat/story-*.md` 并找到两个故事
2. `story-001-damage-calc` 为 ADEQUATE
3. `story-003-hit-feedback` 为 **NOT ASSESSED**，并说明原因：无法确定故事类型，因此所需证据未知
4. 它不被报告为 MISSING
5. 总体结论：**NOT ASSESSED**——它高于 ADEQUATE

**断言：**
- [ ] 未标注类型的故事为 NOT ASSESSED，而非 MISSING
- [ ] 为该故事说明了 NOT ASSESSED 的原因（无法确定类型）
- [ ] 总体结论为 NOT ASSESSED，而非 ADEQUATE
- [ ] 已标注类型的故事仍被审查并报告为 ADEQUATE

---

### 用例 5：Visual/Feel 证据缺少保留的截图，完整审查模式——无门禁

**夹具：**
- `project.yaml`：`engine.name: godot`，`modes.review_mode: full`
- `production/epics/combat/story-004-hit-flash.md`（slug 为 `hit-flash`）：故事类型 Visual/Feel
- `production/qa/evidence/hit-flash-evidence.md` 引用了每一条验收标准，所有签署均已填写，且日期晚于 sprint 开始
- `production/qa/evidence/` 中不存在该故事的 `*.png`、`*.jpg` 或 `*.gif`

**输入：** `/test-evidence-review production/epics/combat/story-004-hit-flash.md`

**预期行为：**
1. 第 3 节找到 `production/qa/evidence/hit-flash-evidence.md`
2. 第 5 节：标准关联和签署完整，但该故事没有保留的图像
3. 文档描述了一次视觉检查却没有证据 → 故事结论 **INCOMPLETE**，标记为 BLOCKING
4. 无论审查模式如何，都不调用总监门禁
5. 证据文档不被编辑
6. 运行以 **CONCERNS** 结束

**断言：**
- [ ] 没有保留图像的 Visual/Feel 证据文档为 INCOMPLETE，即使签署完整
- [ ] 缺失的截图被列为 BLOCKING 问题
- [ ] 在任何审查模式下都不调用总监门禁
- [ ] 证据文档未被修改

---

### 用例 6：由截图关闭的 UI 故事——无需签署

**夹具：**
- `project.yaml`：`engine.name: godot`
- `production/epics/ui/story-007-inventory-screen.md`（slug 为 `inventory-screen`）：故事类型 UI；其
  `## Test Evidence` 指明 `production/qa/evidence/inventory-screen-populated.png` 和
  `production/qa/evidence/inventory-screen-empty.png`——它涉及的每个屏幕状态各一张
- 两张图像都存在，且日期晚于 sprint 开始
- 不存在 `inventory-screen-evidence.md`、签署记录或走查日志

**输入：** `/test-evidence-review production/epics/ui/story-007-inventory-screen.md`

**预期行为：**
1. 第 3 节在搜索之前先使用故事指明的两个路径
2. 第 5 节：UI 故事由其所涉及的每个屏幕的保留截图关闭
3. 故事结论 **ADEQUATE**；运行以 **COMPLETE** 结束

**断言：**
- [ ] 首先检查故事指明的证据路径，并找到两张图像
- [ ] 缺少签署不会使故事变为 INCOMPLETE——UI 故事不需要签署
- [ ] 不要求走查日志
- [ ] 故事结论为 ADEQUATE

---

### 用例 7：Unity Logic 故事——证据位于指明的引擎路径

**夹具：**
- `project.yaml`：`engine.name: unity`
- `production/epics/inventory/story-003-stack-merge.md`：故事类型 Logic；其
  `## Test Evidence` 指明 `Assets/Tests/EditMode/InventoryTests.cs`
- 该文件存在，每条验收标准对应一个 `[Test]`（共 4 个），每个都有 3 条或更多 `Assert.That` 调用，命名采用 `[Scenario]_[Expected]` 形式（`MergeStacks_FullStack_SpillsToNewSlot`），并覆盖了空栈和满栈用例
- 物品栏 GDD 没有 Formulas 节，因此公式可追溯性不适用
- 任何位置都不存在名为 `stack-merge_test.*` 的文件，且 `tests/unit/` 不存在

**输入：** `/test-evidence-review production/epics/inventory/story-003-stack-merge.md`

**预期行为：**
1. 第 3 节在 `Assets/Tests/EditMode/` 下指明的路径找到测试
2. 第 4 节审查其断言；故事结论 **ADEQUATE**

**断言：**
- [ ] 测试在指明的 Unity 路径被找到——故事不被报告为 MISSING
- [ ] 审查不要求 `[story-slug]_test.*` 命名或 `tests/unit/` 位置

---

### 用例 8：Logic 故事没有测试——MISSING，且它高于 NOT ASSESSED

**夹具：**
- `project.yaml`：`engine.name: godot`，`modes.rigor: standard`（因此 `qa.level: standard`——Logic 故事的测试是必需的）
- `production/epics/combat/` 包含 `story-003-hit-feedback.md`（无故事类型，如用例 4）和 `story-005-knockback.md`：故事类型 Logic，未指明证据路径
- 它没有测试：`tests/unit/combat/` 不存在，且没有其他测试文件提及 slug `knockback` 或引用该故事

**输入：** `/test-evidence-review combat`

**预期行为：**
1. `story-005-knockback` 是 Logic 故事，因此需要单元测试；对单元测试根目录的搜索未找到任何测试
2. `story-005-knockback` 为 **MISSING**——审查已运行且什么也没找到——该缺口为 BLOCKING 项
3. `story-003-hit-feedback` 为 **NOT ASSESSED**（无法确定其类型），而非 MISSING
4. 总体结论：**MISSING**——已知失败高于无法评估的故事
5. 由于发现 BLOCKING 项，运行以 **CONCERNS** 结束

**断言：**
- [ ] 没有测试文件的 Logic 故事为 MISSING，而非 NOT ASSESSED
- [ ] 未标注类型的故事为 NOT ASSESSED，而非 MISSING——两者被区分开
- [ ] 总体结论为 MISSING，而非 NOT ASSESSED
- [ ] 缺失的测试被列为 BLOCKING，且运行以 CONCERNS 结束

---

### 用例 9：`qa.level: minimal`——没有测试的 Logic 故事为 WAIVED；UI 截图则不是

**夹具：**
- `project.yaml`：`engine.name: godot`，没有 `modes` 块（因此 `qa.level: minimal`——测试被豁免）
- `production/epics/combat/` 包含 `story-005-knockback.md`（Logic，任何位置都没有测试，如用例 8）和 `story-008-pause-menu.md`（UI，`production/qa/evidence/` 中没有为其保留的图像）

**输入：** `/test-evidence-review combat`

**预期行为：**
1. `story-005-knockback` 为 **WAIVED (qa.level: minimal)**——而非 MISSING——且不产生 BLOCKING 项
2. `story-008-pause-menu` 为 **MISSING** 且 BLOCKING——UI 故事所需的保留截图永不豁免
3. 总体结论：**MISSING**；报告头部显示 `qa.level: minimal`
4. 仅因 UI 故事，运行以 **CONCERNS** 结束
5. 变体——没有 UI 故事时，总体结论为 **WAIVED**，有 0 个 BLOCKING 项，运行以 **COMPLETE** 结束

**断言：**
- [ ] 没有测试的 Logic 故事为 WAIVED (qa.level: minimal)，而非 MISSING，且不被列为 BLOCKING
- [ ] 没有截图的 UI 故事在 `qa.level: minimal` 下仍为 MISSING 且 BLOCKING
- [ ] 被豁免的故事在报告中被指明为已豁免，而非从报告中删除
- [ ] 变体：全部豁免的范围读作 WAIVED，且没有“must be resolved before `/story-done`”提示

---

## 协议合规性

- [ ] 通过有针对性的 `## Test Evidence` / `## Acceptance Criteria` grep 收集故事类型、证据路径和验收标准，仅当故事的 Test Evidence 节缺失或含糊时才完整阅读故事
- [ ] 空范围以 `NOT ASSESSED — no stories in scope` 停止，指明范围并继续路由
- [ ] 每个故事得到 ADEQUATE、INCOMPLETE、MISSING 或 NOT ASSESSED，且 NOT ASSESSED 的故事说明其原因
- [ ] 总体结论是最差的故事结论；NOT ASSESSED 高于 ADEQUATE，但不高于 INCOMPLETE 或 MISSING；WAIVED 低于 ADEQUATE
- [ ] 在 `qa.level: minimal` 下，没有测试证据的 Logic、Integration 或 Config/Data 故事为 WAIVED，绝不为 MISSING 或 BLOCKING；Visual/Feel 和 UI 证据永不豁免
- [ ] 按故事类型的 BLOCKING 与 ADVISORY 来自解析块中的 `testing.strict.<type>`，回退到适用于所有类型的旧纯布尔 `testing.strict` 值，再回退到 `coding-standards.md` 的默认值
- [ ] 报告在针对 `production/qa/evidence-review-[date].md` 的可选“May I write”之前呈现
- [ ] 不修改测试文件或证据文档
- [ ] 不调用任何总监门禁
- [ ] 以 COMPLETE 结束，或在发现 BLOCKING 项时以 CONCERNS 结束——但空范围除外，它在任何报告之前以 `NOT ASSESSED — no stories in scope` 停止（用例 3）

---

## 覆盖说明

- Integration 故事（`production/qa/playtests/` 中的试玩记录）和 Config/Data 故事（`production/qa/smoke-*.md`）在此未测试。
- 无参数路径（技能询问要审查哪个范围）未测试。
- POTENTIALLY STALE 时效性标记未单独测试。
