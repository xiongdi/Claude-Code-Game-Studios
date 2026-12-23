# /create-epics — 交接契约

## 在流水线中的角色
将已批准的 GDD 和架构文档转换为每个架构模块一个 EPIC.md 文件，定义范围、ADR 治理、引擎风险和需求可追溯性——位于架构评审与故事拆分之间。

## 所需输入

### 必须存在的文件
| 文件 | 必需字段 / 章节 | 只读？ |
|------|---------------------------|-----------|
| `design/gdd/systems-index.md` | 系统列表、层级分配、优先级顺序 | 是 |
| `design/gdd/[system].md` | `## Summary`、`## Acceptance Criteria`、`## Overview`（全部 8 个必需章节） | 是 |
| `docs/architecture/architecture.md` | 模块归属、API 边界 | 是 |
| `docs/architecture/adr-NNNN-[slug].md`（所有适用的 ADR） | `Status:`、`GDD Requirements Addressed`、`Decision`、`Engine Compatibility` | 是 |
| `docs/architecture/control-manifest.md` | 头部中的 `Manifest Version:` 日期 | 是 |
| `docs/architecture/tr-registry.yaml` | 带有 `id`、`system`、需求文本的 TR-ID | 是 |
| `docs/engine-reference/[engine]/VERSION.md` | 引擎名称、版本、风险等级 | 是 |

> **层级。** 上表中的行和下方的先决条件属于 `full` 输入。
> SKILL.md 会按 `workflow` 放宽这些要求：在 `standard` 下，GDD 需要 5 个必需
> 章节（+ 条件性的 Formulas），只期望并追溯关键的（Foundation 层）ADR，
> 控制清单若存在则读取，但并非必需。
> 在 `minimal` 下，该技能是可选的且不在主路径上（`/create-stories`
> 会自行合成 epic），并且它会首先说明这一点；若运行，它会跳过 GDD 和
> 架构读取，只读取 `design/game-brief.md`（若该文件缺失则停止），从简报的
> Build order 而非 `systems-index.md` 获取顺序，并且不需要任何 GDD、ADR、
> 架构文档、TR 注册表或控制清单。简短简报会生成一个 epic，其 slug 取自
> 简报的工作标题，即 `/create-stories` 在未输入任何内容时使用的 slug；
> 若用户要求对工作进行分组，则每组 MVP 功能生成一个 epic。

### 先决条件
- 已运行 `/create-control-manifest` 且 `docs/architecture/control-manifest.md` 存在
- `/architecture-review` 已通过（至少 Foundation 和 Core ADR 为 Accepted）
- 所有范围内的 GDD 在 `systems-index.md` 中的状态为 `Approved` 或 `Designed`
- 目标层的 GDD 已稳定——在 Core 接近完成之前，不要为 Feature 层运行

## 产生的输出

### 写入的文件
| 文件 | 保证包含的字段 / 章节 | 备注 |
|------|------------------------------|-------|
| `production/epics/[epic-slug]/EPIC.md` | `Layer`、`GDD` 路径、`Architecture Module`、`Status: Ready`、`## Governing ADRs` 表格、带 TR-ID 和 ADR 覆盖情况的 `## GDD Requirements` 表格、`## Definition of Done`、`## Overview` | 每个已批准的 epic 创建一个 |
| `production/epics/index.md` | `Epic`、`Layer`、`System`、`GDD`、`Stories`、`Status` 列 | 创建，或为每个新 epic 添加一行；已存在的 epic 行会就地更新并保留其 `Stories` 值 |

### 输出保证
- 每个 EPIC.md 都包含一个 `## Governing ADRs` 表格，至少有一行（若没有适用的 ADR，则包含一条有记录的说明）
- 每个 EPIC.md 都包含一个 `## GDD Requirements` 表格，其中每行都有一个 `TR-ID` 和一个 `ADR Coverage` 单元格：`ADR-NNNN ✅`（一个 Accepted ADR）、`❌ No ADR`，或当唯一涉及该需求的 ADR 尚未 Accepted 时为 `❌ No ADR (ADR-NNNN Proposed)`，以便 `/create-stories` 仍能看到该 ADR 并阻止其故事
- EPIC.md 头部中的 `GDD:` 字段是指向源 GDD 的有效相对路径
- `Layer:` 字段为以下之一：Foundation、Core、Feature、Presentation
- `Status:` 字段设置为 `Ready`
- 新 epic 的 `Stories:` 字段为 `Not yet created — run /create-stories [epic-slug]`；已存在的 EPIC.md 会就地更新（在询问更新或跳过后）并保留其 `Stories:` 行和 `## Stories` 表格
- 未追溯的需求（没有 Accepted ADR 的 TR-ID）在 GDD Requirements 表格中标记为 `❌ No ADR`，并列在 Untraced Requirements 下；在 `full` 下每个都会触发 ⚠️ 警告，在 `standard` 下仅 Foundation 层的会触发
- `production/epics/index.md` 为本次运行中写入的每个 epic 都有一条记录
- 无法判断 epic 的 PR-EPIC 评审（没有里程碑时间线或团队容量）会报告为 `PR-EPIC: NOT ASSESSED — [input]`，且绝不会被解读为 REALISTIC

## 不可变性规则
- 读取但不修改：`design/gdd/systems-index.md`、所有 GDD 文件、`docs/architecture/architecture.md`、`docs/architecture/adr-NNNN-[slug].md` 模式下的所有 ADR 文件、`docs/architecture/control-manifest.md`、`docs/architecture/tr-registry.yaml`、`docs/engine-reference/[engine]/VERSION.md`
- 修改：`production/epics/[epic-slug]/EPIC.md`（创建，或就地更新并保留其 Stories 表格）、`production/epics/index.md`（创建或更新）

## 硬性约束（绝不违反）
- 绝不创建故事文件——该技能止步于 epic 层级
- 绝不编造并非源自 GDD、ADR 或架构文档的内容
- 绝不在写入前跳过每个 epic 的批准提示
- 绝不在未先向用户展示 epic 定义的情况下写入 EPIC.md
- 绝不覆盖已存在的 EPIC.md 或重置其 `## Stories` 表格——就地更新它，或跳过它。`write-guard.sh overwrite` 会在每次新写入之前运行，并在文件已存在时阻止写入
- 除非该 ADR 的 `Status:` 为 `Accepted`，否则绝不将 TR-ID 标记为已被某个 ADR 覆盖
- 绝不为依赖层尚未基本完成的层创建 epic

## 下游技能期望
**下一个技能：** /create-stories

它将读取：
- `production/epics/[epic-slug]/EPIC.md`——具体为：`Layer:`、`GDD:` 路径、`Architecture Module:`、完整的 `## Governing ADRs` 表格（ADR ID 和摘要），以及完整的 `## GDD Requirements` 表格（TR-ID 和 ADR 覆盖状态）
- `production/epics/index.md`——在未提供参数时用于枚举可用的 epic

它假设：
- EPIC.md 中的 `GDD:` 路径可解析为可读文件
- `## Governing ADRs` 中列出的每个 ADR 都作为文件存在且状态为 `Accepted`
- `## GDD Requirements` 中的 TR-ID 与 `docs/architecture/tr-registry.yaml` 中的条目匹配
- 目录名中使用的 epic slug 与 `index.md` 中引用的 slug 匹配
- `Status: Ready` 本身并不意味着不存在故事——就地更新的 EPIC.md 会保留其故事；请读取其 `Stories:` 行

## 已知脆弱点
- 如果 EPIC.md 模板结构发生变化（章节名称、头部字段名称、表格列顺序），`/create-stories` 将静默地无法解析治理数据，并可能产生不完整或错误的故事
- 如果在 EPIC.md 文件写入后 `tr-registry.yaml` 被重新生成并重新编号 ID，现有 EPIC.md 文件中的 TR-ID 将变得过时并误导 `/create-stories`
- 如果某个 ADR 在 epic 写入后被追溯性地从 `Accepted` 改为 `Proposed`，EPIC.md 仍会将其显示为适用。`/create-stories` 会用 `adr-status.sh` 读取每个具名 ADR 的当前状态并阻止故事，但 epic 的覆盖列会保持过时，直到 `/create-epics` 就地更新该 epic
- 如果 epic 创建后 `systems-index.md` 的层级分配发生变化，现有 EPIC.md 文件中的 `Layer:` 字段将不正确，`/create-stories` 将使用错误的层级上下文
- `production/epics/index.md` 的行按 slug 与 epic 匹配——slug 发生变化的 epic 会得到一个新行，而旧行会残留下来
