# /prototype — 一次性构建 1：提问与简报

> 属于 `/prototype`。`SKILL.md` 说明了何时阅读本文件；它所解析的设置以及其后续标题下的规则在此同样适用。

一份好的简报是一次性构建成功的关键：如果基于一份含糊的简报来构建，无论付出多少努力，游戏都会很单薄。因此，一次性构建会从该类型的表格中提取问题，进行一轮提问，根据回答写出简报，并将其展示出来。**简报就是确认卡：** **Build it** 即表示用户同意此路线所写的一切；在此之前不会构建或写入任何内容。

**本文件内容：** 1 依据什么来构建 · 2 匹配类型 · 3 提问 · 4 编写简报 · 5 展示简报 · 6 点击 Build it 之后

## 1. 依据什么来构建

- **一份简报**（`design/game-brief.md`）：按章节阅读。它是事实来源。其中的 "In your words" 章节（如果有的话）永远不会被改写。1.3.0 之前的简报在 Features 中使用 MVP，在 Look and references 中使用 Label 和 Art direction，在 Games you love / don't 中使用 Reference game。只询问第 3 节问题中它未涵盖的部分，并根据回答补全其缺失的 Look and references、First minute 和 Challenge 章节。
- **另一款游戏的简报：** 当用户描述的游戏不是简报中的那款（是另一个提案，而不是对它的修改）时，就像没有简报一样，依据他们的话来构建。
  只有当旧简报可以原样安全地保存为 `prototypes/<its name>/brief.md` 时，新简报才会占用 `design/game-brief.md`；否则新简报只存在于 `prototypes/<name>/brief.md` 中，而 `design/game-brief.md` 保持不变。
- **没有简报：** 用户的话就是他们输入的内容，逐字保留：如果是他们自己启动的技能，就是技能名称之后的文本；如果后面什么都没有，就是他们在此对话中早先写下的关于游戏的内容（比如对 `/start` 的回答）；否则就是他们请求游戏的那整条消息。如果是为他们启动的技能，技能参数只是摘要，绝不是他们的话。
- **一份转向说明：** 他们刚刚改变方向的那款游戏文件夹中的 `PIVOT-NOTE.md`：要保留的内容写入新简报的 In your words，要更改的内容写入 Avoid，并用一行说明你使用了它。
- **指定了更长的概念文档或 GDD：** 从中提取简报的各个字段。构建永远不会拿到整份文档：那会迫使构建一次性做出所有东西。
- **无人在场**（自主自动化模式）：不提问；每个问题都采用其默认值，标记为 *provisional*。没有提问工具的运行不算无人在场：它会像其他地方一样用纯文本提问，并以编号列表的形式呈现 Build it。

**他们的参考资料。** 项目的 `references/` 文件夹存放用户喜欢的东西：他们放入的图片、截图、UI 和声音，以及其中的 `notes.md`，每个文件或片段链接一行，说明要取用什么、要避免什么，或 `use`（他们自己的文件，用于游戏）。在提问之前先阅读它：

- **图片：** 逐一查看，最多八张：优先看 `notes.md` 中提到的，然后是最新的。当他们想要某张图片的颜色时，简报的 Look 行会列出这些颜色及其角色。
- **声音和片段链接：** 你无法听到或观看它们，所以只使用名称和备注，绝不打开链接。
- **没有对应行的文件** 仍然是参考资料：取其明显展示的内容。
- **他们粘贴的图片**（随请求或回答一起）也是参考资料：现在就从聊天中使用它；在 Build it 时它会保存到文件夹中。
- **没有文件夹，或文件夹为空，** 不会改变任何事：没有行会提到它，没有问题会询问它，也不会创建文件夹。

**来源冲突时谁优先：** 首先是 Avoid，然后是用户的话，然后是他们的参考资料，最后是表格的默认值。默认值只填补未说明的内容，绝不纠正有意的选择。**移除项就是 Avoid 行：** 他们话中的每一项移除（"no combat"、"no waiting"）都会成为 Avoid 行，每一项填补都尊重它。**转折只在其冲突之处胜过其参考：** "like Slay the Spire, but the cards are dice" 只舍弃与骰子相矛盾的部分。

## 2. 匹配类型

`.claude/genres/chipsets.yaml` 中 `chipsets:` 下的每一行都是一个类型，按其名称、`is` 和 `matches` 行的含义进行匹配，绝不作为菜单展示。匹配用户话中的每一个类型："a Pokémon-like with auto-battles" 就是 creature-collector 和 auto-battler。阅读每个匹配项的表格 `.claude/genres/chipsets/<name>.md`，不读其他表格。表格包含问题和简报所依据的内容：

| 表格部分 | 提供 |
|---|---|
| Choices that shape the pitch | 问题：每个都已经是一个带有默认值的选项 |
| Feel variants | "how should it feel" 问题 |
| Card defaults and Feel | 该类型的核心要素：简报的 Features，除非用户另有说明，否则保留 |
| Later, never in a one-shot | Out of scope 行，每行附带其步骤 |
| In a mashup | 每个系统由哪个父类型主导 |
| Camera, Online | Look 的相机，以及在线游戏的替代方案 |

`**Research:**` 行表明需要一手研究的表格内容很少：使用它已有的内容，绝不用你自己的内容替代。**没有表格匹配：** 不要强行套用最接近的；按照该类型最佳游戏的玩法来提问，并用一行说明这一点。**他们自己的设计**（"my own design"、"skip the defaults"）：不读任何表格，也不采用任何核心要素。

**混搭**（两个或更多类型）从每个父类型的表格中提问，并按系统组合：阅读 `.claude/genres/mashups.md`，并在简报的 Leads 行中指明哪个类型主导每个系统（输入与相机、死亡与存档、成长与经济、规则）；用户的话优先。父类型中关于由另一方主导的系统的核心要素会被省略。

## 3. 提问

**一轮，最多约八个问题，全部放在一条消息中，** 编号，用平实的语言，每个问题都标出默认值 "(usual)"：

1. **表格中 Choices that shape the pitch 里** 他们的话未涵盖的部分，每个都按表格给出的形式提问："Where do units stand: a board with a front and back (usual), an ordered line, or a wide field?"
2. **手感如何，** 来自 Feel variants，每个用几个词描述："calm planning (usual), or clever combinations?"
3. **外观如何，** 用于 Look and references 章节：视角和相机（表格的 Camera 行是通常选项），以及他们喜欢的游戏或图片的外观："paste a screenshot or two, or drop them in references/"。如果他们的话中没有外观描述，从 `.claude/genres/art-direction.md` 中为该类型提供两个方向，更接近的那个作为通常选项。
4. **难度如何，** 用于 Challenge 章节：麻烦应该何时首次出现，以及失败会付出什么代价，采用该类型的通常做法（"a real fight by the third wave; a loss restarts the level (usual)"）。
5. **目标，** 当他们的话中没有胜利或结束条件时："beat the gym leader (usual)"。
6. **切片还是快速测试，** 只问一次，放在最后："A slice of the game: a short session from start to finish (usual), or a quick test of one mechanic, like how the jump feels?" 它计入八个问题之内。他们的话可能已经确定了这一点（"just test the grapple" 就是快速测试）；那么就不问。快速测试会进入 Spike Mode（`references/spike-mode.md`），以他们话中的机制作为其问题：此处不写简报。会话的支出限制（Claude Code 显示的预算、用户设定的上限）绝不会告诉他们，也不会用来为他们选择切片或快速测试，或选择努力程度：按原样提问。

只询问他们的话和参考资料未涵盖的内容；如果全部涵盖，则不提问。消息开头写："A few questions so the game comes out the way you want. Answer any, skip any, or say 'you pick' and I'll take the usual." 此处不使用提问工具：回答是他们自己的话。他们可以用一段或更多段落来回答：照单全收。**永远不会有第二轮：** 仍然开放、被跳过或回答 "you pick" 的内容采用默认值，在简报上标记为 *provisional*。

**含糊的想法先给提案。** 当他们的话只提到一个类型或一款游戏而没有更多内容时（"a game like Pokémon"、"a racing game"），消息以两到三个提案开头，编号，每个一行：你做什么、如何失败、看到什么，以及感受。每个提案在表格的 Choices 和 Feel variants 中做出不同选择，第一个提案全程采用默认值。这仍然是一轮：提案的编号、混合方案或他们自己的想法回答了提案所涵盖的问题，"you pick" 则采用第一个，标记为 *provisional*。已经有钩子的想法不会得到提案。**完全没有想法**（"make me a game"、"surprise me" 或什么都没有）：同样处理，给出三个来自三个不同类型、第一个是流行类型的提案，每个都来自其类型的表格。只询问提案未回答的问题；所选提案的表格为其余部分提供默认值。

**都不满意。** 当他们拒绝所有提案（"none of these"、"neither"）且没有给出自己的想法时，提供两到三个新提案，像之前一样编号，每个都与被拒绝的不同，且不提供其他内容：他们的其他回答保持不变。他们针对旧提案所说的话（"too slow"、"no shooting"）会以他们的话写入 Avoid，新提案尊重这一点。这仍然是一轮：不会再次提问。

**在线游戏、VR、手机或主机** 出现在他们的话中：阅读 `.claude/genres/online-and-devices.md`，并用一行说明本次构建改为制作什么（表格的 Online 行选择替代方案）；它写入 Out of scope。除非他们明确要求局域网游戏，否则绝不制作服务器。**除非他们明确要求，否则绝不制作终端程序。**

## 4. 编写简报

根据他们的话、他们的回答和表格，填写 `.claude/docs/templates/game-brief.md`（`SKILL.md` 指明了它）中的每一个字段。像手写简报一样组织：一屏，具体，用这款游戏的语言。将每个你填写的字段标记为 *(guessed)*、*(inferred (strong))* 或 *(provisional)*（表示采用了默认值）；未标记表示是他们说的。因为问题被跳过、留空或回答 "you pick" 而采用的默认值标记为 *(provisional)*，绝不是 *(guessed)*：*(guessed)* 用于没有人被问到的字段。

- **In your words：** 他们的话逐字保留，然后每个回答放在其编号和简短名称之后（"3. Look: like Pokémon Black and White"）。其中每一个关于外观、视角和参考的词（"2.5D"、"flat vector"、"like Manor Lords"）都按原样构建。
- **Look and references：** 用文字描述外观（视角、相机、形状、带角色的调色板、一个标志性细节），按 `art-direction.md` 的要求书写：他们指定的外观按指定方式构建，绝不用平坦的奶油色背景加光秃秃的形状。然后列出每个参考游戏及其提供的内容，以及每个被引用的 `references/` 文件，按名称列出（构建会读取它们）。然后写 "every figure drawn, no emoji, no plain circles"。混搭的外观要体现两个父类型。
- **First minute：** 玩家在前 60 秒内看到和做什么，逐步描述，通过实践来教学，以钩子首次兑现的时刻结束。来自表格的 Feel 行以及该类型最佳游戏的开场方式。混搭的结尾落在接缝处，即一个父类型的动词改变另一个父类型的系统（`mashups.md`）。
- **Challenge：** 第一次真正的麻烦何时到来（一个分钟范围或一波），它是什么，失败会付出什么代价，以及之后会增长什么。来自他们的回答和该类型的最佳游戏：绝不平淡无奇地简单，绝不在第一分钟就出现一堵墙。
- **Features：** 切片的组成部分，然后是类型的核心要素（表格的 Card defaults 和 Feel 行中最接近钩子的部分，用这款游戏的语言，绝不用 id），全部标记 `[ ]`。在 `chipsets.yaml` 中有 `variety:` 下限的战斗类型会指明它："4 enemy kinds, each attacking differently"。Your systems 中标记为 `thin stand-in` 的系统只作为其替代方案出现在 Features 中，以 `(thin stand-in)` 结尾；标记为 `later` 的则完全不出现：标记决定它被构建的深度。
- **Your systems：** 他们的话和回答中的每一个系统（商店、制作、昼夜、天气），每个用他们的话写一行，每个都按模板格式带一个标记：当切片无法在没有它的情况下从头玩到尾时标记 `in the slice`（钩子总是如此），当切片触及它时标记 `thin stand-in`，其余标记 `later`，这些也会连同其步骤出现在 Out of scope 中。他们没有说明的标记以 *(guessed)* 结尾。系统性想法的 Skeleton 行会指明相同的系统。他们没有指定任何系统：省略该章节。
- **Out of scope：** 只包含表格中标记为 `grow it`、`add it as a feature`、`change it after play` 或 `needs a server` 的 Later 行，附带其步骤（`- a career of cups: grow it`）；标记为 `not tested yet` 的行不写入简报。然后是所要求的在线或设备功能，以及改为构建的内容。
- **Core loop：** 每个步骤一个要点：玩家做什么、它改变了什么、他们获得了什么、它如何重复或失败、他们如何重新开始。混搭的 Leads 行放在它下面。
- **Build order：** 第 1 步是切片：一个紧凑、完整的短会话，包含目标和失败方式。系统性想法（四个或更多系统，每个都与另外两个交互）会真正构建核心动作，其他每个系统都作为连接到其他系统的薄桩；Core loop 下的 Skeleton 行会逐一指明。
- **Intent：** 只包含用户的话（*you said*）、指定的参考（from <reference>），或者对于 "you pick" 的目标或失败，*no goal to reach* 或 *soft or no failure*（*provisional*）。其条目：*no goal to reach* · *soft or no failure* · *payoff builds* · *staged failure* · *needs N players* · *outside the window*。通常为空。
- **他们要求复制的游戏**（"make X"、"a clone of X"、"X with the same UI"、"X's characters"）：绝不构建复制品。先问一个问题："An original game in the genre of X, or X with your own twist?"，构建他们选择的，Avoid 得到 "X's name, art, characters and UI"。新名称或 "original" 标签不会改变这条规则。作为参考提到的游戏（"a city builder like Manor Lords"、"like Dark Souls"）不需要提问。

## 5. 展示简报

展示整份简报，然后在下面显示这些行：

```text
Effort: this session's · "build it at medium" is cheaper and quicker, with a thinner game
Engine: web (<mark>) · Your goal: <goal> (<mark>)
Model: <the model you run on> · the one-shot is tuned on Opus: /model switches before Build it
Guessed: <each field you filled, in a few words>
Writes: design/game-brief.md, prototypes/<name>/
```

- **Effort** 是本次会话的：会话自己构建游戏（构建文件说明了如何构建），high 会做出最深的游戏。在写这一行之前，在 shell 中运行 `printenv CLAUDE_CODE_EFFORT_LEVEL`（无输出表示未设置）。如果打印出值，则固定了本次会话和每个 agent 的努力程度，该行读作 `Effort: set by CLAUDE_CODE_EFFORT_LEVEL outside Claude Code Game Studios (change it there for another)`。
- **不提供价格或时间。** 简报不提及成本或分钟数，在 Build it 之前也不估算它们；如果被问到，就说这取决于游戏的规模和努力程度。
- **只有在用户指定时才降低努力程度**（"build it at medium"）；xhigh 也一样，绝不提供 max。将决定权留给你的回答（"medium is fine if it's cheaper, you pick"）保持本次会话的努力程度，回复用一行说明权衡："Keeping this session's effort: a lower one is cheaper and quicker, and makes thinner games." 他们指定的选择会显示在该行上，写作 `Effort: <it> (on a builder)`，由 builder 以该努力程度运行构建；如果没有 Agent 工具，或该工具没有 `effort` 输入，该行写作 `Effort: this session's (type /effort <it> before Build it)`。
- **Engine** 是 web：当设置了 `engine.name: Web` 或他们要求浏览器时标记为 *you said*，否则为 *guessed*。要求了引擎但未设置时：`Engine: web now; <engine> after you've played it`，并且 `/setup-engine` 是交接的 Next 行。
- **Your goal** 是 jam、learn、hobby、portfolio、sell、early_access、publisher、mobile 或 other 之一：设置了 `project.goal` 时使用它，否则来自他们的话，否则为 hobby（*guessed*）。
- **Model** 仅在非 Opus 时显示（Sonnet、Haiku 或其他厂商的模型）。
- **Writes** 仅在还没有简报时指明 `design/game-brief.md`；已有简报时，写作 `Writes: design/game-brief.md (its new sections), prototypes/<name>/`。在另一款游戏的简报旁边（第 1 节）时，说明是哪一种方式：`Writes: design/game-brief.md (<old title>'s stays in prototypes/<its name>/brief.md), prototypes/<name>/`，或 `Writes: prototypes/<name>/ (design/game-brief.md stays <old title>'s)`。如果有粘贴的图片需要保存，也会指明 `references/`。

使用提问工具询问："Build this?" 选项：Build it / Change something。

- **Change something：** 询问要更改什么，然后再次展示简报。更改是用户的话：在简报上不加标记。
- 只有明确的 Build it 才会继续。在自主自动化模式下，将简报记录为决策并继续。

## 6. 点击 Build it 之后

1. **文件夹名称：** 标题转为小写，空格用连字符，最多 40 个字符。当 `prototypes/<name>/` 已存在时，询问：继续那款游戏，还是在旁边以另一个名称开始新游戏。
   - **继续那款游戏：** 不写入本简报的任何内容。那款游戏就是他们所指的，他们要求的是对它的更改：One-shot 4，使用他们的话。
   - **在旁边开始新游戏：** 名称加 `-2`（或下一个可用的数字），用一行说明。
2. **编写简报** 到 `design/game-brief.md`，如所示，Keep empty。仅存在于 `prototypes/<name>/brief.md` 的简报（第 1 节）在 `one-shot-new.sh` 创建文件夹之后写入那里（One-shot 2，第 1 节），绝不在此之前：脚本会拒绝已存在的文件夹。
3. **粘贴的图片：** 运行 `bash .claude/scripts/references-save.sh <N> [<N> ...]`，每个 N 是用户作为参考粘贴的图片编号（`[Image #N]`）。对于每个 `saved` 行，在其旁边的 `notes.md` 中添加 `- <file>: take: <what they said of it>`，如果他们什么都没说，则只写文件名。对于 `missing` 或 `not_assessed` 行：用一行说明它未被保存及原因，请他们将文件放入 `references/` 以保留它，并根据你所看到的内容构建。它绝不会阻碍构建。
4. 继续到 One-shot 2。
