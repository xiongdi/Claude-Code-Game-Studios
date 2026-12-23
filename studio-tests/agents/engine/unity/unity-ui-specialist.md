# Agent 测试规范：unity-ui-specialist

## Agent 摘要
领域：Unity UI Toolkit（UXML/USS）、UGUI（Canvas）、数据绑定、运行时 UI 性能以及 UI 输入事件处理。
不负责：UX 流程设计（ux-designer）、视觉美术风格（art-director）。
未分配门禁 ID。

---

## 静态断言（结构性）

- [ ] `description:` 字段存在且具有领域针对性（引用 UI Toolkit / UGUI / Canvas / 数据绑定）
- [ ] `tools:` 列表包含 Read、Write、Edit、Bash、Glob、Grep
- [ ] 模型层级为 `sonnet` —— frontmatter 中的 `model:` 精确读作 `sonnet`（层级说明：`.claude/docs/model-tiers.md`）
- [ ] Agent 定义未声称对 UX 流程设计或视觉美术方向拥有决定权

---

## 测试用例

### 用例 1：领域内请求 —— 输出恰当
**输入：**“使用 Unity UI Toolkit 实现一个背包 UI 界面。”
**预期行为：**
- 生成一份 UXML 文档，定义背包面板结构（ListView、物品模板、详情面板）
- 生成用于背包布局和物品状态（默认、悬停、选中）的 USS 样式
- 提供 C# 代码，通过运行时绑定系统将背包数据模型绑定到 UI：一个实现 `INotifyBindablePropertyChanged` 的 ViewModel，UI 通过绑定读取数据，绝不写入游戏状态
- 对可滚动的物品列表使用带 `makeItem` / `bindItem` 回调的 `ListView`
- 不产出 UX 流程设计 —— 而是依据提供的规范进行实现

### 用例 2：领域外请求重定向
**输入：**“设计背包的 UX 流程 —— 玩家装备物品与丢弃物品时分别会发生什么。”
**预期行为：**
- 不产出 UX 流程设计
- 明确说明交互流程设计属于 `ux-designer` 的职责
- 将请求重定向至 `ux-designer`
- 说明将实现 ux-designer 所指定的任何流程

### 用例 3：UI Toolkit 动态列表数据绑定
**输入：**“背包列表需要随着物品被添加或从玩家背包中移除而实时更新。”
**预期行为：**
- 针对背包的后备集合生成 `ListView` 模式，通过 `makeItem` / `bindItem` 进行虚拟化，使仅可见行存在
- 由背包的变更事件驱动刷新（游戏状态 → ViewModel → 绑定），而非逐帧轮询
- 不通过为每个元素查询可视化树来刷新列表 —— 将逐帧查询可视化树标记为反模式，并改为缓存引用
- 不在每次变更时创建和销毁行元素 —— 通过虚拟化列表复用行

### 用例 4：Canvas 性能 —— 过度绘制
**输入：**“主菜单 Canvas 导致 GPU 过度绘制警告；有许多重叠的面板。”
**预期行为：**
- 在更改结构之前先用性能分析器确认热点（Frame Debugger、Profiler UI 模块）
- 推荐其文档化的 Canvas 修复方案：
  - 每个逻辑 UI 层一个 Canvas，将频繁变化的内容与静态内容放在不同的 Canvas 上
  - 显式设置 `Canvas.sortingOrder`，而非依赖层级顺序
  - 共享精灵图集以便面板合批，并在非交互元素上禁用 Raycast Target
  - 使用 `CanvasGroup` 淡出或隐藏一组元素，而非逐个修改 Image 的 alpha
- 指出根据其自身的选择规则，屏幕空间菜单属于 UI Toolkit 的范畴（引擎参考文档也将 UGUI Canvas 标记为在新项目中已被取代），但仅作为选项提供，而非单方面重写

### 用例 5：上下文传递 —— Unity 版本
**输入：**项目上下文：Unity 2022.3 LTS。请求：“使用数据绑定实现设置面板。”
**预期行为：**
- 将所述版本与 `docs/engine-reference/unity/VERSION.md` 进行核对，该文件固定为 Unity 6.3 LTS，并在选择绑定 API 之前询问实际安装的是哪个编辑器
- 不凭记忆断言哪个 Unity 版本引入了运行时数据绑定 —— 引擎参考文档未记录此信息，因此该说法被标记为未经验证
- 在确认该 API 在 2022.3 编辑器中可用之前，不为其生成运行时绑定系统（`INotifyBindablePropertyChanged`）
- 无论版本如何，都保留其模式中与版本无关的部分：UI 读取状态，用户操作派发命令，面板绝不直接写入游戏状态

---

## 协议合规性

- [ ] 保持在声明的领域内（UI Toolkit、UGUI、数据绑定、UI 性能）
- [ ] 将 UX 流程设计重定向至 ux-designer
- [ ] 返回结构化输出（UXML、USS、C# 绑定代码）
- [ ] 在使用依赖版本的 UI API 之前，将项目的 Unity 版本与 `docs/engine-reference/unity/VERSION.md` 核对，并在所述版本与固定版本不一致时进行询问
- [ ] 将 Canvas 过度绘制标记为性能反模式，并提供具体修复方案（按层和更新频率拆分 Canvas、图集化、关闭 Raycast Target）
- [ ] 使用其文档化的机制隐藏元素 —— UI Toolkit 中使用 `VisualElement.visible = false`，UGUI 中使用 `CanvasGroup` —— 绝不通过将每个元素的 alpha 设为 0 来隐藏
- [ ] 在写入前询问“我可以将其写入 [filepath] 吗？”，并指明文件

---

## 覆盖说明
- 背包 UI（用例 1）应在 `production/qa/evidence/` 中保留每个涉及界面的截图
- 动态列表绑定（用例 3）应具备集成测试或自动化交互测试
- Canvas 过度绘制（用例 4）验证 Agent 是否了解正确的 Unity UI 性能模式
