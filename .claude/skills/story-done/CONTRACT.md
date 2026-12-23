# /story-done — 交接契约

## 在流水线中的角色
通过验证每一条验收标准、检查测试证据、检测 GDD/ADR 偏差，并在用户批准后——将故事文件更新为 `Status: Complete` 并添加 `## Completion Notes` 部分，从而关闭单个故事的实施循环。

## 所需输入

### 必须存在的文件
| 文件 | 必需字段 / 部分 | 只读？ |
|------|-----------------|--------|
| `production/epics/**/*.md`（故事文件） | `Status:`（预期：`In Progress`，若跳过了 `/dev-story` 则为 `Ready` —— `/dev-story` 会设置为 `In Progress`，而 `/story-done` 是唯一会关闭它所验证的故事的技能 —— `/dev-story` 的依赖选项 `[C]` 也会在用户表示某个依赖已完成、经询问后将其设置为 `Complete`）、`Type:`、`Manifest Version`、TR-ID、ADR 引用、`## Acceptance Criteria`、要创建/修改的文件列表、`## Test Evidence` 路径 | 否 —— 状态和完成说明在批准后写入 |
| `docs/architecture/tr-registry.yaml` | 每个 TR-ID 的条目及其当前 `requirement` 文本 | 是 |
| 每个 TR-ID 引用的 GDD 章节 | 用于交叉核对的验收标准和关键规则 | 是 |
| `docs/architecture/adr-NNNN-[slug].md`（被引用的 ADR） | `## Decision`、`## Consequences` | 是 |
| `docs/architecture/control-manifest.md` | `Manifest Version:` 头部日期、禁止模式 | 是（检查是否存在；不存在 = 跳过陈旧性检查） |
| `production/session-state/active.md` | 当前故事路径（未提供参数时使用） | 否 —— `<!-- CHECKPOINT -->` 块会被覆盖 |

> **层级。** TR 注册表、GDD 章节和 ADR 行属于 `standard`/`full` 输入。
> 在 `workflow: minimal` 下，故事追溯到 brief，且阶段 5 不执行 GDD
> 或 ADR 检查；清单、硬编码值和范围检查仍会执行。在
> `qa.level: minimal` 下不需要测试证据（SKILL.md 阶段 4）—— 但
> Visual/UI 的运行并观察截图不会被豁免。

### 测试证据文件（检查是否存在，不预先要求存在 —— 缺失会触发门禁）
| 故事类型 | 预期位置 |
|----------|----------|
| Logic | `tests/unit/[system]/[story-slug]_test.[ext]` |
| Integration | `tests/integration/[system]/[story-slug]_test.[ext]` 或 `production/qa/playtests/` 试玩记录 |
| Visual/Feel | `production/qa/evidence/[story-slug]-evidence.md` + 一张保留的截图 |
| UI | 每个被触及界面的保留截图，位于 `production/qa/evidence/` 下 —— 不需要证据文档或签核 |
| Config/Data | `production/qa/smoke-*.md` |

### 前置条件
- 必须能够通过参数路径、`production/session-state/active.md` 中，或当前冲刺文件中标记为 `IN PROGRESS` 找到该故事文件
- 必须已尝试实施（故事 `## Files` 部分列出的文件应当存在）—— 本技能不实施；它只验证
- 在 `qa.level: full` 下，Config/Data 故事的冒烟报告默认是 BLOCKING（显式设置 `testing.strict.config: false` 可使其保持为建议性），且任何 UNTESTED 验收标准都会阻塞；在 `standard` 下，只有超过一半未测试才会阻塞
- 对于 Logic 和 Integration 故事，`## Test Evidence` 路径下的测试文件必须**存在**，才可能给出 COMPLETE 判定 —— 除非 `project.yaml` 中的 `testing.strict` 将该类型设为建议性（`testing.strict.logic`/`.integration: false`），此时缺失测试会被记录为警告但不阻塞
- 对于 Visual/Feel 和 UI 故事，`production/qa/evidence/` 下必须存在保留的截图，才可能给出 COMPLETE 判定；对于 Visual/Feel，还必须有一份所有签核均为 `[x] Approved` 的证据文档（UI 只需要截图，正如 `coding-standards.md` 所述）—— 除非 `testing.strict.visual`/`.ui` 设为 `false`，此时该缺口会被记录为警告但不阻塞
- **本技能不执行测试。** 阶段 4 检查文件是否存在；不运行任何东西。存在但 FAIL 的测试满足门禁，因此失败的测试在此无法阻止 COMPLETE 判定 —— 此门禁是存在性，而非“存在且通过”。通过/失败由 `/gate-check` 和 `/smoke-check` 确定，两者都会运行测试套件，且都在故事关闭之后。参见 `SKILL.md` 的阶段 3。

## 发出的判定
`COMPLETE` / `COMPLETE WITH NOTES` / `NOT ASSESSED` / `BLOCKED`。

`NOT ASSESSED` 优先于 `COMPLETE` —— 一条或多条验收标准完全无法评估，
这与评估后发现它们已满足并不相同。优先级为 `BLOCKED`，然后是 `NOT ASSESSED`，然后是 `COMPLETE WITH NOTES`，
然后是 `COMPLETE`；参见 `SKILL.md` 的判定部分。

## 产生的输出

### 写入的文件
| 文件 | 保证的字段 / 部分 | 备注 |
|------|-------------------|------|
| `production/epics/**/*.md`（故事文件） | `Status: Complete`、`## Completion Notes` 块（日期、标准数量、偏差、测试证据路径、代码审查状态、Reviewed by） | 在用户明确批准后更新 |
| `production/sprint-status.yaml` | `status: done`、`completed: [date]`、顶层 `updated` 字段 | 若文件存在，则与故事文件一同静默更新 |
| `docs/tech-debt-register.md` | 建议性偏差条目（若用户确认） | 若存在建议性偏差且用户同意，则追加 |
| `production/session-state/active.md` | `<!-- CHECKPOINT -->` 块：当前任务（故事路径、判定、已关闭或保持打开）、下一步（下一个故事，或判定所指出的修复）、阻塞项、技术债数量 | 每次判定都会写入，无论是否关闭，由 `session-state.sh checkpoint` 完成：该块被替换，绝不追加（若文件不存在，则从 `.claude/docs/templates/session-state.md` 创建） |

### 输出保证
- `Status: Complete` 仅在用户明确批准后写入：在 COMPLETE 或 COMPLETE WITH NOTES 判定时，或 —— 在 BLOCKED 或 NOT ASSESSED 判定时 —— 仅当用户明确要求无论如何都要关闭时（阶段 7 覆盖，始终以 `scope_changes` 决策提示），并将覆盖风险记录在 `## Completion Notes` 中
- `## Completion Notes` 始终包含：完成日期、标准通过数量、偏差摘要、测试证据路径（或“None required”）、代码审查状态，以及 Reviewed by 行：`lead-programmer`、`/code-review (you said you ran it; not verified here)`，或当没有其他人审查工作时为 `self, no independent review`
- 会话状态始终记录最终判定和下一个推荐的故事路径

## 不可变性规则
- 读取但不修改：`docs/architecture/tr-registry.yaml`、`docs/architecture/adr-NNNN-[slug].md`（仅 Decision + Consequences）、GDD 章节、`docs/architecture/control-manifest.md`、代码根目录下的源文件 —— 按引擎为 `src/`、`Assets/` 或 `Source/`（仅搜索）—— 以及引擎测试根目录下的测试文件（检查存在性；绝不运行或编辑）
- 修改：故事 `.md` 文件（状态 + 完成说明）、`production/sprint-status.yaml`（若存在）、`production/session-state/active.md`（`<!-- CHECKPOINT -->` 块，被覆盖）、`docs/tech-debt-register.md`（追加一行，并更新其 `Last updated:` 和 `Total items:` 行，仅在用户批准时）
- 在任何情况下都不写入代码根目录或测试根目录

## 硬性约束（绝不违反）
- 绝不在没有用户明确批准（“May I update the story file?”）的情况下设置 `Status: Complete`
- 当 Logic 故事的解析门禁级别为 BLOCKING 时，绝不因缺少单元测试而将其标记为 Complete —— 该级别默认为 BLOCKING，且只要 `testing.strict.logic` 为 `true` 即为 BLOCKING；仅当 `testing.strict.logic` 显式为 `false` 时才为 ADVISORY
- 当 Integration 故事的解析门禁级别为 BLOCKING 时，绝不因缺少证据（集成测试文件或试玩会话日志）而将其标记为 Complete —— 默认为 BLOCKING，且在 `testing.strict.integration: true` 下为 BLOCKING；仅在显式 `false` 下为 ADVISORY
- 当 Visual/Feel 或 UI 故事的解析门禁级别为 BLOCKING 时，绝不因 `production/qa/evidence/` 中缺少保留截图而将其标记为 Complete —— 默认为 BLOCKING，且在 `testing.strict.visual`/`.ui: true` 下为 BLOCKING；仅在显式 `false` 下为 ADVISORY。视觉检查的书面描述不能替代图像
- 绝不自动修复失败的验收标准 —— 报告失败并询问用户如何处理
- 当判定为 BLOCKED 或 NOT ASSESSED 时，绝不自行进入阶段 7（文件更新）—— 列出阻塞项并提供解决帮助；仅在用户明确要求无论如何都要关闭时才进入阶段 7，且此时始终提示（`scope_changes`），即使在自主模式下也是如此
- 绝不静默覆盖 BLOCKED 判定 —— 若用户坚持在存在阻塞项的情况下推进，则在 `## Completion Notes` 中明确记录覆盖风险

## 下游技能期望
**下一个技能：** `/gate-check`（Production → Polish 门禁，或冲刺结束审查）
- 它将读取：`production/epics/` 中的故事文件，检查 `Status: Complete` 以及是否存在 `## Completion Notes`
- 它将读取：`tests/unit/` 和 `tests/integration/` 以检查测试文件是否存在，并将通过 Bash 运行测试套件
- 它假设：每个 `testing.strict.logic` 门禁解析为 BLOCKING（默认）的 Complete Logic 故事都有一个**存在**的对应测试文件；在显式 `testing.strict.logic: false` 下，Logic 故事可以在 `## Completion Notes` 中记录测试缺口的情况下为 Complete
  > **存在性，而非通过。** `/story-done` 检查测试文件是否存在且不运行任何东西，因此 Complete 的 Logic 故事可能携带一个失败的测试。`/gate-check` 运行测试套件是首次确定通过/失败的点，因此它绝不能将 Complete 状态视为测试已通过的证据 —— 它必须运行测试。这也是为什么未配置的测试运行器在那里是 `NOT ASSESSED` 而非静默跳过：没有运行，上游也没有任何东西验证过该故事。
- 它假设：Complete 的 Visual/Feel 和 UI 故事在 `production/qa/evidence/` 中有保留截图，且 Visual/Feel 故事还有一份已签核的证据文档 —— 该门禁默认为 BLOCKING；仅在显式 `testing.strict.visual`/`.ui: false` 下，此类故事才可以在 `## Completion Notes` 中记录偏差的情况下为 Complete
- 它将读取：`production/sprint-status.yaml` 中的 `status: done` 条目（若该文件存在）

## 已知脆弱点
- 首先检查故事的 `## Test Evidence` 路径；当不匹配时，阶段 4 会先搜索 `tests/unit/[system]/`（或 `tests/integration/[system]/`）再标记测试缺失，因此名称略有不同的文件仍能被找到 —— 但位于该文件夹之外的文件则不能
- 范围检查读取故事的 `## Files` 列表（由 `/create-stories` 填写，由 `/dev-story` 替换）。在该部分存在之前编写的故事会回退到检查点的 **Files in progress**（当其指明此故事时），否则报告范围为 NOT ASSESSED；已提交的更改不会被看到，因为它只比较未提交的文件
- 若故事头部缺少 `Type:`，测试证据门禁的执行仅为 ADVISORY —— 故事可能在没有测试的情况下溜过
- 若 `docs/architecture/control-manifest.md` 不存在，则跳过清单版本陈旧性检查；检查被跳过会在报告中注明，但不阻塞
- `production/sprint-status.yaml` 的更新是静默的（无单独批准）；若该文件使用的键结构与预期不同，更新会静默失败，冲刺跟踪将变得陈旧
- 可追溯性表的升级规则（在 `qa.level: standard` 下 >50% UNTESTED = BLOCKING，在 `full` 下任何 UNTESTED）可能被合理不可自动化的延迟 Visual/Feel 标准触发 —— 确保延迟标准被明确标记为 `DEFERRED`（而非留作未勾选）以避免误升级
