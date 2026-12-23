# /prototype — 一次性 4：修改它

> 属于 `/prototype` 的一部分。`SKILL.md` 说明了何时阅读本文件；它解析出的设置以及其后续标题下的规则在此仍然适用。

对方已经玩过并提出了修改要求。在不触碰他们喜爱的部分的前提下完成修改，让简报保持同步，并把对方接受的每一次修改都变成一个可以回退的检查点。一条消息中的多个要求算作一次修改，除非对方要求拆分成多轮（第 4 节）。

**本文件内容：** 1 哪一款游戏 · 2 再次阅读 · 3 对方的手动编辑 · 4 检查要求 · 5 进行修改 · 6 让简报保持同步 · 7 接受前检查 · 8 接受或撤销 · 回退 · 分享它

## 1. 哪一款游戏

刚刚交付的那款游戏，或者对方点名的那款。它的简报是 `prototypes/<name>/brief.md`，如果 `design/game-brief.md` 也属于同一款游戏，则也包括它（`one-shot-files.md`，The folder）。已经展示但尚未接受或撤销的修改要先处理：在开始下一次修改之前先再次询问。

## 2. 再次阅读

在每次修改之前，按章节阅读该游戏的简报，并按照 `one-shot-files.md` 所述阅读对方的参考资料：再次阅读 `notes.md`，以及自构建以来新增的任何文件。

## 3. 对方的手动编辑

运行 `git status --short -- prototypes/<name>` 和 `git diff HEAD -- prototypes/<name>`，当 `design/game-brief.md` 属于这款游戏时，也把它加到这两条命令中。其中不是你做的改动就是对方的手动编辑：保留它，绝不撤销它，并在 Changed 行中说明它（第 8 节）。如果手动编辑移动了某个已固定的 Keep 值，也要移动它的固定值：并说明这一点。`evidence/` 中的文件属于检查，绝不是手动编辑。如果没有可比较的提交，说明一次："Hand edits are not tracked: nothing is committed yet."

## 4. 检查要求

在改动任何东西之前，先对照简报的 Keep、再对照 Avoid、最后对照 Out of scope 检查该要求：

- **Keep：** 如果要求会改变某个 Keep 行所指的内容，或移动它的某个固定值：先询问，"This changes <the Keep line>. Change it anyway, or keep it and <another way>?"
- **Avoid：** 如果要求违背某个 Avoid 行：以同样的方式询问。
- **Out of scope：** 如果要求的是简报中排除的内容：询问是否要将其纳入。

如果对方同意，简报随游戏一起修改（第 6 节）：重写或删除 Keep 行及其固定值，删除 Avoid 行，把该项移到 Features。不触及其中任何一项的要求直接进行。如果无人响应（自主自动化模式），保持该行不变，换一种方式提出要求或干脆不提，并记录原因。

**大要求一次性全部完成。** 当备注要求的不止是调参，而是多项修改，或一项大修改（新的阵容或阵营、许多新单位或关卡、所有对局之间的重新平衡、新的外观）时，一次性全部完成，不给出时间或成本估算。

**修改只做备注所说的内容。** 只有在对方要求时才提供更大的重构，绝不主动推荐。

- **对方要求拆分**（现在或在你开始之前）：按本文件所述完成第一轮，接受或撤销它，然后交回给对方游玩。下一轮等待对方的指示，他们游玩后的备注可能会改变它。绝不自己提出或建议分轮。
- **调参，或一项小修改**（一个修复、一个新东西）直接进行。
- **无人响应：** 一次性全部完成。

开始进行修改时记下时间（`date +%H:%M`）：如果被问到花了多长时间，按 `one-shot-2-build.md` 第 1 节所述回答。

## 5. 进行修改

- 调参写入 `config.js` 的值中（`one-shot-files.md`），绝不写入游戏代码。
- **太简单，或每个部分都一样：** 至少添加一条提高压力或提供新选择的规则（升级的威胁、追逐、新的危险或工具），然后再调整数值。仅靠数值无法回应这条备注。
- **来自调参面板的值：** 以 `Tuned in the panel: <name>` 开头的粘贴块是对该游戏的一次修改。运行 `bash .claude/scripts/one-shot-tune.sh prototypes/<name>`，把它的每一行作为带引号的参数传入，并在对方说明了原因时加上 `--why "<their words>"`。它会把每个值连同其 feel-log 行写入 `config.js`，其行会指出它没有改动的内容：`moved`（自对方调参以来 config.js 已更改：询问保留哪一个）、`out_of_range`、`unknown` 和 `unreadable`（值跨越多行：由你自己写入该值）。如果调参后的值移动了某个已固定的 Keep 值，也要移动它的固定值，就像对方的手动编辑那样：并说明这一点。如果对方要求保留他们的调参但没有提供块，说："Press ` in the game, then Save, and paste what it copies here."
- **按请求提供调参面板：** 当对方要求自己调参（"let me tune it"、滑块），而游戏没有 `tune.js` 时，运行 `bash .claude/scripts/one-shot-new.sh <name> --add tune.js` 并按其开头注释所述接入。然后告诉对方："Press ` in the game for live sliders; Save copies the values: paste them here to keep them."


- 构建的规则仍然适用：谁获胜（`one-shot-1-card.md` 第 1 节）以及 Never（`one-shot-files.md`）。

## 6. 让简报保持同步

每次修改时，在游戏的简报中（当两份属于同一款游戏时，两份都要）：

- **用你的话：** 把对方所说的原话逐字添加在以 `After play:` 开头的一行中。已有的内容绝不重写。
- **Keep：** 对方说他们喜爱的每一件事都变成一行用他们的话写的内容，标记为 *(you said)*，然后是其背后当前的 `config.js` 值（如果有的话）：
  `- the dash feels snappy *(you said)* · pins: dash_speed 14, dash_time 0.12`
  背后没有值的行（"the music"）没有固定值。绝不添加对方没有说过的行，也绝不在没有对方同意或对方自己手动编辑的情况下移动固定值。
- **Avoid：** 对方拒绝的每一件事（"no screen shake"）都变成一行用他们的话写的内容。
- **Features、Controls 及其余部分** 随游戏一起修改；新增的功能标记为 `[x]`。新增的系统以 `in the slice` 写入 Your systems。

他们在复盘中的最佳时刻，以及他们在游玩时表示喜爱的任何内容，都以同样的方式变成 Keep 行，无论是否有修改。

## 7. 接受前检查

对修改所触及的内容做一次轻量检查。首次构建运行了小检查；修改不再运行它。N 是第 8 节所计数的迭代编号。

1. **Keep：** `bash .claude/scripts/one-shot-check.sh prototypes/<name> --keep` 将简报的固定值与 `config.js` 对照读取，不运行游戏。它的行：
   - **`changed` 或 `gone`：** 修改移动或删除了某个 Keep 行固定的值。把它放回去，或按第 4 节询问。
   - **`unpinned`：** 由你自己对照该行阅读这次修改，并说明你已这样做。
   - **`unreadable`：** 脚本无法读取的固定值：以 `<key> <value>` 的形式重新写入。
   - **`not_assessed keep`：** Keep 列表未被检查；根据该行说明原因。
2. **始终游玩一次：** `bash .claude/scripts/one-shot-run.sh prototypes/<name> prototypes/<name>/evidence/iteration-<N>-play.png --log "<inputs>"`，输入为几秒钟、离开标题画面并使用修改所触及内容的操作。错误是任何 `crash`、`error`、`nonfinite` 或 `console` 行，或高于 0 的 `uncaught`。由修改引起的错误：修复它并再游玩一次。只一次：仍然存在的问题按原样写入块中。`not_assessed` 行（没有浏览器）：块中写 "not checked: <why>"，绝不写 "none"。
3. **查看修改所触及的内容。** 每张截图是 `one-shot-run.sh prototypes/<name> prototypes/<name>/evidence/iteration-<N>-<what>.png --log "<inputs>"`，输入为到达该画面的操作（`--stop <step>` 取自游玩运行的 `scene` 行）：
   - **文本或画面：** 修改所触及的每个画面各一张截图，并用 `--size 800x450`（小窗口，文本最先溢出的地方）再截其中一张。
   - **新内容：** 游玩中每个新东西各一张截图。
   - **平衡：** 不运行；修改说明哪些 `config.js` 值被移动，对方的下一次游玩就是检查。

   总共约 5 分钟。不要编写自己的机器人玩家、探测程序或无头游玩；绝不重新运行整个小检查。这些运行无法展示的内容，块中说明未检查，由对方的下一次游玩覆盖。
4. **记录它：** 向 `prototypes/<name>/evidence/changes.tsv` 添加一行：`iteration <N>` TAB `<what changed>` TAB `errors: none`、错误行，或 `not checked: <why>` TAB `<the shots' paths>`。

**通过门引入的游戏**（`evidence/door.md`）没有检查钩子。第 1 步中因没有 `config.js` 而产生的 `not_assessed keep` 行：由你自己对照每个 Keep 行阅读这次修改，并说明你已这样做。第 2 步是 `bash .claude/scripts/door-in.sh --shots <name> --check`：再次运行门的四次运行，使用 `evidence/baseline/inputs.txt`。错误是其中高于 0 的 `errors` 行，`not_assessed` 行是 "not checked: <why>"。每个 `differs` 行是一个不再与引入时相同的画面：查看它，因为修改可能有意移动它。第 3 步的截图是 `one-shot-run.sh prototypes/<name> <png> --hookless --log "<inputs>"`，使用 `inputs.txt` 中的开始和游玩输入，截取到到达该画面为止。

## 8. 接受或撤销

展示最能体现修改的 1 到 3 张截图，然后是此块：

```text
Changed: <what, from → to>
Errors: none | <each, in a few words> | not checked: <why>
```

用问题工具询问："Accept this change? It becomes checkpoint iteration <N>." 选项：Accept / Undo it。问题是回复中的最后一项。

- **接受：** `git add prototypes/<name>`，当 `design/game-brief.md` 属于这款游戏时也包括它，然后 `git commit -m "iteration <N>: <what>" -m "Brief: <the brief's path>" -- <the paths added>`：这些路径使其他所有文件都不进入提交，无论是否已暂存。N 是 `git log --oneline -- prototypes/<name>` 中迭代提交数加一。添加新东西的修改（模式、关卡、存档、菜单、系统）是 `iteration <N>: added <what>`。如果没有 git，说 "Not a checkpoint: this project has no git." 用一行说明发生了什么。
- **撤销它：** 放回你为这次修改所做的每一处编辑，包括简报和 feel log；对方的手动编辑保留。说 "Undone"。

**扩展。** 当对方说扩展它时：`SKILL.md`，One-shot 5。

然后回到你原来的位置：复盘的下一个问题，或对方的下一个要求。

## 回退

"Go back to iteration 2"，或回到首次构建：检查点是 `git log --oneline -- prototypes/<name>` 中的一个提交，或标签 `one-shot/<name>`（`baseline/<name>`：通过门引入的游戏，按引入时的样子）。游戏文件中未提交的更改将会丢失：先询问。然后运行 `git restore --source <commit> -- prototypes/<name>`，当简报属于这款游戏时也包括它，运行轻量检查（接受前检查），并提交为 `iteration <N>: back to <checkpoint>`。
回退也是一个检查点。

## 分享它

当被要求分享或导出游戏时，运行 `bash .claude/scripts/one-shot-share.sh prototypes/<name>`。它生成 `prototypes/<name>/dist/`，即玩家拿到的游戏：调参面板（`tune.js`）和工作文件（简报、feel log、报告、`evidence/`）被排除，页面中的 `tune.js` 标签被移除。
给出该文件夹的路径；对于 itch.io，压缩其中的内容。
`found` 行是脚本无法移除的 `tune.js` 引用：把它从游戏中移除并再次运行。分享 `dist/`，绝不分享游戏自己的文件夹。
