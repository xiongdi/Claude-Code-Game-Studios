# Lens：引擎专家的二次审视（阶段 5）

在引擎审计之后、引擎确定之后阅读。它包含主引擎专家检查过的内容；你在这里应用它。使用对应 `engine.name` 的章节：Godot、Unity 或 Unreal；对于 Web，使用主程序员的章节。

## 如何审视

逐一检查每个包含引擎相关决策或 `Post-Cutoff APIs Used` 字段的 ADR、引擎参考文档以及上述审计发现，并：

1. 确认或质疑每一条审计发现。
2. 找出审计遗漏的引擎反模式：一个 ADR 可以只使用当前 API，却仍然为任务选错了工具。下面的列表是常见情况；它们是提示，而非全部。
3. 标记出假设了所固定版本并不具备的行为的 ADR。

每一条 API 或版本声明都来自引擎参考文档 `docs/engine-reference/[engine]/*.md` 和 `docs/engine-reference/[engine]/modules/*.md`（`VERSION.md`、`breaking-changes.md`、`deprecated-apis.md`、`current-best-practices.md` 以及各模块）。属于引擎实践而非 API 事实的反模式可以来自这些列表；参考文档未涵盖的 API 行为标记为 `unverified`，绝不凭记忆断言。

## Godot

- 为任务选错节点类型：通过每帧设置位置来驱动的 `RigidBody`（应使用 `CharacterBody` 或 `AnimatableBody`）、用物理体或 `RayCast` 做纯重叠检测（应使用 `Area`）、为数百个相同网格使用独立节点（应使用 `MultiMeshInstance`）、为大量实体每个实体配一个 `Timer` 节点、在 `RefCounted` 或 `Resource` 就足够的地方使用 `Node`。
- 在事件即可完成的地方每帧执行工作；本应放在 `_physics_process` 中的逐帧逻辑却放在 `_process` 中，或反之。
- 使用冗长的 `get_node()` 路径访问远处节点，而不是信号、分组或导出引用；破坏了“向下调用，向上发信号”。
- 把 Autoload 当作杂物堆放处，或依赖场景状态；游戏状态分散在多个 autoload 中。
- 共享数据硬编码在脚本中，而不是使用 `Resource`/`.tres`；使用基于路径的引用，而不是能在重命名后存活的 UID。
- 大量短生命周期实例（投射物、敌人）没有对象池。

## Unity

- 用 `Find()`、`FindObjectOfType()` 或 `SendMessage()` 做连接；在 `Update()` 中调用 `GetComponent`。
- 用 `Resources.Load()` 做运行时加载（应使用 Addressables）；硬 prefab 引用会把内容拖进每个构建。
- 在热路径中分配内存；频繁生成的对象没有对象池。
- 新项目使用旧版输入管理器或内置渲染管线。
- UI 持有游戏状态；把 `DontDestroyOnLoad` 当作场景模式；未设置脚本执行顺序却假设初始化顺序。
- 数千个实体以 MonoBehaviour 实现，却没有给出反对 DOTS 的理由。

## Unreal

- Actor 在 tick 却没有实际工作；每帧生成和销毁而不是使用对象池；在本应使用 `FName` 查找的地方做字符串操作。
- 在项目使用 GAS（Gameplay Effects、Attribute Sets）的地方直接修改属性；在本应使用 Gameplay Tags 的地方使用布尔值。
- 硬引用导致内容总是被加载；游戏数据没有使用软引用或 Asset Manager。
- 本应放在 C++ 中的大量逻辑放在 Blueprint 图表中；裸 UObject 指针没有 `UPROPERTY`。
- 多人游戏状态不是服务器权威的，或复制了超出所需的内容。

## Web（主程序员的视角）

- 决策难以用所述框架和语言实现；程序员不得不自行发明接口。
- 游戏状态使用全局可变状态或单例；调优值硬编码。
- 本可事件驱动的工作却每帧执行；在帧循环中分配内存。
- 带数字的成本论断：引用实体数量和帧预算以及差距，并指出一个可行的替代方案。

## 输出

将发现写在 `### Engine Specialist Findings` 下，每条都注明对应的 ADR 及其依据的参考文件（或 `unverified`）。它们在裁决中的权重与审计发现相同。
