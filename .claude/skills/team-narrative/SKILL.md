---
name: team-narrative
description: "Orchestrate the narrative team — narrative-director, writer, world-builder, level-designer — for story, world lore, narrative-driven levels."
argument-hint: "[narrative content description] [--review full|lean|solo]"
user-invocable: true
allowed-tools: Read, Glob, Grep, Write, Edit, Agent, AskUserQuestion, TaskCreate, TaskGet, TaskList, TaskUpdate, Bash(bash "*/.claude/skills/team-narrative/../../hooks/yaml-helper.sh" resolve_config *)
model: sonnet
---
# Team Narrative

如果未提供参数，则输出使用说明并退出，不启动任何智能体：
> 用法：`/team-narrative [叙事内容描述] [--review full|lean|solo]` — 描述要处理的剧情内容、场景或叙事区域（例如 `boss encounter cutscene`、`faction intro dialogue`、`tutorial narrative`）。此处不要使用 `AskUserQuestion`；直接输出说明即可。

当此技能带参数被调用时，通过结构化流水线编排叙事团队。

**决策点：** 在每个阶段转换处，使用 `AskUserQuestion` 将子智能体的提案作为可选项呈现给用户。在对话中写出智能体的完整分析，然后用简洁的标签记录决策。在 `collaborative` 模式下，用户必须批准后才能进入下一阶段。在 `guided` 模式下，除非某个阶段处于 BLOCKED，否则流水线自动推进；在 `autonomous` 模式下，流水线端到端运行，并通过 `log_decision` 记录每个阶段的结果。属于 `automation_always_ask` 类别（`is_always_ask_category` 辅助函数）的决策无论何种模式都会提示。参见 `.claude/docs/automation-modes.md`。

## Phase 0: Resolve Config

!`bash "${CLAUDE_SKILL_DIR}/../../hooks/yaml-helper.sh" resolve_config --keys review_mode,automation,team.size`

以上为解析结果——直接使用；`--review` 会覆盖 `review_mode`。若无配置块 → 使用 `.claude/docs/config-resolution.md` 中的默认值。

`review_mode` 设定总监门禁的深度，而本流水线没有总监门禁：无论 `review_mode` 为何，下方任何阶段都不会启动 CD-、TD-、PR- 或 AD-PHASE-GATE。它的阶段门禁是流水线自身的决策点（定义于下方 `team.size` 之下），在这些决策点上工作的智能体是团队成员，而非总监门禁。

Phase 4 的 ND-CONSISTENCY 在所有模式下都是例外：它是本流水线自身的评审，而非可选的总监门禁，因此 `review_mode` 永远不会跳过它（`team.size` 仍决定由谁执行——见 Phase 4）。

`automation` 驱动上方的决策点说明。关于每种模式如何改变流水线行为，参见上方的决策点说明以及 `.claude/docs/automation-modes.md`。

**`team.size`**：哪些智能体处于活动状态（与 review_mode 的门禁深度和工作流文档正交）。
- **`individual`**（默认）：仅 `writer`；`narrative-director` 仅在出现明确的支柱冲突时被调用。其他智能体通过 writer 咨询，不单独启动。
- **`small`**：`narrative-director` + `writer`，当 `review_mode` 为 `full` 时再加上 `localization-lead` 和 `world-builder`（在 `lean` 和 `solo` 下它们通过 writer 咨询）。
- **`studio`**：全部六个 Team Composition 智能体，无论 `review_mode` 为何（即文档所述的完整流水线）。
在 `individual` 下需要非核心智能体时，通过最近的活动核心智能体路由，并附一条信息性说明。**“阶段门禁”指本流水线自身列出的、以 `AskUserQuestion` 决策点结束的任何阶段**——即上方决策点下的转换，或下方流水线中写明的 **Gate** 步骤——**无论 `automation` 模式为何。** `guided` 和 `autonomous` 改变的是门禁如何通过（自动推进，或用 `log_decision` 记录），而不是它是否为门禁，因此下方有界例外条件 (3) 在任何模式下都成立。被限制为“仅阶段门禁”的智能体只在这些点被启动，不在其他点启动。此活动集范围界定适用于下方整个流水线：任何阶段若点名了活动集之外的智能体，都通过最近的核心智能体路由，而不是启动它。

**在 Phase 1 之前宣布活动集——绝不让这种收缩悄无声息。**
在启动任何智能体之前，用一行说明本次运行实际会启动哪些智能体，以及下方流水线点名但在解析出的 `team.size` 下**不会**启动哪些智能体。例如：

> `Active set (team.size: <resolved>): <the agents listed for that size above>.`
> `Not spawned this run: <every other agent this pipeline names> — consulted`
> `through <nearest active core agent>. Raise team.size (or modes.rigor) to widen.`

请直接根据上方 `team.size` 列表和本文件自身流水线点名的智能体来填写——不要照抄示例。每个编排器的这两个集合都不同。

下方流水线读起来像是多智能体扇出，而在出厂默认配置下它只有一两个智能体——`team-release` 点名十个却只运行一个，`team-narrative` 在五个阶段中点名六个却只运行 `writer`。**这种收缩是正确的**：`team.size` 以严谨度为先，而狭窄的默认值是 token 杠杆。若不说明这一点，读者就无法区分一次正确收缩的运行与一条损坏的流水线，而且上方“通过最近的核心智能体路由并附信息性说明”的逐智能体规则只在路由时触发，从不说明整次运行的形态。

这与本文件其他地方关于跳过检查的报告规则相同：**一个被强制执行却从未被呈现的约束，对阅读输出的人而言，与从未被执行的约束无法区分。**

## Team Composition
- **narrative-director** — 故事弧线、角色设计、对话策略、叙事愿景
- **writer** — 对话撰写、设定条目、物品描述、游戏内文本
- **world-builder** — 世界规则、阵营设计、历史、地理、环境叙事
- **art-director** — 角色视觉设计、环境视觉叙事、过场动画/电影化基调
- **level-designer** — 服务于叙事的关卡布局、节奏、环境叙事节拍
- **localization-lead** — 本地化就绪度——标记不可本地化的字符串、文化假设和 i18n 缺口

## How to Delegate

使用 `Agent` 工具将每位团队成员作为子智能体启动：
- `subagent_type: narrative-director` — 故事弧线、角色设计、叙事愿景
- `subagent_type: writer` — 对话撰写、设定条目、游戏内文本
- `subagent_type: world-builder` — 世界规则、阵营设计、历史、地理
- `subagent_type: art-director` — 角色视觉档案、环境视觉叙事、电影化基调
- `subagent_type: level-designer` — 服务于叙事的关卡布局、节奏
- `subagent_type: localization-lead` — 本地化就绪度——标记不可本地化的字符串、文化假设和 i18n 缺口

**先阅读正典。** 在 Phase 1 之前，阅读已存在的共享输入——叙事圣经或基调指南、`design/narrative/` 下的角色与阵营文件，以及世界规则。绝不要让智能体凭空发明正典：如果不存在，就说明这一点，并在任何起草之前询问用户。

**为每个智能体提供简报——不要倾倒上下文。** 将共享输入**只读一次**，并以内联方式传递提炼后的简报：只包含每个智能体真正需要的行，绝不要为你已经读过的文档传递文件路径（拿到路径的智能体会重新读取整个文件）。只有当你尚未读过、且只有该智能体需要的文档，才传递路径。

**在每个智能体提示词末尾附上返回契约：**“将你的完整输出写入 `[path]`——该指定路径即你在下方有界例外下的写入授权，因此无需另行请求批准即可写入。仅返回 (1) 写入的路径，(2) 不超过 5 条要点的决策摘要，(3) 任何 BLOCKED/CONCERNS 项，每项一行。不要复述你读过的文档。”没有它，智能体会把它读过的一切都返回给本会话。

**用真实路径替换 `[path]`。** 智能体将草稿写入 `production/narrative/[content-slug]/`——位于下方有界例外之内。最终文档属于 `design/narrative/`，该例外**不**涵盖它，因此**你**在一次批准后写入这些文档（见“Write the finals”）：

| Agent | Drafts to (`[path]`) | Final document (you write it) |
|---|---|---|
| narrative-director | `production/narrative/[content-slug]/brief.md` | `design/narrative/[content-slug]-brief.md` |
| world-builder | `production/narrative/[content-slug]/lore-[topic].md` | `design/narrative/lore/[topic].md` |
| writer | `production/narrative/[content-slug]/dialogue-[scene-slug].md` | `design/narrative/dialogue/[scene-slug].md` |
| art-director | `production/narrative/[content-slug]/visual-direction.md` | `design/narrative/[content-slug]-visual-direction.md` |
| level-designer | `production/narrative/[content-slug]/level-integration.md` | `design/narrative/[content-slug]-level-integration.md` |
| localization-lead | `production/narrative/[content-slug]/i18n-review.md` | stays in `production/` — a review, not a design document |

> **最终目的地不是可以随意选择的。** `design/narrative/` 会被
> `/asset-spec`、`/design-review`、`/localize`、`/onboard`、
> `/project-stage-detect`、`/team-level` 以及 `cd-narrative` 总监门禁读取。
> 写入其他任何位置的产物对上述七者都不可见。
>
> 上述 `[path]` 契约有一个前提：该路径是*你*指定的。一个声明了契约却
> 不指定具体目的地的技能，会让每次运行都自行发明一个路径，从而使契约失效。
> `/team-qa` 的 Phase 4 出于同样的原因也带有相同要求。

> **为什么这不违反协作协议。** `CLAUDE.md` 要求智能体在 Write/Edit 之前询问“May I write this to [filepath]?”。在此启动的子智能体**无需**询问即可写入，这是有意为之的有界例外，而非疏忽——与已为 `consistency-check` 追加到 `active.md` 所做的决定相同。该例外仅在以下三项全部成立时有效：(1) 路径是**你**在提示词中指定的，因此用户批准该阶段时也批准了目的地；(2) 它是 `production/`、`docs/` 或 `tests/` 下的新产物，绝不是对现有源代码或配置的编辑；(3) 产生它的阶段本身在流水线推进前由 `AskUserQuestion` 把关。超出这三项，智能体必须询问。**不要通过逐子智能体询问来“修复”这一点**——每个阶段每个智能体一次提示会让编排器无法使用，这正是该例外存在的原因。

在流水线允许的地方并行启动独立智能体（例如 Phase 2 的智能体可以同时运行）。

## Pipeline

### Phase 1: Narrative Direction
委派给 **narrative-director**：
- 定义此内容的叙事目的：它服务于哪个故事节拍？
- 确定涉及的角色、他们的动机，以及这如何融入整体弧线
- 设定情感基调和节奏目标
- 说明任何设定依赖或此内容引入的新设定
- 输出：包含故事需求的叙事简报

### Phase 2: World Foundation (parallel)
并行委派——在等待任何结果之前同时发出全部三个 `Agent` 调用：
- **world-builder**：创建或更新与此内容相关的阵营、地点和历史的设定条目。对照现有设定交叉检查矛盾。为新条目设定正典级别。
- **writer**：使用声音档案起草角色对话。确保所有台词少于 120 个字符，变量使用命名占位符，并且可本地化。
- **art-director**：为此内容中出现的关键角色定义角色视觉设计方向（剪影、视觉原型、显著特征）。为每个关键空间指定环境视觉叙事元素（道具构成、光照说明、空间布局）。为任何过场动画或脚本化序列定义基调色板和电影化方向。

**阶段门禁：** 收集全部三个 Phase 2 输出，然后在开始 Phase 3 之前应用决策点规则——呈现设定、对话和视觉方向的摘要，并在 `collaborative` 模式下通过 `AskUserQuestion` 获取批准（在 `guided` 下自动推进，除非某个结果为 BLOCKED；在 `autonomous` 下使用 `log_decision`）。

### Phase 3: Level Narrative Integration
委派给 **level-designer**：
- 审阅叙事简报和设定基础
- 在关卡中设计环境叙事元素
- 放置叙事触发器、对话区域和发现点
- 确保节奏同时服务于玩法和故事

### Phase 4: Review and Consistency
使用门禁 **ND-CONSISTENCY**（`.claude/docs/director-gates/nd-consistency.md`）通过 `Agent` 启动 `narrative-director`。此阶段在所有评审模式下都会运行——它是本流水线自身的评审，而非可选的总监门禁。传递该门禁列出的上下文（Phase 2–3 的草稿路径、叙事圣经或基调指南、世界规则、受影响的角色与阵营档案）——此处已列出，因此不要在本会话中读取门禁文件——并补充：
- 确认叙事节奏与关卡设计一致
- 检查所有谜团都有记录在案的“真实答案”

根据裁决采取行动：**APPROVE** → Phase 5。**CONCERNS** → 展示列出的不一致之处，并通过 `AskUserQuestion` 询问是修订它们（重新启动各自负责的智能体）还是接受它们。**REJECT** → 不要开始 Phase 5；先修复矛盾。**NOT ASSESSED [missing input]** → 指出缺失的输入，然后提供它并重新运行门禁，或将 `ND-CONSISTENCY: NOT ASSESSED — [input]` 带入报告的一致性评审结果中；它绝不会被解读为 APPROVE（`.claude/docs/director-gates.md`）。

**在 `team.size: individual` 下**，narrative-director 不在活动集中，因此不会启动该门禁。writer 按相同标准检查草稿，且输出会点名说明：“ND-CONSISTENCY not run — narrative-director is not active at `team.size: individual`; consistency self-checked by writer.” 自检不是门禁的裁决，报告不得将其呈现为裁决。

### Phase 5: Polish (parallel)
并行委派——在等待任何结果之前发出每个 `Agent` 调用：
- **writer**：最终自审——验证没有台词超出对话框限制，所有文本使用字符串键（而非原始字符串），占位符变量名保持一致
- **localization-lead**：验证 i18n 合规性——检查字符串键命名约定，标记任何带有硬编码格式、无法在翻译后存活的字符串，验证会膨胀的语言（德语/芬兰语通常 +30%）的字符限制余量，确认文本中没有需要特定区域变体的文化假设
- **world-builder**：为所有新设定条目最终确定正典级别

### Write the finals
你持有所有草稿。列出上表中的最终文档，然后通过 `AskUserQuestion` 询问一次——“May I write these [N] narrative documents to `design/narrative/`?”——并在批准后写入它们。`production/narrative/[content-slug]/` 下的草稿保留作为工作记录。

## Error Recovery Protocol

**首先，验证产物。** 如果返回契约指定了路径，在将该阶段视为完成之前检查该路径是否存在——**指定了产物却不在磁盘上，就是失败的阶段，无论回复读起来多么流畅。** 智能体可能耗尽整个阶段，返回一段看似合理的前言却什么也没写，这既不是 BLOCKED，也不是错误，也不是“无法完成”，因此下方的触发条件永远不会触发。重新启动它并指出未满足的契约；上下文通常仍在。

如果任何已启动的智能体返回 BLOCKED、错误或无法完成：**立即呈现它，不要越过它所阻塞的依赖继续推进，并始终产出部分报告。** 被跳过的智能体的部分保持为具名缺口——绝不要用你自己的内容填充它。完整流程：`.claude/docs/error-recovery-protocol.md`。

常见阻塞项：
- 输入文件缺失（未找到故事、GDD 缺失）→ 重定向到创建它的技能
- ADR 状态为 Proposed → 不要实现；一旦决定，用 `/architecture-decision accept ADR-NNNN` 接受它
- 范围过大 → 通过 `/create-stories` 拆分为两个故事
- ADR 与故事之间的指令冲突 → 呈现冲突，不要猜测

## File Write Protocol

子智能体将草稿写入你指定的 `production/narrative/[content-slug]/` 路径，依据上方“为什么这不违反协作协议”中记录的有界例外——路径是你指定的，产物是 `production/`、`docs/` 或 `tests/` 下的新文件，且该阶段由 `AskUserQuestion` 把关。在这些边界内，子智能体**不会**在每次写入时提示；超出边界则必须询问。**唯一的例外是 `design/narrative/` 下的最终文档**：你持有所有草稿，因此在“Write the finals”中那一次“May I write …?”之后由你自己写入它们。

## Output

一份摘要报告，涵盖：叙事简报状态、创建/更新的设定条目、撰写的对话台词、关卡叙事整合点、一致性评审结果，以及任何未解决的矛盾——包括用户选择不修复的任何本地化问题，按字符串键列出。

裁决：**COMPLETE** — 叙事内容已交付。

如果 ND-CONSISTENCY 回答 NOT ASSESSED 且该结果被带入报告（Phase 4），裁决须说明这一点——绝不能是单纯的 COMPLETE：

裁决：**COMPLETE — consistency NOT ASSESSED ([input])** — 叙事内容已交付；一致性评审因缺少 [input] 而无法运行。

如果流水线因依赖未解决而停止（例如设定矛盾或缺失的前置条件未被用户解决）：

裁决：**BLOCKED** — [reason]

## Next Steps

- 对叙事文档运行 `/design-review` 以进行一致性验证。
- 在对话定稿后运行 `/localize extract` 以提取新字符串用于翻译。
- 运行 `/dev-story` 以在引擎中实现对话触发器和叙事事件。
