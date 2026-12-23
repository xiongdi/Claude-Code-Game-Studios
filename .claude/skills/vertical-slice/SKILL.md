---
name: vertical-slice
description: "Pre-production validation — end-to-end build to confirm the full loop is achievable before committing to Production. After GDDs, architecture, UX specs."
argument-hint: "[--review full|lean|solo]"
user-invocable: true
allowed-tools: Read, Glob, Grep, Write, Edit, Agent, AskUserQuestion, Bash(bash "*/.claude/skills/vertical-slice/../../hooks/yaml-helper.sh" resolve_config *)
model: sonnet
---

!`bash "${CLAUDE_SKILL_DIR}/../../hooks/yaml-helper.sh" resolve_config --keys review_mode,automation,workflow`

已在上面解析——按原样使用；`--review` 会覆盖本次运行的 `review_mode`。没有
块 → 使用 `.claude/docs/config-resolution.md` 中的默认值。

# 垂直切片



## 目的

**垂直切片**回答的是与概念原型不同的问题：
*“我们能否按制作质量、按计划构建出这个完整的游戏循环？”*

**默认用法**——在预制作后期运行，此时 GDD、架构和 UX 规格均已完成。它是一个接近制作质量的构建，展示一个完整的
[开始 → 挑战 → 解决] 循环。

**转向之后？** 如果早期垂直切片的 PIVOT 结论让你回去修改 GDD 和架构，请在修改后再次运行本流程以重新验证。它可以按需运行任意多次，直到得出 PROCEED 或 KILL 结论。

它验证：

1. 管线（团队是否真的能产出这种质量的内容？）
2. 执行可行性（架构决策对这个游戏是否正确？）
3. 乐趣存续（概念原型中的乐趣能否在完整设计中存活？）
4. **速度**（这花了多长时间？那才是你真正的制作速率估计。）

**在项目更早期？** 如果你还没有编写 GDD，并且想验证核心想法是否值得设计，请改为运行 `/prototype`（概念原型）。

---

## 阶段 1：解析审查模式并加载上下文


完整检查模式见 `.claude/docs/director-gates.md`。各个门禁定义位于 `.claude/docs/director-gates/[gate-id].md`——被生成的 agent 会读取自己的门禁文件；不要在父会话中读取它。


每次 `AskUserQuestion` 调用都遵循 `.claude/docs/automation-modes.md`
（协作模式始终询问 · 引导模式仅重大事项询问 · 自主模式记录并继续；
`automation_always_ask` 类别始终提示）。

阅读以下文件以理解完整的设计意图。按章节阅读每个 GDD、ADR
和控制清单：用 Grep 工具查找所需标题（模式 `^#`，内容模式），然后用 offset
和 limit 读取这些范围。
- `CLAUDE.md`——技术栈和引擎
- `design/gdd/game-concept.md`——核心幻想和游戏支柱（或
  `design/game-brief.md`，在 `rigor: minimal` 时替代它的一页式简报——
  包含推介、核心循环和“他们的感受”一句话；它没有支柱）
- `design/gdd/systems-index.md`——MVP 系统及其优先级
- `docs/architecture/architecture.md`——分层结构
- `docs/architecture/control-manifest.md`——实现的技术规则
- 被切片系统的关键 GDD

---

## 阶段 2：定义切片范围与验证问题

在构建之前，定义**可证伪的验证问题**：

> *“一名玩家从零开始，能否在 [N] 分钟内、无需开发者引导地体验到 [game-concept.md 或 game-brief.md 中的核心幻想]
> ——并且我们能否在 [X] 天内以代表性质量构建出这样一个循环？”*

两部分都很重要：玩家体验 AND 构建可行性。

**范围纪律：**
- 包含所有核心循环系统（最低要求）。如果完成一个
  [开始 → 挑战 → 解决] 循环需要某个系统，它就必须在切片中。
- **目标范围：3–5 分钟精良、连续的游戏体验。** 这是行业标准的垂直切片长度——长到足以展示机制
  和基调，短到足以以代表性质量构建。如果你的切片游玩时间会超过 5 分钟，削减内容，而不是质量。
- **先削减范围，再削减质量。** 一个看起来完全不像目标游戏的劣质切片无法验证制作可行性。
- 如果范围感觉太大，无法在 1–3 周内构建，那么切片范围就是错的——
  不是太大而无法构建，而是切片试图一次证明太多东西。

**范围蔓延警告：** 垂直切片是预制作阶段范围蔓延风险最高的时刻。功能感觉“差不多完成了”，很容易想再加“就一个系统”。抵制这一点。削减，不要扩展。

在构建之前向用户展示范围并获取确认。

---

## 阶段 3：规划构建

用要点定义：
- 实现的系统（正在检验哪些 GDD 章节）
- 完整的游戏循环周期（确切地 [开始] → [挑战] → [解决]）
- 美术和音频质量水平（占位可接受，代表性更佳）
- 针对验证问题的具体、可衡量的成功标准
- 硬性时间限制：[X] 天。如果超出，说明范围有误——停止并重新评估。

在构建前请用户确认范围。在该确认中指明检查点文件：“我可以将此计划记录到 `production/session-state/active.md` 吗？”

确认后，将会话检查点写入 `production/session-state/active.md`
（如果 `production/session-state/` 不存在则创建）。包含：概念名称、
验证问题、范围内的系统、美术质量水平以及当前阶段（“阶段
4——实现”）。在每个构建日结束时更新此文件，记录已完成的内容。这是会话在切片中途结束时的主要恢复机制——
多周的引擎构建将跨越多个会话。

---

## 阶段 4：实现

询问：“我可以创建垂直切片目录
`prototypes/[concept-name]-vertical-slice/` 并开始实现吗？”

如果同意，创建该目录。每个文件都必须以以下内容开头：

```
[comment] VERTICAL SLICE - NOT FOR PRODUCTION
[comment] Validation Question: [What this build is proving]
[comment] Date: [Current date]
```

用每个文件自身的注释语法书写 `[comment]`——GDScript（`.gd`）和
Python 中用 `#`，C#、C++ 和 JavaScript 中用 `//`，Lua 中用 `--`，HTML 和
Markdown 中用 `<!-- … -->`。用其他语言语法写的头部是解析错误，而不是标签。
无法容纳注释的文件（JSON、引擎生成的场景和项目
文件）除外。

**质量标准**——高于概念原型，但非完整制作：
- 遵循 `docs/architecture/control-manifest.md` 中的架构分层
- 命名约定——来自 `project.yaml` 的 `naming.*`；对于任何缺失或为空的键（包括当 `project.yaml` 没有 `naming` 块时），来自 `.claude/docs/technical-preferences.md`
- 不硬编码游戏数值——使用常量或配置文件
- 关键路径上的基本错误处理
- 占位美术可接受；代表性美术更佳

**多轮循环：** 编写初始文件后，请用户运行构建并报告他们观察到的内容。迭代直到完整的游戏循环周期
可演示。每一轮：
1. 用户运行 → 报告错误或观察
2. Agent 修复错误或调整系统
3. 重复直到完整的 [开始 → 挑战 → 解决] 循环可玩

**沉没成本检查点（计划时间线的第 3 天）：** 如果完整的游戏循环周期
尚不可演示，停止并重新评估。要么范围太大，要么某个
架构假设有误。明确地暴露阻塞点，而不是继续迭代。

一旦循环可演示，至少进行一次试玩测试。

**试玩测试提示：** 如果你能找到任何没见过这个游戏的人来玩——
朋友、家人、在线社区——默默地观察他们，不做任何解释。
不要引导他们。他们的困惑揭示了游戏自身没有传达清楚的东西。这比自我测试能提供好得多的信号。

**没有外部测试者？** 在团队内部轮换：开发者 A 构建了
系统 X，所以开发者 A 是系统 Y 的朴素测试者。即使是两人团队也能有效轮换。单人？离开 2-3 天，然后以新玩家的身份通关——你不会有完美的第一印象信号，但你会捕捉到
关键阻塞点。还可以尝试“静默走查”：一口气玩自己的切片，不中途停下来修复任何东西，并记录每一个你犹豫的时刻。

**想要更丰富的观察数据？** 请测试者在游玩时**出声思考**——
实时叙述他们在做什么以及为什么。“我正试图弄清楚怎么
攻击……我按了 E……没反应……是要点击吗？”这能在困惑发生的瞬间将其暴露出来，而不是事后回想。最适合用于新手引导和 UI 清晰度验证。静默观察仍然更适合手感测试；出声思考会略微改变体验，但能产生粒度细得多的 UX 数据。

**异步远程选项：** 录制 Loom 或 OBS 会话——把构建交给某人，
请他们录制屏幕 + 音频，然后把视频发给你。你无需同步安排就能获得真正的
第一印象数据。跨时区也适用。

**在 AI、NPC 或复杂系统完全实现之前测试其行为？** 使用
**绿野仙踪**技术：一个人正常游玩，另一个人实时秘密
控制 NPC 或系统行为。玩家相信这是自动化的。
这在实现完成之前验证 AI 或经济系统的*设计意图*——
并准确揭示系统必须产生哪些行为才能感觉正确。
对于 AI 系统在范围内但尚未精良到可进行无引导测试的垂直切片尤其有用。

---

## 阶段 5：试玩测试复盘

循环已可演示。在撰写报告之前，从实际游玩中收集结构化观察。
不要跳到报告生成——报告的质量取决于你在此处捕捉到的观察。

原样说出这句话：
> “从头开始完整地游玩 [开始 → 挑战 → 解决] 循环，
> 就像你是一个对构建方式一无所知的新玩家。不要跳过
> 或使用开发者捷径。完成完整循环后再回来——
> 或者当你遇到让你停下来的东西时回来。”

用户返回后，**一次一个**地询问以下问题：

1. **循环完成：**
   > “你是否在没有我任何引导、也没有对构建的任何先前知识的情况下，
   > 独自完成了完整的 [开始 → 挑战 → 解决] 循环？”

2. **时间检查：**
   > “到达第一个有意义的行动——第一个让你感觉
   > 自己真正在玩这个游戏的时刻——花了多长时间？”

3. **核心幻想：**
   > “这个游戏应该让你感受到 [game-concept.md 或 game-brief.md 中的核心幻想]。
   > 它做到了吗？诚实回答——不是‘差不多’，而是具体说出你感受到了什么以及何时感受到的。”

4. **阻塞点：**
   > “什么让你停下来、困惑，或把你拉出了体验？有没有
   > 任何时刻你不确定该做什么，或者有什么东西坏了？”

5. **管线检查：**
   > “作为开发者——而不是玩家——以这种质量完成整个游戏
   > 感觉可实现吗？构建耗时方面有什么让你感到意外？”

6. **结论：**
   > “PROCEED、PIVOT 还是 KILL——以及具体原因。”

如果任何回答含糊，问：“你能告诉我那发生的具体时刻吗？”
精确的观察才能填充报告。含糊的观察只会产生无用的报告。

**当任何验证项为 NO 时，PROCEED 不可用。** `/gate-check production` 会让任何在垂直切片验证中有 NO 的已构建切片 FAIL——玩家在没有开发者引导的情况下通过了循环（问题 1）、在前 2 分钟内学会了该做什么（问题 2——更长即为否）、核心机制手感良好（问题 3）、没有关键的乐趣阻塞 bug（问题 4）。如果其中任何答案为否，结论就是 PIVOT 或 KILL——由用户选择——并且报告要指出那个 NO。

**NOT ASSESSED 是第四种结论。** 当还没有人从头开始玩过完整
循环时——用户本次会话无法游玩，或在结束前停止——验证没有运行，结论为 **NOT ASSESSED**，并附上原因。它的排序高于 PROCEED，低于 PIVOT 和 KILL：未游玩的切片尚未赢得 PROCEED，而一个已知失败的切片比一个没人玩过的切片更具可操作性。它绝不会被记录为 PROCEED。

---

## 阶段 6：生成垂直切片报告


在整个构建过程中跟踪速度。记录：
- 第 1 天：构建了什么
- 第 2 天：构建了什么
- 等等。

这是你拥有的关于制作速率最诚实的数据。不要
跳过它。它直接输入到冲刺规划（在 `workflow: minimal` 时没有冲刺，则输入到简报的构建顺序中）。

阅读 `.claude/docs/templates/vertical-slice-report.md` 获取报告结构。
如果找不到模板文件，使用此回退结构：
- `## Vertical Slice Report — [Game Title] — [Date]`
- `### Executive Summary`（PROCEED / PIVOT / KILL / NOT ASSESSED 结论 + 2 句理由）
- `### Core Loop Validation`（测试了什么、什么通过了、什么失败了）
- `### Feel Assessment`（动画、控制、反馈——主观记录）
- `### Technical Findings`（性能、引擎问题、架构风险）
- `### Velocity Log`（逐日实际进度——不要跳过）
- `### Lessons Learned`（以接近制作质量构建所打破的假设；管线或架构方面
  让我们意外的地方；下次我们会
  如何改变切片范围）
- `### Recommended Next Steps`

根据本次会话中观察和构建的内容填写每个章节。
速度日志必须反映实际的逐日进度，而不是估计——这是
你拥有的最诚实的制作速率数据。用真实观察替换所有占位
文本。建议承载阶段 5 的结论，
包括 NOT ASSESSED 及其原因。

询问：“我可以将此报告写入
`prototypes/[concept-name]-vertical-slice/REPORT.md` 并将其行添加到
`prototypes/index.md` 吗？”

如果同意，写入文件。然后更新 `prototypes/index.md`（如果不存在则创建）——向垂直切片表追加一行：概念名称、日期、结论，
以及指向 REPORT.md 的链接。注明这是首次运行的切片还是 PIVOT 后的重新运行。本报告中的速度日志是项目中
最有价值的数据之一——将其与冲刺估算交叉参照。

---

## 阶段 7：创意总监审查

**审查模式检查：**
- `solo` → 跳过。注明：“CD-PLAYTEST 已跳过——单人模式。”
- `lean` → 跳过（不是 PHASE-GATE）。注明：“CD-PLAYTEST 已跳过——精简模式。”
- `full` → 通过 `Agent` 使用门禁 **CD-PLAYTEST**
  （`.claude/docs/director-gates/cd-playtest.md`）生成 `creative-director`——除非切片的结论是
  NOT ASSESSED：没有通关就没什么可审查的，因此注明
  “CD-PLAYTEST 已跳过——切片尚未被游玩。”

传入：完整的 REPORT.md 内容、验证问题、来自 `design/gdd/game-concept.md` 的游戏支柱和核心
幻想（或在 `rigor: minimal` 时来自 `design/game-brief.md` 的推介和“他们的感受”一句话）。

创意总监根据游戏的创意愿景和支柱评估垂直切片结果，并返回该门禁的结论之一——APPROVE、
CONCERNS 或 REJECT。将其应用于建议：

- **APPROVE** → 建议保持不变。
- **CONCERNS** → 在建议旁展示这些顾虑，然后使用
  `AskUserQuestion`：`修改建议` / `接受并注明顾虑` /
  `进一步讨论`。由用户决定；总监不做决定。
- **REJECT**（核心幻想不存在）→ PROCEED 建议不能成立。使用
  `AskUserQuestion` 请用户选择 `PIVOT` 或 `KILL`，并针对该选择运行
  阶段 8。PIVOT 或 KILL 建议保持不变。
- **NOT ASSESSED** [缺少输入] → 总监未做出判断，因此它既不
  支持也不推翻建议（`.claude/docs/director-gates.md`）：指出
  缺少了什么，然后补充并重新运行门禁，或在报告中记录
  `CD-PLAYTEST: NOT ASSESSED — [input]`。

当总监返回 CONCERNS、REJECT 或 NOT ASSESSED 时，询问“我可以更新
`prototypes/[concept-name]-vertical-slice/REPORT.md` 及其
`prototypes/index.md` 行吗？”，然后在 REPORT.md 中记录总监的结论和原因，
如果最终建议有变化，则在两处都记录。

---

## 阶段 8：总结与后续步骤

输出总结：验证问题、速度数据和最终建议。
链接到 `prototypes/[concept-name]-vertical-slice/REPORT.md`。

**如果 PROCEED：**
你的垂直切片验证了完整的游戏循环。项目已准备好进入
制作。

在 `workflow: minimal` 时：`/create-stories`（来自简报），然后对第一个故事运行 `/dev-story`——此列表的其余部分是 `standard`/`full` 路径。

推荐的后续步骤（`standard`/`full`）：
- `/create-epics layer:foundation`——规划基础层史诗
- `/create-epics layer:core`——规划核心层史诗
- `/create-stories [epic-slug]`——将每个史诗拆分为可实现的故事
- `/sprint-plan`——使用切片中的速度数据规划第一个冲刺
- `/gate-check production`——正式将阶段推进到制作

**试玩测试说明：** `/gate-check` 会寻找有记录的试玩测试证据。
至少需要 1 次有记录的会话，且 REPORT.md 显示 PROCEED，才能
通过门禁。更多会话能提供更可靠的信号——在让整个团队投入制作之前建议 3 次以上，但不是硬性门禁。

**如果 PIVOT：**

在返回 GDD 修订之前，记录结转说明。询问以下
两个问题（纯文本，一次一个）：

1. “哪些系统或机制在这个质量水平下有效，应该在修订后的设计中保留？”
2. “具体是什么失败了——核心循环、架构、管线，还是乐趣？”

询问：“我可以将其写入 `prototypes/[concept-name]-vertical-slice/PIVOT-NOTE.md` 吗？”

如果同意，写入文件，包含：什么有效、什么失败、需要修订的具体系统或
架构决策，以及下一个切片应该以不同方式证明什么。下次在 PIVOT 之后运行 `/vertical-slice` 时，检查
`prototypes/` 目录中是否有 `PIVOT-NOTE.md`——用它来构建新的验证
问题并为范围决策提供依据。

- 用 `/design-system [mechanic]` 修订受影响的 GDD
- 通过 `/architecture-decision` 解决架构问题
- 然后重新运行 `/vertical-slice` 以验证修订后的方向

**如果 KILL：**

在放弃概念之前，确认结论是可靠的：

- [ ] 即使是经验丰富的玩家，完整游戏循环也超过 5 分钟？
- [ ] 在任何试玩测试会话中都没有观察到情感高点（愉悦、惊喜、满足）？
- [ ] 在 2 次以上切片尝试后，50%+ 的测试者在同一点困惑或卡住？
- [ ] 架构问题将需要重建已构建内容的 50% 以上？
- [ ] 这是同一概念的第三次垂直切片尝试？

如果 2 个以上方框适用 → KILL 结论是可靠的。如果适用 0–1 个 → 一次有针对性的 PIVOT 可能挽救该概念。

**在 `prototypes/GRAVEYARD.md` 中记录这次终止**（如果不存在则创建）。
询问：“我可以将其追加到 `prototypes/GRAVEYARD.md` 吗？”如果同意，添加一条记录：

```
## [Concept Name] Vertical Slice — YYYY-MM-DD
- **Kill reason:** [what specifically prevented the player from experiencing the core fantasy]
- **What worked at slice quality:** [systems or mechanics that held up]
- **What failed:** [core loop issue, architecture decision, or pipeline blocker]
- **Next time:** [one specific change for the next time a similar concept is attempted]
```

- 带着你学到的东西返回 `/brainstorm`
- 或运行 `/prototype [new-concept]` 先以低成本测试新方向

**如果 NOT ASSESSED：**

切片已构建但未验证。说明适用的是哪个原因，然后完成
阶段 5 的通关和复盘——`production/session-state/active.md`
检查点是恢复的位置——并在询问后，用该结论更新 REPORT.md 及其
`prototypes/index.md` 行。不要把切片当作已通过一样送去
`/gate-check production`：NOT ASSESSED 不是 PROCEED。

---

### 重要约束

- 切片代码跳过了标准，因此仅作参考：生产代码不会
  从它重构，也不会从 `prototypes/` 导入
- 如果建议是 PROCEED，生产实现将从零开始编写，
  仅将切片作为设计参考
- 这是引擎路线。浏览器一次性原型不会通过切片变成游戏：
  它从 `/prototype` 原地成长。
- 削减范围可以接受；削减质量不可以——劣质切片证明不了任何东西
- 总工作量：1–3 周。如果更长，范围太大——削减切片，而不是质量。
- 第 3 天沉没成本规则：如果到那时完整的游戏循环周期尚不可演示，
  停止并暴露阻塞点
- **联网/多人游戏：** 本地垂直切片无法验证联网机制的
  手感。延迟从根本上改变了战斗、移动和
  预测的感觉——在 0ms 本地测试与在 80ms
  网络延迟下感觉完全不同。切片可以验证游戏循环有趣且
  完整；它无法验证联网机制在真实条件下手感良好。
  网络手感需要真实对等端或模拟延迟。
