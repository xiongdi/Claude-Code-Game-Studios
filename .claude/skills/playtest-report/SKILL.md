---
name: playtest-report
description: "Structured playtest report template, or turn existing playtest notes into structured feedback."
argument-hint: "[new|analyze path-to-notes] [--review full|lean|solo]"
user-invocable: true
allowed-tools: Read, Glob, Grep, Write, Agent, AskUserQuestion, Bash(bash "*/.claude/skills/playtest-report/../../hooks/yaml-helper.sh" resolve_config *)
model: sonnet
---

!`bash "${CLAUDE_SKILL_DIR}/../../hooks/yaml-helper.sh" resolve_config --keys review_mode,automation`

以上已解析——按原样使用；`--review` 会覆盖本次运行的 `review_mode`。若无
配置块 → 使用 `.claude/docs/config-resolution.md` 中的默认值。

# 试玩报告



## 阶段 1：解析参数


完整的检查模式请参见 `.claude/docs/director-gates.md`。各个门控定义位于 `.claude/docs/director-gates/[gate-id].md`——被启动的 agent 会读取自己的门控文件；不要在父会话中读取它。


每次 `AskUserQuestion` 调用都遵循 `.claude/docs/automation-modes.md`
（协作模式始终询问 · 引导模式仅询问重大事项 · 自主模式记录并继续；
`automation_always_ask` 类别始终提示）。

确定模式：

- `new` → 生成空白试玩报告模板。此模式在阶段 2A 后结束：
  空白模板没有需要路由、审查或保存的内容。
- `analyze [path]` → 读取原始笔记，并用结构化发现填充模板
- 无参数 → 通过 `AskUserQuestion` 询问：`[A] 新建空白模板` /
  `[B] 分析笔记——我会提供路径`

---

## 阶段 2A：新建模板模式

生成此模板并输出给用户：

```markdown
# Playtest Report

## Session Info
- **Date**: [Date]
- **Build**: [Version/Commit]
- **Duration**: [Time played]
- **Tester**: [Name/ID]
- **Platform**: [PC/Console/Mobile]
- **Input Method**: [KB+M / Gamepad / Touch]
- **Session Type**: [First time / Returning / Targeted test]

## Test Focus
[What specific features or flows were being tested]

## First Impressions (First 5 minutes)
- **Understood the goal?** [Yes/No/Partially]
- **Understood the controls?** [Yes/No/Partially]
- **Emotional response**: [Engaged/Confused/Bored/Frustrated/Excited]
- **Notes**: [Observations]

## Gameplay Flow
### What worked well
- [Observation 1]

### Pain points
- [Issue 1 -- Severity: High/Medium/Low]

### Confusion points
- [Where the player was confused and why]

### Moments of delight
- [What surprised or pleased the player]

## Bugs Encountered
| # | Description | Severity | Reproducible |
|---|-------------|----------|-------------|

## Feature-Specific Feedback
### [Feature 1]
- **Understood purpose?** [Yes/No]
- **Found engaging?** [Yes/No]
- **Suggestions**: [Tester suggestions]

## Quantitative Data (if available)
- **Deaths**: [Count and locations]
- **Time per area**: [Breakdown]
- **Items used**: [What and when]
- **Features discovered vs missed**: [List]

## Overall Assessment
- **Would play again?** [Yes/No/Maybe]
- **Difficulty**: [Too Easy / Just Right / Too Hard]
- **Pacing**: [Too Slow / Good / Too Fast]
- **Session length preference**: [Shorter / Good / Longer]

## Top 3 Priorities from this session
1. [Most important finding]
2. [Second priority]
3. [Third priority]
```

在 `new` 模式下，在此停止并输出：结论：**COMPLETE**——已输出空白模板；未保存任何内容。

---

## 阶段 2B：分析模式

读取所提供路径下的原始笔记。与现有设计文档交叉对照，按章节读取每份文档：使用 Grep 工具查找所需标题（模式 `^#`，内容模式），并使用 offset 和 limit 读取这些范围。用结构化发现填充上述模板。标记任何与设计意图相冲突的试玩观察。

描述缺陷的观察——崩溃、帧率下降、软锁，即明显损坏而非玩法不佳的问题——应放入 **Bugs Encountered** 表格，而不是 Gameplay Flow → Pain points 下，并在阶段 3 中作为 bug 路由。Pain points 用于描述游戏玩起来的感觉。

---

## 阶段 3：行动路由

将所有发现归入四个类别：

- **需要设计变更**——趣味性问题、玩家困惑、损坏的机制、与 GDD 预期体验相冲突的观察
- **平衡调整**——数值感觉不对、难度过于陡峭或过于平缓
- **Bug 报告**——明确且可复现的实现缺陷
- **打磨项**——不阻碍进度，但属于后续需要处理的摩擦或手感问题

呈现分类后的列表，然后进行路由：

- **设计变更：**“对受影响的设计文档运行 `/propagate-design-change [path]`，在做出更改前查找下游影响。”
- **平衡调整：**“运行 `/balance-check [system]`，在调整数值前验证完整的平衡状况。”
- **Bug：**“使用 `/bug-report` 正式跟踪这些问题。”
- **打磨项：**“当团队进入该阶段时，将其添加到 `production/` 中的打磨待办列表。”

---

## 阶段 3b：创意总监玩家体验审查

**审查模式检查**——在启动 CD-PLAYTEST 之前应用：
- `solo` → 跳过。注明：“CD-PLAYTEST 已跳过——单人模式。”继续到阶段 4（保存报告）。
- `lean` → 跳过（不是 PHASE-GATE）。注明：“CD-PLAYTEST 已跳过——精简模式。”继续到阶段 4（保存报告）。
- `full` → 照常启动。

对发现进行分类后，使用门控 **CD-PLAYTEST**（`.claude/docs/director-gates/cd-playtest.md`）通过 `Agent` 启动 `creative-director`。

传入：结构化报告内容、游戏支柱与核心幻想（来自
`design/gdd/game-concept.md`）、正在测试的具体假设。**如果
`game-concept.md` 不存在**——在 `minimal` 模式下这是预期情况，此时
`design/game-brief.md` 会替代它——则简报没有支柱：改为传入其
pitch 及其“面向谁 / 他们感受什么”那一行，并说明
它们代替支柱。如果两份文档都不存在，请在提示中说明：
*“没有可用的支柱——仅根据假设进行评估。”* 如果对支柱保持沉默，
导演门控会自行编造支柱。

在保存报告之前呈现创意总监的评估。如果为 CONCERNS 或 REJECT，则在报告中添加 `## Creative Director Assessment` 章节，记录结论和反馈。如果为 APPROVE，则在报告中注明批准。如果为 NOT ASSESSED（导演缺少某项输入——`.claude/docs/director-gates.md`），则添加相同章节并说明缺少什么；这不属于批准。

---

## 阶段 4：保存报告

询问：“我可以将此试玩报告写入 `production/qa/playtests/playtest-[date]-[tester].md` 吗？”

如果同意，则写入文件，必要时创建目录。

---

## 阶段 5：后续步骤

结论：**COMPLETE**——已生成试玩报告。

- 首先处理优先级最高的发现类别。
- 处理设计变更后：对更新后的 GDD 重新运行 `/design-review`。
- 修复 bug 后：重新运行 `/bug-triage` 以更新优先级。
