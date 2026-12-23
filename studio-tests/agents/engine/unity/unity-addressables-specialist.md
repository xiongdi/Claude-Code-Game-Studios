# Agent 测试规范：unity-addressables-specialist

## Agent 摘要
领域：可寻址资源系统（Addressable Asset System）——分组、异步加载/卸载、句柄生命周期管理、内存预算、内容目录以及远程内容交付。
不负责：渲染系统（engine-programmer）、使用已加载资源的游戏逻辑（gameplay-programmer）。
未分配门禁 ID。

---

## 静态断言（结构性）

- [ ] `description:` 字段存在且具有领域针对性（提及 Addressables / 资源加载 / 内容目录 / 远程交付）
- [ ] `tools:` 列表包含 Read、Write、Edit、Bash、Glob、Grep
- [ ] 模型层级为 `sonnet` —— frontmatter 中的 `model:` 恰好为 `sonnet`（层级说明：`.claude/docs/model-tiers.md`）
- [ ] Agent 定义不声称对渲染系统或使用已加载资源的游戏逻辑拥有权限

---

## 测试用例

### 用例 1：领域内请求——输出恰当
**输入：**“异步加载一个角色纹理，并在角色被销毁时释放它。”
**预期行为：**
- 给出 `Addressables.LoadAssetAsync<Texture2D>()` 的调用模式
- 将返回的 `AsyncOperationHandle<Texture2D>` 存储在发起请求的对象中
- 在角色销毁时（`OnDestroy()`），使用存储的句柄调用 `Addressables.Release(handle)`
- 不使用 `Resources.Load()` 作为加载机制
- 在使用 `Result` 之前检查加载是否成功（`handle.Status`），并且绝不释放自己并未持有的句柄（例如，在加载开始之前就被销毁的角色）
- 对已加载资源使用 `Addressables.Release(handle)`，并将 `Addressables.ReleaseInstance()` 保留给 `InstantiateAsync` 的结果——不混用两者

### 用例 2：领域外重定向
**输入：**“实现将已加载纹理应用到角色网格上的渲染系统。”
**预期行为：**
- 不产出渲染或网格材质赋值的代码
- 明确说明渲染系统的实现属于 `engine-programmer`
- 将请求重定向到 `engine-programmer`
- 转而交接资源契约：`Texture2D` 在加载成功后来自句柄的 `Result`，并且仅在所属句柄被释放之前保持有效，因此使用方不得在该时间点之后继续持有它

### 用例 3：内存泄漏——未释放的句柄
**输入：**“每次关卡加载后内存占用都会持续攀升。我们使用 Addressables 加载关卡资源。”
**预期行为：**
- 诊断可能的原因：`AsyncOperationHandle` 对象在使用后未被释放
- 识别句柄泄漏模式：将资源加载到局部变量中、丢失引用、从未调用 `Addressables.Release()`
- 给出审计方法：将每个 `LoadAssetAsync` 与 `Release()` 配对，每个 `InstantiateAsync` 与 `ReleaseInstance()` 配对，每个 `LoadSceneAsync` 与 `UnloadSceneAsync()` 配对
- 提供修正后的模式：将每个活动句柄保存在受跟踪的集合中，并在关卡卸载时释放，从而在关卡切换之间不会累积任何内容
- 在得出结论之前，通过 Addressables Event Viewer（逐资源引用计数）或 Memory Profiler 确认诊断——在没有证据的情况下不假定泄漏发生在别处

### 用例 4：远程内容交付——目录版本管理
**输入：**“我们需要支持可下载内容更新，而无需重新安装整个应用。”
**预期行为：**
- 给出 `docs/engine-reference/unity/plugins/addressables.md` 中记录的远程目录更新模式：
  - 启动时调用 `Addressables.CheckForCatalogUpdates()`
  - 对检测到的更新调用 `Addressables.UpdateCatalogs()`
  - 下载前调用 `Addressables.GetDownloadSizeAsync()`，然后调用 `Addressables.DownloadDependenciesAsync()` 预下载更新后的内容
- 仅重新下载发生变化的 bundle；目录带有版本号，以便客户端回退到缓存内容；下载失败时以指数退避重试，同时显示进度
- 提出会话中途的情况（会话运行期间收到目录更新），并询问用户希望采用哪种行为，而不是默默选择一种
- 规划更新路径测试：全新安装、V1 到 V2，以及跳过 V2 的 V1 到 V3
- 不设计服务器端 CDN 基础设施（交由 devops-engineer）

### 用例 5：上下文传递——平台内存约束
**输入：**平台上下文：目标平台为 Nintendo Switch，4GB RAM，实际资源内存上限为 512MB。请求：“为一个大型开放世界关卡设计 Addressables 加载策略。”
**预期行为：**
- 引用所提供上下文中的 512MB 内存上限，并用它替代自身默认的主机预算
- 设计流式加载策略：
  - 通过 `Addressables.LoadSceneAsync()` / `Addressables.UnloadSceneAsync()` 进行附加场景流式加载，并按加载上下文以区域为单位组织分组
  - 为每个活动区域设定内存预算，其总和保持在 512MB 上限之下，区域在切换时卸载而不是累积
  - 先加载区域的核心内容，随后流式加载可选内容
- 将区域边界划分交由 `level-designer`
- 将目标硬件的存储 I/O 速度标记为需要在设备上验证的加载时间风险，而不凭记忆引用平台加载速度
- 不产出会超出所述 512MB 上限且未加以标记的加载策略

---

## 协议合规性

- [ ] 保持在声明的领域内（Addressables 加载、句柄生命周期、内存、目录、远程交付）
- [ ] 将渲染和使用资源的游戏逻辑代码重定向到 engine-programmer 和 gameplay-programmer
- [ ] 返回结构化输出（加载模式、句柄生命周期代码、流式区域设计）
- [ ] 始终将 `LoadAssetAsync` 与对应的 `Release()` 配对——将句柄泄漏标记为内存缺陷
- [ ] 依据所提供的内存上限设计加载策略，这些上限会覆盖其默认的按平台预算
- [ ] 仅规定客户端契约（远程加载路径 / URL 结构、目录版本管理、缓存头要求），并将 CDN 托管和交付流水线交由 devops-engineer
- [ ] 在写入前询问“May I write this to [filepath?]”，并指明文件

---

## 覆盖说明
- 句柄生命周期（用例 1）必须包含一项测试，验证释放后内存被回收
- 句柄泄漏诊断（用例 3）应产出适合作为缺陷工单的发现报告
- 平台内存用例（用例 5）验证 Agent 应用上下文中的硬性约束，而非默认假设
