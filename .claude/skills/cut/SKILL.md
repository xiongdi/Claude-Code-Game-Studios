---
name: cut
description: "Proposes cuts and a polish list to finish the game from its brief and what is built; the person picks each cut. A game to sell also gets a release date and a feature freeze. Use when asked what to cut, how to finish or ship it, or for a polish list."
argument-hint: "[no arguments]"
user-invocable: true
allowed-tools: Read, Glob, Grep, AskUserQuestion, Bash(bash "*/.claude/skills/cut/../../hooks/yaml-helper.sh" resolve_config *), Bash(bash .claude/scripts/cut-read.sh*), Bash(bash .claude/scripts/cut-apply.sh *), Bash(bash .claude/scripts/config-set.sh project.goal *), Bash(bash .claude/scripts/one-shot-check.sh *), Bash(bash .claude/scripts/one-shot-run.sh *), Bash(find prototypes/*), Bash(timeout 900 npm run smoke), Bash(timeout 900 godot --headless *), Bash(git rev-parse *), Bash(git add design/*), Bash(git commit -m *)
model: sonnet
---

!`bash "${CLAUDE_SKILL_DIR}/../../hooks/yaml-helper.sh" resolve_config --keys automation`

已在上面解析——按原样使用。没有该块 → 使用 `.claude/docs/config-resolution.md` 中的默认值。

# Cut

完成一款游戏就是选择不构建什么。/cut 读取现有内容，提出删减项并附上取自现有内容的理由，同时维护一份打磨清单；每一项删减都由人来选择。对于 `sell`、`early_access` 和 `publisher`，它会询问目标日期并提出冻结日期。它会写入简报、打磨清单以及任何被删减故事的 Status 行，并做一次提交。

它只在被要求时运行：`/cut`，或“我该删减什么？”、“我该如何完成这个？”。它作用于 `design/game-brief.md` 所描述的游戏。有 GDD 但没有简报的项目属于 `/scope-check`。

用提问工具提问。没有提问工具时，将选项编号列出并结束本轮以等待。问题放在回复的最后。被跳过或关闭的问题不算回答：用纯文本再问一次。每次提问都遵循 `.claude/docs/automation-modes.md`：在 `collaborative` 和 `guided` 模式下，删减项和日期都会被询问，因为范围变更是重大决策；在 `autonomous` 模式下，/cut 只写入打磨清单，并把提议留在报告中：删减项和日期等待人来决定，且不做任何提交。

## 阶段 1：读取现有内容

运行 `bash .claude/scripts/cut-read.sh` 并保留其各行：

| 行 | 用途 |
|---|---|
| `brief`、`title` | 已写入的简报，两份副本在文本相同时都列出。`brief none`：说明“/cut 依据简报的 Features 列表工作，而这里没有 `design/game-brief.md`”，当 `design/gdd/` 有文件时指出 `/scope-check`，然后停止。`brief_differs`：游戏文件夹中的副本不同；只写入 `design/game-brief.md`，用一行说明 |
| `goal`、`dates` | `dates asked` 或 `not_asked` 跟随目标而定。`goal - unset`（或 `unknown`）：根据简报的 In your words，用 `/start` 的目标表（`.claude/skills/start/SKILL.md`，阶段 4）猜测，没有合适的就用 `hobby`，并显示为*猜测* |
| `feature`、`keep`、`avoid`、`out`、`cut` | 按编号列出的 Features 列表及其标记；提议所检查的列表 |
| `recorded`、`passed` | 简报 Dates 行上已有的日期，以及任何已经过去的日期 |
| `game`、`record`、`open` | 一次性原型的最后一次检查记录，以及未标记为有意为之的失败项 |
| `smoke` | 项目的冒烟命令，来自引擎表；或 `none` 并附原因 |
| `feel` | 手感日志 |
| `polish`、`polish_row` | 打磨清单的各行与勾选。`polish other_game`：它属于另一个游戏；说明这一点，不写入打磨行 |
| `story`、`stories_other` | 按编号追溯到某个 Features 项的故事（`cut`：已被删减的项）；追溯到别处的故事数量，/cut 不处理它们（说明这一点） |

也要读取简报本身：其中的 Question、Hooks、First minute、Challenge、Goal & fail state 和 Build order 提供理由。

- **先确保新鲜：** `record ... stale` 行表示游戏在检查记录之后发生了变化。变化过的游戏做轻量检查，绝不再做小检查：小检查属于构建，而 `one-shot-check.sh --record` 只记录小检查，所以绝不要在这里运行它。先看是否有轻量检查比所有游戏文件都新。对磁盘上的每个标记，`evidence/changes.tsv`（某次变更的轻量检查）和 `evidence/cut-end.png`（早先 /cut 的），运行 `find prototypes/<name> -type f -newer prototypes/<name>/evidence/<marker> ! -path '*/evidence/*' ! -path '*/dist/*' ! -name brief.md ! -name feel-log.md ! -name polish-list.md`。
  - **其中一个没有输出：** 该轻量检查是新鲜的，因此什么都不运行。`changes.tsv` 最后一行中打磨清单缺少的错误和机器人停止项成为行。
  - **否则，** 运行一次轻量检查，按 `.claude/skills/prototype/references/one-shot-4-change.md` 第 7 节在验收前的做法：其步骤 1（保留）和步骤 2（玩一次），截图 `prototypes/<name>/evidence/cut-end.png`。出现 `not_assessed` 行：用一行说明“未检查：<原因>”。不修复任何东西：每个错误、机器人停止项以及 `changed` 或 `gone` 的保留行都成为打磨行。

  这些行以 `· from: light check of <date>` 结尾。过期的 `record` 行保留；其 `open` 行仍然计入。
- **项目：** `smoke <command>`：按原样运行一次 `timeout 900 <command>`：不加管道、重定向或第二条命令（权限仅针对该命令）。失败会成为打磨行（`from: smoke run of <date>`）；通过则不添加。`record none` 且没有可运行的冒烟命令：用一行说明打磨行来自手感日志和人。

## 阶段 2：提出提议

**删减项，** 按此顺序，每项附上取自现有内容的理由：

1. 已被 Out of scope 或 Avoid 排除的 `not_yet` 项。
2. 检查失败（`open`）的 `built` 项，提供“删减它”或“打磨它”两个选项。
3. 没有任何 Question、Hook、First minute、Challenge、Goal & fail state 或 Keep 行提及的 `not_yet` 项。

对于出售目标，每个剩余的 `not_yet` 项还会显示“在 <冻结日期> 之前构建它，或删减它”。**绝不提议任何被 Keep 行提及的项。** 人仍然可以指定任何项。

**更新标记：** `story` 行为 Complete 的 `not_yet` 项显示为已构建，并与其他写入一起标记为 `[x]`。

**打磨行**来自现有内容，绝不凭空编造：每个 `open` 行、每个冒烟失败，以及人添加的内容。每行以 `· from: <来源>` 结尾：`<check> check of <date>`、`smoke run of <date>` 或 `you said`。人的行和勾选保留；来源现已通过的行会被勾选，并用一行说明。关于被删减项的行随删减一起移除。

## 阶段 3：日期，仅适用于 sell、early_access 和 publisher

其他任何目标都不获得日期，既不询问也不显示。

- **已记录的**日期会显示，不再询问（“移动日期”会更改它们）。`passed freeze` 行用一行说明；`passed target` 行会再次询问。
- **目标：** 用与目标对应的平实措辞询问：何时发布（`sell`）、Early Access 上线时间（`early_access`）、何时提交推介或演示（`publisher`）。把月份或“明年春天”转成日期并显示出来。
- **冻结：** 运行 `bash .claude/scripts/cut-read.sh --target <date>`；其 `proposed freeze` 行是从今天到目标日期的 70% 处。询问“在 <日期> 冻结？”选项：`Freeze then` / `Another date`。说明其含义：从那时起不再有新功能，只有打磨清单和修复；会被记录，但目前没有任何东西约束你。`target_past`：再次询问目标。
- **在屏幕上更改的目标**（“我想出售它”）立即用 `bash .claude/scripts/config-set.sh project.goal <value>` 写入，并询问其日期。保持原样的猜测目标不写入。不触碰 `project.yaml` 的其他任何键。

## 阶段 4：屏幕与选择

```text
/cut · <title> · Goal: <goal> (set | guessed)
Cut? You pick; nothing is cut without your pick.
  1. [ ] <item>
     · <reason>
Staying: <n> built features · Never offered: your <n> Keep lines
Polish: <n> rows, from <the sources>
Dates: target <date> (<what>) · freeze <date>
Writes: <the briefs>, <the polish list>, <each story> · one commit
```

对于不获得日期的目标，省略 Dates 行；没有可提议的内容时省略 Cut?。每个文件在写入前都在 Writes 行中列出，选择之前不写入任何内容。然后用提问工具提问，多选，最多四个提议（“删减哪些？不选则什么都不删减”）；更多提议在文本中编号并按编号选择。理由若人给出了就用人的话，否则用提议的理由。有日期要询问时，在同一次调用中询问目标，然后按阶段 3 所述询问冻结。

## 阶段 5：写入并提交

对每个 `brief` 行运行 `bash .claude/scripts/cut-apply.sh` 并带 `--brief <path>`，以及：

- 对每个被选中的项带 `--cut <n> "<reason>"`：它把该项从 Features 移到 Out of scope 末尾，形式为 `- [-] <item> · cut: <reason> (<date>)`，若它原为 `[x]` 则加上 ` · was built`；其故事的 Status 变为 `Blocked — BLOCKED: cut by /cut <date>: <reason>`，这是 `/dev-story` 会停止的状态（Complete 的故事保留其状态：`story moved`）。
- 对每个更新标记的项带 `--mark <n>`。
- 给出日期时带 `--dates <target> <freeze> "<what>"`。
- 对打磨清单带 `--polish "<row>"`、`--tick "<row>"` 和 `--drop "<row>"`。

移动一项会重新编号其后的 Features，因此追溯到它们的故事也会重新编号（`story renumbered`）；Writes 行列出每个可能被提议删减触及的故事。`bad` 行表示什么都没写入：修正参数后再次运行。被删减的已构建项会留在游戏中，直到被移除，这是一次普通变更：说明“说‘take out <item>’来移除它”。

当 `git rev-parse --is-inside-work-tree` 成功时提交，选择即为提交指令：`git add <each wrote path, design/ ones first>`，然后 `git commit -m "docs: cut <items> · dates · polish list (<n> rows)" -m "Brief: design/game-brief.md" -- <the same paths>`。没有删减任何项时省略 `cut <items> · `，Dates 行未变化时省略 `dates · `。没有 git：“未提交：此项目没有 git。”用一行说明写入了什么。

下一步：在冻结前构建剩余内容（`/create-stories` 为项目中的每个 not-yet 项写一个故事），并逐项完成打磨清单。

## 之后

- **“恢复 <item>”：** `cut-apply.sh --back "<item>" built|not_yet` 把该行移回 Features：若它仍在游戏中则为 `built`。其故事回到 Ready。以 `docs: bring back <item>` 提交 `wrote` 路径。
- **“移动日期”：** 再次执行阶段 3，显示已记录的日期，然后按阶段 5 写入并提交。
- 此版本中冻结日期不会阻止或警告任何东西：只有 /cut 会读回它。
