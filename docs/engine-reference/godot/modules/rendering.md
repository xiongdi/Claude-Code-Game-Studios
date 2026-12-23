# Godot 渲染 — 快速参考

最后验证：2026-10-21（Windows 驱动默认值、Compositor）；2026-10-17（4.7 变更）；2026-02-12（其余部分） | 引擎：Godot 4.7

## 自 ~4.3 以来的变化（LLM 知识截止点）

### 4.7 变更
- **`AreaLight3D`**：实时的矩形区域光
- **HDR 输出**：支持 Windows、macOS、iOS、visionOS 和 Linux（Wayland）
- **`DrawableTexture2D`**：用于在纹理上绘制的简单 API（4.7 发布说明：https://godotengine.org/releases/4.7/）
- **`CanvasItem` 线条**：不再有抗锯齿羽化，因此线条看起来更细
- **`LinearToSRGB` 可视化着色器**不再钳制到 `[0.0, 1.0]`（Forward+、Mobile）
- **`get_format()`** 从 `ImageTexture` / `PortableCompressedTexture2D` 移至 `Texture2D`
- **`rendering/reflections/sky_reflections/roughness_layers`** 默认值 `7` → `8`（4.7 迁移指南：https://docs.godotengine.org/en/stable/tutorials/migrating/upgrading_to_godot_4.7.html）

### 4.6 变更
- **Windows 驱动默认值仍然是 Vulkan。** D3D12 需要手动启用：将 `rendering/rendering_device/driver.windows` 设为 `d3d12`，或传入 `--rendering-driver d3d12`（Godot 源码，main/main.cpp，4.6、4.7 和 4.7.2）
- **辉光在色调映射之前处理**（之前是在之后）——使用屏幕混合模式
- **AgX 色调映射器**：新增白点和对比度控制
- **SSR 全面重构**：更好的真实感、视觉稳定性和性能

### 4.5 变更
- **Shader Baker**：预编译着色器以减少启动时间
- **SMAA 1x**：新的抗锯齿选项（比 FXAA 更锐利，比 TAA 开销更低）
- **模板缓冲区支持**：可实现选择性几何遮罩/传送门效果
- **弯曲法线贴图**：在法线贴图纹理中编码方向性遮蔽
- **镜面遮蔽**：环境光遮蔽现在能正确影响反射

### 4.4 变更
- **`RenderingDevice.draw_list_begin`**：移除了许多参数；新增可选的 `breadcrumb`
- **`Shader` 默认纹理方法**：`set_default_texture_parameter()` 接收
  `get_default_texture_parameter()` 返回 `Texture`，而非 `Texture2D`（着色
  语言的 `sampler2D` / `texture()` 未变）
- **粒子 `.restart()`**：新增可选的 `keep_seed` 参数

### 4.3 变更（在训练数据中）
- **`Compositor` 资源**：`Compositor` + `CompositorEffect` 用于后处理链。两者都是 `Resource`，不是节点
  （Godot 源码，4.6 和 4.7.2 中 scene/resources/compositor.h 的 `class Compositor : public Resource`）

## 当前 API 模式

### 后处理（4.3+）
```gdscript
# Use a Compositor resource — NOT manual viewport shader chains.
# Compositor is a Resource, not a node: assign it to the `compositor`
# property of a WorldEnvironment or Camera3D; it never enters the scene tree.
# (Godot source at 4.6 and 4.7.2: `class Compositor : public Resource` in
# scene/resources/compositor.h; `set_compositor` in scene/3d/world_environment.h
# and scene/3d/camera_3d.h)
var compositor := Compositor.new()
compositor.compositor_effects = [MyEffect.new()]  # MyEffect extends CompositorEffect
$WorldEnvironment.compositor = compositor
```

### 抗锯齿选项（4.6）
```
Project Settings → Rendering → Anti Aliasing:
- MSAA 2D/3D: Hardware MSAA (quality but expensive)
- Screen Space AA: FXAA (fast, blurry) or SMAA (sharp, moderate cost)  # SMAA new in 4.5
- TAA: Temporal (best quality, ghosting on fast motion)
```

### 渲染后端选择（4.6）
```
Project Settings → Rendering → Renderer:
- Forward+ (default): Full featured, desktop-focused
- Mobile: Optimized for mobile/low-end, limited features
- Compatibility: OpenGL 3.3 / WebGL 2, broadest hardware support

Windows default driver: Vulkan; D3D12 only when `rendering/rendering_device/driver.windows`
is set to `d3d12` (Godot source, main/main.cpp at 4.6, 4.7 and 4.7.2)
```

## 常见错误
- 以为 D3D12 是 Windows 上的默认驱动（直到 4.7.2 都是 Vulkan；D3D12 需要手动启用）
- 将 `Compositor` 作为节点添加到场景树中（它是 `Resource`；应将其赋给 `compositor` 属性；
  Godot 源码，4.6 和 4.7.2 中的 scene/resources/compositor.h、scene/3d/world_environment.h 和 scene/3d/camera_3d.h）
- 使用手动视口链而不是 Compositor 进行后处理
- 在 `Shader.set_default_texture_parameter()` /
  `get_default_texture_parameter()` 中传入或期望 `Texture2D`（自 4.4 起类型为 `Texture`——着色
  语言的 `sampler2D` / `texture()` 未变）
- 对于有大量着色器变体的项目未使用 Shader Baker
