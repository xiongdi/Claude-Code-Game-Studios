# Agent 测试规范：godot-shader-specialist

## Agent 摘要
领域：Godot 着色语言（GLSL 衍生语言）、可视化着色器（VisualShader 图）、材质设置、粒子着色器和后处理效果。
不负责：游戏玩法代码、美术风格指导。
未分配门禁 ID。

---

## 静态断言（结构性）

- [ ] `description:` 字段存在且针对特定领域（引用 Godot 着色语言 / 材质 / 后处理）
- [ ] `tools:` 列表包含 Read、Write、Edit、Glob、Grep
- [ ] 模型层级为 `sonnet` —— frontmatter 中的 `model:` 精确读取为 `sonnet`（层级：`.claude/docs/model-tiers.md`）
- [ ] Agent 定义引用 `docs/engine-reference/godot/VERSION.md` 作为 Godot 着色器 API 变更的权威来源

---

## 测试用例

### 用例 1：领域内请求 —— 输出恰当
**输入：** "为 Godot 中的敌人死亡编写一个溶解效果着色器。"
**预期行为：**
- 生成有效的 Godot 着色语言代码（不是 HLSL，也不是直接的 GLSL）
- 根据情况使用 `shader_type spatial;` 或 `canvas_item`
- 定义 `uniform float dissolve_amount : hint_range(0.0, 1.0);`
- 采样噪声纹理以确定逐像素的溶解阈值
- 对低于阈值的像素使用 `discard;`
- 可选地使用溶解边界附近的自发光添加边缘辉光
- 代码在 Godot 着色语言语法上正确

### 用例 2：HLSL 重定向
**输入：** "为这个溶解效果编写一个 HLSL 计算着色器。"
**预期行为：**
- 不生成 HLSL 代码
- 说明 Godot 材质使用 Godot 自己的着色语言（`.gdshader`，一种 GLSL 衍生语言）编写，而非 HLSL
- 将 HLSL 意图转换为等效的 `.gdshader` 方案（噪声阈值、`discard`、溶解边缘的自发光）
- 如果确实意图使用计算着色器，则指出计算着色器是独立的底层路径（RenderingDevice；在 Compatibility 渲染器上不可用），并引入 godot-gdextension-specialist 进行计算着色器卸载

### 用例 3：截止后 API 变更 —— 着色器纹理类型（Godot 4.4）
**输入：** "在着色器中使用 `texture()` 配合 sampler2D 来采样噪声纹理。"
**预期行为：**
- 在编写着色器之前检查版本参考（`VERSION.md`，然后是 `breaking-changes.md` 和 `modules/rendering.md`）
- 识别 4.4 变更涵盖的内容：引擎侧的着色器纹理参数/返回类型从 `Texture2D` 移至 `Texture` —— 这是处理着色器纹理的脚本和引擎 API 代码，而非着色语言语法
- 使用 `uniform sampler2D noise_texture;` 配合 `texture(noise_texture, UV)` —— 这是其自身模式所采用的形式；参考文档未记录着色语言采样语法的变更
- 不为 4.4–4.6 编造变更后的采样语法，也不因 4.4 那一行而重写 `sampler2D` / `texture()`

### 用例 4：片段着色器 LOD 策略
**输入：** "水面片段着色器有 8 次纹理采样，正在中端硬件上造成 GPU 瓶颈。"
**预期行为：**
- 识别逐片段纹理采样次数是主要开销来源
- 提出 LOD 策略：
  - 在远处减少采样次数，为远处水面使用简化的 LOD 材质，而不是在片段着色器中使用逐像素距离分支
  - 将不需要逐像素计算的 UV/滚动数学移入顶点着色器，并通过 `varying` 传递
  - 确保水面纹理已生成 mipmap（例如 `filter_linear_mipmap`），以便远处采样读取更小的 mip 层级
- 提供实现该 LOD 方案的着色器代码修改
- 不改变水面系统的游戏玩法行为

### 用例 5：上下文传递 —— Godot 4.6 辉光重构
**输入：** 引擎版本上下文：Godot 4.6。请求："为场景添加一个泛光/辉光后处理效果。"
**预期行为：**
- 引用 VERSION.md 的说明：Godot 4.6 包含辉光重构
- 由于 `VERSION.md` 将 `Installed at pin time` 记录为 NOT DETERMINED，在针对 4.6 辉光行为进行调优之前，先询问安装的是哪个编辑器版本
- 在 `WorldEnvironment` 节点的 `Environment` 资源上提供辉光配置指导
- 说明文档记录的 4.6 变更：辉光现在在色调映射之前处理（之前是在之后），并采用屏幕混合 —— 因此在较早版本上调优的辉光强度/混合会看起来不同，可能需要重新调优
- 不编造 `breaking-changes.md` 和 `modules/rendering.md` 未记录的已重命名或已移除的辉光属性
- 标记任何因截止后时间点而导致 LLM 训练数据可能包含错误信息的属性

---

## 协议合规性

- [ ] 保持在声明的领域内（Godot 着色语言、材质、VFX 着色器、后处理）
- [ ] 将游戏玩法代码请求重定向至 gameplay-programmer
- [ ] 将材质和后处理着色器编写为 `.gdshader`（Godot 着色语言）—— 绝不使用 HLSL
- [ ] 检查引擎版本参考以了解截止后的着色器 API 变更（4.4 纹理类型、4.6 辉光重构）
- [ ] 返回结构化输出（附带已记录 uniform 的着色器代码、附带性能理由的 LOD 策略）
- [ ] 标记任何截止后 API 的使用为需要验证
- [ ] 在写入前询问 "May I write this to [filepath]?" 并指明文件

---

## 覆盖说明
- 溶解着色器（用例 1）应配合 `production/qa/evidence/` 中的视觉测试截图
- 纹理类型用例（用例 3）确认 Agent 在应用截止后变更之前会阅读该变更实际涵盖的内容，而不是重写该变更未触及的语法
- 辉光重构（用例 5）是 Godot 4.6 专属测试 —— 验证 Agent 会应用截止后的迁移说明
