---
name: regression-suite
description: "Map test coverage to GDD critical paths, find fixed bugs lacking regression tests, flag drift from new features."
argument-hint: "[update | audit | report]"
user-invocable: true
allowed-tools: Read, Glob, Grep, Write, Edit, AskUserQuestion, Bash(bash "*/.claude/skills/regression-suite/../../hooks/yaml-helper.sh" resolve_config *)
model: sonnet
---

!`bash "${CLAUDE_SKILL_DIR}/../../hooks/yaml-helper.sh" resolve_config --keys automation,workflow,qa.level,system_overrides`

已在上方解析——按原样使用。若无配置块 → 使用
`.claude/docs/config-resolution.md` 中的默认值。


# 回归测试套件

本技能确保每个缺陷修复都有对应的测试作为支撑，该测试本应能捕获原始缺陷——并确保回归测试套件随着游戏演进保持最新。它还会检测新增功能是否缺少相应的回归覆盖。

回归测试套件不是一个新的测试类别——它是**`tests/` 中已有测试的精选列表**，这些测试共同覆盖了游戏的关键路径和已知故障点。本技能负责维护该列表。

**输出：** `tests/regression-suite.md`

**何时运行：**
- 修复缺陷之后（确认已编写回归测试，或识别出缺口）
- 阶段门禁之前——在 `qa.level: full` 时，`/gate-check` 要求存在回归测试套件
- 作为冲刺收尾的一部分，用于检测覆盖漂移

---

每次 `AskUserQuestion` 调用都遵循 `.claude/docs/automation-modes.md`
（协作模式始终询问 · 引导模式仅重大事项询问 · 自主模式记录并继续；
`automation_always_ask` 类别始终提示）。

**工作流层级**：按上方解析的 `modes.workflow`——除非显式设置，否则由 `modes.rigor` 提供——详见 `.claude/docs/workflow-modes.md`；在 `audit` 模式下，读取每个 GDD 时按系统考虑 `workflow_overrides.system_overrides.<system>`。它决定是映射 GDD 关键路径，还是仅做冒烟级覆盖——见步骤 2c。

**`qa.level`**：控制是否生成该套件。在 `minimal` 时，回归测试套件**不生成**（报告该情况并停止）；在 `standard` 时，于 Polish 阶段入口生成；在 `full` 时，于 Production 阶段入口生成。这是与 `workflow` 不同的维度。

## 1. 解析参数

**早期 `qa.level` 守卫（已在上方解析）：** 如果 `qa.level: minimal`，回归测试套件**不生成**——报告“在 qa.level minimal 下不生成回归测试套件”并**在此停止，在任何扫描之前**，适用于所有模式（`update` / `audit` / `report`）。这是 `qa.level` 维度；它不同于步骤 2c 中 `workflow` 层级的 `minimal` 分支（后者只改变关键路径的*来源*，而不改变套件*是否*运行）。不要因为 `qa.level` 而进入步骤 2c 的 `minimal` 分支。此停止的判定为 **NOT ASSESSED**（第 7 节）——该级别不要求测试，且未扫描任何内容。

**模式：**
- `/regression-suite update` — 扫描本冲刺的新缺陷修复并检查是否存在回归测试；将新测试添加到套件清单
- `/regression-suite audit` — 对所有 GDD 关键路径与现有测试覆盖进行完整审计；标记没有回归测试的路径
- `/regression-suite report` — 只读状态报告（不写入）；适用于冲刺评审
- 无参数 — 如果明显有活跃冲刺（存在冲刺计划且包含进行中的故事），运行 `update`。如果情况不明确或未检测到活跃冲刺，使用 `AskUserQuestion`：
  - 提示：“未指定子命令。你想运行哪个模式？”
  - 选项：
    - `[A] update — 扫描本冲刺的新缺陷修复并添加缺失的回归测试`
    - `[B] audit — 对所有 GDD 关键路径与现有测试覆盖进行完整审计`
    - `[C] report — 只读状态报告（不写入）`

---

## 2. 加载上下文

### 步骤 2a — 加载现有回归测试套件

如果 `tests/regression-suite.md` 存在，则读取它。提取：
- 已注册回归测试总数
- 最后更新日期
- 任何被标记为 `STALE` 或 `QUARANTINED` 的测试

如果不存在：注明“未找到回归测试套件——将创建一个。”

### 步骤 2b — 加载测试清单

用 Glob 匹配所有测试文件：
```
tests/unit/**/*_test.*
tests/integration/**/*_test.*
tests/regression/**/*
```

对每个文件，记录其所属系统（来自目录路径）和文件名。
除非需要将名称映射到测试，否则不要读取测试文件内容。

### 步骤 2c — 加载 GDD 关键路径

对于 `audit` 模式：读取 `design/gdd/systems-index.md` 获取所有系统，然后按每个系统的工作流层级（已在上方解析）限定扫描范围：
- **`full`** — 读取 GDD 并映射所有章节中的关键路径。
- **`standard`** — 同上，但仅从必需章节映射（验收标准、边界情况，以及系统定义数值规则时的公式）。
  通过 `system_overrides` 固定到更高层级的系统，按其更高层级映射。
- **`minimal`** — **跳过 GDD 关键路径扫描**。改为读取 `production/qa/smoke-*.md` 中最新的冒烟检查报告，并将其所覆盖的关键路径作为回归范围（步骤 3 将覆盖情况与这些路径对照映射，而不是与 GDD 验收标准对照）。如果不存在冒烟报告，则以判定 **NOT ASSESSED — 没有可用于提取关键路径的冒烟报告** 停止——在 minimal 下没有冒烟报告就没有关键路径来源；请先运行 `/smoke-check`。

（层级仅影响 `audit` 模式；`update` 和 `report` 模式与层级无关。）

按章节读取每个 GDD：使用 Grep 工具（模式 `^#`，内容模式）找到所需标题，然后用 offset 和 limit 读取这些范围。在 `full` 下即读取每个章节，按范围读取，因为对超过 40 KB 的文件进行整文件 Read 会被拒绝。

对于每个在范围内的 MVP 层级系统的 GDD，提取：
- 验收标准（这些定义了关键路径）
- 公式章节（公式必须有回归测试）
- 边界情况章节（已知边界情况应有回归测试）

对于 `update` 模式：跳过完整 GDD 扫描。改为读取当前冲刺计划和故事文件，找出本冲刺中状态为 Complete 的故事。

### 步骤 2d — 加载已关闭的缺陷

用 Glob 匹配 `production/qa/bugs/*.md`，并筛选出具有 `Status: Closed` 或 `Status: Fixed` 字段的缺陷。记录：
- 该缺陷属于哪个故事或系统
- 修复描述中是否提及回归测试

---

## 3. 映射覆盖情况——关键路径

仅适用于 `audit` 模式。（在 `minimal` 下，关键路径来自步骤 2c 中确定的冒烟检查报告，而不是 GDD 验收标准——将覆盖情况与这些冒烟路径对照映射，并跳过下面的 GDD 标准循环。）

对于每个 GDD 验收标准，判断是否存在测试：

1. 在 `tests/unit/[system]/` 和 `tests/integration/[system]/` 中 Grep 与该标准关键名词/动词相关的文件名和函数名
2. 分配覆盖状态：

| 状态 | 含义 |
|--------|---------|
| **COVERED** | 存在针对该标准逻辑的测试文件 |
| **PARTIAL** | 存在测试，但未覆盖所有情况（例如仅覆盖正常路径） |
| **MISSING** | 未找到针对该关键路径的测试 |
| **EXEMPT** | 视觉/手感或 UI 标准——按设计不可自动化 |

3. 将对应公式或状态机的 MISSING 项提升为 **HIGH PRIORITY** 缺口——这些是最可能的回归来源。

---

## 4. 映射覆盖情况——已修复的缺陷

对于每个已关闭的缺陷：

1. 从缺陷的元数据中提取系统 slug
2. 在 `tests/unit/[system]/` 和 `tests/integration/[system]/` 中 Grep 引用该缺陷 ID 或特定故障场景的测试
3. 分配：
   - **HAS REGRESSION TEST** — 找到了能捕获此缺陷的测试
   - **MISSING REGRESSION TEST** — 缺陷已修复，但没有测试防止其复发

对于 MISSING REGRESSION TEST 项：
- 将其标记为回归缺口
- 建议测试文件路径：`tests/unit/[system]/[bug-slug]_regression_test.[ext]`
- 注明：“没有此测试，该缺陷可能在未来的冲刺中悄无声息地复发。”

---

## 5. 检测覆盖漂移

当游戏不断增长而回归测试套件没有跟上时，就会发生覆盖漂移。

检查漂移指标：
- 本冲刺完成的故事在 `tests/` 中没有对应的测试文件
- 自上次回归测试套件更新以来，`systems-index.md` 中新增了系统
- 自回归测试套件上次更新以来，GDD 章节被新增或修订
  （如有 GDD 文件修改提示，使用 Grep；否则询问用户）
- `tests/regression-suite.md` 的最后更新日期与当前日期对比——如果间隔 > 2 个冲刺，标记为可能已过时

---

## 6. 生成报告和套件清单

### 报告格式（在对话中）

```
## Regression Suite Status

**Mode**: [update | audit | report]
**Existing registered tests**: [N]
**Test files scanned**: [N]

### Critical Path Coverage (audit mode only)
| System | Total ACs | Covered | Partial | Missing | Exempt |
|--------|-----------|---------|---------|---------|--------|
| [name] | [N] | [N] | [N] | [N] | [N] |

**Coverage rate (non-exempt)**: [N]%

### Bug Regression Coverage
| Bug ID | System | Severity | Has Regression Test? |
|--------|--------|----------|----------------------|
| BUG-NNNN | [system] | S[N] | YES / NO ⚠ |

**Bugs without regression tests**: [N]

### Coverage Drift Indicators
[List new systems or stories with no test coverage, or "None detected."]

### Recommended New Regression Tests
| Priority | System | Suggested Test File | Covers |
|----------|--------|---------------------|--------|
| HIGH | [system] | `tests/unit/[system]/[slug]_regression_test.[ext]` | BUG-NNNN / AC-[N] |
| MEDIUM | [system] | `tests/unit/[system]/[slug]_test.[ext]` | [criterion] |
```

### 套件清单格式（`tests/regression-suite.md`）

> **在计算覆盖率之前，检查分母。** 如果 GDD
> glob 返回**零个关键路径**，或测试 glob 返回**零个测试
> 文件**，不要输出百分比——报告
> `Coverage: NOT ASSESSED — [no GDDs found | no test files found]`，并说明哪一侧为空以及生成它的技能（GDD 对应 `/map-systems` 和
> `/design-system`，测试脚手架对应 `/test-setup`）。
>
> 从空分母计算出的百分比不是低分；它根本不是一个
> 数字。`0%` 读起来像“已测量且很糟糕”，`100%` 读起来像“已测量且
> 完美”——两者都是对一次从未发生的比较的断言。这与 `/scope-check` 在 Phase 4 守卫中防范的缺陷相同，措辞也相同：
> *“从没有基线项计算出的百分比不是一个小数字；它不是一个
> 数字。”*

清单是一个精选索引——不是测试本身，而是记录哪些测试应在发布前始终通过的注册表：

```markdown
# Regression Suite Manifest

> Last Updated: [date]
> Total registered tests: [N]
> Coverage: [N]% of GDD critical paths

## How to run

[Engine-specific command to run all regression tests]

## Registered Regression Tests

### [System Name]

| Test File | Test Function (if known) | Covers | Added |
|-----------|--------------------------|--------|-------|
| `tests/unit/[system]/[file]_test.[ext]` | `test_[scenario]` | AC-N / BUG-NNNN | [date] |

## Known Gaps

Tests that should exist but don't yet:

| Priority | System | Suggested Path | Covers | Reason Not Yet Written |
|----------|--------|----------------|--------|------------------------|
| HIGH | [system] | `tests/unit/[system]/[path]` | BUG-NNNN | Bug fixed without test |

## Quarantined Tests

Tests that are flaky or disabled (do not run in CI):

| Test File | Function | Reason | Quarantined Since |
|-----------|----------|--------|-------------------|
| (none) | | | |
```

---

## 7. 写入输出

在 `update` 或 `audit` 模式下，询问：“我可以写入/更新 `tests/regression-suite.md` 以包含当前的回归测试套件清单吗？”

对于 `update` 模式：追加新条目；绝不删除现有条目
（使用 `Edit` 进行定向插入）。
对于 `audit` 模式：用更新后的覆盖数据重写完整清单。
对于 `report` 模式：不写入任何内容。

写入后（如获批准）：

- 对于每个 HIGH 优先级缺口：“考虑在下一个冲刺之前创建缺失的回归测试。运行 `/test-helpers` 来搭建测试文件。”
- 如果缺陷回归缺口 > 0：“没有回归测试，这些缺陷可能悄无声息地复发。下一个冲刺应包含一个编写缺失测试的故事。”
- 如果检测到覆盖漂移：“回归测试套件可能正在漂移。考虑在下一个冲刺边界运行 `/regression-suite audit`。”

在 `workflow: minimal` 下没有冲刺，因此将上述三行中的“下一个冲刺”改为“下一个故事”。

判定，首个匹配者胜出：
- **NOT ASSESSED** — 第 1 节在 `qa.level: minimal` 处的停止：“在 qa.level minimal 下不生成回归测试套件”。该级别不要求测试；未扫描或写入任何内容。
- **NOT ASSESSED** — 上述 `minimal` 停止：没有可用于提取关键路径的冒烟报告；将 `/smoke-check` 指明为修复方式。
- **NOT ASSESSED** — 覆盖结果返回 `Coverage: NOT ASSESSED — [reason]`（没有 GDD 或没有测试文件）；说明原因。绝不要对未计算的覆盖数字报告 COMPLETE。
- **BLOCKED** — `update` 或 `audit` 模式且用户拒绝写入。
- **COMPLETE** — `update` / `audit`：回归测试套件已更新；`report`：已显示覆盖报告（report 模式不写入任何内容）。

---

## 协作协议

**适用于 `collaborative` 模式（默认）。** 对于 `guided` 和
`autonomous` 模式，请参阅 `.claude/docs/automation-modes.md`——以下规则描述的是协作模式的要求，而非通用行为。

- **未经用户明确批准，绝不从清单中移除现有回归测试**——移除一个刻意编写的测试本身就是一种回归风险
- **缺口是建议性的，而非阻塞性的**——清楚地呈现它们，但不要阻止其他工作继续进行（`qa.level: full` 除外，此时阶段门禁要求回归测试套件）
- **隔离不是删除**——间歇性失败的测试应被隔离（在清单中注明）而不是移除；它们应由 `/test-flakiness` 修复
- **写入前询问**——在创建或更新清单之前始终确认
