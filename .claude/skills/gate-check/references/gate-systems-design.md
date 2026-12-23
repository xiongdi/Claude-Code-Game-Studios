> 关卡定义，仅由 `/gate-check` 针对目标阶段加载。
> 切勿加载其他五个关卡——每次调用仅适用一个关卡。


# 关卡：概念 → 系统设计


**必需产物：**
- [ ] `design/gdd/game-concept.md` 存在且有内容
- [ ] 已定义游戏支柱（在概念文档或 `design/gdd/game-pillars.md` 中）
- [ ] `design/gdd/game-concept.md` 中存在视觉识别锚点章节（来自头脑风暴阶段 4 的美术总监输出）

**推荐（非阻塞）：**
- [ ] `prototypes/` 中存在概念原型，其 REPORT.md 显示 PROCEED 结论
      （`/prototype [core-mechanic]`）——跳过此项意味着 GDD 可能是为一个尚未
      实际游玩过的想法而编写。如果概念已通过其他方式得到验证，则可接受。

**质量检查：**
- [ ] 游戏概念已经过评审（`/design-review` 结论不是 MAJOR REVISION NEEDED）
- [ ] 核心循环已描述并被理解
- [ ] 已确定目标受众
- [ ] 视觉识别锚点包含一条单行视觉规则和至少 2 条支撑性视觉原则

## 工作流层级缩减

上述检查清单是 **`full` 基线**。在较低层级时，应用已解析层级的
缩减规则；未提及的项目保持上述状态。
缩减只会*放宽*要求——`workflow_overrides` 是唯一会
增加要求的东西。

- **`full`** —— game-concept.md + 支柱 + 视觉识别锚点均为必需
- **`standard`** —— 支柱 + 视觉识别锚点 → 推荐；`game-concept.md` 仍为必需
- **`minimal`** —— 关卡目标是 **`design/game-brief.md`**（而非 `game-concept.md`）；GDD / 支柱 / 视觉识别锚点检查**取消**（有内容的简报 = PASS）。在此层级，`/brainstorm` 会写入 `design/game-brief.md`（选项 A）；`game-concept.md` 仍是 `standard`/`full` 的概念文档。
