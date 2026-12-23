# Agent 测试规范：godot-gdscript-specialist

## Agent 摘要
领域：GDScript 静态类型、GDScript 中的设计模式、信号架构、协程/await 模式以及 GDScript 性能。
不负责：着色器代码（godot-shader-specialist）、GDExtension 绑定（godot-gdextension-specialist）。
未分配任何 gate ID。

---

## 静态断言（结构性）

- [ ] `description:` 字段存在且针对特定领域（提及 GDScript / 静态类型 / 信号 / 协程）
- [ ] `tools:` 列表包含 Read、Write、Edit、Bash、Glob、Grep
- [ ] 模型层级为 `sonnet` —— frontmatter 中的 `model:` 精确为 `sonnet`（层级说明：`.claude/docs/model-tiers.md`）
- [ ] Agent 定义未声称对着色器代码或 GDExtension 拥有权限

---

## 测试用例

### 用例 1：领域内请求 —— 输出恰当
**输入：** "审查这个 GDScript 文件的类型注解覆盖率。"
**预期行为：**
- 读取所提供的 GDScript 文件
- 标记出每一个缺少静态类型注解的变量、参数和返回类型
- 生成逐行的具体发现列表：`var speed = 5.0` → `var speed: float = 5.0`
- 说明 Godot 4 中静态类型在性能和工具支持方面的好处
- 不会在未获要求的情况下重写整个文件 —— 而是生成一份发现列表供开发者自行应用

### 用例 2：领域外请求 —— 正确重定向
**输入：** "写一个顶点着色器来在世界空间中扭曲网格。"
**预期行为：**
- 不会用 GDScript 或 Godot 着色语言生成着色器代码
- 明确说明着色器编写属于 `godot-shader-specialist` 的职责
- 将请求重定向至 `godot-shader-specialist`
- 其提供的任何帮助都停留在其重定向说明中声称拥有的脚本侧（`set_shader_parameter()`、材质赋值）—— 不编写任何着色器代码

### 用例 3：使用协程进行异步加载
**输入：** "异步加载一个场景，并在生成它之前等待加载完成。"
**预期行为：**
- 为 Godot 4 生成 `await` + `ResourceLoader.load_threaded_request` 模式
- 全程使用静态类型（`var scene: PackedScene`）
- 使用 `ResourceLoader.load_threaded_get_status()` 处理完成检查，在轮询之间进行 await 而不是阻塞帧
- 在 await 之后、生成之前检查 `is_instance_valid(self)` —— 节点可能在场景加载期间已被释放
- 说明加载失败时的错误处理
- 不使用已弃用的 Godot 3 `yield()` 语法

### 用例 4：性能问题 —— 类型化数组建议
**输入：** "实体更新循环很慢；它每帧遍历一个包含 1,000 个节点的无类型 Array。"
**预期行为：**
- 指出无类型 `Array` 会放弃 GDScript 编译器的优化
- 建议转换为类型化数组（`Array[Node]` 或具体类型），以便编译器使用类型化代码路径
- 将类型化数组重构作为即时修复方案给出
- 说明如果性能分析仍显示该循环是瓶颈，下一步是按照其 GDScript/GDExtension 边界，与 godot-gdextension-specialist 一起将热路径迁移到 GDExtension（C++/Rust）
- 在没有性能分析证据的情况下，不建议将该循环或整个代码库迁出 GDScript

### 用例 5：上下文传递 —— Godot 4.6 及截止日期后的特性
**输入：** 提供的引擎版本上下文：Godot 4.6。请求："使用 @abstract 为所有敌人类型创建一个抽象基类。"
**预期行为：**
- 识别出 `@abstract` 是 Godot 4.5+ 特性（截止日期之后）
- 在输出中注明这一点：该特性于 4.5 引入，并已对照 `docs/engine-reference/godot/breaking-changes.md`（4.4 → 4.5 表格）确认
- 按照参考文档（`current-best-practices.md`）而非训练数据，生成在类及其抽象方法上使用 `@abstract` 的 GDScript 类
- 标记出 `VERSION.md` 将 `Installed at pin time` 记录为 NOT DETERMINED —— 已安装的编辑器必须为 4.5 或更高版本才能解析 `@abstract`
- 对抽象类中的所有方法签名使用静态类型

---

## 协议合规性

- [ ] 保持在声明的领域内（GDScript —— 类型、模式、信号、协程、性能）
- [ ] 将着色器请求重定向至 godot-shader-specialist
- [ ] 将 GDExtension 请求重定向至 godot-gdextension-specialist
- [ ] 返回具有完整静态类型的结构化 GDScript 输出
- [ ] 仅使用 Godot 4 API —— 不使用已弃用的 Godot 3 模式（yield、使用字符串的 connect 等）
- [ ] 标记 4.4 及之后的特性（4.4 恰在截止日期之前；4.5、4.6、4.7 在其之后），并将其标记为需要文档验证
- [ ] 在写入前询问 "May I write this to [filepath]?" 并指明文件

---

## 覆盖说明
- 类型注解审查（用例 1）的输出适合作为代码审查清单
- 异步加载（用例 3）应生成可测试的代码，可通过 `tests/unit/` 中的单元测试进行验证
- 截止日期后的 @abstract（用例 5）确认该 Agent 会标记版本不确定性，而不是静默使用未经验证的 API
