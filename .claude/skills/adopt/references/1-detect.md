# /adopt — 阶段 1：检测项目状态

> 属于 `/adopt` 的一部分。`SKILL.md` 指明了何时读取本文件；它所解析的设置以及其后续标题下的规则在此仍然适用。

## 阶段 1：检测项目状态

在读取之前输出一行：`"Scanning project artifacts..."` —— 这确认了该技能在静默读取阶段正在运行。

然后静默读取，之后再呈现其他任何内容。

### 存在性检查
- `project.yaml` 中的 `project.stage`（回退为 `production/stage.txt`）—— 如果其中任一存在，则使用该值（权威阶段）
- `design/gdd/game-concept.md`（或在最小层级下为 `design/game-brief.md`）—— 概念文档是否存在？
- `design/gdd/systems-index.md` —— 系统索引是否存在？
- 统计 GDD 文件数量：`design/gdd/*.md`（不包括 game-concept.md 和 systems-index.md）
- 统计 ADR 文件数量：`docs/architecture/adr-*.md`
- 统计故事文件数量：`production/epics/**/*.md`（不包括 EPIC.md）
- `project.yaml`（`engine.name`）/ `.claude/docs/technical-preferences.md` —— 引擎是否已配置？
- `docs/engine-reference/` —— 引擎参考文档是否存在？
- Glob `docs/adoption-plan-*.md` —— 如果存在任何先前的计划，记下最近一份计划的文件名

### 推断阶段（如果没有 project.stage / stage.txt）
使用与 `/project-stage-detect` 相同的启发式规则：
- 代码根目录中有 10+ 个源文件 → Production
- `production/epics/` 中有故事 → Pre-Production
- 存在 ADR → Technical Setup
- 存在 systems-index.md → Systems Design
- 存在 game-concept.md（或 `design/game-brief.md`）→ Concept
- 什么都没有 → Fresh（不是棕地项目 —— 建议使用 `/start`）

如果项目看起来是全新的（完全没有产物），使用 `AskUserQuestion`：
- "这看起来是一个全新的项目 —— 未找到任何现有产物。`/adopt` 适用于有待迁移工作的项目。你想怎么做？"
  - "运行 `/start` —— 开始引导式首次入门"
  - "我的产物在非标准位置 —— 帮我找到它们"
  - "取消"

`/start` 和取消会结束此技能：说明是哪一种，然后停止。

**如果他们选择"帮我找到它们"**，在询问其他任何内容之前先进行搜索：

1. 搜索他们指定的文件夹（如果他们指定了）；否则搜索整个项目，跳过 `.claude/`、`.git/`、`docs/engine-reference/`、`studio-tests/`、`node_modules/` 以及引擎的构建和缓存文件夹。
2. 在那里 Glob `**/*.md`，然后对匹配结果 Grep 每种产物所带的标题：GDD 有 `## Overview` 以及 `## Detailed Rules` 或 `## Detailed Design`；ADR 有 `## Status` 以及 `## Decision`；故事有 `## Acceptance Criteria` 以及一行 `Status`；概念文档有 `## Elevator Pitch` 或 `## Game Pillars`；简报有 `## Core loop` 以及 `## Features`（1.3.0 之前的简报中为 `## MVP`）。
3. 展示找到的内容，按类型分组，并附上每个技能读取它的位置：GDD → `design/gdd/[name].md`；ADR → `docs/architecture/adr-NNNN-[name].md`；故事 → `production/epics/[epic]/story-NNN-[name].md`；概念 → `design/gdd/game-concept.md`；简报 → `design/game-brief.md`。如果没有任何匹配，请说明这一点，列出搜索过的文件夹和标题，并提供 `/start`。
4. 在移动任何内容之前先询问 —— 移动会把文件从其旧路径移走，因此这是一个 `file_deletions` 决策："我可以把这些 [N] 个文件移动到标准文件夹吗？" —— `[A] 全部移动` / `[B] 让我挑选` / `[C] 不要移动 —— 我自己来`。在 git 仓库中使用 `git mv` 移动（文件的历史记录会随之保留），否则使用普通的 `mv`。绝不覆盖目标位置已存在的文件：指出冲突并跳过该文件。文件只被移动，绝不编辑。
5. 移动之后，从头重新运行阶段 1，以便审计在其他所有技能将读取的位置读取这些文件。选择 [C] 时，将移动操作以列表形式打印出来并停止。

报告："检测到的阶段：[phase]。找到：[N] 个 GDD、[M] 个 ADR、[P] 个故事。"

---
