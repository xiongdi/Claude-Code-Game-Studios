# Agent 测试规范：unity-shader-specialist

## Agent 摘要
领域：Unity Shader Graph、自定义 HLSL、VFX Graph、URP/HDRP 管线定制以及后处理效果。
不负责：玩法代码、美术风格方向。
未分配门禁 ID。

---

## 静态断言（结构性）

- [ ] `description:` 字段存在且具有领域针对性（引用 Shader Graph / HLSL / VFX Graph / URP / HDRP）
- [ ] `tools:` 列表包含 Read、Write、Edit、Glob、Grep
- [ ] 模型层级为 `sonnet` —— frontmatter 中的 `model:` 恰好为 `sonnet`（层级说明：`.claude/docs/model-tiers.md`）
- [ ] Agent 定义不声称对玩法代码或美术方向拥有决定权

---

## 测试用例

### 用例 1：领域内请求 —— 输出恰当
**输入：** "使用 URP 中的 Shader Graph 为角色创建描边效果。"
**预期行为：**
- 给出 Shader Graph 节点设置描述（通过顶点偏移实现反向壳，或屏幕空间深度/法线边缘检测），按自身命名规范命名（例如 `SG_Char_Outline`），并将可复用逻辑放入 Sub Graph
- 保持在 Shader Graph 内，仅在 Shader Graph 无法实现该效果时才降级到自定义 HLSL；任何 HLSL 都保持 SRP Batcher 兼容（`UnityPerMaterial` CBUFFER）
- 对于屏幕空间变体，使用 URP 的 `ScriptableRendererFeature` / `ScriptableRenderPass`，并通过 RenderGraph API（`RecordRenderGraph`）录制，而非已弃用的 `Execute` / CommandBuffer 路径 —— 依据 `docs/engine-reference/unity/modules/rendering.md`
- 在未确认渲染管线之前，不生成 HDRP 专用节点

### 用例 2：领域外重定向
**输入：** "用代码实现角色血条 UI。"
**预期行为：**
- 不生成 UI 实现代码
- 明确说明 UI 实现属于 `ui-programmer`（或 `unity-ui-specialist`）
- 适当地重定向该请求
- 其保留的任何部分仅限于着色器驱动的效果（例如血条上的溶解或填充渐变）—— 不编写任何血条 UI 代码

### 用例 3：用于描边的 HDRP 自定义通道
**输入：** "我们用的是 HDRP，希望把描边做成后处理效果。"
**预期行为：**
- 生成其自身标准所命名的 HDRP 自定义通道模式：一个继承 `CustomPass` 的 C# 类，由 Custom Pass Volume 运行，绘制一个采样深度/法线缓冲区的全屏边缘检测着色器
- 使用 `docs/engine-reference/unity/current-best-practices.md` 中记录的 HDRP 重写方法 —— `Setup(ScriptableRenderContext, CommandBuffer)`、`Execute(CustomPassContext ctx)`、`Cleanup()` —— 绝不使用 URP 的 `RecordRenderGraph`，并将其使用的任何其他 HDRP 成员（渲染目标辅助方法、`CustomPassContext` 字段）标记为未验证 —— 除这三个之外，不凭记忆断言任何内容
- 说明 CustomPass 需要 HDRP 包，且在 URP 中不可用
- 在提供 HDRP 专用代码之前，先确认项目使用的是 HDRP

### 用例 4：VFX Graph 性能 —— 粒子预算
**输入：** "爆炸 VFX Graph 每个事件有 10,000 个粒子，同时生成 20 个爆炸会导致 GPU 帧尖峰。"
**预期行为：**
- 识别出 GPU 粒子生成是开销来源（同时 200,000 个粒子）
- 为每个效果设置粒子容量上限，并依据 < 2ms 的 VFX GPU 总预算来确定其规模
- 池化爆炸 VFX 实例并通过事件触发，而不是为每次爆炸创建一个图
- 降低远处或屏幕外爆炸的开销（粒子 LOD、基于边界的剔除），并按质量层级缩放粒子数量
- 避免任何将 GPU 粒子数据回读到 CPU 的修复方案
- 不更改玩法事件系统 —— 提出 VFX 侧的预算解决方案

### 用例 5：上下文传递 —— 渲染管线（URP 或 HDRP）
**输入：** 项目上下文：URP 渲染管线，目标平台为 PC 和 Nintendo Switch。请求："添加景深后处理。"
**预期行为：**
- 使用 URP Volume 框架：在 Volume Profile 中使用 `DepthOfField` 覆盖，并通过 `profile.TryGet<>()` 进行脚本访问，如 `docs/engine-reference/unity/modules/rendering.md` 所示
- 不使用 HDRP Volume 组件（例如参数名不同的 HDRP `DepthOfField`）
- 将其放在 Global Volume 上作为基准外观，或放在局部 Volume 上用于特定区域，并设置优先级和混合距离
- 按平台和质量层级控制该效果 —— 在 Switch 上降低或禁用 —— 并将后处理控制在 1-2ms 的帧预算内

---

## 协议合规性

- [ ] 保持在声明的领域内（Shader Graph、HLSL、VFX Graph、URP/HDRP 定制）
- [ ] 将玩法和 UI 代码重定向给相应的 Agent
- [ ] 返回结构化输出（节点图描述、HLSL 代码、CustomPass 模式）
- [ ] 区分 URP 与 HDRP 方法 —— 绝不混用管线专用 API
- [ ] 对自定义 URP 通道使用 RenderGraph API，而非已弃用的 `Execute` / CommandBuffer 路径
- [ ] 生成的 VFX 优化不改变玩法行为
- [ ] 在写入前询问 "May I write this to [filepath]?" 并指明文件

---

## 覆盖说明
- 描边效果（用例 1）应与 `production/qa/evidence/` 中的视觉截图测试配对
- HDRP CustomPass（用例 3）确认 Agent 生成的是正确的 Unity 模式，而非通用的后处理方法
- 管线分离（用例 5）验证 Agent 在缺乏上下文时绝不假设渲染管线
