# 技能测试规范：/[skill-name]

## 技能摘要

[一段话，描述该技能的作用、接收的输入以及产生的输出。]

---

## 静态断言（结构性）

由 `/skill-test spec` 对照 SKILL.md 检查——无需 fixture。

- [ ] Frontmatter 包含所有必需字段（`name`、`description`、`argument-hint`、`user-invocable`、`allowed-tools`）
- [ ] 找到 2 个及以上阶段标题
- [ ] 包含该技能的判定关键词——即 `/skill-test static` 检查 3 所接受的任意关键词（门禁或评审判定、go/no-go 判定，或严重程度等级），并且当任何内容依赖该判定时还需包含 `NOT ASSESSED`；当技能输出的是产物而非判断时则无需包含
- [ ] 如果 `allowed-tools` 包含 Write/Edit：存在 `"May I write"` 措辞
- [ ] 末尾存在下一步交接章节

---

## 总监门禁检查

[描述该技能会触发哪些总监门禁（如有），以及在何种评审模式条件下触发。]

- **Full 模式**：[触发的门禁——例如 CD-PHASE-GATE、TD-PHASE-GATE、PR-PHASE-GATE、AD-PHASE-GATE]
- **Lean 模式**：[仅阶段门禁——对于 `/gate-check`，由面板 `modes.workflow` 设定（`minimal` 时仅 PR，`standard` 时 TD + PR，`full` 时全部四个）；其他技能跳过其非阶段门禁，每项均注明 `[GATE-ID] skipped — Lean mode`]
- **Solo 模式**：[无门禁——技能在没有总监评审的情况下运行；每项跳过均注明，例如 `[GATE-ID] skipped — Solo mode`]
- **N/A**：[如果该技能从不触发门禁，请说明原因]

---

## Fixture 默认值

除非其自身的 Fixture 另有说明，每个用例的 `project.yaml` 都设置
`modes.rigor: minimal` 和
`modes.automation: collaborative`，且没有 `project.local.yaml`。规则：`studio-tests/CLAUDE.md` §
Fixture 默认值。

---

## 测试用例

### 用例 1：正常路径——[简短名称]

**Fixture**（假定的项目状态）：
- [文件/条件 1]
- [文件/条件 2]

**预期行为**：
1. [步骤 1]
2. [步骤 2]
3. [步骤 3]

**断言**：
- [ ] [断言 1]
- [ ] [断言 2]
- [ ] [断言 3]

**用例判定**：PASS / FAIL / PARTIAL / NOT ASSESSED

---

### 用例 2：失败 / 受阻——[简短名称]

**Fixture**：
- [缺失或无效的条件]

**预期行为**：
1. [技能检测到问题]
2. [技能报告 FAIL/BLOCKED]
3. [技能不继续执行]

**断言**：
- [ ] 技能在生成产物之前停止，并报告 BLOCKED 或 NOT ASSESSED，同时指明缺失的输入
- [ ] 显示正确的错误/受阻消息
- [ ] 未经用户批准不写入任何文件

**用例判定**：PASS / FAIL / PARTIAL / NOT ASSESSED

---

### 用例 3：模式变体——[简短名称]

**Fixture**：
- [标准项目状态]
- [设置了特定的模式或标志]

**预期行为**：
1. [由于模式的原因，行为与正常路径不同]

**断言**：
- [ ] [特定于模式的断言]
- [ ] [输出与用例 1 正确不同]

**用例判定**：PASS / FAIL / PARTIAL / NOT ASSESSED

---

### 用例 4：边界情况——[简短名称]

**Fixture**：
- [异常或边界条件]

**预期行为**：
1. [技能妥善处理]

**断言**：
- [ ] [边界情况得到处理，无崩溃或静默失败]
- [ ] [正确的输出或消息]

**用例判定**：PASS / FAIL / PARTIAL / NOT ASSESSED

---

### 用例 5：总监门禁——[简短名称]

**Fixture**：
- [触发门禁检查的项目状态]
- 评审模式：[full | lean | solo]

**预期行为**：
1. [门禁根据模式触发 / 不触发]
2. [正确生成或跳过总监代理]

**断言**：
- [ ] 在 full 模式下：[特定门禁生成]
- [ ] 在 lean 模式下：[仅阶段门禁，宽度由 `modes.workflow` 设定——或每个门禁均跳过并注明 `[GATE-ID] skipped — Lean mode`]
- [ ] 在 solo 模式下：不生成任何总监门禁，且输出中指明每项跳过
- [ ] 技能不会在 CONCERNS、FAIL 或 NOT ASSESSED 判定之后自动推进

**用例判定**：PASS / FAIL / PARTIAL / NOT ASSESSED

---

### 用例 6：无法评估——[简短名称]

**Fixture**：
- [技能所需的某个输入缺失、不可读、为空或仅为占位符——或某项必须运行的检查无法运行]

**预期行为**：
1. [技能检测到其部分范围无法评估]
2. [技能报告 NOT ASSESSED，并指明无法评估的内容及原因]
3. [技能不会将未知情况判定为通过]

**断言**：
- [ ] 判定为 NOT ASSESSED——绝不是通过值——并指明缺失或不可读的输入
- [ ] 与之同时发现的失败仍取失败判定（NOT ASSESSED 的等级高于通过值，低于失败值）
- [ ] 无法运行的检查在输出中被指明，而非被静默省略

**用例判定**：PASS / FAIL / PARTIAL / NOT ASSESSED

---

## 协议合规性

- [ ] 在任何文件写入之前使用 `"May I write"`（或为只读并跳过此项）
- [ ] 在请求批准之前向用户呈现发现/草稿
- [ ] 以推荐的下一步或后续操作结尾
- [ ] 未经用户批准不自动创建文件

---

## 覆盖说明

[任何覆盖缺口、未测试的已知边界情况，或需要实际运行技能才能验证的条件。]
