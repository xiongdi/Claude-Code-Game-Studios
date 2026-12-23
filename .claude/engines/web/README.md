# Web 脚手架

`/setup-engine web` 会复制到新 Web 项目中的内容（`scaffold/`，经由
`.claude/scripts/web-scaffold.sh`）。使用纯 Canvas 2D 和 Web Audio、TypeScript、
Vite、Vitest 和 Playwright，版本由 `docs/engine-reference/web/VERSION.md`
固定。每个文件都会放到项目中相同的路径；不会覆盖已存在的文件。两个测试文件
在此处存储时文件名后带有 `.tmpl`，复制时会去掉该后缀：否则，一个已经使用
Jest 或 Vitest 并添加了 Claude Code Game Studios 的项目，会把这些文件当作
自己的测试来运行。

| 文件 | 用途 |
|---|---|
| `index.html` | 页面。`@TITLE@` 会变成游戏名称；标题画面会显示它 |
| `src/main.ts` | 画面、输入、声音、场景和固定步长循环 |
| `src/game/rules.ts` | 规则：纯 TypeScript，不包含浏览器相关内容，因此 Vitest 可以在 Node 中运行它 |
| `src/hook.ts` | 检查所驱动的游戏状态钩子：`window.game`、`GAME_CLOCK`、`GAME_AUDIO`、`?manual=1`、`?scene=`、`?seed=`（one-shot 的种子，因此其脚本化运行可以延续） |
| `data/config.json` | 所有调优值，每个都带有 `value`、`min`、`max` 和 `step` |
| `assets/provenance.yaml` | 每个资源的来源。资源在代码中导入，因此此文件永远不会进入构建 |
| `tests/unit/rules.test.ts` | Vitest：规则 |
| `tests/integration/boot.spec.ts` | Playwright：`@boot` 测试和同种子脚本化运行，针对从磁盘打开的单文件构建 |
| `package.json` | 固定的版本和下面的脚本；`engines` 指定 Node 版本范围 |
| `package-lock.json` | Claude Code Game Studios 测试过的精确依赖树，适用于所有平台；`npm ci` 会安装它 |
| `vite.config.ts` | `base: './'`、无 public 文件夹，以及用于单文件构建的 `--mode single` |
| `tsconfig.json` | 针对 `src/` 的严格 TypeScript，启用 `allowJs`；`tsc --noEmit` 是类型检查 |
| `playwright.config.ts` | `tests/integration/`、`page-shot.sh --which` 打印的浏览器、软件 WebGL |
| `.gitignore` | 构建输出和测试报告；已有 `.gitignore` 的项目会保留它：缺失的行会被列出，并在确认后添加（`--gitignore`） |

## 起始模板

`/setup-engine web` 会问一个问题，即起始模板，其中“什么都不加”排在第一位
并被推荐。起始模板是用某个库绘制的同一个简单游戏：
`web-scaffold.sh --starter <name>` 会复制它的三个文件而不是脚手架的文件，
其他所有文件都来自脚手架，包括测试。

| 起始模板 | 库（固定版本） | 其循环和时间，以及 `window.game.step()` 驱动什么 |
|---|---|---|
| `none` | 无：Canvas 2D 和 Web Audio | 脚手架自带的固定步长循环 |
| `starters/three/` | `three` 0.186.1（`@types/three` 0.186.0） | `renderer.setAnimationLoop()` 和一个由 `hook.ts` 的时钟驱动的 `Timer`；使用 `?manual=1` 时循环不会启动 |
| `starters/phaser/` | `phaser` 4.2.1 | Phaser 自己的循环；使用 `?manual=1` 时调用 `game.loop.sleep()`，每一步是 `game.step(time, delta)`，时间向前推进一个步长 |
| `starters/pixi/` | `pixi.js` 8.22.0 | PixiJS 的 ticker（`autoStart: false`）；使用 `?manual=1` 时保持停止，每一步是 `ticker.update(time)`，时间向前推进一个步长 |

每个起始模板文件夹都包含 `package.json`（脚手架的，加上该库）、
`package-lock.json`（脚手架的依赖树加上该库的）和 `src/main.ts`。
three.js 的固定版本与 `.claude/scripts/vendor-three.sh` 为 one-shot 打包的版本相同，
因此成长起来的 one-shot 会保留其版本：两者要一起修改。
在每个模板中，两次同种子脚本化运行结果一致（第二个 Playwright 测试）。

## 脚本

| 脚本 | 运行内容 |
|---|---|
| `npm run dev` | Vite 开发服务器，用于边工作边玩（永不退出；没有检查会运行它） |
| `npm run build` | `tsc --noEmit`，然后生成 `dist/`：用于发布的构建 |
| `npm run build:single` | `tsc --noEmit`，然后生成 `dist-single/index.html`，所有内容内联，可从磁盘打开 |
| `npm test` | `test:unit`，然后 `test:e2e` |
| `npm run test:unit` | 对 `tests/unit/` 运行 Vitest |
| `npm run test:e2e` | `build:single`，然后对 `tests/integration/` 运行 Playwright |
| `npm run smoke` | `build:single`，然后运行 `@boot` 测试 |

发布到 itch.io：`npm run build`，然后 `bash .claude/scripts/itch-zip.sh`，
它会将 `dist/` 打包为 zip，`index.html` 位于顶层，并对照 itch.io 的限制检查该 zip。
要让朋友玩到它，可以放在隐藏的 itch.io 页面或网页链接上：
`.claude/docs/share-link.md`。

## 让 one-shot 成长

`/prototype` 的成长步骤（`references/one-shot-5-grow.md`）通过
`.claude/scripts/one-shot-grow.sh` 将 one-shot 变成 Web 项目。它会采用脚手架的
工具链（`package.json`、锁文件、三个配置文件、`src/hook.ts`），但不采用其页面、
方块游戏、数值或测试，另外还采用 `grow/` 中的两个文件：

| 文件 | 用途 |
|---|---|
| `grow/config.js` | 当成长后的游戏仍是 JavaScript 时的 `src/config.js`：从 `data/config.json` 生成 `window.CONFIG`，以及开发服务器上的调优面板 |
| `grow/tune.ts` | `src/dev/tune.ts`：one-shot 的调优面板（`.claude/docs/templates/one-shot-lean/tune.js`，一个附加组件）的 TypeScript 版本，读取 `data/config.json`，其块中指定项目文件夹。对起始模板面板的修改也在这里进行 |
