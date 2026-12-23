---
name: team-ui
description: "Orchestrate the UI team through the UX pipeline — authoring, visual design, implementation, review, polish. Uses /ux-design, /ux-review, studio templates."
argument-hint: "[UI feature description] [--review full|lean|solo]"
user-invocable: true
allowed-tools: Read, Glob, Grep, Write, Edit, Agent, AskUserQuestion, TaskCreate, TaskGet, TaskList, TaskUpdate, Bash(bash "*/.claude/skills/team-ui/../../hooks/yaml-helper.sh" resolve_config *)
model: sonnet
---
# Team UI

如果未提供参数，则输出使用指引并退出，不启动任何 agent，也不读取任何设计文件：
> 用法：`/team-ui [UI feature description] [--review full|lean|solo]` —— 描述要构建的界面或 UI 功能（例如 `inventory screen`、`main menu`、`combat HUD`）。此处不要使用 `AskUserQuestion`；直接输出指引。

当此技能被调用时，通过结构化流水线编排 UI 团队。

**决策点：** 在每个阶段转换处，使用 `AskUserQuestion` 将子 agent 的提案作为可选项呈现给用户。在对话中写出该 agent 的完整分析，然后用简洁的标签记录决策。在 `collaborative` 模式下，用户必须批准后才能进入下一阶段。在 `guided` 模式下，除非某个阶段处于 BLOCKED，否则流水线自动推进；在 `autonomous` 模式下，流水线端到端运行，并通过 `log_decision` 记录每个阶段的结果。属于 `automation_always_ask` 类别（`is_always_ask_category` 辅助函数）的决策无论何种模式都会提示。参见 `.claude/docs/automation-modes.md`。

## 阶段 0：解析配置

!`bash "${CLAUDE_SKILL_DIR}/../../hooks/yaml-helper.sh" resolve_config --keys review_mode,automation,team.size`

已在上方解析——直接使用；`--review` 会覆盖 `review_mode`。若无输出块 → 使用 `.claude/docs/config-resolution.md` 中的默认值。

`review_mode` 设定总监关卡深度，而本流水线没有总监关卡：无论 `review_mode` 为何，下方没有任何阶段会启动 CD-、TD-、PR- 或 AD-PHASE-GATE。它的阶段关卡是流水线自身的决策点（定义于下方 `team.size` 之下），在这些决策点上工作的 agent 是团队成员，而非总监关卡。

`automation` 驱动上方的决策点说明。关于各模式如何改变流水线行为，参见上方的决策点说明以及 `.claude/docs/automation-modes.md`。

**`team.size`**：哪些 agent 处于激活状态（与 review_mode 的关卡深度和工作流文档正交）。
- **`individual`**（默认）：`ui-programmer` + `ux-designer`。其他 agent 通过这两者咨询，不单独启动。
- **`small`**：+ `accessibility-specialist` + `art-director`。
- **`studio`**：+ 引擎 UI 专家 + 一轮对抗性评审：阶段 4 的评审者会被告知“你的工作不是确认它符合规格——而是找出它不符合规格之处”，并且报告会说明该轮评审已运行。
在 `individual` 下需要非核心 agent 时，会通过最近的核心 agent 路由，并附上一条信息性说明。**“阶段关卡”指本流水线自身列出的、以 `AskUserQuestion` 决策点结束的任何阶段**——即上方决策点下的转换，或下方流水线中写明的 **Gate** 步骤——**无论 `automation` 模式为何。** `guided` 和 `autonomous` 改变的是关卡如何通过（自动推进，或用 `log_decision` 记录），而不是它是否为关卡，因此下方的有界例外条件 (3) 在任何模式下都成立。被限制为“仅阶段关卡”的 agent 只会在这些点启动，不会在其他点启动。此激活集范围适用于下方整个流水线：任何阶段若点名了激活集之外的 agent，都会通过最近的核心 agent 路由，而不是启动它。

**在步骤 1 之前宣布激活集——绝不能让这种收缩悄无声息。**
在启动任何东西之前，用一行说明本次运行实际会启动哪些 agent，以及下方流水线点名但在解析出的 `team.size` 下**不会**启动哪些 agent。例如：

> `激活集（team.size: <resolved>）：<上方为该规模列出的 agent>。`
> `本次运行不启动：<本流水线点名的其他所有 agent> —— 通过 <最近的核心 agent> 咨询。`
> `提高 team.size（或 modes.rigor）以扩大范围。`

请直接根据上方 `team.size` 列表和本文件自身流水线点名的 agent 来填写——不要照抄示例。每个编排器的这两个集合都不同。

下方流水线读起来像多 agent 扇出，而在出厂默认值下它是一到两个 agent——`team-release` 点名十个却只运行一个，`team-narrative` 在五个阶段中点名六个却只运行 `writer`。**这种收缩是正确的**：`team.size` 以严谨度为先，窄默认值是 token 杠杆。如果不说明这一点，读者就无法区分一次正确收缩的运行与一条损坏的流水线，而且上方“通过最近的核心 agent 路由并附信息性说明”的逐 agent 规则只在路由时触发，从不说明整次运行的形态。

这与本文件其他地方关于跳过检查的报告规则相同：**一个被强制执行却从未被呈现的约束，对阅读输出的人而言，与从未被执行的约束无法区分。**

## 团队构成
- **ux-designer** —— 用户流程、线框图、无障碍、输入处理
- **ui-programmer** —— UI 框架、界面、控件、数据绑定、实现
- **art-director** —— 视觉风格、布局打磨、与美术圣经的一致性
- **engine UI specialist** —— 依据引擎特定最佳实践验证 UI 实现模式（`project.yaml` 中的 `specialists.ui`；若缺失，则取 `.claude/docs/technical-preferences.md` 中 `## Engine Specialists` 的 UI Specialist 行）
- **accessibility-specialist** —— 在阶段 4 审计无障碍合规性

> **`specialists.ui: null` 表示未设置。** 将其视为缺失并跳过引擎 UI 专家；绝不要把 `null` 当作 agent 名称启动。v1.0 迁移只要设置了 `specialists` 块中的任一成员就会写出整个块，因此这里的 `null` 很常见——而配置读取器会将其返回为非空字符串 `"null"`。

**本流水线使用的模板：**
- `ux-spec.md` —— 标准界面/流程 UX 规格
- `hud-design.md` —— HUD 专用 UX 规格
- `interaction-pattern-library.md` —— 可复用的交互模式
- `accessibility-requirements.md` —— 已承诺的无障碍等级与要求

## 如何委派

使用 `Agent` 工具将每位团队成员作为子 agent 启动：
- `subagent_type: ux-designer` —— 用户流程、线框图、无障碍、输入处理
- `subagent_type: ui-programmer` —— UI 框架、界面、控件、数据绑定
- `subagent_type: art-director` —— 视觉风格、布局打磨、美术圣经一致性
- `subagent_type: [UI engine specialist]` —— 引擎特定 UI 模式验证（例如 unity-ui-specialist、ue-umg-specialist、godot-specialist）
- `subagent_type: accessibility-specialist` —— 无障碍合规性审计

**为每个 agent 提供简报——不要倾倒上下文。** 只读取一次共享输入，并内联传递提炼后的简报：只包含每个 agent 实际需要的行，绝不要为你已经读过的文档传递文件路径（拿到路径的 agent 会重新读取整个文件）。只有当你尚未读过、且只有该 agent 需要的文档才传递路径。

**在每个 agent 提示词末尾附上返回契约：**“将你的完整输出写入 `[path]`——该指定路径即你在下方有界例外下的写入授权，因此无需单独批准提示即可写入。仅返回 (1) 写入的路径，(2) 不超过 5 条要点的决策摘要，(3) 任何 BLOCKED/CONCERNS 项，每项一行。不要复述你读过的文档。”没有它，agent 会把读过的所有内容都回传到本会话中。**实现文件是例外：** 编写代码或资源的 agent 首先返回它将创建或更改的文件，其返回契约只有在你就该文件集合询问过一次且用户同意后（文件写入协议）才点名这些文件——授权这些写入的是那个答复，而不是有界例外。

**用真实路径替换 `[path]`。** 工作产物放在 `production/ui/[feature-name]/` 下，slug 与阶段 1b 的 `design/ux/[feature-name].md` 所用一致。每个 agent 一个文件，这样并行的阶段 4 评审绝不会共用同一个文件：

| 阶段 / agent | 写入到 |
|---|---|
| 2 art-director | `production/ui/[feature-name]/visual-design.md` |
| 3 engine UI specialist | `production/ui/[feature-name]/engine-notes.md` |
| 3 ui-programmer | 代码根目录——那一次实现请求所列出的文件（文件写入协议），在有界例外之外 |
| 4 ux-designer、art-director、accessibility-specialist | `production/ui/[feature-name]/review-[agent].md`，各一个 |

UX 规格本身（阶段 1b）以及任何模式库更新都位于 `design/` 下，在有界例外之外：`/ux-design` 或该 agent 会在写入前询问。

> **为什么这不违反协作协议。** `CLAUDE.md` 要求 agent 在 Write/Edit 之前询问“我可以将此写入 [filepath] 吗？”。此处启动的子 agent 会**不询问**直接写入，这是有意为之的有界例外，而非疏忽——与已为 `consistency-check` 追加到 `active.md` 所做的决定相同。该例外仅在以下三点全部成立时适用：(1) 路径是**你**在提示词中点名的，因此用户在批准该阶段时已批准了目标位置；(2) 它是 `production/`、`docs/` 或 `tests/` 下的新产物，绝不是对现有源代码或配置的编辑；(3) 产生它的阶段本身在流水线推进前由 `AskUserQuestion` 把关。超出这三点，agent 必须询问。**不要通过为每个子 agent 逐一询问来“修复”这一点**——每个阶段每个 agent 一次提示会让编排器无法使用，这正是该例外存在的原因。

在流水线允许的地方并行启动独立 agent（例如阶段 4 的评审 agent 可以同时运行）。

## 流水线

### 阶段 1a：上下文收集

在设计任何东西之前，先阅读并综合。按章节阅读每份 GDD：用 Grep 工具（模式 `^#`，内容模式）找到你需要的标题，然后用 offset 和 limit 读取这些范围。
- `design/gdd/game-concept.md` —— 平台目标与目标受众（或在 `rigor: minimal` 下替代它的一页式简报 `design/game-brief.md`——其“Who it's for”一行给出受众；它不点名平台）
- `design/player-journey.md` —— 玩家到达此界面时的状态与情境
- 与此功能相关的所有 GDD UI Requirements 章节
- `design/ux/interaction-patterns.md` —— 可复用的现有模式（不要重新发明）
- `design/accessibility-requirements.md` —— 已承诺的无障碍等级（Basic、Standard、Comprehensive 或 Exemplary）

**在设计任何东西之前，报告上述每份文档的状态。** 阶段 1a 读取五个输入，其中任何一个都可能缺失。将每个列为存在或 ABSENT。

**`design/accessibility-requirements.md` 是绝不能静默通过的那一个。**
它承载已承诺的无障碍等级，**阶段 3 依据它实现**，**阶段 4 以它为关卡**（“对照已承诺的无障碍等级验证合规性……将任何违规标记为阻塞项”）。如果该文件缺失，就没有等级，因此该关卡没有判定标准，会在什么都没检查的情况下通过——一个由缺失标准构成的关卡，与一个永远不会失败的断言形态相同。当它缺失时：
- 在此说明，并向前传递：**阶段 4 必须报告 `Accessibility: NOT ASSESSED — no committed tier (design/accessibility-requirements.md absent)`，且不得报告无障碍关卡已通过。**
- ux-designer 明确说明其设计所依据的等级是一项显式假设，以便后续读者能看出它是假设而非承诺。
- 建议运行 `/ux-design accessibility` 来确立该等级。

概念文档缺失（既无 `design/gdd/game-concept.md` 也无 `design/game-brief.md`）、`design/player-journey.md` 或 `design/ux/hud.md` 缺失并不构成阻塞，但要在你传递给 ux-designer 的简报中点名每一个缺失项，让他们在设计时知道自己缺少哪些上下文，而不是去推断。

**如果 `design/ux/interaction-patterns.md` 不存在**，立即暴露该缺口：
> “interaction-patterns.md 不存在——没有可复用的现有模式。”

然后使用 `AskUserQuestion` 提供选项：
- (a) 先运行 `/ux-design patterns` 建立模式库，然后继续
- (b) 不建立模式库直接继续——ui-programmer 会将所有创建的模式视为新模式，并在完成时将它们添加到新的 `design/ux/interaction-patterns.md` 中

不要仅凭功能名称或 GDD 就发明或假设模式。如果用户选择 (b)，在阶段 3 中明确指示 ui-programmer 将所有模式视为新模式，并在实现完成时将它们记录到 `design/ux/interaction-patterns.md` 中。在最终总结报告中注明模式库状态（已创建 / 缺失 / 已更新）。

将上下文总结为给 ux-designer 的简报：玩家在做什么、他们需要什么、适用哪些约束，以及哪些现有模式相关。

### 阶段 1b：UX 规格编写

调用 `/ux-design [feature name]` 技能，或直接委派给 ux-designer，按照 `ux-spec.md` 模板产出 `design/ux/[feature-name].md`。

如果设计的是 HUD，则使用 `hud-design.md` 模板而非 `ux-spec.md`。

> **特殊情况说明：**
> - 专门针对 HUD 设计时，以 `argument: hud` 调用 `/ux-design`（例如 `/ux-design hud`）。
> - 对于交互模式库，在项目开始时运行一次 `/ux-design patterns`，并在后续阶段引入新模式时随时更新它。

输出：`design/ux/[feature-name].md`，所有必需的规格章节均已填写。

### 阶段 1c：UX 评审

规格完成后，调用 `/ux-review design/ux/[feature-name].md`。

**关卡**：在结论为 APPROVED 之前，不得进入阶段 2。如果结论为 NEEDS REVISION，ux-designer 必须在同一份规格中解决被标记的问题——规格会被保留并修订，绝不丢弃——然后重新运行评审。用户可以明确接受 NEEDS REVISION 的风险并继续，但这必须是有意识的决定——在询问是否继续之前，先通过 `AskUserQuestion` 呈现具体问题。

**NOT ASSESSED** 结论同样会阻塞，用户也可以同样方式覆盖它。它的修复方式是补充输入，而不是修订：呈现 `/ux-review` 无法评估的维度以及每个维度缺失的输入（例如未承诺等级时运行 `/ux-design accessibility`）。在没有该输入的情况下重新运行评审会得到相同结论，因此先提议产出该输入。

当用户越过 NEEDS REVISION 或 NOT ASSESSED 继续时，最终报告会记录该覆盖：结论、仍悬而未决的问题或未评估维度，以及用户选择继续。

### 阶段 2：视觉设计

委派给 **art-director**：
- 审阅完整的 UX 规格（流程、线框图、交互模式、无障碍说明）——不只是线框图图像
- 应用美术圣经中的视觉处理：颜色、排版、间距、动画风格
- 检查视觉设计是否保持无障碍合规性：验证颜色对比度，并确认颜色绝不是状态的唯一指示（形状、文本或图标必须加以强化）
- 明确美术流水线所需的所有资源需求：指定尺寸的图标、背景纹理、字体、装饰元素——附带精确的尺寸和格式要求
- 确保与现有已实现的 UI 界面保持一致
- 输出：包含风格说明和资源清单的视觉设计规格

### 阶段 3：实现

在实现开始之前，启动 **engine UI specialist**（`project.yaml` 中的 `specialists.ui`；若缺失，则取 `.claude/docs/technical-preferences.md` 中 `## Engine Specialists` 的 UI Specialist 行），审阅 UX 规格和视觉设计规格，以获取引擎特定的实现指导：
- 此界面应使用哪个引擎 UI 框架？（例如 Unity 中的 UI Toolkit 与 UGUI、Godot 中的 Control 节点与 CanvasLayer、Unreal 中的 UMG 与 CommonUI）
- 所提议的布局或交互模式是否有任何引擎特定的陷阱？
- 该引擎推荐的控件/节点结构是什么？
- 输出：引擎 UI 实现说明，在 ui-programmer 开始前交由其使用

如果未配置引擎，跳过此步骤。**在本次运行的输出中记录 ``Engine validation: NOT ASSESSED — no engine configured (`engine.name` unset in `project.yaml`)``。** 一个什么都不说的跳过检查，与一个通过的检查无法区分；读者无法判断从未寻求过引擎指导。

委派给 **ui-programmer**：
- 按照 UX 规格和视觉设计规格实现 UI
- **使用 `design/ux/interaction-patterns.md` 中的模式**——不要重新发明已经指定的模式。如果某个模式几乎适用但需要修改，记录偏差并标记出来供 ux-designer 评审。
- **UI 绝不拥有或修改游戏状态**——仅用于显示；为所有玩家操作发出事件
- 所有文本都通过本地化系统——不得硬编码面向玩家的字符串
- 同时支持两种输入方式（键盘/鼠标 和 手柄）
- 按照 `design/accessibility-requirements.md` 中已承诺的等级实现无障碍功能
- 连接与游戏状态的数据绑定
- **如果在实现过程中创建了任何新的交互模式**（即模式库中尚不存在的内容），在标记实现完成之前将其添加到 `design/ux/interaction-patterns.md`
- 输出：已实现的 UI 功能

### 阶段 4：评审（并行）

并行委派：
- **ux-designer**：验证实现与线框图和交互规格一致。测试仅键盘和仅手柄导航。检查无障碍功能是否正常工作。
- **art-director**：验证与美术圣经的视觉一致性。在支持的最低和最高分辨率下检查。
- **accessibility-specialist**：对照 `design/accessibility-requirements.md` 中记录的已承诺无障碍等级验证合规性。将任何违规标记为阻塞项。**如果该文件缺失，就没有已承诺等级，因此该关卡没有判定标准：报告 `Accessibility: NOT ASSESSED — no committed tier (design/accessibility-requirements.md absent)`，且不得报告该关卡已通过**。向前传递阶段 1a 记录为假设的任何等级，并明确说明它是假设的。

三条评审流都必须报告后才能进入阶段 5。

### 阶段 5：打磨

- 处理所有评审反馈
- 验证动画可跳过，并尊重玩家的减少动态效果偏好
- 确认 UI 音效通过音频事件系统触发（不得直接调用音频）
- 在所有支持的分辨率和宽高比下测试
- **验证 `design/ux/interaction-patterns.md` 是最新的**——如果在此功能的实现过程中引入了任何新模式，确认它们已添加到库中
- **确认所有 HUD 元素遵守 `design/ux/hud.md` 中定义的视觉预算**（元素数量、屏幕区域分配、最大不透明度值）

## 快速参考——何时使用哪个技能

- `/ux-design` —— 从零开始为界面、流程或 HUD 编写新的 UX 规格
- `/ux-review` —— 在实现前验证已完成的 UX 规格
- `/team-ui [feature]` —— 从概念到打磨的完整流水线（内部调用 `/ux-design` 和 `/ux-review`）
- `/quick-design` —— 不需要完整新 UX 规格的小型 UI 更改

## 错误恢复协议

**首先，验证产物。** 如果返回契约点名了某个路径，在将该阶段视为完成之前检查该路径是否存在——**一个不在磁盘上的已命名产物就是失败的阶段，无论回复读起来多么流畅。** 一个 agent 可能耗尽整个阶段却什么都没写就返回一段看似合理的开场白，这既不是 BLOCKED，也不是错误，也不是“无法完成”，因此下方的触发条件永远不会触发。点名未满足的契约并恢复它；上下文通常还在。

如果任何已启动的 agent 返回 BLOCKED、错误或无法完成：**立即暴露它，不要越过它所阻塞的依赖继续，并且始终产出一份部分报告。** 被跳过的 agent 的章节保持为已命名的缺口——绝不要用你自己的内容填充它。完整流程：`.claude/docs/error-recovery-protocol.md`。

常见阻塞项：
- 输入文件缺失（未找到故事、GDD 缺失）→ 重定向到创建它的技能
- ADR 状态为 Proposed → 不要实现；一旦决定，用 `/architecture-decision accept ADR-NNNN` 接受它
- 范围过大 → 通过 `/create-stories` 拆分为两个故事
- ADR 与故事之间的指令冲突 → 暴露冲突，不要猜测

## 文件写入协议

所有文件写入（UX 规格、交互模式库更新、实现文件）都委派给子 agent 和子技能。两者遵循**不同**的规则：

- **通过 `Agent` 启动的子 agent**（例如 `ui-programmer`）遵循上方“为什么这不违反协作协议”下记录的有界例外——路径是你点名的，产物是 `production/`、`docs/` 或 `tests/` 下的新文件，且该阶段由 `AskUserQuestion` 把关。在这些边界内，子 agent **不会**每次写入都提示；超出边界则必须询问。**实现文件**（ui-programmer 在代码根目录下的代码）在这些边界之外：ui-programmer 返回它将创建或更改的文件，你就该文件集合询问一次，它在得到肯定答复后写入。
- **子技能**（`/ux-design`）不是子 agent，该例外不适用于它们。它们遵循正常的协作协议，在写入前询问。

本编排器不直接写入文件。

## 输出

一份总结报告，涵盖：UX 规格状态、UX 评审结论、视觉设计状态、实现状态、无障碍合规性、输入方式支持、交互模式库更新状态，以及任何未决问题。

结论：**COMPLETE** —— UI 功能已通过完整流水线交付（UX 规格 → 视觉 → 实现 → 评审 → 打磨）。

如果无障碍关卡（无已承诺等级）或引擎验证（未配置引擎）为 NOT ASSESSED，结论会点名每一项——绝不给出单纯的 COMPLETE：

结论：**COMPLETE — [accessibility | engine validation] NOT ASSESSED ([reason])** —— UI 功能已交付；所点名的检查无法运行。

结论：**BLOCKED** —— 流水线已停止；在停止前暴露阻塞项及其所在阶段。

## 后续步骤

- 如果最终规格尚未获批，对其运行 `/ux-review`。
- 在关闭故事之前，对 UI 实现运行 `/code-review`。
- 如果需要视觉或音频打磨轮次，运行 `/team-polish`。
