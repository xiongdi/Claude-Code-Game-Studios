# Phaser 4 — 变更内容

最后验证：2026-10-29 | 固定版本：`phaser` 4.2.1

Phaser 4.0.0 于 2026-04-10 发布。模型了解 Phaser 3（大约到 3.88），默认会编写 Phaser 3 代码。渲染器已被重写；只使用标准 API（精灵、文本、瓦片地图）的游戏应当无需改动即可运行 **[S]** (1)。以下是会破坏兼容性的地方。

**评级：** **[S]** 有来源——在上述日期于所命名的原始来源中读到；**[J]** 判断。

## 设置

- 以 `import * as Phaser from 'phaser'` 导入。ESM 构建具有具名导出；其默认导出在 4.0.0 中缺失，在 4.1.0 中添加，因此命名空间导入在所有 4.x 上都能工作。**[S]** (2, npm)
- 类型随包提供（`types/phaser.d.ts`）。**[S]** (npm)
- WebGL 是应使用的渲染器；Canvas 渲染器仍然存在，但已弃用，且不支持任何新的渲染特性。**[S]** (1)

## 会失效的 Phaser 3 代码

| Phaser 3 | Phaser 4 | |
|----------|----------|---|
| 管线、`setPipeline()`、自定义 `WebGLPipeline` | 已移除。自定义渲染是一个渲染节点（`RenderConfig#renderNodes`） | **[S]** |
| `sprite.setPipeline('Light2D')` | `sprite.setLighting(true)`；灯光具有 `z` 高度 | **[S]** |
| `preFX`、`postFX` | 一个 **Filter** 系统：`obj.filters.internal` / `obj.filters.external`，可用于任何游戏对象或相机 | **[S]** |
| `BitmapMask`、`setMask(mask)` | `sprite.filters.internal.addMask(maskObject)`；`GeometryMask` 仅限 Canvas | **[S]** |
| Bloom / Shine / Circle FX | `Phaser.Actions.AddEffectBloom()`、`AddEffectShine()`、`AddMaskShape()` | **[S]** |
| Gradient FX | `Gradient` 游戏对象 | **[S]** |
| `colorMatrix.sepia()` | `colorMatrix.colorMatrix.sepia()` | **[S]** |
| `setTintFill(c)`、`tintFill` | `setTint(c).setTintMode(Phaser.TintModes.FILL)`；`setTint()` 不再关闭填充 | **[S]** |
| `Phaser.Geom.Point` | 已移除：`Phaser.Math.Vector2`。几何辅助函数（`getPoint`、`Random`、……）返回 `Vector2` | **[S]** |
| `Phaser.Math.TAU` = π/2 | `TAU` 现在 = 2π；`PI_OVER_2` = π/2；`PI2` 已移除 | **[S]** |
| `Phaser.Structs.Set` / `Map` | 原生 `Set` / `Map` | **[S]** |
| `roundPixels: true` 为默认值 | 默认值为 `false`；按对象设置：`vertexRoundMode` | **[S]** |
| `Mesh`、`Plane`、Camera3D、Layer3D | 已移除（4.2 添加了 2D 的 `Mesh2D`） | **[S]** |
| `DynamicTexture` / `RenderTexture` 立即绘制 | 命令会被缓冲：调用 `render()` | **[S]** |
| `new Shader(scene, key, …)` | 接受配置对象；不再自动设置 Shadertoy uniform | **[S]** |
| Facebook 插件、`phaser-ie9.js`、`Create.GenerateTexture`、polyfill | 已移除 | **[S]** |
| 原始 `gl` 调用 | 绝不要这样做：它们会使渲染器的状态失同步；请使用 `Extern` 游戏对象 | **[S]** |

- 在自定义着色器中，纹理坐标采用 GL 风格（Y = 0 在底部），压缩纹理必须重新制作并翻转；PNG 和 JPG 无需任何处理。**[S]** (1)
- `TileSprite` 不再裁剪其纹理，并且现在接受图集帧和 `tileRotation`。**[S]** (1)
- 相机矩阵已被重写（`matrix` 现在包含滚动；`matrixExternal`、`matrixCombined`）；仅使用 `scrollX`、`scrollY`、`zoom` 和 `rotation` 的代码不受影响。**[S]** (1)
- `Grid` 使用描边（而非轮廓）属性；`Rectangle` 具有圆角。**[S]** (1)

## 4.1 和 4.2

- 4.1：`Layer` 是真正的 `GameObject`（滤镜可在其上工作）；在自定义滤镜代码中，滤镜控制器的 `getPadding()` → `getPaddingCeil()`。**[S]** (2)
- 4.2：`Mesh2D`、`Stencil`（持久模板遮罩）、`CustomContext`、锥形灯光、第二种着色（`setTint2()`）；配置项 `render.stencil`、`render.alphaStrategy`。`inTintEffect` 着色器属性现在是 `vec4`（仅限自定义渲染节点）。**[S]** (2)

## 从测试中驱动游戏

Phaser 运行自己的循环（`game.loop`，一个基于 requestAnimationFrame 的 `TimeStep`）。`game.loop.sleep()` 会停止它，`game.step(time, delta)` 会推进一帧（delta 以毫秒为单位），脚本化检查就是这样推进游戏的。**[S]** 这两个方法在 4.2.1 中都存在 (3)；**[J]** 这能带来可重复的运行——尚未验证：在声称回放精确之前，先展示两次相同种子的运行结果一致。

## 来源

1. https://github.com/phaserjs/phaser/blob/master/changelog/v4/4.0/MIGRATION-GUIDE.md
2. https://github.com/phaserjs/phaser/releases (v4.0.0, v4.1.0, v4.2.0, v4.2.1)
3. https://github.com/phaserjs/phaser/blob/v4.2.1/src/core/Game.js ; `src/core/TimeStep.js`

npm：`registry.npmjs.org/phaser`（版本、`exports`、`types`）。
