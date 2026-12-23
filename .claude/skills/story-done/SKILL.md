---
name: story-done
description: "Closes a finished story: verifies each acceptance criterion, checks for design or ADR deviations and updates its status. Use when the user says a story is done, finished or ready to close."
argument-hint: "[story-file-path] [--review full|lean|solo]"
user-invocable: true
disable-model-invocation: true
allowed-tools: Read, Glob, Grep, Write, Edit, AskUserQuestion, Agent, Bash(bash "*/.claude/skills/story-done/../../hooks/yaml-helper.sh" resolve_config *), Bash(bash .claude/scripts/story-facts.sh *), Bash(bash .claude/scripts/story-status.sh*), Bash(bash .claude/scripts/adr-status.sh *), Bash(bash .claude/scripts/md-section.sh *), Bash(bash .claude/scripts/review-receipts.sh check *), Bash(bash .claude/scripts/session-state.sh *), Bash(git status --porcelain*), Bash(git add -- *), Bash(git commit -m *)
model: sonnet
---

!`bash "${CLAUDE_SKILL_DIR}/../../hooks/yaml-helper.sh" resolve_config --keys review_mode,review_gate,automation,automation_always_ask,workflow,qa.level,gate_level,system_overrides`

以上为解析结果——直接使用；`--review` 会覆盖 `review_mode`。若没有输出块 →
使用 `.claude/docs/config-resolution.md` 中的默认值。

使用提问工具提问。若没有提问工具，则将选项编号列出并结束本轮以等待回答。被跳过或关闭的问题不算回答：请用纯文本再次提问。

# Story Done

关闭一个已完成的故事。每条验收标准都会对照证据进行检查，与 GDD、ADR 以及故事自身范围的偏差会作为事实报告，并且只有在用户回答“是”时才将故事标记为 Complete。

**写入（在用户回答“是”之后）：** 故事文件（`Status`、`Last Updated`、一个 `## Completion Notes` 章节）及其 `production/sprint-status.yaml` 条目；仅当用户选择该选项时才写入 `docs/tech-debt-register.md`；在 `minimal` 下，写入 brief 中该故事完成的 Features 行；写入该故事在其 `EPIC.md` 中的行。关闭问题会列出它将更改的每个文件。无论结论如何，每次运行结束时都会写入会话检查点。
**下一步：** 下一个故事（Phase 8）。`/dev-story` 和 `/story-done` 仅在用户亲自输入时才会启动，因此绝不要将其作为选项提供：请将其作为一行待输入的命令打印出来。

提问遵循 `.claude/docs/automation-modes.md`（collaborative 始终提问，guided 在重大选择时提问，autonomous 记录并继续；`automation_always_ask` 类别始终提问）。

检查清单（复制它并在进行时逐项勾选）：

```
- [ ] Phase 1: story found, facts and settings read
- [ ] Phase 2: what the story is checked against, loaded for its tier
- [ ] Phase 3: each criterion verified, traceability table built
- [ ] Phase 4: test evidence and run result checked
- [ ] Phase 5: deviations and scope checked; the AI's own calls kept or changed by the person
- [ ] Phase 6: review gates run, or their skip noted
- [ ] Phase 7: report and verdict shown; close asked
- [ ] Phase 8: next story named, checkpoint written, closing block printed
```

## Phase 1：故事及其设置

**哪个故事。** 技能名称之后输入的文本，去掉任何 `--review <mode>` 对，即为故事路径。若未输入任何内容：

1. `production/session-state/active.md` 中的检查点：当其 **Current task** 行指明某个故事时，使用该故事。
2. 否则使用进行中的故事：`bash .claude/scripts/story-facts.sh --all`，状态为 `IN_REVIEW` 或 `IN_PROGRESS` 的行。若有多个：询问“我们要关闭哪个故事？”，每个故事一个选项。
3. 若没有：询问路径。当 `production/epics/` 中完全没有故事文件时，停止：
   “在 `production/epics/` 中未找到故事——运行 `/create-stories [epic-slug]` 来创建它们（在 `standard` 和 `full` 下，如果还没有 epic，请先运行 `/create-epics`）。”

**其事实。** `bash .claude/scripts/story-facts.sh <story-path>` 给出状态、类型、层级、TR-ID、ADR、标准数量、测试证据状态和依赖关系。然后完整阅读故事：标准文本、Test Evidence 路径、`## Files`、Out of Scope。

**层级。** 故事所属系统的 `workflow`，以其 `GDD:` 路径的 GDD 文件名主干为键（`design/gdd/<stem>.md` → `<stem>`；仅当没有 GDD 路径时才使用其 TR-ID 的 `[system]`）：若存在该系统的 `system_overrides` 行则使用它，否则使用项目值。

**`qa.level` 要求什么**（`.claude/docs/coding-standards.md` 中的证据行）。从上面的 `qa.level` 行取值，绝不从 `workflow` 或 `rigor` 取值：两者是分开设置的，因此 `workflow: minimal` 搭配 `qa.level: standard` 仍然要求 Logic 故事的单元测试。

| 检查 | `qa.level: minimal` | `qa.level: standard` | `qa.level: full` |
|---|---|---|---|
| Logic、Integration 测试 | 豁免 | 必需 | 必需 |
| Config/Data 冒烟报告 | 豁免 | 必需，默认建议性 | 必需，默认**阻断** |
| Visual/Feel、UI 保留截图 | 必需 | 必需 | 必需 |
| 未测试标准（Phase 3） | 从不升级 | 超过一半则阻断 | **任何**都阻断 |

外观从不豁免：Visual/Feel 或 UI 故事在每个级别都需要其截图。各类型的**门控级别**为上面的 `gate_level` 行。在 `full` 下，Config/Data 默认值（`config=advisory(default…)`）变为阻断；显式的 `testing.strict.config: false` 仍使其为建议性。

## Phase 2：故事对照什么进行检查

按层级进行。按章节阅读每份文档，绝不整篇阅读。

- **`full`：** 每个 TR-ID 的当前需求文本：在 `docs/architecture/tr-registry.yaml` 中，匹配 `id: <TR-ID>\s*$` 的行及其下方的条目文本（锚点可防止 `TR-combat-001` 匹配到 `TR-combat-0010`；`\s*` 可处理 Windows 行尾）。绝不使用故事中引用的文本；GDD 的 Acceptance Criteria 和 Detailed Design（`bash .claude/scripts/md-section.sh extract design/gdd/<file>.md "Acceptance Criteria"`，然后对 `"Detailed Design"` 执行相同操作；退出码 3：尝试 `"Detailed Rules"`，这是设计标准中同一章节的名称）；每个 ADR 的状态用 `bash .claude/scripts/adr-status.sh <ADR ids>` 获取，然后读取其 Decision 和 Consequences 章节。
- **`standard`：** 相同的 GDD 章节；仅对关键 ADR 读取 ADR 章节（`adr-status.sh` 的 layer 列为 Foundation，或没有 layer）。
- **`minimal`：** 无。故事的验收标准就是规范。

在每个层级，当 `docs/architecture/control-manifest.md` 存在时，记录其 `Manifest Version` 行。

## Phase 3：验证每条标准

依次处理每条验收标准：

- **通过查看检查：** 标准所指的文件存在；标准所指的测试文件存在（报告“测试文件存在”，绝不报告“测试通过”：此处不会运行它）；游戏玩法代码中本应位于数据文件的数字字面量；代码根目录中本应位于本地化文件的面向玩家的字符串（按 `.claude/docs/code-root-resolution.md` 解析根目录；无法解析时，报告 `NOT ASSESSED — code root unresolved`，绝不报告零命中）。
- **询问：** 行为（“玩家在……时受到伤害”）、手感和性能标准。绝不通过阅读代码将其中任何一项标记为通过：代码说明应该发生什么，而不是构建实际做了什么。每次询问最多四项：“[标准]是否成立？”选项：是——通过 / 否——失败 / 我玩的时候会检查 / 尚未测试。`我玩的时候会检查` 是 `DEFERRED — requires playtest session`：它不阻断。`尚未测试` 是 UNTESTED，并且至少将结论保持在 NOT ASSESSED，直到有人检查它。在已成长（grown）的游戏中，同种子运行的截图清楚显示的标准属于屏幕上可见（见下文），不询问：`production/qa/evidence/grow-<name>/` 中的 `story.png`，或 `/dev-story` 的 OBSERVED 行所指的图像，前提是你已打开它。
- **屏幕上可见：** 关于可见事物的标准由 `production/qa/evidence/[story-slug]/` 下的保留图像覆盖（`[story-slug]`：故事文件名去掉 `.md`），前提是你已打开它并在其中看到了该标准。
  绝不描述你未打开过的图像；检查点的 `Run result: OBSERVED — <text>` 是 `/dev-story` 的描述，应作为其描述引用。
- **需要完整试玩：** `DEFERRED — requires playtest session`。它不阻断。

然后将每条标准映射到覆盖它的内容：测试根目录下的测试、“是——通过”，或保留图像。

```
| Criterion | Covered by | Status |
|-----------|------------|--------|
| AC-1: [text] | tests/unit/[system]/[file]::[test] | COVERED |
| AC-2: [text] | production/qa/evidence/[slug]/01-[what].png | COVERED |
| AC-3: [text] | — | UNTESTED |
```

未测试标准按 Phase 1 表格升级：线上方为阻断；线下方为建议性，在 Completion Notes 中列为“Untested criteria: [AC-N list]”。

## Phase 4：测试证据和运行结果

按故事类型，在 Phase 1 的门控级别下进行。跳过 `qa.level` 豁免的检查，并说明：`Test evidence: waived at qa.level minimal`。

- **Logic：** 故事 Test Evidence 章节中的确切路径，否则在 `tests/unit/[system]/` 下的任意位置。
- **Integration：** 在 `tests/integration/[system]/` 下的相同内容，否则在 `production/qa/playtests/` 中指明此故事的试玩记录（`/playtest-report` 会写入那里）。
- **UI：** UI 故事由每个涉及屏幕的保留截图满足，位于 `production/qa/evidence/` 下。无需证据文档或签核。
- **Visual/Feel：** 截图，并且 Visual/Feel 故事还需要签核：`production/qa/evidence/[story-slug]-evidence.md`，其中每个签核行均为 `[x] Approved`（一个人可以签署所有角色）。
- **Config/Data：** 一份 `production/qa/smoke-*.md` 报告；若没有：“未找到冒烟检查报告。运行 `/smoke-check`。”
- **No Type：** 建议性：“未声明 Story Type。请在故事头部添加 `Type:`。”

缺失项在门控级别下是一个缺口：BLOCKING 会阻止 COMPLETE，ADVISORY 会写入备注。说明缺失了什么以及它应放在哪里。旁边没有图像的证据文档不算证据：描述性的检查只是断言。

**证据是否比其代码更旧？** 对于保留图像，运行 `bash .claude/scripts/review-receipts.sh check production/qa/evidence/[story-slug]/stamp.txt`。每个 `CHANGED:` 或 `GONE:` 文件：“[file] 在证据捕获后发生了更改——请重新捕获。”`RECEIPT: NONE`：“没有时间戳——无法判断证据是否比代码更旧”。报告这些行；它们绝不改变结论。

**运行结果，所有其他类型。** 从 `/dev-story` 检查点（仅当其 **Current task** 指明此故事时）或故事的 Completion Notes 中获取 `Run result:` 行。`OBSERVED` 带路径：记录它。`N/A — <reason>`：仅接受说明为什么没有任何可观察内容的理由（“这是一个 Logic 故事”不算）。在标准指明屏幕上某物的故事上出现 `NOT VERIFIED`：在门控级别下是一个缺口。没有该行：建议性，“确认构建已启动并被查看过”。用户对屏幕上的标准回答“是——通过”但没有保留图像，这是断言而非观察：在门控级别下是一个缺口。

**已成长游戏的同种子运行，所有故事类型。** 当 `production/qa/evidence/grow-<name>/replay.args` 存在时，从同一检查点或 Completion Notes 中获取 `Same-seed run:` 行。`SAME` 或 `CHANGED, accepted`：记录它。`CHANGED, not accepted`：在所有模式下均为 BLOCKING，“此故事改变了游戏的玩法方式，且该更改未被接受：修复它，然后 `/dev-story [path]` 再次播放该运行”。没有该行：NOT ASSESSED，“此故事之后未播放同种子运行：`/dev-story [path]` 会播放它”。`NOT ASSESSED — <reason>`：建议性，并附上原因。

## Phase 5：偏差和范围

按层级运行（`minimal` 跳过 1 和 3）：

1. **GDD 规则**（`full`；`standard` 针对其必需章节）：在更改的文件中搜索当前 GDD 文本和 TR 需求使用的名称。
2. **Manifest：** 故事的 `Manifest Version` 比 manifest 的旧：ADVISORY，“针对 manifest v[story] 编写；当前为 v[current]——运行 `/story-readiness` 检查”。没有 manifest：跳过。故事中的 `Manifest-Note:` 行按原样带入偏差。
3. **ADR 约束**（`full`；`standard` 针对关键 ADR）：搜索 ADR 的 Decision 或 manifest 禁止的模式。
4. **硬编码值**，在更改的文件中。
5. **范围：** 故事在 `## Files` 下列出的文件与更改的代码和测试文件（`git status --porcelain`）对比。列表未指明的更改文件为 OUT OF SCOPE。排除同一 epic 中某个 `Complete` 故事在其 `## Files` 下列出的文件：那是该故事的工作，尚未提交。没有 `## Files` 章节的故事：当其 Current task 指明此故事时，使用检查点的 **Files in progress**；否则报告 `Scope: NOT ASSESSED — the story lists no files`。干净的工作树：报告 `Scope: not checked — no uncommitted changes to compare`。

每个偏差为 **BLOCKING**（与 GDD 或 ADR 矛盾）、**ADVISORY**（有漂移但工作方式相同；由用户决定）或 **OUT OF SCOPE**（供知悉）。将它们作为事实陈述；由用户判断。

**AI 自己的决定。** 构建故事意味着选择其设计从未说明的内容：一个值、一个时机、一种颜色、在无人命名的情形下会发生什么、屏幕上的一个词。这些是 AI 的决定，不是人的决定，每个决定都会在故事关闭前展示。将故事更改的文件（`## Files` 列表，或 Scope 步骤的列表）与故事所依据的内容（其标准，以及 GDD 或 brief）并排阅读，并在检查点的 Current task 指明此故事时，从 `/dev-story` 检查点获取 `**Own calls:**` 行。列出每个玩家可能注意到、或后续故事必须与之保持一致、而上述内容均未说明的选择，每项一行平实描述并注明位置：“金币以每秒 70 个下落（`data/config.json`）；brief 未说明速度。”代码布局和命名不算决定。然后对每个决定提问，在所有自动化模式下，并在 Phase 6 之前等待回答：报告显示每个回答，没有回答的决定不会被保留。问题：“保留这个，还是更改它？”
选项：保留 / 更改——说明如何更改。多个决定可以共用一个问题，每个保留选项各占一个选项，其余用自由回答。

- **保留：** 在关闭时记录在故事上（关闭步骤 2）。
- **更改：** 一个 BLOCKING 项，“[call]：更改为 [用户的话]”。故事保持打开；`/dev-story [path]` 进行更改，下一次 `/story-done` 会再次列出这些决定。
- **未找到：** 说 `Own calls: none beyond the design`，并说明读取了什么。
- **没有可读取的更改文件**（未列出且工作树干净）：`Own calls: NOT ASSESSED — no changed files to read`，一个 NOT ASSESSED 项。

## Phase 6：审查门控

读取上面的 `review_gate` 行。

- **`skill-gates=skip`：** 不使用 agent。注明 `QL-TEST-COVERAGE skipped — [Solo | Lean] mode` 和 `LP-CODE-REVIEW skipped — [Solo | Lean] mode`。在 `lean` 模式下，询问：“你对已实现的文件运行了 `/code-review` 吗？”选项：是——它通过了，或带建议被批准 / 否——跳过此故事的审查 / 否——我会在 sprint 收尾前运行它。回答设置 Reviewed by。
- **`skill-gates=run`：** 读取 `references/review-gates.md` 和 `.claude/docs/director-gates.md`，并立即运行两个门控。若跳过，不要加载它。

**Reviewed by** 绝不为空：LP-CODE-REVIEW 运行时为 `lead-programmer`；lean 模式回答“是”时为 `/code-review (you said you ran it; not verified here)`；solo 模式下、任一“否”时，以及尚不存在实现文件时，为 `self, no independent review`。

## Phase 7：报告、结论和关闭

```markdown
## Story Done: [title]
**Story**: [path] · **Type**: [type] · **Date**: [today]

### Acceptance Criteria: [X/Y passing]
- [x] [criterion] — [how verified]
- [ ] [criterion] — FAILS: [reason]
- [?] [criterion] — DEFERRED: requires playtest

### Traceability
[the Phase 3 table]

### Test Evidence
**Required**: [what the type needs at this qa.level, or "waived at qa.level minimal"]
**Found**: [YES — path | NO — BLOCKING | NO — ADVISORY]
**Same-seed run**: [a grown game only: the line /dev-story gave, or NOT ASSESSED — not played after this story]

### Deviations
[NONE, or each: BLOCKING / ADVISORY / OUT OF SCOPE — description — reference]

### Own calls
[each call: kept | change to <the person's words> (BLOCKING) · or "none beyond the design" · or NOT ASSESSED — why]

### Review
**Reviewed by**: [value]

### Verdict: [COMPLETE | COMPLETE WITH NOTES | NOT ASSESSED | BLOCKED]
```

**结论，第一个匹配者胜出：**

1. **BLOCKED：** 某条标准失败，或存在 BLOCKING 缺口或偏差。
2. **NOT ASSESSED：** 某条标准无法评估：它未指明可观察的结果，用户回答“尚未测试”，审查门控返回 NOT ASSESSED 且其输入未提供，证据存在但无法读取，或判断偏差所依据的 GDD 或 ADR 缺失，或无法读取 AI 自己的决定。逐一说明并说明什么可以解决它。它优先于两种通过结论，且绝不掩盖失败。
3. **COMPLETE WITH NOTES：** 每条标准通过或为 DEFERRED，并列出建议性项。信息行不是建议性项：证据时间戳行、缺失的 sprint 文件以及运行结果绝不会将 COMPLETE 变为 COMPLETE WITH NOTES。
4. **COMPLETE：** 每条标准通过，没有任何建议性项。

**然后询问，在写入任何内容之前：** “你希望如何继续？”选项：关闭故事——标记为 Complete 并记录备注（推荐） / 关闭并将建议性偏差记录为技术债 / 暂不关闭——我会先修复问题 / 仍然关闭，接受这些偏差。在 BLOCKED 或 NOT ASSESSED 时，推荐“暂不关闭”并列出必须更改的内容。关闭此类故事是一个 `scope_changes` 决定：当 `automation_always_ask` 行列出它时，在每个自动化模式下都要询问，即使用户自己的请求导致了这一步。仅在明确选择关闭时才写入。

**关闭时：**

1. `bash .claude/scripts/md-section.sh set-field <story> Status Complete`，然后 `set-field <story> "Last Updated" <YYYY-MM-DD> --after Status`。
2. 在故事末尾添加，使用文件编辑，绝不使用 shell 命令（shell 写入会跳过项目的写入检查）：
   ```markdown
   ## Completion Notes
   **Completed**: [date]
   **Criteria**: [X/Y passing] ([deferred items])
   **Deviations**: [None, or the advisory ones]
   **Test Evidence**: [path, or "waived at qa.level minimal", or "none required"]
   **Reviewed by**: [value]
   **Same-seed run**: [a grown game only: the line as /dev-story gave it]

   ## Calls beyond the design
   - [each call the person kept, with where it is] · kept [date]
   ```
   若没有决定，该章节写为 `- none beyond the design`。
3. “关闭并记录为技术债”：读取 `references/tech-debt-row.md`，并为每个建议性偏差添加一行。
4. `production/sprint-status.yaml`，当它存在时：此故事的条目获得 `status: done` 和 `completed: [date]`，顶层 `updated` 获得今天的日期。关闭回答涵盖它。
5. 在 `workflow: minimal` 下，当故事的 Requirement 读作 `Brief MVP feature N` 且它是项目 N 中最后一个不为 `Complete` 的故事时，将 `design/game-brief.md` 中的该 Features 行设为 `[x]`；`deepen — <system>` 故事会勾选指明其系统的 Features 行（若存在）。brief 是 `/next-step`、`/create-stories` 和 `/cut` 读取的设计记录。
6. 关闭时，当 `production/epics/[epic-slug]/EPIC.md` 的 Stories 表列出此故事时，将其 Status 单元格设为 `Complete`。
7. 询问“提交此故事？（`feat: [story title]`）”，选项为 `是，提交` / `暂不`，在所有模式下，以便每个已关闭的故事都是用户可以回退到的点。若回答是，运行 git add -- [故事的 `## Files` 路径] [故事路径]（以及本次关闭更改的任何其他文件），然后 `git commit -m "feat: [story title] ([TR-ID])"`。绝不使用 `git add -A` 或 `.`：其他更改不包含在内。该“是”就是提交所需的指令。

**“暂不关闭”时：** 不更改任何故事文件。列出用户标记的内容。绝不自行修复失败的标准：报告它并询问如何处理。

## Phase 8：下一个故事、检查点、收尾

**下一个故事。** 当 `production/sprints/` 中没有 sprint 计划时（在 `workflow: minimal` 下始终如此）：在关闭后运行 `bash .claude/scripts/story-status.sh`，以便其中包含此故事的新状态。它按路线顺序打印未完成的故事；不要重新排序。第一个 `In Review` 故事是下一个（第一个 `IN_REVIEW` 行），否则第一个 `In Progress` 故事，否则第一个 `Ready` 或 `Not Started` 故事（`TODO`）：

```
### Next Up
**[Story NNN: title]** — [one line]
Run `/story-done [path]` to close it (In Review) — else `/dev-story [path]` to implement it.
```

当上面的 `workflow` 行读作 `minimal` 时，完全不打印 `/story-readiness` 行，甚至不作为选项：它不在该路径上。在 `workflow: standard` 或 `full` 下没有 sprint 计划时，添加“先运行 `/story-readiness [path]`。”

- 仅有 `COMPLETE N of N`：每个故事都已构建。提供：试玩构建并记录感觉不对的地方；用你自己的话说明接下来要添加什么，`/create-stories` 会将其添加到 brief 的 Features（经你同意）并创建其故事；或使用 `/project-settings` 提高 `modes.rigor`，如果游戏已超出其 brief。
- 仅剩 `BLOCKED`、`OTHER` 或 `NO_STATUS` 行：没有 Next Up，且构建顺序**未**完成。逐一列出每个故事及其阻碍、`Draft` 或 `no status`。
- 在此分支上绝不打印 Sprint Close-Out Sequence：没有 sprint。

有 sprint 计划时：读取 `references/sprint-next.md`。

**检查点**，在每个结论下，无论是否关闭。将该块通过管道传给 `bash .claude/scripts/session-state.sh checkpoint`，它会替换旧块：

```
**Updated:** [date]
**Branch:** `[current git branch]`
**Current task:** /story-done — [story path]: [verdict], [closed | left open]
**Next step:** [the Next Up command, or the fix the verdict named]
**Blocked on:** [nothing, or what blocked the verdict]
**Files in progress:** none
**Open questions:** [tech debt logged: N items, or none]
```

**本次运行的最后一条回复以此块结尾**（如果你之前已展示过，请重复它）：

```
Verdict: [COMPLETE | COMPLETE WITH NOTES | NOT ASSESSED | BLOCKED] — [story path]
Story: [closed — Status: Complete | left open — Status: [status]]
Review: [Reviewed by value; the gates' skip notes]
Next step: [/dev-story [path] | /story-done [path] | the fix | play the build]
```
