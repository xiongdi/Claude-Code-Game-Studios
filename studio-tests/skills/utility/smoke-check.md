# 技能测试规范：/smoke-check

## 技能摘要

`/smoke-check` 是实现与 QA 交接之间的关卡。阶段 1 运行
`project-coherence.sh`，验证引擎测试根目录或 `tests/smoke/` 下存在**游戏测试文件**（而不仅仅是 `tests/` 存在），并从 `project.yaml` 读取引擎（回退到 `technical-preferences.md`），
然后解析编辑器可执行文件——优先取 `commands.test` 中指定的那个，其次取
`engine.path`，最后取 `PATH` 上的名称——之后才会报告运行器不可用。
阶段 2 在超时限制下运行 `commands.test`（或各引擎的默认命令），并按引擎读取结果——Godot 使用 gdUnit4 退出码；在 Unity 上，`Assets/Tests/PlayMode/` 下的 Play Mode 测试会进行第二次运行，并使用各自的结果文件。在 `qa.level: minimal` 且没有游戏测试时，自动化测试行记为 WAIVED，阶段 2 改为运行构建检查——若设置了 `commands.smoke` 则运行它，否则运行 `commands.build`。阶段 3 对照 QA 计划或冲刺故事扫描测试覆盖率；阶段 4 使用
`AskUserQuestion` 批量验证手动冒烟检查，其中批次 1 首先询问本次会话是否启动过构建——"未启动"会使手动检查记为 NOT ASSESSED。报告在获得明确批准后写入
`production/qa/smoke-[date].md`。

判定规则，首个匹配的规则生效：FAIL（测试失败、测试套件未完成——超时、编译/解析/构建错误、无结果文件——或批次 1/批次 2 检查 FAILED，或构建检查失败）、NOT ASSESSED（测试套件未确认 NOT RUN、运行器无法运行或执行了零个测试、未确认的 `PlayMode: NOT RUN`、无法执行的检查——包括本次会话未启动构建——`UNKNOWN` 覆盖率行、批次 3 被跳过——或在 `qa.level` 为 `standard`/`full` 时没有游戏测试；在 `minimal` 时自动化测试行记为 WAIVED，由各批次承载判定）、PASS WITH WARNINGS（MISSING 测试证据、运行器警告（如 gdUnit4 101 的泄漏孤儿节点），或开发者确认的 NOT RUN 套件）、PASS。NOT ASSESSED 的优先级高于两个通过值，低于 FAIL。
FAIL 是否阻止交接取决于 `qa.level`（`minimal` 时为建议性）和 `testing.strict.config`（未设置 → 阻止）。

不适用任何总监关卡。该技能不会调用任何总监代理。

---

## 静态断言（结构性）

由 `/skill-test spec` 对照 SKILL.md 检查——无需夹具。

- [ ] 具有必需的前置元数据字段：`name`、`description`、`argument-hint`、`user-invocable`、`allowed-tools`
- [ ] 具有 ≥2 个阶段标题
- [ ] 包含判定关键词：PASS、PASS WITH WARNINGS、NOT ASSESSED、FAIL
- [ ] 在写入报告前包含 "May I write" 协作协议语言
- [ ] 具有下一步交接（FAIL 后重新运行 `/smoke-check`；PASS 时交接给 qa-tester）

---

## 总监关卡检查

无。`/smoke-check` 是 QA 前的实用技能。不适用任何总监关卡。

---

## 夹具默认值

除非各自夹具另有说明，每个用例的 `project.yaml` 都设置 `modes.rigor: minimal` 和
`modes.automation: collaborative`，且没有 `project.local.yaml`。规则：`studio-tests/CLAUDE.md` §
夹具默认值。

---

## 测试用例

### 用例 1：正常路径——自动化测试通过，手动项确认，PASS

**夹具：**
- `project.yaml` 设置 `engine.name: Godot`，`commands.test` 设为 gdUnit4 命令
- `addons/gdUnit4/bin/GdUnitCmdTool.gd` 存在；游戏测试存在于
  `tests/unit/` 和 `tests/integration/` 下
- `production/qa/qa-plan-sprint-005.md` 存在
- 运行器退出码 0，共 12 个测试，12 个通过
- 开发者表示本次会话启动过构建，且在批次 1、批次 2 或批次 3 中未选择任何 FAILED 项
- 每个冲刺故事均为 COVERED 或 EXPECTED（无 MISSING，无 UNKNOWN）

**输入：** `/smoke-check`

**预期行为：**
1. 阶段 1 报告环境：Godot、找到测试、QA 计划路径
2. 运行 `godot --headless --path . --import`，然后在 `timeout 900` 下运行 `commands.test`
   （`godot --headless -s -d --remote-debug tcp://127.0.0.1:0 res://addons/gdUnit4/bin/GdUnitCmdTool.gd -a res://tests --ignoreHeadlessMode`）；报告说明所运行的命令是 `commands.test`
3. 退出码 0 且找到测试 → 自动化测试 PASS（12/12）
4. 覆盖率扫描：所有故事均为 COVERED 或 EXPECTED
5. 对批次 1、批次 2 和批次 3 使用 `AskUserQuestion`——未选择任何项
6. 报告注明其检查清单来源（QA 计划的 Smoke Test Scope）
7. 询问 "May I write this smoke check report to `production/qa/smoke-[date].md`?"
8. 批准后写入；交付 "Smoke check passed cleanly. The build is ready for manual QA."

**断言：**
- [ ] 自动化测试运行器在 Godot 导入之后通过 Bash 调用
- [ ] 手动冒烟检查批次使用 `AskUserQuestion`
- [ ] 在写入报告文件前询问 "May I write"
- [ ] 报告写入 `production/qa/smoke-[date].md`
- [ ] 判定为 PASS

---

### 用例 2：失败路径——自动化测试失败，阻止性 FAIL

**夹具：**
- 同用例 1，但 `project.yaml` 设置 `modes.rigor: standard`（因此 `qa.level`
  解析为 `standard`）且未设置 `testing.strict`
- 运行器退出码 100：运行 10 个测试，8 个通过，2 个失败——
  `test_health_clamp_at_zero`、`test_damage_calculation_negative`

**输入：** `/smoke-check`

**预期行为：**
1. 技能通过 Bash 运行自动化测试；退出码 100 → FAIL
2. 记录两个失败测试的名称
3. 继续执行手动冒烟检查批次
4. 报告显示自动化测试为 FAIL，并列出失败测试名称
5. 请求写入报告；批准后写入
6. 关卡为阻止性（`qa.level: standard`，`testing.strict.config` 未设置 → 阻止）
7. 交付："The smoke check failed. Do not hand off to QA until these failures
   are resolved: …" 列出每个失败项，然后 "Fix the failures and run
   `/smoke-check` again to re-gate before QA hand-off."

**断言：**
- [ ] 报告中列出失败测试名称
- [ ] 判定为 FAIL
- [ ] 阻止性消息指示开发者在 QA 交接前修复失败
- [ ] 建议修复后重新运行 `/smoke-check`

---

### 用例 3：手动确认——MISSING 覆盖率，PASS WITH WARNINGS

**夹具：**
- 同用例 1：运行器退出码 0，8/8 通过
- 一个 Logic 故事没有匹配的测试文件（MISSING 覆盖率）；无 UNKNOWN 行
- 开发者在批次 1、批次 2 或批次 3 中未选择任何 FAILED 项

**输入：** `/smoke-check`

**预期行为：**
1. 自动化测试 PASS
2. 覆盖率扫描发现一个 Logic 故事的 1 条 MISSING 条目
3. 对批次 1–3 使用 `AskUserQuestion`——未选择任何项
4. 报告显示自动化测试 PASS、手动检查 PASS，并在 "Missing Test Evidence" 下显示该 MISSING 条目及其预期测试路径
5. 判定为 PASS WITH WARNINGS；消息说明构建已准备好进行手动 QA，并将该 MISSING 条目列为建议项，需在受影响故事的 `/story-done` 之前解决
6. 请求写入报告；批准后写入

**断言：**
- [ ] 手动冒烟检查批次使用 `AskUserQuestion`（而非内联文本提示）
- [ ] 报告中出现 MISSING 测试覆盖率条目
- [ ] 判定为 PASS WITH WARNINGS（不是 PASS，不是 FAIL）
- [ ] 建议说明指出该 MISSING 条目必须在 `/story-done` 之前解决
- [ ] 报告文件写入 `production/qa/smoke-[date].md`

---

### 用例 4：无游戏测试的脚手架——NOT ASSESSED，然后停止

**夹具：**
- `project.yaml` 设置 `modes.rigor: standard`（因此 `qa.level` 解析为 `standard`）
- 引擎为 Godot；`tests/unit/` 和 `tests/integration/` 存在，但仅包含
  `/test-setup` 创建的 `.gdignore_placeholder` 文件
- 无 `tests/smoke/` 目录

**输入：** `/smoke-check`

**预期行为：**
1. 阶段 1 统计游戏测试文件，而非目录——未找到任何文件
2. 技能交付："Smoke check: **NOT ASSESSED — no game tests found** under
   [the test root] or `tests/smoke/`. Run `/test-setup` to scaffold the testing
   infrastructure, or point me at where tests live."
3. 技能停止——不运行自动化测试，不进行手动批次，不写入报告

**断言：**
- [ ] 不将 `tests/` 及其子目录的存在视为测试存在
- [ ] 判定为 NOT ASSESSED——技能不会在没有判定的情况下停止
- [ ] 建议将 `/test-setup` 作为补救步骤
- [ ] 不再运行后续阶段，也不写入报告文件

---

### 用例 4b：`qa.level: minimal` 下无游戏测试——WAIVED，由构建承载判定

**夹具：**
- 未设置 `modes.rigor`（默认 `minimal`，因此 `qa.level` 解析为 `minimal`）
- 引擎为 Godot；`tests/unit/`、`tests/integration/` 或 `tests/smoke/` 下无游戏测试文件
- `commands.smoke` 为 `godot --headless --quit-after 5`；退出码 0 且无 `SCRIPT ERROR` 行
- 用户表示本次会话启动过构建，并确认批次 1、批次 2 和批次 3 的每一项检查

**输入：** `/smoke-check`

**预期行为：**
1. 阶段 1 未找到游戏测试文件，且在 `qa.level: minimal` 下将自动化测试行记为 `WAIVED — qa.level: minimal, no game tests`
2. 阶段 2 的测试运行和阶段 3 被跳过，各自附一行说明原因
3. 阶段 2 的构建检查在超时限制下运行 `commands.smoke`（在 Godot 导入之后）：`Build check: PASS`
4. 阶段 4 运行批次 1–3；每项检查均通过
5. 判定：PASS——报告中的 Automated Tests 状态为 WAIVED

**断言：**
- [ ] 缺失的测试记为 WAIVED 而非 NOT ASSESSED，因为 `qa.level` 为 `minimal`
- [ ] 被跳过的测试运行和阶段 3 会被宣布，而非静默跳过
- [ ] 构建检查运行 `commands.smoke`，其结果出现在报告中
- [ ] 批次 1 和批次 2 仍会运行——没有它们绝不会给出 PASS
- [ ] 判定为 PASS，且报告的 Automated Tests 行显示 WAIVED
- [ ] 无法执行的批次 1 或批次 2 检查（无构建）会使判定为 NOT ASSESSED，与任何级别相同
- [ ] 变体——用户回答本次会话未启动构建：不询问批次 2 和批次 3（会说明跳过），批次 1 检查显示 `NOT RUN — build not launched this session`，判定为 NOT ASSESSED——绝不会因空失败列表而给出 PASS
- [ ] 变体——`commands.smoke` 输出 `SCRIPT ERROR`（Godot 的启动检查对此仍退出 0）：构建检查为 FAIL，判定也为 FAIL

---

### 用例 5：总监关卡检查——无关卡；smoke-check 是 QA 预检查实用工具

**夹具：**
- 有效的测试设置，自动化测试通过，手动冒烟检查已确认

**输入：** `/smoke-check`

**预期行为：**
1. 技能运行所有阶段并产生判定
2. 任何时刻都不生成总监代理
3. 输出中不出现任何关卡 ID（CD-*、TD-*、AD-*、PR-*）
4. 不调用 `/gate-check`

**断言：**
- [ ] 不调用任何总监关卡
- [ ] 不出现关卡跳过消息
- [ ] 判定为 PASS、PASS WITH WARNINGS、NOT ASSESSED 或 FAIL——不涉及关卡判定

---

### 用例 6：gdUnit4 相似情形——零测试时退出 0，以及退出 101

**夹具：**
- 同用例 1，每个故事均为 COVERED 或 EXPECTED，且批次 1、批次 2 或批次 3 中未选择任何项
- 运行 A：`tests/unit/` 下的套件未声明任何测试函数；运行器打印 `No test cases found` 并退出 0
- 运行 B：运行器退出 101——12 个测试，12 个通过，泄漏 2 个孤儿节点

**输入：** `/smoke-check`

**预期行为：**
1. 运行 A：退出 0 不被解读为通过——自动化测试为
   `NOT ASSESSED — no tests found`，即使所有手动检查均通过，判定也为 NOT ASSESSED
2. 运行 B：101 为 PASS WITH WARNINGS，并注明孤儿节点数量；若无 MISSING
   条目，判定为 PASS WITH WARNINGS，建议列表注明孤儿节点

**断言：**
- [ ] 运行 A 的判定为 NOT ASSESSED——不是 PASS
- [ ] 运行 B 的 Status 行为 PASS WITH WARNINGS，并包含孤儿节点数量
- [ ] 运行 B 的判定为 PASS WITH WARNINGS——不是 PASS，也不是 FAIL

---

### 用例 7：超时——套件从未完成，FAIL

**夹具：**
- 同用例 2（`qa.level: standard`，`testing.strict` 未设置）
- 运行器挂起；`timeout 900` 以退出码 124 结束它，且未打印摘要

**输入：** `/smoke-check`

**预期行为：**
1. 退出码 124 是关卡 FAILURE，绝不是通过——运行未完成，未验证任何内容
2. Status 行显示 FAIL，并注明超时
3. 判定为 FAIL，关卡为阻止性

**断言：**
- [ ] 超时为 FAIL——不是 NOT ASSESSED，也不是 NOT RUN
- [ ] 报告注明超时是原因
- [ ] 交付阻止性消息

---

### 用例 8：批次 3 被跳过——NOT ASSESSED，而非 PASS

**夹具：**
- 同用例 1：运行器退出码 0，12/12 通过，无 MISSING 或 UNKNOWN 行
- 在批次 3 中，开发者仅选择 "Performance not checked this session"

**输入：** `/smoke-check`

**预期行为：**
1. 批次 1 和批次 2 通过
2. 被跳过的批次 3 项记为未检查——它不是 FAIL
3. 判定为 NOT ASSESSED，阶段 6 消息注明未运行的性能检查

**断言：**
- [ ] 判定为 NOT ASSESSED——不是 PASS，不是 FAIL
- [ ] 报告中注明未检查的性能项

---

### 用例 9：Unity——Play Mode 是第二次运行

**夹具：**
- `engine.name: Unity`；`Packages/manifest.json` 中包含 `com.unity.test-framework`
- `commands.test` 是 `/setup-engine` 写入的 Edit Mode 命令
- `Assets/Tests/EditMode/` 和 `Assets/Tests/PlayMode/` 均包含测试文件
- Edit Mode 退出码 0，8/8 通过；Play Mode 退出码 2，3 个中 1 个失败

**输入：** `/smoke-check`

**预期行为：**
1. Edit Mode 运行先删除 `test-results/editmode.xml`，然后运行
2. 由于 `commands.test` 未传递 `-testPlatform PlayMode` 且
   `Assets/Tests/PlayMode/` 包含测试，技能也会运行 Play Mode，先删除再写入 `test-results/playmode.xml`
3. 报告每个平台一行 Status：`EditMode: PASS (8/8)` 和
   `PlayMode: FAIL (1 failure)`
4. 判定为 FAIL

**断言：**
- [ ] Play Mode 作为第二次运行执行，并使用自己的结果文件
- [ ] 每个平台各占一行报告
- [ ] Play Mode 失败使判定为 FAIL——Edit Mode 通过不能覆盖它

---

### 用例 10：`quick`——不扫描覆盖率，不运行批次 3

**夹具：**
- 同用例 1：运行器退出码 0，12/12 通过；开发者表示本次会话启动过构建，且在批次 1 或批次 2 中未选择任何 FAILED 项
- 冲刺中有一个 Logic 故事没有匹配的测试文件（若扫描则为 MISSING）
- 冲刺计划和 QA 计划存在

**输入：** `/smoke-check quick`

**预期行为：**
1. 阶段 1 和阶段 2 正常运行；自动化测试 PASS（12/12）
2. 阶段 3 被跳过并说明："Coverage scan skipped — run
   `/smoke-check sprint` for full coverage analysis."
3. 仅对批次 1 和批次 2 使用 `AskUserQuestion`；不询问批次 3
4. 报告的 Argument 行显示 `quick`，其 Test Coverage 部分显示
   "Coverage: not checked (quick run) — run `/smoke-check sprint` before
   hand-off." 以替代故事行——扫描是被跳过，而非通过
5. 未扫描的 Logic 故事不会报告为 MISSING，不会为其虚构覆盖率行，且 Missing Test Evidence 显示 "Not checked (quick run)."，
   而非 "All Logic and Integration stories have test coverage."
6. 判定标注为：`PASS (quick — coverage and Batch 3 not checked)`
7. 询问 "May I write this smoke check report to `production/qa/smoke-[date].md`?"
   并在批准后写入

**断言：**
- [ ] 阶段 3 的跳过以 "Coverage scan skipped" 说明宣布，而非静默
- [ ] 在 `quick` 下绝不询问批次 3；批次 1 和批次 2 仍会询问
- [ ] 自动化测试运行仍会发生：`quick` 仅跳过阶段 3 和批次 3
- [ ] 报告显示 `Argument: quick`，且不包含 COVERED / MISSING / UNKNOWN 行
- [ ] 报告在 Test Coverage 和 Missing Test Evidence 部分说明覆盖率未检查，绝不声称完全覆盖
- [ ] 判定行带有 `(quick — coverage and Batch 3 not checked)` 标签
- [ ] 批次 3 的跳过不会使判定为 NOT ASSESSED：批次 3 未被提供，因此"已提供且被跳过"规则不触发
- [ ] 报告仍仅在 "May I write" 获批后写入

---

### 用例 11：`--platform`——平台批次和按平台的判定表

**夹具：**
- 同用例 1：运行器退出码 0，12/12 通过；开发者表示本次会话启动过构建，且在批次 1、2 或 3 中未选择任何 FAILED 项；
  每个故事均为 COVERED 或 EXPECTED
- 主机批次：开发者选择 "UI outside TV safe zone / text clipped —
  FAILED" 并描述暂停菜单上被裁剪的文本
- PC 和移动端批次（下方变体）：未选择任何项

**输入：** `/smoke-check sprint --platform console`

**预期行为：**
1. 阶段 1–3 同用例 1 运行
2. 阶段 4 询问批次 1–3，然后询问主机批次（手柄、TV 安全区、
   键盘/鼠标回退、冷启动）；失败后请求描述被裁剪的内容
3. 报告包含 Platform-Specific Results 表，其中有一行 Console
   （已运行检查、通过、失败 1、Platform Verdict FAIL），且无 PC 或 Mobile 行
4. 总体判定为 FAIL："Any platform with one or more FAIL checks
   contributes to the overall FAIL verdict"——即使自动化测试
   和批次 1–3 均通过
5. 询问 "May I write …"；批准后写入

**断言：**
- [ ] 除批次 1–3 外还询问主机批次
- [ ] 报告包含按平台的判定表，其中 Console 行为 FAIL
- [ ] 总体判定为 FAIL，仅由主机检查驱动
- [ ] 不询问 PC 或移动端批次，且不出现 PC 或 Mobile 行
- [ ] 用户对失败的描述记录在报告中
- [ ] 变体 `--platform all`，任何平台批次均未选择：PC、主机和移动端批次均被询问，表格有三行且均为 PASS，判定为 PASS
- [ ] 变体 `quick --platform pc`：阶段 3 和批次 3 如用例 10 被跳过，PC 批次仍被询问，表格有一行 PC

---

### 用例 12：阶段文件——每个 `references/` 文件在其阶段前读取，并在压缩后再次读取

**夹具：**
- 同用例 1（有效设置，12/12 通过，任何批次均未选择）
- 对话在阶段 3 期间被压缩，此时测试运行已完成，覆盖率扫描结果尚未使用

**输入：** `/smoke-check`

**预期行为：**
1. 在阶段 1 工作前读取 `references/1-detect-setup.md`，同样在调用测试运行器前读取
   `references/2-run-tests.md`，在提取故事列表前读取
   `references/3-coverage.md`，在第一次 `AskUserQuestion` 前读取
   `references/4-manual-checks.md`，在组装报告前读取
   `references/5-report.md`，在询问 "May I write" 前读取
   `references/6-write-gate.md`
2. 读取按阶段顺序逐阶段进行——每个阶段的步骤来自其文件，而非来自仅命名该文件的 `SKILL.md`
3. 压缩后，在扫描继续前再次读取 `references/3-coverage.md`（"Read it again if the conversation was compacted or resumed
   during this phase"）；已完成阶段的文件不再读取
4. 运行如用例 1 结束：判定 PASS，报告在批准后写入

**断言：**
- [ ] 转录中出现六次对 `references/1-…` 至 `6-…` 的 Read 调用，每阶段一次，按阶段顺序
- [ ] 每个文件在其自身阶段的第一个动作之前读取（2 为运行器，3 为故事扫描，4 为 `AskUserQuestion`，5 为报告，6 为写入询问）
- [ ] 压缩后在覆盖率工作继续前第二次读取 `references/3-coverage.md`
- [ ] 压缩后不再重新读取其他阶段的文件
- [ ] 这些读取不改变用例 1 的任何结果（判定 PASS）

---

## 协议合规性

- [ ] 对所有手动冒烟检查批次（批次 1、批次 2、批次 3）使用 `AskUserQuestion`，且批次 1 询问本次会话是否启动过构建；"未启动"产生 NOT ASSESSED
- [ ] 在报告运行器不可用之前，依次从 `commands.test`、`engine.path`、`PATH` 解析编辑器可执行文件；无法解析的裸 `godot` 绝不会被解读为"未安装引擎"
- [ ] 绝不编辑 `project.yaml`：缺少标志或使用相对路径的 `commands.test` 会为本次运行调整并报告给用户
- [ ] 在询问任何手动问题之前通过 Bash 运行自动化测试
- [ ] 在创建报告文件前询问 "May I write"——未经批准绝不写入
- [ ] 判定词汇为 PASS / PASS WITH WARNINGS / NOT ASSESSED / FAIL——无其他判定
- [ ] FAIL 由自动化测试失败、套件未完成（超时、编译/解析/构建错误、无结果文件）或批次 1/批次 2 的 FAIL 响应触发
- [ ] PASS WITH WARNINGS 由 MISSING 测试覆盖率、通过套件上的运行器警告（gdUnit4 101）或已确认的 NOT RUN 触发——且无严重失败
- [ ] 未确认的 NOT RUN（运行器不可用）产生 NOT ASSESSED——绝不是 FAIL，绝不是通过判定
- [ ] 零测试的运行、无法运行的运行器以及未确认的 `PlayMode: NOT RUN` 产生 NOT ASSESSED
- [ ] 任何时刻都不调用总监关卡

---

## 覆盖说明

- `quick` 参数（跳过阶段 3 覆盖率扫描和批次 3）为
  用例 10；`--platform` 参数（平台批次和按平台的
  判定表）为用例 11；各阶段的 `references/` 读取及
  压缩后的重新读取为用例 12。各平台批次的单独
  选项未逐一列举。
- 运行器不可用路径（NOT RUN，然后 NOT ASSESSED，直到开发者
  确认来自其 IDE 或 CI 的结果）由上述协议合规性
  断言覆盖。
- 在 `qa.level: minimal` 下，FAIL 为建议性，绝不阻止交接；用例 2
  固定为 `standard` 以测试阻止路径。Unity 的 `testcasecount="0"` 和
  Unreal 的 `No automation tests matched`（→ NOT ASSESSED）遵循用例 6 运行 A；
  未单独进行夹具测试。
- Linux 和 macOS 的 Unreal 命令（由 `uname -s` 选择）未进行
  夹具测试。在 macOS 上，Unreal 测试在设置 `commands.test` 之前为 NOT ASSESSED——在技能中断言，此处未给出用例。
- 无法进行的 Play Mode 运行（`PlayMode: NOT RUN`，未确认 →
  NOT ASSESSED）由协议合规性覆盖，而非单独用例。
