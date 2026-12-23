# 技能测试规范：/test-flakiness

## 技能摘要

`/test-flakiness` 从多次 CI 或本地测试运行的结果中找出不稳定的测试。它接受一个日志路径、`scan`（所有可用的结果文件——来自 gdUnit4 的 JUnit XML，位于 `reports/` 或保存到 `test-results/` 中；来自 Unity 的 NUnit XML，位于 `test-results/` 中；Unreal 自动化日志，位于 `Saved/Logs/` 中），或 `registry`（针对已位于 `tests/regression-suite.md` 隔离区中的测试的修复指导）。如果没有结果数据，它会列出三种获取数据的方式，然后停下来询问。它跨多次运行构建每个测试的历史记录，按失败率对既有通过又有失败的测试进行分类——>25% 为 High（立即隔离），5–25% 为 Moderate（直接修复，暂不隔离），1–5% 为 Low（监控）——并根据其原因表给出可能的成因和修复方向，使用 Grep 搜索测试文件。当运行次数少于 3 次时，无论失败率如何，每个发现都是“suspected”（疑似）而非“confirmed”（已确认），且不会隔离任何测试；摘要表的 Confidence 列会说明是哪一种。它会分别询问“May I update the quarantine section of `tests/regression-suite.md`…?”和“May I write a full flakiness report to `production/qa/flakiness-report-[date].md`?”，追加隔离条目而不移除现有条目，并且从不删除测试文件。不调用任何 director 门禁。判定结果：COMPLETE（已写入报告）或 BLOCKED（用户拒绝写入）。

---

## 静态断言（结构性）

由 `/skill-test spec` 对照 SKILL.md 检查——无需 fixture。

- [ ] 具有必需的前置元数据字段：`name`、`description`、`argument-hint`、`user-invocable`、`allowed-tools`
- [ ] 具有 ≥2 个阶段标题
- [ ] 包含判定关键词：COMPLETE、BLOCKED，以及不稳定等级 High / Moderate / Low
- [ ] 包含针对 `tests/regression-suite.md` 和 `production/qa/flakiness-report-[date].md` 的“May I”写入措辞
- [ ] 具有下一步交接（第 7 节：添加跳过注解，在发布门禁之前安排修复）

---

## Director 门禁检查

无。不稳定检测是一个咨询性质量技能；不调用任何门禁。

---

## Fixture 默认值

除非其自身的 Fixture 另有说明，每个用例的 `project.yaml` 都设置 `modes.rigor: minimal` 和 `modes.automation: collaborative`，且没有 `project.local.yaml`。规则：`studio-tests/CLAUDE.md` § Fixture 默认值。

---

## 测试用例

### 用例 1：正常路径——来自 JUnit 历史记录的 High 不稳定，经批准后隔离

**Fixture：**
- `project.yaml`：`engine.name: godot`；`modes.automation` 未设置（collaborative）
- `test-results/` 中有 6 个 gdUnit4 JUnit XML 文件，来自同一提交的 6 次运行
- `test_loot_drop_rolls_rare_item` 在 6 次运行中有 2 次失败（33%）；其余 40 个测试在全部 6 次运行中均通过
- `tests/unit/loot/loot_drop_test.gd` 调用 `randf()` 且未设置种子
- `tests/regression-suite.md` 有一个 Quarantined Tests 表，其中已有 1 个条目

**输入：** `/test-flakiness scan`

**预期行为：**
1. 技能在 `test-results/` 中找到 XML 文件，并解析 `<testcase name=` 以及 `<failure` / `<error` 条目
2. 技能构建 `test_id → [run1 … run6]`，并找到一个既有通过又有失败的测试
3. 在 6 次运行中 33% 高于 25% → **High** 不稳定，Confidence 为 confirmed → 立即隔离
4. 对 `loot_drop_test.gd` 的 Grep 找到 `randf` → 可能成因：Random seed；修复方向：传入显式种子
5. 隔离建议指明 gdUnit4 的 GDScript 跳过参数（`_do_skip := true`、`_skip_reason := "flaky: ..."`）作为跳过该测试的方式
6. 摘要显示：已分析运行次数 6、已跟踪测试数 41、该不稳定测试的失败率为 33%，以及 40 个结果一致的测试
7. 技能询问“May I update the quarantine section of `tests/regression-suite.md` with the flaky tests found?”，并另行询问“May I write a full flakiness report to `production/qa/flakiness-report-[date].md`?”
8. 获得批准后，使用 `Edit` 追加新条目；现有条目保留
9. 判定：**COMPLETE**——已写入不稳定报告

**断言：**
- [ ] `test-results/` 中的 JUnit XML 结果按测试跨全部 6 次运行进行解析
- [ ] 该不稳定测试被点名，并给出其失败率、Confidence 为 confirmed，且分类为 High → 隔离
- [ ] 所指明的跳过机制是 gdUnit4 的 `_do_skip` / `_skip_reason` 参数对，而非虚构的标志
- [ ] 可能成因为 Random seed，并给出显式种子的修复方向
- [ ] 两次写入分别询问，且各自在发生之前询问
- [ ] 追加隔离条目，且不移除现有条目
- [ ] 判定为 COMPLETE

---

### 用例 2：Moderate 不稳定——直接修复，不隔离

**Fixture：**
- `project.yaml`：`engine.name: godot`
- `test-results/` 中有 20 个 JUnit XML 文件，来自同一提交的 20 次运行
- `test_physics_bounce_height_matches_spec` 在 20 次运行中有 3 次失败（15%）
- 该测试断言 `bounce_height == 0.5`

**输入：** `/test-flakiness scan`

**预期行为：**
1. 技能计算出 15% 的失败率 → **Moderate** 不稳定
2. 对测试文件的 Grep 找到浮点数相等比较 → 可能成因：Floating point
3. 建议：“This test is intermittently unreliable… Do not quarantine yet — fix the test directly”，修复方向为使用 epsilon 比较（`is_equal_approx`）

**断言：**
- [ ] 15% 的失败率被分类为 Moderate
- [ ] 建议是直接修复，而非隔离
- [ ] 成因为 Floating point，且修复方案指明 epsilon 比较，例如 `is_equal_approx`

---

### 用例 3：无结果数据——列出选项并停止

**Fixture：**
- 没有 `test-results/` 目录，没有 `.github/` 目录，没有 `Saved/Logs/`
- 未给出日志路径

**输入：** `/test-flakiness scan`

**预期行为：**
1. 技能找不到任何 CI 或本地结果数据
2. 技能打印“No CI log data found…”，并给出三个选项：至少运行测试套件 3 次并收集日志；将 CI 日志保存到 `test-results/`；运行 `/test-flakiness registry`
3. 技能停下来并询问用户要采用哪个选项
4. 不生成不稳定表，也不写入任何内容

**断言：**
- [ ] 输出说明未找到 CI 日志数据
- [ ] 列出全部三个选项，包括 `/test-flakiness registry`
- [ ] 技能停下来询问，而不是报告干净的结果
- [ ] 不写入任何文件

---

### 用例 4：运行次数过少——疑似，而非已确认

**Fixture：**
- `project.yaml`：`engine.name: godot`
- `test-results/` 中只有 2 个 JUnit XML 文件，来自同一提交的 2 次运行
- `test_save_roundtrip_preserves_inventory` 在一次运行中通过，在另一次运行中失败

**输入：** `/test-flakiness scan`

**预期行为：**
1. 技能解析两个文件，并找到该测试既有通过又有失败——失败率为 50%
2. 由于运行次数少于 3 次，该发现被标记为“suspected”而非“confirmed”：摘要表的 Confidence 显示为 suspected，且 High 等级的“立即隔离”不适用
3. 该测试不被隔离；建议是在采取行动前收集更多运行数据
4. 技能询问是否有更多运行数据可用
5. Data Limitations 部分注明可用运行次数少于 5 次，因此置信度较低

**断言：**
- [ ] 该发现在摘要表的 Confidence 列中被标记为 suspected，而非 confirmed
- [ ] 50% 的失败率不会触发隔离——不建议跳过，且任何回归套件备注都将该测试标记为 suspected
- [ ] 技能询问是否有更多运行数据可用
- [ ] Data Limitations 说明分析的运行次数少于 5 次

---

### 用例 5：完整审查模式下的 Registry 模式——为已知隔离测试提供指导，无门禁

**Fixture：**
- `project.yaml`：`modes.review_mode: full`
- `tests/regression-suite.md` 的 Quarantined Tests 表列出 `test_ai_path_recalc_avoids_blocked_tile`（原因：timing）和 `test_scene_load_spawns_player`（原因：scene not ready）

**输入：** `/test-flakiness registry`

**预期行为：**
1. 技能读取 `tests/regression-suite.md` 的隔离区
2. 对每个被隔离的测试，它从原因表给出修复指导：Timing / async → 使用显式 await 或同步，而非基于时间的延迟；Scene/prefab load race → 在实例化后等待一帧（`await get_tree().process_frame`）
3. 无论审查模式如何，都不调用 director 门禁
4. 现有隔离条目不被移除，且技能不删除或编辑任何测试文件

**断言：**
- [ ] 输入是 `tests/regression-suite.md` 的隔离区
- [ ] 每个被隔离的测试都获得与其原因匹配的修复方向
- [ ] 在任何审查模式下都不调用 director 门禁
- [ ] 不移除任何隔离条目，也不删除任何测试文件

---

## 协议合规性

- [ ] 在分析之前定位结果数据（`test-results/` XML、`Saved/Logs/` 或给定的日志路径）；若没有，则列出三个选项并停下来询问
- [ ] 按失败率对既有通过又有失败的测试进行分类：>25% 为 High（隔离），5–25% 为 Moderate（修复，不隔离），1–5% 为 Low（监控）
- [ ] 从原因表给出可能的成因和修复方向，使用 Grep 搜索测试文件
- [ ] 仅当测试在多次运行之间既有通过又有失败且其间没有代码变更时，才将其计为不稳定
- [ ] 当运行次数少于 3 次时，在摘要的 Confidence 列中将发现标记为 suspected 而非 confirmed，且不隔离任何测试
- [ ] 在更新 `tests/regression-suite.md` 之前以及在写入 `production/qa/flakiness-report-[date].md` 之前分别询问
- [ ] 追加隔离条目，从不移除现有条目，且从不删除测试文件
- [ ] 不调用任何 director 门禁
- [ ] 写入时以 COMPLETE 结束，拒绝时以 BLOCKED 结束；若无结果数据，则列出三个选项并停下来询问（用例 3），从不报告干净的结果

---

## 覆盖说明

- 无参数路径（当 CI 日志可访问时运行 `scan`，否则运行 `registry`）在此未测试。
- Unity NUnit XML 遵循与用例 1 相同的流程，从 `<test-case` 元素及其 `result` 属性读取；未单独测试。
- Unreal 有所不同，在此未测试：其结果位于 `Saved/Logs/` 中的纯文本 `Result={Success}` / `Result={Fail}` 行（每个测试打印 `Test Completed. Result={<status>}`），且其跳过机制为 NOT SOURCEABLE，因此被隔离的 Unreal 测试会被记录，并询问用户其 CI 如何排除它。gdUnit4 C# 测试同样如此。
- Low 等级（1–5%）需要 20 次或更多运行才能达到，未测试。
