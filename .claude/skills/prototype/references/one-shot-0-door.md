# /prototype — 一次性 0：引入

> 属于 `/prototype` 的一部分。`SKILL.md` 说明了何时阅读本文件；它解析出的设置以及其后续标题下的规则在此仍然适用。

对方已经有一个能在浏览器中运行的游戏：一个 `.html` 文件，或一个包含 `index.html` 的文件夹。这一步会原样引入一份副本，以便像一次性项目那样对它进行修改、调优和扩展。原始文件只会被读取：其中的任何内容都不会被编辑、移动或删除。

**本文件内容：** 1 何时运行 · 2 先查看 · 3 唯一的问题 · 4 复制、提交、打标签 · 5 截图 · 6 简报 · 7 其文件来自何处 · 8 来自引擎或工具的导出 · 9 引入之后

## 1. 何时运行

`/prototype --from <path>`，或一条未带该参数却引入游戏的消息（指向游戏的路径、"bring in my game"）。当 `/start` 在项目中发现游戏时，会把用户送到这里。

## 2. 先查看

```bash
bash .claude/scripts/door-in.sh <path> --dry-run
```

它不写入任何内容。它的各行会说明发现了什么：

- **`kind game`：** 继续。`name` 行是将要使用的文件夹名（来自页面标题），`file` 行列出每个文件及其大小，`skipped` 列出被排除的内容及原因，`big` 标出超过 50 MB 的文件。
- **`kind export <what>`：** 由引擎或工具制作（Godot、Unity、Construct、Twine……）：见第 8 节。
- **`kind web_project`：** 它带有 `package.json`，因此有自己的构建。说："这是一个自带构建的 Web 项目。`/setup-engine web` 会按现状围绕它设置 Claude Code Game Studios。"然后停止。
- **`kind not_a_game`：** 用平实的语言说明缺少什么（"我在里面找不到游戏：页面没有脚本"），并索要正确的文件。停止。当 `refused` 行指出了该文件夹的页面（一个以自身名称保存为单页的游戏）时，询问是否引入该页面；若回答是，则用其路径重新执行这一步。

## 3. 唯一的问题

用提问工具询问："将 <页面标题> 原样引入为 `prototypes/<name>/`，提交并打上标签 `baseline/<name>`？"在其下方用平实的行说明：有多少个文件、多大，排除了什么（`skipped`），是否有超过 50 MB 的文件，以及当原始文件位于本项目内时，它留在原处，而副本才是你将修改的那一份。

- 选项：**引入** / **暂不**。没有 git 时：**在此启动 git 并引入** / **不启用 git 直接引入** / **暂不**。
- 这一次确认涵盖复制、提交和打标签。在第 6 节之前不要再问其他问题。

## 4. 复制、提交、打标签

```bash
bash .claude/scripts/door-in.sh <path>
```

它逐字节复制每个文件（单个文件会变成 `index.html`），将每份副本的 SHA-256 与原始文件核对（`copied <n> same`），并告知 git 保持游戏字节原样（`attributes`）。然后，在有 git 的情况下：

1. `git add -- prototypes/<name>`
2. `git commit -m "feat: bring in <name> as it is" -- prototypes/<name>`：只提交游戏的文件。
3. `git tag baseline/<name>`
4. `bash .claude/scripts/door-in.sh --verify <name> <path>`：每个 `verify` 行都必须显示 `same`。若有不同或缺失，则中止引入：说明是哪个文件，并说明没有做其他任何事。

没有 git 时：说"这不是 git 项目：你的原始文件就是备份，没有检查点。"

## 5. 截图

在不改动游戏的情况下稍微玩一下，以便之后每次修改都能与引入时的状态对照检查。首先从代码中读取其操作方式：它的 `keydown` 监听器检查哪些按键，哪个按键开始游戏（`Enter`、`Space`、点击），以及哪些按键用于移动和行动。然后：

```bash
bash .claude/scripts/door-in.sh --shots <name> --start <start keys> --play "<a few seconds of play>"
```

`--play` 是 `one-shot-run.sh` 所读取的输入日志（`KeyW:1 KeyJ KeyD:1 Space`），重复填充 30 秒。由按钮或按钮菜单启动的游戏使用 `click:text=<its words>`（空格用下划线：`click:text=Start_game`），它会先将按钮滚动到视野内；一次运行的 `text` 行会说明页面显示了哪些文字以及位置。它会对一个临时副本以相同方式运行四次，不改动游戏：第一屏、按下开始键之后、以及游玩 10 秒和 30 秒之后，连同输入一起存入 `evidence/baseline/`。查看这四张图片。

- **`blank`：** 该屏幕没有绘制任何内容。说明这一点；等待点击的第一屏可能是空白的。
- **`errors` 大于 0：** 未改动的游戏抛出了错误；如实说明。这些是游戏自身的错误。
- **`not_assessed`：** 该次运行无法游玩（此处没有浏览器，或页面必须通过服务器提供）；说明是哪一种以及原因。

然后运行 `bash .claude/scripts/door-in.sh --after <name> <path>`：它会添加 `assets/provenance.yaml`（第 7 节）、`evidence/door.md`（游戏来源记录，包含每个文件的哈希），以及在项目的 `.gitattributes` 中添加一行，使游戏字节在项目的任何副本中都保持原样。这些都不会改动游戏引入的任何文件。

## 6. 简报

阅读 `.claude/skills/reverse-document/references/from-a-game.md`，并针对 `prototypes/<name>/` 遵循其第 1 至 6 节：它将游戏读入简报及其 Features，已构建的功能标记为 `[x]` 并在 `evidence/door.md` 中附上证据，并列出无法读取的内容。若没有该文件，则此步骤关闭：用一行说明，写出 `brief.md`，包含标题、对方关于该游戏的描述，以及留给他们填写的 Features 列表，然后继续。

然后是卡片，若某行没有内容则省略该行：

```text
<Pitch> · <Genre> · Controls: <controls>
Brought in: <source> → prototypes/<name>/ (<n> files, <size>) · tag baseline/<name>
Made with: <plain HTML and JavaScript | <library> from the network | ...>
Has: <the [x] Features> · Next: <the [ ] Features, or "tell me what you want next">
Keep: tell me what you love about it, and I'll never change it without asking
Origin: unknown for <n> files: tell me if you made them, and how
Fan game: <reference>'s name, art, characters and UI stay its owner's: build and learn freely, not to sell or publish
Not read: <each not-read item, with why>
Checked: <the four screenshots, and what they reached> · not assessed: <what, and why>
Writes: prototypes/<name>/brief.md, assets/provenance.yaml, evidence/, .gitattributes [, design/game-brief.md]
```

在写简报之前询问："写出这份简报？"（`Looks right` / `Change something`）。若回答是，提交引入步骤添加的内容：`git add -- prototypes/<name> .gitattributes`，然后 `git commit -m "docs: brief and screenshots for <name>" -- prototypes/<name> .gitattributes`。`design/game-brief.md` 会随之写出，与任何一次性项目一样。

## 7. 其文件来自何处

引入的每个文件都列在 `assets/provenance.yaml` 中，带有其 `sha256` 和 `origin: unknown`。目前没人知道它是由人、AI 制作还是购买的，因此在对方说明之前保持 unknown。当他们说明时（"我用 Claude 做的"、"音乐来自 CC0 素材包"），设置这些条目的 `origin`（`ai` 并附 `tool`、`you`、`cc0`、`licensed`）。

**同人游戏：** 当游戏使用了某个具名游戏的名称、角色、美术或 UI（其标题、文本或文件表明了这一点）时，无论目标如何，卡片都会显示上面的 Fan game 行。仅仅玩法相似的游戏不需要。

## 8. 来自引擎或工具的导出

`kind export <what>` 行意味着其代码由该引擎或工具制作，因此修改应回到该工具中进行：在此处修改的导出会在下次导出时丢失。它改为作为重制的参考引入：

- 同样的问题，针对它措辞："将 <title> 作为参考引入到 `references/<name>/`，以便在此处基于它制作新游戏？"然后 `door-in.sh <path>` 将其复制到那里。不打标签，不提供 `config.js`。
- 其第一屏的一张截图：`bash .claude/scripts/page-shot.sh references/<name>/index.html references/<name>-first.png`。
- 根据可见和可读的内容制作简报（Twine 段落和 Bitsy 文本是可读的），然后提供：**在此重制**，它会基于该简报构建一个新的一次性项目（一次性 1）。
- 对于 Godot 或 Unity，还要说："若要继续开发这个游戏本身，请引入其项目而非导出，并运行 `/setup-engine`。"

## 9. 引入之后

- **调优数值**（在简报之后）："把它的调优数值移入 `config.js`，这样你就能用滑块调优？这会成为检查点迭代 1；基线保持引入时的样子。"若回答是：设计师会调优的数值（速度、伤害、时序）变成 `window.CONFIG` 条目，带有 value、min、max 和 step（仅当游戏有带种子的随机时再加 `seed`），代码读取 `tune.<name>`，页面增加 `config.js` 和 `tune.js` 行（`one-shot-files.md`）。然后 `bash .claude/scripts/door-in.sh --shots <name> --check` 必须四次都显示 `same`：游戏仍然与引入时完全一样地运行。像一次性 4 提交修改那样提交它。若回答否：则在没有滑块的情况下修改，除非他们要求调优，否则不再询问。
- **然后**，在交接之后它就是一个一次性项目：每次修改都按一次性 4 进行，每次一个检查点。跳过一次性 3 第 3 节中的游玩请求：他们在引入之前已经玩过了。
- **回到起点：** `baseline/<name>` 就是它引入时的样子（一次性 4，回到起点）。
- **Claude Code Game Studios 的游戏状态钩子**（`window.game`）不由引入步骤添加：它是对方可以像其他任何修改一样请求的改动。
- **扩展它**与任何一次性项目一样（一次性 5）。
- 引入步骤不会向 `project.yaml` 写入任何内容。
