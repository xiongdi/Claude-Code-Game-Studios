# /architecture-review — 阶段 3 与 3b：可追溯性矩阵与故事关联

> 属于 `/architecture-review` 的一部分。`SKILL.md` 说明了何时阅读本文件；它所解析的设置以及其后续标题下的规则在此同样适用。

## 阶段 3：构建可追溯性矩阵

**本文件内容：**

- 步骤 3b-1 — 加载故事
- 步骤 3b-2 — 加载测试文件
- 步骤 3b-3 — 构建扩展 RTM

对于阶段 2 中提取的每一条技术需求，在 ADR 中搜索：

1. 使用**阶段 1b 中已加载的 ADR**——不要重新读取它们。从已在上下文中的内容里提取每个 ADR 的“GDD Requirements Addressed”部分。
   （如果阶段 1b 以未加载全部 ADR 的模式运行，`Grep pattern="## GDD
   Requirements Addressed" glob="docs/architecture/adr-*.md" output_mode="content"
   -A 15` 可在不完整重读的情况下补齐缺口。）
2. 检查它是否明确引用了该需求或其 GDD
3. 检查该 ADR 的决策文本是否隐含覆盖了该需求
4. 标记覆盖状态：

| 状态 | 含义 |
|--------|---------|
| ✅ **已覆盖** | 一个 **Accepted** 的 ADR 明确处理了该需求 |
| 🟡 **已覆盖（Proposed）** | 有 ADR 处理了它，但该 ADR 仍为 `Proposed` |
| ⚠️ **部分覆盖** | 有 ADR 部分覆盖了它，或覆盖情况不明确 |
| ❌ **缺口** | 没有 ADR 处理该需求 |
| ❓ **未评估** | 该 ADR 无法读取，或没有 `## Status` 部分 |

> **在标记覆盖之前，先阅读每个 ADR 的 `## Status`——未被接受的决策不算覆盖。** 如果 `✅` 仅表示*有 ADR 处理了它*而不带状态限定，那么完全由 `Proposed` ADR 覆盖的需求就会被算作已覆盖，而本次评审就可能对一个无人接受的架构返回 **PASS: All requirements covered**。下游有四个技能（`create-control-manifest`、`create-epics`、`create-stories`、`gate-check`）要求 `Accepted`，因此基于此的 PASS 会把工作推进下去，而它们每一个都会拒绝。
>
> `🟡` **不是**通过状态：它会把结论上限压到 **CONCERNS**，并指明出路——`/architecture-decision accept ADR-NNNN`。这条路径是唯一能把 ADR 变为 `Accepted` 的方式；没有它，把 `Proposed` 评为已覆盖就会是唯一选项，这正是绝不能如此评级的原因。

构建完整矩阵：

```
## Traceability Matrix

| Requirement ID | GDD | System | Requirement | ADR Coverage | Status |
|---------------|-----|--------|-------------|--------------|--------|
| TR-combat-001 | combat.md | Combat | Hitbox detection < 1 frame | ADR-0003 | ✅ |
| TR-combat-002 | combat.md | Combat | Combo window timing | — | ❌ GAP |
| TR-inventory-001 | inventory.md | Inventory | Persistent item storage | ADR-0005 | ✅ |
```

统计总数：X 已覆盖，Y 部分覆盖，Z 缺口。

---

## 阶段 3b：故事与测试关联（仅 RTM 模式）

*除非参数为 `rtm`，或为 `full` 且存在故事，否则跳过此阶段。*

此阶段扩展阶段 3 的矩阵，加入实现每条需求的故事以及验证它的测试——从而生成完整的
需求可追溯性矩阵（RTM）。

### 步骤 3b-1 — 加载故事

Glob `production/epics/**/*.md`（排除 EPIC.md 索引文件）以确定分母。然后通过**定向的章节 grep，而不是完整读取每个故事**来收集字段——与 `/test-evidence-review` 用于这一相同提取的两次 grep 形式相同：

```
Grep pattern="## Test Evidence" glob="production/epics/**/story-*.md" output_mode="content" -A 8
Grep pattern="TR-" glob="production/epics/**/story-*.md" output_mode="content"
```

- **TR-ID** — 来自第二次 grep。
- **测试文件路径** — 位于 `## Test Evidence` 下，由第一次 grep 的 `-A 8` 捕获。
- **状态** — 来自故事头部；如果尚未捕获，添加 `Grep pattern="^> \*\*Status\*\*"`。
- **故事路径与标题** — 来自文件名和路径；完全无需读取。

仅当故事缺少 Test Evidence 部分或该部分不明确时，才完整读取该故事。

### 步骤 3b-2 — 加载测试文件

Glob 引擎的测试根目录（`.claude/docs/directory-structure.md`）：Godot
`tests/unit/**/*_test.*` 和 `tests/integration/**/*_test.*`；Unity
`Assets/Tests/**/*Tests.cs`；Unreal `Source/*/Private/Tests/**/*.cpp`。如果未配置引擎，应说明无法构建测试索引，而不是把空 glob 读作“没有测试”。构建索引：系统 → [测试文件路径]。

对于步骤 3b-1 中的每个测试文件路径，通过 Glob 确认该文件是否实际存在。如果所述路径不存在，标记为 MISSING。

### 步骤 3b-3 — 构建扩展 RTM

对于阶段 3 矩阵中的每个 TR-ID，添加：
- **Story**：引用此 TR-ID 的故事文件路径（可能有多个）
- **Test File**：故事 Test Evidence 部分中所述的测试文件路径
- **Test Status**：COVERED（测试文件存在）/ MISSING（已说明路径但未找到）/ NONE（未说明测试路径，故事类型可能为 Visual/Feel/UI）/ NO STORY（需求尚无故事——预生产缺口）

扩展矩阵格式：

```
## Requirements Traceability Matrix (RTM)

| TR-ID | GDD | Requirement | ADR | Story | Test File | Test Status |
|-------|-----|-------------|-----|-------|-----------|-------------|
| TR-combat-001 | combat.md | Hitbox < 1 frame | ADR-0003 | story-001-hitbox.md | tests/unit/combat/hitbox_test.gd | COVERED |
| TR-combat-002 | combat.md | Combo window | — | story-002-combo.md | — | NONE (Visual/Feel) |
| TR-inventory-001 | inventory.md | Persistent storage | ADR-0005 | — | — | NO STORY |
```

RTM 覆盖摘要：
- COVERED：[N] — 具有 ADR + 故事 + 通过测试的需求
- MISSING test：[N] — 故事存在但未找到测试文件
- NO STORY：[N] — 具有 ADR 但尚无故事的需求
- NO ADR：[N] — 没有架构覆盖的需求（来自阶段 3 的缺口）
- 完整链条完成（COVERED）：[N/total]（[%]）

---
