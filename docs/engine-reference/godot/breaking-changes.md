# Godot — 破坏性变更

最后核实：2026-10-17（4.6 → 4.7 及各章节日期）；2026-02-12（较早章节）

Godot 各版本之间的变更，重点关注 LLM 知识截止日期之后的变更（4.4+）。

## 4.6 → 4.7（2026 年 6 月 — 知识截止日期之后，高风险）

来自官方迁移指南
（https://docs.godotengine.org/en/stable/tutorials/migrating/upgrading_to_godot_4.7.html，
核实于 2026-10-17）。标记为 **GDScript 破坏性变更** 的行会使现有 GDScript 无法工作；其余行添加可选参数、仅改变 C# 兼容性，或改变行为或默认值。该指南未列出任何弃用项。

| 子系统 | 变更 | 详情 |
|-----------|--------|---------|
| GDScript | 重写方法继承带类型的返回值 | 对带类型返回值的方法进行重写时，现在会继承该类型，因此需要显式的 `return`（添加 `return null` 以修复错误）。**GDScript 破坏性变更** |
| GDScript | 打包数组元素写入 | 设置打包数组的单个元素时，不再调用整个打包数组属性的 setter |
| GUI | `RichTextLabel.ImageUpdateMask.UPDATE_WIDTH_IN_PERCENT` 重命名 | 现为 `UPDATE_WIDTH_UNIT`。**GDScript 破坏性变更** |
| GUI | `RichTextLabel.add_image()` / `update_image()` | `width` / `height` 为 `float`（原为 `int`）；`width_in_percent` / `height_in_percent` 重命名为 `width_unit` / `height_unit`，类型为 `RichTextLabel.ImageUnit`（原为 `bool`，默认 `false` → `0`）。C# 源码破坏 |
| GUI | `Control.accessibility_live` 类型 | `AccessibilityServer.AccessibilityLiveMode`（原为 `DisplayServer.AccessibilityLiveMode`）。C# 破坏 |
| Core | `Object.is_class()` | 参数为 `StringName`（原为 `String`） |
| Core | `OptimizedTranslation.generate()` | 返回 `bool`（原为 `void`）。C# 二进制破坏 |
| Input | 鼠标和键盘设备 ID | 原为 `0`；现为 `InputEvent.DEVICE_ID_MOUSE` 和 `InputEvent.DEVICE_ID_KEYBOARD`，因为某些手柄使用 `0`。请按类型识别事件，或将 `InputEvent.device` 与这些常量比较 |
| Physics | Jolt：`WorldBoundaryShape3D` 平面符号 | `plane.d` 的符号按 Godot Physics 的读取方式读取，因此与 4.6 相比被翻转：取反以保持 4.6 的行为 |
| Physics | Jolt：`SoftBody3D` 质量和刚度 | 质量默认整个物体为 1 kg（原为每个点 1 kg）；`linear_stiffness` 的应用方式不同。请重新调整每个 `SoftBody3D` 上的 `linear_stiffness` 和 `damping_coefficient` |
| Physics | Jolt：`Area3D` 和 `SoftBody3D` | `Area3D` 现在会报告与 `SoftBody3D` 的重叠；请使用碰撞层和掩码来忽略它们 |
| Physics | `PhysicsServer2D.body_set_shape_as_one_way_collision()` | 添加了可选参数 `direction`；`PhysicsServer2DExtension._body_set_shape_as_one_way_collision()` 要求该参数（扩展破坏） |
| Audio | `AudioStreamPlayer2D` / `AudioStreamPlayer3D` 的 `area_mask` 默认值 | 从层 `1` 改为 `0`（禁用）。依赖默认掩码的 `Area2D`/`Area3D` `audio_bus_override` 将停止工作，直到将掩码重新设为层 `1` |
| Audio | `AudioEffectSpectrumAnalyzer.tap_back_pos` | 已移除。使用它的地方会 **GDScript 破坏** |
| Rendering | `CanvasItem` 线条绘制 | 不再添加抗锯齿羽化，因此线条看起来更细；请加宽依赖旧粗细的线条 |
| Rendering | `LinearToSRGB` 视觉着色器节点 | 在 Forward+ 和 Mobile 下不再钳制到 `[0.0, 1.0]` |
| Rendering | `get_format()` 移动 | 从 `ImageTexture` / `PortableCompressedTexture2D` 移至基类 `Texture2D` |
| Rendering | `RenderingServer.particles_request_process_time()` | `time` 重命名为 `process_time`；添加了可选参数 `process_time_residual`（四个粒子节点的 `request_particles_process()` 同样如此） |
| Rendering | 天空反射粗糙度层 | `rendering/reflections/sky_reflections/roughness_layers` 默认 `7` → `8` |
| Animation | `Animation.length` | 类型元数据为 `double`（原为 `float`）。C# 破坏 |
| Animation | `LookAtModifier3D.relative` | 默认 `false`（原为 `true`） |
| Animation | `AnimationNodeBlendSpace1D/2D.add_blend_point()` | 添加了可选参数 `name` |
| Project | 新项目的拉伸默认值 | `display/window/stretch/mode` 为 `canvas_items`（原为 `disabled`），`display/window/stretch/aspect` 为 `expand`（原为 `keep`）。现有项目保留其设置 |
| Text | `ResourceImporterDynamicFont.hinting` | 默认 `3`（原为 `1`） |
| Editor | `EditorSceneFormatImporter` 导入常量 | 移入 `ImportFlags` 枚举（`IMPORT_SCENE`、`IMPORT_ANIMATION`、……）。C# 源码破坏 |
| Editor | `EditorVCSInterface._commit()` | 新增 `amend` 参数；VCS 插件破坏 |
| Editor | 资产库被资产商店取代 | 编辑器工作区现为“Asset Store”（发行说明：https://godotengine.org/releases/4.7/） |
| XR | `OpenXRExtensionWrapper._on_register_metadata()` | 新增 `interaction_profile_metadata` 参数；扩展破坏 |

## 4.5 → 4.6（2026 年 1 月 — 知识截止日期之后，高风险）

| 子系统 | 变更 | 详情 |
|-----------|--------|---------|
| Physics | Jolt 现在是默认的 3D 物理引擎 | 新项目自动使用 Jolt。现有项目保留其设置。某些 HingeJoint3D 属性（如 `damp`）仅适用于 GodotPhysics。 |
| Rendering | 辉光在色调映射之前处理 | 原为在色调映射之后。带辉光的场景外观会有所不同。请在 WorldEnvironment 中调整强度/混合。 |
| Rendering | AgX 色调映射器新增控制项 | 添加了白点和对比度参数。 |
| Core | Quaternion 初始化为单位四元数 | 原为零。不太可能影响大多数代码，但技术上属于破坏性变更。 |
| UI | 双焦点系统 | 鼠标/触摸焦点现在与键盘/手柄焦点分离。视觉反馈因输入方式而异。 |
| Animation | IK 系统完全恢复 | 通过 SkeletonModifier3D 节点提供 CCDIK、FABRIK、Jacobian IK、Spline IK、TwoBoneIK。 |
| Editor | 新的“Modern”主题为默认 | 灰度取代蓝色调。恢复方法：Editor Settings → Interface → Theme → Style: Classic |
| Editor | “Select Mode”键位绑定已更改 | 新的“Select Mode”（v 键）可防止意外变换。旧模式重命名为“Transform Mode”（q 键）。 |
| 2D | TileMapLayer 场景瓦片旋转 | 场景瓦片现在可以像图集瓦片一样旋转。 |
| Localization | CSV 复数形式支持 | 复数不再需要 Gettext。添加了上下文列。 |
| C# | 自动字符串提取 | 翻译字符串从 C# 代码中自动提取。 |
| Plugins | 新增 EditorDock 类 | 用于插件停靠面板的专用容器，支持布局控制。 |

## 4.4 → 4.5（2025 年 9 月 — 知识截止日期之后，高风险）

| 子系统 | 变更 | 详情 |
|-----------|--------|---------|
| GDScript | 添加可变参数 | 函数可以接受 `...` 任意参数 — 新语言特性 |
| GDScript | `@abstract` 装饰器 | 抽象类和方法现在可强制执行 |
| GDScript | 脚本回溯 | 即使在 Release 构建中也可获得详细调用栈 |
| Rendering | 模板缓冲区支持 | 用于高级视觉效果的新能力 |
| Rendering | SMAA 1x 抗锯齿 | 新的后处理抗锯齿选项 |
| Rendering | Shader Baker | 预编译着色器 — 据称在某些演示中启动速度提升 20 倍 |
| Rendering | 弯曲法线贴图、镜面遮蔽 | 新的材质特性 |
| Accessibility | 屏幕阅读器支持 | Control 节点通过 AccessKit 与辅助功能工具配合工作 |
| Editor | 实时翻译预览 | 在编辑器中测试不同语言的 GUI 布局 |
| Physics | 3D 插值重新架构 | 从 RenderingServer 移至 SceneTree。API 未变但内部实现不同。 |
| Animation | BoneConstraint3D | 新增：AimModifier3D、CopyTransformModifier3D、ConvertTransformModifier3D |
| Resources | 添加 `duplicate_deep()` | 用于深度复制嵌套资源的新显式方法 |
| Navigation | 专用 2D 导航服务器 | 不再代理到 3D 导航；2D 游戏导出体积更小 |
| UI | FoldableContainer 节点 | 用于可折叠 UI 分区的新手风琴式容器 |
| UI | 递归 Control 行为 | 在整个节点层级中禁用鼠标/焦点交互 |
| Platform | visionOS 导出支持 | 新平台目标 |
| Platform | SDL3 手柄驱动 | 将手柄处理委托给 SDL 库 |
| Platform | Android 16KB 页面支持 | 面向 Android 15+ 的 Google Play 所必需 |

## 4.3 → 4.4（2025 年 3 月 — 知识截止日期之前，需核实）

| 子系统 | 变更 | 详情 |
|-----------|--------|---------|
| Core | `FileAccess.store_*` 返回 `bool` | 原为 `void`。方法：`store_8`、`store_16`、`store_32`、`store_64`、`store_buffer`、`store_csv_line`、`store_double`、`store_float`、`store_half`、`store_line`、`store_pascal_string`、`store_real`、`store_string`、`store_var` |
| Core | `OS.execute_with_pipe` | 添加了可选参数 `blocking` |
| Core | `RegEx.compile/create_from_string` | 添加了可选参数 `show_error` |
| Rendering | `RenderingDevice.draw_list_begin` | 移除了许多参数；添加了 `breadcrumb` 参数 |
| Rendering | `Shader.set_default_texture_parameter()` / `get_default_texture_parameter()` | 参数/返回类型从 `Texture2D` 改为 `Texture`；着色语言未变 |
| Particles | `.restart()` 方法 | 添加了可选参数 `keep_seed`（CPU/GPU 2D/3D） |
| GUI | `RichTextLabel.push_meta` | 添加了可选参数 `tooltip` |
| GUI | `GraphEdit.connect_node` | 添加了可选参数 `keep_alive` |

## 4.2 → 4.3（在训练数据中 — 低风险）

| 子系统 | 变更 | 详情 |
|-----------|--------|---------|
| Animation | `Skeleton3D.add_bone` 返回 `int32` | 原为 `void` |
| Animation | `bone_pose_updated` 信号 | 被 `skeleton_updated` 取代 |
| TileMap | `TileMapLayer` 取代 `TileMap` | 每层一个节点，而非单节点多层 |
| Navigation | `NavigationRegion2D` | 移除了 `avoidance_layers`、`constrain_avoidance` 属性 |
| Editor | `EditorSceneFormatImporterFBX` | 重命名为 `EditorSceneFormatImporterFBX2GLTF` |
| Animation | AnimationMixer 基类 | AnimationPlayer 和 AnimationTree 现在继承 AnimationMixer |

## 来源

- 官方文档：https://docs.godotengine.org/en/stable/
- 4.6→4.7 迁移：https://docs.godotengine.org/en/stable/tutorials/migrating/upgrading_to_godot_4.7.html
- 4.5→4.6 迁移：https://docs.godotengine.org/en/stable/tutorials/migrating/upgrading_to_godot_4.6.html
- 4.4→4.5 迁移：https://docs.godotengine.org/en/stable/tutorials/migrating/upgrading_to_godot_4.5.html
- 变更日志：https://github.com/godotengine/godot/blob/master/CHANGELOG.md
- 发行说明：https://godotengine.org/releases/4.7/（4.6：https://godotengine.org/releases/4.6/）
- 版本与日期：https://github.com/godotengine/godot/releases
