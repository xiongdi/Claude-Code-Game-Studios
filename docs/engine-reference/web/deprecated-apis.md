# Web — 已弃用的 API

最后验证：2026-10-29（每一行所来源页面的日期）

每一行都复制自本文件夹中的另一个页面，该页面在“来源”列中注明。该页面包含详细信息和主要来源。此处没有任何新内容。

如果某个 agent 建议使用“已弃用”列中的任何 API，则必须将其替换为“改用”列中的 API。

## three.js

| 已弃用 | 改用 | 起始版本 | 来源 |
|------------|-------------|-------|--------|
| `Clock` | `Timer`（`THREE.Timer`，自 r179 起进入核心） | r183 | `threejs.md` |
| `WebGLRenderer` 上的 `PCFSoftShadowMap` | `PCFShadowMap`（现在也是软阴影）或 `VSMShadowMap` | r182 | `threejs.md` |
| `ColorManagement.fromWorkingColorSpace()` / `toWorkingColorSpace()` | `workingToColorSpace()` / `colorSpaceToWorking()` | r177 | `threejs.md` |
| `WebGLRenderer({ reverseDepthBuffer })` | `reversedDepthBuffer` | r179 | `threejs.md` |
| `RGBELoader` | `HDRLoader` | r180 | `threejs.md` |
| `RGBMLoader` | — | r180 | `threejs.md`（已移除） |
| `SVGLoader.createShapes()` | 每个形状路径上的 `toShapes()` | r185 | `threejs.md` |
| `DRACOLoader.setDecoderConfig()`、`LWOLoader`、`VTKLoader` | — | r184–r185 | `threejs.md`（已弃用） |
| `Source` | `TextureSource` | r186 | `threejs.md` |
| `WebGPURenderer` 的 `*Async()` 方法（`renderAsync`、`computeAsync`、……） | `setAnimationLoop()`，或先 `await renderer.init()` | r181 | `threejs.md` |
| `WebGPURenderer` 的 `colorBufferType` | `outputBufferType` | r182 | `threejs.md` |
| `PostProcessing` / `WebGLCubeRenderTarget`（WebGPU） | `RenderPipeline` / `CubeRenderTarget` | r183 | `threejs.md` |
| `LightProbeGrid`（WebGPU） | `LightProbeGridWebGL` | r186 | `threejs.md` |

## Phaser 4

| 已弃用 | 改用 | 起始版本 | 来源 |
|------------|-------------|-------|--------|
| Canvas 渲染器 | WebGL 渲染器 | 4.0 | `phaser.md`（已弃用） |
| 管线、`setPipeline()`、自定义 `WebGLPipeline` | 渲染节点（`RenderConfig#renderNodes`） | 4.0 | `phaser.md` |
| `sprite.setPipeline('Light2D')` | `sprite.setLighting(true)` | 4.0 | `phaser.md` |
| `preFX`、`postFX` | `obj.filters.internal` / `obj.filters.external` | 4.0 | `phaser.md` |
| `BitmapMask`、`setMask(mask)` | `sprite.filters.internal.addMask(maskObject)` | 4.0 | `phaser.md` |
| `setTintFill(c)`、`tintFill` | `setTint(c).setTintMode(Phaser.TintModes.FILL)` | 4.0 | `phaser.md` |
| `Phaser.Geom.Point` | `Phaser.Math.Vector2` | 4.0 | `phaser.md` |
| 作为 π/2 的 `Phaser.Math.TAU`、`PI2` | `PI_OVER_2`（π/2）；`TAU` 现在表示 2π | 4.0 | `phaser.md` |
| `Phaser.Structs.Set` / `Map` | 原生 `Set` / `Map` | 4.0 | `phaser.md` |
| `Mesh`、`Plane`、Camera3D、Layer3D | —（4.2 新增 2D `Mesh2D`） | 4.0 | `phaser.md`（已移除） |
| Facebook 插件、`phaser-ie9.js`、`Create.GenerateTexture` | — | 4.0 | `phaser.md`（已移除） |

## PixiJS 8

| 已弃用 | 改用 | 起始版本 | 来源 |
|------------|-------------|-------|--------|
| `new Application({ … })` | 先 `new Application()`，然后 `await app.init({ … })` | 8.0 | `pixijs.md` |
| `app.view` | `app.canvas` | 8.0 | `pixijs.md` |
| `@pixi/app`、`@pixi/sprite`、…… | `import { … } from 'pixi.js'` | 8.0 | `pixijs.md` |
| `beginFill().drawRect().endFill()`、`lineStyle()` | `new Graphics().rect(…).fill(…).stroke({ … })` | 8.0 | `pixijs.md` |
| `settings.RESOLUTION = …` | 传给 `init()` 的选项 | 8.0 | `pixijs.md` |
| `DisplayObject` | `Container` | 8.0 | `pixijs.md` |
| `BaseTexture` | `TextureSource` | 8.0 | `pixijs.md` |
| `cacheAsBitmap = true` | `cacheAsTexture()` | 8.0 | `pixijs.md` |
| 每帧调用的 `updateTransform()` 钩子 | — | 8.0 | `pixijs.md`（已移除） |
| `TextureGCSystem` / `RenderableGCSystem` | `GCSystem` | 8.15 | `pixijs.md` |
| 自定义着色器结构体中的 `isUniform` | `accessMode` | 8.20 | `pixijs.md` |
| `frontFaceInverted` | `renderTarget.isFrontFaceInverted()` | 8.21 | `pixijs.md` |

## 工具链

| 已弃用 | 改用 | 起始版本 | 来源 |
|------------|-------------|-------|--------|
| `splitVendorChunkPlugin`、Sass 旧版 API | — | Vite 7 | `breaking-changes.md`（已移除） |
| `build.rollupOptions`、`worker.rollupOptions` | `build.rolldownOptions`、`worker.rolldownOptions` | Vite 8 | `breaking-changes.md` |
| `esbuild: {…}` | `oxc: {…}` | Vite 8 | `breaking-changes.md` |
| `optimizeDeps.esbuildOptions` | `optimizeDeps.rolldownOptions` | Vite 8 | `breaking-changes.md` |
| `build.minify: 'esbuild'` | Oxc（默认值） | Vite 8 | `breaking-changes.md` |
| `output.manualChunks` | Rolldown `codeSplitting` | Vite 8 | `breaking-changes.md` |
| `transformWithEsbuild` | `transformWithOxc` | Vite 8 | `breaking-changes.md` |
| `server.hmr` 的 WebSocket 选项（`protocol`、`host`、`port`、……） | `server.ws` | Vite 8.1 | `breaking-changes.md` |
| `moduleResolution: node`/`node10`/`classic` | `bundler` 或 `nodenext` | TypeScript 6.0（7.0 中报错） | `breaking-changes.md` |
| `baseUrl` | 相对于项目根目录的 `paths` | TypeScript 6.0（7.0 中报错） | `breaking-changes.md` |
| `import … asserts {…}` | `import … with {…}` | TypeScript 6.0（7.0 中报错） | `breaking-changes.md` |
| Vitest `workspace` | `vitest.config.ts` 中的 `projects` | Vitest 4 | `breaking-changes.md` |
| Vitest `maxThreads` / `maxForks` | `maxWorkers` | Vitest 4 | `breaking-changes.md` |
| 作为第三个参数的 `test(name, fn, { … })` 选项 | `test(name, { … }, fn)` | Vitest 4 | `breaking-changes.md` |
| `test.sequential`、`describe.sequential` | — | Vitest 5 | `breaking-changes.md`（已移除） |
| Playwright `page.accessibility` | Axe | 1.57 | `breaking-changes.md` |
| Playwright `videosPath` / `videoSize` | `recordVideo` | 1.60 | `breaking-changes.md` |
