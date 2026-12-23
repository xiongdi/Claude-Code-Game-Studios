---
name: team-audio
description: "Orchestrate the audio team — audio-director, sound-designer, technical-artist, gameplay-programmer — direction through implementation."
argument-hint: "[feature or area to design audio for] [--review full|lean|solo]"
user-invocable: true
allowed-tools: Read, Glob, Grep, Write, Edit, Agent, AskUserQuestion, TaskCreate, TaskGet, TaskList, TaskUpdate, Bash(bash "*/.claude/skills/team-audio/../../hooks/yaml-helper.sh" resolve_config *)
model: sonnet
---

# Team Audio

如果未提供参数，则输出用法指引并退出，不启动任何 agent：
> 用法：`/team-audio [feature or area to design audio for] [--review full|lean|solo]` — 指定要为其设计音频的功能或区域（例如 `combat`、`main menu`、`forest biome`、`boss encounter`）。此处不要使用 `AskUserQuestion`；直接输出指引。

当此技能带参数被调用时，通过结构化流水线编排音频团队。

**决策点：** 在每个步骤转换处，使用 `AskUserQuestion` 将子 agent 的提案作为可选项呈现给用户。在对话中写出 agent 的完整分析，然后用简洁的标签记录决策。
在 `collaborative` 模式下，用户必须在进入下一步之前批准。
在 `guided` 模式下，除非某一步为 BLOCKED，否则流水线自动推进；
在 `autonomous` 模式下，它端到端运行，并通过 `log_decision` 记录每一步的结果。属于 `automation_always_ask` 类别（`is_always_ask_category` 辅助函数）的决策无论何种模式都会提示。参见 `.claude/docs/automation-modes.md`。

## Phase 0: Resolve Config

!`bash "${CLAUDE_SKILL_DIR}/../../hooks/yaml-helper.sh" resolve_config --keys review_mode,automation,team.size`

以上为解析结果——直接使用；`--review` 会覆盖 `review_mode`。若无输出块 → 使用 `.claude/docs/config-resolution.md` 中的默认值。

`review_mode` 设定 director gate 的深度，而本流水线没有 director gate：
在任意 `review_mode` 下，以下任何阶段都不会启动 CD-、TD-、PR- 或 AD-PHASE-GATE。它的
阶段门是流水线自身的决策点（定义于下方 `team.size` 之下），在这些决策点上工作的 agent 是团队成员，而非 director gate。

`automation` 驱动上方的决策点说明。关于每种模式如何改变流水线行为，参见上方的决策点说明以及
`.claude/docs/automation-modes.md`。

**`team.size`**：哪些 agent 处于活动状态（与 review_mode 的门深度和工作流文档正交）。
- **`individual`**（默认）：仅 `sound-designer`。其他 agent 通过 sound-designer 咨询，不单独启动。
- **`small`**：+ `audio-director` + `technical-artist` + `gameplay-programmer`。
- **`studio`**：+ `accessibility-specialist` + 主引擎专家（即文档中描述的完整流水线）。
在 `individual` 下需要非核心 agent 时，会通过最近的活动核心 agent 路由，并附上一条信息性说明。**“阶段门”指本流水线自身列出的、以 `AskUserQuestion` 决策点结束的任何阶段**——即上方决策点下的转换，或下方流水线中写明的 **Gate** 步骤——**无论 `automation` 模式为何。** `guided` 和 `autonomous` 改变的是门如何通过（自动推进，或用 `log_decision` 记录），而不是它是否为门，因此下方的有界例外条件 (3) 在任何模式下都成立。被限制为“仅阶段门”的 agent 只在这些点被启动，其他点不启动。此活动集范围界定贯穿下方整个流水线：任何阶段若点名了活动集之外的 agent，都会通过最近的核心 agent 路由，而不是启动它。

**在 Step 1 之前宣布活动集——绝不要让这种收缩悄无声息。**
在启动任何东西之前，用一行说明本次运行实际会启动哪些 agent，以及下方流水线点名但在解析出的
`team.size` 下**不会**启动哪些 agent。例如：

> `Active set (team.size: <resolved>): <the agents listed for that size above>.`
> `Not spawned this run: <every other agent this pipeline names> — consulted`
> `through <nearest active core agent>. Raise team.size (or modes.rigor) to widen.`

请直接根据上方 `team.size` 列表以及本文件自身流水线点名的 agent 来填写——不要照抄示例。两个集合因编排器而异。

下方流水线读起来像是多 agent 扇出，而在出厂默认设置下它只是一个或两个 agent——`team-release` 点名十个却只运行一个，`team-narrative` 在五个阶段中点名六个却只运行 `writer`。**这种收缩是正确的**：
`team.size` 以严谨度为前置，而窄默认值是 token 杠杆。
如果不说明这一点，读者就无法
区分一次正确收缩的运行与一条损坏的流水线，而且上方按 agent 的
“通过最近的核心 agent 路由并附信息性说明”规则在路由时触发，从不说明整个运行的形态。

这与本文件其他地方关于跳过检查的报告规则相同：**一个被强制执行却从未被呈现的约束，对阅读输出的人而言，与从未被执行的约束无法区分。**

1. **读取参数**，获取目标功能或区域（例如 `combat`、
   `main menu`、`forest biome`、`boss encounter`）。

2. **收集上下文**：
   - 按章节读取 `design/gdd/` 中与该功能相关的设计文档：用 Grep 工具查找所需标题（模式 `^#`，内容模式），并用 offset 和 limit 读取这些范围
   - 如果存在 `design/audio/sound-bible.md`，则读取它。如果只有
     `design/gdd/sound-bible.md` 存在（早期版本放置的位置），则读取它并建议将其移至 `design/audio/`——在 `design/gdd/` 中，GDD 检查会把每个文件都计为一个系统 GDD。如果两者都不存在，
     用一行说明——"No sound bible at `design/audio/sound-bible.md`; audio
     direction starts from the GDDs alone"——以便该缺口在输出中可见。
     将这一缺口向前传递：在 audio-director 的 Step 1 简报中说明，并在 Next Steps 中建议创建 sound bible。
   - 读取 `assets/audio/` 中现有的音频资源列表
   - 读取该区域现有的任何声音设计文档

## How to Delegate

使用 `Agent` 工具将每位团队成员作为子 agent 启动：
- `subagent_type: audio-director` — 声音身份、情感基调、音频调色板
- `subagent_type: sound-designer` — SFX 规格、音频事件、混音分组
- `subagent_type: accessibility-specialist` — 关键音频的视觉替代方案与字幕、听觉敏感性
- `subagent_type: technical-artist` — 音频中间件、总线结构、内存预算
- `subagent_type: [primary engine specialist]` — 验证引擎的音频集成模式
- `subagent_type: gameplay-programmer` — 音频管理器、玩法触发器、自适应音乐

**为每个 agent 写简报——不要倾倒上下文。** 只读取共享输入**一次**，并内联传递精炼后的简报：只包含每个 agent 实际需要的行，绝不要为你已经读过的文档传递文件路径（拿到路径的 agent 会重新读取整个文件）。只为你尚未读过且只有该 agent 需要的文档传递路径。

**在每个 agent 提示词末尾附上返回契约：** "Write your full output to `[path]` — that named path is your write authorisation under the bounded exception below, so write it without a separate approval prompt. Return **only** (1) the path written, (2) a ≤5-bullet summary of decisions, (3) any BLOCKED/CONCERNS items, one line each. Do not restate the documents you read." 没有它，agent 会把读过的所有内容都返回本会话。**实现文件是例外：** 编写代码或资源的 agent 首先返回它将创建或更改的文件，其返回契约只有在你就该集合询问过一次且用户同意之后（File Write Protocol）才点名这些文件——是那个答复，而非有界例外，授权这些写入。

**用真实路径替换 `[path]`。** 工作产物放在
`production/audio/[feature]/` 下，其中 `[feature]` 是参数转换成的 slug——
小写，空格 → 连字符（`boss encounter` → `boss-encounter`），与
"Save to" 步骤使用相同的 slug。每个 agent 一个文件，因此并行步骤绝不会共享同一个文件：

| 步骤 / agent | 写入到 |
|---|---|
| 1 audio-director | `production/audio/[feature]/direction.md` |
| 2 sound-designer | `production/audio/[feature]/sfx-spec.md` |
| 2 accessibility-specialist | `production/audio/[feature]/accessibility.md` |
| 3 technical-artist | `production/audio/[feature]/integration-plan.md` |
| 3 engine specialist | `production/audio/[feature]/engine-notes.md` |
| 4 gameplay-programmer | 代码根目录和引擎的测试根目录——即那一次实现请求所列出的文件（File Write Protocol），在有界例外之外 |

这些是工作草稿；持久记录是你从它们编译出的音频设计文档。

> **为什么这不违反协作协议。** `CLAUDE.md` 要求 agent 在 Write/Edit 之前询问 "May I write this to [filepath]?"。此处启动的子 agent 写入时**不**询问，这是有意为之的有界例外，而非疏忽——与已为 `consistency-check` 追加到 `active.md` 所做的决定相同。该例外仅在以下三项全部成立时成立：(1) 路径是**你**在提示词中点名的，因此用户在批准该阶段时也批准了目标位置；(2) 它是 `production/`、`docs/` 或 `tests/` 下的新产物，绝不是对现有源码或配置的编辑；(3) 产生它的阶段本身在流水线推进前由 `AskUserQuestion` 把关。在这三项之外，agent 必须询问。**不要通过为每个子 agent 单独询问来“修复”这一点**——每个阶段每个 agent 一次提示会让编排器无法使用，这正是该例外存在的原因。

3. **按顺序编排音频团队**：

### Step 1: Audio Direction (audio-director)
启动 `audio-director` agent 以：
- 定义该功能/区域的声音身份
- 指定情感基调和音频调色板
- 设定音乐方向（自适应层、分轨、过渡）
- 定义音频优先级和混音目标
- 建立任何自适应音频规则（战斗强度、探索、紧张感）

### Step 2: Sound Design and Audio Accessibility (parallel)
启动 `sound-designer` agent 以：
- 为每个音频事件创建详细的 SFX 规格
- 定义声音类别（环境、UI、玩法、音乐、对话）
- 指定每个声音的参数（音量范围、音高变化、衰减）
- 规划带触发条件的音频事件列表
- 定义混音分组和闪避规则

并行启动 `accessibility-specialist` agent 以：
- 识别哪些音频事件承载关键玩法信息（受到伤害、附近有敌人、目标完成），并需要为听障玩家提供视觉替代方案
- 指定字幕要求：哪些音频事件需要字幕、文本格式、屏幕显示时长
- 检查没有任何玩法状态仅通过音频传达（所有都必须有视觉回退）
- 审查音频事件列表，找出任何可能给听觉敏感玩家造成问题的项（高频警报、突然的响亮事件）
- 输出：整合进音频事件规格的音频无障碍要求列表

没有视觉提示或字幕的玩法关键音频事件在报告中标记为
**BLOCKING**，而非建议性。在用户解决它或在 Step 2 决策点明确接受它之前，Step 3 不会开始；该决策点提供修复方案（视觉提示、字幕或触觉回退）和停止选项；被接受的缺口会列在摘要的未决问题中。

### Step 3: Technical Implementation (parallel)
启动 `technical-artist` agent 以：
- 设计音频中间件集成（Wwise/FMOD/原生）
- 定义音频总线结构和路由
- 指定各平台音频资源的内存预算
- 规划流式与预加载资源策略
- 设计任何音频响应式视觉效果

并行启动**主引擎专家**（`<engine>-specialist`，由 `engine.name` 推导——Godot→`godot-specialist`，Unity→`unity-specialist`，Unreal→`unreal-specialist`，Web→`lead-programmer`；回退到 `.claude/docs/technical-preferences.md` 中 `## Engine Specialists` 的 Primary 行）以验证集成方案：
- 所提议的音频中间件集成对该引擎是否地道？（例如 Godot 内置 AudioStreamPlayer 与 FMOD、Unity 的 Audio Mixer 与 Wwise、Unreal 的 MetaSounds 与 FMOD）
- 是否有应使用的引擎特定音频节点/组件模式？
- 固定引擎版本中是否有影响集成方案的已知音频系统变更？
- 输出：与 technical-artist 的方案合并的引擎音频集成说明

如果未配置引擎，则跳过专家启动。**在本次运行的输出中记录 ``Engine validation: NOT ASSESSED — no engine configured (`engine.name` unset in `project.yaml`)``。** 一个什么都不说的跳过检查，与一个通过的检查无法区分；读者无法得知从未寻求过引擎指导。

### Step 4: Code Integration (gameplay-programmer)
启动 `gameplay-programmer` agent 以：
- 实现音频管理器系统或审查现有系统
- 将音频事件连接到玩法触发器
- 实现自适应音乐系统（若已指定）
- 设置音频遮挡/混响区域
- 为音频事件触发器编写单元测试

4. **编译音频设计文档**，合并所有团队输出。

5. **保存到** `design/audio/audio-[feature].md`——**但先询问。** `design/` 不在
   有界写入例外覆盖的三个目录（`production/`、`docs/`、`tests/`）之内，因此拿到此路径的子 agent 必须
   提示。不要
   通过扩大例外来解决。相反，遵循 `team-level` 使用的相同模式：**你**已经持有每个子 agent 的输出，因此自己编译
   文档，并通过 `AskUserQuestion` 直接询问——"May I write the
   audio design to `design/audio/audio-[feature].md`?"——然后在批准后写入。子 agent 的工作产物留在 `production/` 下，例外确实覆盖那里。

   注意：如果 `design/audio/` 不存在，写入该文件会创建它。

6. **输出摘要**，包含：音频事件数量、估计资源数量、
   实现任务，以及团队成员之间的任何未决问题。

Verdict: **COMPLETE** — 已生成音频设计文档，团队流水线完成。

如果引擎验证被跳过（未配置引擎），则 verdict 会说明这一点——绝不要给出单纯的 COMPLETE：

Verdict: **COMPLETE — engine validation NOT ASSESSED ([reason])** — 已生成音频设计文档；引擎专家从未审查集成方案。

如果流水线因依赖未解决而停止（例如关键无障碍缺口或缺失的 GDD 未被用户解决）：

Verdict: **BLOCKED** — [reason]

## File Write Protocol

每个 agent 的产物（SFX 规格、集成方案）由产生它们的子 agent 写入，依据上方 "Why
this does not violate the Collaboration Protocol" 下记录的有界例外——路径是你点名的，产物是 `production/`、`docs/` 或 `tests/` 下的新文件，且该阶段由 `AskUserQuestion` 把关。在这些边界内，子 agent **不会**每次写入都提示；在边界外它必须询问。**实现文件**——gameplay-programmer 的音频集成代码、代码根目录或 `assets/` 下的任何内容——在这些边界之外：agent 返回它将创建或更改的文件，你一次性询问该集合，它在得到同意后写入。**唯一的例外是最终编译的音频设计文档**：编排器已经持有每个输入，因此它在自己的 "May I write …?" 提示之后自行编译并写入 `design/audio/audio-[feature].md`（即上方的 "Save to" 步骤）。

## Next Steps

- 在实现开始前与 audio-director 一起审查音频设计文档。
- 设计获批后，使用 `/dev-story` 实现音频管理器和事件系统。
- 音频资源创建后运行 `/asset-audit`，以验证命名和格式合规性。
- 如果没有 sound bible，在下一次音频处理之前创建一个：请
  `audio-director` agent 根据 `.claude/docs/templates/sound-bible.md` 起草 `design/audio/sound-bible.md`，从本次运行的 Step 1
  方向开始（它在写入 `design/` 之前会询问）。

## Error Recovery Protocol

**首先，验证产物。** 如果返回契约点名了路径，在将该阶段视为完成之前检查该路径是否存在——**一个被点名却不在磁盘上的产物就是失败的阶段，无论回复读起来多么流畅。** agent 可能耗尽整个阶段并返回一段看似合理的前言却什么都没写，这既不是 BLOCKED 也不是错误也不是“无法完成”，因此下方的触发器永远不会触发。以点名未满足的契约来恢复它；上下文通常还在。

如果任何被启动的 agent 返回 BLOCKED、错误或无法完成：**立即呈现它，不要越过它所阻塞的依赖继续推进，并始终生成部分报告。** 被跳过的 agent 的章节保持为具名缺口——绝不要用你自己的内容填充它。完整流程：`.claude/docs/error-recovery-protocol.md`。

常见阻塞项：
- 输入文件缺失（未找到故事、GDD 缺失）→ 重定向到创建它的技能
- ADR 状态为 Proposed → 不要实现；一旦决定，用 `/architecture-decision accept ADR-NNNN` 接受它
- 范围过大 → 通过 `/create-stories` 拆分为两个故事
- ADR 与故事之间的指令冲突 → 呈现冲突，不要猜测
