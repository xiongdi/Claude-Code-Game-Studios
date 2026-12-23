# /setup-engine — Web（浏览器游戏：Vite 与 TypeScript）

> 属于 `/setup-engine` 的一部分。`SKILL.md` 说明了何时阅读本文件；它所解析的设置以及后续标题下的规则在此仍然适用。

当引擎为 **Web**（`/setup-engine web`）时阅读本文件。对于 Web，它取代第 3、6、7 和 7.5 节，并给出第 4、5 和 5.5 节要写入的值；第 8 和 12 节仍然适用。切勿加载 `godot-language-config.md`。

**本文件内容：** W1 已有的 Web 项目 · W2 Node、起始模板与版本 · W3 要写入的值 · W4 参考文档 · W5 脚手架 · W6 构建、测试与查看 · W7 无引擎专家代理

Web 是一套工具链，而非单一引擎（`docs/engine-reference/web/VERSION.md`）：Vite、TypeScript、Vitest 和 Playwright，默认使用原生 Canvas 2D 和 Web Audio。版本以脚手架及其锁文件所固定的为准：切勿查找“最新版”，也切勿在此更改任何版本。

## W1. 已有的 Web 项目

项目根目录下存在 `package.json` 即表示这是一个已有的 Web 项目：按原样记录它，并且**不更改游戏的任何文件**。不做任何转换：其打包器、语言和测试保持原样。对于此类项目，W1 取代 W2 至 W6（W7 以及第 8 和 12 节仍然适用）；脚手架适用于尚无 Web 代码的项目。

1. **读取它：** `bash .claude/scripts/web-detect.sh`。它只读取文件。
2. **`workspaces yes`：** 停止，不写入任何内容：“这是一个 monorepo（<where>）。Claude Code Game Studios 尚未支持工作区：请将某个游戏自己的文件夹作为项目打开，并在那里运行 `/setup-engine web`。”
3. **Node：** `node --version`。W2 的范围是脚手架工具的要求，而非此项目的要求：不要套用。没有 Node：仍然记录，并说明构建和测试要等到安装 Node 后才能进行。
4. **`package_manager ?`**（两个包管理器的锁文件）：询问项目使用哪一个，并列出两个锁文件，然后用 `--pm <name>` 再次运行该辅助脚本。
5. **在写入之前，用一个区块展示记录并确认它**：包管理器及其原因；每个 `command` 行（`-` 不写入，并说明原因）；代码根目录、测试根目录、语言、打包器及版本、测试运行器、库和钩子。然后：
   - **`code_root -`**（没有 `src/`）：询问游戏代码在哪里，提供每个 `code_root_candidate`（`.` 表示扁平结构的游戏）——它将成为 `engine.code_root`。
   - **`test_root … write`**：`engine.test_root` 就是该文件夹。`table`：无需写入。
   - **`test_runner other`**：说明其结果仅通过退出码读取，因此零个测试的运行看起来像是通过。**`none`**：说明在项目拥有 `test` 脚本之前，运行测试的检查将被标记为 NOT ASSESSED。
6. **写入**（第 4、5 和 5.5 节），在确认后，仅写入以下三个文件：
   - **CLAUDE.md**，导入行为 `@docs/engine-reference/web/VERSION.md`：
     ```markdown
     - **Engine**: Web (<bundler> <engine_version>; <library> <range>, when there is one)
     - **Language**: <language>
     - **Build System**: <bundler> — `<build command>` (the project's own scripts; no single-file build)
     - **Asset Pipeline**: the project's own, as it is
     ```
     没有打包器时：`Web (no bundler: the files as they are)`。
   - **technical-preferences.md**：引擎 Web 和语言；W3 的命名默认值，除非项目自身的文件明显使用其他风格（记录它们使用的风格）。无专家行（W7）。
   - **`project.yaml`**：W3 的区块，使用项目的值：`engine.name: "Web"`、`engine.version`（`engine_version` 行；为 `-` 时省略）、`engine.language`、仅在上述被询问时才写入 `engine.code_root` / `engine.test_root`，以及来自非 `-` 的 `command` 行的 `commands`（绝不包含 `install`）。不写 `rendering` 或 `physics`：`package.json` 就是游戏所用内容的记录。
7. **参考文档**（`docs/engine-reference/web/`）描述的是模板的版本（Vite 8、TypeScript 7）。当项目的打包器或版本不同时，用一行说明：API 答案将对照项目自身的版本进行核对，而非固定的表格。跳过 W4 的比对。
8. **构建与测试**，未经询问不安装任何东西。没有 `node_modules/`：展示 `install` 命令并询问，如同 W5 第 3 步所做（它只安装锁文件所固定的内容，且不更改任何文件）。安装被拒绝（锁文件与 `package.json` 不同步）：报告其错误行并停止构建步骤；切勿回退到 `npm install`，它会重写锁文件。`install -`（无锁文件）：安装会写入一个锁文件，因此不要运行它；说明“请按你惯常的方式安装依赖，然后运行 `/smoke-check`”。然后运行 `build` 命令和 `bash .claude/scripts/test-run.sh web`，并报告每一项：命令、退出码、`runner` 和 `rule` 行。`web:no-test-script` 为 `NOT ASSESSED — no tests`。构建只写入项目自己的输出文件夹。
9. **查看：** 从磁盘截取构建产物自身的 `index.html`：
   `bash .claude/scripts/page-shot.sh <build folder>/index.html
   production/qa/evidence/setup-engine-web/01-first-screen.png --software
   --file-access`。`--file-access` 让页面加载其模块脚本以及自身的图像和数据，如同从服务器加载一样。读取图像并说明屏幕上显示的内容，以及任何 `uncaught` 行（游戏自身的错误，Claude Code Game Studios 会报告但不会在此修复）。空白页面且控制台提示来自根目录的文件（`/assets/…`，Vite 的默认 `base`）未加载，则为 `NOT ASSESSED — the build asks for files from the server's root, which a page opened from disk cannot reach`；切勿启动 `commands.run`，也切勿更改游戏的配置来绕过它。
10. **游戏状态钩子**（`hook absent`）：说明没有它时哪些检查会被读取为 NOT ASSESSED（脚本化运行、状态读取、同种子重放；截图和控制台仍会运行）。用一个问题提供它：`Not now`（当对方只是来设置时推荐）/ `Add it as its own change`。未经询问绝不添加。若同意，它是一个带检查点的变更：必须先提交游戏的文件（提交前先询问；若有未提交的更改且未同意，则停止）。然后在游戏入口点旁用游戏自身的语言添加 `window.game`（脚手架的 `src/hook.ts` API：`scene`、`state`、`press`、`hold`、`step`），并连接到其状态和输入；`step` 仅在游戏的循环可被步进时添加（自行管理时间的库，如 Phaser 或 PixiJS，会使重放保持 NOT ASSESSED）。构建、运行测试、展示差异，并在单独提交前询问（`feat: the game-state hook for Claude Code Game Studios' checks`）。

## W2. Node、起始模板与版本（第 3 节）

没有 `package.json`（W1）时，先探测 Node：`node --version`。工具需要 `^22.12 || ^24 || >=26`。

- **缺失或过旧：** 明确说明并停止：“Web 项目需要 Node.js 22.12 或更高版本；24 是当前的长期支持版本（nodejs.org）。请安装它并再次运行 `/setup-engine web`。`/prototype` 无需 Node 即可制作浏览器游戏。”若发现过旧，请说明发现的版本。
- **在范围内：** 用一行说明并继续。

**起始模板：一个问题。** 只问一次，将“无”放在首位并推荐（有提问工具时使用它，否则用纯文本的简短编号列表）：

> 游戏应该用什么来构建？你可以稍后像添加其他包一样添加库。
> 1. **不添加额外内容（推荐）：** 浏览器自带的绘图和声音。对大多数 2D 游戏来说足够，且需要学习的内容最少。
> 2. **three.js：** 用于 3D 游戏。
> 3. **Phaser：** 一个 2D 游戏框架，内置精灵、物理和场景。
> 4. **PixiJS：** 快速的 2D 绘图，适用于大量动态图像和特效。

当对方自己的话已经提到三者之一时，直接采用并用一行说明，而不是提问。答案即为起始模板：`none`、`three`、`phaser` 或 `pixi`。每个都是同样的小游戏（一个标题屏幕和一个移动的方块），用该库绘制，并接入游戏状态钩子，版本为 `VERSION.md` 表格所固定的版本。

`engine.version` 是脚手架固定的 Vite 版本：读取 `.claude/engines/web/scaffold/package.json` 中的 `"vite"` 行。其他固定版本在同一文件以及 `VERSION.md` 的表格中，两者必须一致。起始模板的库固定在 `.claude/engines/web/starters/<starter>/package.json` 中。

## W3. 要写入的值（第 4、5 和 5.5 节）

从脚手架的 `package.json` 读取以下每个版本；所示数字是撰写本文时其固定的版本。

**CLAUDE.md**（第 4 节），导入行设为 `@docs/engine-reference/web/VERSION.md`：

使用起始模板时，Engine 行还会以其固定版本注明其库，例如 `Web (Vite 8.3.4, TypeScript 7.0.2, Phaser 4.2.1)`。

```markdown
- **Engine**: Web (Vite 8.3.4, TypeScript 7.0.2)
- **Language**: TypeScript
- **Build System**: Vite — `npm run build` for `dist/`, `npm run build:single` for one self-contained HTML file
- **Asset Pipeline**: plain files in `assets/`, imported in the code
```

**technical-preferences.md**（第 5 节）：引擎 Web，语言 TypeScript，以及以下命名默认值：类、类型和接口使用 PascalCase（`GameHook`）；变量和函数使用 camelCase（`newState()`）；模块级常量使用 SCREAMING_SNAKE（`STEP`）；文件使用 kebab-case（`rules.ts`）；事件处理程序为 `on<Event>`。无专家行（W7）。

**`project.yaml`**（第 5.5 节），四个区块：

```yaml
engine:
  name: "Web"
  version: "8.3.4"
  language: "TypeScript"
  rendering: "Canvas 2D"
  physics: "none"

specialists:
  code: "lead-programmer"
  shader: "lead-programmer"
  ui: "lead-programmer"
  additional: []

naming:
  classes: PascalCase
  variables: camelCase
  constants: SCREAMING_SNAKE
  signals: on_event_name
  files: kebab-case
  scenes: snake_case

commands:
  build: "npm run build"
  test: "npm test"
  run: "npm run dev"
  smoke: "npm run smoke"
```

- `Web` 首字母大写：检查区分大小写，`web` 会被视为未设置。
- 不写 `engine.code_root`：`src` 来自引擎表（`.claude/engines/engines.tsv`），四个命令也是如此。
- `rendering` 跟随起始模板：`Canvas 2D`（无）、`three.js (WebGL)`、`Phaser 4` 或 `PixiJS 8`。`physics` 保持 `none`。稍后添加库的游戏通过 `/project-settings` 更改它们；其 `package.json` 就是所用内容的记录。
- `run` 是 Vite 开发服务器，供对方在工作时游玩。它永不退出，因此没有检查会运行它。

## W4. 参考文档（第 6 和 7 节）

知识缺口为 **HIGH**：每个固定版本都比模型的训练数据更新（`VERSION.md`，“Post-Cutoff Version Timeline”）。参考文档完整地随附在 `docs/engine-reference/web/` 中：无需网络搜索，无需写入任何内容。将其固定版本表与脚手架的 `package.json` 比对，若有起始模板也与其比对；当它们不同时，停止并指出每个不同的包。不要编辑 `VERSION.md`：其“Installed at pin time”是按项目从锁文件读取的。

## W5. 脚手架（第 7.5 节）

1. 展示将要创建的内容：
   `bash .claude/scripts/web-scaffold.sh --dry-run --title "<the game's name>" --starter <starter>`
   ——使用简报中的工作标题，否则使用项目文件夹的名称；起始模板来自 W2（其 `starter` 行注明库和版本）。每个 `WOULD_CREATE` 行是一个文件；每个 `gitignore … missing` 行是项目的 `.gitignore` 缺少的一行（构建输出、测试报告）。
2. 询问：“我可以创建这些文件并将缺少的行添加到 `.gitignore` 吗？”若同意，去掉 `--dry-run` 再次运行，带上 `--gitignore` 和相同的 `--starter`。它从不覆盖文件。`refused` 行即 W1 的情况。
3. 展示 `npm ci` 并在运行前询问：它只安装 `package-lock.json` 所固定的内容（从 npm 注册表安装约 90 个包，使用起始模板的库时更多），运行它们的安装脚本，并且需要网络；npm 自身的代理设置适用。拒绝或离线：说明仍可用的功能（`/prototype`、`page-shot.sh`），以及构建和测试要等到 `npm ci` 后才能进行。

## W6. 构建、测试与查看

在 `npm ci` 之后，运行每一项并报告其命令、退出码和结果：

1. `npm run build`：类型检查（`tsc --noEmit`），然后生成 `dist/`。
2. `bash .claude/scripts/test-run.sh web`：Vitest，然后对单文件构建运行 Playwright，各自单独读取（`rule` 行）。
   - **无浏览器**（`browser -` 或 `rule web:no-browser`）：Playwright 使用 `page-shot.sh --which` 找到的浏览器。在运行 `npx playwright install chromium-headless-shell`（下载约 100 MB 到你的主文件夹）之前询问，然后再次运行测试。拒绝：浏览器测试按名称标记为 `NOT ASSESSED — no browser`。
3. 保留一张截图：`bash .claude/scripts/page-shot.sh dist-single/index.html
   production/qa/evidence/setup-engine-web/01-title.png`。读取图像并说明屏幕上显示的内容；标题屏幕显示游戏名称及其控制方式。这是项目的第一份保留证据。

随后 `/test-setup` 会添加 CI 工作流和测试 README。

## W7. 无引擎专家代理（第 9 节）

Web 没有引擎专家代理：跳过第 9 节并用一行说明。引擎工作和 API 检查交给 `lead-programmer`，对照 `docs/engine-reference/web/`。
