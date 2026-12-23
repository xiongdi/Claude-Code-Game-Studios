---
paths:
  - "design/gdd/**"
---

# 设计文档规则

- GDD 的 8 个章节是：概述（Overview）、玩家幻想（Player Fantasy）、详细规则（Detailed Rules）、公式（Formulas）、边界情况（Edge Cases）、依赖关系（Dependencies）、调参旋钮（Tuning Knobs）、验收标准（Acceptance Criteria）
- **需要多少个章节取决于 `modes.workflow`** —— 在 `full` 模式下需要全部 8 个；在 `standard` 模式下需要 5 个（当系统**定义了数值规则**时还需加上公式：速率、曲线、阈值、成本、伤害、掉落权重——任何平衡性调整会调节的内容）；在 `minimal` 模式下不需要（该模式下的设计记录是 `design/game-brief.md`）。在将某个章节标记为缺失之前，先确定层级；参见 `.claude/docs/workflow-modes.md`
- **公式的判定标准是系统定义了什么，而不是它被称作什么。** 系统在 `systems-index.md` 中的 `Category` 只是一个提示——`Gameplay`、`Economy` 和 `Progression` 几乎总是符合条件——但绝不是判定标准。不要用类别标记来限定公式：`/map-systems` 写入的类别（`Core · Gameplay · Progression · Economy · Persistence · UI · Audio · Narrative · Meta`）不包含 `combat` 或 `AI`，而它们是 `Gameplay` *内部*的示例系统。每一处陈述此规则的地方都必须陈述相同的判定标准。
- **章节名称别名**：GDD 模板和 `/design-system` 将该章节写作 `## Detailed Design`；设计标准则称之为**详细规则（Detailed Rules）**。它们是同一个必需章节——接受任一标题，绝不要将其中一个改写为另一个。
- 公式必须包含变量定义、预期值范围和示例计算
- 边界情况必须明确说明会发生什么，而不仅仅是“优雅地处理”
- 依赖关系必须是双向的——如果系统 A 依赖 B，那么 B 的文档必须提及 A
- 调参旋钮必须指定安全范围以及它们影响哪些玩法方面
- 验收标准必须是可测试的——QA 测试人员必须能够验证通过/失败
- 不允许含糊其辞：“系统应该感觉良好”不是有效的规格说明
- 平衡数值必须链接到其来源公式或理由
- 设计文档必须增量编写：先创建骨架，然后逐个章节填充，
  每个章节之间需获得用户批准。每批准一个章节就立即写入文件，
  以持久化决策并管理上下文
