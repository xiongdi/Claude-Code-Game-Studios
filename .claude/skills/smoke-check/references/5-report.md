# /smoke-check — 阶段 5：生成报告

> 属于 `/smoke-check` 的一部分。`SKILL.md` 说明了何时读取本文件；它所解析的设置以及其后续标题下的规则在此仍然适用。

## 阶段 5：生成报告

**本文件内容：**

- 报告模板，以及判定规则
- `NOT ASSESSED` 及其排序位置

组装完整的冒烟检查报告：

````markdown
## 冒烟检查报告
**日期**: [date]
**冲刺**: [sprint name / number, or "Not identified"]
**引擎**: [engine]
**QA 计划**: [path, or "Not found — run /qa-plan first"]
**参数**: [sprint | quick | blank]

---

### 自动化测试

**状态**: [PASS ([N] tests, [N] passing) | PASS WITH WARNINGS ([N] tests
passing; [the runner's warning, e.g. [N] orphan nodes leaked]) | FAIL ([N]
failures, or did not complete: [timeout | compile, parse or build error | no
results file]) | NOT ASSESSED ([reason, e.g. zero tests executed, runner could
not run]) | NOT RUN ([reason]) | WAIVED (qa.level: minimal — no game tests)]

[Unity：每个测试平台一行状态 — `EditMode:` 和 `PlayMode:`。]

[仅 WAIVED 时：] **构建检查**: [PASS — `[command]` exit 0 | FAIL — [reason] |
NOT RUN — [commands.smoke and commands.build unset | executable not found]]

[如果 FAIL，列出失败的测试：]
- `[test name]` — [brief failure description from runner output]

[如果 NOT RUN：]
"需要手动确认：测试在你的本地 IDE 或 CI 中是否通过？这将决定自动化测试这一行是否对 FAIL 判定产生影响。"

---

### 测试覆盖率

| 故事 | 类型 | 测试文件 | 覆盖状态 |
|-------|------|-----------|----------------|
| [title] | Logic | `tests/unit/[system]/[slug]_test.[ext]` | COVERED |
| [title] | Visual/Feel | `production/qa/evidence/[slug]-screenshots.md` | MANUAL |
| [title] | Logic | — | MISSING ⚠ |
| [title] | Config/Data | — | EXPECTED |

**摘要**: [N] 已覆盖，[N] 手动，[N] 缺失，[N] 预期。

[如果为 `quick`：] 用 "覆盖率：未检查（快速运行）——在交接前请运行 `/smoke-check sprint`。" 替代表格和摘要。

---

### 手动冒烟检查

- [x] 本次会话已启动构建 — 是 [或：`NOT RUN — build not launched this session`；未询问以下批次]
- [x] 游戏启动无崩溃 — PASS
- [x] 新游戏开始 — PASS
- [x] [核心机制] — PASS
- [ ] [其他检查] — FAIL：[用户的描述]
- [x] 保存 / 加载 — PASS
- [-] 性能 — 本次会话未检查

---

### 缺失的测试证据

在通过 `/story-done` 标记为 COMPLETE 之前必须有测试证据的故事：

- **[故事标题]** (`[path]`) — Logic 故事没有测试文件。
  预期位置：`tests/unit/[system]/[story-slug]_test.[ext]`

[如果没有：] "所有 Logic 和 Integration 故事都有测试覆盖。"
[如果为 `quick`：] "未检查（快速运行）。" — 绝不要使用上面那句话，因为快速运行并未证明这一点。

---

### 平台特定结果 *（仅在提供了 `--platform` 时）*

| 平台 | 已运行检查数 | 通过 | 失败 | 平台判定 |
|----------|-----------|--------|--------|-----------------|
| PC | [N] | [N] | [N] | PASS / FAIL |
| Console | [N] | [N] | [N] | PASS / FAIL |
| Mobile | [N] | [N] | [N] | PASS / FAIL |

**平台备注**: [任何未在通过/失败中体现的平台特定观察]

任何有一个或多个 FAIL 检查的平台都会对整体 FAIL 判定产生影响。

---

### 判定：[PASS | PASS WITH WARNINGS | NOT ASSESSED | FAIL]

[判定规则 — 第一条匹配的规则生效：]

**FAIL** 如果满足以下任一条件：
- 自动化测试套件已运行并报告了一个或多个测试失败
- 自动化套件未完成：超时、编译、解析或构建错误，或运行后没有结果文件（阶段 2 列出了各引擎的具体形式）
- 构建检查（WAIVED 路径）失败：非零退出、超时，或 Godot 出现 `SCRIPT ERROR` 或无主场景行
- 任何批次 1（核心稳定性）检查返回 FAIL
- 任何批次 2（主要冲刺机制或回归检查）返回 FAIL

**NOT ASSESSED** 如果满足以下任一条件：
- 自动化套件**未确认 NOT RUN** — 没有人报告结果
- 运行器无法运行（gdUnit4 103 或 104，未安装 gdUnit4 或 Unity Test Framework），或它运行了但执行了零个测试（`No test cases found`、`testcasecount="0"`、`No automation tests matched`）
- Unity Play Mode 测试存在且为 `PlayMode: NOT RUN`，未确认 — Edit Mode 结果不覆盖它们
- 批次 1 或批次 2 检查无法执行（没有构建、引擎未配置、平台不可用），而非执行后失败 — 包括批次 1 回答本次会话未启动构建
- **任何故事的覆盖率行为 `UNKNOWN`**（阶段 3：故事文件缺失或不可读）。没人能读到的故事并不等于没有缺口的故事 — 如果没有这一行，当*每一*行都是 UNKNOWN 且套件通过时，会匹配 **PASS**，因为 PASS 只要求"没有 MISSING 条目"
- **批次 3 被提供但被跳过**（"性能本次会话未检查"）。它不是 FAIL，不是执行失败，也不是"PASS 或 N/A"，因此如果没有这一行，它不匹配任何规则，并会在 PASS 旁边显示为 `[-]`

**PASS WITH WARNINGS** 如果满足以下全部条件：
- 自动化测试为 PASS 或 PASS WITH WARNINGS，在 `qa.level: minimal` 时为 WAIVED，或为 NOT RUN **且该人员已确认其本地 IDE 或 CI 中的结果**
- 所有批次 1 和批次 2 冒烟检查均为 PASS
- 至少有一个警告：Logic/Integration 故事存在 MISSING 测试证据、通过的套件上有运行器警告（gdUnit4 101 — 孤立节点泄漏），或该人员已确认的 NOT RUN 套件

**PASS** 如果满足以下全部条件：
- 自动化测试为 PASS，或为 WAIVED（`qa.level: minimal` 且不存在游戏测试 — 当设置了 `commands.smoke` 或 `commands.build` 时，构建检查以及下方的启动和关键路径批次将承担判定）
- 所有批次中的所有冒烟检查均为 PASS 或 N/A
- 没有 MISSING 测试证据条目

[在 `quick` 运行中，任何判定都带有标签：`PASS (quick — coverage and Batch 3 not checked)`。快速运行可以通过；但它永远不会被读作完整运行。]
````

**`NOT ASSESSED` — 无人能检查的构建。** 排序：它**高于 PASS 和 PASS WITH WARNINGS**，且**低于 FAIL**。从未运行的套件并未证明构建是健康的；运行了且失败的套件是更具可操作性的发现，绝不能降级到未运行的套件之后。

下面的规则 — **绝不将 NOT RUN 视为自动 FAIL** — 仍然成立：NOT ASSESSED 不是 FAIL，且其排序低于 FAIL。但未运行的套件在等待可能永远不会到来的确认时，绝不会解析为*通过*判定。已确认的 NOT RUN（该人员报告其自己 IDE 或 CI 中的结果）仍落在 PASS WITH WARNINGS，因为确实有人查看过。

---
