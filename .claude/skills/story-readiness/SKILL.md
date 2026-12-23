---
name: story-readiness
description: "Checks whether a story is ready to implement: clear acceptance criteria, no open questions, valid ADR and dependencies. Use when the user asks if a story, or the sprint's stories, are ready to start or build."
argument-hint: "[story-file-path or 'all' or 'sprint'] [--review full|lean|solo]"
user-invocable: true
allowed-tools: Read, Glob, Grep, AskUserQuestion, Agent, Bash(bash "*/.claude/skills/story-readiness/../../hooks/yaml-helper.sh" resolve_config *), Bash(bash .claude/scripts/story-facts.sh *), Bash(bash .claude/scripts/adr-status.sh *)
model: sonnet
---

!`bash "${CLAUDE_SKILL_DIR}/../../hooks/yaml-helper.sh" resolve_config --keys review_mode,review_gate,automation,workflow,qa.level,gate_level,story_granularity,system_overrides`

以上为解析结果——按原样使用；`--review` 会覆盖 `review_mode`。若无此块 →
使用 `.claude/docs/config-resolution.md` 中的默认值。

使用提问工具提问。若没有该工具，则列出带编号的选项并结束本轮
以等待回答。被跳过或关闭的问题不算回答：请用纯文本再次提问。

# 故事就绪检查

检查故事文件是否包含开发者在编写代码前所需的一切：
构建过程中没有设计问题、无需猜测、没有含糊的验收标准。

**只读。** 它从不写入或编辑文件。它只报告，并提议在对话中起草
修复内容。

**判定结果**，每个故事一个。按以下顺序，第一个匹配的生效：

1. **BLOCKED**：存在读者可以清除的发现项。引用的 ADR 缺失、
   为 `Proposed`、`Deprecated` 或 `Superseded`；依赖故事缺失或
   为 `Draft`；或某条标准包含没有负责人的 UNRESOLVED 设计问题。
2. **NEEDS WORK**：某个阻塞性检查项未通过。该故事现在即可修复。
3. **NOT ASSESSED**：无法评估该故事。文件不可读、
   引用的 ADR 没有可读的 `## Status`，或它指定的设计文档
   找不到。请说明无法读取的内容。它绝不会是 READY：无法检查的故事
   不能被视为已就绪。它排在两种失败之下，
   因为已知的阻塞项比未知的更有用。
4. **READY**：每一项都通过、带理由地标为 N/A，或为建议性项。建议性
   缺口仍会列出。

提问遵循 `.claude/docs/automation-modes.md`（collaborative 总是提问，guided
在重大选择时提问，autonomous 记录并继续；`automation_always_ask`
类别总是提问）。

## 阶段 1：范围

范围是技能名称之后输入的文本，去掉任何 `--review <mode>` 对
之后的内容。剩下的就是一个值；路径可能包含空格。若未输入任何内容，
则范围是用户请求中提到的故事、史诗或冲刺。

- **故事路径**：该故事。
- **`sprint`**：当前冲刺列出的故事（阶段 2 会读取它们）。
- **`all`**：`production/epics/` 下的每个 `story-*.md`。
- **史诗**（slug 或其文件夹）：该文件夹中的 `story-*.md` 文件。
- **空白**：提问："你想检查什么？" 选项：某个具体故事文件 /
  当前冲刺中的所有故事 / production/epics/ 中的所有故事 /
  某个史诗的故事。

**范围内零个故事：以 `NOT ASSESSED — no stories in scope` 停止。** 说明
范围以及为空的路径，并引导至 `/create-stories`（在 `standard`
和 `full` 下，先 `/create-epics`）。绝不要在空列表上打印
`Ready: 0 / Needs Work: 0` 摘要：那会被读作干净的结果。对于 `sprint`，
"未找到冲刺计划"和"冲刺计划未列出任何故事"是不同的报告；请说明是哪一种。

在继续之前说 "Checking [N] story files."。

## 阶段 2：事实，每次运行只读取一次

1. **故事。** 在范围内运行故事辅助脚本，使用上面解析出的
   `story_granularity`：
   ```
   bash .claude/scripts/story-facts.sh --lint --granularity <story_granularity> [--sprint | --all | <path> ...]
   ```
   每个 `STORY` 行给出故事的状态、类型、层级、估算、TR-ID、ADR、
   验收标准数量、测试证据行和依赖。每个 `LINT` 行
   是故事触发的规则。行是观察结果；判定由你做出。退出码 3
   表示未找到文件。若有 `NOT_FOUND` 行，每行指出一个冲刺 `file:`
   条目或一个不是文件的路径：将每个报告为缺失故事，并检查
   其余部分。若没有 `NOT_FOUND` 行且使用 `--sprint`，则没有
   `production/sprint-status.yaml`：报告 "no sprint plan found"。也要读取每个故事文件：下面的可测试性、范围和
   资产项需要其中的文字。
2. **ADR。** 一次调用给出每个 ADR 的状态和层级：
   `bash .claude/scripts/adr-status.sh`。`no_status` 或 `UNFILLED` 状态是
   格式错误的 ADR：绝不要把缺失的状态当作失败状态（路由：
   `/architecture-decision retrofit [file]`）。故事引用但没有对应行的 ADR 即为缺失。
3. **控制清单。** 只读取 `docs/architecture/control-manifest.md` 中的
   `Manifest Version` 行。文件缺失：记录一次。
4. **TR 注册表。** 在 `docs/architecture/tr-registry.yaml` 中查找每个故事的 TR-ID
   及其 `status`。文件缺失：记录一次；TR-ID
   项对每个故事都通过。
5. **冲刺优先级**（`sprint` 范围）：哪些故事是 Must Have 和 Should
   Have，来自 `production/sprints/` 中最新的计划。

**每个故事的层级。** `workflow` 按故事解析：使用故事所属系统的
`system_overrides` 行（其 `GDD:` 路径的 GDD 文件名主干；仅在没有 GDD 路径时，
使用 `TR-[system]-NNN` ID 的 `[system]`），否则使用项目值。
同一次运行中的故事可能处于不同层级。

## 阶段 3：检查清单

对每个故事检查每一项。层级决定哪些组阻塞：

| 组 | `full` | `standard` | `minimal` |
|---|---|---|---|
| 设计完整性 | 阻塞 | 阻塞 | 阻塞；`design/game-brief.md` 代替 GDD |
| 架构完整性 | 阻塞 | ADR 状态项阻塞；其余为建议性，除非涉及关键 ADR | N/A，ADR 状态项除外 |
| 范围清晰度 | 阻塞 | 阻塞 | 阻塞，估算除外：建议性（没有冲刺计划可供估算） |
| 未决问题 | 阻塞 | 阻塞 | 阻塞 |
| 资产引用 | 阻塞 | 阻塞 | 阻塞 |
| 完成定义 | 阻塞 | 阻塞 | 阻塞；测试证据项遵循 `qa.level` |

失败的**建议性**项列在 Gaps 下并附 Fix，且本身绝不会
降低 READY。

### 设计完整性

- [ ] **需求已追溯**：故事指明其 `design/gdd/` 文件，并引用或
  链接其中的具体规则或标准，而不仅仅是文件名。在
  `minimal` 下：`design/game-brief.md` 以及故事实现的功能项。
  指定的设计文档不存在：NOT ASSESSED。
- [ ] **自包含**：验收标准无需打开 GDD 就能说明完成意味着什么。
- [ ] **可测试**：每条标准都是具体、可观察的条件。不是：
  "实现跳跃机制。" 而是："按住时，跳跃在 0.3 秒内达到 5 个单位。"
  单元测试能够设置的标准（任意输入值）都是可测试的，
  即使发布的数据永远不会达到该情况。
- [ ] **无主观判断**："感觉响应灵敏"或"看起来不错"对 Logic、
  Integration、UI 和 Config/Data 不通过。对于 Visual/Feel，此类标准是预期的：
  当标准指明证据文件（如
  `production/qa/evidence/[slug]-evidence.md`）时通过，未指明时 NEEDS WORK。

### 架构完整性

- [ ] **ADR 状态**，在所有层级：故事引用的每个 ADR，依据阶段 2
  表格。
  - `Accepted`：通过。
  - `Proposed`：BLOCKED。Fix：`BLOCKED: ADR-NNNN is Proposed — accept it with
    /architecture-decision accept ADR-NNNN once decided`。
  - `Deprecated` 或 `Superseded`：BLOCKED。Fix：`BLOCKED: ADR-NNNN is [status] —
    point the story at [successor] (edit its ADR field;
    /create-stories never rewrites an existing story)`。
  - 没有该 ADR 文件：BLOCKED。
  - 没有可读状态：此项为 NOT ASSESSED；指明文件。
  在 `standard` 下，**关键** ADR（其 `layer` 为 Foundation，或缺失）若
  缺失或为 Proposed 则阻塞；对于其他 ADR，以下各项为建议性。
- [ ] **已引用 ADR 或声明 N/A**：一个 ADR，或带理由的明确 N/A
  （`ADR: N/A — [reason]`，或 `N/A (minimal — no ADRs)`）。空白不通过。
- [ ] **TR-ID 有效**：每个 `TR-[system]-NNN` 都在注册表中且 `status:
  active`。`deprecated` 或 `superseded-by`（无论是否加引号）：NEEDS WORK，Fix：将
  故事指向当前需求。不在注册表中：NEEDS WORK（故事可能早于它，
  或注册表需要 `/architecture-review`）。没有 TR-ID 或没有注册表时通过。
- [ ] **Manifest Version 为最新**：故事的 `Manifest Version` 与
  清单的对比。较旧：缺口，因为此后新增的规则可能适用。即使
  新规则看起来无关，它仍是缺口：说明变更内容，并把决定留给
  用户。在 `full` 下，无论新规则涵盖什么，它都是 NEEDS WORK；在
  `standard` 下为建议性。Fix，共三步："Review the manifest rules added since
  [story's date]; update the story's rules if any apply; then set its Manifest
  Version to [current date]." 没有 `Manifest Version` 字段或没有
  清单时通过。
- [ ] **引擎说明**：故事涉及的截止后引擎 API 有说明或
  验证步骤，或故事声明 "N/A — no engine API involved"。
- [ ] **已注明清单规则**：列出了该层级的规则，或 "N/A — manifest
  not yet created"。没有清单时通过。

### 范围清晰度

- [ ] **估算**：小时、点数或 T 恤尺码。`unfilled Estimate`（仍是
  模板的方括号）不通过。在 `minimal` 下为建议性。
- [ ] **已声明范围外**：有 Out of Scope 部分，或措辞使
  边界明确无歧义。
- [ ] **已列出依赖**：此故事需要的每个故事，或声明 "None"。

### 未决问题

- [ ] **无未决标记**：没有 `marker` 行（TBD、TODO 或 UNRESOLVED 作为完整
  单词且大写）。`?` 不是标记：像 `crit ? 2 : 1` 这样的公式通过。
  写成未决问题的标准仍然不通过可测试性。
- [ ] **依赖存在且不是 Draft**：依赖故事缺失
  或为 `Draft` 会使该故事 BLOCKED。`Story NNN` 表示同一
  史诗文件夹中的该编号；路径则精确指明一个故事。

### 资产引用

- [ ] **故事使用的资产存在**：`assets/` 下的路径，或带 `.png`、
  `.jpg`、`.svg`、`.wav`、`.ogg`、`.mp3`、`.glb`、`.gltf`、`.tres`、`.tscn` 或
  `.res` 的路径，且故事读取或基于其构建。故事说它将创建的文件
  （新场景、新数据文件）不检查。缺失：NEEDS WORK；指明
  路径。报告 "Referenced assets verified: [N] found"，或 "No asset references"。
  仅检查存在性。

### 完成定义

- [ ] **验收标准足够**：没有 `ac_below_min` 行。最低数量遵循
  `story_granularity`，因为 `/create-stories` 按它写入：

  | `story_granularity` | Logic, Integration | Visual/Feel, UI | Config/Data |
  |---|---|---|---|
  | `coarse` | 3 | 2 | 1 |
  | `balanced` | 2 | 2 | 1 |
  | `fine` | 1 | 1 | 1 |

- [ ] **已注明性能**：涉及游戏循环、渲染或
  物理的故事声明预算，或 "no performance impact expected — [reason]"。
- [ ] **已声明类型**：没有 `type_missing` 或 `type_unknown` 行。Fix：在
  头部添加 `Type: [Logic|Integration|Visual/Feel|UI|Config/Data]`。
- [ ] **测试证据明确**：有 `## Test Evidence` 部分说明证据
  放在哪里：Logic 和 Integration 的测试文件；UI 的每个
  屏幕保留的截图放在 `production/qa/evidence/` 下；Visual/Feel 则
  再加上 `production/qa/evidence/[story-slug]-evidence.md`。
  - 在 `qa.level: minimal` 下，Logic、Integration 和 Config/Data 通过：测试
    被豁免。不要列出关于缺失测试文件、`tests/`
    文件夹或测试运行器的缺口，也不要添加相关说明。UI 和
    Visual/Feel 仍会检查：它们的截图在每个层级都必需。
  - 否则，上面的 `gate_level` 行设定故事类型的层级。
    `blocking`：缺失该部分为 NEEDS WORK。`advisory`：仅列为缺口。
    Fix：添加 `## Test Evidence`，并写明该故事类型的证据位置。

## 阶段 4：判定

对每个故事应用顶部的顺序。BLOCKED 的故事也可能有 NEEDS WORK
项：两者都列出。

## 阶段 5：QA 负责人审查

读取上面的 `review_gate` 行。`skill-gates=skip`（solo 或 lean）：跳过它，
回复中说明 "QL-STORY-READY skipped — [Solo | Lean] mode"。`skill-gates=run`：
读取 `references/qa-lead-gate.md` 和 `.claude/docs/director-gates.md`，并在报告前运行它。
跳过时不要加载它。

## 阶段 6：报告并结束

单个故事：

```
## Story Readiness: [story title]
File: [path]
Verdict: [READY / NEEDS WORK / BLOCKED / NOT ASSESSED]

### Passing Checks (N/[total])
Design Completeness: [passing items]
Architecture Completeness: [passing items, or "N/A at minimal (ADR status checked)"]
Scope Clarity: [passing items]
Open Questions: [passing items]
Asset References: [passing items, or "no asset references"]
Definition of Done: [passing items]

### Gaps
- [Checklist item]: [what is missing or wrong]
  Fix: [the text that resolves it]

### Blockers (if BLOCKED)
- [What blocks]: [the story, ADR or question that must clear first]
```

每次都要用这些确切名称列出全部六个组。没有任何通过项的组
写 "none — see Gaps"，以便读者看到它已被检查。

Gaps 只列出未通过的检查项：绝不列出通过或 N/A 的项，也绝不列出
检查清单之外的观察结果（冲刺状态、其他文档）。

多个故事：先给出摘要，然后为每个不是 READY 的故事给出单故事块。

```
## Story Readiness Summary — [scope] — [date]
Ready: [N] · Needs Work: [N] · Blocked: [N] · Not Assessed: [N]

Ready: [title] ([path]), ...
Needs Work: [title]: [main gap]
Blocked: [title]: blocked by [story, ADR or question]
Not Assessed: [title]: [what could not be read]
```

`sprint` 范围：当 Must Have 故事不是 READY 时，将此放在最前面：
`WARNING: [N] Must Have stories are not ready to implement: [each with its main
gap]. Fix them before the sprint starts, or replan with /sprint-plan update.`

**然后，对于单个故事：** 查找其他可开始的故事。在
`production/sprints/` 中最新的计划里，找出最多 3 个 Ready 或 Not Started、不是此故事、
不等待未完成依赖、且为 Must Have 或 Should Have 的故事。列出每个
故事的一行描述及其估算。若没有，说明是哪一种：
`Next ready stories: no sprint file found` 或 `Next ready stories: none ready in
[sprint]`。

**提供帮助。** 提问："Would you like me to draft the missing parts for any of
these stories?" 选项：Yes, draft them / No, that's all。若选是，只在对话中
起草缺失部分。由用户或 `/create-stories` 写入它们。

重定向：
- 故事文件缺失：运行 `/create-stories [epic-slug]`（在 `standard` 和
  `full` 下，先 `/create-epics`）。
- 没有设计引用且变更较小（约一周以内）：运行
  `/quick-design [description]`，并在故事中引用该规格。
- 范围超出其规模：拆分故事，或向制作人提出。

**以以下内容结束回复：**

```
Review: [QL-STORY-READY skipped — Solo mode | skipped — Lean mode | its verdict]
Next ready stories: [up to 3 | no sprint file found | none ready in [sprint]]   (one-story scope)
Next step: [/dev-story [path] when READY | fix the gaps above, then /story-readiness [path]]
Files changed: none
```
