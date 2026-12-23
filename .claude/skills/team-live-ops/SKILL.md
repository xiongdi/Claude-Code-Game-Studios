---
name: team-live-ops
description: "Orchestrate the live-ops team — live-ops-designer, economy-designer, analytics-engineer, community-manager, writer — for a season or live event."
argument-hint: "[season name or event description] [--review full|lean|solo]"
user-invocable: true
allowed-tools: Read, Glob, Grep, Write, Edit, Agent, AskUserQuestion, TaskCreate, TaskGet, TaskList, TaskUpdate, Bash(bash "*/.claude/skills/team-live-ops/../../hooks/yaml-helper.sh" resolve_config *)
model: sonnet
---
# Team Live Ops

**参数检查：** 如果未提供赛季名称或活动描述，输出：
> "用法：`/team-live-ops [赛季名称或活动描述] [--review full|lean|solo]` — 请提供要规划的赛季或线上活动的名称或描述。"
然后立即停止，不生成任何子代理，也不读取任何文件。

当此技能以有效参数被调用时，通过结构化的规划流水线来编排 live-ops 团队。

**决策点：** 在每个阶段转换时，使用 `AskUserQuestion` 将子代理的提案作为可选项呈现给用户。在对话中写出代理的完整分析，然后用简洁的标签记录决策。
在 `collaborative` 模式下，用户必须在进入下一阶段前批准。
在 `guided` 模式下，流水线会自动推进，除非某个阶段处于 BLOCKED 状态；
在 `autonomous` 模式下，流水线端到端运行，并通过 `log_decision` 记录每个阶段的结果。属于 `automation_always_ask` 类别（`is_always_ask_category` 辅助函数）的决策无论何种模式都会提示。参见 `.claude/docs/automation-modes.md`。

## Phase 0: Resolve Config

!`bash "${CLAUDE_SKILL_DIR}/../../hooks/yaml-helper.sh" resolve_config --keys review_mode,automation,team.size,workflow`

已在上面解析——按原样使用；`--review` 会覆盖 `review_mode`。无输出块 → 使用 `.claude/docs/config-resolution.md` 中的默认值。

`review_mode` 设定导演关卡（director-gate）的深度，而本流水线没有导演关卡：
无论 `review_mode` 为何，下面没有任何阶段会生成 CD-、TD-、PR- 或 AD-PHASE-GATE。它的阶段关卡是流水线自身的决策点（定义见下方 `team.size`），在这些决策点上工作的代理是团队成员，而不是导演关卡。

`automation` 驱动上方的决策点说明。关于每种模式如何改变流水线行为，参见上方的决策点说明以及 `.claude/docs/automation-modes.md`。

**`team.size`**：哪些代理处于活跃状态（与 review_mode 的关卡深度和 workflow 文档相互正交）。
- **`individual`**（默认）：`live-ops-designer` + `economy-designer`。其他代理通过这两个代理进行咨询，不单独生成。
- **`small`**：+ `analytics-engineer` + `community-manager`。
- **`studio`**：+ `writer` + `narrative-director`（即文档中描述的完整流水线）。
在 `individual` 下需要某个非核心代理时，会通过最近的核心代理进行路由，并附带一条信息性说明。**"阶段关卡"指的是任何以本流水线自身列出的 `AskUserQuestion` 决策点结尾的阶段**——即上方决策点下的转换，或下方流水线中写明的 **Gate** 步骤——**无论 `automation` 模式为何。** `guided` 和 `autonomous` 改变的是关卡如何通过（自动推进，或用 `log_decision` 记录），而不是它是否为关卡，因此下方的有界例外条件 (3) 在任何模式下都成立。被限制为"仅限阶段关卡"的代理只会在这些点被生成，不会在其他地方生成。这种活跃集范围界定适用于下方整个流水线：任何阶段若点名了活跃集之外的代理，都会通过最近的核心代理进行路由，而不是生成该代理。

**在 Phase 1 之前宣布活跃集——绝不要让这种收缩悄无声息。**
在生成任何内容之前，用一行说明本次运行实际会生成哪些代理，以及下方流水线点名但在已解析的 `team.size` 下**不会**生成哪些代理。例如：

> `Active set (team.size: <resolved>): <the agents listed for that size above>.`
> `Not spawned this run: <every other agent this pipeline names> — consulted`
> `through <nearest active core agent>. Raise team.size (or modes.rigor) to widen.`

请直接根据上方的 `team.size` 列表和本文件自身流水线点名的代理来填写——不要照抄示例。每个编排器的这两个集合都不同。

下方流水线读起来像是多代理扇出，但在出厂默认设置下它只是一两个代理——`team-release` 点名十个却只运行一个，`team-narrative` 在五个阶段中点名六个却只运行 `writer` 一个。**这种收缩是正确的**：`team.size` 以严谨度为先，而窄默认值是节省 token 的杠杆。
如果不说明这一点，读者就无法区分一次正确收缩的运行和一个损坏的流水线，而上文"通过最近的核心代理进行路由并附带信息性说明"的逐代理规则只在路由时触发，从不说明整次运行的形态。

这与本文件其他地方关于跳过检查的报告规则相同：**一个被强制执行但从未被呈现的约束，对阅读输出的人而言，与一个从未被强制执行的约束无法区分。**

## Team Composition
- **live-ops-designer** — 赛季结构、活动节奏、留存机制、战斗通行证
- **economy-designer** — 线上经济平衡、商店轮换内容与价格（节奏由 live-ops-designer 设定）、货币定价、保底计时器
- **analytics-engineer** — 成功指标、A/B 测试设计、活动埋点、仪表盘规格
- **community-manager** — 面向玩家的公告、活动描述、赛季信息传达
- **narrative-director** — 赛季叙事主题、故事弧线、世界事件框架
- **writer** — 活动描述、奖励物品名称、赛季风味文本、公告文案

## How to Delegate

使用 `Agent` 工具将每位团队成员作为子代理生成：
- `subagent_type: live-ops-designer` — 赛季/活动结构与留存机制
- `subagent_type: economy-designer` — 线上经济平衡与奖励定价
- `subagent_type: analytics-engineer` — 成功指标、A/B 测试、活动埋点
- `subagent_type: community-manager` — 面向玩家的沟通与信息传达
- `subagent_type: narrative-director` — 赛季主题与叙事框架
- `subagent_type: writer` — 所有面向玩家的文本：活动描述、物品名称、文案

**为每个代理提供简报——不要倾倒上下文。** 将共享输入**读取一次**，并以内联方式传递提炼后的简报：只包含每个代理实际需要的行，绝不要为你已经读过的文档传递文件路径（拿到路径的代理会重新读取整个文件）。只有当你尚未读过某文档且只有该代理需要它时，才传递路径。

**在每个代理提示的末尾加上返回契约：** "将你的完整输出写入 `[path]`——该指定路径即你在下方有界例外下的写入授权，因此无需单独审批提示即可写入。仅返回 (1) 写入的路径，(2) 不超过 5 条要点的决策摘要，(3) 任何 BLOCKED/CONCERNS 项，每项一行。不要复述你读过的文档。" 没有它，代理会把读过的所有内容都返回本会话。

**用真实路径替换 `[path]`。** 工作产物放在 `production/live-ops/[season-slug]/` 下，其中 `[season-slug]` 是参数转换成的 slug——小写，空格 → 连字符。每个代理一个文件，这样并行阶段永远不会共用同一个文件：

| 阶段 / 代理 | 写入到 |
|---|---|
| 1 live-ops-designer | `production/live-ops/[season-slug]/brief.md` |
| 2 narrative-director | `production/live-ops/[season-slug]/narrative.md` |
| 3 economy-designer | `production/live-ops/[season-slug]/economy.md` |
| 4 analytics-engineer | `production/live-ops/[season-slug]/analytics.md` |
| 5 narrative-director | `production/live-ops/[season-slug]/narrative-text.md` |
| 5 writer | `production/live-ops/[season-slug]/copy.md` |
| 6 community-manager | `production/live-ops/[season-slug]/comms.md` |

这些是工作草稿；`design/live-ops/seasons/` 下的最终文档由它们汇编而成（见输出文档）。

> **为什么这不违反协作协议。** `CLAUDE.md` 要求代理在 Write/Edit 之前询问"我可以将其写入 [filepath] 吗？"。在此生成的子代理**无需**询问即可写入，这是有意为之的有界例外，而非疏忽——与已为 `consistency-check` 追加到 `active.md` 所做的决定相同。该例外仅在以下三项全部成立时适用：(1) 路径是**你**在提示中指定的，因此用户在批准该阶段时也批准了目标位置；(2) 它是 `production/`、`docs/` 或 `tests/` 下的新产物，绝不是对现有源码或配置的编辑；(3) 产生它的阶段本身在流水线推进前由 `AskUserQuestion` 把关。超出这三项，代理必须询问。**不要通过为每个子代理逐一询问来"修复"这一点**——每个阶段每个代理一次提示会让编排器无法使用，这正是该例外存在的原因。

在流水线允许的地方并行启动独立代理（Phase 3 和 Phase 4 可以同时运行）。

## Pipeline

### Phase 1: Season/Event Scoping
委托给 **live-ops-designer**：
- 定义赛季或活动：类型（赛季、限时活动、挑战）、时长、主题方向
- 概述内容清单：有哪些新内容（模式、物品、挑战、故事节点）
- 定义留存钩子：本赛季期间是什么让玩家每天/每周回来
- 确定资源预算：需要创建多少新内容，对比复用多少
- 输出：包含范围、内容清单和留存机制概述的赛季简报

### Phase 2: Narrative Theme
委托给 **narrative-director**：
- 读取 Phase 1 的赛季简报
- 设计赛季叙事主题：此活动如何与游戏世界相连接？
- 定义玩家在活动期间将发现的核心故事钩子
- 确定本赛季可以推进哪些现有世界观线索
- 输出：叙事框架文档（主题、故事钩子、世界观关联）

### Phase 3: Economy Design (parallel with Phase 4)
委托给 **economy-designer**：
- 读取赛季简报以及 `design/live-ops/economy-rules.md` 中的现有经济规则
- 设计奖励轨道：免费层级进度、付费层级的价值主张
- 规划赛季内经济：赛季货币、商店轮换内容、定价
- 为任何随机元素定义保底计时器机制和防脸黑保护
- 验证付费轨道中没有付费即赢（pay-to-win）物品
- 输出：包含奖励表、定价和货币流动的经济设计文档

### Phase 4: Analytics and Success Metrics (parallel with Phase 3)
委托给 **analytics-engineer**：
- 读取赛季简报
- 定义成功指标：参与率目标、留存提升目标、战斗通行证完成率
- 设计赛季期间要运行的任何 A/B 测试（例如不同的奖励节奏）
- 指定本赛季内容所需的新遥测事件
- 输出：包含成功标准和埋点需求的分析计划

### Phase 5: Content Writing (parallel)
仅在 Phase 3 和 Phase 4 的结果都收集完毕后开始。并行委托：
- **narrative-director**（如需要）：为赛季撰写任何游戏内叙事文本（过场脚本、NPC 对话、世界事件描述）
- **writer**：撰写所有面向玩家的文本——活动名称、奖励物品描述、挑战目标文本、赛季风味文本
- 两者都应读取 Phase 2 的叙事框架文档

### Phase 6: Player Communication Plan
委托给 **community-manager**：
- 读取赛季简报、经济设计和叙事框架
- 起草赛季上线公告（语气、关键亮点、各平台版本）
- 规划沟通节奏：上线前预告、上线日帖子、赛季中期提醒、最后一周的 FOMO 推动
- 为第 1 天补丁说明起草已知问题部分的占位内容
- 输出：包含每个触点草稿文案的沟通日历

### Phase 7: Review and Sign-off
收集所有阶段的输出并呈现一份整合的赛季计划：
- 赛季简报（Phase 1）
- 叙事框架（Phase 2）
- 经济设计与奖励表（Phase 3）
- 分析计划与成功指标（Phase 4）
- 已撰写内容清单（Phase 5）
- 沟通日历（Phase 6）

向用户呈现摘要，包含：
- **内容范围**：正在创建什么
- **经济健康检查**：奖励轨道是否感觉公平且非掠夺性？
- **分析就绪度**：成功标准是否已定义并完成埋点？
- **伦理审查**：对照 `design/live-ops/ethics-policy.md` 检查 Phase 3 的经济设计
  - 如果文件不存在：标记 "ETHICS REVIEW SKIPPED: `design/live-ops/ethics-policy.md` not found. Economy design was not reviewed against an ethics policy. Recommend creating one before production begins." 将此标记包含在赛季设计输出文档中。在后续步骤中添加：创建 `design/live-ops/ethics-policy.md`。
  - 如果文件存在且发现违规：标记 "ETHICS FLAG: [element] in Phase 3 economy design violates [policy rule]. Approval is blocked until this is resolved." 不要给出 COMPLETE 结论，也不要写入输出文档。使用 `AskUserQuestion`，选项为：修改经济设计 / 以书面理由覆盖 / 取消。如果用户选择修改：重新生成 economy-designer 以产出修正后的设计，然后返回 Phase 7 审查。如果用户选择取消：以 Verdict: BLOCKED 结束——"Live ops design cancelled due to unresolved ethics violation. Resolve the flagged issues and re-run /team-live-ops."
- **未决问题**：生产开始前仍需做出的决策

在委托给生产团队之前，请用户批准赛季计划。只有在用户批准且不存在未解决的伦理违规后，才给出 COMPLETE 结论。如果伦理违规未解决，以 Verdict: **BLOCKED** 结束。

## Output Documents

所有文档保存到 `design/live-ops/`——**但编排器在写入它们之前会先询问。** `design/` 不属于有界写入例外覆盖的三个目录（`production/`、`docs/`、`tests/`），因此拿到这些路径之一的子代理必须提示。不要为了消除该提示而扩大例外范围。
改为遵循 `team-level` 的模式：子代理将工作产物写入 `production/` 下，例外确实覆盖那里；**你**负责汇编最终文档，并通过 `AskUserQuestion` 询问——"我可以将赛季计划写入 `design/live-ops/…` 吗？"——仅在获得批准后写入。

路径：
- `seasons/S[N]_[name].md` — 赛季设计文档（来自 Phase 1-3）
- `seasons/S[N]_[name]_analytics.md` — 分析计划（来自 Phase 4）
- `seasons/S[N]_[name]_comms.md` — 沟通日历（来自 Phase 6）

## Error Recovery Protocol

**首先，验证产物。** 如果返回契约指定了路径，在将该阶段视为完成之前检查该路径是否存在——**一个不在磁盘上的指定产物就是一个失败的阶段，无论回复读起来多么流畅。** 代理可能耗尽整个阶段却什么都没写就返回一段看似合理的开场白，这既不是 BLOCKED 也不是错误也不是"无法完成"，因此下方的触发器永远不会触发。以未满足的契约重新恢复它；上下文通常仍在。

如果任何生成的代理返回 BLOCKED、错误或无法完成：**立即呈现它，不要越过它阻塞的依赖继续推进，并始终产出部分报告。** 被跳过代理的部分保持为一个具名缺口——绝不要用你自己的内容去填充它。完整流程：`.claude/docs/error-recovery-protocol.md`。

如果 BLOCKED 状态无法解决，以 Verdict: **BLOCKED** 结束，而不是 COMPLETE。

## File Write Protocol

子代理将工作产物写入 `production/` 下，遵循上文"Why this does not violate the Collaboration Protocol"中记录的**有界例外**——路径是你指定的，产物是 `production/`、`docs/` 或 `tests/` 下的新文件，且该阶段由 `AskUserQuestion` 把关。在这些边界内，子代理**不会**每次写入都提示；超出边界则必须询问。**`design/live-ops/` 下的最终文档**——赛季设计、分析计划、沟通日历——是例外：编排器在自身"我可以写入……吗？"提示之后自行汇编并写入它们（见上方输出文档）。

## Output

一份摘要，涵盖：赛季主题与范围、经济设计亮点、成功指标、内容清单、沟通计划，以及任何需要用户在生产前输入的未决决策。

Verdict: **COMPLETE** — 赛季计划已产出并移交生产。

## Next Steps

- 对赛季设计文档运行 `/design-review` 以进行一致性验证。
- 运行 `/sprint-plan` 为赛季安排内容创建工作（在 `workflow: minimal` 下没有冲刺，改为将其添加到简报的构建顺序中）。
- 当赛季内容准备好部署时，运行 `/team-release`。
- 如果本次运行因伦理标记而以 **BLOCKED** 结束：对照 `design/live-ops/ethics-policy.md` 修改经济设计并重新运行 `/team-live-ops`；上述三个步骤需等待 COMPLETE 计划。
