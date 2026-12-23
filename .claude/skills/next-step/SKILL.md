---
name: next-step
description: "Names the one next step: make a game, change it after play, grow it, or the next studio-mode step. Use when asked what to do next, or stuck."
argument-hint: "[optional: what you just finished, e.g. 'finished design-review' or 'stuck on ADRs']"
user-invocable: true
allowed-tools: Read, Glob, Grep, Bash(bash "*/.claude/skills/next-step/../../hooks/yaml-helper.sh" resolve_config *), Bash(bash "*/.claude/skills/next-step/../../scripts/story-status.sh"), Bash(bash .claude/scripts/story-status.sh*), Bash(bash .claude/scripts/artifact-check.sh *), Bash(bash ".claude/scripts/artifact-check.sh" *), Bash(bash ./.claude/scripts/artifact-check.sh *), Bash(git log *)
model: haiku
---

# 下一步 — 我接下来该做什么？

此技能是只读的——它报告发现，但不写入任何文件。

此技能会判断项目当前所处的位置，并告诉你接下来唯一要做的一件事。主路径优先：制作游戏（`/prototype`）、试玩后修改它，然后把它扩展成一个持续构建的项目。下面这些阶段，连同它们的设计文档、agent、`team-*` 流水线和阶段门禁，属于 **studio 模式**，即 `workflow` 为 `standard` 或 `full` 时的路径。它是**轻量级**的——不是完整审计。如需完整的差距分析，请使用 `/project-stage-detect`。

## 实时项目状态

!`bash "${CLAUDE_SKILL_DIR}/../../hooks/yaml-helper.sh" resolve_config --keys project.stage,workflow`

这些值在此技能运行前已解析完成。请直接使用它们：

- 配置块中的 **`project.stage`** 是第 2 步的权威阶段——它已经应用了 `project.yaml` → `production/stage.txt` 的回退逻辑，并保留包含空格的值（`Systems Design`）。
- 配置块中的 **`workflow`** 是第 2 步和第 5 步使用的层级——不要重新读取它。
- 如果没有渲染出配置块，说明 shell 预处理被禁用；请回退到 `.claude/docs/config-resolution.md` 中的默认值。

---

## 第 1 步：读取目录

读取 `.claude/docs/workflow-catalog.yaml`。这是所有阶段的权威列表，包含各阶段的步骤（按顺序）、每个步骤是必需还是可选，以及表示完成的产物 glob。

---

## 第 1b 步：查找不在目录中的技能

读取目录后，列出 `.claude/skills/*/SKILL.md` 以获取已安装技能的完整列表。对每个文件，从其 frontmatter 中提取 `name:` 字段。

与目录中的 `command:` 值进行比对。任何名称未作为目录命令出现的技能都是**未编目技能**——仍然可用，但不属于阶段门禁工作流的一部分。

收集这些技能用于第 7 步的输出——以页脚块的形式展示：

```
### Also installed (not in workflow)
- `/skill-name` — [description from SKILL.md frontmatter]
- `/skill-name` — [description]
```

仅当至少存在一个未编目技能时才显示此块。根据项目阶段限制为最相关的 10 个（production 阶段的 QA 技能、production/polish 阶段的 team 技能等）。

---

## 第 2 步：确定当前阶段

**首先，取用上方配置块中的 `workflow`。** 如果它是 `minimal`，项目处于最小路径而非阶段阶梯：跳过本步的其余部分，读取会话上下文（**第 3 步**），然后前往 **第 4m 步**。在该层级下，不要映射 `project.stage`——最小路径上没有任何东西会运行 `/gate-check`，因此无论项目进展多远，阶段都显示为 Concept，而走 Concept 阶段会把一个已经有 story 的项目送回概念文档、美术圣经和系统地图。

否则，按以下顺序检查：

1. **取用上方配置块中的 `project.stage`**——它已经解析完成。将其值映射到目录中的阶段键：
   - "Concept" → `concept`
   - "Systems Design" → `systems-design`
   - "Technical Setup" → `technical-setup`
   - "Pre-Production" → `pre-production`
   - "Production" → `production`
   - "Polish" → `polish`
   - "Release" → `release`

2. **如果两者都未设置**，则根据产物推断阶段（最先进的匹配胜出）：
   - 代码根目录有 10 个以上源文件 → `production`
   - `production/epics/**/story-*.md` 存在 → `pre-production`
   - `docs/architecture/adr-*.md` 存在 → `technical-setup`
   - `design/gdd/systems-index.md` 存在 → `systems-design`
   - `design/gdd/game-concept.md`（或 `design/game-brief.md`）存在 → `concept`
   - 什么都没有 → `concept`（全新项目）

3. **`workflow`** 已在本步开头取用（依据 `.claude/docs/workflow-modes.md`）。它控制可选文档是否作为下一步呈现（第 5 步）。

---

## 第 3 步：读取会话上下文

如果 `production/session-state/active.md` 存在，则读取它——但只读取其中的 STATUS 和 CHECKPOINT 块（schema：`.claude/docs/templates/session-state.md`）；它们下面的叙述可能很长。找到标记（在 `production/session-state/active.md` 中搜索 `<!-- /?(STATUS|CHECKPOINT) -->`，带行号），并从第一个读到最后一个。没有标记的文件早于该 schema：改为读取其最后一个 `## Session Extract` 块。提取：
- 最近处理的内容
- 任何进行中的任务或未解决的问题
- STATUS 块中的当前 epic/feature/task（如果存在）

这能告诉你用户刚完成了什么或卡在哪里——用它来个性化输出。它在每个层级都会运行：在 `minimal` 下，它是第 4m 步所依赖的检查点的唯一读取来源（检查点写着 "Next step: /story-done" 意味着工作已写完）。从这里开始，`minimal` 前往 **第 4m 步**，而不是第 4 步。

---

## 第 4 步：检查当前阶段的步骤完成情况

对当前阶段中的每个步骤（来自目录）：

### 基于产物的检查

**以确定性的方式解析这些——一次调用，而不是每个步骤一个 glob：**

```
bash .claude/scripts/artifact-check.sh --phase [current-phase]
```

在此处及下文都完全按原样运行：从项目根目录，使用相对路径——不要用绝对路径，不要 `cd`，不要 `2>&1`。此技能的权限授予匹配该形式；任何其他形式都会要求用户批准。

它会针对工作树评估目录中的每个 `glob`、`pattern`、`min_count` 和 `any_of`，并为每个步骤报告一行。映射其状态：

| 状态 | 报告为 |
|---|---|
| `PRESENT` | **已完成** |
| `ABSENT` | **未完成** |
| `SHORT` | **未完成**——说明差多少（已给出 `count=`/`min=`） |
| `PATTERN_MISS` | **未完成**——文件存在但缺少其标记；要说明这一点，因为说"缺失"会让用户去重建一个他们已经拥有的文件 |
| `NO_CHECK` | 如果该步骤带有 `note=`，则为 **MANUAL**，否则为 **UNKNOWN**——完成情况不可追踪（例如可重复的实现工作） |

不要通过自己搜索文件来重新推导其中任何一项。尤其是 `any_of`，它是一个**备选项**列表——匹配一个就足够——手动评估它可能会错误地得出"未完成"：`engine-setup` 由 `project.yaml` 中的 `engine.name` **或** `.claude/docs/technical-preferences.md` 中的旧式 `Engine:` 行满足，脚本会报告哪个备选项匹配（`alt=`/`match=`）。

**`NO_CHECK` 绝不意味着已完成。** 脚本会在各行之前打印一个 `NO_CHECK:` 总数；如果某个阶段大部分都是 NO_CHECK，请明确说明这一点，而不是暗示该阶段接近完成。

### 特殊情况：Production 阶段——读取 `sprint-status.yaml`

当当前阶段是 `production` 时，在进行任何基于 glob 的 story 检查之前，先检查 `production/sprint-status.yaml`。如果它存在，直接读取它：

- `status: in-progress` 的 story → 呈现为"当前活跃"
- `status: ready-for-dev` 的 story → 呈现为"接下来"
- `status: done` 的 story → 计为已完成
- `status: blocked` 的 story → 连同 `blocker` 字段一起呈现为阻塞项

这能提供精确的逐 story 状态，无需扫描 markdown。跳过 `implement` 和 `story-done` 步骤的 glob 产物检查——YAML 是权威来源。

### 特殊情况：`repeatable: true`（非 production）

对于 production 之外的可重复步骤（例如 "System GDDs"），产物检查告诉你的是*是否*做过任何工作，而不是是否已完成。请以不同方式标注——显示检测到的内容，然后注明它可能仍在进行中。

---

## 第 4m 步：最小路径（仅 `workflow: minimal`）

在 `minimal` 下，路线是目录的 `paths.minimal`，而不是阶段：引擎 → `design/game-brief.md` → stories → `/dev-story` ↔ `/story-done`。用一次调用解析它：

```
bash .claude/scripts/artifact-check.sh --path minimal
```

完全按第 4 步的方式映射状态。`implement` 和 `story-done` 按设计就是 `NO_CHECK`——下面的 story 状态行就是它们的检查。下一步是以下第一个适用的情况：

1. `engine-setup` 不是 PRESENT → 先走主路径。查找 `prototypes/*/index.html`：
   - 有匹配 → 游戏已制作。尚未试玩 → `→ Next up` 是试玩它，并用平实的语言提出修改（"把跳跃调高一点"）。一旦试玩过（其文件夹有 `feel-log.md` 或 `REPORT.md`，或其 brief 有 `After play:` 行或 `## Keep` 下的行）→ `→ Next up` 是扩展它：`/prototype` 并说扩展它（先给它的结论，然后一个问题：继续迭代，还是扩展成真正的 Web 项目），并在 "Coming up after that" 下放 `/setup-engine` 作为改用引擎的选项
   - 当用户要求修改已制作的游戏，或说喜欢或讨厌它时，无论此列表还找到什么，`→ Next up` 都是带他们原话的 `/prototype`：它会做一次修改，附带接受或撤销的问题和一个检查点，把"喜欢"记为 Keep 行，对"讨厌"则提供修复（推荐）、转向或终止。绝不要用你自己的修改或放弃来回答它
   - 无匹配，且代码根目录的源文件少于 10 个 → 还没有游戏：`→ Next up` 是 `/prototype`（制作一个可玩的游戏），并在 "Coming up after that" 下放 `/setup-engine` 作为改用引擎的起点。如果 `design/gdd/` 中有设计文档，则按第 5 步的 **A design with nothing to play**（其第一种情况）从它们的概念文档构建
   - 无匹配，且有 10 个或更多源文件 → 和之前一样，`/setup-engine`
2. `game-brief` 不是 PRESENT → 当代码根目录已经包含游戏（10 个或更多源文件，即第 2 步用于 `production` 的测试）时，使用 `/reverse-document design [code root]`：在 `minimal` 下它会根据已构建的内容写出 `design/game-brief.md`。否则，如果 `prototypes/` 下还没有任何东西，先走主路径：`→ Next up` 是 `/prototype`（用一行说出游戏；在 Web 上它可玩，并写出 brief，在引擎上则是一次快速的临时构建），并在 "Coming up after that" 下放 `/brainstorm` 给还没有想法的人。如果已制作原型，则用 `/brainstorm`（在 `minimal` 下它会写出一页 brief），但在已构建的游戏上这会开始一个新想法。
3. `create-stories` 不是 PRESENT：
   - **已扩展的游戏**（存在 `production/qa/evidence/grow-*/replay.args` 文件）→ `→ Next up` 是一次一个功能：用你自己的话把下一个功能说给 `/prototype`（brief 的第一个 `[ ]` Features 行就是建议，如果有的话）；它会在一次会话中完成构建、检查和提交。`/cut` 放在 "Coming up after that" 下。只有当用户要求时才使用 stories、epics 和门禁（此时用 `/create-stories`，如下）
   - 否则用不带参数的 `/create-stories`（在 `minimal` 下它会直接从 brief 的 Features 列表构建 stories）。当 brief 没有 `[ ]` Features 项，且其 `## Your systems` 列表中没有 `thin stand-in` 或 `later` 系统时，`→ Next up` 是：brief 中的每个功能都已构建，所以用你自己的话说明接下来要添加什么，`/create-stories` 会在你同意的情况下把它加到 brief 的 Features 中并生成其 stories。`/cut` 放在 "Coming up after that" 下
4. Stories 存在 → 下面的列表已由 `.claude/scripts/story-status.sh` 在你读取此技能之前打印：每个未完成的 story 一行，**已按路线顺序排列**——先是 `IN_REVIEW`，然后是 `IN_PROGRESS`，再是 `TODO`（`Ready` 或 `Not Started` 的 story）按构建顺序——然后是 `BLOCKED`、`OTHER`、`NO_STATUS` 以及 `COMPLETE` 计数：

!`bash "${CLAUDE_SKILL_DIR}/../../scripts/story-status.sh"`

   **Next up 是第一条 `IN_REVIEW`、`IN_PROGRESS` 或 `TODO` 行上的 story。** 列表已经是最新的；不要再次运行脚本，也不要重新读取或重新排序 story 文件：`In Review` 的 story 会先于 `In Progress` 的 story 被关闭——它的工作已写完，`/story-done` 很快。
   - `IN_REVIEW` → 其工作已写完，等待关闭：`/story-done [path]`
   - `IN_PROGRESS` → 它**没有**完成——无论代码或提交暗示什么，只有 `/story-done` 才能让 story 变为 Complete。只有当用户、`active.md` 或 git log 表明其实现已写完时，才推荐 `/story-done [path]`；否则用 `/dev-story [path]` 继续
   - `TODO` → `/dev-story [path]`
   - **深化某个系统的 story**（一个 `TODO` story，或一个尚未写入任何内容的 `IN_PROGRESS` story，其头部写着 `> **Build step**: deepen — <system>`）：查找该系统的设计文档 `design/gdd/<system>.md`（名称小写，去掉开头的 a、an 或 the，空格改为连字符：`shop.md` 对应 "a shop"）。那里没有 → Next up 先是 `/design-system <system>`，并用一行平实的话说明原因："Story NNN 完整构建 <system>，但目前还没有它的设计。`/design-system <system>` 会为这一个系统写一份设计，这样 story 就基于你的选择构建，而不是 AI 的猜测。" 该 story 放在 Coming up after that 下的第一位。文档存在 → 像任何 story 一样用 `/dev-story [path]`，不加设计行
   - `BLOCKED` 的 story → 指出它及其阻塞项；它永远不会是 Next up
   - **没有 `IN_REVIEW`、`IN_PROGRESS` 或 `TODO` 行，但仍有 `BLOCKED`、`OTHER` 或 `NO_STATUS` 行** → 接下来无法构建任何东西，且构建顺序**没有**完成。按所写状态指出这些 story 中的每一个，以及被阻塞 story 的阻塞项（从该 story 的文件中读取）。Next up 是清除其中第一个：解决其阻塞项，或给 `OTHER` 或 `NO_STATUS` 的 story 加上路线可读取的 `Status:` 行（一旦可以构建就写 `Ready`）
   - **每个 story 都是 `Complete`（或 `Done`）** → brief 的构建顺序已完成。说明这一点，并提供三种继续方式：试玩构建；下一个功能：在已扩展的游戏上，`/prototype` 会构建它，一次一个功能；否则用你自己的话说明接下来要添加什么，`/create-stories` 会在你同意的情况下把它加到 brief 的 Features 中并生成其 stories；或者，如果游戏已经超出一页 brief 的规模，用 `/project-settings` 提高 `modes.rigor`。

   **超出轻量路径规模的游戏。** 有 stories 时，读取 brief 的 Features 列表（统计其 `[x]` 和 `[ ]` 项，不统计被划掉的 `[-]`）及其 Skeleton 行（如果有）。当 `COMPLETE` 行上的 `M` 为 9 或更多、Features 列表有 9 个或更多项，或 Skeleton 行列出四个或更多系统时，游戏已超出轻量路径。九是 `.claude/docs/settings-guidance.md` § 4 的"约 9 个系统"；四个系统是 brief 自己对系统性游戏的标记。然后在第 7 步的 `minimal` 形态中添加 **Studio mode** 行，并指出通过的是哪个计数。这是一个建议：Next up 仍然是该 story，没有任何东西等待它。只显示一次：仅在 `COMPLETE` 行显示 `0 of M` 时（还没有构建任何 story，此时切换成本最低），且绝不在一次对话中显示两次。一旦显示过，就省略第 9 步的 rigor 行。

**在 `minimal` 下，绝不要把以下任何一项呈现为必需或阻塞项：** 游戏概念文档、美术圣经、系统地图、GDD、`/create-epics`、sprint 计划、`/gate-check` 或 sprint 收尾（`/smoke-check`、`/team-qa`、`/retrospective`）。brief 取代设计文档，其构建顺序取代 sprint 计划（`.claude/docs/workflow-modes.md`——`minimal` 底线）。如果用户要求，它们每一个仍然可以运行；只有当用户的参数问到时才提及。唯一的例外是上面深化 story 的设计文档：仅一个系统的，且仅在该 story 之前提及。

然后跳过第 5 步和第 8 步，并用第 7 步的 `minimal` 形态呈现。

---

## 第 5 步：确定位置并识别下一步

根据完成数据，确定：

1. **最后确认完成的步骤**——最远的已完成必需步骤
2. **当前阻塞项**——第一个未完成的*必需*步骤（这是用户接下来必须做的）
3. **可选机会**——可以在阻塞项之前或同时完成的未完成*可选*步骤。**按工作流层级呈现这些**：在 `full` 下，全部列出；在 `standard` 下，仅当某个可选文档是当前系统/阶段所需时才列出（不要把真正可选的文档标记为缺口）。在 `minimal` 下此步不运行——第 4m 步取代它
4. **即将到来的必需步骤**——当前阻塞项之后的必需步骤（显示为"coming up"，以便用户提前规划）

如果用户提供了参数（例如 "just finished design-review"），用它来推进越过他们所指的步骤，即使产物检查结果不明确。

**有设计但无可玩内容。** 当 `design/gdd/` 中有 `.md` 文件且 Glob 找不到 `prototypes/*/index.html` 时，检查 `project.yaml` 中的 `engine.name`：

- 未设置引擎，或为 `web`：`→ Next up` 是先做一个可玩版本，`/prototype` 从他们的概念文档构建（`/prototype design/gdd/game-concept.md`；如果没有概念文档，则用描述整个游戏的 GDD）。用一行说明："你的设计文档仍是事实来源；`/prototype` 写出的 brief 只是构建用的摘要。" 上面找到的阻塞项放在 "Coming up after that" 下的第一位，之后是 `/project-stage-detect` 和 `/adopt`。
- 引擎不是 `web`：阻塞项保持为 `→ Next up`。在 "Also available" 下添加 `/prototype --path html` 是快速选项：核心游戏的浏览器草图，引擎构建开始时即丢弃。

---

## 第 6 步：检查进行中的工作

如果 `active.md` 显示有活跃的任务或 epic：
- 在顶部醒目地呈现："看起来你正在处理 [X]"
- 建议继续它，或确认它是否已完成

---

## 第 7 步：呈现输出

保持**简短直接**。这是快速定位，不是报告。

```
## Where You Are: [Phase Label]
Studio mode (`workflow: [value]`): the design documents, agents and `team-*` pipelines. It fits a team, a long project, or someone who wants the paperwork.

**In progress:** [from active.md, if any]

### ✓ Done
- [completed step name]
- [completed step name]

### → Next up (REQUIRED)
**[Step name]** — [description]
Command: `[/command]`

### ~ Also available (OPTIONAL)
- **[Step name]** — [description] → `/command`
- **[Step name]** — [description] → `/command`

### Coming up after that
- [Next required step name] (`/command`)
- [Next required step name] (`/command`)

---
Approaching the **[next stage]** stage gate → run `/gate-check` when ready.
```

标题下的 studio-mode 行标注路径，不改变任何步骤。

**在 `minimal` 下**改用此形态——没有阶段标签，没有门禁行。`N` 只统计状态行写着 `Complete` 或 `Done` 的 story，且只有这些放在 ✓ Done 下。`N` 和 `M` 是 `COMPLETE` 行上的两个数字；它不列出已完成的 story 名称，所以 ✓ Done 给出它们的数量，而不是标题：

```
## Where You Are: Minimal path — [N] of [M] stories complete

**In progress:** [from active.md, if any]

### ✓ Done
- Engine: [engine] · Game brief · [N] stories

### → Next up
**[Story NNN: title]** — [what it delivers]
Command: `/story-done [story-path]` for an In Review story, or an In Progress one whose work is written; otherwise `/dev-story [story-path]`, or `/design-system <system>` first for a deepen story whose system has no design doc (Step 4m), with its one line of why

### Coming up after that
- [the next Ready stories in build order, at most 3]

### ~ Studio mode (only when Step 4m's size check passed)
[M stories / N features / N systems]: past the size one brief fits. Studio mode adds a design doc per system and architecture decisions; `/project-settings` switches it on. Optional: the stories build as they are either way.
```

已扩展但没有 stories 的游戏：标题读作 `Minimal path — grown game, [N] of [M] Features built`（brief 的 `[x]` 和 `[ ]` 行），✓ Done 指出扩展，Next up 是下一个功能，命令为 `/prototype`。

**格式规则：**
- `✓` 表示确认完成
- `→` 表示当前必需的下一步（只有一个——第一个阻塞项）
- `~` 表示当前可用的可选步骤
- 命令以内联反引号代码显示
- 如果某个步骤没有命令（例如 "Implement Stories"），说明该做什么，而不是显示斜杠命令
- 对于 MANUAL 步骤，询问用户："我无法判断 [step] 是否已完成——它完成了吗？"

结论：**COMPLETE**——已识别下一步。

---

## 第 8 步：门禁警告（如果接近）

在 `minimal` 下跳过此步——最小路径没有阶段门禁。

在当前阶段的步骤之后，检查用户是否可能接近门禁：
- 如果当前阶段的所有必需步骤都已完成（或接近完成），添加："你已接近 **[Current] → [Next]** 门禁。准备好后运行 `/gate-check`。"
- 如果还有多个必需步骤未完成，跳过门禁警告——它还不相关。

---

## 第 9 步：升级路径

在建议之后，如果用户似乎卡住或困惑，添加：

```
---
Need more detail?
- `/project-stage-detect` — full gap analysis with all missing artifacts listed
- `/gate-check` — formal readiness check for your next stage
- `/start` — re-orient from scratch
- `/project-settings` — if the process feels mismatched to your project, adjust
  `modes.rigor`. Apply the change-triggers in
  `.claude/docs/settings-guidance.md § 4`: a **lower** tier when the user sounds
  overwhelmed by process (and rigor isn't already `minimal`), or a **higher** tier
  when the project has outgrown it (many systems, or in Production on
  `workflow: minimal`)
```

仅当用户的输入暗示困惑时才显示（例如 "I don't know"、"stuck"、"lost"、"not sure"）。对于简单的 "what's next?" 查询不要显示。仅当 `settings-guidance.md § 4` 的触发条件实际成立时才显示 `/project-settings` 的 rigor 行——用户听起来不堪重负（且 rigor 还不是 `minimal`），或项目已超出其层级——而不是在每次困惑的查询中都显示。在 `minimal` 下，省略 `/gate-check` 行：最小路径没有阶段门禁（第 4m 步）。

---

## 协作协议

- **绝不自动运行下一个技能。** 推荐它，让用户来调用。
- **询问 MANUAL 步骤**，而不是假定完成或未完成。
- **匹配用户的语气**——如果他们听起来压力很大（"I'm totally lost"），要给予安抚，并给出一个行动，而不是六个的列表。
- **一个主要建议**——用户离开时应确切知道接下来要做的一件事。可选步骤和 "coming up" 是次要上下文。
