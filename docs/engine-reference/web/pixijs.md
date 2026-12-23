# PixiJS 8 — 变更内容

最后验证：2026-10-29 | 固定版本：`pixi.js` 8.22.0

PixiJS 8 于 2024 年发布，早于模型训练结束的时间，但模型仍然经常写出 v7 代码；v8 规则优先。8.10 到 8.22 版本（2025-06 至 2026-10）在训练截止之后：属于增量更新，下面列出了几项行为变更。

**等级：** **[S]** 有来源——在上述日期于所注明的原始来源中读到；**[J]** 判断。

## 模型会搞错的 v8 规则

| v7 | v8 | |
|----|----|---|
| `new Application({ width, … })` | `const app = new Application(); await app.init({ width, … })` | **[S]** |
| `app.view` | `app.canvas` | **[S]** |
| `@pixi/app`、`@pixi/sprite`、… | 单一包：`import { Application, Sprite } from 'pixi.js'`（`pixi.js/gif` 等子路径仍然存在） | **[S]** |
| `beginFill().drawRect().endFill()`、`lineStyle()` | 先形状后样式：`new Graphics().rect(x, y, w, h).fill(0xff0000).stroke({ width: 2, color: 'white' })` | **[S]** |
| `Texture.from(url)` 会加载 | 先加载：`await Assets.load(url)`，然后 `Texture.from(url)` | **[S]** |
| `ticker.add((dt) => …)` | 回调接收 `Ticker`：`ticker.add((t) => … t.deltaTime …)` | **[S]** |
| `settings.RESOLUTION = …` | `settings` 已移除；将选项传给 `init()` | **[S]** |
| `DisplayObject` | 已移除：`Container` 是基类 | **[S]** |
| 带子项的 `Sprite` | 只有 `Container` 才有子项；将叶子节点包在 `Container` 中 | **[S]** |
| `BaseTexture` | `TextureSource` 及其子类 | **[S]** |
| `cacheAsBitmap = true` | `cacheAsTexture()` | **[S]** |
| `getBounds()` 曾返回 `Rectangle` | `getBounds().rectangle` | **[S]** |
| 每帧钩子 `updateTransform()` | 已移除 | **[S]** |
| 默认 `eventMode: 'auto'` | 默认是 `'passive'` **[S]**：在被点击的对象上设置 `eventMode = 'static'` **[J]** | |

## 8.10 – 8.22 中改变行为的变更

- 8.12：修正了 `BitmapText` 的 `lineHeight`；文本可能略有偏移。**[S]**
- 8.15：`TextureGCSystem` / `RenderableGCSystem` 已弃用，改用 `GCSystem`。**[S]**
- 8.16：`Container.cullArea` 位于容器的局部空间；使用 `align: 'right'`/`'center'` 的 `Text` 会略有移动；`SplitBitmapText` 默认使用白色填充。**[S]**
- 8.17：`BlurFilter` 使用新的减半强度方案，外观有所不同（`new BlurFilter({ legacy: true })` 可恢复旧外观）；两端对齐的文本使用 `wordWrapWidth`。**[S]**
- 8.18：使用非左对齐 `align` 的自动换行文本会报告其实际渲染的 `width`（以前是 `wordWrapWidth`）。**[S]**
- 8.19：`ParticleContainer` 继承其祖先的混合模式。**[S]**
- 8.20：自定义着色器结构体中的 `isUniform` → `accessMode`（旧属性读取为 `undefined`，不会报错）。**[S]**
- 8.21：`Matrix.decompose()` 和重新挂载父级会将镜像矩阵转换为带负 `scale.x` 的旋转（以前是斜切）；`frontFaceInverted` 已弃用，改用 `renderTarget.isFrontFaceInverted()`。**[S]**
- 8.22：Tab 键默认再次激活无障碍层（`activateOnTab`），与文档一致。**[S]**
- `deprecation.quiet = true`（8.13）可静默弃用警告。**[S]**

全部来自 GitHub 发布说明（2）。

## 从测试中驱动游戏

`await app.init({ autoStart: false })` 会让 ticker 保持停止，因此检查可以自行推进游戏并调用 `app.render()`。**[S]** `autoStart` 和 `app.render()` 在 8.22.0 中存在（3）；**[J]** 关于其在可重复运行中的用法——尚未验证：在称重放为精确之前，先展示两次相同种子的运行结果一致。

## 来源

1. https://pixijs.com/8.x/guides/migrations/v8
2. https://github.com/pixijs/pixijs/releases (v8.10.0 – v8.22.0)
3. https://github.com/pixijs/pixijs/blob/v8.22.0/src/app/TickerPlugin.ts

npm：`registry.npmjs.org/pixi.js`。
