# /prototype — 一次性构建的文件

> 属于 `/prototype` 的一部分。`SKILL.md` 说明了何时阅读本文件；它所解析的设置以及其后续标题下的规则在此仍然适用。

**本文件内容：** 文件夹 · config.js · 为检查而构建 · 3D · 来源行与占位符 · 用户的参考资料 · 绝不

## 文件夹

```text
prototypes/<name>/
  index.html     游戏，来自精简版起始模板
  config.js      window.CONFIG：所有可调数值
  tune.js        调参面板，在用户要求调参时添加：config.js 的滑块
  brief.md       本游戏的简报：当 design/game-brief.md 属于本游戏时，它是其副本
  feel-log.md    面板中每调一个值写一行，由 one-shot-tune.sh 写入
  assets/        图片和声音，以及 provenance.yaml（每个文件的来源）
  vendor/        库文件，保留在文件夹内（3D 用 three.js）
  evidence/      运行产生的截图和日志
  dist/          共享构建，由 one-shot-share.sh 生成：不含调参面板；绝不提交
```

它可离线运行，双击 `index.html` 即可。纯 JavaScript，无构建步骤：Canvas 2D；仅当外观的 `renderer:` 为 `webgl` 时使用 three.js；为 `dom` 时使用 HTML 和 CSS；声音使用 Web Audio。每个可包含注释的文件都在顶部保留起始模板的三行文件头（PROTOTYPE - NOT FOR PRODUCTION、Question、Date）。

**每个游戏一份简报。** `design/game-brief.md` 是当前正在处理的游戏；每个游戏在 `prototypes/<name>/brief.md` 中保留自己的简报。当两者属于同一个游戏时，它们一起编写。对另一个游戏的更改只写其文件夹中的简报，而 `design/game-brief.md` 保持不变。

## config.js

设计师会调整的每个数值都放在这里，每个都带有 `value`、`min`、`max` 和 `step`：

```js
window.CONFIG = {
  seed: 1,
  volume: { value: 0.5, min: 0, max: 1, step: 0.05 },
  jump_height: { value: 3, min: 1, max: 8, step: 0.25 }, // tiles
};
```

- **游戏每次需要数值时都通过 `tune.<name>` 读取**，绝不读取副本，因此游戏运行时更改的数值会立即生效。
- **调参面板**（`tune.js`）通过反引号键或地址中的 `?tune` 打开，为每个带有 `value`、`min`、`max` 和 `step` 的数值提供一个滑块，顺序与本文件一致：把最重要的数值放在最前面。它不在首次构建中：当用户要求调参时，变更循环会添加它，其 `<script src="tune.js"></script>` 行紧跟在 config.js 的行之后。对于游戏只读取一次的数值（如关卡大小），游戏会监听面板的 `tune` 事件并重新读取。反引号键不是游戏的控制键：不要把它放在游戏画面和简报的 Controls 中，因为共享构建没有面板；变更循环在添加面板时会告知用户。
- **由其他数值推算出的数值**（由跳跃高度和到达顶点的时间推算重力）在游戏中计算，不存储。
- **`seed`** 是一个普通数字。每次游戏玩法中的随机调用都经过 `rng()`；游戏代码中绝不出现 `Math.random`。地址中的 `?seed=` 会覆盖它。

## 为检查而构建

无论其他内容如何变化，都要保留检查所读取的起始模板部分：

- 固定步长（`STEP`）：运动按秒计算，绝不按帧计算；
- 时钟，检查可以替换它（`window.GAME_CLOCK`）；
- `figures` 场景：每种敌人和单位并排展示，各自命名；
- `window.game`（`scene`、`state`、`press`、`hold`、`step`）以及地址选项 `scene=`、`seed=` 和 `manual=1`；

将游戏自身的状态保存在 `state` 中，以便 `window.game.state` 报告它：分数、生命、关卡、是否达成目标。

- **检查所查找的场景名称：** 游戏本身为 `play`。
- **游戏逻辑在步长上运行，** 绝不使用定时器（`setTimeout`、`setInterval`）或真实时钟，因此相同输入的重放会完全重现游戏。

## 3D

运行 `bash .claude/scripts/vendor-three.sh prototypes/<name> [add-on ...]`，将游戏使用的每个附加组件按其 three.js examples 下的路径命名（`controls/OrbitControls`、`loaders/GLTFLoader`）。为该调用设置 10 分钟超时并等待它：在慢速连接下，获取需要数分钟。然后根据其 `mode` 行：

- **`bundled`：** 在 `config.js` 行上方添加 `<script src="vendor/three.js"></script>`。游戏使用全局 `THREE` 和 `THREE.<add-on>`，并且仍可双击运行。
- **`served`：** 通过 import map（`"three": "./vendor/three.module.js"`）以模块方式加载 three.js，游戏放在 `type="module"` 脚本中。页面必须通过服务器提供：交接时给出 `serve` 行的命令。标记为 `missing` 的附加组件不存在；自行编写游戏所需的内容。
- **`not_done`：** 说明原因，并询问：按简报的外观用 2D 构建，还是停止。

该脚本获取 three.js 0.186.1，它与你可能了解的旧版本有所不同：

- `PCFSoftShadowMap` 已被移除并回退到 `PCFShadowMap`；请使用 `PCFShadowMap` 或 `VSMShadowMap`。
- `THREE.Clock` 已弃用，改用 `THREE.Timer`；游戏逻辑无论如何都在步长上运行。
- `FogExp2` 按 1 - exp(-(density × distance)²) 衰减：density 0.02 在 30 m 处约为 30% 的雾。

**低成本渲染。** 每张截图和每次检查都要求它（地址中的 `render=cheap`，起始模板的 `CHEAP`），因为无头 Chrome 以软件方式绘制 WebGL，每帧耗时数秒，且开销随像素和阴影增长。在 `CHEAP` 下：`new THREE.WebGLRenderer({ antialias: !CHEAP })`、`renderer.setPixelRatio(CHEAP ? 0.5 : devicePixelRatio)`、`renderer.shadowMap.enabled = !CHEAP`，并且不使用后期效果（直接渲染场景，不通过 `EffectComposer`）。HUD 保持全尺寸。
截图或检查缓慢是沙箱的问题，不是游戏的问题：绝不要为此调整阴影、分辨率或效果。评判外观本身的截图使用 `--full`。

HUD 放在 2D canvas 上，或以 HTML 形式覆盖在 WebGL canvas 上，采用简报的外观。

## 来源行与占位符

`assets/` 和 `vendor/` 中的每个文件在 `assets/provenance.yaml` 中都有一条记录；字段名在该文件开头的注释中。生成模型制作的文件使用 `origin: ai`（带 `tool` 和 `model`）；由代码制作或作为代码编写的文件（如 SVG 或脚本烘焙的精灵图）使用 `code`（带 `tool`，当 AI 编写代码时带 `model`）；下载的文件使用 `cc0` 或 `licensed`（带 `source` 和 `licence`）；用户自己的文件使用 `you`。占位符在其记录上带有 `placeholder: true`，并在扩展名前加 `_ph`（`hero_ph.png`），直到被替换。代码在游戏运行时生成的美术和声音没有文件，也不需要记录。

## 用户的参考资料

项目的 `references/` 文件夹位于项目根目录，与 `prototypes/` 并列。它属于用户：每个游戏都读取它，但没有游戏拥有它。卡片文件说明了如何读取它。

```text
references/
  notes.md       可选：每个文件或片段链接一行
  cave-ui.png    用户放入的内容：图片、截图、UI、声音
  pasted-1.png   在聊天中粘贴的图片，由 references-save.sh 保存
```

`notes.md` 的一行先写文件名或链接，然后写要取什么、要避免什么，或 `use`：

```text
- cave-ui.png: take: the HUD in the corners, the dark blue · avoid: the pixel font
- https://www.youtube.com/watch?v=<id>: take: how the dash snaps
- my-hero.png: use
```

- **参考资料指导构建；绝不复制到游戏中。** 只有标记为 `use` 的文件才会以 `origin: you` 复制到 `assets/`。
- **在交接后的任何更改之前，** 再次阅读 `notes.md`，并查看自构建以来新增的任何文件，如同卡片所做的那样。

## 绝不

- 游戏运行时向网络发起请求：不使用网络字体、不使用 CDN 库、不使用远程图片。字体使用系统字体栈或 `assets/` 中的文件。
- 服务器，或标签页、窗口或机器之间的联机（`server.js`、WebSocket、WebRTC、BroadcastChannel）：在线游玩是卡片的替代方案，局域网游玩仅在用户明确要求时进行。
- 在 `prototypes/<name>/` 之外写入，例外是 `design/game-brief.md`、`references/` 中粘贴的图片及其 `notes.md` 行，以及扩展（`one-shot-5-grow.md`），后者将游戏复制到项目根目录。
- 从项目代码根目录导入，或代码根目录从 `prototypes/` 导入。
- 任何共享内容中包含 `tune.js`：共享 `dist/`，它由 `one-shot-share.sh` 在不含它的情况下生成。
