# /dev-story — 交接契约

## 在流水线中的角色
通过为单个故事加载完整上下文（故事文件、TR 注册表、ADR、控制清单、引擎偏好），路由到正确的程序员代理，实现源代码和测试，并让故事准备好进入 `/story-done`（在 `standard`/`full` 层级下先经过 `/code-review`），从而衔接规划与代码。

## 所需输入

### 必须存在的文件
| 文件 | 必需字段 / 章节 | 只读？ |
|------|---------------------------|-----------|
| `production/epics/**/*.md`（故事文件） | `Status: Ready`、`TR-ID`、`Governing ADR`、`Manifest Version`、`## Acceptance Criteria`、`## Test Evidence`、`## Dependencies`、`## Out of Scope` | **部分可变。** 本技能在任何代理运行之前（阶段 3）将 `Status:` 设为 `In Progress` 并更新 `Last Updated:`，并在结束时用已更改的文件替换 `## Files`——在 `minimal` 层级下，由于 `sprint-status.yaml` 不存在，故事文件是唯一的进度记录。在 ADR 版本不匹配且回答为“Re-read the changed ADR”时，它将 `ADR Version` 设为 ADR 的当前版本，并刷新 `**ADR Decision Summary**` 和 `## Implementation Notes`；在清单不匹配且回答为“Update”或“Use the old rules”时，它设置 `Manifest Version:`（对于后者还会添加 `Manifest-Note:`）。故事文件中的其他所有内容对本技能均为只读 |
| `docs/architecture/tr-registry.yaml` | 与故事的 TR-ID 匹配且包含当前 `requirement` 文本的条目 | 是 |
| `docs/architecture/adr-NNNN-[slug].md`（被引用的 ADR） | `## Status`、`## Last Verified`（否则 `## Date`）——来自 `adr-status.sh`；`## Decision`（及其 `### Implementation Guidelines`）、`## Engine Compatibility`、`## ADR Dependencies`——仅在版本不匹配且回答为“Re-read the changed ADR”时读取 | 是——ADR 永远不会被编辑；不匹配时更新的是故事的标记，而不是 ADR |
| `docs/architecture/control-manifest.md` | `Manifest Version:` 头部、层级规则（必需模式、禁止模式、性能护栏） | 是 |
| `project.yaml` | `engine.name`、`engine.version`、`naming.*`、`performance.*`——这些字段各自的主要来源 | 是 |
| `.claude/docs/technical-preferences.md` | 上述任何字段在 `project.yaml` 中缺失或为空时的旧版回退；禁止模式和允许库的**唯一**来源（有意从未迁移），外加 `Engine Specialists` 章节 | 是——仅在字段于 `project.yaml` 中缺失时必需，且对于禁止模式始终必需 |
| `docs/engine-reference/[engine]/VERSION.md` | 引擎版本、LLM 知识截止日期、截止后风险等级 | 是 |
| `production/session-state/active.md` | （在未给出参数时读取以查找活动故事；若不存在则创建） | 否 |

> **层级。** SKILL.md 阶段 2 根据 `workflow` 决定：TR 注册表在
> `full` 层级为必需，在 `standard` 层级为可选，在 `minimal` 层级不作预期；缺失的控制
> 清单在 `full`/`standard` 层级发出警告，在 `minimal` 层级不作预期；当故事引用的 ADR 缺失、处于 `Proposed`、`Deprecated`
> 或 `Superseded` 状态时，ADR 会构成阻塞。

### 前置条件
- 目标故事必须具有 `Status: Ready`（在 `standard`/`full` 层级由 `/story-readiness` 验证；在 `minimal` 层级，`/create-stories` 将故事写为 `Ready`，且 `/story-readiness` 不在路径上）
- 故事中引用的 ADR 必须具有 `Status: Accepted`——若为 `Status: Proposed`，则不要实现；将其作为阻塞项呈现，并引导用户执行 `/architecture-decision accept [ADR-id]`；`Deprecated` 或 `Superseded` 同样构成阻塞，并指明后继者。ADR 字段为 `N/A` 的故事不引用任何 ADR，在所有层级均如此
- 故事文件中列出的所有 `## Dependencies` 故事必须已经具有 `Status: Complete`（或 `Status: Done`）
- 必须已配置引擎——`project.yaml` 中的 `engine.name`，或作为旧版回退的 `.claude/docs/technical-preferences.md` 中不为 `[TO BE CONFIGURED]` 的 `**Engine**:` 值
- 在 `full` 层级，`docs/architecture/tr-registry.yaml` 必须包含故事的 TR-ID（在 `standard` 层级为可选，在 `minimal` 层级不作预期）
- `docs/architecture/control-manifest.md` 在存在时提供层级规则；缺失时会发出警告，但绝不会停止本技能

## 产生的输出

### 写入的文件
| 文件 | 保证的字段 / 章节 | 备注 |
|------|------------------------------|-------|
| `<code root>/[system]/[file].[ext]` | 带文档注释的公共 API；无硬编码的游戏玩法数值；遵循 ADR Implementation Guidelines 和控制清单的必需模式 | 由程序员代理创建或修改；代码根按 `.claude/docs/code-root-resolution.md` 解析 |
| `tests/unit/[system]/[story-slug]_test.[ext]` 或 `tests/integration/[system]/[story-slug]_test.[ext]` | 每个验收标准对应一个测试函数（仅 Logic/Integration 故事）；按引擎命名（`.claude/rules/test-standards.md`）；无随机种子；无外部 I/O | 由程序员代理创建；路径与故事中的 `## Test Evidence` 匹配 |
| 故事文件的 `## Files` 章节 | 程序员代理创建或更改的代码和测试文件，每行一个 | 通过 `md-section.sh replace` 替换（当故事没有该章节时在末尾添加）；在唯一的 In Progress 询问中命名，若该询问被拒绝则跳过。`/story-done` 会对照它检查范围 |
| `production/session-state/active.md` | `<!-- CHECKPOINT -->` 块：当前任务（故事路径）、下一步、阻塞项、进行中的文件、运行结果 | 在每种结果下由 `session-state.sh checkpoint` 写入：该块被替换，绝不追加（若文件不存在则从 `.claude/docs/templates/session-state.md` 创建） |

### 输出保证
- 所有源文件遵循 `project.yaml`（`naming.*`）中的命名约定，对于其中缺失的任何约定回退到 `.claude/docs/technical-preferences.md`
- 测试文件路径与故事 `## Test Evidence` 章节中声明的路径完全一致
- 每个验收标准都映射到一个测试函数（Logic/Integration）、一张 `OBSERVED` 保留截图（Visual/Feel 和 UI 的*外观*部分），或在实现摘要中标记为 `DEFERRED`（仅*手感*部分——时机、重量、响应性）
- 未经先向用户呈现冲突，不会在故事的 `## Out of Scope` 边界之外写入任何文件
- 会话状态记录已更改的文件和下一个推荐的调用（`/story-done`；在 `standard`/`full` 层级先经过 `/code-review`）——在 INCOMPLETE 时，调用 `/dev-story` 恢复；在 BLOCKED 时，记录解除阻塞的操作
- 实现摘要说明**验证**结果——针对所写代码运行了什么（Godot：对已更改脚本运行 `.claude/scripts/godot-parse-check.gd`；Unity：`commands.smoke`；Unreal：编辑器目标构建）及其退出码。当引擎二进制不可用时，结果为 **`NOT VERIFIED — <reason>`**，绝不因为代码读起来正确就推断代码没问题
- 实现摘要说明**运行结果**——`OBSERVED — <what was on screen>` 并在 `production/qa/evidence/[story-slug]/` 下保留截图，或 `NOT VERIFIED — <reason>`，或 `N/A — <reason>`（仅适用于确实没有任何可观察内容的故事）。在默认门控层级下，`NOT VERIFIED` 对 Visual/Feel 和 UI 故事构成阻塞。运行**不会在 `qa.level: minimal` 下被豁免**——测试会被豁免，外观不会。流程：`.claude/docs/run-and-observe.md`
- 在 `qa.level: minimal` 下不写入测试文件，且对于 Logic 或 Integration 故事，摘要会明确说明（`Test evidence: waived at qa.level: minimal`）；UI 和 Visual/Feel 故事没有豁免行，因为其截图仍然适用。被豁免的运行和忘记测试的运行绝不能产生相同的产物
- **`NOT ASSESSED` 是故事 `Risk` 字段可接受的入站值**（当 `VERSION.md` 未分配等级时，`/create-stories` 会输出它）。引擎专家（在 Web 上为 lead-programmer）会检查每个代码故事，因此没有任何 Risk 值可以跳过该检查
- **不假定完成。** 如果程序员代理提前停止或其输出无法解析，故事会被报告为 **INCOMPLETE** 并指明具体损坏之处，且不会输出 `Implementation Complete`

## 不可变性规则
- 读取但不修改：`project.yaml`、`docs/architecture/tr-registry.yaml`、`docs/architecture/adr-NNNN-[slug].md`、`design/gdd/` 中的所有 GDD 文件、`docs/architecture/control-manifest.md`、`.claude/docs/technical-preferences.md`（旧版回退）、`docs/engine-reference/[engine]/VERSION.md`
- 通过程序员代理修改：`<code root>/**`（新建/更新的源文件；代码根按 `.claude/docs/code-root-resolution.md` 解析）以及引擎的测试根（新的测试文件；Godot 上为 `tests/`）
- 自身修改，每次都在指明该文件的询问之后（在 `collaborative` 模式下；其他模式由 `.claude/docs/automation-modes.md` 管辖）：故事文件的 `Status:`、`Last Updated:`、`## Files`、`ADR Version`、`**ADR Decision Summary**`、`## Implementation Notes`、`Manifest Version:` 和 `Manifest-Note:`（见上方故事行）；`production/sprint-status.yaml` 中故事的条目（`status: in-progress`、顶层 `updated`）；依赖故事的 `Status:`（仅该依赖回答）；Config/Data 故事的数据文件；在 Unity 上，当项目没有时，按 `.claude/docs/run-and-observe.md` 逐字写入 `Assets/Scripts/ScreenshotOnArg.cs`
- 无需询问即修改：`production/session-state/active.md`——其 `<!-- CHECKPOINT -->` 块被覆盖，绝不追加
- 仅将故事文件自身的 `Status` 字段设为 `In Progress`（阶段 3，在任何代理运行之前）。关闭正在实现的故事是 `/story-done` 的专属职责；本技能写入的另一个 `Status` 是在该依赖回答下将依赖设为 `Complete`（硬性约束）

## 硬性约束（绝不违反）
- 绝不凭自身判断将故事标记为 `Status: Done` 或 `Status: Complete`——那属于 `/story-done`。唯一的例外是用户声明已完成的依赖（阶段 2 依赖回答“It is done, the status was never updated”）：只有在“May I update [dependency path] Status to Complete?”获得批准后，其 `Status` 才被设为 `Complete`
- 绝不在未加载完整上下文包（故事、来自注册表的 TR-ID、ADR Decision + Implementation Guidelines——按故事中的提炼，或在该不匹配回答后从 ADR 重新读取——控制清单层级规则、引擎偏好）的情况下开始实现
- 绝不实现所引用 ADR 处于 `Status: Proposed`、`Deprecated` 或 `Superseded` 的故事——将其作为阻塞项呈现
- 绝不在 `## Test Evidence` 声明的路径处没有测试文件的情况下，将 Logic 或 Integration 故事写为完成
- 未经用户明确批准，绝不触碰故事 `## Out of Scope` 章节中列出的文件
- 绝不静默偏离 ADR 的 Implementation Guidelines——偏离必须在摘要中标记
- 在任何情况下绝不修改 ADR 文件或 GDD 文件
- 源文件和测试文件由程序员代理编写；本技能不直接编写任何文件，除了在 Unity 上经询问后逐字写入的 `ScreenshotOnArg.cs` 捕获脚本

## 下游技能期望
**下一个技能：** `/story-done`
- 它将读取：故事文件（以检查 `Status`、`## Acceptance Criteria`、`## Test Evidence` 路径、`Type:`、引用的 ADR、TR-ID）
- 它假定：`## Test Evidence` 中声明的测试文件已存在于磁盘上（对于 Logic/Integration 故事）
- 它假定：`production/session-state/active.md` 记录了故事路径和已更改的文件（用于在未给出参数时定位进行中的故事）
- 它假定：解析后的代码根下的源文件存在并与标准描述匹配，以便基于 Grep 的偏离检查可以运行

## 已知脆弱点
- 如果故事中嵌入的 `Manifest Version` 与当前 `docs/architecture/control-manifest.md` 头部日期不同，规则可能自故事编写以来已经更改——本技能会呈现这一点，但静默继续会产生违反较新清单规则的代码
- `## Test Evidence` 中的测试文件路径必须精确：`/story-done` 使用该字面路径进行 Glob 检查；此处的拼写错误会导致下游出现错误的 BLOCKING 结果
- 如果 `docs/architecture/tr-registry.yaml` 中的 `requirement` 文本过时且与 GDD 不一致，实现可能满足注册表但不符合 GDD——按设计始终将注册表视为权威，但若注意到明显差异应予以标记
- 代理失败按设计是非致命的（会呈现部分报告），但被阻塞的程序员代理意味着没有写入任何源文件——`/story-done` 随后将无法通过其文件存在性检查
- Config/Data 故事不产生测试文件；`/story-done` 必须在故事头部看到 `Type: Config/Data` 才能正确分类故事——否则它会为错误的类型解析测试证据门控（例如 Logic，默认情况下为 BLOCKING），并可能标记缺失的测试
