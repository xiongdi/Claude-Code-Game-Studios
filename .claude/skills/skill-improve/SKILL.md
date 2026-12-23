---
name: skill-improve
description: "Improve a skill via a test-fix-retest loop — static checks, targeted fixes, keep or revert on score change."
argument-hint: "[skill-name]"
user-invocable: true
allowed-tools: Read, Glob, Grep, Write, Bash(bash "*/.claude/skills/skill-improve/../../hooks/yaml-helper.sh" resolve_config *)
model: sonnet
---

!`bash "${CLAUDE_SKILL_DIR}/../../hooks/yaml-helper.sh" resolve_config --keys automation`

**自动化模式**：解析 `modes.automation`（`project.local.yaml` →
`project.yaml` → 默认 `collaborative`）。每次 `AskUserQuestion` 调用和
每次文件写入都遵循 `.claude/docs/automation-modes.md`
（collaborative 始终询问 · guided 仅重大事项询问 · autonomous 记录并继续；
`automation_always_ask` 类别始终提示）。

# Skill Improve

对单个 skill 运行改进循环：
测试 → 修复 → 重新测试 → 保留或回退。

其分数来自 `/skill-test` 的静态检查和类别检查，这些检查读取 skill 而非运行它：
分数更高意味着 skill 写得更好，而非证明其行为更好。要检查行为，请在改动前后
用真实请求运行该 skill。

---

## 阶段 1：解析参数

从第一个参数读取 skill 名称。若缺失，输出用法并停止：

```
Usage: /skill-improve [skill-name]
Example: /skill-improve tech-debt
```

验证 `.claude/skills/[name]/SKILL.md` 存在。若不存在，停止并提示：
"Skill '[name]' not found."

Glob `CCGS Skill Testing Framework/catalog.yaml`。若存在，先说明：
"`CCGS Skill Testing Framework/` 在 1.2.0 中已重命名为 `studio-tests/`，本
skill 只读取 `studio-tests/`。请将你写在那里的任何 spec 移过去；UPGRADING.md
（v1.1.3 → v1.2.0，`studio-tests/`）说明了如何操作。" 然后继续。

---

## 阶段 2：基线测试

运行 `/skill-test static [name]` 并记录基线分数：
- FAIL 数量
- WARN 数量
- 具体哪些检查失败（检查 1–7）

向用户显示：
```
Static baseline:   [N] failures, [M] warnings
Failing: Check 4 (no ask-before-write), Check 5 (no handoff)
```

若静态结果为 **NOT ASSESSED**（无法读取或解析 skill 文件），停止并连同原因
报告：没有可改进的分数，而一个没人能读取的文件得到 0 个 FAIL 并不是干净的结果。

若基线为 0 个 FAIL 且 0 个 WARN，说明这一点并进入阶段 2b。

### 阶段 2b：类别基线

在 `studio-tests/catalog.yaml` 中查找该 skill 的 `category:` 字段。

若未找到 `category:` 字段，显示：
"Category: not yet assigned — skipping category checks."
并跳到阶段 3。

若找到类别，运行 `/skill-test category [name]` 并记录类别基线：
- FAIL 数量
- WARN 数量
- 具体哪些类别评分指标失败

向用户显示：
```
Category baseline: [N] failures, [M] warnings  ([category] rubric)
```

类别结果为 **NOT ASSESSED**（skill-test 找不到或无法应用的评分细则部分）时，
连同原因报告，且不视为零：此时该类别维度从下方的"已通过"中排除。

若静态和类别基线均为 0 个 FAIL 且 0 个 WARN —— 且两者都不是 NOT ASSESSED —— 停止：
"This skill already passes all static and category checks. No improvements needed."

---

## 阶段 3：诊断

读取完整 skill：`.claude/skills/[name]/SKILL.md` 及其 `references/` 文件夹中的
每个文件（若有）—— 最长的 skill 会把每个阶段放在那里。指出每个缺口所在的文件。

对每个失败或警告的**静态**检查，找出确切缺口：

- **检查 1 失败** → 缺少哪个 frontmatter 字段
- **检查 2 失败** → 找到的阶段数 vs. 最低要求
- **检查 3 失败** → skill 正文中任何地方都没有判定关键词
- **检查 4 失败** → allowed-tools 中有 Write 或 Edit，但没有写入前询问的措辞
- **检查 5 警告** → 末尾没有后续步骤或下一步部分
- **检查 6 警告** → 设置了 `context: fork` 但找到的阶段少于 5 个
- **检查 7 警告** → argument-hint 为空或与文档化的模式不匹配

对每个失败或警告的**类别**检查（若阶段 2b 中已分配类别），找出 skill 文本中的
确切缺口。例如：
- 若 G2 失败（gate 模式、director 面板宽度）：skill 正文未根据 `modes.workflow`
  设置 PHASE-GATE 面板的规模（`minimal` 时 PR，`standard` 时 TD + PR，
  `full` 时全部 4 个）
- 若 A2 失败（authoring，没有逐节的 May-I-write）：skill 只在末尾询问一次，而非
  在每次写入节之前询问
- 若 T3 失败（team，未暴露 BLOCKED）：skill 未在 agent 被阻塞时停止依赖工作

在提出任何改动之前，向用户展示完整的合并诊断。

---

## 阶段 4：提出修复

为每个失败和警告编写针对性修复。以清晰标记的前后对比块展示拟议改动。只改动
失败的部分 —— 不要重写已通过的部分。在带有 `references/` 文件夹的 skill 中，
对某阶段步骤的修复应写入该阶段的 `references/` 文件，而不是写回 `SKILL.md`；
下方的问题随后会列出该修复改动的每个文件。

询问："May I write this improved version to `.claude/skills/[name]/SKILL.md`?"

若用户拒绝，在此停止。

---

## 阶段 5：写入并重新测试

记录该修复改动的每个文件的当前内容 —— 确切文本，保留在本对话中 —— 以便阶段 6
可以恢复它。

将改进后的 skill 写入 `.claude/skills/[name]/SKILL.md`，以及该修复改动的每个
`references/` 文件。

重新运行 `/skill-test static [name]` 并记录新的静态分数 —— 以该次运行测得为准，
绝不根据编辑内容声称。
若已分配类别，也重新运行 `/skill-test category [name]` 并记录新的类别分数。

显示对比：
```
Static:   Before [N] failures, [M] warnings  →  After [N'] failures, [M'] warnings
Category: Before [N] failures, [M] warnings  →  After [N'] failures, [M'] warnings  (if applicable)
Combined: [before] → [after] (improved / no change / worse)
```

`[before]` 和 `[after]` 是阶段 6 的合并计数 —— 失败加警告，两个维度 —— 例如
`Combined: 3 → 0 (improved)`。

---

## 阶段 6：判定

计算合并失败总数：静态 FAIL + 类别 FAIL + 静态 WARN + 类别 WARN。
**重新测试返回 NOT ASSESSED**（例如，编辑破坏了 frontmatter 导致文件无法解析）
绝不是改进，无论其计数如何：走下方"未改进"分支。

**若合并分数改善（合并失败计数低于基线）：**
报告："Score improved. Changes kept."
展示每个维度修复内容的摘要。

**若合并分数相同或更差：**
报告："Combined score did not improve."
展示改动了什么以及为何可能没有帮助。
询问："May I restore `.claude/skills/[name]/SKILL.md` to the content it had before this run?"
—— 并列出阶段 5 写入的每个文件。
若同意：用 Write 将阶段 5 记录的内容写回每个文件；若不同意，保持文件为写入后的状态。绝不
`git checkout` 它 —— 那会返回最后一次*已提交*的版本，并丢弃本次运行之前尚未提交的任何编辑。

---

## 阶段 7：下一步

- 运行 `/skill-test static all` 找出下一个有失败的 skill。
- 运行 `/skill-improve [next-name]` 在另一个 skill 上继续循环。
- 运行 `/skill-test audit` 查看整体覆盖进度。
