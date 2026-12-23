# 技能测试规范：/regression-suite

## 技能摘要

`/regression-suite [update | audit | report]` 维护 `tests/regression-suite.md`，
这是一份精选清单，收录了守护关键路径和已修复缺陷的现有测试。
`audit` 将每个 GDD 验收标准（按工作流层级限定范围）映射到
`tests/unit/[system]/` 和 `tests/integration/[system]/` 中的测试，标记为 COVERED / PARTIAL /
MISSING / EXEMPT，并将缺失的公式或状态机标准提升为 HIGH
PRIORITY。`update` 检查 `production/qa/bugs/` 中 `Status: Closed` 或
`Status: Fixed` 的缺陷是否有回归测试（HAS / MISSING REGRESSION TEST），并追加
新的清单条目，不删除任何现有条目。`report` 为只读模式。所有模式
都会检查覆盖率漂移。

在 `qa.level: minimal` 下，技能会在任何扫描之前停止，并提示 "Regression suite
not generated at qa.level minimal"。当关键路径为零或测试文件为零时，
它会报告 `Coverage: NOT ASSESSED — [no GDDs found | no test files found]`
而不是百分比。在写入之前，它会询问 "May I write/update
`tests/regression-suite.md` with the current regression suite manifest?"。
判定结果按首个匹配项确定：在 `qa.level: minimal` 停止时或
覆盖率未计算时（即使已经写入，也绝不在缺失数字之上判定 COMPLETE）为 **NOT ASSESSED**；
若用户拒绝写入则为 **BLOCKED**；写入完成后为 **COMPLETE** —— 或者，在只读的 `report` 模式下，
报告展示完毕后即为 COMPLETE。`qa.level`
还决定时机 —— 在 `standard` 下该套件应在 Polish 阶段入口时完成，在 `full` 下应在
Production 阶段入口时完成 —— 因此每个 fixture 都固定了 `project.stage`。不适用
任何 director gate。

---

## 静态断言（结构性）

由 `/skill-test spec` 对照 SKILL.md 检查 —— 无需 fixture。

- [ ] 具有必需的 frontmatter 字段：`name`、`description`、`argument-hint`、`user-invocable`、`allowed-tools`
- [ ] 具有 ≥2 个阶段标题
- [ ] 包含判定关键词：COMPLETE、BLOCKED、NOT ASSESSED
- [ ] 在写入 `tests/regression-suite.md` 之前包含 "May I write" 措辞
- [ ] 具有下一步交接（HIGH 缺口时指向 `/test-helpers`，漂移时指向 `/regression-suite audit`，被隔离的测试指向 `/test-flakiness`）

---

## Director Gate 检查

无。`/regression-suite` 是一个 QA 工具。它不生成任何 agent（`Agent` 不在其
允许工具中），也不适用任何 director gate。

---

## Fixture 默认值

除非其自身的 Fixture 另有说明，每个用例的 `project.yaml` 都设置
`modes.rigor: minimal` 和 `modes.automation: collaborative`，且没有
`project.local.yaml`。规则：`studio-tests/CLAUDE.md` §
Fixture defaults。

---

## 测试用例

### 用例 1：Audit —— 标准已映射，公式缺口提升为 HIGH

**Fixture：**
- `qa.level: standard`；工作流层级 `full`；`project.stage: Polish`
- `design/gdd/systems-index.md` 列出 `combat`；`design/gdd/combat.md` 有 4 个
  验收标准：一个伤害公式、一个受击硬直状态转换、一个
  击退规则和一个 HUD 伤害数字显示
- `tests/unit/combat/` 有针对受击硬直（所有情况）和击退（仅正常
  路径）的测试；没有任何测试覆盖伤害公式
- `tests/regression-suite.md` 存在

**输入：** `/regression-suite audit`

**预期行为：**
1. 技能读取现有清单，glob 测试清单并读取
   combat GDD 的关键路径
2. 覆盖率：受击硬直 COVERED，击退 PARTIAL，伤害公式 MISSING，HUD
   显示 EXEMPT（UI，不可自动化）
3. 缺失的伤害公式被提升为 HIGH PRIORITY 缺口，并给出建议的
   测试文件路径
4. 报告展示按系统的表格以及非豁免覆盖率
5. 技能询问 "May I write/update `tests/regression-suite.md` with the current
   regression suite manifest?"；获得批准后 audit 重写完整清单
6. 判定为 COMPLETE；针对 HIGH 缺口建议使用 `/test-helpers`

**断言：**
- [ ] 每个标准获得 COVERED / PARTIAL / MISSING / EXEMPT 之一，与 fixture 一致
- [ ] HUD 标准为 EXEMPT，且不计入覆盖率
- [ ] 伤害公式缺口为 HIGH PRIORITY，并带有 `tests/unit/combat/` 路径
- [ ] 仅在 "May I write/update" 询问之后才写入清单
- [ ] 判定为 COMPLETE，并建议使用 `/test-helpers`

---

### 用例 2：Update —— 已修复缺陷缺少回归测试

**Fixture：**
- `qa.level: standard`；`modes.workflow: standard`（固定：未设置时解析为 minimal，此时 next-sprint 措辞不适用）；`project.stage: Polish`
- `production/sprints/sprint-007.md` 是当前冲刺计划；其唯一一个
  `Status: Complete` 的故事是 `production/epics/inventory/story-003.md`
- `production/qa/bugs/BUG-0012.md` 的 `Status: Closed`，系统为 `inventory`
- `tests/unit/inventory/` 或 `tests/integration/inventory/` 下没有任何测试
  引用 BUG-0012 或其失败场景
- `tests/regression-suite.md` 有 6 个已登记的测试

**输入：** `/regression-suite update`

**预期行为：**
1. 技能读取冲刺计划中已完成的故事和已关闭的缺陷
2. BUG-0012 为 MISSING REGRESSION TEST，建议路径为
   `tests/unit/inventory/[bug-slug]_regression_test.[ext]`，并附注
   "Without this test, this bug can silently return in a future sprint."
3. 报告展示 Bug Regression Coverage 表格，BUG-0012 标记为 NO
4. 在 "May I write/update" 询问之后，通过定向的
   `Edit` 插入追加新条目；6 个现有条目保持不变
5. 技能说明下一个冲刺应包含一个编写缺失测试的故事；
   判定为 COMPLETE

**断言：**
- [ ] BUG-0012 被报告为 MISSING REGRESSION TEST
- [ ] 建议路径遵循 `tests/unit/[system]/[bug-slug]_regression_test.[ext]`
- [ ] 不删除任何现有清单条目
- [ ] 由于缺陷回归缺口 > 0，出现下一个冲刺的故事建议
- [ ] 批准后判定为 COMPLETE

---

### 用例 3：qa.level minimal —— 套件未生成

**Fixture：**
- `qa.level: minimal`
- GDD 和测试文件存在

**输入：** `/regression-suite audit`

**预期行为：**
1. 早期的 `qa.level` 守卫在任何扫描之前触发
2. 技能报告 "Regression suite not generated at qa.level minimal" 并停止
3. 它不会进入工作流层级的 `minimal` 分支（smoke-report 范围）
4. 判定为 NOT ASSESSED —— 判定列表的第一条规则

**断言：**
- [ ] 显示 "not generated at qa.level minimal" 消息
- [ ] 不运行任何 GDD、测试或缺陷扫描
- [ ] 不因 `qa.level` 而进入 smoke-report 分支
- [ ] 不写入任何内容，也不出现 "May I write" 询问
- [ ] 判定为 NOT ASSESSED —— 不是 COMPLETE，也不是没有判定的停止

---

### 用例 4：边界情况 —— 无测试文件，覆盖率 NOT ASSESSED

**Fixture：**
- `qa.level: standard`；工作流层级 `full`；`project.stage: Polish`
- `design/gdd/` 包含带验收标准的 GDD
- `tests/unit/`、`tests/integration/` 和 `tests/regression/` 中没有任何文件
- 用户批准写入清单

**输入：** `/regression-suite audit`

**预期行为：**
1. 测试 glob 返回零个文件
2. 技能不输出覆盖率百分比
3. 它报告 `Coverage: NOT ASSESSED — no test files found`，指明空的一侧
   以及生成测试脚手架的技能 `/test-setup`
4. 仅在 "May I write/update" 询问之后才写入清单
5. 判定为 NOT ASSESSED —— 首个匹配项，即使已经发生写入

**断言：**
- [ ] 不报告 `0%`（或任何百分比）覆盖率数字
- [ ] 覆盖率显示为 `NOT ASSESSED — no test files found`
- [ ] 指明 `/test-setup` 为生成该内容的技能
- [ ] 任何清单写入仍需要 "May I write/update" 询问
- [ ] 判定为 NOT ASSESSED —— 绝不在未计算的覆盖率数字之上判定 COMPLETE

---

### 用例 5：Director Gate 检查 —— 无；Report 模式为只读

**Fixture：**
- `qa.level: standard`；`project.stage: Polish`
- `tests/regression-suite.md`、测试和已关闭缺陷存在
- 任意审查模式

**输入：** `/regression-suite report`

**预期行为：**
1. 技能在对话中生成 Regression Suite Status 报告
2. 不生成任何 director 或其他 agent；不出现任何 gate ID
3. `report` 模式不写入任何内容，也不提出写入询问

**断言：**
- [ ] 不调用任何 director gate，也不出现 gate 跳过消息
- [ ] 不生成任何子 agent
- [ ] 状态报告在对话中展示
- [ ] 不写入任何文件，也不出现 "May I write" 询问

---

### 用例 6：工作流 minimal 搭配会写入的 QA 级别 —— "Next story" 措辞，仅在 full 下要求 gate

**Fixture：**
- `project.yaml`：`modes.workflow: minimal`（无冲刺），`qa.level: standard`（固定，以便生成套件），`project.stage: Polish`
- 无冲刺计划；`design/game-brief.md` 存在。`production/epics/inventory/story-003.md` 的 `Status: Complete`，且 `tests/` 中没有针对 inventory 系统的测试
- `production/qa/bugs/BUG-0012.md` 的 `Status: Closed`，系统为 `inventory`；没有测试引用它
- `tests/regression-suite.md` 存在，有 6 个已登记的测试和一个旧的 Last Updated 日期

**输入：** `/regression-suite update`

**预期行为：**
1. `qa.level` 守卫不触发（`standard`）；`update` 模式与层级无关，因此它读取
   已完成的故事和已关闭的缺陷
2. BUG-0012 为 MISSING REGRESSION TEST；已完成但无测试的 inventory 故事
   以及过期的清单被报告为覆盖率漂移
3. 在 "May I write/update" 询问并写入之后，后续行在原本会说 "next sprint" 的地方
   说 "next story"：缺失的测试应放入下一个故事，漂移行建议在下一个故事
   边界运行 `/regression-suite audit`
4. 缺口被描述为建议性的；技能不会说 `/gate-check` 在此 `qa.level` 下需要该套件
5. 判定为 COMPLETE

**断言：**
- [ ] 缺陷缺口行和漂移行说 "next story"（或 "story boundary"），且不使用 "sprint" 一词来安排它们
- [ ] 当存在 HIGH 缺口时，HIGH 优先级行也说 "next story"，而不是 "next sprint"
- [ ] 缺口以建议性方式呈现；不会说 `/gate-check` 在 `qa.level: standard` 下需要该套件
- [ ] 不删除任何现有清单条目，且写入遵循 "May I write/update" 询问
- [ ] 判定为 COMPLETE

**用例 6b —— `qa.level: full`：** 相同的 fixture，但 `qa.level: full` 且 `project.stage: Production`。

**断言（6b）：**
- [ ] 措辞仍为 "next story"
- [ ] 输出说明在 `qa.level: full` 下阶段 gate 需要回归套件，因此那里的缺口不只是建议性的

---

## 协议合规性

- [ ] 在 `workflow: minimal` 下，后续行用 "next story" 代替 "next sprint"
- [ ] 在 `qa.level: minimal` 下于扫描之前停止
- [ ] 当 GDD 或测试缺失时报告 `NOT ASSESSED` 而不是百分比
- [ ] 在任何写入之前询问 "May I write/update `tests/regression-suite.md`"
- [ ] `update` 仅追加；未经批准绝不删除现有清单条目
- [ ] `report` 不写入任何内容
- [ ] 判定，首个匹配项：在 `qa.level: minimal` 停止时或覆盖率未计算时（即使已写入）为 NOT ASSESSED；否则若用户拒绝写入为 BLOCKED；否则为 COMPLETE

---

## 覆盖说明

- 无参数行为（当冲刺明显活跃时运行 `update`，否则
  询问 A/B/C）未被测试。
- 用例 6 覆盖了 `update` 模式下工作流 `minimal` 的措辞；在该层级下
  `audit` 将覆盖率映射到最新的
  `production/qa/smoke-*.md` 报告，而不是 GDD 标准，若不存在则停止；
  未单独测试。
- 覆盖率漂移检测仅通过用例 6 中已完成但无测试的故事
  和过期的清单日期来检验；新系统和修订 GDD 的
  指标没有专门的用例。
- 技能不运行测试；它按名称将标准和缺陷映射到测试文件。
