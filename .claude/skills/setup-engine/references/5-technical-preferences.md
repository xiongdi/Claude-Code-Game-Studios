# /setup-engine — 第 5 节：填充技术偏好设置

> 属于 `/setup-engine` 的一部分。`SKILL.md` 说明了何时读取本文件；它解析出的设置以及其后续标题下的规则在此仍然适用。

## 5. 填充技术偏好设置

**本文件内容：**

- 引擎与语言部分
- 命名约定（引擎默认值）
- 输入与平台部分
- 其余部分
- 引擎专家路由
- 协作步骤

更新 CLAUDE.md 之后，使用适合引擎的默认值创建或更新 `.claude/docs/technical-preferences.md`。先读取现有模板，然后填写：

**Web：** 相关取值位于 `references/web.md`（W3）。

### 引擎与语言部分
- 根据第 4 步中做出的引擎选择填写

### 命名约定（引擎默认值）

**对于 Godot** — 参见 `references/godot-language-config.md`（**A2**）中的 GDScript、C# 和 Both 变体。

**对于 Unity（C#）：**
- 类：PascalCase（例如 `PlayerController`）
- 公共字段/属性：PascalCase（例如 `MoveSpeed`）
- 私有字段：_camelCase（例如 `_moveSpeed`）
- 方法：PascalCase（例如 `TakeDamage()`）
- 文件：与类名匹配的 PascalCase（例如 `PlayerController.cs`）
- 常量：PascalCase 或 UPPER_SNAKE_CASE

**对于 Unreal（C++）：**
- 类：带前缀的 PascalCase（Actor 用 `A`，UObject 用 `U`，struct 用 `F`）
- 变量：PascalCase（例如 `MoveSpeed`）
- 函数：PascalCase（例如 `TakeDamage()`）
- 布尔值：`b` 前缀（例如 `bIsAlive`）
- 文件：与类名匹配但不带前缀（例如 `PlayerController.h`）

### 输入与平台部分

使用第 2 节收集的答案（或从游戏概念中提取的答案）填充 `## Input & Platform`。使用以下映射推导取值：

| 平台目标 | 手柄支持 | 触控支持 |
|-----------------|-----------------|---------------|
| 仅 PC | 部分（推荐） | 无 |
| 主机 | 完整 | 无 |
| 移动端 | 无 | 完整 |
| PC + 主机 | 完整 | 无 |
| PC + 移动端 | 部分 | 完整 |
| Web | 部分 | 部分 |

对于**主要输入**，使用该游戏类型的主导输入方式：
- 面向主机的动作/RPG/平台游戏 → 手柄
- 策略/点击式/RTS → 键盘/鼠标
- 移动端游戏 → 触控
- 跨平台 → 询问用户

> **游戏类型可能尚不存在——在据此推导之前先检查。** 在 `minimal` 层级下，
> 设计产物是 `design/game-brief.md`，而它是在本技能运行*之后*才编写的
> （第 2 节已明确说明）。此时没有可映射的游戏类型。在任何层级下，如果
> `/setup-engine` 在概念存在之前运行，情况同样如此。
>
> 当游戏类型不可用时，**询问**——不要根据平台推断，也不要让该字段
> 静默留空：
> - 提示："[2D/3D] [平台] 游戏的主要输入方式是什么？游戏类型尚未确定
>   ——游戏简报接下来才会编写——因此无法推导。"
> - 选项：该平台可能的输入方式，外加
>   `Leave as [TO BE CONFIGURED]`——在此处是合理的答案，待简报存在后
>   可通过 `/project-settings` 重新设置。
>
> 手柄支持和触控支持仍来自上方的平台表格；只有主要输入取决于游戏类型。

在写入之前，展示推导出的取值并请用户确认或调整。

已填写部分的示例：
```markdown
## Input & Platform
- **Target Platforms**: PC, Console
- **Input Methods**: Keyboard/Mouse, Gamepad
- **Primary Input**: Gamepad
- **Gamepad Support**: Full
- **Touch Support**: None
- **Platform Notes**: All UI must support d-pad navigation. No hover-only interactions.
```

### 其余部分
- **性能预算**：询问：
  - 提示："我现在应该设置默认性能预算，还是留待以后设置？"
  - 选项：`[A] 现在设置默认值（60fps、16.6ms 帧预算、适合引擎的绘制调用上限）` / `[B] 留作 [TO BE CONFIGURED]——等我确定目标硬件后再设置`
  - 如果选 [A]：填入建议的默认值。如果选 [B]：保留为占位符。
- **测试**：建议适合引擎的框架——Godot 用 **gdUnit4**，
  Unity 用 NUnit，Unreal 用 Automation Spec——并在添加前询问。
  > **必须与第 5.5.1 节中的 `commands.test` 保持一致，该命令写入的是 gdUnit4 自己的
  > 运行器（`res://addons/gdUnit4/bin/GdUnitCmdTool.gd`），并且必须与
  > `.claude/docs/coding-standards.md` 保持一致，后者也指定了同一个运行器。** 在此处
  > 指定 GUT 会导致该技能在同一次运行中推荐一个框架却配置另一个框架。
- **禁止模式**：保留为占位符——不要预先填充。
- **允许的库**：保留为占位符——不要预先填充项目当前并不需要的依赖。只有当某个库正在被实际集成时才在此添加，而不是出于推测。

> **护栏**：绝不要向允许的库中添加推测性的依赖。例如，除非 Steam 集成正在本次会话中实际开始，否则不要添加 GodotSteam。发布后的集成应在该项工作开始时添加到允许的库中，而不是在引擎设置期间添加。

### 引擎专家路由

同时使用所选引擎的正确路由填充 `technical-preferences.md` 中的 `## Engine Specialists` 部分：

**对于 Godot** — 参见 `references/godot-language-config.md`（**A3**）中与所选语言匹配的路由表。

**对于 Unity：**
```markdown
## Engine Specialists
- **Primary**: unity-specialist
- **Language/Code Specialist**: unity-specialist (C# review — primary covers it)
- **Shader Specialist**: unity-shader-specialist (Shader Graph, HLSL, URP/HDRP materials)
- **UI Specialist**: unity-ui-specialist (UI Toolkit UXML/USS, UGUI Canvas, runtime UI)
- **Additional Specialists**: unity-dots-specialist (ECS, Jobs system, Burst compiler), unity-addressables-specialist (asset loading, memory management, content catalogs)
- **Routing Notes**: Invoke primary for architecture and general C# code review. Invoke DOTS specialist for any ECS/Jobs/Burst code. Invoke shader specialist for rendering and visual effects. Invoke UI specialist for all interface implementation. Invoke Addressables specialist for asset management systems.

### File Extension Routing

| File Extension / Type | Specialist to Spawn |
|-----------------------|---------------------|
| Game code (.cs files) | unity-specialist |
| Shader / material files (.shader, .shadergraph, .mat) | unity-shader-specialist |
| UI / screen files (.uxml, .uss, Canvas prefabs) | unity-ui-specialist |
| Scene / prefab / level files (.unity, .prefab) | unity-specialist |
| Native extension / plugin files (.dll, native plugins) | unity-specialist |
| General architecture review | unity-specialist |
```

**对于 Unreal：**
```markdown
## Engine Specialists
- **Primary**: unreal-specialist
- **Language/Code Specialist**: ue-blueprint-specialist (Blueprint graphs) or unreal-specialist (C++)
- **Shader Specialist**: unreal-specialist (no dedicated shader specialist — primary covers materials)
- **UI Specialist**: ue-umg-specialist (UMG widgets, CommonUI, input routing, widget styling)
- **Additional Specialists**: ue-gas-specialist (Gameplay Ability System, attributes, gameplay effects), ue-replication-specialist (property replication, RPCs, client prediction, netcode)
- **Routing Notes**: Invoke primary for C++ architecture and broad engine decisions. Invoke Blueprint specialist for Blueprint graph architecture and BP/C++ boundary design. Invoke GAS specialist for all ability and attribute code. Invoke replication specialist for any multiplayer or networked systems. Invoke UMG specialist for all UI implementation.

### File Extension Routing

| File Extension / Type | Specialist to Spawn |
|-----------------------|---------------------|
| Game code (.cpp, .h files) | unreal-specialist |
| Shader / material files (.usf, .ush, Material assets) | unreal-specialist |
| UI / screen files (.umg, UMG Widget Blueprints) | ue-umg-specialist |
| Scene / prefab / level files (.umap, .uasset) | unreal-specialist |
| Native extension / plugin files (Plugin .uplugin, modules) | unreal-specialist |
| Blueprint graphs (.uasset BP classes) | ue-blueprint-specialist |
| General architecture review | unreal-specialist |
```

### 协作步骤
向用户展示已填写的偏好设置。对于 Godot，请包含所选语言，并说明完整的命名约定和路由表所在位置：
> "以下是 [引擎]（Godot 则为 [语言]）的默认技术偏好设置。命名约定和专家路由位于本技能的 references 目录中——我将应用 [GDScript/C#/Both] 变体。您想自定义其中任何一项，还是我可以将它们保存到 `.claude/docs/technical-preferences.md`？"

对于所有其他引擎，直接展示默认值，无需引用附录。

在写入文件之前等待批准。

---
