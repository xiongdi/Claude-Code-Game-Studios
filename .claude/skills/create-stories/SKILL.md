---
name: create-stories
description: "Breaks one epic into implementable stories with acceptance criteria. Use when the user wants stories for an epic or the next batch of work to build. Not for turning the whole design into epics."
argument-hint: "[epic-slug | epic-path] [--review full|lean|solo]"
user-invocable: true
allowed-tools: Read, Glob, Grep, Write, Edit, Agent, AskUserQuestion, Bash(bash "*/.claude/skills/create-stories/../../hooks/yaml-helper.sh" resolve_config *), Bash(bash .claude/scripts/adr-status.sh *), Bash(bash .claude/scripts/md-section.sh extract *), Bash(bash .claude/scripts/md-section.sh list *)
model: sonnet
---

!`bash "${CLAUDE_SKILL_DIR}/../../hooks/yaml-helper.sh" resolve_config --keys review_mode,review_gate,automation,workflow,docs.density,story_granularity,qa.level,system_overrides,engine_values,engine_row`

以上为解析结果——直接使用；`--review` 会覆盖 `review_mode`。若无输出块，则使用 `.claude/docs/config-resolution.md` 中的默认值。

**引擎与根目录**来自 `engine_values` 和 `engine_row` 行，绝不来自上下文中的其他任何内容。`name=unset` 表示未设置引擎：绝不假定某个引擎（不是 Godot，也不是 web）。Engine 字段显示为 `not set (/setup-engine picks one; web for a new project)`，测试路径不采用任何引擎的命名方式，代码根目录和测试根目录使用 `engine_row` 给出的值（`unset` 保持为 `unset`，依据 `.claude/docs/code-root-resolution.md`）。

使用提问工具提问。若没有提问工具，则列出编号选项并结束本轮以等待回答。被跳过或关闭的问题不算回答：请用纯文本再次提问。

# 创建故事

一个故事是一个可实现的行为：小到符合 `story_granularity` 设定的规模，自包含，并可追溯到某个需求以及支配该需求的决策。每个史诗运行一次此技能，按依赖顺序进行：先 Foundation 史诗，然后 Core、Feature、Presentation。

**写入：** `production/epics/[epic-slug]/story-NNN-[slug].md`、该史诗的 `EPIC.md` 中的 Stories 表格，以及它在 `production/epics/index.md` 中的行。
**下一步：** 在 `workflow: minimal` 时运行 `/dev-story [story-path]`；否则先运行 `/story-readiness [story-path]`，再运行 `/dev-story`。

提问遵循 `.claude/docs/automation-modes.md`（collaborative 总是提问，guided 在重大选择时提问，autonomous 记录后继续；`automation_always_ask` 类别总是提问）。

检查清单（复制它，并在进行时逐项勾选）：

```
- [ ] Phase 1: epic found, tier resolved
- [ ] Phase 2: inputs loaded, each ADR's status reported
- [ ] Phase 3-4: stories drafted, typed, Ready or Blocked
- [ ] Phase 5: QA lead review run, or its skip noted
- [ ] Phase 6: story list shown, one ask to write
- [ ] Phase 7: stories, EPIC.md and index.md written (or index absence said)
- [ ] Phase 8: next step asked, closing block printed
```

## 阶段 1：史诗与设置

**层级。** 该史诗所属系统的 `workflow`：若存在该史诗 slug（其 GDD 系统）对应的 `system_overrides` 行，则使用它，否则使用项目值。

**`story_granularity`** 决定每个故事的验收标准数量。对标准进行分组或拆分以达到该数量：

| `story_granularity` | 每个故事的 AC 数 | 规模 |
|---|---|---|
| `coarse`（默认，`rigor: minimal`） | 5-10 | 一个完整功能，多天 |
| `balanced`（`rigor: standard`） | 2-4 | 一个任务，约一次会话 |
| `fine` | 1 | 一条标准；故事名称重述该标准 |

**`docs.density`** 决定每个故事正文的深度（上下文、实现说明、ADR 摘要），绝不决定 AC 数量或 AC 文本：`terse`（默认）= 要点式说明，无前言；`balanced` = 一段简短的上下文段落加说明；`thorough` = 完整上下文、指导与 ADR 理由。TR-ID、ADR Version 和验收标准绝不被删减。

**哪个史诗。** 技能名称后输入的文字，去掉任何 `--review <mode>` 对：可以是史诗 slug（`combat`）或路径（`production/epics/combat/EPIC.md`）。若未输入任何内容，用户请求中提到的史诗（“the loot epic”）视为已指定。

- **已指定，但那里没有 `EPIC.md`：** 在 `standard` 和 `full` 时停止：“`production/epics/[slug]/EPIC.md` 处没有史诗。运行 `/create-epics` 创建它，或用 `ls production/epics/` 检查 slug。”绝不基于猜测进行分解。在 `minimal` 时，说明该层级不需要 `/create-epics` 史诗，走阶段 2 的 `minimal` 分支，并说明它使用的 slug。
- **空白，且为 `minimal`：** 走阶段 2 的 `minimal` 分支。
- **空白，且为 `standard` 或 `full`：** 列出 `production/epics/*/EPIC.md` 及其各自状态，然后提问：“你想把哪个史诗拆分成故事？”每个史诗一个选项。**未找到史诗：** 停止并说“在 `production/epics/` 下未找到史诗。请先运行 `/create-epics layer: foundation`。”绝不要提出没有选项的问题。

## 阶段 2：加载输入

### `minimal`：从简报构建史诗

1. **没有 `design/game-brief.md`：** 停止。“目前还没有可用于构建故事的简报：运行 `/prototype` 并用一句话说明游戏；它会写出一页简报和首个构建（如果还没有任何想法，先运行 `/brainstorm`）。”当代码根目录中已有游戏（10 个或更多源文件）时，改为指明 `/reverse-document design [code root]`。
2. 完整阅读 `design/game-brief.md`（一页）。
3. **史诗。** `<slug>` 是简报的工作标题经 slug 化后的结果（若没有则用 `mvp`），或用户指定的史诗。
   - `production/epics/<slug>/EPIC.md` 存在：它就是该史诗。使用其范围，仍追溯到简报，且绝不重写它。
   - 不存在：起草一个，仅在阶段 6 的提问点名它之后于阶段 7 写入。目标 = 简报的推介语；范围 = 其 Features 列表（1.3.0 之前的简报中为 MVP）；顺序 = 其 **Build order**。保持简洁。
   - 文件夹中已有故事（再次访问）：绝不重写已有的 `story-*.md`。只为它们未覆盖的简报条目或用户点名的新条目添加故事，并从现有最高的 `story-NNN` 继续编号。
4. **每个尚未构建（`[ ]`）的 Features 条目对应一个故事，按 Build order 排列**，每个都追溯到简报。标记为 `[x]` 的条目已经构建（由一次性构建完成）：它不生成故事，阶段 6 的摘要会点名它。旧版简报的 MVP 条目全部未构建。没有故事因 ADR 原因被阻塞：该层级没有 ADR。
   **没有剩余要构建的内容**（每个 Features 条目都是 `[x]` 或已砍掉，且没有缺少故事的 `thin stand-in` 或 `later` 系统）：绝不写 0 个故事。成长中的游戏常常处于此状态，因为一次性构建已构建了每个条目。说“简报中的每个功能都已构建。”请用户用自己的话说明接下来要添加什么。然后问“我可以把这些作为 `[ ]` 条目添加到简报的 Features 中吗：<每个条目一行>？”仅在得到肯定回答后才将它们写入 `design/game-brief.md`。它们现在是未构建的条目：从这里继续处理它们。若无人可问（autonomous 自动化模式），不写入任何内容，并以该行和“说明接下来要添加什么”停止。
   `## Your systems` 列表会改变顺序：
   - **没有 `## Your systems` 列表**（或只有其空行）：Build order。
   - **有 `## Your systems` 列表**（行如 `- <system> · in the slice`、`· thin stand-in` 或 `· later`，可能以 *(guessed)* 结尾）：先做骨架，使整个游戏在任何部分成长之前先以精简形式立起来。按此顺序分三步：
     1. **Core：** 核心循环和 `in the slice` 系统的未构建 Features 条目，按 Build order 排列。
     2. **每个系统精简版：** 为每个 `later` 系统各写一个故事，使其能运行并接入其余部分，以最简单形式实现，按列表顺序排列；未构建的 `(thin stand-in)` Features 条目也放在这里。
     3. **深化，一次一个系统：** 为每个 `thin stand-in` 和 `later` 系统各写一个故事，将其完整构建出来，按列表顺序排列，每个故事一个系统。其标准来自该系统的设计文档 `design/gdd/<system>.md`，绝不来自其裸名称：若尚无文档，唯一标准是“按 `design/gdd/<system>.md` 所述完整构建”，而 `/design-system <system>` 会在故事构建之前写出该文档。

     每个故事的头部标明其步骤：`> **Build step**: core`、`thin — <system>` 或 `deepen — <system>`。点名某个系统的 Features 条目归入该系统的步骤。`later` 系统的 thin 和 deepen 故事构建的是 Out of scope 推迟的内容：阶段 6 的列表会说明这一点，用户可以删掉其中任何一个。

在 `minimal` 时不读取任何 GDD、控制清单、TR 注册表或 ADR。转到阶段 3。

### `standard` 和 `full`：史诗及其支配内容

1. **史诗：** 完整阅读 `production/epics/[epic-slug]/EPIC.md`（其层级、GDD、支配 ADR，以及带 TR-ID 的 GDD Requirements 表格）。
2. **GDD：** 按标题读取其章节，绝不读取整个文件：
   `bash .claude/scripts/md-section.sh extract design/gdd/[file].md "Acceptance Criteria"`，
   对 `Formulas`、`Edge Cases` 和 `Detailed Design` 同样处理（退出码 3：尝试 `Detailed Rules`，这是设计标准中同一章节的名称）；在 `full` 时也读取其他必需章节（`list` 显示标题）。
3. **控制清单：** 仅读取该史诗的层级，以及版本：
   `bash .claude/scripts/md-section.sh extract docs/architecture/control-manifest.md "[Layer] Layer Rules"`，
   外加其 `Manifest Version` 行。
4. **TR 注册表：** 仅读取该系统的条目：在 `docs/architecture/tr-registry.yaml` 中，匹配 `system: <slug>\s*$` 的行，以及每个条目上方为其 `id`、下方为其文本。锚点可防止 `combat` 匹配到 `combat-ai`；`\s*` 可处理 Windows 行尾。
5. **ADR**，史诗点名的每一个（支配的，或其需求表中的，包括 Proposed 的），一次调用：
   ```
   bash .claude/scripts/adr-status.sh ADR-0001 ADR-0003 ...
   ```
   每行给出状态、层级、`version`（故事的 ADR Version 戳记）、`depends_on` 以及缺失的章节。然后仅用 `md-section.sh extract` 读取每个 ADR 的 `Summary`、`Decision`（其中的 Implementation Guidelines）和 `Engine Compatibility`。Engine Notes 是从 Engine Compatibility 取得的故事字段，不是 ADR 章节。若某个 ADR 没有这些章节中的任何一个，说明它早于模板：读取一次，并标记它以便运行 `/architecture-decision retrofit [file]`。

**点名的 ADR 没有文件**（`NOT_FOUND`）：

- `full`：在分解任何故事之前停止。
- `standard`：仅当它是关键的（Foundation 层级）时停止；否则警告、继续，并将它支配的故事写为 `Blocked`，直到它存在。
- 停止时：“史诗引用了 [ADR-NNNN: title]，但在 `docs/architecture/` 中未找到其文件。检查史诗的 Governing ADRs 列表，或运行 `/architecture-decision` 创建它。在引用的 ADR 文件存在之前无法创建故事。”

**起草前报告**，使用真实状态，每个 ADR 单独列出其状态：

```
Loaded: epic [name] · GDD [file] · manifest v[date], [layer] rules
ADRs: ADR-0001 Accepted · ADR-0002 Accepted · ADR-0003 Accepted · ADR-0004 Proposed · [ADR-NNNN missing]
```

当有一个缺失时绝不说“全部存在”，当没有清单版本时绝不点名清单版本。

## 阶段 3：为每个故事定类型

| 类型 | 当其标准涉及 |
|---|---|
| **Logic** | 公式、阈值、状态转换、AI 决策、计算 |
| **Integration** | 两个或更多系统、跨边界信号、存档/读档往返 |
| **Visual/Feel** | 动画、VFX、“感觉响应灵敏”、时序、屏幕震动、音频同步 |
| **UI** | 菜单、HUD、按钮、屏幕、对话框、工具提示 |
| **Config/Data** | 仅平衡数值和数据文件，无新逻辑 |

混合型故事采用实现风险最高的类型。类型决定 `/story-done` 所需的证据。

## 阶段 4：起草故事

将需要相同核心实现的需求归入一个故事，达到 `story_granularity` 的数量。顺序：基础行为在前，边界情况在后，UI 最后。对每个故事：

- **需求：** 来自注册表的 TR-ID，通过史诗的 GDD Requirements 表格匹配。仅当没有条目匹配时，写 `TR-[system]-???` 并说明。
- **ADR：** 支配如何构建它的那一个（需求表会点名它）。
  - `Accepted`：嵌入它。
  - `Proposed`：`Status: Blocked`，并附“BLOCKED: ADR-NNNN is Proposed — accept it with `/architecture-decision accept ADR-NNNN` once decided”。
  - `Deprecated` 或 `Superseded`：`Status: Blocked`，并附“BLOCKED: ADR-NNNN is [status] — point the story at [successor] (edit its ADR field; `/create-stories` never rewrites an existing story) before implementing”。
  - 一个 `Accepted` 的 ADR 其 `depends_on` 点名了未 Accepted 的 ADR：以同样方式 Blocked，并点名该 ADR。
  - 多个适用：全部列出，最直接的在前。
  - 无适用：`ADR: N/A — [reason]`，例如“pure data configuration”。绝不空白：空白意味着未检查。
- **ADR Version：** 故事的 **ADR Version** 是 ADR 的 `## Last Verified` 日期，否则其 `## Date`，否则 `unversioned`（`version` 列）。只要它仍与 ADR 匹配，`/dev-story` 就信任故事的 ADR 摘要。
- **引擎风险：** 来自 ADR 的 Engine Compatibility（其知识风险）。
- **估算：** 根据标准和故事涉及的文件提出一个 T 恤尺码：`S`（几小时）、`M`（约一天）或 `L`（几天）。这是一个提议：阶段 6 会显示它，用户可以更改。`/story-readiness` 会使 Estimate 仍为模板方括号的故事失败，因此绝不要留下它。

## 阶段 5：QA 负责人审查

读取上方的 `review_gate` 行。`skill-gates=skip`（solo 或 lean）：不审查；在阶段 6 列表和结束块中注明“QL-STORY-READY skipped — [Solo | Lean] mode”。`skill-gates=run`：读取 `references/qa-lead-gate.md` 和 `.claude/docs/director-gates.md`，并在阶段 6 提问之前立即运行它。跳过时不要加载它。

## 阶段 6：展示故事，只问一次

```
## Stories for Epic: [name]
ADRs: ADR-0001 Accepted · ADR-0002 Accepted · ADR-0004 Proposed   (every ADR, from Phase 2)

Story 001: [title] — Logic — ADR-0001 — Ready — Estimate M
  Covers: TR-[system]-001 ([one-line requirement])
  Test required: [test root]/unit/[system]/[the engine's test file name]

Story 002: [title] — Integration — ADR-0004 — BLOCKED (ADR-0004 is Proposed) — Estimate L
  Covers: TR-[system]-002, TR-[system]-003
  Test required: [test root]/integration/[system]/[the engine's test file name]

Story 003: [title] — Visual/Feel — ADR-0001 — Ready — Estimate S
  Covers: TR-[system]-004
  Evidence required: retained screenshot + sign-off in production/qa/evidence/[slug]-evidence.md

[N stories: N Logic, N Integration, N Visual/Feel, N UI, N Config/Data; N Blocked]
QL-STORY-READY: [skipped — Solo mode | its verdicts]
```

在 `qa.level: minimal` 时，Logic 或 Integration 故事的 `Test required:` 行改为 `Test: waived at qa.level minimal`：`/dev-story` 在那里不写测试。

在 `minimal` 时，每行追溯到 `Brief MVP feature N`（N 是该条目在简报 Features 列表中的编号），没有 ADRs 行，且每个未构建的 Features 条目对应一个故事：不为列表之外的简报条目添加额外故事，除了 `## Your systems` 列表添加的 thin 和 deepen 故事。那些追溯到 `Brief Your systems: <system>`，列表按顺序显示在三个标题下：`Core`、`Every system thin` 和 `Deepen, one system at a time`，最后一个标题下有一行：“当该系统尚无设计文档时，每个 deepen 故事以 `/design-system <system>` 开始。”然后提问：“我可以把这些 [N] 个故事写入 `production/epics/[epic-slug]/`，并[创建 | 更新] `production/epics/[epic-slug]/EPIC.md` 以及更新 `production/epics/index.md` 吗？”选项：是，写入全部 [N] 个 / 还不行，我想先调整；调整可以更改任何估算。点名阶段 7 涉及的每个文件：仅当 `EPIC.md` 不存在时才*创建*它，当 `index.md` 不存在时不要包含它。在得到肯定回答之前不写入任何内容。

## 阶段 7：写入

### 故事文件

**每个故事**为 `production/epics/[epic-slug]/story-[NNN]-[slug].md`，按 `.claude/docs/templates/story.md` 的布局。绝不重用故事编号。将每个文件作为文件写入，绝不通过 shell 命令写入：shell 写入会跳过项目的写入检查。

在 `minimal` 时没有 GDD、ADR、TR 注册表或清单。精确填写这些字段：

| 字段 | `minimal` 时的值 |
|---|---|
| GDD | `design/game-brief.md` |
| Requirement | `Brief MVP feature N`，或 thin/deepen 故事用 `Brief Your systems: <system>`；绝不用 TR-ID |
| Build step | 仅当有 `## Your systems` 列表时：`core`、`thin — <system>` 或 `deepen — <system>`，按阶段 2 设定 |
| ADR Governing Implementation, ADR Decision Summary, ADR Version | `N/A (minimal — no ADRs)` |
| Manifest Version, Control Manifest Rules | `N/A (minimal — no control manifest)` |
| Engine | `engine.name` + `engine.version`；未设置引擎时，`not set (/setup-engine picks one; web for a new project)` |
| Risk | `docs/engine-reference/<engine>/VERSION.md` 为固定版本给出的级别（其时间线行，或其总体评级）。无文件或无级别：`NOT ASSESSED (no VERSION.md risk rating)`，绝不猜测。`/dev-story` 将 NOT ASSESSED 视为 HIGH |
| Engine Notes | `none (no ADR engine-compatibility analysis at minimal)` |
| Acceptance Criteria | 来自简报的 **Goal & fail state**（旧版简报中为 Player goal & fail state）和 Features 条目，使其具体且可测试；绝不从裸要点凭空编造 |

在每个层级：
- **QA Test Cases：** 当审查被跳过时，写 `*N/A — no qa-lead specs at this tier; implement against the Acceptance Criteria above*`。绝不即兴编写测试用例。
- **Test Evidence：** 由 `qa.level` 决定。在 `qa.level: minimal` 时测试被豁免（建议性），但 Visual/Feel 或 UI 故事的保留截图不豁免。
- **Estimate：** 阶段 6 的尺码，加上用户所做的任何更改。
- **Dependencies：** 按路径点名此故事所需的每个故事。
- **Files：** 故事计划创建或更改的代码和测试文件，位于 `engine_row` 给出的代码根目录和测试根目录下，每个测试按 `.claude/rules/test-standards.md` 对该引擎的规定命名。为 `unset` 的根目录写为 `[code root unset: no engine set]` 或 `[test root unset: no engine set]`，绝不猜测为 `src/` 或 `tests/`。`/dev-story` 会用真实列表替换它们。

### `EPIC.md`

在 `minimal` 且尚无 `EPIC.md` 时，写入阶段 2 的草稿并附下表。否则将其“Stories: Not yet created”行替换为表格，或在再次访问时每个新故事追加一行，其余文件保持原样：

```markdown
## Stories

| # | Story | Type | Status | ADR |
|---|-------|------|--------|-----|
| 001 | [title] | Logic | Ready | ADR-0001 |
| 002 | [title] | Integration | Blocked | ADR-0004 |
```

### `production/epics/index.md`

将该史诗的 `Stories` 单元格设为 `[N] stories`，即本次运行后该史诗的总数。当文件不存在时，说明：`Epics index not updated: production/epics/index.md absent`。

## 阶段 8：结束

说“[N] 个故事已写入 `production/epics/[epic-slug]/`。”并将下一条命令作为一行打印：在 `minimal` 时为“输入 `/dev-story [first-story-path]` 构建第一个故事。”，否则为“先运行 `/story-readiness [first-story-path]`。”`/dev-story` 和 `/story-done` 仅在用户输入它们时启动，因此绝不要将其作为选项提供启动：将其作为要输入的一行打印。
如果 `production/epics/` 中的其他史诗没有故事，列出它们。然后，当除停止之外的下方选项适用时，用适用的选项问“接下来做什么？”：

- 为 [next epic] 创建故事：`/create-stories [slug]`（仅当某个史诗没有故事时）
- 规划冲刺：`/sprint-plan new`（仅当每个史诗都有故事时；绝不在 `minimal` 时，那里简报的构建顺序就是计划）
- 本次会话到此为止

绝不开始实现或编写代码：此技能止于故事文件。验收标准来自 GDD（`minimal` 时为简报），实现说明来自 ADR，规则来自清单；均不凭空编造。

**本次运行的最终回复以上述问题得到回答后，以下列块结束**（若之前已展示过则重复）：

```
Verdict: COMPLETE — [N] stories written to production/epics/[epic-slug]/ ([N] Ready, [N] Blocked)
Review: [QL-STORY-READY skipped — Solo mode | skipped — Lean mode | its verdicts]
Index: [production/epics/index.md updated | Epics index not updated: production/epics/index.md absent]
Next step: [/dev-story [first-story-path] | /story-readiness [first-story-path]]
```

当用户拒绝写入时：`Verdict: BLOCKED — user declined. No story files written.`
