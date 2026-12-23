# /prototype — 一次性 2c：小型检查

> 属于 `/prototype` 的一部分。构建文件会指明何时阅读本文件。

**本文件内容：** 1 写下简要词语 · 2 运行它 · 3 阅读各行，修复一次 · 4 简要检查清单 · 5 记录结果

在写报告之前，先做几项成本很低的固定检查：游戏打开时没有错误，查看过一张游玩截图并与简要说明对照，用几个脚本按键确认游戏有响应，人物的词语已构建，并且没有任何东西是用 emoji 绘制的。总共大约 5 分钟的检查。这是一次冒烟测试，而不是对趣味性或难度的评判：交接之后人物的游玩才是那项检查。不要写机器人玩家，也绝不要用脚本调整挑战难度；难度来自该类型的起始值以及人物游玩后的笔记。

| # | 行 | 通过条件 |
|---|---|---|
| 1 | boots | 运行结果显示 `crash`、`error`、`nonfinite` 或 `uncaught` 均不高于 0，且没有空白屏幕 |
| 2 | shot | 一张游玩截图已保存在 `evidence/` 中，并且你查看过它 |
| 3 | brief words | In your words 中的每个 look、view 和 reference 词语都出现在 `evidence/brief-words.tsv` 中，并且 `evidence/nearest-game.txt` 写明了最接近的游戏以及本游戏与之的不同之处 |
| 4 | emoji and outlines | 游戏代码中没有 emoji，并且 `evidence/figures.png` 显示每种敌人类型和单位都有各自的轮廓 |

## 1. 写下简要词语

`evidence/brief-words.tsv`：In your words 中的每个 look、view 和 reference 词语（"2.5D"、"isometric"、"flat vector"、"like Manor Lords"）各占一行：`<word>` TAB `<游戏如何呈现它>` TAB `<展示它的截图>`，或 `<word>` TAB `miss: <原因>`。

## 2. 运行它

```bash
bash .claude/scripts/one-shot-check.sh prototypes/<name> --keys "<inputs>"
```

`--keys` 是一段短运行，采用 `one-shot-run.sh --log` 的格式：离开标题画面的操作（`Enter`、`click:text=Start`），然后是几秒钟游戏自身的按键（`ArrowRight:1.5 Space wait:1`）。它从全新开始游玩一次，在停止处截图（`evidence/play.png`），测量该屏幕上的文本，然后再次在无输入的情况下播放这些按键，以查看游戏是否有响应。它会写出 `evidence/self-check.tsv`。然后拍摄图形：

```bash
bash .claude/scripts/page-shot.sh prototypes/<name>/index.html prototypes/<name>/evidence/figures.png --query scene=figures
```

`not_assessed` 行说明哪些内容无法运行以及原因：没有浏览器、浏览器停止运行、需要服务器提供的 3D 游戏，或起始模板的检查钩子被移除。修复属于你的部分（把钩子放回去）；仍然无法运行的行在报告中按名称记为*未评估*，绝不记为通过。绝不要为了让检查能运行而修改游戏，也绝不要调试检查脚本。`capped` 截图是在实时中重新拍摄的：使用那张图片。

## 3. 阅读各行，修复一次

- **查看 `play.png`** 和 `figures.png`，对照简要说明中的 Look 和参考：视图和相机如所述，每个图形都已绘制，没有两种敌人类型或单位共用同一个轮廓。
- **`crash`、`error`、`nonfinite`、`uncaught` 高于 0，`console` 错误，空白 `screen`：** 修复。
- **`responds same`：** 按键在游玩中没有改变任何东西。先检查按键（游戏自身的控制，在离开标题画面之后）；忽略自身控制的游戏需要修复。
- **`text`** 超出窗口、在 1080p 下小于 14 px 或对比度低于 3:1，以及 **`overlap`**（两段文本共享较小文本框的四分之一）：移动、调整大小或调整间距。
- **`stuck`、`noexit`、`norecover`：** 输入时屏幕冻结、结束画面困住玩家，或预设的失败从未恢复：修复。
- **`briefword ... unlisted` 行：** 构建该词语，或用 `miss: <原因>` 列出它。
- **`art emoji` 行：** 改为绘制它。
- **没有 `evidence/nearest-game.txt` 行，或该行没有指明任何游戏：** 写下构建规则中的那一行，一个真实的游戏以及本游戏改变了什么。检查只读取该笔记；它从不评判抄袭。

一轮修复，包含第 4 节的修复，然后再检查一次。仍然失败的内容在报告中记为 "Still broken: <row>: <what>"。检查拒绝在一轮中进行第三次运行：此后的修复用其所需的那一次运行来检查（`one-shot-run.sh`、`page-shot.sh`），绝不再运行整个检查。

## 4. 简要检查清单

简要说明中的每个 Features 项、First minute 句子、Challenge 句子和 Look and references 行都是一个条目，Your systems 中的每个 `in the slice` 和 `thin stand-in` 行也是（stand-in 在它存在并以最简单的方式工作时通过；`later` 的条目不是条目；`conflict` 行是承诺了超出其标记的系统的 Features 项：修复简要说明）：`one-shot-check.sh prototypes/<name> --checklist` 会列出它们及其 id（F1、M1、C1、L1、S1...）。写出 `evidence/checklist.tsv`，每行一个：`<id>` TAB `pass`、`missing`、`broken` 或 `not_assessed` TAB `<证据>` TAB `<你看到了什么，或为什么无法检查>`。证据是磁盘上已有的展示它的截图，或游戏代码中构建它的位置（`index.html:214`）。不要为每个条目进行新的运行。`pass` 表示"它存在并做了该行所说的事"，绝不是"感觉对了"。修复轮之后仍然不存在的条目保持 `missing` 或 `broken` 并写入卡片。任何截图或代码行都无法展示的条目（声音、感觉行）为 `not_assessed` 并附上原因，绝不记为通过。

## 5. 记录结果

```bash
bash .claude/scripts/one-shot-check.sh prototypes/<name> --record boots=pass shot=pass outlines=pass
```

这三项各自为 `pass`、`fail` 或 `not_run:not-assessed:<why>`。脚本会读取简要词语、emoji 和检查清单本身，将步骤时间记录为一项度量，并拒绝其各行未显示的通过、未列出的检查清单条目或没有证据的通过，同时说明原因：修复该问题并再次运行它。
