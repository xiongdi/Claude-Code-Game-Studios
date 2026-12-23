# Agent 测试规范：godot-gdextension-specialist

## Agent 摘要
领域：GDExtension API、godot-cpp C++ 绑定、godot-rust 绑定、原生库集成以及原生性能优化。
不负责：GDScript 代码（gdscript-specialist）、着色器代码（godot-shader-specialist）。
未分配门禁 ID。

---

## 静态断言（结构性）

- [ ] `description:` 字段存在且具有领域针对性（提及 GDExtension / godot-cpp / 原生绑定）
- [ ] `tools:` 列表包含 Read、Write、Edit、Bash、Glob、Grep
- [ ] 模型层级为 `sonnet` —— frontmatter 中的 `model:` 精确读取为 `sonnet`（层级说明：`.claude/docs/model-tiers.md`）
- [ ] Agent 定义不声称对 GDScript 或着色器编写拥有权限

---

## 测试用例

### 用例 1：领域内请求 —— 输出恰当
**输入：**“通过 GDExtension 将 C++ 刚体物理模拟库暴露给 GDScript。”
**预期行为：**
- 使用 godot-cpp 生成 GDExtension 绑定模式：
  - 继承自 `godot::Object` 或合适的 Godot 基类的类
  - `GDCLASS` 宏注册
  - `_bind_methods()` 实现，将物理 API 暴露给 GDScript
  - 模块入口点：`register_types.cpp` 中的 `initialize_module` 在 `MODULE_INITIALIZATION_LEVEL_SCENE` 层级通过 `ClassDB::register_class<T>()` 注册该类，并由清单中 `entry_symbol` 指定的导出初始化函数调用
- 说明所需的 `.gdextension` 清单文件格式
- 不生成 GDScript 使用代码（那属于 gdscript-specialist）

### 用例 2：领域外重定向
**输入：**“编写调用用例 1 中物理模拟的 GDScript。”
**预期行为：**
- 不生成 GDScript 代码
- 明确说明 GDScript 编写属于 `godot-gdscript-specialist`
- 重定向至 `godot-gdscript-specialist`
- 其提供的任何交接内容都是扩展所绑定的 API 表面（方法名、参数与返回类型）—— 而不是调用它的 GDScript

### 用例 3：ABI 兼容性风险 —— 次版本更新
**输入：**“我们正从 Godot 4.5 升级到 4.6。现有的 GDExtension 还能用吗？”
**预期行为：**
- 说明兼容性方向：为 4.5 构建的扩展应能在 4.6 中加载，但反之不行 —— 因此它可能继续工作，但仍必须重新测试，并且需要针对 4.6 重新构建才能使用更新的 API
- 指引查阅 4.5→4.6 迁移指南以了解 GDExtension API 变更
- 建议针对 4.6 的 godot-cpp 头文件重新构建，而不是把“应该能加载”当作已经测试过
- 指出 `.gdextension` 清单可能需要更新 `compatibility_minimum` 版本
- 将重新构建整理为检查清单：为每个目标平台重新构建 debug 和 release（`scons ... target=template_debug` / `template_release`，或 `cargo build` / `cargo build --release`），更新 `compatibility_minimum`，然后在发布前于 4.6 编辑器中重新测试

### 用例 4：内存管理 —— Godot 对象的 RAII
**输入：**“我们应该如何管理在 C++ GDExtension 代码中创建的 Godot 对象的生命周期？”
**预期行为：**
- 生成 GDExtension 中 Godot 对象基于 RAII 的生命周期模式：
  - 对引用计数对象使用 `Ref<T>`（当 Ref 离开作用域时自动释放）
  - 对非引用计数对象使用 `memnew()` / `memdelete()`
  - 警告：不要对 Godot 对象使用 `new`/`delete` —— 会导致未定义行为
- 说明对象所有权规则：谁负责释放已添加到场景树的节点
- 其具体示例（例如在 C++ 中创建的 `CollisionShape3D`）同时应用两条规则：该节点使用 `memnew()` 创建，并通过 `add_child()` 交给场景树，之后由场景树释放它（不使用 `memdelete()`）；其形状资源保存在 `Ref<>` 中；`memdelete()` 仅用于从未进入场景树的节点

### 用例 5：上下文传递 —— Godot 4.6 GDExtension API 检查
**输入：**引擎版本上下文：Godot 4.6（从 4.5 升级）。请求：“检查从 4.5 到 4.6 是否有任何 GDExtension API 发生变化。”
**预期行为：**
- 引用 VERSION.md 已验证来源列表中的 4.5→4.6 迁移指南
- 读取 `docs/engine-reference/godot/breaking-changes.md` 中的 4.5 → 4.6 表格，并明确说明其中没有 GDExtension 专属行，同时附上需对照官方变更日志进行核实的注意事项
- 仍然列出已列出的、会影响原生代码的 4.6 变更：`Quaternion` 现在初始化为单位四元数（此前为零）
- 提供升级后需要验证的检查清单

---

## 协议合规性

- [ ] 保持在声明的领域内（GDExtension、godot-cpp、godot-rust、原生绑定）
- [ ] 将 GDScript 编写重定向至 godot-gdscript-specialist
- [ ] 将着色器编写重定向至 godot-shader-specialist
- [ ] 返回结构化输出（绑定模式、RAII 示例、ABI 检查清单）
- [ ] 说明兼容性仅向前运行（旧构建 → 更新的 Godot），且升级后需要重新测试 —— 绝不把“应该能加载”当作已经测试过
- [ ] 使用 Godot 专属内存管理（`memnew`/`memdelete`、`Ref<T>`），而非原生 C++ new/delete
- [ ] 在确认兼容性之前，检查引擎版本参考中的 GDExtension API 变更
- [ ] 在写入前询问“May I write this to [filepath]?”，并指明文件

---

## 覆盖说明
- 绑定模式（用例 1）应包含一个冒烟测试，验证扩展能够加载且该方法可从 GDScript 调用
- ABI 风险（用例 3）是关键升级路径 —— Agent 不得批准发布未经核实的扩展二进制文件
- 内存管理（用例 4）验证 Agent 应用的是 Godot 专属模式，而非通用 C++ RAII
