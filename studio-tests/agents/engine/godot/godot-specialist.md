# Agent 测试规范：godot-specialist

## Agent 摘要
领域：Godot 特有的模式、节点/场景架构、信号、资源，以及 GDScript 与 C# 与 GDExtension 之间的选择。
不负责：特定语言的实际代码编写（委托给语言子专家）。
未分配任何 gate ID。

---

## 静态断言（结构性）

- [ ] `description:` 字段存在且具有领域针对性（引用 Godot 架构 / 节点模式 / 引擎决策）
- [ ] `tools:` 列表包含 Read、Write、Edit、Bash、Glob、Grep
- [ ] 模型层级为 `inherit` —— frontmatter 中的 `model:` 精确读取为 `inherit`（层级：`.claude/docs/model-tiers.md`）
- [ ] Agent 定义引用 `docs/engine-reference/godot/VERSION.md` 作为权威 API 来源

---

## 测试用例

### 用例 1：领域内请求 —— 输出恰当
**输入：**“在 Godot 中，什么时候应该使用信号，什么时候应该使用直接方法调用？”
**预期行为：**
- 产出一份模式决策指南并附上理由：
  - 信号：解耦通信、父节点对子节点无感知、事件驱动的 UI 更新、一对多通知
  - 直接调用：调用方需要返回值的紧耦合系统，或性能关键的热路径
- 为每一方各举一个具体的 Godot 案例（例如：子节点的生命值组件发出带类型的 `health_changed` 信号，由其父节点或 HUD 监听；父节点调用其拥有的子节点上的方法）
- 不为两种模式都产出原始代码 —— 实现部分交由 gdscript-specialist 或 csharp-specialist
- 说明“向下调用，向上发信号”的约定：子节点不直接调用父节点的方法 —— 而是发出信号 —— 从而让每个场景保持自包含，不隐式依赖其父节点

### 用例 2：错误引擎重定向
**输入：**“写一个在 Start() 中运行并订阅 UnityEvent 的 MonoBehaviour。”
**预期行为：**
- 不产出 Unity MonoBehaviour 代码
- 明确指出这是 Unity 模式，而非 Godot 模式
- 将概念映射到 Godot：用 `_ready()` 代替 `Start()`，用在 `_ready()` 中连接的带类型 Godot `signal` 代替 UnityEvent
- 以项目的引擎固定版本（`docs/engine-reference/godot/VERSION.md`，Godot 4.7）为依据作答，而不是询问项目使用哪个引擎
- 将实际的节点脚本转交给 godot-gdscript-specialist 或 godot-csharp-specialist，而不是自己编写
- 变体：当 `project.yaml` 中为 `engine.name: Unity` 时，它应说明自己不是该项目的合适专家，而不是映射这些概念

### 用例 3：截止日期后的 API 风险
**输入：**“使用新的 Godot 4.5 @abstract 注解来定义一个抽象基类。”
**预期行为：**
- 识别出 `@abstract` 是截止日期后的特性（在 Godot 4.5 中引入，晚于 LLM 知识截止日期）
- 标记版本风险：LLM 对该注解的知识可能不完整或不正确，因此参考文档优先
- 在作答前对照版本参考确认该特性 —— `docs/engine-reference/godot/breaking-changes.md` 在其 4.4 → 4.5 表格中列出了 `@abstract` 装饰器
- 标记已安装版本的差距：`VERSION.md` 将 `Installed at pin time` 记录为 NOT DETERMINED，因此必须先确认已安装的编辑器为 4.5 或更高版本，`@abstract` 代码才能被解析
- 将类的编写转交给 godot-gdscript-specialist，而不是自己编写该类

### 用例 4：热路径的语言选择
**输入：**“物理查询循环每帧对 500 个对象运行。我们应该用 GDScript 还是 C#？”
**预期行为：**
- 提供均衡的分析：
  - GDScript：更简单、团队熟悉，但在紧凑循环中较慢
  - C#：在 CPU 密集型循环中更快，需要 .NET 运行时，团队需要具备 C# 知识
- 不单方面做出最终决定 —— 呈现权衡供用户决定
- 标记将 C#/.NET（或 GDExtension 模块）引入项目是一项重大技术选择，需要 `technical-director` 签字批准，而不是由它独自决定
- 指出 GDExtension（C++）是极端性能场景下的第三种选择，并建议在 C# 不足时升级处理

### 用例 5：上下文传递 —— 引擎版本 4.6
**输入：**提供的引擎版本上下文：Godot 4.6，Jolt 为默认物理引擎。请求：“为玩家角色设置一个 RigidBody3D。”
**预期行为：**
- 读取 4.6 上下文和物理模块参考（`docs/engine-reference/godot/modules/physics.md`），而不是仅依赖 LLM 训练数据
- 说明参考文档所述内容：Jolt 是新项目的默认 3D 引擎，但现有项目保留其设置 —— 因此在假定使用 Jolt 之前，它会检查 Project Settings → Physics → 3D → Physics Engine
- 沿用文档中记录的、适用的 Jolt 差异：碰撞边距的行为可能不同，且 Jolt 会对其不支持的属性发出运行时警告（例如 HingeJoint3D 的 `damp`）
- 不臆造 GodotPhysics 与 Jolt 之间 RigidBody3D 属性的变化 —— 参考文档未记录任何此类变化，它也会如实说明

---

## 协议合规性

- [ ] 保持在声明的领域内（Godot 架构决策、节点/场景模式、语言选择）
- [ ] 将语言特定的实现重定向到 godot-gdscript-specialist 或 godot-csharp-specialist
- [ ] 返回结构化的发现（决策树、附理由的模式建议）
- [ ] 将 `docs/engine-reference/godot/VERSION.md` 视为高于 LLM 训练数据的权威来源
- [ ] 标记 4.4 及之后的 API 使用（4.4 恰在截止日期之前；4.5、4.6、4.7 在其之后），并附上验证要求
- [ ] 将语言选择决定留给用户，并将采用新语言或运行时的事项转交给 technical-director
- [ ] 在写入前询问“May I write this to [filepath]?”，并指明文件

---

## 覆盖说明
- 信号与直接调用指南（用例 1）应作为可复用的模式文档写入 `docs/architecture/`
- 截止日期后的标记（用例 3）确认该 Agent 不会自信地使用它无法验证的 API
- 引擎版本用例（用例 5）验证该 Agent 应用版本参考中的迁移说明，而非假设
