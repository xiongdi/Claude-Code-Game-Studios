---
name: scope-check
description: "Scope creep check — current scope versus the original plan. Flags additions, quantifies bloat, recommends cuts. 'Any scope creep?' Finishing a game from its brief is /cut's."
argument-hint: "[feature-name or sprint-N]"
user-invocable: true
allowed-tools: Read, Glob, Grep, Bash(git log *)
model: haiku
---

# 范围检查

此技能为只读——它报告发现但不写入任何文件。

将原始计划范围与当前状态进行对比，以检测、量化并分诊范围蔓延。

**参数：** `$ARGUMENTS` — 整个字符串：功能名称（可能包含多个单词）、冲刺编号或里程碑名称。

---

## 阶段 1：查找原始计划

为给定参数定位基线范围文档：

- **功能名称** → 读取 `design/gdd/[feature].md` 或 `design/` 中的匹配文件
- **冲刺编号**（例如 `sprint-3`）→ 读取 `production/sprints/sprint-003.md`（`/sprint-plan` 写入的名称）或类似文件
- **里程碑** → 读取 `production/milestones/[name].md`

如果未找到文档，报告缺失的文件并停止。没有可对比的基线时不要继续。按章节读取 GDD：使用 Grep 工具（模式 `^#`，内容模式）找到所需标题，然后用 offset 和 limit 读取这些范围。

---

## 阶段 2：读取当前状态

检查实际已实现或正在进行的内容：

- 扫描代码库中与该功能/冲刺相关的文件
- 读取与此工作相关的提交的 git log（`git log --oneline --since=[start-date]`）
- 检查指示未完成范围新增的 TODO/FIXME 注释
- 如果该功能处于冲刺中期，检查当前冲刺计划

---

## 阶段 3：对比原始范围与当前范围

生成对比报告：

```markdown
## Scope Check: [Feature/Sprint Name]
Generated: [Date]

### Original Scope
[List of items from the original plan]

### Current Scope
[List of items currently implemented or in progress]

> **If Phase 4 will return NOT ASSESSED, do not render the numeric block below.**
> Replace the counts and the Bloat Score with
> `[Baseline | Current state] unusable — see verdict` (whichever side could not
> be read) and give the reason. A rendered
> `Original items: 0 / Net scope change: 0%` one section above a NOT ASSESSED
> verdict re-creates the exact "0% reads as on track" hazard Phase 4 exists to
> kill, one phase earlier — and readers trust a number over a caveat.

### Scope Additions (not in original plan)
| Addition | Source | When | Justified? | Effort |
|----------|--------|------|------------|--------|
| [item] | [commit/person] | [date] | [Yes/No/Unclear] | [S/M/L] |

### Scope Removals (in original but dropped)
| Removed Item | Reason | Impact |
|-------------|--------|--------|
| [item] | [why removed] | [what's affected] |

### Bloat Score
- Original items: [N]
- Current items: [N]
- Items added: [N] (+[X]%)
- Items removed: [N]
- Net scope change: [+/-N] ([X]%)

### Risk Assessment
- **Schedule Risk**: [Low/Medium/High] — [explanation]
- **Quality Risk**: [Low/Medium/High] — [explanation]
- **Integration Risk**: [Low/Medium/High] — [explanation]

### Recommendations
1. **Cut**: [Items that should be removed to stay on schedule]
2. **Defer**: [Items that can move to a future sprint/version]
3. **Keep**: [Additions that are genuinely necessary]
4. **Flag**: [Items that need a decision from producer/creative-director]
```

---

## 阶段 4：判定

根据净范围变化分配一个规范判定：

| 净变化 | 判定 | 含义 |
|-----------|---------|---------|
| ≤10% | **PASS** | 正常推进——在可接受的偏差范围内 |
| >10–25% | **CONCERNS** | 轻微蔓延——可通过有针对性的削减来管理 |
| >25–50% | **FAIL** | 显著蔓延——必须削减或正式延长时间线 |
| >50% | **FAIL** | 失控——停止、重新规划、上报给制作人 |

**在应用该表格之前，先检查该百分比是否有意义。** 在以下任一情况下，改为输出 **NOT ASSESSED**——绝不输出计算出的百分比：

- **基线文档存在但未列举任何范围条目**（全是标题、占位符或 `[TO BE CONFIGURED]`）。阶段 1 在文件*缺失*时停止；这里是文件存在但为空的情况，而且它更危险，因为零条目会得出 0% 的净变化，渲染为 **PASS——正常推进**。什么都没比较。什么都没在正轨上。
- **无法确定当前状态**——没有相关源文件、窗口内没有提交、没有正在进行的内容可读。将真实基线与无法读取的现状对比，不是 0% 的变化，也不是零个当前条目计算出的 −100%——表格会把两者都读作 PASS。
- 分母因任何其他原因而为零。从零个基线条目计算出的百分比不是一个小数字；它根本不是一个数字。

`NOT ASSESSED` **优先于 PASS**（从未发生的对比并未证明范围在正轨上），且**低于 CONCERNS 和 FAIL**（可测量的蔓延比不可测量的基线更具可操作性）。

醒目地输出判定：

```
**Scope Verdict: [PASS / CONCERNS / NOT ASSESSED / FAIL]**
Net change: [+X%] — [On Track / Minor Creep / Significant Creep / Out of Control]
           [or: NOT ASSESSED — [which side could not be read, and why]]
```

---

## 阶段 5：后续步骤

呈现报告后，提供具体的后续行动：

- **PASS** → 无需操作。建议在下一个里程碑前重新运行。
- **NOT ASSESSED** → 说明哪一侧无法读取以及如何修复（填充基线文档，或将技能指向工作实际所在的位置）。不要针对相同输入提供重新运行——它会产生同样的非答案。
- **CONCERNS** → 提供识别削减比最佳的 2–3 项新增内容。引用 `/sprint-plan update` 以正式重新确定范围（如果项目没有冲刺计划，如默认最小工作流，则通过编辑简报的构建顺序来重新确定范围）。
- **FAIL** → 建议上报给制作人。引用 `/sprint-plan update` 进行重新规划（如果项目没有冲刺计划，如默认最小工作流，则编辑简报的构建顺序）或 `/estimate` 重新建立时间线基线。

除 NOT ASSESSED 外，每个判定都以以下内容结尾：
> "Run `/scope-check [name]` again after cuts are made to verify the verdict improves."

（NOT ASSESSED 以上述可使它可评估的内容结尾——针对相同输入重新运行会重复该非答案。）

---

### 规则

- 范围蔓延是没有相应削减或时间线延长的新增内容
- 并非所有新增都是坏事——有些是发现的需求。但它们必须被承认并计入
- 在建议削减时，优先保留核心玩家体验而非锦上添花的内容
- 始终量化范围变化——"感觉变大了"不可操作，"+35% 条目"才可操作
