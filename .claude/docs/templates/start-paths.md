# 你的路径

这是你在 rigor `[value]` 下的路径。每个技能在任何 rigor 下仍然可以运行；rigor 改变的是
要求什么，而不是允许什么。

**`minimal`：4 步到可运行代码**
1. `/setup-engine`：选择并配置引擎（默认 web，除非你指定其他引擎）
2. `/brainstorm`：编写一页纸的 `design/game-brief.md`
3. `/create-stories`：把 brief 的 Features 列表转化为 stories（不需要 epics 或 sprint plan）
4. `/dev-story`：第一行游戏代码

在未设置引擎时，`/prototype` 会把 brief 构建成可玩的浏览器游戏：把它直接列在
`/brainstorm` 之后，作为推荐的下一步，并把 `/setup-engine` 放在它之后。

**`standard`**（studio 模式）
- 概念：`/setup-engine` → `/brainstorm` → `/prototype` → `/art-bible` → `/map-systems` →
  `/gate-check`。在未设置引擎时，`/setup-engine` 移到 `/prototype` 之后：先可玩，最后引擎
- 系统设计：`/design-system`（每个系统一次）→ `/review-all-gdds` → `/gate-check`
- 架构：`/create-architecture` → `/architecture-decision`（每个决策一次）→
  `/architecture-review` → `/create-control-manifest` → `/ux-design`（无障碍与
  交互模式）→ `/test-setup` → `/gate-check`
- 预制作：`/ux-design`（HUD 与关键界面）→ `/create-epics` → `/create-stories` →
  `/sprint-plan` → `/gate-check`
- 制作：`/dev-story`

每个 `/gate-check` 都会让项目推进一个阶段，且仅在通过时推进。

**`full`**（studio 模式）：包含 `standard` 中的全部内容，外加预制作阶段的 `/vertical-slice` 和 `/playtest-report`，
以及每个 GDD 之后的 `/design-review`。

**已有工作的路径 D**（阶段为 `Systems Design` 或更晚，或磁盘上已有代码）则改用以下内容。
只打印适用的步骤，并且对于 brief 只打印适用的那一个来源。当 Phase 3
从其设计文档中指定了 `/prototype` 时，把它列在最前面，位于编号步骤之前；如果
引擎不是 `web`，在第 1 步之后添加 `/prototype --path html` 作为快速选项。在
`minimal` 下：
1. `/project-stage-detect`：项目处于哪个阶段以及缺少什么
2. `/adopt`：现有文件是否采用技能可读取的格式
3. `/setup-engine`：仅在未设置引擎时；当 `engine` 指定了引擎时省略
4. brief，仅在 `concept` 缺失时：当代码根目录包含 10 个或更多源文件时使用
   `/reverse-document design [code_root]`（它会从游戏写出 brief），然后完全不要提及
   `/brainstorm`；仅当源文件少于 10 个时使用 `/brainstorm`

在 `standard` 和 `full` 下，执行步骤 1 到 3，然后执行 `/design-system retrofit [path]`、
`/architecture-decision retrofit [path]`、`/architecture-review` 和 `/gate-check`。

`minimal` 是文档化的下限，而不是较低级的模式。它的取舍是：没有 GDD，因此设计
问题会在代码中暴露出来。
