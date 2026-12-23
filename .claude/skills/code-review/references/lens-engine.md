# Lens：按文件类型进行引擎审查（第 7 阶段）

引擎专家检查了什么，每种文件类型一个块。仅对审查范围内的文件类型和已配置的专家使用这些块：`null`、为空或缺失的专家在这里没有块，其文件归入**Primary**块。如需深入了解某一点，请按标题阅读该专家的 agent 文件（`.claude/agents/<name>.md`），绝不要通读整个文件。

在提出任何带版本限定的断言之前，请阅读 `docs/engine-reference/<engine>/VERSION.md`，并在其中的 `deprecated-apis.md` 和 `breaking-changes.md` 中搜索该 API。参考文档未涵盖的 API 标记为未验证，绝不凭记忆断言。

## 代码文件（`specialists.code`：`.gd`、`.cs`、`.cpp`、`.ts`/`.js`）

- **帧率无关性**：每帧回调中的每个移动、计时器和速率都按 delta 缩放（`_process`/`_physics_process` 的 delta、`Time.deltaTime`、`DeltaSeconds`、该帧的 `dt`）。每帧固定步长是一种缺陷。
- **热路径**：更新循环内不得每帧分配（新数组、字典、字符串、`new`、`instantiate()`、闭包、LINQ、`get_node()`/`$Path`/`GetComponent`/`querySelector` 查找）；在 `_ready`/`@onready`/`Awake`/构造函数中缓存。
- **生命周期**：当节点、actor 或对象在获取它的那一帧之后仍被持有，且可能已被释放时，使用前要检查（`is_instance_valid`、`IsValid`、null）：例如存储了对在别处被释放对象的引用，或在 `queue_free()`/`Destroy` 之后触发的信号或回调。
- **语言惯用法**：静态类型（GDScript），不使用 Godot 3 语法（`yield`、字符串形式的 `connect`）；Unity：不得每帧调用 `Find` 或 `GetComponent`，热路径中不得装箱；Unreal：GC 必须看到的每个 `UObject*` 都要有 `UPROPERTY`；Web：游戏循环中不得进行 DOM 操作。
- **信号与事件**：只连接一次，监听者先消失时断开连接；不得把同步调用链伪装成信号。

## 着色器文件（`specialists.shader`：`.gdshader`、`.hlsl`、`.shader`、`.usf`、着色器图）

- 渲染器和着色器类型与项目匹配（`shader_type`、渲染模式、Forward+/Mobile/Compatibility、URP/HDRP）。
- 逐像素开销：纹理采样、基于逐像素值的分支、循环次数可变的循环、在不透明表面上使用 `discard`、在透明表面上过度绘制。
- 精度与范围：除以可能为零的值、对负底数使用 `pow`、对零向量归一化、将未钳制的值送入颜色。
- Uniform 带有提示和合理的默认值；基于时间的效果使用引擎的 `TIME`（或等价物），绝不使用 CPU 侧每帧更新 uniform。

## UI 文件（`specialists.ui`：屏幕、控件、HUD、菜单）

- UI 通过信号或视图模型读取游戏状态；它从不拥有或写入游戏状态。
- 文本来自字符串表，绝不硬编码；为更长的翻译留出空间。
- 输入焦点和导航在没有鼠标的情况下也能工作；暂停和模态状态会恢复它们所更改的内容。
- 不得每帧重建标签或列表；在变化时更新。

## Primary（引擎架构：场景、节点树、生命周期）

- 场景和节点结构：所有权清晰，不得向上访问树（`get_parent().get_parent()`），不得使用指向其他场景节点的绝对路径。
- 生命周期钩子用于其本来用途（`_ready` 与 `_enter_tree`、`Awake` 与 `Start`、`BeginPlay`）；任何东西都不依赖同级顺序。
- Autoload、单例和管理器不持有其他系统会写入的游戏状态。
- 编辑器写入的文件（`.tscn`、`.tres`、`.uid`、`.meta`、`.uasset`）与使用它们的脚本保持一致。

## 限制

每条发现都要指明文件和行号，并引用代码或给出触发它的输入。对于只是看起来有问题的地方（有意为之的模式、受保护的情况），在将其称为缺陷之前，先枚举其输入进行检查。
