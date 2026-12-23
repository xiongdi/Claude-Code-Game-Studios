# /reverse-document — 简报：来自一款游戏

> 属于 `/reverse-document` 的一部分。`SKILL.md` 说明了何时阅读本文件；它所解析的设置以及其后续标题下的规则在此仍然适用。

读取别人已经做好的浏览器游戏（一个 `.html` 文件，或一个包含 `index.html` 的文件夹），并写出它的简报，即 1.3.0 单页格式（`.claude/docs/templates/game-brief.md`），其中它已有的功能标记为已构建，这样下一个故事就是新工作，而绝不会是重建。它会按名称说明自己无法读取的内容，而不是猜测。以 `/reverse-document brief <file or folder>` 运行，或由 `/prototype` 的入口（One-shot 0）为它刚引入的游戏读取。

**本文件内容：** 1 读取现有内容 · 2 信息是否足够？ · 3 阅读代码 · 4 查看它 · 5 简报 · 6 记录 · 7 展示并写入

## 1. 读取现有内容

```bash
bash .claude/scripts/game-read.sh <file or folder>
```

它不写入任何内容。保留它的各行：`title`；`script`（每个脚本及其长度）；`minified`；`network`、`server`、`missing`；`loop`；`input`（及其文件所命名的键码）；`count`（`Math.random`、`Date.now`、`performance.now`）；`save`；`sound`；`other`；`states`；`todo`；`tune`。游戏旁边的 README 或笔记文件也是来源：阅读它、说出它的名字，绝不粘贴它。它的截图（当入口拍摄了它们时）位于 `<folder>/evidence/baseline/`。

## 2. 信息是否足够？

该技能的 Phase 3b，针对一款游戏：

- **`loop none`：** 没有帧循环也没有计时器，因此没有可读取的游戏循环。要说明这一点：“我在其中找不到游戏循环，所以我只能描述页面显示的内容。”简报保留页面标题和截图所示内容；Features 保持为空，并说明原因。
- **每个脚本都是 `minified`：** 其规则无法读取。Features 仅来自截图，每项都标记为 *(guessed)*，卡片也会说明这一点。
- 否则继续。

## 3. 阅读代码

先搜索，再按范围阅读，顺序如下：标题；循环；输入处理器（Controls）；状态或场景名称以及它们之间的转换（Core loop、Goal & fail state）；胜利和失败条件；具名数字和配置对象（后续 `config.js` 迁移会携带的调优值）；声音；存档；网络调用。太长而无法整体读取的文件按节阅读。记录你读过的每个范围，以及每个未读的范围。

**一个 Feature 只有在有证据时才是 `[x]`：** 它在代码中的位置（`file:line`），以及当截图显示它时，是哪一张截图。只计数，绝不评判：`count` 各行按原样写入记录。

## 4. 查看它

查看截图（`first.png`、`start.png`、`play-10s.png`、`play-30s.png`）：Pitch、用文字描述的外观和声音，以及明显存在的内容。没有截图：在记录中说明。

## 5. 简报

在标题下，是该技能的横幅，写明游戏的文件夹；对于入口引入的游戏，用标签 `baseline/<name>` 代替提交。代码无法说明的内容是 `INTENT UNKNOWN`。每个字段都带有模板的标记；只有当本人说过时才不加标记。

| 字段 | 来源 |
|---|---|
| In your words | 本人关于该游戏所写的内容，逐字照录；README 是来源，要说出名字，不要粘贴 |
| Pitch、Genre、Hooks | 代码和截图 *(guessed)*；当标题或 README 说明了它时，为 *(inferred (strong))* |
| Look and references | 游戏自身的外观，用文字描述，来自截图 *(inferred (strong))*：视角、镜头、形状、配色；References：它明显效仿的一款游戏 *(guessed)* |
| First minute | 截图和起始状态显示玩家首先看到和做什么 *(inferred (strong))* |
| Challenge | 它的第一个失败条件何时可能触发，以及什么让它变难，来自代码 *(inferred (strong))*；当它没有失败方式时，留空并说明原因 |
| Controls | `input` 各行及其处理器 *(inferred (strong))* |
| Question | 留空：它不是为回答某个问题而构建的 |
| Core loop、Goal & fail state | 它的状态及其胜利和失败条件 |
| Features | 它所做的每件事都标记为 `[x]`，并附证据（第 3 节）；`[ ]` 仅来自本人的话，或游戏中的普通待办（`todo` 行、“coming soon”按钮）*(inferred (strong))* |
| Keep | 留空：本人说出他们喜欢什么。每个回答成为一行 Keep *(you said)* |
| Avoid、Out of scope | 仅来自本人的话，否则留空 |
| Build order | 第 1 步：游戏引入时的样子，全部 `[x]`；然后是 `[ ]` 项 |
| Games you love / don't | 它明显复制或效仿的一款游戏 *(guessed)* |

**未读取的内容，按名称说明**（在简报的 `INTENT UNKNOWN` 行和记录中；绝不猜测）：

| 行 | 说明 |
|---|---|
| `minified` | 其规则未被读取；Features 来自截图，*(guessed)* |
| `network` | 该文件未被复制，且游戏需要网络才能游玩；之后可在获得同意后于 `vendor/` 中制作副本 |
| `missing` | 页面请求它但它不在那里；截图显示了这会造成什么 |
| `server` | 服务器不在这里；说出需要它的内容 |
| `other` | workers、iframe 和 service worker 未被读取 |
| 未读取的范围 | 按行范围 |
| 任何事物为何如此 | `INTENT UNKNOWN`，绝不写入 Keep |
| 它的感觉如何、是否有趣 | 不从代码读取：Keep 来自本人 |

## 6. 记录

对于 `prototypes/<name>/` 中的游戏，向其 `evidence/door.md` 添加一个 `## Read from the game` 节（缺失时创建）：读取了什么（文件和行范围）、每个 `[x]` 位于何处以及哪张截图显示了它、未读取列表、找到的调优值（名称、值、`file:line`），以及 `count` 各行。`prototypes/` 之外的游戏将记录保留在简报草稿末尾的 `Read from the game` 下，不放在其他任何地方。

## 7. 展示并写入

展示简报和记录的未读取列表，然后询问：“写入这份简报吗？”（`Looks right` / `Change something`）。更正会写入简报 *(you said)*；意图不会一次一个问题地询问。写入：`prototypes/<name>/brief.md`，以及当不存在或这成为正在处理的游戏时的 `design/game-brief.md`；还有记录。仅在得到同意之后。

然后用平实的语言说出下一步：每个 `[ ]` 项都是新工作。对游戏本身的更改按任何更改的方式请求（对于 `prototypes/` 中的游戏，使用 `/prototype`）；`/create-stories` 为每个 `[ ]` 项写一个故事，不为 `[x]` 项写。
