---
name: start
description: "Guides a first-time user through onboarding and picks the right workflow. Use when the user is new, just cloned or installed the studio, has no idea or engine yet, asks where to begin, or wants to bring in an existing game. A request for a game itself ('make me a game where...') is /prototype's."
argument-hint: "[no arguments]"
user-invocable: true
allowed-tools: Read, Glob, Grep, AskUserQuestion, Skill, Bash(bash .claude/scripts/project-state.sh*), Bash(bash .claude/scripts/set-stage.sh *), Bash(bash .claude/scripts/config-set.sh *)
model: sonnet
---

# 引导式入门

新用户的入口。它假定用户没有游戏想法、没有引擎、也没有经验：它读取项目，询问用户从哪里开始，展示它对项目的假设，并指出唯一的下一步。它从不自己运行那一步，除非用户用自己的话描述了一个游戏，这种情况会直接进入 `/prototype`（一次性路线 1）。

主路径是：做一个游戏（`/prototype`），试玩后修改它，再把它发展成一个项目。设计文档、agent 和 `team-*` 流水线属于工作室模式，即 rigor 为 `standard` 和 `full` 时的路径（阶段 6）。

它通过辅助脚本把这些设置写入 `project.yaml`，且仅在用户明确同意后：`project.stage`（及其旧版镜像 `production/stage.txt`）、`project.goal`、`modes.rigor` 和 `modes.automation`。它从不写入 `modes.review_mode` 或 `production/review-mode.txt`，也不写入 rigor 所前置的其他任何开关（`modes.workflow`、`docs.density`、`qa.level`、`modes.story_granularity`、`team.size`）：写入的值会固定该开关，覆盖 rigor 的展开结果，而镜像文件的优先级更高。给我做个游戏这条路线不写入任何内容：`/prototype` 的卡片就是该路线的假设卡片。

使用提问工具提问。没有提问工具时，把选项编号列出并结束本轮以等待回答。问题必须是回复中的最后一项：其后不得有任何路径、说明或建议。被跳过或关闭的问题不算回答：用纯文本再问一次。

阶段 2、4、5 中的问题会塑造项目，因此在任何自动化模式下都会询问。引擎不在其中：由 `/setup-engine` 选择。阶段 6 的最后一个问题取决于 `project.yaml` 中是否已设置 `modes.automation`，依据 `.claude/docs/automation-modes.md`；若未设置，则询问。

## 阶段 1：读取项目

**已经要求做一个游戏。** 当启动本技能的消息本身要求一个游戏（“给我做个游戏”，或对游戏的描述：“一个用狗赶羊的游戏”）且用户没有输入 `/start` 时，不提问也不读取任何内容。用一行说明你将直接带他们进入构建，然后用 Skill 工具以无参数方式启动 `/prototype`：它会把用户的消息当作他们自己的话，只询问缺失的内容。这是本技能唯一自己运行的一步，且仅因为它是由用户触发的：手动输入的 `/start` 在本技能自己的模型上运行，而构建必须在会话的模型上运行（阶段 7）。

**引入一个游戏。** 当该消息引入用户已有的游戏（指向 `.html` 文件或文件夹的路径，或“引入我的游戏”）时，同样处理，使用 `/prototype --from <path>`。

运行 `bash .claude/scripts/project-state.sh` 并保留其各行。暂时不要展示；它们用于在阶段 2 校验用户的回答。

| 行 | 用途 |
|---|---|
| `engine`、`code_root`、`source_files` | 是否已设置引擎，以及有多少代码。`source_files` 为 `unknown` 表示找不到代码根目录：要说明这一点，绝不能说“没有代码” |
| `concept` | `design/gdd/game-concept.md` 或 `design/game-brief.md` 是否存在 |
| `gdd_files`、`adr` | 磁盘上的设计文档和架构决策（它们在阶段 4 决定阶段） |
| `prototype`、`sprint`、`milestone`、`story` | 其他已有工作 |
| `origin_url` | 包含 `donchitos/claude-code-game-studios`（不区分大小写匹配）：克隆仍指向模板仓库，因此推送或拉取请求会发往那里。其他所有者下的 fork 属于用户自己 |
| `stage` | 已记录的阶段（若有） |

忽略 `phase_inferred`：它根据文件数量猜测，而有代码但没有设计文档的项目并不处于 Production。如果辅助脚本失败，说明这一点并手动读取相同事实（`project.yaml` 中的引擎、两个概念文件、代码根目录中的文件、`design/gdd/`）。

辅助脚本不报告 rigor、automation 或 goal。读取 `project.yaml`（若存在），并记录 `modes.rigor`、`modes.automation` 和 `project.goal` 是否已设置：已设置的值会被保留，既不猜测也不再询问（阶段 4 和 5）。

**回访用户**（已设置引擎且 `concept` 存在）：不提问。说明找到的引擎、概念或简报，以及评审模式：若设置了 `modes.review_mode` 则用它，否则用 `modes.rigor` 所隐含的模式（`minimal` → `solo`，`standard` → `lean`，`full` → `full`）。建议下一步使用 `/next-step`，若适用则加上模板远程仓库的说明，然后停止。

## 阶段 2：询问用户从哪里开始

用提问工具提问：“欢迎！你的游戏从哪里开始？”选项：
- `A) 给我做一个游戏（可在浏览器中游玩）`：根据几个快速回答构建的浏览器游戏，任何回答都可以是“你来选”。
- `B) 有一个想法，或者还没有`：还没有任何东西，或只有一个主题、感觉或类型（“太空题材的”、“温馨的农场游戏”）。
- `C) 明确的概念`：核心想法和类型已知，但还没有写下来。
- `D) 已有工作`：设计文档、原型、代码或计划已经存在。

当 `engine.name` 设置为 `web` 以外的引擎时，A 显示为 `A) 给我做一个游戏`：在该引擎中做一个一次性的单机制原型，浏览器草图作为其中一个选项。

等待回答。如果它与阶段 1 矛盾，说明一次你发现的内容并再次询问：空项目上选 D（“这看起来像是一个全新的模板；A 或 B 是否更合适？”），或磁盘上有代码时选 B（“我在 `[code_root]` 中找到了代码；你是指 D 吗？”）。空项目上选 D 且未找到游戏（阶段 3）时，先用纯文本询问他们的游戏在哪里：一个路径，或把它放进这个文件夹；回答中没有游戏则回到 A 或 B 的问题。如果没有选项合适，让用户描述他们的情况并据此路由。

## 阶段 3：路由

只指出紧接着的下一步。完整路径留到阶段 6，在 rigor 已知之后。

- **A，给我做一个游戏：** 不再提问。`/prototype` 会询问快速问题，并在构建任何东西之前展示一张它将构建什么的卡片。跳过阶段 4 到 6：那张卡片就是该路线的假设卡片，且该路线不写入任何设置（未设置的 rigor 按 `minimal` 读取）。带着 `/prototype` 进入阶段 7。
- **B，有一个想法或还没有：** 用纯文本询问：“用几个词说说这个想法？一个主题、感觉或类型就够了，或者说没有。”没有：`/brainstorm open`，自由探索。有提示：`/brainstorm [他们的话]`，原样采用。有提示但未设置引擎：询问“你想怎么继续？”选项为 `立即构建（推荐）`（`/prototype [他们的话]`：从想法出发提出方案，然后做一个可玩的浏览器游戏）/ `先塑造想法`（`/brainstorm [他们的话]`）。`立即构建` 按路线 A 继续。把它描述为“把一个想法（或没有想法）变成下一步构建所依据的书面设计”；该设计有多长取决于 rigor，所以留到阶段 6 再说。
- **C，明确的概念：** 用纯文本请用户用一句话描述概念（类型和核心机制）。然后询问：“你想如何继续？”未设置引擎且句子中未提到引擎时，选项为 `立即构建（推荐）`（`/prototype` 把它做成可玩的浏览器游戏）/ `先正式化`（`/brainstorm [概念]` 把它写下来）/ `直接开始`（现在运行 `/setup-engine`，之后再写设计）。已设置引擎或已提到引擎时：`先正式化` / `直接开始` / `先做浏览器草图`（`/prototype --path html`，浏览器中的一次性原型；不推荐，因为游戏会在引擎中重建）。下一步就是他们的选择。`立即构建` 按路线 A 继续，`先做浏览器草图` 也是如此，要输入的命令是 `/prototype --path html`。
- **D，已有工作，先找游戏：** 寻找他们在别处做过的游戏：最多两层文件夹深、位于 `prototypes/`、`.claude/`、`docs/`、`design/`、`production/`、`references/`、`node_modules/`、`dist/` 和 `build/` 之外的 `.html` 文件，其页面包含 `<script>` 以及 `<canvas>`、`requestAnimationFrame` 或引擎加载器；或包含此类 `index.html` 的文件夹（先用 Glob，再用 Grep）。找到一到三个：按名称逐个提供，外加“其他”。选择后以“输入 `/prototype --from <path>` 开始：它会原样引入一份副本。”结束。像路线 A 一样跳过阶段 4 到 6。顶层有 `package.json` 的文件夹不属于此类：它是一个有自己构建流程的 Web 项目（`/setup-engine web`）。没有脚本的页面不提供。
- **D，已有工作：** 说明阶段 1 发现的内容（“`[code_root]` 下有 N 个源文件，N 份设计文档，引擎 [X / 未设置]”）。当 `gdd_files` 为 1 或更多且 Glob 找不到 `prototypes/*/index.html` 时，设计已写好但还没有可玩的东西：
  - 未设置引擎，或为 `web`：下一步是先做一个可玩版本，`/prototype` 根据他们的概念文档构建（`/prototype design/gdd/game-concept.md`；没有概念文档时，用描述整个游戏的 GDD）。用一行说明：“你的设计文档仍是事实来源；`/prototype` 写的简报只是构建用的摘要。”
  - 引擎为 `web` 以外：下一步仍是 `/project-stage-detect`。用一行说明 `/prototype --path html` 是快速选项：核心游戏的浏览器草图，在引擎构建开始时丢弃。

  否则：未设置引擎且最多只有概念时用 `/setup-engine`；否则用 `/project-stage-detect`。

然后，除路线 A 外，说：“我稍后会为你列出完整路径。”

## 阶段 4：展示你的假设，然后保存

算出三个值。

**阶段。** 路径 B 和 C：`Concept`。路径 D，根据阶段 1 的各行：

| 磁盘上 | 阶段 |
|---|---|
| 没有引擎，或除概念外没有其他内容（`gdd_files` 为 0） | `Concept` |
| `gdd_files` 为 1 或更多，`adr` 为 0 | `Systems Design` |
| `adr` 为 1 或更多 | `Technical Setup` |

**Rigor。** 如果 `project.yaml` 中已设置 `modes.rigor`，保留它并说明。否则根据用户在阶段 2 和 3 所说的话推断，使用 `.claude/docs/settings-guidance.md` §3 中的信号：

| 用户的话中提到 | Rigor |
|---|---|
| 开放世界、RPG、模拟、沙盒、派系、制作、经济、MMO、多人、许多系统 | `full` |
| 发布、商业、Steam、一个清晰的核心循环 | `standard` |
| 游戏马拉松、周末、原型、第一个游戏、小、只是试试 | `minimal` |
| 以上都没有，或还没有想法 | `minimal`（默认） |

路径 B 的提示仍是一种描述：“某种开放世界生存模拟”是 `full`。

在路径 D 上，统计系统 GDD：`gdd_files` 减去 `game-concept.md` 和 `systems-index.md`（若存在）。约 9 个或更多（`.claude/docs/settings-guidance.md` §4）建议 `standard`，理由为“[N] 份系统设计文档；这种规模的项目大多使用 `standard`”，除非上面的话指向 `full`。已设置的 `modes.rigor` 仍会保留。

**Goal。** 如果 `project.goal` 已设置，保留它并说明。否则根据用户在阶段 2 和 3 所说的话猜测；它从不单独提问：

| 用户的话中提到 | Goal |
|---|---|
| 游戏马拉松，或有截止日期的主题 | `jam` |
| 学习、第一个游戏、练习、课程或课堂 | `learn` |
| 作品集、工作、展示自己的作品 | `portfolio` |
| 出售、Steam、价格、商业、愿望单 | `sell` |
| 抢先体验 | `early_access` |
| 发行商、提案、融资 | `publisher` |
| 移动端、手机、iOS、Android、应用商店 | `mobile` |
| 以上各行都不符合的用途 | `other` |
| 好玩、自己或朋友，或以上都没有 | `hobby`（默认） |

当两个都符合时，出售类目标优先于其他，`early_access` 或 `publisher` 优先于 `sell`。

展示卡片：

```
我将设置
  阶段：  [stage]  （[原因，来自发现或选择的内容]）
  Rigor：  [value]  （[原因，用用户的话] | [N] 份系统设计文档 | 已设置）
          minimal：简短简报、粗粒度故事、测试可选；到代码约 4 步
          standard：工作室模式；写代码前约 8 份设计文档；标准 QA 证据
          full：工作室模式；standard 加上验证构建；处处有证据
  Goal：   [value]  （[原因，用用户的话] | 猜测 | 已设置）
          jam、learn、hobby、portfolio、sell、early_access、publisher、mobile 或 other
  /project-settings 可随时更改其中任何一项。
```

然后用提问工具询问：“把这些保存到 `project.yaml`（并把阶段保存到 `production/stage.txt`）？”选项：`保存` / `修改某项` / `不保存`。不要就 rigor 或 goal 本身提问：卡片会展示它们，用户可以在那里或之后用 `/project-settings` 修改。

- **修改某项：** 询问要改什么，从*猜测的* goal 开始，然后用新值再次展示卡片，并以“你说了”作为理由，再次询问保存问题。在此处更改的值即使之前已设置也会保存。
- **保存：** 运行 `bash .claude/scripts/set-stage.sh "[stage]"`，然后运行 `bash .claude/scripts/config-set.sh modes.rigor [value]` 和 `bash .claude/scripts/config-set.sh project.goal [value]`，每个仅在对应键尚未设置或在卡片上被更改时运行。检查回读的行是否匹配。说：“已保存。Rigor `[value]` 会设置另外六项设置；`/project-settings` 会显示它们并可更改其中任何一项。”
- **不保存**，或任何非明确同意的回答：不写入任何内容，保留本次运行的值，并说明它们未被保存。

如果辅助脚本以非零退出，展示其输出，说明哪项设置未被写入，并继续使用本次运行的值。

## 阶段 5：询问确认程度

如果 `modes.automation` 已设置，说“自动化模式为 `[value]`”并继续。否则询问：“最后一个问题：我们在工作中应该向你确认多少？”选项：
- `引导式（推荐）`：小事由我决定，大事仍会停下来问你（范围变更、删除、schema 变更）。
- `协作式`：每个重要步骤前都问你，写入前展示草稿。
- `自主式`：我自行推进并记录决策，只在始终需要询问的类别上停下。最快，消耗 token 最多。

映射：`引导式` → `guided`，`协作式` → `collaborative`，`自主式` → `autonomous`。选择即表示同意写入：运行 `bash .claude/scripts/config-set.sh modes.automation [value]`，除非阶段 4 的保存被拒绝（此时说明它未被保存）。

## 阶段 6：展示路径

说：“这是你在 rigor `[value]` 下的路径。每个技能在任何 rigor 下仍可运行；rigor 改变的是要求什么，而不是允许什么。”

除路径 D 外，先用一行引出主路径：“主路径：做一个游戏（`/prototype`），试玩后修改它（用平实的语言提出），然后用下面的步骤把它发展成一个项目。”在 `standard` 或 `full` 下，在路径后加一行：“这是工作室模式：设计文档、agent 和 `team-*` 流水线。它适合团队、长期项目，或想要完整文档的人。”

路径从阶段 3 指出的步骤开始。当那是 `/brainstorm`（路径 B 和 C 的 `先正式化`）时，先列出 `/brainstorm`，再列出 `/setup-engine`：两者各自独立运行。未设置引擎时，`/prototype` 放在两者之间。

**`minimal`：到可运行代码的 4 步**
1. `/setup-engine`：选择并配置引擎（默认 web，除非你指定其他）
2. `/brainstorm`：写一页的 `design/game-brief.md`
3. `/create-stories`：把简报的 Features 列表变成故事（不需要 epic 或 sprint 计划）
4. `/dev-story`：第一行游戏代码

未设置引擎时，`/prototype` 会把简报构建成可玩的浏览器游戏：把它紧接在 `/brainstorm` 之后列为推荐的下一步，`/setup-engine` 放在其后。

**`standard`**（工作室模式）
- 概念：`/setup-engine` → `/brainstorm` → `/prototype` → `/art-bible` → `/map-systems` → `/gate-check`。未设置引擎时，`/setup-engine` 移到 `/prototype` 之后：先做可玩版本，最后选引擎
- 系统设计：`/design-system`（每个系统一次）→ `/review-all-gdds` → `/gate-check`
- 架构：`/create-architecture` → `/architecture-decision`（每个决策一次）→ `/architecture-review` → `/create-control-manifest` → `/ux-design`（无障碍和交互模式）→ `/test-setup` → `/gate-check`
- 预制作：`/ux-design`（HUD 和关键界面）→ `/create-epics` → `/create-stories` → `/sprint-plan` → `/gate-check`
- 制作：`/dev-story`

每个 `/gate-check` 都会把项目推进一个阶段，且仅在通过时。

**`full`**（工作室模式）：`standard` 中的全部内容，外加预制作中的 `/vertical-slice` 和 `/playtest-report`，以及每个 GDD 之后的 `/design-review`。

**路径 D 且已有工作**（阶段为 `Systems Design` 或更晚，或磁盘上有代码）改用以下内容。只打印适用的步骤，简报只打印适用的那一个来源。当阶段 3 根据他们的设计文档指定了 `/prototype` 时，先列出它，在编号步骤之前；引擎为 `web` 以外时，在第 1 步之后加上 `/prototype --path html` 作为快速选项。在 `minimal` 下：
1. `/project-stage-detect`：项目处于哪个阶段以及缺少什么
2. `/adopt`：现有文件是否采用技能可读取的格式
3. `/setup-engine`：仅在未设置引擎时；`engine` 已指定时省略
4. 简报，仅在 `concept` 不存在时：当代码根目录有 10 个或更多源文件时用 `/reverse-document design [code_root]`（它从游戏写出简报），此时完全不要提 `/brainstorm`；文件更少时才用 `/brainstorm`

在 `standard` 和 `full` 下，步骤 1 到 3，然后是 `/design-system retrofit [path]`、`/architecture-decision retrofit [path]`、`/architecture-review` 和 `/gate-check`。

把 `minimal` 呈现为有文档记录的最低档，而不是较差的模式，并说明一次它的取舍：没有 GDD，因此设计问题会在代码中暴露。

如果 `origin_url` 指向模板仓库，加上：“你的克隆的 `origin` 仍指向 Claude Code Game Studios 模板仓库，因此推送或拉取请求会发往那里。准备好后，运行 `git remote rename origin template`，然后 `git remote add origin <你的仓库 URL>`。`UPGRADING.md` 会从 `template` 拉取更新；跳过它自己的 `git remote add template` 步骤，因为该远程仓库现在已存在。”建议它；不要运行它。

询问：“你想从 [第一步] 开始吗？”选项：`是，从 [第一步] 开始` / `先做别的`。任一回答都进入阶段 7，绝不运行该步骤。

## 阶段 7：交接

只回复一行：“输入 `[skill]` 开始。”不要自己启动该技能，即使在回答“是”之后：由用户输入，这样它会在会话的模型上运行，而不是本技能的模型。如果他们选了别的，同样方式指出对应的技能。在路线 A 上，该行是“输入 `/prototype` 开始。”，`/prototype` 会从本次对话中读取用户的回答；在 `先做浏览器草图` 之后，该行是“输入 `/prototype --path html` 开始。”

结论：**COMPLETE**，用户已得到指引并完成交接。已经要求做一个游戏（阶段 1）不给出结论：由 `/prototype` 接管。如果用户在阶段 7 之前停止，说明哪些设置已保存、哪些未保存。
