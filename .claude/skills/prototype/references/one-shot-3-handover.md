# /prototype — 一次性 3：交付

> 属于 `/prototype` 的一部分。`SKILL.md` 说明了何时阅读本文件；它所解析的设置以及其后续标题下的规则在此仍然适用。

按此顺序在一次回复中交付：先给截图和卡片，然后把提交问题作为最后一项。玩法环节（第 3 节）只在对方回答该问题之后才开始。

**本文件内容：** 1 交付卡片 · 2 提交与打标签 · 3 试玩，然后给出结论

## 1. 交付卡片

构建报告（`one-shot-2-build.md` 第 6 节）包含卡片所需的内容。检查 `evidence/check-run.yaml` 是否存在：构建已记录其小型检查。然后在 `design/game-brief.md` 及其副本 `prototypes/<name>/brief.md` 中标记简报的 Features：简报清单（`evidence/checklist.tsv`）中通过的每一项标 `[x]`，其余标 `[ ]`；承诺过但仍缺失的项列入 Still to do。
当 `design/game-brief.md` 属于另一个游戏时，只标记副本（`one-shot-files.md`，The folder）。
先展示试玩截图，然后逐行展示卡片文本块，每行的名称按原样书写。任何额外内容都放在卡片下方，绝不能取代卡片：

```text
How to play: <controls>
Open: prototypes/<name>/index.html
Tune: say "let me tune it" for live sliders
Small check: passed <rows> · failed <rows> · not assessed <rows> (why)
Brief checklist: <passed> of <items> pass
  fail <id> <the item's first words>: missing | broken
  not assessed <id> <the item's first words>: <why>
Fixed: <each fix the small check made: what changed>
Nearest game: <name>; this one differs in <what>
Not as you said: <a brief word missed>: <why>
Still broken: <what>
Still to do: <promised but missing>
References: <file> for <what it set>; <sound or link> (note only: not heard | not watched); <n> images not looked at
Guessed: <what the build decided that the brief did not say>
Effort: <the build's effort>
Built in <minutes> minutes
Next: play it first; then /setup-engine <engine>, and /prototype --path engine for what only the engine can answer
Not yet played by a person.
```

Brief checklist 显示每一项未通过的项目，每项一行；若全部通过，则只显示那一行。修复轮次后仍存在的卡死画面、重叠或错误都列入 Still broken。
Effort 行是构建文件中的真实值：`this session's`、`<effort> (set on the builder)` 或 `set by CLAUDE_CODE_EFFORT_LEVEL`。
当 Fixed、Not as you said、Still broken、Still to do 和 Guessed 行为空时省略它们；除非简报的 Engine 行指定了试玩后要用的引擎，或简报的 Out of scope 包含在线游玩或带有其步骤的后续系统，否则省略 Next 行。对于在线游玩，Next 行在引擎部分之后（若有）添加：`real online play needs a server, enough players to fill a game, and money each month to run it: not built yet`。对于每个带有步骤的后续系统，Next 行添加 `<it>: <its step>`（"a career of cups: grow it"）。无法运行的行标为 not assessed 并说明原因；没有浏览器时："Small check: not assessed boots, shot, outlines (no browser here)"，浏览器中途停止时同样如此，并附上 "(the browser stopped: <its FATAL line>)"。"Built in" 从 `one-shot-new.sh` 的 `time` 行计算到构建最后一次检查的 `time` 行。以服务方式运行的 3D 游戏的 Open 行改为 `serve` 命令。"Not yet played by a person" 保持到有人实际玩过为止：你运行的任何东西都不能判断它是否好玩。

References 行仅在对方的参考资料为构建提供了内容时显示：每个被使用的参考资料及其用途（"cave-ui.png for the HUD and palette"）、声音或片段链接及其 "(note only: not heard)" 或 "(note only: not watched)"，以及超出已查看的八张图片之外还有多少张图片。

当简报指定了参考游戏且 Your goal 为 `sell`、`early_access` 或 `publisher` 时，添加一行：参考游戏的名称、美术和标志不能随游戏发布，你可以制作原创替代品。只说一次；它绝不阻碍任何事，学习和 jam 游戏不需要这一行。

## 2. 提交与打标签

首次构建是之后所有更改都可以回退到的点，因此它获得一次提交和标签 `one-shot/<name>`。运行 `git rev-parse --is-inside-work-tree` 查看项目是否有 git。

用问题工具询问："Commit this first build and tag it `one-shot/<name>`, so any later change can be undone back to it?" 选项：Commit and tag / Not now。没有 git 时，第一个选项为 "Start git here, commit and tag"。该问题是回复中的最后一项。

仅在明确回答是时：

1. 没有 git 时：`git init`。
2. `git add prototypes/<name> design/game-brief.md`（当本次构建编写了简报或标记了其 Features 时包含简报）。
3. `git commit -m "feat: one-shot <name>" -m "Brief: design/game-brief.md" -- <the paths added>`：只包含这些路径，无论其他内容是否已暂存。
4. `git tag one-shot/<name>`。

然后，无论回答是或否，都在同一回复中：

1. 用一行说明发生了什么："Tagged one-shot/<name>"、"Not committed"，或失败的步骤及其输出。
2. 继续第 3 节，使用这个游戏。

## 3. 试玩，然后给出结论

连同卡片的 Open 行，原样说：
> "The game is ready. Open `prototypes/<name>/index.html` in your browser and play it. Take as
> long as you need, the way a new player would. Come back here when you're done."

**当他们回答时：** 他们在任何时候提出的更改请求都转到一次性 4（`references/one-shot-4-change.md`），之后本节继续。他们提到的最佳时刻，以及他们表示喜欢的任何其他内容，都成为简报中的 Keep 行（该文件第 6 节）：写下来并用一行说明。当他们说讨厌这个游戏时，它仍然是他们拥有的游戏：提供修复让他们反感之处的选项（推荐）、转向或放弃，并在他们未说明时询问最让他们反感的是什么；修复转到一次性 4。在设置引擎之前制作的一次性游戏，如果现在设置了 Web 以外的引擎：在对方表示喜欢或 Keep going 时，绝不提议将其迁移到该引擎或在那里重建：说出一次性 5 第 1 节给出的那一行。

**一旦他们玩过，** 一次问一个问题，且不问其他：

1. 用纯文本："What was the best moment, and the worst?"
2. 用问题工具："Keep going with it, change direction, or drop it?" 选项：`Keep going` / `Change direction` / `Drop it`。

模糊的回答最多追问一次。然后，在一次回复中：

- **Keep going：** 一次性 5（`SKILL.md`）：它的一个问题，继续迭代或扩展它。
- **Change direction：** 用纯文本询问 "What should the next version keep, and what should change most?"，根据回答编写 `prototypes/<name>/PIVOT-NOTE.md`（保留什么、改变什么：下一份简报会读取它），然后提供下一个游戏：`/prototype <the changed idea, in their words>`。
- **Drop it：** 用一行说明它已被放弃，游戏保留在 `prototypes/<name>/`，然后提供 `/brainstorm` 以获取另一个想法。

**本次会话中无人能试玩：** 不要求结论，也不根据外观推断任何结论。说明它已构建但尚未被玩过，并说明说 "I've played it" 会回到本节。

不写报告、原型索引或其他笔记：卡片、简报的 Keep 行和提交就是记录。
