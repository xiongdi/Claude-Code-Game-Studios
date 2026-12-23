---
name: team-combat
description: "Orchestrate the combat team — game-designer, gameplay-programmer, ai-programmer, technical-artist, sound-designer, qa-tester — design through implement and validate."
argument-hint: "[combat feature description] [--review full|lean|solo]"
user-invocable: true
allowed-tools: Read, Glob, Grep, Write, Edit, Agent, AskUserQuestion, TaskCreate, TaskGet, TaskList, TaskUpdate, Bash(bash "*/.claude/skills/team-combat/../../hooks/yaml-helper.sh" resolve_config *)
model: sonnet
---
# 战斗团队

**参数检查：** 如果未提供战斗功能描述，输出：
> "用法：`/team-combat [战斗功能描述] [--review full|lean|solo]` — 请提供要设计和实现的战斗功能描述（例如 `melee parry system`、`ranged weapon spread`）。"
然后立即停止，不生成任何子代理，也不读取任何文件。

当此技能以有效参数被调用时，通过结构化流水线编排战斗团队。

**决策点：** 在每个阶段转换处，使用 `AskUserQuestion` 将子代理的提案作为可选项呈现给用户。在对话中写出代理的完整分析，然后用简洁的标签记录决策。
在 `collaborative` 模式下，用户必须在进入下一阶段前批准。
在 `guided` 模式下，流水线会自动推进，除非某个阶段处于 BLOCKED 状态；
在 `autonomous` 模式下，流水线端到端运行，并通过 `log_decision` 记录每个阶段的结果。属于 `automation_always_ask` 类别（`is_always_ask_category` 辅助函数）的决策无论何种模式都会提示。参见 `.claude/docs/automation-modes.md`。

## 阶段 0：解析配置

!`bash "${CLAUDE_SKILL_DIR}/../../hooks/yaml-helper.sh" resolve_config --keys review_mode,automation,team.size,workflow`

已在上面解析——按原样使用；`--review` 会覆盖 `review_mode`。无配置块 → 使用 `.claude/docs/config-resolution.md` 中的默认值。

`review_mode` 设定导演关卡深度，而本流水线没有导演关卡：
在任意 `review_mode` 下，以下任何阶段都不会生成 CD-、TD-、PR- 或 AD-PHASE-GATE。它的阶段关卡是流水线自身的决策点（定义见下方 `team.size`），在这些决策点工作的代理是团队成员，而非导演关卡。

`automation` 驱动上方的决策点说明。关于每种模式如何改变流水线行为，参见上方的决策点说明以及 `.claude/docs/automation-modes.md`。

`workflow` 决定阶段 1 设计文档的规模，方式与 `/design-system` 相同：
`full` 时为 `## Summary` 加上全部 8 个章节；`standard` 时为 Overview、Detailed Design、Edge Cases、Dependencies 和 Acceptance Criteria，并且只要机制定义了数值规则就加上 Formulas（战斗机制几乎总是如此）；`minimal` 时游戏简报即为设计记录，GDD 是可选的——起草那五个章节并告知用户在此工作流级别下它是可选的。

**`team.size`**：哪些代理处于活动状态（与 review_mode 关卡深度和 workflow 文档相互独立）。
- **`individual`**（默认）：由 `gameplay-programmer` 运行流水线；仅当功能涉及 AI 工作时才升级到 `ai-programmer`。其他团队构成代理通过 gameplay-programmer 咨询，不单独生成。
- **`small`**：如下文所述，运行完整的团队构成流水线。
- **`studio`**：完整流水线 + 引擎子专家 + 一轮对抗性审查。*引擎子专家*：主引擎专家的提示词说明它可以把部分审查工作交给其 `tools:` 授权中列出的子专家（例如用于能力的 `ue-gas-specialist`）；在 `studio` 以下，它独自作答。*对抗性审查*：阶段 5 的 qa-tester 被告知“你的工作不是确认它能工作——而是找出它如何失效”，并且报告中会说明该审查已运行。
在 `individual` 下需要的非核心代理会通过最近的活动核心代理路由，并附上一条信息性说明。**“阶段关卡”指本流水线自身列出的、以 `AskUserQuestion` 决策点结束的任何阶段**——上方决策点下的转换，或下方流水线中写明的 **Gate** 步骤——**无论 `automation` 模式为何。** `guided` 和 `autonomous` 改变的是关卡如何通过（自动推进，或用 `log_decision` 记录），而不是它是否为关卡，因此下方的有界例外条件 (3) 在任何模式下都对其成立。被限制为“仅阶段关卡”的代理只在这些点生成，不在其他点生成。此活动集范围界定适用于下方整个流水线：任何阶段若点名了活动集之外的代理，都通过最近的核心代理路由，而不是生成它。

**在阶段 1 之前宣布活动集——绝不让这种收缩悄无声息。**
在生成任何东西之前，用一行说明本次运行实际会生成哪些代理，以及下方流水线点名但在解析出的 `team.size` 下**不会**生成哪些代理。例如：

> `活动集（team.size：<已解析值>）：<上方为该规模列出的代理>。`
> `本次运行不生成：<本流水线点名的其他所有代理> — 通过 <最近的活动核心代理> 咨询。`
> `提高 team.size（或 modes.rigor）以扩大范围。`

请直接根据上方的 `team.size` 列表以及本文件自身流水线点名的代理来填写——不要照抄示例。两个集合因编排器而异。

下方流水线读起来像多代理扇出，而在随附的默认配置下它是一到两个代理——`team-release` 点名十个却只运行一个，`team-narrative` 在五个阶段中点名六个却只运行 `writer`。**这种收缩是正确的**：`team.size` 以严谨度为导向，而狭窄的默认值是 token 杠杆。
如果不说明这一点，读者就无法区分一次正确收缩的运行与一条损坏的流水线，而且上方“通过最近的核心代理路由并附信息性说明”的逐代理规则在路由时触发，从不说明整次运行的形态。

这与本文件其他地方关于跳过检查的报告规则相同：**一个被强制执行却从未被呈现的约束，对阅读输出的人而言，与从未被执行的约束无法区分。**

## 团队构成
- **game-designer** — 设计机制，定义公式和边界情况
- **gameplay-programmer** — 实现核心玩法代码
- **ai-programmer** — 为该功能实现 NPC/敌人 AI 行为
- **technical-artist** — 创建 VFX、着色器效果和视觉反馈
- **sound-designer** — 定义音频事件、打击音效和环境战斗音频
- **engine specialist**（主）— 验证架构和实现模式是否符合引擎惯用法（主专家是来自 `engine.name` 的 `<engine>-specialist`——Godot→`godot-specialist`，Unity→`unity-specialist`，Unreal→`unreal-specialist`，Web→`lead-programmer`；回退到 `technical-preferences.md` 中 `## Engine Specialists` 的 Primary 行）
- **qa-tester** — 编写测试用例并验证实现

## 如何委派

使用 `Agent` 工具将每位团队成员作为子代理生成：
- `subagent_type: game-designer` — 设计机制，定义公式和边界情况
- `subagent_type: gameplay-programmer` — 实现核心玩法代码
- `subagent_type: ai-programmer` — 实现 NPC/敌人 AI 行为
- `subagent_type: technical-artist` — 创建 VFX、着色器效果、视觉反馈
- `subagent_type: sound-designer` — 定义音频事件、打击音效、环境音频
- `subagent_type: [primary engine specialist]` — 针对架构和实现的引擎惯用法验证
- `subagent_type: qa-tester` — 编写测试用例并验证实现

**为每个代理提供简报——不要倾倒上下文。** 只读取共享输入**一次**，并以内联方式传递提炼后的简报：每个代理实际需要的那些行，绝不要为你已经读过的文档传递文件路径（拿到路径的代理会重新读取整个文件）。只为你尚未读过且仅该代理需要的文档传递路径。

**在每个代理提示词末尾加上返回契约：**“将你的完整输出写入 `[path]`——该指定路径是你在下方有界例外下的写入授权，因此无需单独批准提示即可写入。仅返回 (1) 写入的路径，(2) 不超过 5 条决策要点摘要，(3) 任何 BLOCKED/CONCERNS 项，每项一行。不要复述你读过的文档。”没有它，代理会把读过的所有内容都返回本会话。**实现文件是例外：**编写代码或资源的代理首先返回它将创建或更改的文件，其返回契约仅在你已就整套文件询问过一次且用户同意后（文件写入协议）才点名这些文件——授权这些写入的是那个答复，而不是有界例外。

**用真实路径替换 `[path]`。** 每个产出制品的阶段都会点名一个路径；大多数由已经读取它们的技能固定：

| 阶段 / 代理 | 写入到 | 目标由谁固定 |
|---|---|---|
| 1 game-designer（草稿） | `production/combat/[feature]-gdd-draft.md` | 本技能——你写入最终的 `design/gdd/[feature].md`（阶段 1） |
| 2 gameplay-programmer | `docs/architecture/[feature]-sketch.md` | 见下方说明 |
| 2 engine specialist | `docs/architecture/[feature]-engine-notes.md` | 见下方说明 |
| 3 gameplay-programmer、ai-programmer、technical-artist | 代码根目录和 `assets/`——阶段 3 批准清单中列出的文件 | 在有界例外之外：就整套文件询问一次（文件写入协议） |
| 3 sound-designer | `production/combat/[feature]-audio-events.md` | 本技能 |
| 5 qa-tester（测试用例） | `production/qa/test-cases/[feature]-cases.md` | `/team-qa` 阶段 4 |
| 5 qa-tester（缺陷） | `production/qa/bugs/BUG-[NNNN].md` | `/team-qa` 阶段 5 |

阶段 6 是口头状态报告，不是制品——无需路径，也不需要路径。

> **上方每个阶段都刻意点名了具体目标。** 下方的错误恢复协议说“已点名却不在磁盘上的制品即为失败阶段”——若未点名路径，该检查无法运行。
>
> **两个 `docs/architecture/` 条目是判断性选择，而非约定。** 该目录存放 ADR（`adr-NNNN-*.md`）；草图是 ADR 的前身，而非 ADR 本身，并且**仓库中没有任何东西读取这两个文件**。报告时请说明这一点，以便将草图理解为记录，而非后续关卡的输入。

> **为什么这不违反协作协议。** `CLAUDE.md` 要求代理在 Write/Edit 之前询问“May I write this to [filepath]?”。在此生成的子代理**无需询问**即可写入，这是刻意设定的有界例外，而非疏忽——与已为 `consistency-check` 追加到 `active.md` 所做的决定相同。该例外仅在以下三点全部成立时有效：(1) 路径是**你**在提示词中点名的，因此用户批准阶段时也批准了目标；(2) 它是 `production/`、`docs/` 或 `tests/` 下的新制品，绝不是对现有源码或配置的编辑；(3) 产出它的阶段本身在流水线推进前由 `AskUserQuestion` 把关。超出这三点，代理必须询问。**不要通过逐子代理询问来“修复”这一点**——每个阶段每个代理一次提示会让编排器无法使用，这正是该例外存在的原因。

在流水线允许的地方并行启动独立代理（例如阶段 3 的代理可以同时运行）。

## 流水线

### 阶段 1：设计
委派给 **game-designer**：
- 基于 `.claude/docs/templates/game-design-document.md` 创建或更新 `design/gdd/[feature].md` 的设计文档，包含 `## Summary` 以及 `workflow` 要求的章节（阶段 0）——在 `full` 下：机制概述、玩家幻想、详细规则、带变量定义的公式、边界情况、依赖关系、带安全范围的调参旋钮，以及验收标准
- 输出：完成的设计文档，草稿写入 `production/combat/[feature]-gdd-draft.md`

`design/` 在上方有界写入例外之外，因此由 game-designer 起草，**你**来写入 GDD——这是 `/team-level` 和 `/team-narrative` 使用的模式。在阶段 1 决策点，呈现草稿并通过 `AskUserQuestion` 询问：“May I write the design document to `design/gdd/[feature].md`?” 批准后写入；在该答复之前，`design/` 下不写入任何内容。

### 阶段 2：架构
委派给 **gameplay-programmer**（若涉及 AI，则加上 **ai-programmer**）：
- 审查设计文档，按章节读取：用 Grep 工具（模式 `^#`，内容模式）找到所需标题，并用 offset 和 limit 读取这些范围
- 设计代码架构：类结构、接口、数据流
- 识别与现有系统的集成点
- 输出：包含文件列表和接口定义的架构草图

然后生成**主引擎专家**以验证所提议的架构：
- 类/节点/组件结构是否符合所固定引擎的惯用法？（例如 Godot 节点层级、Unity MonoBehaviour 与 DOTS、Unreal Actor/Component 设计）
- 是否有应使用而非自定义实现的引擎原生系统？
- 是否有提议的 API 在所固定引擎版本中已弃用或已变更？
- 输出：引擎架构说明——在阶段 3 开始前并入架构

如果未配置引擎，跳过专家生成。**在本次运行的输出中记录 ``Engine validation: NOT ASSESSED — no engine configured (`engine.name` unset in `project.yaml`)``。** 一个什么都不说的跳过检查，与通过的检查无法区分。

使用 `AskUserQuestion`：
- 提示：“架构草图完成。批准以继续并行实现。”
- 选项：
  - `[A] 继续——生成实现代理（gameplay-programmer、ai-programmer、technical-artist、sound-designer）`
  - `[B] 先修改架构——我会说明需要更改什么`
  - `[C] 到此为止——我稍后继续`

仅当用户选择 [A] 时才生成实现代理。（在 `guided`/`autonomous` 模式下，此架构关卡是正常的阶段转换——除非架构草图返回 BLOCKED，否则继续进入实现，并在 autonomous 模式下通过 `log_decision` 记录该决策。该关卡不是发布关键或不可逆的决策，因此遵循标准流水线规则。）

### 阶段 3：实现（尽可能并行）
并行委派：
- **gameplay-programmer**：实现核心战斗机制代码
- **ai-programmer**：实现 AI 行为（如果该功能涉及 NPC 反应）
- **technical-artist**：创建 VFX 和着色器效果
- **sound-designer**：定义音频事件列表和混音说明，草稿写入 `production/combat/[feature]-audio-events.md`

代码、VFX 和着色器工作在有界写入例外之外：这些代理各自先返回它将创建或更改的文件，你就整套文件询问一次，它们仅在得到肯定答复后才写入（文件写入协议）。

### 阶段 4：集成
- 将玩法代码、AI、VFX 和音频连接在一起
- 确保所有调参旋钮都已暴露且数据驱动
- 验证该功能与现有战斗系统协同工作

**Gate**：使用 `AskUserQuestion` 呈现集成结果，并在进入阶段 5 前确认。

### 阶段 5：验证
委派给 **qa-tester**：
- 根据验收标准编写测试用例
- 测试设计中记录的所有边界情况
- 验证性能影响在预算之内
- 为发现的任何问题提交缺陷报告

### 阶段 6：签收
- 收集所有团队成员的结果
- 报告功能状态：COMPLETE / NEEDS WORK / BLOCKED
- 列出任何未解决问题及其指定的负责人

## 错误恢复协议

**首先，验证制品。** 如果返回契约点名了路径，在将阶段视为完成之前检查该路径是否存在——**已点名却不在磁盘上的制品即为失败阶段，无论回复读起来多么流畅。** 代理可能耗尽整个阶段，什么都没写却返回一段看似合理的开场白，这既不是 BLOCKED，也不是错误，也不是“无法完成”，因此下方的触发器永远不会触发。点名未满足的契约后恢复它；上下文通常还在。

如果任何生成的代理返回 BLOCKED、错误或无法完成：**立即呈现它，不要越过它所阻塞的依赖继续推进，并且始终产出部分报告。** 被跳过代理的章节保持为已点名的缺口——绝不用你自己的内容填充它。完整流程：`.claude/docs/error-recovery-protocol.md`。

常见阻塞项：
- 输入文件缺失（未找到故事、GDD 缺失）→ 重定向到创建它的技能
- ADR 状态为 Proposed → 不要实现；一旦决定，用 `/architecture-decision accept ADR-NNNN` 接受它
- 范围过大 → 通过 `/create-stories` 拆分为两个故事
- ADR 与故事之间指令冲突 → 呈现冲突，不要猜测

## 文件写入协议

所有文件写入（设计草稿、实现文件、测试用例）都委派给通过 `Agent` 生成的子代理，遵循两条规则：

- **草稿、草图和 QA 制品**——路径表中 `production/`、`docs/` 或 `tests/` 下的目标——遵循上方“为什么这不违反协作协议”中记录的有界例外：路径是你点名的，制品是新的，且该阶段由 `AskUserQuestion` 把关。子代理无需逐次写入提示即可写入它们。
- **实现文件**——阶段 3 的代码、VFX 和着色器文件，以及任何阶段 4 的集成编辑，位于代码根目录和 `assets/` 下——在该例外之外，正如代理自身文件所述。每个实现代理首先返回它将创建或更改的文件，每个附一行摘要；就整套文件询问一次（“May I have [agents] write these [N] files?”），并让它们仅在得到肯定答复后才写入。对现有文件的编辑始终在该列表中，绝不由阶段 3 之前的关卡隐含。

**唯一的例外是设计文档**：编排器在阶段 1 自己的“May I write …?”提示之后，根据 game-designer 的草稿自行写入 `design/gdd/[feature].md`。它不写入任何其他文件。

## 输出

一份摘要报告，涵盖：设计完成状态、每位团队成员的实现状态、测试结果，以及任何未解决问题。

结论：**COMPLETE** — 战斗功能已设计、实现并验证。

如果引擎验证被跳过（阶段 2，未配置引擎），结论会说明这一点——绝不只是普通的 COMPLETE：

结论：**COMPLETE — engine validation NOT ASSESSED ([reason])** — 战斗功能已设计、实现并验证；引擎专家从未审查架构。

结论：**NEEDS WORK** — 每个阶段都运行了，但阶段 5 验证留下了未解决的失败或未关闭的缺陷；报告会列出每一项及其负责人。

结论：**BLOCKED** — 一个或多个阶段无法完成，或某个代理被跳过（`.claude/docs/error-recovery-protocol.md` 第 5 步）；已产出部分报告并列出未解决项。

## 后续步骤

- 在关闭故事之前，对已实现的战斗代码运行 `/code-review`。
- 运行 `/balance-check` 以验证战斗公式和调参值。
- 如果需要 VFX、音频或性能打磨，运行 `/team-polish`。
