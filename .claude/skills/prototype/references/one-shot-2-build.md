# /prototype — 一次性 2：构建

> 属于 `/prototype` 的一部分。`SKILL.md` 说明了何时阅读本文件；它解析出的设置以及其后续标题下的规则在此仍然适用。

一份在高投入下构建的优秀简报能做出最深入的游戏；同样的简报在中等投入下做出的游戏则更单薄。构建只遵循简报和下面的规则，不遵循 Claude Code Game Studios 的其他任何内容：类型表已在简报中完成了它的工作。

**本文件内容：** 1 谁来构建 · 2 规则 · 3 构建它 · 4 首日界面 · 5 小检查 · 6 报告

## 1. 谁来构建

1. 运行 `bash .claude/scripts/one-shot-new.sh <name> --question "<the brief's Question>" --title "<the title>"`。它从精简起始模板创建 `prototypes/<name>/`，并把简报复制到那里。当简报仅存在于 `prototypes/<name>/brief.md` 时（一次性 1，第 1 节），现在按卡片所示把它写在那里，覆盖脚本从 `design/game-brief.md` 复制的任何副本，因为那是另一个游戏的。出现 `exists` 行意味着文件夹已经存在：询问一次性 1 第 6 节的问题（继续那个游戏，或在旁边新建一个）。任何其他失败：说出它打印的内容并停止。
2. **本次会话构建游戏，** 从第 2 节开始，以它自身的投入。只有当简报的 Effort 行指定了用户选择的级别（"build it at medium"）且 Agent 工具具有 `effort` 输入时，才启动构建者：`subagent_type` 为 general-purpose，`effort` 为该级别，不指定模型，在前台运行，并使用填好的整个提示词：

   ```text
   Build the browser game in prototypes/<name>/ from its brief, prototypes/<name>/brief.md.
   Read .claude/skills/prototype/references/one-shot-2-build.md from "## 2. The rules" to its
   end and follow it. Images the brief names: <its references/ files, or none>.
   ```

   Agent 工具没有 `effort` 输入意味着 `CLAUDE_CODE_EFFORT_LEVEL` 固定了每个 agent 的投入：在这里构建它。
3. 开始时说一行，包含开始时间（`one-shot-new.sh` 打印的 `time` 行），不给估计："Building at this session's effort since <time>"、"Building at <effort> effort on a builder since <time>"，或 "Building at the effort CLAUDE_CODE_EFFORT_LEVEL sets since <time>"。

   **在构建或更改进行中被问及要多久，或我们在等什么时：** 先运行 `date +%H:%M`，并计算自开始以来的分钟数（这个 `time` 行，或更改开始时记下的时钟）。绝不要猜测时间。说出它已运行多久以及还剩什么："Running 32 minutes (since 14:05); it is in its last check." 在构建期间，还剩什么来自游戏的 `evidence/` 文件夹，只读不运行：还没有 `self-check.tsv` 意味着它仍在构建；有 `self-check.tsv` 意味着小检查；有 `checklist.tsv` 意味着最后一步，逐行检查简报。在更改期间，那些文件属于第一次构建，说明不了什么：还剩什么就是本次会话所处的一次性 4 步骤（制作它、它的轻量检查，然后是接受问题）。
4. 交接的 Effort 行是真实的：`this session's`、`<effort> (set on the builder)`，或 `set by CLAUDE_CODE_EFFORT_LEVEL`。绝不要写没人设置过的级别。
5. 报告（第 6 节）是交接的材料：构建者的报告回到本次会话，而在本地构建的，这些行直接写在卡片上。检查 `prototypes/<name>/evidence/check-run.yaml` 是否存在；没有它，交接就说 "Not checked: the build recorded no check"。继续到一次性 3。

## 2. 规则

你正在根据简报构建一个浏览器游戏。四条硬性规则：

1. **不用 emoji 美术。** 每个角色、道具、图块、图标和 HUD 部件都在代码中按简报的 Look 绘制，绝不用 emoji 或字体符号（除非简报按名称要求 emoji），绝不用普通矩形或圆形代替角色。每种敌人和单位都有自己独特的轮廓，绝不用一个形状改色或缩放。
2. **不复制游戏。** 具名游戏和该类型的最佳游戏提供数值（一个时机、一个范围、一个数量、什么让一个时刻奏效），绝不提供某个游戏的标志性内容：它按那个游戏的方式实现的机制、它的场景、屏幕布局、角色、名称或小游戏。新名字或"原创"标签不改变这条规则。在构建钩子之前，向 `evidence/nearest-game.txt` 写一行："Nearest game: <name>; this one differs in <what>"。那里没什么可说的就是复制：先改变钩子的形式。
3. **保留简报的用词。** In your words 中的每个外观、视角和参考词（"2.5D"、"flat vector"、"like Manor Lords"）都按名称构建，并列在 `evidence/brief-words.tsv` 中（第 5 节）。无法构建的算作未达成并附上原因，绝不悄悄替换。
4. **可玩且不是轻而易举。** 它启动并能从开始玩到胜利或失败，且简报的 Challenge 被构建，其数值来自该类型的起始值。

以及如何构建：

- **简报就是游戏。** 先 Avoid，再 In your words，然后简报的其余部分。Out of scope 保持在外。Look 和参考、First minute 和 Challenge 按它们所写构建。
- **始终是游戏，绝不是计划。** 构建它并自己运行它。无法运行的游戏绝不报告为完成：报告按名称说明这一点。
- **每个调优数值从第一行代码起就放进 `config.js`，** 带有 `value`、`min`、`max` 和 `step`，每次需要时通过 `tune.<name>` 读取：滑块和 Keep 检查读取它们。游戏逻辑按步运行，绝不按计时器或真实时钟运行。
- **保留起始模板的检查钩子：** 固定步长、时钟钩子、`window.game`（`scene`、`state`、`press`、`hold`、`step`）以及场景名 `play` 和 `figures`：小检查通过它们进行游玩。
- **3D：** 以 10 分钟超时运行 `bash .claude/scripts/vendor-three.sh prototypes/<name> [add-on ...]`，然后遵循它的 `mode` 行（`bundled`：在 config.js 上方放一个 `<script src="vendor/three.js">`；`served`：一个 import map，报告给出 `serve` 命令）。在起始模板的 `CHEAP` 下（每个检查都要求它）：无抗锯齿、像素比 0.5、无阴影、无后期效果。绝不要为慢速无头截图调优游戏。
- **慢速检查可以在后台运行，** 同时你在同一轮中做别的事。在报告前收集每一个；绝不要以等待一个检查结束你的回合：一个永远不会到来的通知会让构建结束而什么都没交接。
- **不浪费。** 每一分钟都投入游戏。按小检查中写明的命令检查它，总共约 5 分钟；绝不要为了了解它们而阅读脚本。不要写自己的机器人玩家、模拟器、探针或测试框架，也不要自己无头地玩任何东西。小检查无法展示的，卡片按名称列为未检查，由用户的游玩来覆盖。
- **被沙箱阻止的浏览器：** 带有 "no headless shell to try" 和 `socket() failed: Operation not permitted` 的 `not_assessed` 行是 Claude Code 的沙箱：在沙箱外安装一次 shell（`npx playwright install chromium-headless-shell`），然后再次运行该步骤。被拒绝或失败：继续，报告按名称说明无法运行的内容。

## 3. 构建它

- **切片：** 构建顺序第 1 步，包含目标和失败方式：一个开始、一个爬升和一个结束。单薄是常见的失败：一个动词且没有任何可构建的东西不算完成。简报的 Features 是各个部分；其上的类型必备内容被构建，而不是跳过。
- **你的系统，** 当简报有它们时：每个 `in the slice` 系统真正构建，每个 `thin stand-in` 在那里，以最简单的方式工作并连接到其余部分，每个 `later` 像 Out of scope 一样排除在外。
- **第一分钟** 按简报的 First minute 所述进行，通过做来教。
- **挑战** 在简报的 Challenge 所述时到来，并逐步升级。其数值从 `config.js` 中该类型的起始值开始；用户游玩后的笔记移动它们，绝不是脚本。
- **外观：** 简报的 Look 和参考，其视角和相机按名称。`figures` 场景并排绘制每种敌人和单位，每个下方有其名称。提示词中命名的图像是参考：它指导构建，绝不复制进来，除非其旁边 `notes.md` 中的一行标记为 `use` 的文件，它进入 `assets/` 并带有 `origin: you`。
- **声音** 通过 Web Audio，当简报给出它时。
- **一台机器上两到四名玩家，** 当简报要求时：分屏、共享视图或热座，为本游戏编写。

## 4. 首日界面

根据简报的 Goal & fail state 及其 Intent 行，决定：目标、失败（硬、软或无）、会话之间保留什么，以及重新开始清除什么。

| 界面 | 何时构建 |
|---|---|
| 开始：标题和控制 | 始终 |
| 暂停 | 游戏实时运行 |
| 游戏结束和重新开始 | 失败是硬的 |
| 重新开始或重置，且无游戏结束 | 失败是软的或无，或*没有要达成的目标* |
| 结果 | 游戏有结束 |
| 静音 | 游戏发出声音 |

控制显示在屏幕上，使用标准默认值：除非简报要求，否则不反转。一个编排的失败（游戏故意"崩溃"）会恢复，其界面说明它是游戏的一部分。

## 5. 小检查

遵循 `references/one-shot-2c-self-check.md`（与本文件相邻）。几个廉价固定检查，约 5 分钟：它无错误打开，查看一张游玩截图，几个脚本按键显示它响应，简报的用词被构建且没有用 emoji 绘制任何东西；一轮修复，然后根据截图和代码的简报清单。运行就是这一行：`bash .claude/scripts/one-shot-check.sh prototypes/<name> --keys "Enter ArrowRight:1.5 Space wait:1"`，包含离开标题的按键和几秒钟游戏自身的按键。

## 6. 报告

以这些行结束，用于交接：

```text
How to play: <controls>
Small check: <each of the four rows: passed, failed or not assessed, and why>
Brief checklist: <passed> of <items>; <each item that is not a pass: id, its words, missing | broken | not assessed (why)>
Fixed: <what the fix round changed>
Nearest game: <name>; this one differs in <what>
Not as you said: <a brief word missed>: <why>
Still broken: <what>
Guessed: <what you decided that the brief did not say: taste, feel, the hook's numbers>
Shot: <the play screenshot's path>
```

当 Fixed、Not as you said、Still broken 和 Guessed 为空时省略它们。
