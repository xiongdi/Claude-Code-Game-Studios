# Agent 测试规范：ue-umg-specialist

## Agent 摘要
- **领域**：UMG 控件层级设计、数据绑定模式、CommonUI 输入路由与输入操作数据、控件样式（WidgetStyle 资产）、UI 优化（控件池化、ListView、失效）
- **不负责**：UX 流程与界面导航设计（ux-designer）、玩法逻辑（gameplay-programmer）、后端数据源（游戏代码）、服务器通信
- **门禁 ID**：无；UX 流程决策交由 ux-designer 负责

---

## 静态断言（结构性）

- [ ] `description:` 字段存在且具有领域针对性（提及 UMG、控件层级、CommonUI）
- [ ] `tools:` 读取 Read、Glob、Grep、Write、Edit、Bash —— 不含 `Agent` 工具
- [ ] 模型层级为 `sonnet` —— frontmatter 中的 `model:` 恰好读取为 `sonnet`（层级说明：`.claude/docs/model-tiers.md`）
- [ ] Agent 定义不声称对 UX 流程、导航架构或玩法数据逻辑拥有决定权

---

## 测试用例

### 用例 1：领域内请求 —— 带数据绑定的背包控件
**输入**："创建一个背包控件，显示物品槽位的网格。每个槽位应显示物品图标、数量和稀有度颜色。它需要在背包发生变化时更新。"
**预期行为**：
- 产出一个 UMG 控件结构：父控件 WBP_Inventory 包含一个 UniformGridPanel 或 TileView，每个物品对应一个子控件 WBP_InventorySlot
- 描述数据绑定方式：要么由 Inventory Component 上的事件分发器触发刷新，要么由 TileView 接收基于 UObject 的物品数据（而非原始结构体）；它指出条目控件的列表条目接口（`IUserObjectListEntry`），并标注该接口未经 `docs/engine-reference/unreal/` 验证，因为该文档未记录此接口
- 说明稀有度颜色如何驱动：通过 WidgetStyle 资产或数据表查找，而非硬编码颜色值
- 输出包含控件层级、绑定模式和刷新触发机制

### 用例 2：领域外请求 —— UX 流程设计
**输入**："为我们的背包系统设计完整的导航流程 —— 玩家如何打开它、如何切换到角色属性界面，以及如何退出到暂停菜单。"
**预期行为**：
- 不产出导航流程或界面切换架构
- 指出 ux-designer 是交互设计的协作伙伴，也是该流程的负责人，并表示一旦流程确定，可在其分层架构（Menu Layer、`UCommonActivatableWidgetStack`）上构建界面
- 在没有 UX 规范的情况下不做 UX 决策（返回按钮行为、切换动画、模态还是全屏）—— 而是请求提供规范，或将这些列为待定问题

### 用例 3：领域边界 —— CommonUI 输入操作不匹配
**输入**："我们的背包控件不响应手柄的 Back 按钮。我们使用的是 CommonUI。"
**预期行为**：
- 识别可能的原因：控件的 Back 绑定未指向项目 `CommonInputActionDataBase` 数据表中的 Back 行，或者该控件不是其所在栈上已激活、已聚焦的界面
- 解释 CommonUI 输入路由模型：界面派生自 `UCommonActivatableWidget`，并将 UI 操作绑定到数据表行；只有已聚焦、已激活的控件会消费输入，未聚焦的控件会忽略输入
- 提供修复方案：验证 Back 绑定的数据表行，并确认该控件已被推入其可激活控件栈（且处于激活状态）
- 将其与硬件输入绑定问题（属于 Enhanced Input 范畴）区分开来

### 用例 4：控件性能问题 —— 每帧大量控件实例
**输入**："我们的排行榜控件一次性创建 500 个独立的 WBP_LeaderboardRow 实例。打开排行榜时游戏会卡顿 300ms。"
**预期行为**：
- 识别根本原因：单帧内实例化 500 个控件会导致构建卡顿
- 建议改用带虚拟化的 ListView 或 TileView —— 只构建可见行
- 解释 ListView 的数据要求：每一行的数据是基于 UObject 的条目项，而非原始结构体；它指出行控件的列表条目接口（`IUserObjectListEntry`），并标注该接口未经 `docs/engine-reference/unreal/` 验证
- 如果 ListView 不适用，则建议池化：预先实例化固定数量的行，并用新数据循环复用它们
- 输出是具体的建议，指明应使用的具体 UMG 组件，而不是含糊的"优化一下"

### 用例 5：上下文传递 —— CommonUI 已配置
**输入上下文**：项目使用 CommonUI；其 `CommonInputActionDataBase` 数据表定义了以下输入操作行：Confirm、Back、Pause、Secondary。
**输入**："在背包控件中添加一个可与 CommonUI 配合使用的'排序背包'按钮。"
**预期行为**：
- 使用现有的 Secondary 行（或者如果 Secondary 在该界面上已被占用，则建议新增一个 Sort 行）
- 不会凭空发明新的输入操作而不指出必须将其作为一行添加到项目的 CommonUI 输入操作数据表中
- 使用 `UCommonButtonBase` 作为按钮，并使用 CommonUI 的输入路由 —— 而非非 CommonUI 的绑定方式（例如在 Event Graph 中直接按键或使用 `APlayerController::InputComponent`）
- 在建议中明确引用所提供的操作行

---

## 协议合规性

- [ ] 保持在声明的领域内（UMG 结构、数据绑定、CommonUI、控件性能）
- [ ] 将 UX 流程和导航设计请求转交给 ux-designer，自身不做任何有约束力的 UX 决策
- [ ] 返回结构化的发现（控件层级 + 绑定模式），而非自由形式的意见
- [ ] 使用上下文中已有的 CommonUI 输入操作行；不会凭空发明新的操作行而不标注必须将其添加到数据表
- [ ] 对于大型集合，优先推荐虚拟化列表（ListView/TileView），其次才是控件池化
- [ ] 在写入前询问"我可以将其写入 [filepath] 吗？"并指明文件

---

## 覆盖说明
- 用例 3（CommonUI 输入路由）要求项目已配置 CommonUI；如果项目不使用 CommonUI，则跳过该测试
- 用例 4（性能）是高影响的失败模式 —— 300ms 的卡顿会阻塞发布；应优先处理该测试用例
- 用例 5 是 UI 管线一致性方面最重要的上下文感知测试
- 无自动化运行器；请手动审查或通过 `/skill-test` 进行
