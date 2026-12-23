# Godot — 当前最佳实践

最后验证：2026-10-17（4.7 部分）；2026-02-12（其余部分） | 引擎：Godot 4.7

自模型训练数据（约 4.3）以来**新增或变更**的实践。
本文补充（而非替代）智能体内置的知识。

## GDScript（4.5+）

- **可变参数**：函数可以接受任意数量的参数。剩余参数写作 `...name`，位于最后，类型为 `Array` 或保持无类型——`values: Variant...` 和 `...values: Array[int]` 无法解析
  ```gdscript
  func log_values(prefix: String, ...values: Array) -> void:
      for v in values:
          print(prefix, ": ", v)
  ```

- **Lambda 按值捕获局部变量**（所有 Godot 4 版本）：局部变量在 lambda 创建时被捕获一次，且 lambda 无法重新赋值外层局部变量——`var hit := false` / `func(): hit = true` 会使调用方的 `hit` 保持为 false。通过引用类型（Dictionary、Array 或对象）共享状态并修改其内容。剩余参数在 lambda 中同样可用，因此 `func(...args)` 可以连接到具有任意数量参数的信号（在 4.6.1 上观察到；单参数 lambda 连接到零参数信号会报错 "Method expected 1 argument(s), but called with 0"）
  ```gdscript
  var state := {"emitted": false}
  some_signal.connect(func(...args): state.emitted = true)
  ```

- **抽象类和抽象方法**：使用 `@abstract` 强制继承
  ```gdscript
  @abstract
  class_name BaseEnemy extends CharacterBody3D

  # No body: "a newline or a semicolon is expected after the function header".
  # Subclasses MUST override it.
  @abstract func get_attack_pattern() -> Array[Attack]
  ```

- **脚本回溯**：即使在 Release 构建中也可获得详细的调用栈

## GDScript（4.7）

- **对类型化方法的重写会继承其返回类型**，因此需要显式的 `return` 语句；迁移指南给出的修复是 `return null`
- **写入打包数组的单个元素不再调用该属性的 setter。** 对 `PackedInt32Array`（等）属性设置的 setter 不再在 `arr[i] = v` 时运行；在需要 setter 运行时，请赋值整个数组

## 物理（4.7）

- **Jolt `WorldBoundaryShape3D`**：`plane.d` 的符号现在与 Godot Physics 一致，与 4.6 相比已翻转。在 4.6 中创建的场景里请对其取反
- **Jolt `SoftBody3D`**：质量是整个刚体 1 kg（原为每个点 1 kg），且 `linear_stiffness` 的应用方式不同；请重新调整 `linear_stiffness` 和 `damping_coefficient`。`Area3D` 现在会报告 `SoftBody3D` 的重叠
- **音频区域**：`AudioStreamPlayer2D`/`3D` 上的 `area_mask` 默认值为 `0`（原为层 `1`）；在使用 `audio_bus_override` 区域的地方，请将其设为层 `1`

## 物理（4.6）

- **Jolt Physics 是新项目的默认 3D 引擎**
  - 比 GodotPhysics3D 具有更好的确定性和稳定性
  - 某些 HingeJoint3D 属性（`damp`）仅在 GodotPhysics 下有效
  - 切换方式：项目设置 → 物理 → 3D → 物理引擎
  - 2D 物理未变（仍为 Godot Physics 2D）

## 渲染（4.7）

- **`AreaLight3D`**：实时矩形区域光，可替代自发光材质加全局光照
- **HDR 输出**：支持 Windows、macOS、iOS、visionOS 和 Linux（Wayland）
- **`DrawableTexture2D`**：用于在纹理上绘制的更简单 API
- **`CanvasItem` 线条绘制时不再有抗锯齿羽化**，因此看起来比 4.6 更细；依赖旧外观的线条请加宽
- 在 Forward+ 和 Mobile 下，`LinearToSRGB` 可视化着色器节点不再钳制到 `[0.0, 1.0]`

## 渲染（4.6）

- **Vulkan 仍是 Windows 的默认驱动**；D3D12 通过 `rendering/rendering_device/driver.windows` 选择启用（Godot 源码，main/main.cpp，4.6、4.7 和 4.7.2）
- **辉光现在在色调映射之前处理**，使用屏幕混合模式——现有的辉光设置可能看起来不同
- **SSR 全面重构**——在真实感、稳定性和性能上有显著改进
- **AgX 色调映射器**——新增白点和对比度控制

## 渲染（4.5）

- **Shader Baker**：预编译着色器以消除启动卡顿
- **SMAA 1x**：新的抗锯齿选项——比 FXAA 更锐利，比 TAA 更廉价
- **模板缓冲区**：可用于高级遮罩/传送门效果
- **弯曲法线贴图**：法线贴图纹理中的方向性遮蔽
- **镜面遮蔽**：环境光遮蔽现在会影响反射

## 无障碍（4.5+）

- **屏幕阅读器支持**：Control 节点通过 AccessKit 与无障碍工具集成
- **实时翻译预览**：直接在编辑器中测试不同语言的 GUI 布局
- **FoldableContainer**：新的手风琴式 UI 节点，用于可折叠区域
- **递归禁用 Control**：通过单个属性禁用整个节点层级的鼠标/焦点交互

## 动画（4.5+）

- **BoneConstraint3D**：使用修改器将骨骼绑定到其他骨骼
  - AimModifier3D、CopyTransformModifier3D、ConvertTransformModifier3D

## 动画（4.7）

- **`Tween.tween_await()`** 暂停补间动画，直到发出信号
- **`LookAtModifier3D.relative`** 默认值为 `false`（原为 `true`）

## 动画（4.6）

- **IK 系统完全恢复**：为 3D 重新引入完整的反向运动学
  - 可用修改器：CCDIK、FABRIK、Jacobian IK、Spline IK、TwoBoneIK
  - 通过 `SkeletonModifier3D` 节点应用

## 资源（4.5+）

- **`duplicate_deep()`**：对嵌套资源树进行显式深复制
  - 保留旧的 `duplicate()` 行为以保持向后兼容
  - 需要嵌套资源的逐实例副本时使用 `duplicate_deep()`

## 导航（4.5+）

- **专用的 2D 导航服务器**：不再通过 3D NavigationServer 代理
  - 减小纯 2D 游戏的导出二进制大小

## UI（4.6）

- **双焦点系统**：鼠标/触摸焦点现在与键盘/手柄焦点分离
  - 视觉反馈因输入方式而异
  - 设计自定义焦点行为时请考虑这一点

## UI 与输入（4.7）

- **`Control.offset_transform_*`**（`offset_transform_enabled`、`offset_transform_position`、`offset_transform_rotation`、`offset_transform_scale` 等）：一种容器不会重置的视觉变换，用于容器内的悬停和按下动画
- **`RichTextLabel` 图像可以相对于字体设置大小**（`[img height=1em]…[/img]`）；`add_image()` / `update_image()` 使用 `width_unit` / `height_unit`（`RichTextLabel.ImageUnit`）替代 `*_in_percent` 布尔值
- **`VirtualJoystick` 节点**用于触摸控制，具有 Fixed、Dynamic 和 Following 模式
- **鼠标和键盘事件报告 `InputEvent.DEVICE_ID_MOUSE` / `DEVICE_ID_KEYBOARD`**，而非设备 `0`；请检查事件类型而不是 `device == 0`
- **新项目默认拉伸**：`display/window/stretch/mode` 为 `canvas_items`，`aspect` 为 `expand`。4.7 之前创建的项目保留其设置

## 编辑器工作流（4.7）

- **Asset Store 取代 Asset Library**：编辑器工作区为 "Asset Store"（原为 "AssetLib"），gdUnit4 等插件从那里安装
- 方法、信号和属性名称默认以等宽字体显示（"Use Monospace Font for Editor Symbols" 可将其关闭）

## 编辑器工作流（4.6）

- 灵活的停靠面板拖放，带蓝色轮廓预览（包括底部面板）
- 大多数面板支持浮动窗口（Debugger 除外）
- 新的键盘快捷键：Alt+O（输出）、Alt+S（着色器）
- 导出变量自动生成：从 FileSystem 将资源拖入脚本编辑器
- 启用 "Live Preview" 时，Quick Open 对话框中的实时预览
- 新的 "Select Mode"（v 键）可防止意外变换；旧模式重命名为 "Transform Mode"（q 键）

## 工具

- **ripgrep 没有 `gdscript` 类型**：`*.gd` 注册在 `gap`（GAP 编程语言）下。
  `rg --type gdscript` 是硬错误——搜索根本不会执行。
  始终使用 `rg --glob "*.gd"`（shell）或 `glob: "*.gd"`（Grep 工具）来过滤 GDScript 文件。

## 命令行——测试与解析检查

标志，来自 Godot 的命令行教程：`--headless`（无头显示和虚拟音频驱动，"对服务器和配合 `--script` 很有用"）、`--path <dir>`（包含 `project.godot` 的目录）、`-s`/`--script <script>`、`-d`/`--debug`（本地 stdout 调试器）、`--remote-debug <protocol>://<host>[:<port>]`、`--import`（启动编辑器，等待导入，然后退出）、`--quit-after <n>`（迭代次数）、`--export-debug <preset>`（隐含 `--import`）以及 `--check-only`（检查解析错误并退出，配合 `--script`）。编辑器默认不在 `PATH` 中：在 Windows 和 Linux 上通过相对或绝对路径运行二进制文件；在 macOS 上运行包内的 `Godot.app/Contents/MacOS/Godot`。

gdUnit4 的运行器是 `res://addons/gdUnit4/bin/GdUnitCmdTool.gd`；`-a <dir|suite>` 添加测试套件，报告默认输出到 `res://reports/`（`-rd` 可更改），文档中记录的退出码为 0（全部通过）、100（失败）和 101（警告）。
框架使用的命令：
`godot --headless -s -d --remote-debug tcp://127.0.0.1:0 res://addons/gdUnit4/bin/GdUnitCmdTool.gd -a res://tests --ignoreHeadlessMode`。

gdUnit4 6.2.x 在其 README 中列出 Godot 4.5 至 4.7.1 为兼容版本
（https://github.com/godot-gdunit-labs/gdUnit4#compatibility-overview，检查于
2026-10-17）；4.7.2 尚未列在那里，但 gdUnit4 6.2.2 可在其上运行。在
Windows 上，2026-10-17，Godot 4.7.2 和 4.7.1 对上述命令给出相同的退出码：0 通过、100 失败、101 孤儿节点、105 解析错误、无测试用例时输出 `No test cases found` 并退出 0，以及首次导入前退出 1。

在 Godot 4.6.1 配合 gdUnit4 6.1.3 上观察到，并在 4.7.2 配合 6.2.2 上再次观察到退出码——文档中未记载：
- 当所有测试通过但有测试泄漏了孤儿节点时，退出码也是 101；105 表示测试脚本无法解析；103 表示 gdUnit4 拒绝在无头模式下运行（缺少 `--ignoreHeadlessMode`）。104 是 gdUnit4 拒绝低于 4.3 的 Godot——在固定版本上无法复现。
- 零个测试时，运行器打印 `No test cases found` 并退出 0。
- 没有 `--remote-debug tcp://127.0.0.1:0` 时，脚本错误会打开 `-d` 调试器，运行会停在 `debug>` 提示符处；有了它，每次运行都会打印两行关于远程端口的 `ERROR:` 行，这是预期行为。
- 全新克隆没有 `.godot/` 类缓存：先运行
  `godot --headless --path . --import`，否则 `GdUnitCmdTool.gd` 无法加载，运行会退出 1 且什么都没运行。
- 在 4.7.1 和 4.7.2 上（Windows，2026-10-17），全新项目的首次 `--import` 在退出时崩溃（139，段错误），17 次运行中有 3 次，发生在写入与干净运行相同的 `.godot/` 文件之后；再次运行则退出 0。
  4.6.1 在 4 次运行中未崩溃。
- `--check-only` 配合 `-s <file>` 在引用了自动加载的有效代码上退出 1（`Identifier not found`），而 `--import` / `--quit-after` 在解析错误时退出 0——两者都不是解析检查。框架的解析检查是
  `godot --headless --path . -s res://.claude/scripts/godot-parse-check.gd -- res://<file>.gd …`
  （脚本无法加载时退出 1）。
- 在 Windows 上，带引号的编辑器完整路径（`"C:/Program Files/Godot/…exe"`）
  可从 Git Bash 运行，其 stdout 和退出码保持完好。

来源：
- 命令行教程：https://docs.godotengine.org/en/stable/tutorials/editor/command_line_tutorial.html
- gdUnit4 命令行工具：https://godot-gdunit-labs.github.io/gdUnit4/latest/advanced_testing/cmd/
- gdUnit4 发布版本：https://github.com/godot-gdunit-labs/gdUnit4/releases
- Godot 4.7 迁移指南：https://docs.godotengine.org/en/stable/tutorials/migrating/upgrading_to_godot_4.7.html
- Godot 4.7 发布说明：https://godotengine.org/releases/4.7/
- GDScript 参考，lambda 函数与剩余参数：https://docs.godotengine.org/en/stable/tutorials/scripting/gdscript/gdscript_basics.html

## 平台（4.5+）

- **visionOS 导出**：自开源以来的首个新平台（窗口化应用模式）
- **SDL3 手柄驱动**：更好的跨平台手柄支持
- **Android**：边到边显示、摄像头画面访问、16KB 页面支持（Android 15+）
- **Linux**：Wayland 子窗口支持，实现多窗口能力
