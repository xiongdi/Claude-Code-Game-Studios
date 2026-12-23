---
name: test-flakiness
description: "Find flaky tests from CI logs — aggregates pass rates, spots intermittent failures, recommends quarantine. After multiple runs."
argument-hint: "[ci-log-path | scan | registry]"
user-invocable: true
allowed-tools: Read, Glob, Grep, Write, Edit, Bash(ls -t *), Bash(bash "*/.claude/skills/test-flakiness/../../hooks/yaml-helper.sh" resolve_config *)
model: sonnet
---

!`bash "${CLAUDE_SKILL_DIR}/../../hooks/yaml-helper.sh" resolve_config --keys automation`

**自动化模式**：解析 `modes.automation`（`project.local.yaml` →
`project.yaml` → 默认 `collaborative`）。每次 `AskUserQuestion` 调用和
每次文件写入都遵循 `.claude/docs/automation-modes.md`
（collaborative 始终询问 · guided 仅重大事项询问 · autonomous 记录并继续；
`automation_always_ask` 类别始终提示）。

# 测试不稳定性检测

不稳定测试（flaky test）是指在没有代码变更的情况下有时通过、有时失败的测试。在某些方面，不稳定测试比没有测试更糟——它们会让团队习惯于忽略红色的 CI 运行，从而掩盖真正的失败。本技能负责识别这些测试、解释可能的原因，并建议对每个测试进行隔离还是修复。

**输出：** 更新后的 `tests/regression-suite.md` 隔离区段 + 可选的
`production/qa/flakiness-report-[date].md`

**何时运行：**
- 打磨阶段（测试已经运行多次；统计信号可靠）
- 当开发者开始把 CI 失败当作“可能是不稳定”而忽略时
- 在 `/regression-suite` 识别出需要诊断的已隔离测试之后

---

## 1. 解析参数

**模式：**
- `/test-flakiness [ci-log-path]` — 分析指定的 CI 运行日志文件
- `/test-flakiness scan` — 扫描 `.github/` 或标准日志输出目录中所有可用的 CI 日志
- `/test-flakiness registry` — 读取现有的 regression-suite.md 隔离区段，为已知的不稳定测试提供修复指导
- 无参数 — 自动检测：如果 CI 日志可访问则运行 `scan`，否则运行 `registry`

---

## 2. 定位 CI 日志数据

### 选项 A — GitHub Actions（首选）

检查测试结果产物：
```bash
ls -t .github/ 2>/dev/null
ls -t test-results/ 2>/dev/null
```

对于 Godot 项目：GdUnit4 输出与 JUnit 格式兼容的 XML 结果，位于 `reports/`（其默认报告文件夹，`res://reports/`）。检查 `reports/` 以及你保存运行结果的任何 `test-results/` 目录中的 `.xml` 文件。

对于 Unity 项目：game-ci 测试运行器默认将 NUnit XML 输出到 `test-results/`。

对于 Unreal 项目：自动化日志位于 `Saved/Logs/`。用 grep 搜索
`Result={Success}` 和 `Result={Fail}`——每个测试都会打印
`Test Completed. Result={<status>}`
（`docs/engine-reference/unreal/current-best-practices.md`，“Command Line”）。

### 选项 B — 本地日志文件

如果提供了路径参数，直接读取该文件。

### 选项 C — 没有可用的日志数据

如果未找到日志：
> “未找到 CI 日志数据。要检测不稳定测试，本技能需要多次运行的测试结果历史。选项：
> 1. 至少运行测试套件 3 次并收集输出日志
> 2. 检查 CI 流水线输出并将日志保存到 `test-results/`
> 3. 运行 `/test-flakiness registry` 以查看 `tests/regression-suite.md` 中已被标记为不稳定的测试”

停止并询问用户选择哪个选项。

---

## 3. 解析测试结果

对于找到的每个 CI 日志或结果文件，解析：

**JUnit XML 格式**（GdUnit4）：
- 用 grep 搜索 `<testcase name=` 以获取测试名称
- 用 grep 搜索 `<failure` 或 `<error` 以识别失败
- 解析 `classname` 和 `name` 属性以获取完整的测试标识符

**NUnit XML 格式**（Unity——即 `/smoke-check` 读取其 `<test-run>` 元素的文件）：
- 每个测试是一个 `<test-case` 元素；其 `fullname` 属性是标识符
- 其 `result` 属性为 `Passed`、`Failed`、`Inconclusive` 或 `Skipped`
  （`docs/engine-reference/unity/current-best-practices.md`，“Command Line”）；
  只有 `Passed` 和 `Failed` 进入历史记录

**纯文本日志**：
- 用 grep 搜索通过/失败模式：
  - Godot：测试名称附近的 `PASSED` / `FAILED`
  - Unreal：`Result={Success}` / `Result={Fail}`
  - Unity：`Test passed` / `Test failed`

构建表格：`test_id → [run1_result, run2_result, run3_result, ...]`

---

## 4. 识别不稳定测试

如果某个测试在结果历史中同时出现 PASS 和 FAIL 结果，且各次运行之间没有代码变更，则该测试是**不稳定的**。

不稳定程度阈值：
- **高不稳定**：失败率 >25% — 立即隔离
- **中等不稳定**：失败率 5–25% — 尽快调查并修复
- **低/疑似不稳定**：失败率 1–5% — 监控；可能是真正的罕见失败

**运行次数少于 3 次时，无论失败率如何，所有发现都是*疑似*。**
两次运行中失败一次看起来是 50%，但这只是一个数据点：不要隔离它，将其标记为疑似，并询问是否有更多运行数据可用。
上述分级和隔离从 3 次运行起适用。

对于每个不稳定测试，对可能的原因进行分类：

### 原因分类

| 原因 | 症状 | 修复方向 |
|-------|----------|---------------|
| **时序 / 异步** | 在等待信号或定时器后失败；通过率与系统负载相关 | 添加显式 await/同步；避免基于时间的延迟 |
| **顺序依赖** | 在特定其他测试之后运行时失败；单独运行时通过 | 添加适当的 setup/teardown；确保测试隔离 |
| **随机种子** | 无规律地间歇性失败；涉及 RNG | 传入显式种子；不要在测试中使用 `randf()` |
| **资源泄漏** | 在测试运行后期更频繁地失败 | 修复 teardown 中的清理；检查孤立节点（Godot）或对象释放（Unity） |
| **外部状态** | 当先前测试留下的文件、场景或全局状态存在时失败 | 将测试与文件系统隔离；使用内存中的 mock |
| **浮点数** | 在 `== 0.5` 之类的比较上失败 | 使用 epsilon 比较（`is_equal_approx`、`Assert.AreApproximately`） |
| **场景/预制体加载竞态** | 场景尚未就绪时失败 | 实例化后等待一帧；使用 `await get_tree().process_frame` |

使用 Grep 检查测试文件中是否存在时序调用、randf、全局状态访问或浮点数相等比较，以缩小原因范围。

---

## 5. 建议操作

对于每个不稳定测试：

**隔离（高不稳定）：**
> “立即隔离此测试。使用引擎自身的机制跳过它，在 `tests/regression-suite.md` 的隔离区段中记录它，并在移除隔离之前修复根本原因。”

按引擎划分的跳过机制——只提及项目所用引擎对应的那一种：
- **Godot（gdUnit4），GDScript**：测试函数上的跳过参数——
  `func test_x(_do_skip := true, _skip_reason := "flaky: [cause]")`。gdUnit4 在
  `addons/gdUnit4/src/core/GdUnitTestSuiteScanner.gd` 中读取参数名 `do_skip` 和 `skip_reason`（允许前导 `_`），截至 gdUnit4 6.2.2；
  请针对已安装版本在该文件中确认。
- **Godot（gdUnit4），C#**：**无法溯源**——gdUnit4 的 C# 测试特性不在 `addons/gdUnit4/` 源码中，且 `docs/engine-reference/godot/` 未涵盖它们。将其记录在隔离区段中，并询问用户他们的 C# 测试是如何跳过的；不要臆造特性。
- **Unity（NUnit）**：`[Ignore("flaky: [cause]")]` — NUnit 3 要求提供原因
- **Unreal**：**无法溯源**——`docs/engine-reference/unreal/` 未记录任何跳过自动化测试的方法。将其记录在隔离区段中，并询问用户他们的 CI 如何排除测试；不要臆造标志。

**调查并尽快修复（中等）：**
> “此测试间歇性不可靠。根本原因似乎是 [cause]。
> 建议修复：[基于原因分类的具体修复]。暂不隔离——直接修复该测试。”

**监控（低/疑似）：**
> “此测试显示出疑似不稳定性。在隔离之前收集更多运行数据。在回归套件中将其记为‘疑似’。”

---

## 6. 生成报告

### 对话内摘要

```
## Flakiness Detection Results

**Runs analysed**: [N]
**Tests tracked**: [N]

### Flaky Tests Found

| Test | System | Fail Rate | Confidence | Likely Cause | Recommendation |
|------|--------|-----------|------------|--------------|----------------|
| [test_name] | [system] | [N]% | confirmed | Timing | Quarantine + fix async |
| [test_name] | [system] | [N]% | confirmed | Float comparison | Fix: use epsilon compare |
| [test_name] | [system] | [N]% | suspected (fewer than 3 runs) | Order dependency | Collect more runs before acting |

### Clean Tests (no flakiness detected)

[N] tests ran across [N] runs with consistent results — no flakiness detected.

### Data Limitations

[Note if fewer than 5 runs were available — fewer runs = less statistical confidence]
```

---

## 7. 更新回归套件 + 可选报告文件

询问：“我可以将发现的不稳定测试更新到 `tests/regression-suite.md` 的隔离区段吗？”

如果同意：使用 `Edit` 向 Quarantined Tests 表格追加条目。
绝不要移除现有的隔离条目——只添加新条目。

（单独）询问：“我可以将完整的不稳定性报告写入 `production/qa/flakiness-report-[date].md` 吗？”

完整报告包含逐测试分析，包括原因详情和引擎特定的修复代码片段。

写入之后：

- 对于每个已隔离的测试：“添加引擎特定的跳过注解以在 CI 中禁用此测试。在根本原因修复后重新启用。”
- 对于可修复的测试：“[test] 的修复很直接——将第 [N] 行的相等比较改为使用 `is_equal_approx`。”
- 总结：“一旦所有隔离注解都已应用，CI 应该会运行通过。在发布门禁之前为 [N] 个已隔离测试安排修复工作。”

---

## 协作协议

- **绝不删除测试文件**——隔离意味着添加注解 + 列出，而不是移除
- **统计置信度很重要**——运行次数 < 3 时，将发现标记为“疑似”而非“已确认”；询问是否有更多运行数据可用
- **修复始终是目标**——隔离是临时的；即使建议隔离，也要给出修复方向
- **写入前询问**——回归套件更新和报告文件都需要明确批准。写入时：结论：**COMPLETE** — 已写入不稳定性报告。拒绝时：结论：**BLOCKED** — 用户拒绝写入。
- **CI 中的不稳定性是团队问题**——清晰地呈现列表和建议操作；不要在不告知团队的情况下悄悄隔离
