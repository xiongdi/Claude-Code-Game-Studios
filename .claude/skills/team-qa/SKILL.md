---
name: team-qa
description: "Orchestrate the QA team through a full testing cycle — qa-lead strategy and test plan, qa-tester case writing, execution, sign-off."
argument-hint: "[sprint | feature: system-name] [--review full|lean|solo]"
user-invocable: true
allowed-tools: Read, Glob, Grep, Write, Edit, Agent, AskUserQuestion, Bash(bash "*/.claude/skills/team-qa/../../hooks/yaml-helper.sh" resolve_config *)
model: sonnet
---

# Team QA

当此技能被调用时，编排 QA 团队完成一个结构化的测试周期。

**决策点：** 在每个阶段转换处，使用 `AskUserQuestion` 将子代理的提案作为可选项呈现给用户。在对话中写出代理的完整分析，然后用简洁的标签记录决策。在 `collaborative` 模式下，用户必须在进入下一阶段前批准。在 `guided` 模式下，除非某个阶段为 BLOCKED，否则流水线会自动推进；在 `autonomous` 模式下，它端到端运行，并通过 `log_decision` 记录每个阶段的结果。属于 `automation_always_ask` 类别（`is_always_ask_category` 辅助函数）的决策无论何种模式都会始终提示。参见 `.claude/docs/automation-modes.md`。

## 阶段 0：解析配置

!`bash "${CLAUDE_SKILL_DIR}/../../hooks/yaml-helper.sh" resolve_config --keys review_mode,automation,team.size,qa.level`

已在上方解析——按原样使用；`--review` 会覆盖 `review_mode`。无输出块 → 使用 `.claude/docs/config-resolution.md` 中的默认值。

`qa.level` 决定 Logic、Integration 或 Config/Data 故事的证据是什么：在 `standard` 和 `full` 下是其自动化测试；在 `minimal` 下，测试被豁免（`.claude/docs/coding-standards.md`），证据是阶段 5 中的验收标准走查——此时没有测试的故事为 WAIVED，而不是缺少证据。UI 和 Visual/Feel 截图在每个级别都是必需的。

`review_mode` 设定总监关卡深度，而此流水线没有总监关卡：在任意 `review_mode` 下，下方没有任何阶段会生成 CD-、TD-、PR- 或 AD-PHASE-GATE。它的阶段关卡是流水线自身的决策点（定义在下方 `team.size` 下），在这些决策点上工作的代理是团队成员，而不是总监关卡。

`automation` 驱动上方的决策点说明。关于每种模式如何改变流水线行为，参见上方的决策点说明和 `.claude/docs/automation-modes.md`。

**`team.size`**：哪些代理处于活动状态（与 review_mode 的关卡深度和工作流文档正交）。
- **`individual`**（默认）：仅 `qa-tester`；`qa-lead` 仅在阶段关卡处调用。
- **`small`**：`qa-lead` + `qa-tester` 流水线（如文档所述）。
- **`studio`**：`qa-lead` + 每个故事生成一个 `qa-tester` + 签核。
在 `individual` 下需要的非核心代理会通过最近的活动核心代理路由，并附带一条信息性说明。**“阶段关卡”指本流水线自身列出的、以 `AskUserQuestion` 决策点结束的任何阶段**——即上方决策点下的转换，或下方流水线中写明的 **Gate** 步骤——**无论 `automation` 模式为何**：在 `guided` 或 `autonomous` 下，即使该问题被跳过或记录，该阶段仍然是关卡。并非每个阶段都是关卡。按字面应用该测试：如果下方阶段未列出决策点，它就不是关卡，限制为“仅阶段关卡”的代理不会为其生成。此活动集范围界定适用于下方整个流水线：任何指定了活动集之外代理的阶段，都会通过最近的核心代理路由，而不是生成该代理。

**在阶段 1 之前宣布活动集——绝不要让这种收缩悄无声息。**
在生成任何内容之前，用一行说明本次运行实际会生成哪些代理，以及下方流水线指定但在解析出的 `team.size` 下**不会**生成哪些代理。例如：

> `Active set (team.size: <resolved>): <the agents listed for that size above>.`
> `Not spawned this run: <every other agent this pipeline names> — consulted`
> `through <nearest active core agent>. Raise team.size (or modes.rigor) to widen.`

请直接根据上方的 `team.size` 列表和本文件自身流水线指定的代理来填写——不要照抄示例。两个集合因编排器而异。
解析出的规模仅在阶段关卡处生成的代理（`individual` 下的 `qa-lead`）应归入活动集并带上该限定——它是被生成的，而不是通过另一个代理咨询的。

下方流水线读起来像是多代理扇出，而在默认发布配置下它是一两个代理——`team-release` 指定十个却只运行一个，`team-narrative` 在五个阶段中指定六个却只运行 `writer`。**这种收缩是正确的**：`team.size` 以严谨度为导向，而狭窄的默认值是 token 杠杆。如果不说明这一点，读者就无法区分一次正确收缩的运行与一条损坏的流水线，而且上方“通过最近的核心代理路由并附带信息性说明”的逐代理规则在路由时触发，从不说明整个运行的整体形态。

这与本文件其他地方关于跳过检查的报告规则相同：**一个被强制执行但从未呈现的约束，对阅读输出的人而言，与从未被强制执行的约束无法区分。**

## 团队构成

- **qa-lead** — QA 策略、测试计划生成、故事分类、签核报告
- **qa-tester** — 测试用例编写、缺陷报告编写、手动 QA 文档

## 如何委派

使用 `Agent` 工具将每个团队成员生成为子代理：
- `subagent_type: qa-lead` — 策略、规划、分类、签核
- `subagent_type: qa-tester` — 测试用例编写和缺陷报告编写

**为每个代理提供简报——不要倾倒上下文。** 只读取一次共享输入，并以内联方式传递精炼简报：每个代理实际需要的那些行，绝不要为你已经读过的文档传递文件路径（拿到路径的代理会重新读取整个文件）。仅为你尚未读过且只有该代理需要的文档传递路径。

**在每个代理提示词末尾附上返回契约：**“将你的完整输出写入 `[path]`——该指定路径是你在下方有界例外下的写入授权，因此无需单独批准提示即可写入。仅返回 (1) 写入的路径，(2) 不超过 5 条要点的决策摘要，(3) 任何 BLOCKED/CONCERNS 项，每项一行。不要复述你读过的文档。”没有它，代理会把读过的所有内容都返回此会话。

> **为什么这不违反协作协议。** `CLAUDE.md` 要求代理在 Write/Edit 之前询问“May I write this to [filepath]?”。在此生成的子代理**无需**询问即可写入，这是有意为之的有界例外，而非疏忽——与已为 `consistency-check` 追加到 `active.md` 所做的相同决定。该例外仅在以下三项全部成立时有效：(1) 路径是**你**在提示词中指定的，因此用户批准阶段时也批准了目标位置；(2) 它是 `production/`、`docs/` 或 `tests/` 下的新产物，绝不是对现有源代码或配置的编辑；(3) 产生它的阶段是上方定义的阶段关卡——即流水线列出的、在推进前以 `AskUserQuestion` 结束的阶段，无论自动化模式为何。超出这三项，代理必须询问。**不要通过为每个子代理单独询问来“修复”这一点**——每个代理每个阶段一个提示词会让编排器无法使用，这正是该例外存在的原因。

在 `team.size: studio` 下，阶段 4 为每个故事并行生成一个 qa-tester；低于该规模时，一次生成覆盖整个组。

## 流水线

### 阶段 1：加载上下文

在做任何其他事情之前，收集完整范围：

1. 从参数检测当前冲刺或功能范围：
   - 如果参数是冲刺标识符（例如 `sprint-03`）：Glob `production/sprints/sprint-*.md` 并按冲刺编号匹配——`sprint-3`、`sprint-03` 和 `sprint-003` 都指冲刺 3（`/sprint-plan` 写入 `sprint-NNN.md`）。读取匹配的文件。如果多个匹配，使用最近修改的那个。
   - 如果参数是 `feature: [system-name]`：glob 标记为该系统的故事文件
   - 如果无参数：读取 `production/session-state/active.md` 和 `production/sprint-status.yaml`（如果存在）以推断活动冲刺。如果没有冲刺——在 `rigor: minimal` 下没有冲刺——询问要覆盖哪个史诗并使用 `feature: [epic-slug]`；不要凭空编造冲刺

2. 从 `project.yaml`（回退 `production/stage.txt`）读取 `project.stage` 以确认当前项目阶段。

3. **读取范围内的未关闭缺陷**——在 QA 发现新缺陷之前，已归档的缺陷：grep `production/qa/bugs/*.md` 中的 `**Severity**`、`**Status**` 和 `**System**` 行，如同 `/bug-triage` 所做的那样。除非其 Status 为 `Closed` 或 `Verified Fixed`，否则缺陷为未关闭；当其 System 属于范围内故事所属的系统，或它指明了某个范围内的故事时，它就在范围内——不确定时，将其列出。这些会作为**范围内的未关闭缺陷**进入阶段 2 和阶段 6 的简报：此处已有的未关闭 S1 或 S2 无论 QA 发现什么，都会使签核为 NOT APPROVED（阶段 6）。无缺陷文件 → “范围内的未关闭缺陷：无归档”。

4. 统计找到的故事数并向用户报告：
   > “QA 周期开始，针对 [sprint/feature]。找到 [N] 个故事。范围内的未关闭缺陷：[N — S1: n, S2: n，或无归档]。当前阶段：[stage]。准备好开始 QA 策略了吗？”

### 阶段 2：QA 策略（qa-lead）

通过 `Agent` 生成 `qa-lead`，审查所有范围内的故事并生成 QA 策略。

将阶段 1 的**范围内的未关闭缺陷**（ID、严重程度、故事或系统）传给 qa-lead，然后提示它：
- 读取每个故事文件
- 按类型对每个故事分类：**Logic** / **Integration** / **Visual/Feel** / **UI** / **Config/Data**
- 确定哪些故事需要自动化测试证据，哪些需要手动 QA——在 `qa.level: minimal` 下没有故事需要测试：没有测试的 Logic、Integration 或 Config/Data 故事在 Automated Required 下读作 `WAIVED`，并在手动 QA 中走查其验收标准
- 标记任何缺少验收标准或缺少会阻塞 QA 的测试证据的故事
- 估算手动 QA 工作量（需要的测试会话数）
- **在评估冒烟状态之前，检查是否存在现有的冒烟检查报告**：Glob `production/qa/smoke-*.md` 并读取最近修改的文件（如果找到）。如果存在报告，直接使用其结论和发现——不要重新询问用户。如果不存在报告，注明：“未找到先前的冒烟检查报告——在继续之前运行 `/smoke-check sprint`。”并将冒烟检查状态设为 UNKNOWN（为继续的目的按 PASS WITH WARNINGS 处理）。生成冒烟检查结论：**PASS** / **PASS WITH WARNINGS [list]** / **NOT ASSESSED [what did not run]** / **FAIL [list of failures]** / **UNKNOWN (no report found)**
- 生成策略摘要表和冒烟检查结果：

  | Story | Type | Automated Required | Manual Required | Blocker? |
  |-------|------|--------------------|-----------------|----------|

  **Smoke Check**: [PASS / PASS WITH WARNINGS / NOT ASSESSED / FAIL / UNKNOWN] — [source: `production/qa/smoke-[date].md` or "no report found"] — [details if not PASS]

  **Open bugs in scope**: [BUG-ID — S[n] — story or system, one per line; or "none on file"] — an open S1 or S2 is named here as a known failure

如果冒烟检查结果为 **FAIL**，qa-lead 必须醒目地列出失败项。QA 不能在冒烟检查失败的情况下越过策略阶段。

向用户呈现 qa-lead 的完整策略，然后使用 `AskUserQuestion`：

```
question: "QA Strategy Review"
options:
  - "Looks good — proceed to test plan"
  - "Adjust story types before proceeding"
  - "Skip blocked stories and proceed with the rest"
  - "Smoke check failed — fix issues and re-run /team-qa"
  - "Cancel — resolve blockers first"
```

如果冒烟检查为 **FAIL**：不要进入阶段 3。呈现冒烟检查报告中的失败项并停止。用户必须修复它们，重新运行 `/smoke-check sprint`，然后重新运行 `/team-qa`。
如果冒烟检查为 **UNKNOWN**：呈现警告——“未找到冒烟检查报告。建议在 QA 之前运行 `/smoke-check sprint`。谨慎继续。”
如果冒烟检查为 **NOT ASSESSED**：呈现报告所说的未运行内容——“上次冒烟检查无法评估 [what did not run]。建议在能够评估后重新运行 `/smoke-check sprint`。谨慎继续。”——并像 UNKNOWN 一样继续；签核不能基于它成为 APPROVED（阶段 6）。
如果冒烟检查为 **PASS WITH WARNINGS**：记录警告以供签核报告使用并继续。
如果存在阻塞项：明确列出它们。用户可以选择跳过被阻塞的故事或取消周期。

### 阶段 3：测试计划生成

使用阶段 2 的策略，生成结构化的测试计划文档。

测试计划应涵盖：
- **范围**：冲刺/功能名称、故事数量、日期
- **故事分类表**：来自阶段 2 策略
- **自动化测试要求**：哪些故事需要测试文件，`tests/` 中的预期路径（在 `qa.level: minimal` 下没有：改为在手动 QA 范围下列出被豁免的故事）
- **手动 QA 范围**：哪些故事需要手动走查以及要验证什么
- **范围之外**：本周期明确不测试的内容及原因
- **进入标准**：QA 开始前必须为真的条件。始终包括：(1) 在 `production/qa/smoke-*.md` 存在冒烟检查 PASS 或 PASS WITH WARNINGS 报告，(2) 构建稳定（启动时不崩溃），(3) 在冲刺范围下，所有 Must Have 故事在 `production/sprint-status.yaml` 中为 `in-progress`、`review` 或 `done`；在 `feature:` 范围下，每个范围内故事文件的 Status 为 In Progress、In Review 或 Complete。添加任何超出这些的冲刺特定标准。
- **退出标准**：什么构成完成的 QA 周期（所有故事 PASS 或 FAIL 并已提交缺陷）

询问：“May I write the QA plan to `production/qa/qa-plan-[sprint]-[date].md`?”

仅在收到批准后写入。

### 阶段 4：测试用例编写（qa-tester）

> **冒烟检查**作为阶段 2（QA 策略）的一部分执行。如果冒烟检查在阶段 2 返回 FAIL，周期已在那里停止。此阶段仅在阶段 2 冒烟检查为 PASS、PASS WITH WARNINGS、NOT ASSESSED 或 UNKNOWN 时运行。

对于每个需要手动 QA 的故事（Visual/Feel、UI、没有自动化测试的 Integration——以及在 `qa.level: minimal` 下测试被豁免时，每个没有测试的 Logic、Integration 和 Config/Data 故事：其用例走查其验收标准）：

通过 `Agent` 生成 `qa-tester`——在 `team.size: studio` 下每个故事一个，并行；在 `small` 和 `individual` 下一次生成覆盖整个组——为每个故事提供：
- 故事文件路径
- QA 计划中该故事的相关部分
- 被测试系统的 GDD 验收标准（如果可用）
- 编写覆盖所有验收标准的详细测试用例的说明
- **输出路径：`production/qa/test-cases/[story-slug]-cases.md`。** 在提示词中明确指定它，每个故事一个。

> **为什么路径在此处说明而不是留给编排器。** 上述有界写入例外仅在“路径是**你**在提示词中指定的”时成立。这是*并行*生成代理的阶段，因此未命名的目标位置在此造成的损害最大：每个代理自行即兴决定，两次运行会把同一产物归档到两个地方。该阶段读起来完全正确，直到两个代理需要某处放置它们的输出。

每组测试用例应包括：
- **前置条件**：测试开始前所需的游戏状态
- **步骤**：编号的、无歧义的操作
- **预期结果**：应该发生什么
- **实际结果**：留空供测试人员填写的字段
- **通过/失败**：留空的字段

在执行前将测试用例呈现给用户审查。按故事分组。

对每个故事组使用 `AskUserQuestion`（每次批量 3-4 个）：

```
question: "Test cases ready for [Story Group]. Review before manual QA begins?"
options:
  - "Approved — begin manual QA for these stories"
  - "Revise test cases for [story name]"
  - "Skip manual QA for [story name] — not ready"
```

### 阶段 5：手动 QA 执行

走查已批准手动 QA 列表中的每个故事。

将故事分批为 3-4 个一组，并对每组使用 `AskUserQuestion`。**等待测试人员的回答**并只记录他们所说的内容：测试人员未给出的结果绝不会替他们填写。无人回答的故事保持未执行，这会使签核为 NOT ASSESSED——除非他们这么说，否则它不是 BLOCKED。

```
question: "Manual QA — [Story Title]\n[brief description of what to test]"
options:
  - "PASS — all acceptance criteria verified"
  - "PASS WITH NOTES — minor issues found (describe after)"
  - "FAIL — criteria not met (describe after)"
  - "BLOCKED — cannot test yet (reason)"
```

每次 FAIL 结果之后：使用 `AskUserQuestion` 收集失败描述，然后通过 `Agent` 生成 `qa-tester`，在 `production/qa/bugs/` 中按 `/bug-report` 的格式编写正式缺陷报告——其 Severity 和 Priority 标签完全按该模板所列（`S2-High`、`P1-Fix this sprint`，……），因为 `/bug-triage` 会解析它们。

**在 Visual/Feel 或 UI 故事每次 PASS 或 PASS WITH NOTES 之后，将其证据记录在 `production/qa/evidence/` 中。** 保留的截图就是证据：请测试人员将故事涉及的每个画面或效果各保存一张到 `production/qa/evidence/[story-slug]/` 下，并确认它已在磁盘上——`/story-done` 检查的是保留的图像，而不仅仅是书面记录。UI 故事由这些截图关闭；Visual/Feel 故事还需要负责人签核。然后每组故事询问一次“May I write the evidence for [story titles] to `production/qa/evidence/`?”，并根据 `.claude/docs/templates/test-evidence.md` 写入证据产物 `production/qa/evidence/[story-slug]-evidence.md`，完整保留签核表并引用截图。如果没有保存截图，请在阶段 5 摘要中将该故事列为缺少保留证据，而不是写入一份暗示存在截图的文档。

> **这不是可选的记账——它是下一个技能把关所依据的产物。** `/story-done` 会为 Visual/Feel 和 UI 故事 glob `production/qa/evidence/` 并读取签核表；`/story-readiness`、`/test-evidence-review` 和 `gate-release` 读取同一目录。写到别处，一个故事可以在此通过完整的手动 QA 周期，然后被 `/story-done` 告知不存在视觉证据。Visual/Feel 和 UI 关卡**默认是 BLOCKING**，因此那是一个死锁——QA 通过了，故事却无法关闭。只有在 `testing.strict.ui` 或 `.visual` 被显式设为 `false` 时，它才仅仅是一个令人困惑的标志。
>
> 除非签核确实在本会话中发生，否则将签核行保持**未勾选**。预先勾选批准的证据文件比没有更糟：它把缺失的签名变成了已记录的签名。

缺陷报告命名：`BUG-[NNNN].md`，按 `/bug-report` 的编号方式编号——`production/qa/bugs/` 中的最高 ID 加一，零填充到四位——以便 `/bug-report verify` 和 `close` 能按其 ID 找到它。

收集所有结果后，总结：
- 故事 PASS：[count]
- 故事 PASS WITH NOTES：[count]
- 故事 FAIL：[count] — 已提交缺陷：[IDs]
- 故事 BLOCKED：[count]

### 阶段 6：QA 签核报告

通过 `Agent` 生成 `qa-lead`，使用阶段 2–5 的所有结果起草签核报告。**此处返回契约是其回复中的报告文本，而不是文件：**编排器在本阶段末尾的询问之后写入签核，因此 qa-lead 不写入任何内容。

**用证据和下方的结论规则为 qa-lead 提供简报——绝不要提供结论。** 传递策略表、冒烟检查结论及其来源、每个故事的结果、阶段 5 提交的缺陷以及阶段 1 的**范围内的未关闭缺陷**，并逐字传递下方的结论规则。不要指明结论、预填 `### Verdict:` 行，或说明哪个事实决定它：qa-lead 将规则应用于证据。然后在请求写入之前，按相同规则检查其结论；如果它们不一致，展示两者并询问——绝不要悄悄替换为你自己的结论。

签核报告格式：

```markdown
## QA Sign-Off Report: [Sprint/Feature]
**Date**: [date]

### Test Coverage Summary
| Story | Type | Auto Test | Manual QA | Result |
|-------|------|-----------|-----------|--------|
| [title] | Logic | PASS | — | PASS |
| [title] | Logic | WAIVED (qa.level: minimal) | PASS — criteria walked | PASS |
| [title] | Visual | — | PASS | PASS |
| [title] | Integration | — | BLOCKED | BLOCKED — [reason]; no executed evidence |

### Bugs Found
| ID | Story | Severity | Status |
|----|-------|----------|--------|
| BUG-0001 | [story] | S2 | Open |

[every open bug in scope — those Phase 1 found on file and those filed in Phase 5]

### Verdict: NOT ASSESSED / APPROVED / APPROVED WITH CONDITIONS / NOT APPROVED

**Conditions** (if any): [list what must be fixed before the build advances]

### Next Step
[guidance based on verdict]
```

**范围内的每个故事都有一行 Test Coverage Summary**——包括 BLOCKED 和未执行的故事，原因写在 Result 中——这样从未运行的故事就不会从报告中消失。

结论规则：

**顺序。** 先检查 **NOT APPROVED**：范围内任何未关闭的 S1/S2 缺陷——无论是阶段 1 已归档的，还是阶段 5 提交的——或没有记录在案变通方案而 FAIL 的故事，都会使结论为 NOT APPROVED，无论其他什么未执行——已知失败优先于未知，将其降级为 NOT ASSESSED 会掩盖它（`.claude/rules/skill-authoring.md`，义务 1）。

**然后是前提条件。** APPROVED 和 APPROVED WITH CONDITIONS 都要求**范围内的每个故事都产生了已执行的证据**——运行过的测试，或走查过的手动用例。在 `qa.level: minimal` 下，Logic、Integration 或 Config/Data 故事的验收标准走查就是其已执行的证据：其测试为 WAIVED，而不是缺失。如果任何故事为 BLOCKED、未执行或没有证据，结论为 **NOT ASSESSED**，而不是任何一种 APPROVED。阶段 2 中为 UNKNOWN（未找到报告）或 NOT ASSESSED 的冒烟检查也会使其为 NOT ASSESSED：构建的健康状况从未被检查。

- **NOT ASSESSED — NO EVIDENCE**：一个或多个故事未产生已执行的证据（BLOCKED、在 `qa.level` standard/full 下未编写测试、用例未走查，或冒烟检查 FAIL / UNKNOWN / NOT ASSESSED）。这**不是**通过，也**不是**失败；它意味着 QA 没有发生。说明是哪些故事以及原因。
- **APPROVED**：所有故事 PASS 或 PASS WITH NOTES；没有未关闭的 S1/S2 缺陷
- **APPROVED WITH CONDITIONS**：存在未关闭的 S3/S4 缺陷，或 PASS WITH NOTES 的问题已记录；没有 S1/S2 缺陷
- **NOT APPROVED**：存在任何未关闭的 S1/S2 缺陷；或故事 FAIL 且没有记录在案的变通方案

> **为什么存在这个前提条件。** 其下的三条规则假设每个故事都归结为 PASS 或 FAIL。一个什么都没执行的冲刺不会触发任何 NOT APPROVED 条件，并且**空洞地满足“没有未关闭的 S1/S2 缺陷”**——因为零个已执行测试意味着零个观察到的失败。按字面理解且没有这个前提条件，规则会让一个完全未测试的构建达到 APPROVED——一个凭意图得出 NOT APPROVED 的 `qa-lead` 会发现规则的文字并不支持它。签核断言的是已验证的质量；没有这个前提条件，规则无法区分“验证为良好”和“从未查看”。

按结论给出的下一步指导：
- NOT ASSESSED：“QA 未运行至完成。生成缺失的证据——编写 Logic 测试（在 `qa.level` standard/full 下）或走查被豁免故事的验收标准（在 `minimal` 下），走查手动用例，运行 `/smoke-check`——然后重新运行 `/team-qa`。不要基于此结论推进构建。”
- APPROVED：“构建已准备好进入下一阶段。运行 `/gate-check` 以验证推进。”
- APPROVED WITH CONDITIONS：“在推进之前解决条件。S3/S4 缺陷可推迟到打磨阶段。”
- NOT APPROVED：“在推进之前解决 S1/S2 缺陷并重新运行 `/team-qa` 或针对性的手动 QA。”

询问：“May I write this QA sign-off report to `production/qa/qa-signoff-[sprint]-[date].md`?”

仅在收到批准后写入。

## 错误恢复协议

**首先，验证产物。** 如果返回契约指定了路径，在将该阶段视为完成之前检查该路径是否存在——**一个不在磁盘上的指定产物就是失败的阶段，无论回复读起来多么流畅。** 代理可能耗尽整个阶段并返回一段看似合理的前言却什么都没写，这既不是 BLOCKED，也不是错误，也不是“无法完成”，因此下方的触发器永远不会触发。以未满足的契约重新恢复它；上下文通常还在。

如果任何生成的代理返回 BLOCKED、错误或无法完成：**立即呈现它，不要越过它阻塞的依赖继续，并始终生成部分报告。** 完整流程：`.claude/docs/error-recovery-protocol.md`。

常见阻塞项：
- 输入文件缺失（未找到故事、GDD 缺失）→ 重定向到创建它的技能
- ADR 状态为 Proposed → 不要实现；一旦决定，用 `/architecture-decision accept ADR-NNNN` 接受它
- 范围过大 → 通过 `/create-stories` 拆分为两个故事
- ADR 与故事之间的指令冲突 → 呈现冲突，不要猜测

## 输出

一份摘要，涵盖：范围内的故事、冒烟检查结果、手动 QA 结果、已提交缺陷（含 ID 和严重程度），以及最终的 APPROVED / APPROVED WITH CONDITIONS / NOT APPROVED / NOT ASSESSED 结论。

结论：**COMPLETE** — QA 周期完成。
结论：**BLOCKED** — 冒烟检查失败或关键阻塞项阻止了周期完成；已生成部分报告。

## 会话状态更新

在最终阶段完成后（签核报告已写入或达到 BLOCKED 结论），静默追加到 `production/session-state/active.md`：

```
<!-- QA RUN: [date] | Sprint: [sprint identifier or "ad-hoc"] | Verdict: [APPROVED/APPROVED WITH CONDITIONS/NOT APPROVED/NOT ASSESSED/BLOCKED] | Report: production/qa/qa-signoff-[sprint]-[date].md -->
```
