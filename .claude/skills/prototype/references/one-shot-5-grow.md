# /prototype — One-shot 5：扩展它

> 属于 `/prototype` 的一部分。`SKILL.md` 指明了何时阅读本文件；它所解析的设置以及后续标题下的规则在这里仍然适用。

在游玩后的"继续"中，one-shot 可以成为真实游戏的开端：项目根目录下的 Vite 与 TypeScript 网页项目，其数值放在数据文件中，一条规则处于测试之下，并且同种子运行证明它仍然玩法相同。所有内容都从 `prototypes/<name>/` 复制出来；那里的任何东西都不会被编辑、移动或删除，因此两者可以比较，one-shot 永不丢失。

**本文件包含：** 1 问题 · 2 守卫 · 3 参照 · 4 复制 · 5 TypeScript · 6 受测规则 · 7 记录 · 8 交接 · 9 每次一项功能

每一步都以一次只包含其写入文件的提交结束（`git add -- <paths>`，绝不使用 `-A`），因此每一步都可以单独撤销。检查失败会使 grow 停在该步骤：用一行平实的话说明差异所在，以及仍然保持原样的部分。没有 git 时就没有提交或标签，one-shot 文件夹就是备份。

## 1. 问题

游玩后的"继续"（One-shot 3，第 3 节）首先运行守卫（第 2 节）。若引擎已设定且不是 `Web`，或根目录已经扩展过，则不会提供扩展选项：一行说明原因（"游戏仍是一个原型，你可以在这里继续修改：把它移入 <engine> 尚未实现"，"此项目已包含一个已扩展的游戏：这一个继续迭代"），并且他们随时可以请求更改。否则，用 question 工具询问唯一的问题：

"继续迭代，还是把它扩展为真正的网页项目？"

- **扩展它**："它将成为此处的游戏起点：TypeScript，数值放在数据文件中，测试，构建。需要 Node.js，并从 npm 下载网页工具。one-shot 原样保留在 `prototypes/<name>/`。"
- **继续迭代**："它保持为 one-shot：像现在这样请求更改并调校。"

没有选项标为推荐：两者都是好的下一步，选择权在人。继续迭代回到 One-shot 4。扩展它不再多问：这个"是"已涵盖安装（选项中已说明），而下面的其他选择都是直接做出，而非询问。

## 2. 守卫

```bash
bash .claude/scripts/one-shot-grow.sh guard <name>
```

每个 `guard` 行是 `pass` 或 `fail`；有一项失败时退出码为 3。在写入任何内容之前：

- **`node fail`：**"扩展需要 Node.js 22.12 或更高版本；24 是当前的长期支持版本（nodejs.org）。`/prototype` 本身不需要 Node：one-shot 继续可用。"说明找到的版本（若有）。停止。
- **`engine fail`** 或 **`root fail`：**同第 1 节。停止。根目录下的 `index.html` 也会使其失败："本项目顶部有一个 `index.html`。请先把它移入某个文件夹，这样扩展后的游戏才能取代它的位置。"
- **`no_config`：**从入口引入且没有 `config.js` 的游戏：不会生成 `data/config.json`，也不生成调校面板；其数值留在代码中，直到被迁移（One-shot 0 第 9 节）。
- **`clean fail`：**游戏文件有未提交的更改（该行指出第一个）。"提交或撤销 `<path>` 中的更改，然后再说一次 grow。"停止。绝不要为了通过守卫而自行提交、撤销或保留这些更改，即使对方说"你来选"或"直接扩展"：它们属于那个人，选择也归他们。
- **`git none`：**说"不是 git 项目：one-shot 文件夹就是你的备份"，然后继续，不进行提交或打标签。
- **`brief_dirty`：**回顾内容写入两份简报的行尚未提交。它们是那个人的话，所以先只提交这两个文件：`docs: <name> brief after play`。

## 3. 参照（步骤 1）

`one-shot/<name>` 是首次构建的标签；如果 `tag` 行显示 `none`，现在就打上它。grow 从 `commit` 行所指的提交开始，记录中会指明该提交。

```bash
bash .claude/scripts/one-shot-grow.sh replay <name> --as reference --log "<inputs>" [--stop STEP]
```

它按输入从同一种子播放 one-shot 两次（`one-shot-run.sh --log` 的格式：离开标题的操作，然后约一分钟的游戏自身按键，朝向简报中的钩子），并把各行的结果和一张截图保存在 `production/qa/evidence/grow-<name>/`。阅读 scene 和 state 行以了解它走到了哪一步。如果游戏之前就有 `bot.js`，则改为由它来播放，不使用 `--log`。

从入口引入的游戏没有钩子：使用 `--hookless --log "<inputs>"`，将其 `evidence/baseline/inputs.txt` 中的开始与游玩输入放进一个日志。它的 state 行读作 `hookless`，因此比较的是帧与画面。

- **`exact yes`：**两次运行匹配，因此后续运行可以与这一次精确比较。
- **`exact no`：**one-shot 本身不可重复（该行说明两次运行在哪里分道）。grow 继续，仅靠截图与错误进行检查，记录中写明重放为未评估（NOT ASSESSED）。
- **`not_assessed`：**没有任何东西能播放该游戏（没有输入，没有浏览器）：与 `exact no` 相同，但会说明原因。

提交证据文件夹：`test: <name> same-seed reference run before growing`。

## 4. 复制（步骤 2）

```bash
bash .claude/scripts/one-shot-grow.sh copy <name>
```

扩展后的游戏是 Web 项目，因此其代码根目录是引擎表中 Web 的目录 `src/`：本文件中的每个 `src/` 路径都是该根目录。

它复制网页脚手架的工装（以游戏命名的 `package.json`、锁文件、Vite、TypeScript 与 Playwright 配置、`src/hook.ts`）以及仍为 JavaScript 的游戏：页面的标记与样式进入 `index.html`（其头部的 `config.js` 和 `tune.js` 标签被去掉），其内联脚本进入 `src/main.js`，`window.CONFIG` 进入 `data/config.json`（每行一个条目，相同的键、值、范围和种子），其注释进入 `data/config-notes.md`，`assets/` 连同 `provenance.yaml`，`feel-log.md` 进入 `design/feel-log.md` 且不带头部。`src/config.js` 从数据文件设置 `window.CONFIG`，并仅在开发服务器上加载调校面板（`src/dev/tune.ts`）。不会覆盖任何已存在的文件（`EXISTS`）。

- **`left` 行：**它没有携带的内容。一个 `vendor` 文件会变成固定版本的 npm 依赖，版本取自 `assets/provenance.yaml` 所记录（`npm install --save-exact <package>@<version>`），并在游戏使用它的地方导入；若未记录版本，就把它复制到 `assets/vendor/`，导入它，并在交接中说明。对于 `script` 或 `label` 行：把该脚本作为由 `main.js` 导入的模块带入 `src/`，按页面中的顺序。
- **`config_lost`：**JSON 无法保存的值；在代码中根据其他值计算它。

然后执行 `npm ci`（按锁文件的精确依赖树）、`npm run build:single`，以及：

```bash
bash .claude/scripts/one-shot-grow.sh replay <name> --as copy
```

`match yes` 是证明：移入网页项目没有改变任何东西。`match no` 会指出第一个不同的行以及参照中该处的行（`was`）：修正副本直到匹配，绝不更改参照。提交：`feat: grow <name> into a web project, still JavaScript`。

## 5. TypeScript（步骤 3）

按代码的职能拆分 `src/main.js`，并将其迁移到 TypeScript：

- **`src/game/`：**不含浏览器的规则（没有 `document`、`window`、canvas、audio、`localStorage` 或 `location`），因此 Vitest 可在 Node 中运行它们：至少包含简报核心循环中的纯逻辑部分（分数、代价、计时器、等级曲线），作为游戏调用的小型导出函数。状态的类型也放在这里。
- **`src/config.ts`：**导入 `data/config.json`，导出 `CONFIG` 以及游戏使用的实时 `tune` 读取（按文件中的键进行类型标注），并保留 `src/config.js` 中仅开发用的调校面板那一行。
- **绘制工具、声音、输入：**当 one-shot 将它们各自作为一节时，各成一个模块（`screen.ts`、`audio.ts`）。场景和主循环留在 `main.ts`。
- **`src/hook.ts`：**使用脚手架的版本（`params`、`manual`、`clock`、`seedFrom`、`audioContext`、`install`）来替代 one-shot 自己的副本。

行为不发生改变，改变的只是代码的位置和类型：相同的 `rng()` 调用顺序、相同的算术、相同的场景名称，以及 `state` 中相同的键（向 state 添加的键会在运行的行中显示）。重命名、修复和清理是 grow 之后的故事。`strict` 保持开启，`npx tsc --noEmit` 会列出仍待类型化的部分。为每个参数、存档和数据表，以及字段较少的 state 和实体标注类型。代码逐字段、逐种类构建的对象（大型游戏中的敌人、效果和区域）共用一个别名 `type Loose = any`，位于 `src/game/types.ts`：记录中会列出使用它的每一种类，作为仍待完成的类型化。删除 `src/main.js` 和 `src/config.js`，让 `index.html` 指向 `./src/main.ts`，然后 `npm run build:single`（它会运行 `tsc --noEmit`）以及：

```bash
bash .claude/scripts/one-shot-grow.sh replay <name> --as typescript
```

`match yes` 是前后对比的证明。提交：`refactor: <name> in TypeScript, split by what the code does; same-seed run matches`。

## 6. 受测规则（步骤 4）

从脚手架的两个测试开始：`.claude/engines/web/scaffold/tests/unit/rules.test.ts.tmpl` 和 `tests/integration/boot.spec.ts.tmpl`：

- **`tests/unit/rules.test.ts`：**至少一条来自 `src/game/`、且简报核心循环所指名的规则，其值从 `data/config.json` 读取；仅在确切数值是重点时（例如舍入边界）才使用字面量。把该规则破坏一次，看到测试失败，再恢复它。
- **`tests/integration/boot.spec.ts`：**`@boot` 测试，使用游戏的第一个场景；以及通过钩子执行脚本化运行（`?manual=1&seed=`、`press`、`hold`、`step`），使用参照重放的开场输入，断言其行为，并断言相同种子会精确重复。

`npm test` 会运行两者。提交：`test: <name>'s rules under Vitest; boot and same-seed replay under Playwright`。

## 7. 记录（步骤 5）

```bash
bash .claude/scripts/one-shot-grow.sh record <name>
```

仅当引擎未设定时，它才会把 `engine.name: Web` 和 `engine.version` 写入 `project.yaml`（`engine written`）；已设定的 `Web` 保持不变（`engine kept`）。`project.yaml` 中其他内容不变。`claude_md written` 会把 CLAUDE.md 的引擎参考导入指向 `docs/engine-reference/web/VERSION.md`，并像 `/setup-engine` 那样填充其仍为占位符的 Technology Stack 行，使任何会话都不会加载其他引擎的参考。然后：

- **简报：**`design/game-brief.md` 仍是设计记录。根据扩展后的游戏所做的事情标记每个 Features 行：已实现 `[x]`，尚未实现 `[ ]`。Keep、Avoid 和 Out of scope 保持逐字不变；`prototypes/<name>/brief.md` 保持原样。
- **检查：**`npm run build`、`bash .claude/scripts/test-run.sh web`（其 `rule` 行必须为 `web:pass`）以及 `npm run smoke`。失败会在此停止，并指出失败项。
- **记录：**`production/qa/evidence/grow-<name>/grow.md`：五个步骤的表格，包含每项结果（`exact`、`match`、测试计数、检查结果）、查看所用的截图（`typescript.png`）、一行列出未评估（NOT ASSESSED）的内容或"无"，以及一行列出仍为 `Loose` 的内容。在撰写之前，把 `typescript.png` 与 `reference.png` 放在一起查看。

提交（`chore: <name> grown: engine Web, record and screenshot`），当该行说 `written` 时包含 `CLAUDE.md`，然后执行 `git tag grown/<name>`。

## 8. 交接（步骤 6）

用平实的语言：

- **游玩它：**`npm run dev`，然后打开它打印的地址。调校面板在那里，通过反引号键或 `?tune` 打开；它的 Save 区块由 `one-shot-tune.sh .` 写入 `data/config.json` 和 `design/feel-log.md`（One-shot 4 第 5 节适用于扩展后的游戏）。
- **四个命令：**`npm run build`（用于发布的文件夹）、`npm test`（先 Vitest，再 Playwright）、`npm run smoke`（启动测试）、`npm run dev`。
- **已证明的内容：**同种子运行在前后匹配，或为未评估（NOT ASSESSED）并说明原因。
- **接下来：**用你自己的话说明下一个功能：它会在一次会话中构建（第 9 节）、检查并提交。只有在你要求时，或在 studio 模式下，才使用故事（`/create-stories`）。当游戏接近完成时，`/cut` 会提议要削减的内容以及一份打磨清单。

## 9. 每次一项功能

扩展之后，由那个人用自己的话指出下一个功能，并在本次会话中构建它。如果没指出，就提供简报中第一个 `[ ]` 的 Features 行，或者询问它接下来应该做什么。不生成故事、史诗、设计文档或关卡：只有在那个人的要求下，或在 studio 模式（`workflow` 为 `standard` 或 `full`）下，它们才会运行。

- **构建它**：在 `src/` 中构建，其新数值放在 `data/config.json`，并在 `data/config-notes.md` 中各有一行说明。
- **检查它触及的内容：**`npm run smoke`，然后 `npm run build:single` 以及 `bash .claude/scripts/one-shot-grow.sh replay <name> --as story`。打开 `story.png`，与上一次已接受运行的截图并排查看。若功能导致了错误：修复它并再检查一次。当功能改变了玩法时，出现 `match no` 行是预期的：用平实的话说明改变了什么。运行无法到达的部分不会被检查，由那个人的游玩来覆盖。不要编写机器人玩家或你自己的测试。
- **保留或撤销：**展示 `story.png` 以及 `Added: <what>` / `Errors: none | <each> | not checked: <why>`，然后询问"保留这个功能吗？它会成为一个提交。"选项：保留 / 撤销它。保留：在 `design/game-brief.md` 中将其 Features 行标记为 `[x]`（若简报中没有则添加一行），当运行发生变化时执行 `one-shot-grow.sh accept <name>`，然后执行 `git add -- <the files it changed> design/game-brief.md` 和 `git commit -m "feat: <what>" -- <those paths>`。撤销它：还原为它所做的一切编辑；他们的手动编辑保持不变。

然后加一行："准备好时说出下一个功能。"
