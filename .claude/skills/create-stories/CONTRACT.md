# /create-stories — 交接契约

## 在流水线中的角色
通过将 GDD 验收标准贯穿 ADR 决策与清单规则进行追溯，将单个史诗拆解为可实现的 story 文件——位于 `/create-epics` 与 `/story-readiness` + `/dev-story` 之间。

## 所需输入

### 必须存在的文件
| 文件 | 必需字段 / 章节 | 只读？ |
|------|---------------------------|-----------|
| `production/epics/[epic-slug]/EPIC.md` | `Layer:`、`GDD:` 路径、`Architecture Module:`、`## Governing ADRs` 表格、带 TR-ID 的 `## GDD Requirements` 表格 | 是 |
| `design/gdd/[filename].md` | 系统所在层级要求的章节（`full` 层级要求全部 8 个；`standard` 层级要求 5 个必需章节 + 条件性 Formulas），尤其是 `## Acceptance Criteria`、`## Formulas`、`## Edge Cases` | 是 |
| `docs/architecture/adr-NNNN-[slug].md`（所有管辖 ADR） | `## Status`、`## Summary`、`## Decision`（含 `### Implementation Guidelines`）、`## Engine Compatibility`、`## Last Verified` / `## Date`、`**Depends On**` 行（通过 `adr-status.sh` 读取） | 是 |
| `docs/architecture/control-manifest.md` | 层级规则（必需模式、禁止模式、护栏）、头部中的 `Manifest Version:` 日期 | 是 |
| `docs/architecture/tr-registry.yaml` | 该史诗所属系统的所有 TR-ID，具有稳定的 `id` 值 | 是 |

> **层级。** 上表各行为 `standard`/`full` 输入。在 `workflow: minimal` 下，唯一的输入是 `design/game-brief.md`：该技能自行根据 brief 写出 `production/epics/<slug>/EPIC.md`（或使用已存在于该处的文件，绝不重写它），无需运行 `/create-epics`，也不读取任何 GDD、ADR、控制清单或 TR 注册表。每个 story 追溯至 `Brief MVP feature N` 而非 TR-ID，其 ADR 行写作 `N/A (minimal — no ADRs)`（见 SKILL.md 中 Phase 2 的 `minimal` 分支以及 Phase 7 的 `minimal` 字段映射）。

### 前置条件
- 已运行 `/create-epics`，且目标 `EPIC.md` 的 `Status: Ready`
- EPIC.md 包含已填充的 `## GDD Requirements` 表格（非空）
- EPIC.md 中列出的所有管辖 ADR 均以文件形式存在
- Foundation 史诗的 story 先于 Core 史诗创建；Core 先于 Feature；Feature 先于 Presentation

## 产生的输出

### 写入的文件
| 文件 | 保证包含的字段 / 章节 | 备注 |
|------|------------------------------|-------|
| `production/epics/[epic-slug]/story-NNN-[slug].md` | `Epic:`、`Status:`、`Layer:`、`Type:`、`Manifest Version:`、`## Context`（GDD 路径 + `TR-[system]-NNN` + ADR 引用 + ADR Decision Summary + Engine/Risk + Engine Notes + Control Manifest Rules）、`## Acceptance Criteria`、`## Implementation Notes`、`## Out of Scope`、`## Files`、`## Test Evidence`、`## Dependencies` | 每个 story 创建一个 |
| `production/epics/[epic-slug]/EPIC.md` | `## Stories` 表格，替换 "Not yet created" 占位符 | 原地更新；再次访问时仅为新 story 追加行。在 `minimal` 下，若尚不存在，该技能根据 brief 创建它，写入后询问会指明该文件 |
| `production/epics/index.md` | 该史诗的 `Stories` 列设为 `[N] stories` | 仅当索引存在时；否则本次运行会打印 `Epics index not updated: production/epics/index.md absent` |

### 输出保证
- 每个 story 文件的 `## Context` 章节都包含一个 `TR-[system]-NNN` 引用（若注册表中无匹配，则为 `TR-[system]-???` 并附带警告）——在 `minimal` 下则为 `Brief MVP feature N`
- 每个 story 文件都包含一行 `ADR Governing Implementation:`，引用至少一个 ADR，或包含一行显式的 `ADR: N/A — [reason]`
- 每个 story 文件都有 `Status:` 字段——为 `Ready` 或 `Blocked`（若管辖 ADR 为 `Proposed`、`Deprecated` 或 `Superseded`，或其依赖的某个 ADR 不是 `Accepted`）
- 每个 story 文件都有 `Type:` 字段——取值为：Logic、Integration、Visual/Feel、UI、Config/Data 之一
- 每个 story 文件都有 `Manifest Version:` 字段，与写入时 `docs/architecture/control-manifest.md` 头部中的日期一致——在 `minimal` 下为 `N/A (minimal — no control manifest)`
- 每个 story 文件都有 `## Test Evidence` 章节，说明其类型对应的预期证据位置
- 每个 story 文件都有 `## Acceptance Criteria` 章节，包含至少一个从 GDD 复制的复选框条目——在 `minimal` 下，则源自 `design/game-brief.md`（其 Goal & fail state 以及该 story 实现的 Features 条目）
- 每个 story 文件都有 `## Dependencies` 章节，按路径列出它所依赖的每个 story（可以写 "None"，但绝不省略）
- 每个 story 文件都有 `## Files` 章节，列出计划创建或修改的代码与测试文件；`/dev-story` 会用其实际修改的文件替换该列表，`/story-done` 会据此检查范围
- EPIC.md 的 `## Stories` 表格会为每个 story 更新一行，包含 `#`、`Story` 标题、`Type`、`Status` 和 `ADR`
- 管辖 ADR 为 `Proposed` 的 story 具有 `Status: Blocked` 及一条备注：`BLOCKED: ADR-NNNN is Proposed — accept it with /architecture-decision accept ADR-NNNN once decided`；`Deprecated` 或 `Superseded` 的 ADR 以同样方式阻塞，并指明其后继者
- 每个 story 文件都有 `Engine` 和 `Risk` 字段。`Risk` 取自 `docs/engine-reference/<engine>/VERSION.md`；当该文件缺失或未指定级别时，`Risk` 为 **`NOT ASSESSED (no VERSION.md risk rating)`**——绝不猜测级别
- **`NOT ASSESSED` 是 `Risk` 字段的一个可输出值**，下游读取方必须处理它。`/dev-story` 在决定是否将工作交给引擎专家时将其视为 HIGH：未知风险并非低风险

## 不可变性规则
- 读取但不修改：该史诗的 GDD、所有 ADR 文件、`docs/architecture/tr-registry.yaml`、`docs/architecture/control-manifest.md`
- 修改：`production/epics/[epic-slug]/story-NNN-[slug].md`（创建）、`production/epics/[epic-slug]/EPIC.md`（仅更新 Stories 章节；在 `minimal` 下若尚不存在则创建）、`production/epics/index.md`（该史诗所在行，当索引存在时）——全部在一次指明这些文件的写入询问之后进行

## 硬性约束（绝不违反）
- 绝不开始实现——该技能止步于 story 文件层面
- 绝不编造验收标准——所有标准必须来自 GDD（在 `minimal` 下来自 `design/game-brief.md`）
- 绝不编造实现说明——所有指导必须来自所引用的 ADR
- 绝不在先呈现完整 story 列表以供批准之前写入 story 文件
- 若管辖 ADR 的 `Status` 为 `Proposed`、`Deprecated` 或 `Superseded`，绝不将 story 标记为 `Status: Ready`
- 绝不省略 `Manifest Version:` 字段——下游就绪检查依赖它
- 绝不复用史诗目录中已存在的 story 编号（NNN）

## 下游技能期望
**下一个技能：** /story-readiness（然后是 /dev-story）

它将读取：
- 每个 `story-NNN-[slug].md` 文件——具体为：`Status:`、`Type:`、`Manifest Version:`（头部）、`TR-[system]-NNN`（位于 `## Context` 中）、`ADR Governing Implementation:` 行、`## Acceptance Criteria` 章节、`## Test Evidence` 章节、`## Dependencies` 章节
- `docs/architecture/control-manifest.md`——将其 `Manifest Version:` 与 story 中嵌入的版本进行比较
- 所引用的 ADR 文件——验证其 `Status:` 字段仍为 `Accepted`

它假定：
- story 头部中的 `Manifest Version:` 是一个日期字符串，可与清单当前的 `Manifest Version:` 日期进行比较
- `TR-[system]-NNN` ID 可在 `docs/architecture/tr-registry.yaml` 中解析
- `ADR Governing Implementation:` 中按名称引用的 ADR 在 `docs/architecture/` 中作为文件存在（模式：`adr-NNNN-[slug].md`）
- `Status: Ready` 表示该 story 是可供分配的候选（不是 Draft，也不是进行中）
- `## Acceptance Criteria` 包含可直接测试的复选框条目
- `## Test Evidence` 指定了将存储证据的确切文件路径或证据文档路径

## 已知脆弱点
- 如果 story 文件格式（头部字段名、章节名、复选框语法）发生变化，`/story-readiness` 会静默跳过它无法解析的字段的检查——本应失败的 story 可能通过就绪检查
- 如果在 story 写入后 `control-manifest.md` 以新的 `Manifest Version:` 日期重新生成，所有现有 story 都会显示过期的清单版本，从而无法通过就绪检查中的清单检查——该史诗中的每个 story 都需要更新其 `Manifest Version:`
- 如果某个管辖 ADR 在 story 写入后被重新编号或其文件被重命名，story 文件中的 `ADR Governing Implementation:` 引用将指向不存在的文件，`/story-readiness` 会阻塞这些 story
- 如果 `tr-registry.yaml` 弃用或取代了已嵌入 story 文件的某个 TR-ID，`/story-readiness` 会将这些 story 标记为 NEEDS WORK
- EPIC.md 的 Stories 表格更新采用追加方式：再次访问时仅为新 story 追加行，因此手工编辑过的表格若丢失了 story 编号，可能会产生重复行
