# 设计目录

在本目录中编写或编辑文件时，请遵循以下标准。

## GDD 文件（`design/gdd/`）

8 个 GDD 章节，按顺序排列：
1. 概述（Overview）——一段话的摘要
2. 玩家幻想（Player Fantasy）——预期的感受与体验
3. 详细规则（Detailed Rules）——无歧义的机制
4. 公式（Formulas）——所有数学内容均以变量定义
5. 边界情况（Edge Cases）——已处理的异常情况
6. 依赖关系（Dependencies）——列出的其他系统
7. 调优旋钮（Tuning Knobs）——已识别的可配置值
8. 验收标准（Acceptance Criteria）——可测试的成功条件

**其中有多少章节是必需的，取决于 `modes.workflow`**——在 `full` 模式下全部 8 个都是必需的；在 `standard` 模式下为 5 个（概述、详细规则、边界情况、依赖关系、验收标准，当系统涉及数学时再加上公式）；在 `minimal` 模式下则一个都不需要，此时 `design/game-brief.md` 才是设计记录，而非 GDD。在将某个章节标记为缺失之前，请先确定当前层级——参见 `.claude/docs/workflow-modes.md`。

> **另外三处已经写明了层级规则**——
> `.claude/docs/coding-standards.md`、`.claude/rules/design-docs.md` 和
> `.claude/hooks/validate-commit.sh`。本文件是在 `design/` 中工作的会话最先读取的副本，
> 因此它必须与它们保持一致：在 `minimal` 模式下要求全部 8 个章节，会让一个 jam 项目
> 收到关于六个它自己的配置明确表示不需要的章节的警告，从而训练用户忽略该警告。

**章节名称别名：** GDD 模板和 `/design-system` 将第 3 节写作 `## Detailed Design`；而标准中称其为**详细规则（Detailed Rules）**。这是同一个必需章节——两种标题均可接受，切勿将其中一种改写为另一种。

**文件命名：** `[system-slug].md`（例如 `movement-system.md`、`combat-system.md`）

**系统索引：** `design/gdd/systems-index.md`——在添加新的 GDD 时更新。

**设计顺序：** 基础（Foundation）→ 核心（Core）→ 功能（Feature）→ 表现（Presentation）→ 打磨（Polish）

**验证：** 编写任何 GDD 后运行 `/design-review [path]`。
完成一组相关 GDD 后运行 `/review-all-gdds`。

## 快速规格（`design/quick-specs/`）

用于调优变更、次要机制或平衡性调整的轻量级规格。
使用 `/quick-design` 编写。

## UX 规格（`design/ux/`）

- 逐屏幕规格：`design/ux/[screen-name].md`
- HUD 设计：`design/ux/hud.md`
- 交互模式库：`design/ux/interaction-patterns.md`
- 无障碍要求：`design/accessibility-requirements.md`

使用 `/ux-design` 编写。在移交给 `/team-ui` 之前，使用 `/ux-review` 进行验证。

> **无障碍要求有意放在 `design/ux/` 之外。** 它们是项目级标准，供逐屏幕规格参考，
> 而不是针对某个屏幕的规格。`.claude/docs/workflow-catalog.yaml`、预制作、制作和打磨
> 关卡，以及 `/architecture-review` 都会在该确切路径下检查 `design/accessibility-requirements.md`。
> 不要把它“整理”到 `design/ux/` 下——上述每一项检查都会因此无法匹配，而技术设置 → 预制作
> 关卡将变得无法通过。`/ux-design` 在其 `accessibility` 模式下也陈述了同样的规则。
