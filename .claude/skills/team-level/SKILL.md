---
name: team-level
description: "Orchestrate the level team — level-designer, narrative-director, world-builder, art-director, systems-designer, qa-tester — for complete area creation."
argument-hint: "[level name or area to design] [--review full|lean|solo]"
user-invocable: true
allowed-tools: Read, Glob, Grep, Write, Edit, Agent, AskUserQuestion, TaskCreate, TaskGet, TaskList, TaskUpdate, Bash(bash "*/.claude/skills/team-level/../../hooks/yaml-helper.sh" resolve_config *)
model: sonnet
---

# Team Level

如果未提供参数，则输出使用说明并退出，不启动任何智能体，也不读取任何设计文件：
> 用法：`/team-level [level name or area to design] [--review full|lean|solo]` — 指定要设计的关卡或区域（例如 `forest temple`、`tutorial village`、`final boss arena`）。此处不要使用 `AskUserQuestion`；直接输出该说明。

当此技能被调用时：

**决策点：** 在每个步骤转换处，使用 `AskUserQuestion` 将子智能体的提案作为可选项呈现给用户。在对话中写出该智能体的完整分析，然后用简洁的标签记录决策。在 `collaborative` 模式下，用户必须批准后才能进入下一步。在 `guided` 模式下，除非某一步为 BLOCKED，否则流水线会自动推进；在 `autonomous` 模式下，流水线端到端运行，并通过 `log_decision` 记录每一步的结果。属于 `automation_always_ask` 类别（`is_always_ask_category` 辅助函数）的决策无论何种模式都会提示。参见 `.claude/docs/automation-modes.md`。

## Phase 0: Resolve Config

!`bash "${CLAUDE_SKILL_DIR}/../../hooks/yaml-helper.sh" resolve_config --keys review_mode,automation,team.size`

以上为解析结果——直接使用；`--review` 会覆盖 `review_mode`。若无输出块 → 使用 `.claude/docs/config-resolution.md` 中的默认值。

`review_mode` 设定总监门禁的深度，而本流水线没有总监门禁：在任何 `review_mode` 下，以下任何阶段都不会启动 CD-、TD-、PR- 或 AD-PHASE-GATE。它的阶段门禁是流水线自身的决策点（定义见下方 `team.size`），在这些决策点上工作的智能体是团队成员，而非总监门禁。

`automation` 驱动上文的决策点说明。关于每种模式如何改变流水线行为，参见上文的决策点说明以及 `.claude/docs/automation-modes.md`。

**`team.size`**：哪些智能体处于活动状态（与 review_mode 的门禁深度和工作流文档正交）。
- **`individual`**（默认）：仅 `level-designer`。其他智能体通过 level-designer 咨询，不单独启动。
- **`small`**：+ `systems-designer` + `art-director` + `qa-tester`。
- **`studio`**：+ `narrative-director` + `world-builder` + `accessibility-specialist`（即文档中描述的完整流水线）。
在 `individual` 下需要非核心智能体时，会通过最近的活动核心智能体转达，并附一条信息性说明。**“阶段门禁”指本流水线自身列出的、以 `AskUserQuestion` 决策点结束的任何阶段**——即上文决策点下的转换，或下方流水线中写明的 **Gate** 步骤——**无论 `automation` 模式为何。** `guided` 和 `autonomous` 改变的是门禁如何通过（自动推进，或用 `log_decision` 记录），而不是它是否为门禁，因此下方的有界例外条件 (3) 在任何模式下都成立。被限制为“仅阶段门禁”的智能体只在这些点启动，不在其他点启动。这种活动集范围界定适用于下方整个流水线：任何阶段若点名了活动集之外的智能体，都会通过最近的核心智能体转达，而不是启动它。

**在 Step 1 之前宣布活动集——绝不能让这种收缩悄无声息。**
在启动任何东西之前，用一行说明本次运行实际会启动哪些智能体，以及下方流水线点名但在解析出的 `team.size` 下**不会**启动哪些智能体。例如：

> `Active set (team.size: <resolved>): <the agents listed for that size above>.`
> `Not spawned this run: <every other agent this pipeline names> — consulted`
> `through <nearest active core agent>. Raise team.size (or modes.rigor) to widen.`

请直接根据上方的 `team.size` 列表和本文件自身流水线点名的智能体来填写——不要照抄示例。两个集合因编排器而异。

下方流水线读起来像是多智能体扇出，而在随附的默认配置下它只是一两个智能体——`team-release` 点名十个却只运行一个，`team-narrative` 在五个阶段中点名六个却只运行 `writer` 一个。**这种收缩是正确的**：`team.size` 以严谨度为先，而窄默认值是 token 杠杆。如果不说明这一点，读者就无法区分一次正确收缩的运行与一条损坏的流水线，而且上文“通过最近的核心智能体转达并附信息性说明”的逐智能体规则只在路由时触发，从不说明整次运行的形态。

这与本文件其他地方关于跳过检查的报告规则相同：**一个被强制执行却从未被呈现的约束，对阅读输出的人来说，与从未被执行的约束无法区分。**

1. **读取参数**以获取目标关卡或区域（例如 `tutorial`、`forest dungeon`、`hub town`、`final boss arena`）。

2. **收集上下文**（按章节读取每份设计文档：用 Grep 工具以内容模式、模式 `^#` 找到所需标题，再用 offset 和 limit 读取这些范围）：
   - 读取 `design/gdd/game-concept.md` 中的游戏概念——或 `design/game-brief.md`，即在 `rigor: minimal` 下替代它的一页简报——若其中任一存在
   - 读取 `design/gdd/game-pillars.md` 中的游戏支柱
   - 读取 `design/levels/` 中现有的关卡文档
   - 读取 `design/narrative/` 中相关的叙事文档
   - 读取该区域所属地区/阵营的世界构建文档

## How to Delegate

使用 `Agent` 工具将每位团队成员作为子智能体启动：
- `subagent_type: narrative-director` — 叙事目的、角色、情感弧线
- `subagent_type: world-builder` — 背景设定上下文、环境叙事、世界规则
- `subagent_type: level-designer` — 空间布局、节奏、遭遇、导航
- `subagent_type: systems-designer` — 敌人构成、掉落表、难度平衡
- `subagent_type: art-director` — 视觉主题、色彩调色板、光照、资产需求
- `subagent_type: accessibility-specialist` — 导航清晰度、色盲安全性、认知负荷
- `subagent_type: qa-tester` — 测试用例、边界测试、试玩检查清单

**为每个智能体提供简报——不要倾倒上下文。** 只读取共享输入**一次**，并内联传递一份提炼后的简报：每个智能体实际需要的那几行，绝不要为已经读过的文档传文件路径（拿到路径的智能体会重新读取整个文件）。只有在你尚未读过、且只有该智能体需要的文档时，才传路径。

**在每个智能体提示词末尾加上返回契约：**“将你的完整输出写入 `[path]`——该指定路径即你在下方有界例外下的写入授权，因此无需单独审批提示即可写入。仅返回 (1) 写入的路径，(2) 不超过 5 条要点的决策摘要，(3) 任何 BLOCKED/CONCERNS 项，每项一行。不要复述你读过的文档。”没有它，智能体会把它读过的所有内容都返回本会话。

**用真实路径替换 `[path]`。** 工作产物放在 `production/levels/[level-name]/` 下，按下方“Save to”步骤中的方式转为 slug。每个智能体一个文件，因此并行步骤绝不会共用同一个文件：

| 步骤 / 智能体 | 写入到 |
|---|---|
| 1 narrative-director | `production/levels/[level-name]/narrative.md` |
| 1 world-builder | `production/levels/[level-name]/lore.md` |
| 1 art-director | `production/levels/[level-name]/visual-direction.md` |
| 2 level-designer | `production/levels/[level-name]/layout.md` |
| 3 systems-designer | `production/levels/[level-name]/systems.md` |
| 4 art-director | `production/levels/[level-name]/production-concepts.md` |
| 4 accessibility-specialist | `production/levels/[level-name]/accessibility.md` |
| 5 qa-tester | `production/qa/test-cases/[level-name]-cases.md` — 测试用例、边界情况、试玩检查清单、验收标准 |

这些是工作草稿；持久记录是你从中汇编出的关卡设计文档（`design/levels/[level-name].md`）。

> **为什么这不违反协作协议。** `CLAUDE.md` 要求智能体在 Write/Edit 之前询问“May I write this to [filepath]?”。此处启动的子智能体**不**询问就写入，这是有意为之的有界例外，而非疏忽——与已为 `consistency-check` 追加到 `active.md` 所做的决定相同。该例外仅在以下三点全部成立时适用：(1) 路径是**你**在提示词中指定的，因此用户批准该阶段时也批准了目标位置；(2) 它是 `production/`、`docs/` 或 `tests/` 下的新产物，绝不是对现有源码或配置的编辑；(3) 产生它的阶段本身在流水线推进前由 `AskUserQuestion` 门禁把关。超出这三点，智能体必须询问。**不要通过为每个子智能体单独询问来“修复”这一点**——每个阶段每个智能体一次提示会让编排器无法使用，这正是该例外存在的原因。

3. **按顺序编排关卡设计团队**：

### Step 1: Narrative + Visual Direction (narrative-director + world-builder + art-director, parallel)

同时启动全部三个智能体——在等待任何结果之前发出全部三个 `Agent` 调用。

启动 `narrative-director` 智能体以：
- 定义该区域的叙事目的（这里发生哪些故事节拍？）
- 确定关键角色、对话触发点和背景设定元素
- 明确情感弧线（玩家进入时、过程中、离开时应有何感受？）

启动 `world-builder` 智能体以：
- 提供该区域的背景设定上下文（历史、阵营存在、生态）
- 定义环境叙事机会
- 明确任何影响该区域玩法的世界规则

启动 `art-director` 智能体以：
- 确立该区域的视觉主题目标——这些是布局的**输入**，而非其输出
- 定义该区域的色温和光照氛围（它与相邻区域有何不同？）
- 明确形状语言方向（棱角分明的堡垒？有机的洞穴？衰败的宏伟？）
- 命名将引导玩家定位的主要视觉地标
- 若 `design/art/art-bible.md` 存在则读取它——将所有方向锚定在既定的美术圣经中。按章节读取：用 Grep 工具（模式 `^#`，内容模式）找到所需标题，再用 offset 和 limit 读取这些范围。

**Step 1 中 art-director 的视觉目标必须在 Step 2 中作为明确约束传递给 level-designer。** 布局决策发生在视觉方向之内，而非之前。

**Gate**：使用 `AskUserQuestion` 呈现 Step 1 的全部三项输出（叙事简报、背景设定基础、视觉方向目标），并在进入 Step 2 前确认。

### Step 2: Layout and Encounter Design (level-designer)
以完整的 Step 1 输出作为上下文启动 `level-designer` 智能体：
- 叙事简报（来自 narrative-director）
- 背景设定基础（来自 world-builder）
- **视觉方向目标（来自 art-director）**——布局必须符合这些目标，而非与之矛盾

level-designer 应：
- 设计空间布局（关键路径、可选路径、秘密）——确保主要路线与 Step 1 的视觉地标目标一致
- 定义节奏曲线（紧张峰值、休息区、探索区）——与 narrative-director 的情感弧线协调
- 放置遭遇并设计难度递进
- 设计环境谜题或导航挑战
- 定义用于寻路的地标和兴趣点——这些必须与 art-director 指定的视觉地标一致
- 明确入口/出口点以及与相邻区域的连接

**相邻区域依赖检查**：布局产出后，检查 `design/levels/` 中 level-designer 引用的每个相邻区域。若任何被引用区域的 `.md` 文件不存在，则指出该缺口：
> “Level references [area-name] as an adjacent area but `design/levels/[area-name].md` does not exist.”

使用 `AskUserQuestion` 提供选项：
- (a) 以占位引用继续——在关卡文档中将该连接标记为 UNRESOLVED，并在摘要报告的开放跨关卡依赖部分列出
- (b) 暂停并先运行 `/team-level [area-name]` 以建立该区域

不要为缺失的相邻区域编造内容。

**Gate**：使用 `AskUserQuestion` 呈现 Step 2 布局（包括任何未解决的相邻区域依赖），并在进入 Step 3 前确认。

### Step 3: Systems Integration (systems-designer)
启动 `systems-designer` 智能体以：
- 明确敌人构成和遭遇公式
- 定义掉落表和奖励放置
- 相对于预期玩家等级/装备平衡难度
- 设计任何区域专属机制或环境危害
- 明确资源分布（生命拾取物、存档点、商店）

**Gate**：使用 `AskUserQuestion` 呈现 Step 3 输出，并在进入 Step 4 前确认。

### Step 4: Production Concepts + Accessibility (art-director + accessibility-specialist, parallel)

**注意**：art-director 的方向性工作（视觉主题、色彩目标、氛围）已在 Step 1 完成。本轮是位置专属的制作概念——给定最终布局，每个具体空间看起来是什么样？

以 Step 2 的最终布局启动 `art-director` 智能体：
- 为关键空间（入口、关键遭遇区、地标、出口）产出位置专属的概念规格
- 明确哪些美术资产是该区域独有的，哪些来自全局池共享
- 为每个关键空间定义视线和光照设置（现在这些由布局决定，而非方向性）
- 明确该区域布局专属的 VFX 需求（天气体积、粒子、大气效果）
- 标记任何布局与 Step 1 目标产生视觉方向冲突的位置——将其作为制作风险指出

并行启动 `accessibility-specialist` 智能体以：
- 审查关卡布局的导航清晰度（玩家能否不依赖颜色而自我定位？）
- 检查关键路径的标识是否在颜色之外还使用了形状/图标/声音线索
- 审查任何谜题机制的认知负荷——标记任何需要同时保持超过 3 个状态的内容
- 检查关键玩法区域对色盲玩家是否有足够对比度
- 输出：带严重程度（BLOCKING / RECOMMENDED / NICE TO HAVE）的无障碍问题列表

等待两个智能体都返回后再继续。

**Gate**：使用 `AskUserQuestion` 呈现 Step 4 的两项结果。若 accessibility-specialist 返回任何 BLOCKING 问题，突出显示并提供：
- (a) 返回 level-designer 和 art-director，在 Step 5 之前重新设计被标记的元素
- (b) 将其记录为已知无障碍缺口，并在最终报告中明确记录该问题后进入 Step 5

在用户确认任何 BLOCKING 无障碍问题之前，不要进入 Step 5。

### Step 5: QA Planning (qa-tester)
启动 `qa-tester` 智能体以：
- 为关键路径编写测试用例
- 识别边界和边缘情况（序列破坏、软锁）
- 为该区域创建试玩检查清单
- 定义关卡完成的验收标准

4. **汇编关卡设计文档**，将所有团队输出合并为关卡设计模板格式。

编排器已经持有每个子智能体的输出——**自行汇编文档；不要重新启动 `level-designer` 并原样重发所有输出。** 第二次启动要付出新智能体的开销，还要完整重传编排器已经拥有的上下文，只为搬运它已经持有的文本。汇编为关卡设计模板格式后，通过 `AskUserQuestion` 直接询问用户：“May I write the compiled level design to `design/levels/[level-name].md`?”获得批准后写入。

5. **保存到** `design/levels/[level-name].md`，在该批准之后。
   `[level-name]` 是参数转为 slug 后的形式——小写、空格 → 连字符（`forest dungeon` → `forest-dungeon.md`）——相邻区域检查中的 `[area-name]` 也以同样方式转为 slug。

6. **输出摘要**，包含：区域概览、遭遇数量、预估资产列表、叙事节拍、任何跨团队依赖或开放问题、开放跨关卡依赖（被引用但尚未设计的相邻区域，每个标记为 UNRESOLVED），以及带解决状态的无障碍问题。

## File Write Protocol

每个智能体的产物（叙事文档、测试检查清单）由产出它们的子智能体写入，依据上文“Why this does not violate the Collaboration Protocol”中记录的有界例外——路径是你指定的，产物是 `production/`、`docs/` 或 `tests/` 下的新文件，且该阶段由 `AskUserQuestion` 门禁把关。在这些边界内，子智能体**不**在每次写入时提示；超出边界则必须询问。**唯一的例外是最终汇编的关卡设计文档**：编排器已经持有每个输入，因此它在自己的“May I write …?”提示（Step 4）之后自行汇编并写入该文件——仅为写入编排器已经持有的文本而重新启动智能体纯属额外开销。

结论：**COMPLETE** — 已产出关卡设计文档并汇编所有团队输出。
结论：**BLOCKED** — 一个或多个智能体被阻塞，或某个智能体被跳过（`.claude/docs/error-recovery-protocol.md` 第 5 步）；已产出部分报告并列出未解决项。

## Next Steps

- 运行 `/design-review design/levels/[level-name].md` 以验证已完成的关卡设计文档。
- 设计获批后，运行 `/dev-story` 以实现关卡内容。
- 运行 `/qa-plan` 以生成本关卡的 QA 测试计划。

## Error Recovery Protocol

**首先，验证产物。** 若返回契约指定了路径，在将该阶段视为完成之前检查该路径是否存在——**一个不在磁盘上的指定产物就是失败的阶段，无论回复读起来多么流畅。** 智能体可能耗尽整个阶段并返回一段看似合理的前言却什么都没写，这既不是 BLOCKED，也不是错误，也不是“无法完成”，因此下方的触发器永远不会触发。请点名未满足的契约并恢复它；上下文通常仍在。

若任何已启动的智能体返回 BLOCKED、出错或无法完成：**立即指出，不要越过它阻塞的依赖继续推进，并始终产出部分报告。** 被跳过智能体的章节保持为具名缺口——绝不要用你自己的内容填充它。完整流程：`.claude/docs/error-recovery-protocol.md`。

常见阻塞：
- 输入文件缺失（未找到故事、GDD 缺失）→ 重定向到创建它的技能
- ADR 状态为 Proposed → 不要实现；一旦决定，用 `/architecture-decision accept ADR-NNNN` 接受它
- 范围过大 → 通过 `/create-stories` 拆分为两个故事
- ADR 与故事之间指令冲突 → 指出冲突，不要猜测
