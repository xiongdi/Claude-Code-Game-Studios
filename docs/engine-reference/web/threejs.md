# three.js — 变更内容

最后验证：2026-10-29 | 固定版本：`three` 0.186.1 (r186)、`@types/three` 0.186.0

该模型的训练数据截止到 r176 左右。以下是 r177 到 r186 之间，使用 `WebGLRenderer` 的游戏会遇到的变更。旧代码大多仍可运行；以下这些是会产生警告、导致中断或外观发生变化的代码行。

**等级：** **[S]** 有来源——在上述日期于所注明的第一手来源中读到；**[J]** 判断。

## 环境配置

- `three` 不附带类型声明；使用 TypeScript 时，请添加匹配版本的 `@types/three`。**[S]** (npm)
- 包入口点：`three`、`three/addons/*`（附加组件，例如 `three/addons/controls/OrbitControls.js`）、`three/webgpu`、`three/tsl`。**[S]** (npm `exports`)
- 一次性版本使用同一发布版本，打包为一个带全局 `THREE` 的普通脚本（`VERSION.md`）。

## 重命名、移除或弃用（与游戏相关）

| 版本 | 变更 | |
|---------|--------|---|
| r177 | `ColorManagement.fromWorkingColorSpace()` → `workingToColorSpace()`；`toWorkingColorSpace()` → `colorSpaceToWorking()` | **[S]** |
| r178 | `MultiplyBlending` 和 `SubtractiveBlending` 需要 `material.premultipliedAlpha = true` | **[S]** |
| r179 | `Timer` 已移入核心（`THREE.Timer`）；无需从附加组件导入 | **[S]** |
| r179 | `WebGLRenderer({ reverseDepthBuffer })` → `reversedDepthBuffer` | **[S]** |
| r180 | `RGBELoader` → `HDRLoader`；`RGBMLoader` 已移除 | **[S]** |
| r181 | PBR 材质外观略有不同（间接镜面反射、能量守恒：粗糙材质稍亮） | **[S]** |
| r182 | `PCFSoftShadowMap` 在 `WebGLRenderer` 上已弃用：`PCFShadowMap` 现在也是柔和的 | **[S]** |
| r183 | `Clock` 已弃用：请使用 `Timer` | **[S]** |
| r183 | `Sky`/`SkyMesh` 的旧版 gamma 已移除（外观不同，没有参数可恢复） | **[S]** |
| r184 | `FileLoader.load()` 和 `ImageBitmapLoader.load()` 不再返回任何内容：请使用 `onLoad` 回调 | **[S]** |
| r184 | `FBXLoader` 会自行将 +Z 朝上的模型转换为 +Y 朝上：请移除手动旋转 | **[S]** |
| r184 | 背景和环境旋转现在跟随对象旋转 | **[S]** |
| r185 | 当 `matrixAutoUpdate = false` 且手动设置 `matrix` 时，还需设置 `matrixWorldNeedsUpdate = true` | **[S]** |
| r185 | `SVGLoader.createShapes()` 已弃用（对每个形状路径调用 `toShapes()`）；`DRACOLoader.setDecoderConfig()`、`LWOLoader`、`VTKLoader`（r184）已弃用 | **[S]** |
| r186 | `Object3D.dispose()` 已存在：带有自身 `dispose()` 的自定义类需调用 `super.dispose()` | **[S]** |
| r186 | `Source` → `TextureSource` | **[S]** |
| r186 | `Sky` 的 `up` uniform 已移除（始终为 +Y 朝上） | **[S]** |

## r186 的实际行为

- 在 `WebGLRenderer` 上设置 `renderer.shadowMap.type = PCFSoftShadowMap` 会记录一条警告（"has been removed"），并使用 `PCFShadowMap`。请写 `PCFShadowMap` 或 `VSMShadowMap`。**[S]** (2)
- `new THREE.Clock()` 会记录一条弃用警告。`Timer` 需手动驱动：每帧调用一次 `timer.update(timestamp)`（毫秒，例如动画循环的时间），然后调用 `getDelta()` / `getElapsed()`，它们返回**秒**。`timer.connect(document)` 使其跳过标签页隐藏期间的时间。**[S]** (3)

```ts
const timer = new THREE.Timer();
timer.connect(document);
renderer.setAnimationLoop((t) => {
  timer.update(t);
  step(Math.min(timer.getDelta(), 0.1)); // clamp: see current-best-practices.md
  renderer.render(scene, camera);
});
```

## WebGPURenderer

仅适用于选择它的游戏（`import * as THREE from 'three/webgpu'`）；请将 `WebGLRenderer` 保留为默认选项，因为 WebGPU 并非在所有浏览器上都可用（`current-best-practices.md`）。**[J]** 在那里会造成影响的变更：**[S]** (1)

- r181：`*Async()` 方法（`renderAsync`、`computeAsync` 等）已弃用；渲染器在 `setAnimationLoop()` 内部初始化，或先调用 `await renderer.init()`。
- r182：`colorBufferType` → `outputBufferType`。
- r183：`PostProcessing` → `RenderPipeline`；`WebGLCubeRenderTarget` → `CubeRenderTarget`。
- r185：预乘 alpha 已变更；除非画布必须与页面混合，否则请使用不透明背景或清除颜色。
- r186：`PCFSoftShadowMap` 已移除；`LightProbeGrid` → `LightProbeGridWebGL`。

## 来源

1. https://github.com/mrdoob/three.js/wiki/Migration-Guide（176 → 177 至 185 → 186 各节）
2. https://github.com/mrdoob/three.js/blob/r186/src/renderers/webgl/WebGLShadowMap.js
3. https://github.com/mrdoob/three.js/blob/r186/src/core/Timer.js ；`src/core/Clock.js`

npm：`registry.npmjs.org/three`、`registry.npmjs.org/@types/three`。
