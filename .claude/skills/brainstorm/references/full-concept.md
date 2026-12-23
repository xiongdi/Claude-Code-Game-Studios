# 完整概念流程（`workflow: standard` 或 `full`）

**本文件内容：** 开始 · 阶段 1 创意探索 · 阶段 2 概念生成 · 阶段 3 核心循环 ·
阶段 4 支柱与边界 · 阶段 5 玩家类型 · 阶段 6 范围与可行性 · 阶段 7
撰写概念 · 阶段 8 后续步骤

输出为 `design/gdd/game-concept.md`，依据 game-concept 模板撰写，模板由 SKILL.md 指定。
每个阶段都要提问；绝不要静默生成整个概念。你负责引导，用户负责决定。
先在回复中写出分析，然后用简短选项标签提问。

**市场论断。** 关于市场的论断（某款游戏的销量或玩家数、某种趋势、某类受众的规模、为何是现在）如果来自记忆，就是过时或编造的。每一条都要注明来源（链接，或用户提供的内容），否则就写“未调研”。绝不要凭记忆给出数字。

## 开始

1. 技能名之后输入的文本可能包含类型或主题提示（`roguelike`、`cozy farming`）。`open` 或为空：从头开始。
2. 如果 `design/gdd/game-concept.md` 或 `design/gdd/game-pillars.md` 已存在，按章节读取它（用 Grep 工具以内容模式、模式 `^#` 查找标题，然后读取这些范围），并在其基础上继续或扩展，而不是重新开始。

## 阶段 1：创意探索

从人开始，而不是从游戏开始。以对话方式提问：
- 游戏中某个曾打动或震撼他们的时刻，以及是什么造就了它。
- 他们一直想在游戏中体验却从未找到的幻想。
- 他们投入时间最多的三款游戏，以及原因。以纯文本形式提问，绝不要用预设选项：他们必须能够输入任何游戏。
- 他们喜欢或回避的类型。然后问：挑战、放松、故事还是自我表达？

然后一起问这三个问题：
- “你最希望玩家获得什么样的体验？”挑战与精通 / 故事与发现 / 表达与创造 / 放松与心流
- “你现实的开发时间线是怎样的？”数周 / 数月 / 1-2 年 / 多年
- “你处于开发旅程的哪个阶段？”第一款游戏 / 曾发布过作品 / 有专业背景

将答案总结为一份 3 到 5 句话的**创意简报**（情感目标、品味、约束），读回给用户并确认。

## 阶段 2：概念生成

根据简报生成**三个**不同的概念，每个方向各不相同，使用以下方法：
- **动词优先：** 从核心动词出发（建造、战斗、探索、解谜、生存、管理）。
- **混搭：** 类型 A + 主题 B；张力就是钩子（“农场模拟 + 宇宙恐怖”）。
- **体验优先（MDA 逆向）：** 从美学出发（感官、幻想、叙事、挑战、社交、发现、表达、宣泄），再倒推机制。

每个概念包含：暂定标题 · 电梯演讲（1-2 句话，通过 10 秒测试） · 核心动词 · 核心幻想 · 独特钩子（“像 X，同时还有 Y”） · 主要 MDA 美学 · 预估范围（小 / 中 / 大） · 为何可能成功（一句话，从设计角度；市场理由遵循上文的市场论断规则） · 最大风险（一句话）。

呈现全部三个概念，然后提出一个问题，包含以下五个选项：“哪个概念引起你的共鸣？你可以选择一个、组合元素，或要求新的方向。”`Concept 1 — [Title]` / `Concept 2 — [Title]` / `Concept 3 — [Title]` / `Combine elements across concepts` / `Generate fresh directions`。在每种自动化模式下都要问这个问题：没有任何规则可以替用户选择创意方向。不要推动用户做出选择。

## 阶段 3：核心循环

针对所选概念，用从概念推导出的选项提问，每个问题都带一个 `I'll describe it` 选项：
1. “核心动作的主要感受是什么？”（3-4 个符合类型和基调的选项）
2. 该概念最重要的设计变量（世界反应性、节奏、自主性），作为一个问题。

然后在回复中依次梳理：
- **30 秒循环：** 动作本身是否令人满足，为什么（反馈、时机、深度）？
- **5 分钟循环：** 是什么把瞬间变成循环；“再来一局”从何开始；做出了哪些选择。
- **会话循环（30-120 分钟）：** 一次完整会话、其停止点、会话之间的钩子。
- **成长循环：** 玩家如何成长、长期目标、游戏何时算完成。
- **动机（自我决定理论）：** 自主性、胜任感、归属感。

## 阶段 4：支柱与边界

起草 **3 到 5 根支柱**，每根包含名称、一句话定义和设计测试（“在 X 与 Y 之间权衡时，这根支柱选择 __”）。支柱之间应略有相互拉扯。添加 **3 条或更多反支柱**：“我们不会做[某事]，因为那会损害[支柱]。”

提问：“这些支柱适合你的游戏吗？”`Lock these in` / `Rename or reframe one` / `Swap a pillar out` / `Something else`。修改后再问：“支柱已更新。准备好锁定这些了吗？”`Lock these in` / `Revise another pillar` / `Something else`。
- `collaborative`：重复直到用户选择 `Lock these in`。
- `guided`：问一次，应用修改，然后锁定。
- `autonomous`：不要提问；锁定草稿，并将决策连同备选方案记录到日志。

**评审模式**（来自设置块或 `--review`）：
- `solo` 或 `lean`：打印这两行，并带上模式名称，然后进入阶段 5：
  `CD-PILLARS skipped — Solo mode.` 和 `AD-CONCEPT-VISUAL skipped — Solo mode.`
- `full`：将支柱评审交给 `creative-director` 代理（关卡 CD-PILLARS；简报：带设计测试的支柱、反支柱、核心幻想和钩子），将视觉评审交给 `art-director` 代理（关卡 AD-CONCEPT-VISUAL；简报：电梯演讲、支柱、目标平台（如已知）、提到的参考游戏）。每个代理读取自己的关卡文件并返回裁决；两者都不编辑文件。它们相互独立：能同时派发就同时派发，否则依次派发。

拿到两份报告后，当 CD-PILLARS 返回 APPROVE 时，一起问这两个问题：
- **支柱：** creative-director 的反馈。`Lock in as-is` / `Revise [pillar]` / `Discuss further`。
- **视觉锚点：** art-director 给出的 2-3 个具名方向，每个方向一个选项，外加 `Combine elements across directions` / `Describe my own direction`。若为 STRONG，将主导方向标记为 `(Recommended)`。若为 CONCERNS，显示其原因并提供 `Revise pillars` / `Describe my own direction`。

如果 CD-PILLARS 返回 CONCERNS 或 REJECT，先解决支柱问题（只问支柱问题），然后单独问视觉锚点问题。任一关卡的 NOT ASSESSED 都不算批准：指出缺失的输入，补齐后重新运行该关卡；若无法做到，则将 CD-PILLARS 的 NOT ASSESSED 视为 CONCERNS，且在没有 art-director 方向时只提供 `Describe my own direction`。

所选方向即**视觉身份锚点**：它写入概念文档，并为美术圣经奠定基础。

## 阶段 5：玩家类型

使用 Bartle 类型和 Quantic Foundry 模型：会喜爱它的主要玩家（成就者、探索者、社交者、竞争者、创造者、叙事者）、次要吸引力、它不适合谁，以及服务同一类玩家的游戏（它们的成功属于市场论断，见上文）。

## 阶段 6：范围与可行性

- **平台。** 提问：“你面向哪些平台？”`PC (Steam / Epic)` / `Mobile (iOS / Android)` / `Console` / `Web / Browser` / `Multiple platforms`。记录下来供 `/setup-engine` 使用。说明平台意味着什么，但不要推荐引擎：`/setup-engine` 会对照固定的引擎参考做出该决定。
- **引擎。** 在每种自动化模式下都要问，包括 `autonomous`：“你已经有在用的引擎了吗？”`Godot` / `Unity` / `Unreal Engine 5` / `No preference — help me decide`。绝不要替用户选择引擎。用户指定的引擎记录为其偏好，不做二次猜测。无偏好：“本次会话后运行 `/setup-engine`；它会结合你的概念和平台逐步完成选择。”此处不要给出任何推荐。
- 美术管线及其人力密集程度；内容范围（关卡、物品、小时数）；MVP（测试核心循环是否有趣的最小构建）；最大的技术、设计和市场风险（市场风险遵循上文的市场论断规则）；范围层级（完整愿景，以及时间不够时交付什么）。

**评审模式**在 TD-FEASIBILITY 之前：`solo` 或 `lean` 打印 `TD-FEASIBILITY skipped — Solo mode.`（或 `Lean mode`）并继续到范围层级。`full`：在技术风险之后，将可行性评审交给 `technical-director` 代理（关卡 TD-FEASIBILITY；简报：核心循环、平台、引擎或“未决定”、技术风险）。展示其报告。HIGH RISK：提议重新审视范围。CONCERNS：记录并继续。NOT ASSESSED：指出缺失的输入，并在概念的风险中记录可行性为未评估，绝不要记为 VIABLE。

**评审模式**在 PR-SCOPE 之前：`solo` 或 `lean` 打印 `PR-SCOPE skipped — Solo mode.`（或 `Lean mode`）并继续到阶段 7。`full`：将范围评审交给 `producer` 代理（关卡 PR-SCOPE；简报：完整愿景、MVP、范围层级、时间线、团队规模）。它回答 REALISTIC、OPTIMISTIC 或 UNREALISTIC。UNREALISTIC：询问是调整 MVP 还是范围层级，或保持不变；由用户决定，概念绝不会因此被否决。OPTIMISTIC：展示 producer 的调整建议，并询问是否应用。NOT ASSESSED：要求提供缺失的输入（时间线、团队规模）并重新运行，或将范围记录为未评估，绝不要记为 REALISTIC。

## 阶段 7：撰写概念

根据对话填写模板的每个部分，包括 MDA 分析、动机画像和心流设计，外加一个**视觉身份锚点**部分：方向名称、一句话视觉规则、2-3 条带设计测试的支撑原则，以及色彩哲学。

核心身份表中的预估范围要与范围层级中的完整愿景时间线一致：写“Large (X–Y months, solo)”或“Large (X–Y months, team of N)”，而不是“Large”。

作为一个单独的问题提问：“游戏概念已就绪。我可以将其写入 `design/gdd/game-concept.md` 吗？”`Yes — write it` / `Not yet — revise a section first`。只有对该问题明确回答是时才写入。修改：询问哪个部分（`Elevator Pitch` / `Core Fantasy & Unique Hook` / `Pillars` / `Core Loop` / `MVP Definition` / `Scope Tiers` / `Risks` / `Something else — I'll describe`），展示修改前后，然后问“准备好写入更新后的概念文档了吗？”`Yes — write it` / `Revise another section`。
- `collaborative`：重复直到得到肯定回答。
- `guided`：问一次，应用修改并写入。
- `autonomous`：不要提问；直接写入并记录决策。

写入文件，必要时创建文件夹。在此层级绝不要写入 `design/game-brief.md`。

## 阶段 8：后续步骤

按顺序列出每一步。

**设计优先**（概念已明确定义）：
1. `/setup-engine`：配置引擎及其版本感知的参考文档
2. `/art-bible`：视觉身份，先于任何 GDD。在 `full` 下是技术设置关卡之前的必需项；在 `standard` 下仅当游戏有视觉资产故事时必需
3. `/design-review design/gdd/game-concept.md`：检查概念是否完整
4. `creative-director` 代理：完善支柱
5. `/map-systems`：系统、其依赖关系和优先级，写入系统索引
6. `/design-system`：为第 5 步中的每个系统编写一份 GDD
7. `/create-architecture`：架构蓝图及其必需 ADR 列表
8. `/architecture-decision`：为该列表中的每个决策编写一份 ADR
9. `/architecture-review`：TR 注册表和可追溯性矩阵（预制作关卡之前必需）
10. `/gate-check`：进入制作之前的阶段关卡

**原型优先**（核心机制尚未验证）：
1. `/setup-engine`
2. `/prototype [core mechanic]`：它有趣吗，最多一天，一次性代码
3. PROCEED：`/art-bible`，然后结合原型所学执行设计优先的第 5-10 步
4. PIVOT：带着所学重新运行 `/brainstorm`
5. 完成设计和架构后，在承诺进入冲刺之前运行 `/vertical-slice`

如果阶段 6 未指定引擎，推荐原型优先路径，其第一步改为 `/prototype`：根据概念制作一个可玩的浏览器游戏，先于任何引擎。
说“输入 `/prototype` 来构建它。”不要自己启动它：输入的 `/brainstorm` 会在本技能所用的模型上运行其回合，而构建必须在会话所用的模型上运行。如果指定了引擎，加一行：“`/prototype --path html` 会先制作浏览器草图；不推荐，因为游戏会在 [engine] 中重建。”

然后给出总结：电梯演讲、支柱、主要玩家类型、引擎偏好、最大风险和文件路径。以这一行结尾：`Verdict: COMPLETE — game concept written.`

如果在阶段 7 之前对话变得很长，说明任何尚未写入 `design/gdd/game-concept.md` 的内容只存在于本次对话中，并在开启新会话之前写入概念。
