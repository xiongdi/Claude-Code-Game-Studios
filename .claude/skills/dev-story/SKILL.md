---
name: dev-story
description: "Implements one story in code with tests, following its ADRs. Use when the user says to build, implement or start working on a story. Not for checking readiness beforehand or closing the story after."
argument-hint: "[story-path]"
user-invocable: true
disable-model-invocation: true
allowed-tools: Read, Glob, Grep, Write, Edit, Agent, AskUserQuestion, Bash(bash "*/.claude/skills/dev-story/../../hooks/yaml-helper.sh" resolve_config *), Bash(bash .claude/scripts/story-facts.sh *), Bash(bash .claude/scripts/adr-status.sh *), Bash(bash .claude/scripts/md-section.sh *), Bash(bash .claude/scripts/session-state.sh *), Bash(bash .claude/scripts/review-receipts.sh hash *), Bash(godot *), Bash(mkdir -p production/qa/evidence/*), Bash(npm run smoke), Bash(npm run build:single), Bash(bash .claude/scripts/page-shot.sh *), Bash(bash .claude/scripts/one-shot-grow.sh replay *), Bash(bash .claude/scripts/one-shot-grow.sh accept *)
model: sonnet
---

!`bash "${CLAUDE_SKILL_DIR}/../../hooks/yaml-helper.sh" resolve_config --keys automation,workflow,qa.level,gate_level,engine_values,specialists,perf_budgets,system_overrides`

以上为解析结果——按原样使用。若无此块 → 使用
`.claude/docs/config-resolution.md` 中的默认值。

使用提问工具提问。若没有该工具，则列出带编号的选项并结束本轮
以等待回答。被跳过或关闭的问题不算回答：请用纯文本再次提问。

# Dev Story

实现一个故事：检查它能否开始，将其标记为 In Progress，把代码交给
合适的程序员 agent 并附上根据故事构建的简报，然后检查
结果能否解析且看起来正确，最后交接。

**写入**（每次写入前都需先提问并点名要写的内容）：故事的 `Status`、`Last Updated`
和 `## Files`，以及它在 `production/sprint-status.yaml` 中的条目。程序员 agent
在代码根目录和测试根目录下编写代码与测试
（`.claude/docs/code-root-resolution.md`）。会话检查点和证据戳记
无需提问即可写入。
**下一步：** `/story-done [story-path]`；在 `standard` 和 `full` 下，先运行 `/code-review
[files]`。`/dev-story` 和 `/story-done` 仅在用户亲自输入时才会启动，因此绝不要把启动它们作为选项提供：将其作为一行待输入的命令打印出来。

提问遵循 `.claude/docs/automation-modes.md`（collaborative 总是提问，guided
在重大选择上提问，autonomous 记录后继续；`automation_always_ask`
类别总是提问）。

检查清单（复制它并随进度勾选）：

```
- [ ] Phase 1: story found, tier resolved
- [ ] Phase 2: prerequisites checked (ADR, manifest, dependencies)
- [ ] Phase 3: story marked In Progress (one ask)
- [ ] Phase 4: programmer and engine specialist chosen
- [ ] Phase 5: work handed out with a full brief
- [ ] Phase 6: finished? parse check, run and look, one Run result line; a grown game's same-seed run
- [ ] Phase 7: summary, ## Files, checkpoint, closing block
```

## Phase 1: 故事

技能名称之后输入的文本即为故事路径。若未输入任何内容，则取
`production/session-state/active.md` 中检查点所指的故事并确认：
"正在继续 [title] 的工作——对吗？" 若那里没有：提问 "我们要实现哪个故事？"，
以 `bash .claude/scripts/story-facts.sh --all` 的 `TODO` 行作为选项。若
`production/epics/` 下完全没有故事文件：停止并提示
"在 `production/epics/` 中未找到故事——运行 `/create-stories [epic-slug]` 来创建它们（在 `standard` 和 `full` 下，若还没有 epic，先运行 `/create-epics`）。"

`bash .claude/scripts/story-facts.sh <story-path>` 给出其类型、层级、TR-ID、
ADR 和依赖。然后完整阅读该故事。

**层级。** 取该故事所属系统的 `workflow`，以其 `GDD:` 路径的 GDD 文件名主干为键
（`design/gdd/<stem>.md` → `<stem>`；仅在没有 GDD 路径时使用其 TR-ID 的 `[system]`）：
若该系统的 `system_overrides` 行存在则用该行，否则用
项目值。在你的第一条回复中说明：`Tier: workflow [value]`。该值（而非
`rigor` 或 `qa.level`）决定 Phase 2 的列以及结尾的 Next step。

## Phase 2: 能否开始？

| 输入 | `full` | `standard` | `minimal` |
|---|---|---|---|
| TR 注册表 `docs/architecture/tr-registry.yaml` | 缺失：**停止**，"运行 `/architecture-review` 来引导它" | 可选 | 不要求 |
| 故事点名的 ADR | 缺失、`Proposed`、`Deprecated` 或 `Superseded`：**停止** | 同上，仅当故事点名了 ADR 时 | 同上，仅当故事点名了 ADR 时 |
| 控制清单 `docs/architecture/control-manifest.md` | 缺失：警告，继续 | 缺失：警告，继续 | 不要求 |

ADR 字段为 `N/A — [reason]` 的故事不点名任何 ADR。

**ADR。** `bash .claude/scripts/adr-status.sh <ADR id>` 给出其状态和
`version`。停止消息：`Proposed` —— "ADR-NNNN 仍为 Proposed。在实现前用
`/architecture-decision accept ADR-NNNN` 接受它。" `Deprecated` 或
`Superseded` —— "ADR-NNNN 为 [status]；在实现前将故事指向 [successor]（编辑其 ADR
字段；`/create-stories` 从不重写已有故事）。"
`NOT_FOUND` —— "未找到 ADR 文件。运行 `/architecture-decision`，或更正
故事的 ADR 字段。"

**不要打开 ADR。** 程序员阅读的是故事的 ADR Decision Summary 和 Implementation Notes。
将 ADR 的 `version` 与故事的
`ADR Version` 比较：

- 相等，或故事没有 `ADR Version`（在戳记之前编写），或两者都是
  `unversioned`：信任故事。在摘要中注明后两种情况（"摘要
  未经核实即被信任"）。
- 两者不同，或 ADR 为 `unversioned` 但故事点名了日期：阅读
  `references/version-mismatch.md`。若匹配，则不加载它。

绝不要把缺失的戳记当作过期的戳记：未知时回退到故事，
而 `/story-readiness` 和 `/code-review` 是之后捕获漂移的检查。

**清单。** 当它存在时，将其 `Manifest Version` 行与
故事的比较。若不同：阅读 `references/version-mismatch.md`。

**依赖。** 对故事 Depends on 行上的每个路径，
运行 `bash .claude/scripts/story-facts.sh <path>`。若不是 `COMPLETE`：提问 "[this story]
依赖 [dependency]，其状态为 [status]，而非 Complete。你希望如何
继续？" 选项：仍然继续——我接受风险 / 停止——我先完成
依赖 / 它已完成，只是状态从未更新——将其标记为 Complete。
停止：故事为 BLOCKED（Phase 7），不启动 agent。标记：先提问 "我可以将 [path]
的 Status 设为 Complete 吗？" 继续：在 Deviations 下注明。`NOT_FOUND`：警告
"未找到依赖故事：[path]"。

以上任何停止：不运行 agent。转到 Phase 7 并写入 BLOCKED 检查点。

## Phase 3: 标记为 In Progress

在任何 agent 之前，提问一次："我可以将此故事标记为 In Progress 吗？这会设置
[story path] 中的 `Status` 和 `Last Updated`，以及其在 `production/sprint-status.yaml` 中的条目，
并在最后将更改的文件列在其 `## Files` 下。" 若 sprint 文件不存在，则
在问题中省略它。将你接下来要做的事放在问题之前：
问题应是回复中的最后一项。若同意：

- `bash .claude/scripts/md-section.sh set-field <story> Status "In Progress"`，然后
  `set-field <story> "Last Updated" <YYYY-MM-DD> --after Status`。在 `minimal` 下，
  故事文件是进度的唯一记录。
- `production/sprint-status.yaml`：此故事的条目获得 `status: in-progress`，
  顶层 `updated` 设为今天。若无文件：提示 `Sprint status not updated:
  production/sprint-status.yaml absent`。

若拒绝：两者都不改，在摘要中打印 `Story not marked In Progress — declined`，然后
继续。

## Phase 4: 由谁实现

**Config/Data 故事不需要 agent。** 将每项值变更显示为 from → to，提问 "我可以
写入 [data file] 吗？"，然后编辑它。转到 Phase 6。

| 故事 | 程序员 agent |
|---|---|
| Foundation 层，任意类型 | `engine-programmer` |
| 类型 UI | `ui-programmer` |
| 类型 Visual/Feel | `gameplay-programmer` |
| Core 或 Feature，玩法 | `gameplay-programmer` |
| Core 或 Feature，AI 或寻路 | `ai-programmer` |
| Core 或 Feature，网络 | `network-programmer` |

**引擎专家，适用于每个代码故事。** 来自上方的 `specialists` 行：
`code`（`specialists.code`，语言专家：它能区分 Godot C# 项目与 GDScript 项目，而
`engine.name` 无法做到），当故事涉及着色器或材质时加上 `shader`，UI 故事加上 `ui`；
当 `code` 为 `unset` 时用 `primary`（通用引擎专家）。不要凭记忆指定专家：
该行是项目的选择。所有值均为 `unset` 且没有 `primary`：提示 "未配置引擎专家"
并在没有专家的情况下继续。在 Web 上没有引擎专家：`primary` 是
`lead-programmer`，下方的引擎检查交给它，对照
`docs/engine-reference/web/`。用一行说明（"Web：引擎检查由
lead-programmer 对照 docs/engine-reference/web/ 进行"）。

## Phase 5: 分派工作

将实现交给程序员 agent。简报指向文件；绝不要
将整份文档粘贴进去。

- **目标：** 按照验收标准实现 [story path]，在其
  Out of Scope 边界内。
- **来源：**
  1. 故事文件。它包含标准、边界和 QA 测试用例。
  2. 每个要查找的 TR-ID（`TR-[system]-NNN`）：在
     `docs/architecture/tr-registry.yaml` 中，匹配 `id: <TR-ID>\s*$` 的行。
     其 `requirement` 文本是事实来源，而非故事中引用的文本。
  3. ADR 指导，**内联**：故事的 ADR Decision Summary 和
     Implementation Notes。绝不要给 ADR 路径。
  4. 控制清单的 [Layer] Layer Rules，按章节。
  5. `project.yaml` 中的 `naming.*` 以及上方的 `perf_budgets` 行。
  6. 故事 Test Evidence 章节中的测试文件路径。
- **测试，** 按 `qa.level`，针对 Logic 和 Integration 故事：
  - `minimal`："不要为此故事编写测试文件——在
    `qa.level: minimal` 下测试证据被豁免。" 要明确说出来：对 agent 而言，省略一行与
    忘记一行看起来一样。
  - `standard`："随代码在 [path] 编写测试。每个验收标准
    至少需要一个测试函数。" 按引擎的命名规则见
    `.claude/rules/test-standards.md`。不使用随机种子、不依赖时间的
    断言、不进行外部 I/O。
  - `full`：同上，并加上 "每个标准都必须覆盖：`/story-done` 会在
    任何未测试的标准上阻塞。"
- **输出：** 创建或更改的文件、编写的测试函数、任何
  问题或阻塞、是否完成，以及它做出的每一个故事及其设计未说明的选择
  （一个值、一个时机、一种颜色、一个无人提及的情况、屏幕上的一个词），
  每项一行并注明位置。
- **边界：** 仅在解析出的代码根目录下写代码，仅在
  测试根目录下写测试。代码根目录未解析：不写任何内容并报告。不要触碰故事范围之外的
  任何文件：改为报告需求。公共 API 上要有文档注释。
  新的玩法值放入游戏的数据文件（grown game 中为 `data/config.json`，并在
  `data/config-notes.md` 中每项一行），绝不要作为字面量写在代码中。
  ADR 未涵盖的架构选择：报告计划，不要自行决定。
  不要为一次性使用编写辅助函数或抽象，不要为不可能发生的情况编写错误处理
  （仅在输入和数据文件边界处验证），并且使用通用逻辑，
  绝不要为让测试通过而特判某个值。

**向双方读者说明简报省略了什么。** Phase 2 发现缺失的输入
（TR 注册表、ADR、清单）会被省略：告诉 agent "未传入 [input]——它在此层级不存在；
不要去寻找它"，并在分派前向用户说明一行：
`Briefing omits: [inputs] — implementing against the acceptance criteria and the [GDD | brief].`

**然后在程序员报告后，将引擎检查交给专家。** 简报：对照
`docs/engine-reference/<engine>/`，检查更改的文件中在 [engine + version] 中错误或已变更的
引擎 API 使用；返回文件、行、问题、修复的列表；不做任何编辑。破坏某个标准的问题
退回给程序员一次；其余问题写入摘要。

## Phase 6: 检查结果

**agent 完成了吗？** 它提前停止、触及限制，或其报告在任务中途结束：
故事为 **INCOMPLETE**。将其作为标题说明，列出已存在的内容，
指出损坏之处，提出恢复 agent。绝不要在其上打印 "Implementation Complete"，
并保持状态不变。

**它写的是它所说的吗？** 首先验证产物：agent 报告点名的文件若不在磁盘上，
无论报告多么流畅，都算失败步骤：恢复 agent 并点名缺失的
文件。报告为 BLOCKED、错误或 "cannot complete"：立即说明，不要越过其阻塞之处，
并给出部分报告
（`.claude/docs/error-recovery-protocol.md`）。范围过大：用
`/create-stories` 拆分它。ADR 与故事不一致：报告冲突；绝不要猜测。

**测试在那里吗？** 在 `qa.level: standard` 和 `full` 下，对于 Logic 或 Integration
故事，在 Test Evidence 路径查找文件。缺失：若该类型在 `gate_level` 行上为 BLOCKING
级别，标记 "story unverifiable — test required before
`/story-done`"；若为 ADVISORY，则作为建议注明。在 `minimal` 下
无需检查：测试被豁免。

**它能解析吗？** 运行其退出码能回答此问题的检查，并报告
命令、退出码和任何错误行：

- **Godot：** 先运行一次 `godot --headless --path . --import`，然后
  `godot --headless --path . -s res://.claude/scripts/godot-parse-check.gd -- res://<each changed .gd>`。
  退出码 1 表示某个脚本未加载；其 `PARSE FAIL:` 行会点名它。绝不要使用
  `--check-only`，且仅 `--import` 不是解析检查。可执行文件是
  `commands.test` 在其文件名表明为 godot 时指定的那个（诸如 `bash
  run-tests.sh` 的包装脚本不是编辑器），否则为 `engine.path`，否则为 `godot`。绝不要在磁盘上搜索
  它：当三者都无法运行时，检查为未验证。
- **Unity、Unreal：** 阅读 `references/engine-checks.md`。
- **Web：** 只要 `package.json` 有 `smoke` 脚本，就运行游戏自身的 smoke 脚本：
  `npm run smoke`，每个故事之后都要运行，grown game 也一样。脚手架的是
  类型检查（`tsc --noEmit`）和单文件构建，然后在其上运行 Playwright 的
  `@boot` 测试。`error TS` 行会点名无法编译的文件；`@boot` 失败
  意味着页面未启动。仅 `npm run build:single`（same-seed run 的第一步）不是此检查：
  它不显示页面是否启动。绝不要用 `commands.run`：它是开发服务器且永不退出。没有
  `node_modules/`：`parse NOT VERIFIED — npm ci has not run`。没有 `smoke` 脚本（
  已有项目，`/setup-engine web`）：用其 `commands.smoke`，否则用其构建，
  它显示代码可编译，但不显示页面是否启动。
- **没有引擎可执行文件：** `parse NOT VERIFIED — engine binary not available`。
  绝不要通过阅读代码推断它能解析。

**运行并观察**（`.claude/docs/run-and-observe.md`）。对于每个玩家
可见的故事（每个 Visual/Feel 和 UI 故事，以及任何其他有界面的故事）：直接启动到
故事触及的场景，将截图直接捕获到
`production/qa/evidence/[story-slug]/`（`[story-slug]` 是故事文件名
去掉 `.md`；先 `mkdir -p` 该文件夹），用
`bash .claude/scripts/review-receipts.sh hash <each changed file> > production/qa/evidence/[story-slug]/stamp.txt`
为其打戳记，然后打开图像并与标准比较。在 `qa.level:
minimal` 下不豁免。只报告一行，纯文本以 `Run result:` 开头（不要加粗：
`/story-done` 按原样读取它）：

- `Run result: OBSERVED — <what was on screen>`，附保留路径；
- `Run result: NOT VERIFIED — <reason>`（无引擎、未捕获任何内容）；在
  默认 gate 级别下，这会在 `/story-done` 处阻塞 Visual/Feel 或 UI 故事；
- `Run result: N/A — <reason>`，用于没有可观察内容的故事；原因说明
  为何没有（`/story-done` 不接受 "it's a Logic story"）。

Visual/Feel 标准中只有手感部分（时机、重量）DEFERRED 到
`/team-qa`：静态图无法显示它。

**grown game：same-seed run。** 从 one-shot 成长而来的游戏有一个文件夹
`production/qa/evidence/grow-<name>/`，其中有一个 `replay.args` 文件：grow 步骤
用相同输入从一个种子播放游戏并保留了该次运行。每个故事之后，无论
其类型如何，且在解析检查的 `npm run smoke` 之后，再次播放它：`npm run build:single`，然后
`bash .claude/scripts/one-shot-grow.sh replay <name> --as story`。它以相同方式播放构建后的游戏，
截图（该文件夹中的 `story.png`）并将运行与
用户上次接受的那次比较（其 `against` 行：`accepted`，否则为 grow 步骤的
`reference`）。将 `story.png` 与该次运行的截图（`accepted.png` 或
`reference.png`）并排打开，然后报告一行，纯文本以 `Same-seed run:` 开头：

- **`match yes`：** `Same-seed run: SAME — nothing broke`，附截图路径。
- **`match no`：** 故事改变了游戏的玩法。在任何
  自动化模式下都绝不要忽略它：用平实的语言向用户展示 `no` 行及其下方的 `was` 行
  所说的内容（一个场景、一个值、屏幕），附上两张截图，并提问："此故事
  改变了 same-seed run：[what changed]。这是故事的本意吗？" 选项：是，这是本意——后续故事将与此运行比较 / 否——有东西坏了，保持故事未关闭。是：`bash .claude/scripts/one-shot-grow.sh accept <name>`，然后
  `Same-seed run: CHANGED, accepted — [what changed]`。否：`Same-seed run: CHANGED, not
  accepted — [what changed]`，且故事为 INCOMPLETE，直到修复。
- **`errors` 行高于 0** 且被比较的运行没有该错误，也是一种变化：以
  相同方式提问。
- **`not_assessed`，或 `match not_assessed`：** `Same-seed run: NOT ASSESSED — [its
  reason]`；若有截图仍要打开它。

没有这样的文件夹：游戏不是 grown game，且没有 `Same-seed run:` 行。

此技能预先批准 PATH 上的 `godot`，以及在 Web 上的 `npm run smoke`、
`npm run build:single`、`page-shot.sh` 和 same-seed run。通过 `engine.path` 或
`commands.test` 指定的可执行文件运行引擎需要先提问：用户批准一次，或
将 `Bash(<that executable> *)` 添加到 `.claude/settings.local.json`。

## Phase 7: 摘要、文件、检查点

```
## Implementation Complete: [title]

**Files changed**:
- `[code root path]` — created / modified ([what])
- `[test path]` — [N] test functions
**Test evidence**: waived at `qa.level: minimal` — no test was required or written   (Logic/Integration at minimal, instead of the test line)
**Verification**: [command] — [exit code and result | parse NOT VERIFIED — <reason>]

**Acceptance criteria**:
- [x] [criterion] — [file:function | test name | OBSERVED in <image path>]
- [ ] [criterion] — DEFERRED: feel, needs a playtest
**Deviations**: [None | files outside scope, an accepted dependency or version risk]
**Engine risks**: [None | the specialist's findings]
**Blockers**: [None | each]
**Own calls**: [None | each choice the story and its design did not make, with where it is: `/story-done` asks you to keep or change each]
```

在 `qa.level: standard` 和 `full` 下，添加："在 `/story-done` 之前运行你的测试套件并确认新
测试通过：它检查测试文件是否存在，但不运行任何东西。" 在 `minimal` 下省略此项：
没有测试可运行。对于没有保留图像的 Visual/Feel
或 UI 故事，添加："在 `/story-done` 之前，需要在
`production/qa/evidence/[story-slug]/` 下保留截图"（并且，对于
Visual/Feel，还需 `production/qa/evidence/[story-slug]-evidence.md` 中的签核）。

**`## Files`。** 按 Phase 3 提问所述，用更改的代码和测试文件列表替换该章节的正文，
每行一个：
`bash .claude/scripts/md-section.sh replace <story> "Files"`，列表通过 stdin 传入。
若故事没有此章节：用文件编辑在其末尾添加 `## Files` 和列表，
绝不要用 shell 命令（shell 写入会跳过项目的写入检查）。若 Phase 3 提问被拒绝，
则跳过此项。

**检查点**，在任何结果下都要写。将块通过管道传给
`bash .claude/scripts/session-state.sh checkpoint`，它会替换旧的检查点：

```
**Updated:** [date]
**Branch:** `[current git branch]`
**Current task:** /dev-story — [story path] ([title])
**Next step:** [the Next step below]
**Blocked on:** [nothing, or the blocker]
**Files in progress:** [changed files, comma-separated]
**Run result:** [OBSERVED — … | NOT VERIFIED — … | N/A — …, as in the closing block: /story-done reads it here]
**Same-seed run:** [a grown game only: SAME — … | CHANGED, accepted — … | CHANGED, not accepted — … | NOT ASSESSED — …]
**Own calls:** [the programmer's calls beyond the design, or none]
**Open questions:** [none, or one line each]
```

**本次运行的最终回复以此块结尾**，这是唯一打印 `Run result:` 行的位置：
不要在回复的其他任何地方打印它。Next step 依据你在 Phase 1 中声明的层级（`workflow` 行，
而非 `rigor` 或 `qa.level`）。Next step：在 `minimal` 下，`/story-done [path]`。在 `standard` 和 `full` 下，
`/code-review [files]`，然后 `/story-done [path]`。INCOMPLETE：`/dev-story [path]`
以恢复。same-seed run 已改变且未被接受也是 INCOMPLETE：修复后运行 `/dev-story [path]`。
BLOCKED：解除阻塞的操作（`/architecture-decision accept
ADR-NNNN`、要完成的依赖、要审查的 diff）。

```
Story: [path] — [Implemented | INCOMPLETE — <breakage> | BLOCKED — <reason>]
Run result: [OBSERVED — … | NOT VERIFIED — … | N/A — …]
Same-seed run: [a grown game only, as in Phase 6]
Next step: [Implemented, Tier: workflow minimal → /story-done [path] | Implemented, Tier: workflow standard or full → /code-review [changed files], then /story-done [path] | INCOMPLETE → /dev-story [path] to resume | BLOCKED → the unblocking action]
```
