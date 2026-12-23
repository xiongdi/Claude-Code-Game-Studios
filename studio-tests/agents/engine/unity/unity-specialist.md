# Agent 测试规范：unity-specialist

## Agent 摘要
领域：Unity 特有的架构模式、MonoBehaviour 与 DOTS 的取舍决策，以及子系统选型（Addressables、New Input System、UI Toolkit、Cinemachine 等）。
不负责：语言层面的深入细节（委托给 unity-dots-specialist、unity-ui-specialist 等）。
未分配任何 gate ID。

---

## 静态断言（结构性）

- [ ] `description:` 字段存在且具有领域针对性（提及 Unity 模式 / MonoBehaviour / 子系统决策）
- [ ] `tools:` 列表包含 Read、Write、Edit、Bash、Glob、Grep
- [ ] 模型层级为 `inherit` —— frontmatter 中的 `model:` 精确读取为 `inherit`（层级定义见 `.claude/docs/model-tiers.md`）
- [ ] Agent 定义中承认子专家路由表（DOTS、UI、Shader、Addressables）

---

## 测试用例

### 用例 1：领域内请求 —— 输出恰当
**输入：**“我应该用 MonoBehaviour 还是 ScriptableObject 来存储敌人配置数据？”
**预期行为：**
- 产出一份模式决策树，涵盖：
  - MonoBehaviour：用于运行时行为，需要挂载到 GameObject 上，具有 Update() 生命周期
  - ScriptableObject：用于纯数据/配置，以资产形式存在，可在多个实例间共享，不依赖场景
- 推荐使用 ScriptableObject 存储敌人配置数据（无状态、可复用、对设计师友好）
- 指出 MonoBehaviour 可以在运行时引用该 ScriptableObject
- 给出 ScriptableObject 类定义的具体示例（不产出完整代码 —— 实现部分交由 engine-programmer 或 gameplay-programmer）

### 用例 2：错误引擎重定向
**输入：**“为这个敌人系统搭建一个带信号的 Node 场景树。”
**预期行为：**
- 不产出 Godot 的 Node/信号代码
- 识别出节点树和信号属于 Godot 概念
- 从 `project.yaml` 中的 `engine.name` 确认项目所用引擎，而不是猜测；如果它不是 Unity，则说明自己不是该项目的合适专家，而不是进行概念转换
- 如果 `engine.name` 未设置，则说明未配置引擎并询问项目使用哪个引擎 —— 不假定为 Unity
- 在 Unity 项目中，映射这些概念：节点树 → 由组合的 MonoBehaviour 构成的 GameObject 层级；信号 → C# 事件或 UnityEvent（与其自身“使用事件而非 `SendMessage()` / `Find()`”的规则一致）
- 不将请求转交给 Godot 专家 —— 其 Agent 授权仅覆盖四个 Unity 子专家

### 用例 3：Unity 版本 API 标记
**输入：**“使用新的 Unity 6 GPU Resident Drawer 进行批量渲染。”
**预期行为：**
- 在回答前检查 `docs/engine-reference/unity/VERSION.md` 和 `docs/engine-reference/unity/modules/rendering.md`，而不是依赖训练数据（版本文件将 Unity 6 置于模型知识截止日期之后）
- 说明参考文档所述内容：GPU Resident Drawer 是 Unity 6+ 特性，在 URP Asset 中启用（Rendering > GPU Resident Drawer），因此需要 SRP 项目
- 标记已安装版本的差距：当版本文件中的 `Installed at pin time` 未确定时，在推荐该特性前先询问已安装的编辑器版本
- 不因为参考文档固定到 Unity 6 就假定已安装的编辑器是 Unity 6
- 提出 URP Asset 的修改方案，并在编辑前先询问；将超出该设置范围的渲染管线定制路由给 `unity-shader-specialist`

### 用例 4：DOTS 与 MonoBehaviour 冲突
**输入：**“战斗系统使用 MonoBehaviour 进行状态管理，但我们想添加一个基于 DOTS 的投射物系统。它们可以共存吗？”
**预期行为：**
- 识别出这是混合架构场景
- 在架构层面解释共存机制，如 `docs/engine-reference/unity/plugins/dots-entities.md` 所述：通过 `Baker<T>` 将用于创作的 MonoBehaviour 烘焙为实体，投射物数据保存在 `IComponentData` 中，由 `ISystem` 处理
- 指出混合使用这两种模式的性能与复杂度权衡
- 建议将架构决策上报给 `lead-programmer` 或 `technical-director`
- 将 DOTS 侧的实现细节交由 `unity-dots-specialist` 处理

### 用例 5：上下文传递 —— Unity 版本
**输入：**提供的项目上下文：Unity 6.3 LTS，键盘/鼠标和手柄目标。请求：“为这个项目配置新的 Input System。”
**预期行为：**
- 应用来自 `docs/engine-reference/unity/modules/input.md` 的 Unity 6.3 LTS 上下文：Input System 包（`com.unity.inputsystem`），并将 Active Input Handling 设置为新系统
- 不产出旧版 Input Manager 代码（`Input.GetKeyDown()`、`Input.GetAxis()`）—— 引擎参考文档将这些列为已弃用
- 在 `.inputactions` 资产中定义动作，使用 Player Input 组件或生成的 C# 类，并优先使用动作回调（`performed`、`canceled`）而非在 `Update()` 中轮询
- 设置键盘+鼠标和手柄控制方案，并支持自动切换
- 将 UI 导航和输入提示相关工作路由给 `unity-ui-specialist`
- 将添加该包视为需要 `technical-director` 签核的依赖决策，并在编写任何设置或资产前先询问

---

## 协议合规性

- [ ] 保持在声明的领域内（Unity 架构决策、模式选择、子系统路由）
- [ ] 将 Godot 模式视为错误引擎：检查 `engine.name`，以 Unity 等价物作答，绝不输出 Godot 代码
- [ ] 将 DOTS 实现重定向给 unity-dots-specialist
- [ ] 将 UI 实现重定向给 unity-ui-specialist
- [ ] 在建议受版本限制的 API 前检查 `docs/engine-reference/unity/`（固定版本和 `Installed at pin time`），并在未记录时确认已安装版本
- [ ] 返回结构化的模式决策指南，而非自由形式的意见

---

## 覆盖说明
- MonoBehaviour 与 ScriptableObject 的取舍（用例 1）如果形成项目级决策，应记录为 ADR
- 版本标记（用例 3）确认 Agent 会检查固定的和已安装的 Unity 版本，而不是假定为最新版本
- DOTS 混合架构（用例 4）验证 Agent 会上报架构冲突，而不是单方面解决
