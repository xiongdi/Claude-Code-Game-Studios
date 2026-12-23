---
name: bug-report
description: "Structured bug report from a description, or analyze code for potential bugs. Reproduction steps, severity."
argument-hint: "[description] | analyze [path-to-file] | verify [BUG-ID] | close [BUG-ID]"
user-invocable: true
allowed-tools: Read, Glob, Grep, Write, Edit, AskUserQuestion, Bash(bash "*/.claude/skills/bug-report/../../hooks/yaml-helper.sh" resolve_config *)
model: sonnet
---

!`bash "${CLAUDE_SKILL_DIR}/../../hooks/yaml-helper.sh" resolve_config --keys automation`

**自动化模式**：解析 `modes.automation`（`project.local.yaml` →
`project.yaml` → 默认 `collaborative`）。每次 `AskUserQuestion` 调用和
每次文件写入都遵循 `.claude/docs/automation-modes.md`
（collaborative 始终询问 · guided 仅重大事项询问 · autonomous 记录并继续；
`automation_always_ask` 类别始终提示）。

# 缺陷报告

**仅限草稿。** 本技能将报告写入 `production/qa/bugs/`。当原因出在引擎、插件或
其他厂商的代码中时，在 **Notes** 下为其跟踪系统添加一份草稿并就此停止：绝不要在
他们的仓库中提交、开启或评论 issue 或 pull request。由用户提交。

## 阶段 1：解析参数

根据参数确定模式：

- 无关键字 → **描述模式**：根据提供的描述生成结构化缺陷报告
- `analyze [path]` → **分析模式**：读取目标文件并识别潜在缺陷
- `verify [BUG-ID]` → **验证模式**：确认所报告的修复确实解决了该缺陷
- `close [BUG-ID]` → **关闭模式**：将已验证的缺陷标记为已关闭并附解决记录

如果未提供参数，请先向用户询问缺陷描述，然后再继续。

---

## 阶段 2A：描述模式

1. **解析描述**以获取关键信息：出了什么问题、何时发生、如何复现，以及预期行为是什么。

2. **搜索代码库**，使用 Grep/Glob 查找相关文件以补充上下文（受影响的系统、可能的文件）。

3. **起草缺陷报告**：

```markdown
# Bug Report

## Summary
**Title**: [Concise, descriptive title]
**ID**: BUG-[NNNN]
**Severity**: [S1-Critical / S2-High / S3-Medium / S4-Low]
**Priority**: [P1-Fix this sprint / P2-Fix soon / P3-Backlog / P4-Won't fix]
**Status**: Open
**Reported**: [Date]
**Reporter**: [the reporter's name as the user gives it, else `—`; never an email address or account ID taken from the session]

## Classification
- **Category**: [Gameplay / UI / Audio / Visual / Performance / Crash / Network]
- **System**: [Which game system is affected — when the bug spans systems, the one whose code must change; the others go under Related systems]
- **Frequency**: [Always / Often (>50%) / Sometimes (10-50%) / Rare (<10%)]
- **Regression**: [Yes/No/Unknown -- was this working before?]

## Environment
- **Build**: [Version or commit hash]
- **Platform**: [OS, hardware if relevant]
- **Scene/Level**: [Where in the game]
- **Game State**: [Relevant state -- inventory, quest progress, etc.]

## Reproduction Steps
**Preconditions**: [Required state before starting]

1. [Exact step 1]
2. [Exact step 2]
3. [Exact step 3]

**Expected Result**: [What should happen]
**Actual Result**: [What actually happens]

## Technical Context
- **Likely affected files**: [List of files based on codebase search]
- **Related systems**: [What other systems might be involved]
- **Possible root cause**: [If identifiable from the description]

## Evidence
- **Logs**: [Relevant log output if available]
- **Visual**: [Description of visual evidence]

## Related Issues
- [Links to related bugs or design documents]

## Notes
[Any additional context or observations]
```

**Severity** 和 **Priority** 标签使用 `/bug-triage` 的 S 和 P 编号与
名称，它会从本文件中解析这些内容。`P4-Won't fix` 对应其 `P4 — Won't fix /
Deferred`（已接受的风险），而非愿望清单。如果你更改任一等级体系，请同时更改
`.claude/skills/bug-triage/SKILL.md`。

---

## 阶段 2B：分析模式

1. **读取**参数中指定的目标文件。

2. **识别潜在缺陷**：空引用、差一错误、竞态条件、未处理的边界情况、资源泄漏、不正确的状态转换。

3. **针对每个潜在缺陷**，使用上述模板生成缺陷报告，并填写可能的触发场景和建议的修复方案。

---

## 阶段 2C：验证模式

**按编号查找缺陷文件**，此处和关闭模式均如此：Glob
`production/qa/bugs/BUG-*.md`，取编号与 `[BUG-ID]` 匹配的文件，
无论其零填充如何——带 slug 的旧三位数文件也按其编号查找。如果没有任何
匹配，则停止："No bug [BUG-ID] in `production/qa/bugs/`." 结论：**BLOCKED**
——不存在该缺陷。

读取该文件。提取复现步骤和预期结果。

1. **重新执行复现步骤** —— 使用 Grep/Glob 检查根因代码路径是否仍如描述那样存在。如果修复移除或更改了它，请记录该变更。
2. **运行相关测试** —— 如果该缺陷所属系统在引擎的测试根目录中有测试文件（Godot 和 Web 为 `tests/`，Unity 为 `Assets/Tests/`，Unreal 为 `Source/<Module>/Private/Tests/` —— 见 `.claude/docs/directory-structure.md`），则通过 Bash 使用 `project.yaml` 中的 `commands.test` 运行它，在运行器允许的情况下缩小到受影响的测试套件——绝不要凭记忆编写运行器命令行，那会丢掉引擎所需的标志（gdUnit4 在没有 `--remote-debug tcp://127.0.0.1:0` 时会挂起）——并报告通过/失败。`commands.test` 未设置 → 未运行测试：指出未设置的键并继续执行步骤 3。
3. **检查回归** —— 在代码库中 grep 查找导致该缺陷的模式是否出现任何新实例。
4. **手动验证** —— 当没有运行相关测试时（没有测试覆盖该缺陷——在 `qa.level` 豁免测试的常见情况下——`commands.test` 未设置，或运行未完成），或者该缺陷的 Category 为 Visual 或 UI（其外观没有自动化测试检查），通过 `AskUserQuestion` 询问："Did you play the reproduction steps in [bug file] on a build with the fix? Which build?" ——
   `[No longer occurs]` / `[Still occurs]` / `[Not played yet]`。
   记录用户给出的答案和构建版本；代码路径的变更绝不当作他们的回答。
   **作为子代理运行？** `qa-lead` 预加载了本技能，而子代理没有
   `AskUserQuestion`。在回复末尾以简短列表形式给出该问题及其三个选项，
   并且暂不给出结论：调用你的人会询问用户，
   结论等待该回答。

给出验证结论：

- **VERIFIED FIXED** —— 所有适用的检查都表明缺陷已消失：任何相关测试都已运行并通过，并且在步骤 4 要求询问的情况下，用户针对具名构建回答了 `[No longer occurs]`。如果没有运行测试，仅凭该次游玩即为验证——属于手动验证，并如此记录：`[user], manual, build [X]`。仅凭代码路径变更绝不视为通过
- **STILL PRESENT** —— 相关测试在该缺陷的用例上失败，或用户回答了 `[Still occurs]`；修复未解决该问题
- **CANNOT VERIFY** —— 步骤 4 的回答为 `[Not played yet]`：指出缺失或无法运行的内容（无相关测试、`commands.test` 未设置、运行未完成、Visual 或 UI 缺陷），并说明游玩复现步骤即可确定结果——游玩后再次运行 `/bug-report verify [BUG-ID]`

询问："May I update `production/qa/bugs/[bug file]` to set Status: Verified Fixed / Still Present / Cannot Verify?" —— 指出上面找到的文件，无论其填充或 slug 如何。在 Status 之下写入一行 `**Verified by**:`：`[test file(s)] — ran and passed`，或手动验证时写 `[user], manual, build [X]`。

如果为 STILL PRESENT：重新打开该缺陷，将 Status 设回 Open，并建议重新运行 `/hotfix [BUG-ID]`。

---

## 阶段 2D：关闭模式

读取缺陷文件，按验证模式中的方式通过编号查找。关闭前确认 Status 为 `Verified Fixed`。如果状态为其他任何值，则停止："Bug [ID] must be Verified Fixed before it can be closed. Run `/bug-report verify [BUG-ID]` first."

展示下方的关闭记录和 Status 变更，然后询问："May I update `production/qa/bugs/[bug file]` to mark it Closed?" 在得到肯定回答之前不写入任何内容；若回答否，则停止——该缺陷保持 Verified Fixed。

若回答是，则将关闭记录追加到缺陷文件：

```markdown
## Closure Record
**Closed**: [date]
**Resolution**: Fixed — [one-line description of what was changed]
**Fix commit / PR**: [if known]
**Verified by**: [the verify record's `**Verified by**:` line — the test that ran and passed, or "[user], manual, build [X]"]
**Closed by**: [user]
**Regression test**: [test file path, or "Manual verification" when verify recorded a manual play]
**Status**: Closed
```

然后将顶层的 `**Status**:` 字段更新为 `**Status**: Closed`。

关闭后，检查 `production/qa/bug-triage-*.md` —— 如果该缺陷出现在某个未关闭的分诊报告中，请注明："Bug [ID] is referenced in the triage report. Run `/bug-triage` to refresh the open bug count."

---

## 阶段 3：保存报告

向用户展示已完成的缺陷报告。

**在询问之前分配 ID**：Glob `production/qa/bugs/BUG-*.md`，取
最大编号加 1，零填充至四位（没有文件时为 `BUG-0001`）。一次运行中的多份报告
（分析模式）从该编号起依次取连续 ID，每份一个——绝不要两次使用同一 ID。

询问："May I write this to `production/qa/bugs/BUG-[NNNN].md`?" 对于多份
报告，只询问一次并列出每个文件："May I write these to
`production/qa/bugs/BUG-[NNNN].md`, `production/qa/bugs/BUG-[NNNN+1].md`, …?"

若回答是，则写入文件，必要时创建目录。结论：**COMPLETE** —— 缺陷报告已归档。

若回答否，则在此停止。结论：**BLOCKED** —— 用户拒绝写入。

---

## 阶段 4：后续步骤

保存后，根据模式给出建议：

**归档后（描述/分析模式）：**
- 运行 `/bug-triage` 与现有未关闭缺陷一起排定优先级
- 如果为 S1 或 S2：运行 `/hotfix [BUG-ID]` 进入紧急修复流程

**修复缺陷后（开发者确认修复已合入）：**
- 运行 `/bug-report verify [BUG-ID]` —— 在关闭前确认修复确实有效
- 绝不要在未验证的情况下将缺陷标记为已关闭——未通过验证的修复仍为 Open

**验证返回 CANNOT VERIFY 后：**
- 在包含该修复的构建上游玩复现步骤，然后再次运行 `/bug-report verify [BUG-ID]` 并回答其问题

**验证返回 VERIFIED FIXED 后：**
- 运行 `/bug-report close [BUG-ID]` —— 写入关闭记录并更新状态
- 运行 `/bug-triage` 刷新未关闭缺陷计数并将其从活动列表中移除
