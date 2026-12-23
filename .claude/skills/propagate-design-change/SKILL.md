---
name: propagate-design-change
description: "Finds architecture decisions (ADRs) made stale by a changed GDD and walks through resolving each. Use when the user changed a number or rule in a GDD and asks which ADRs or architecture decisions are now out of date."
argument-hint: "[path/to/changed-gdd.md] [--review full|lean|solo]"
user-invocable: true
allowed-tools: Read, Glob, Grep, Write, Edit, Agent, AskUserQuestion, Bash(bash "*/.claude/skills/propagate-design-change/../../hooks/yaml-helper.sh" resolve_config *), Bash(git diff *), Bash(git log *), Bash(bash .claude/scripts/adr-status.sh*), Bash(bash .claude/scripts/md-section.sh *)
model: sonnet
---

!`bash "${CLAUDE_SKILL_DIR}/../../hooks/yaml-helper.sh" resolve_config --keys review_mode,review_gate,automation,automation_always_ask,workflow,system_overrides`

以上为解析结果——直接使用；`--review` 会在本次运行中覆盖 `review_mode`。若无
配置块 → 使用 `.claude/docs/config-resolution.md` 中的默认值。

使用提问工具提问。若没有该工具，则列出带编号的选项并结束本轮以等待回答。被跳过或
被关闭的问题不算回答：请用纯文本再次提问。

# 传播设计变更

当 GDD 发生变化时，依据它编写的架构决策可能不再成立。本技能会找出该变更触及的
每一个 ADR，将 ADR 原先的假设与 GDD 当前的说法进行比对，并逐一引导用户处理。

**示例：** `/propagate-design-change design/gdd/combat-system.md`

提问遵循 `.claude/docs/automation-modes.md`（collaborative 总是提问，guided 在重大
选择时提问，autonomous 记录后继续；`automation_always_ask` 类别总是提问：此处的
ADR 影响属于 `schema_changes` 和 `architecture_decisions`）。

**层级。** 取变更 GDD 所属系统的 `workflow`：若有其 `system_overrides` 行则用该行，
否则用项目值。被固定为 `minimal` 的系统即使在 `standard` 项目上也没有 ADR。`full`
检查每一个 ADR；`standard` 检查关键的（Foundation 层）ADR 以及任何提及该变更 GDD
的 ADR；`minimal` 无需检查（第 4 阶段）。

## 第 1 阶段：GDD 路径

技能名之后输入的文本，去掉任何 `--review <mode>` 组合，即为变更的 GDD。它是必填项。
缺失时："用法：`/propagate-design-change design/gdd/[system].md` —— 请给出发生变更的
GDD 路径。" 不是文件时："[path] 未找到。请检查路径后重试。"

## 第 2 阶段：变更内容

询问 git，绝不要用肉眼比对两份完整文档：

```bash
git diff HEAD -- design/gdd/[filename].md
```

为空：变更可能已经提交，因此扩大到最近一次触及它的提交：
`git diff HEAD~1 HEAD -- design/gdd/[filename].md`。

- 完全没有历史记录（`git log --oneline -1 -- design/gdd/[filename].md` 无输出）：
  "git 中没有先前版本——这是一个新的 GDD，而非修订。无需传播。" 停止。
- 有历史记录，但两个 diff 都为空：报告 "`[file]` 没有未提交的变更或最近一次提交的
  变更"，并询问要传播哪个修订版本。空 diff 意味着*此处*没有变化，而非没有受到影响。

从各个 hunk 中：`@@` 头部指明了每处变更所在的章节，因此变更章节列表直接来自 diff
本身。没有 hunk 的章节按构造即为未变更。仅当某个 hunk 无法单独理解时（例如一个变更
的数字，其含义取决于它上方的规则），才读取其周围的章节，且只读该章节：
`bash .claude/scripts/md-section.sh extract design/gdd/[file].md "[Section]"`。

## 第 3 阶段：变更摘要

```
## Change Summary: [GDD filename]
Date of revision: [today]

Changed sections:
- [Section]: [what changed — new rule, removed rule, formula modified, …]

Unchanged sections:
- [Section]

Key changes affecting architecture:
- [change likely to affect ADRs]
```

**使用这些事实的其他 GDD。** 当 `design/registry/entities.yaml` 不存在或没有条目时
（在 `/design-system` 填充它之前，它作为空存根发布），跳过此项；下方的 ADR 检查仍会
运行。否则，它记录了哪些 GDD 依赖本系统的事实：在其中搜索
`source: design/gdd/[filename]`。对于本 GDD 所拥有、且其值被 diff 改变的每个实体、
常量或公式，其 `referenced_by:` 列表列出了现在可能与之不一致的 GDD。将它们列在
"需要重新检查的下游 GDD" 之下。

## 第 4 阶段：范围内的 ADR

`bash .claude/scripts/adr-status.sh` 列出每个 ADR 及其状态、层级和缺失的章节。

- **`full`：** 每一个 ADR。
- **`standard`：** 关键的（`layer` 列为 Foundation，或没有层级：存疑时视为关键）以及
  任何提及该变更 GDD 的 ADR。
- **`minimal`：** 报告 "minimal 工作流下不进行 ADR 检查——设计变更已记录；无架构影响
  分析。" 停止。

先确定分母：它们的数量即 **N**。N 为 0 时："在 `docs/architecture/` 中未找到 ADR——
无需检查。" 停止。

**哪些引用了本 GDD。** 无需阅读整个 ADR：

1. 每个 ADR 的 GDD Requirements Addressed 章节
   （`bash .claude/scripts/md-section.sh extract <adr> "GDD Requirements Addressed"`），
   查找提及该变更 GDD 的行；
2. 在所有 ADR 中搜索该变更 GDD 的文件名，以捕获在正文中引用它但没有表格行的 ADR。

两者的并集即为受影响集合 **M**。

| 结果 | 含义 | 操作 |
|---|---|---|
| **M ≥ 1** | 正常。 | 继续。其余 N − M 个不在本次检查范围内：绝不要将它们描述为已验证未受影响。 |
| **M = 0**，且范围内每个 ADR 都缺少 GDD Requirements Addressed（`missing` 列） | 无法计算可追溯性。 | "找到 [N] 个 ADR，均没有 'GDD Requirements Addressed' 章节——无法计算可追溯性（这是预生产阶段的关卡阻塞项）。运行 `/architecture-decision retrofit [adr]`。" 停止。 |
| **M = 0**，章节存在 | 没有 ADR 引用本 GDD。 | "没有 ADR 引用 [gdd]——无架构影响。" 停止。 |

当 `docs/architecture/requirements-traceability.md` 存在时读取它。

报告："已检查 [N] 个 ADR。[M] 个引用了 [gdd filename]（[X] 个在需求表中，[Y] 个仅在
正文中）。"

## 第 5 阶段：影响分析

对于 **M** 中的每个 ADR，用 `md-section.sh extract` 读取其 Context、Decision 和
Consequences 章节：判断某个决策是否仍然成立需要其推理过程，绝不只是它的表格行。然后，
对于它列出的来自该变更 GDD 的每项需求：

1. 该需求在当前 GDD 中是否仍然存在？
2. 编写该 ADR 时 GDD 是怎么说的，现在又是怎么说的？
3. 该决策是否仍然成立？

对每个 ADR 进行分类：

| 状态 | 含义 |
|--------|---------|
| ✅ **仍然有效** | 该变更未触及本 ADR 所决定的内容 |
| ⚠️ **需要审查** | 该变更可能影响它；需要人工判断 |
| 🔴 **可能已被取代** | 该变更与本 ADR 的假设相矛盾 |

```
### ADR-NNNN: [title]
Status: [Still Valid | Needs Review | Likely Superseded]

What the ADR assumed about this GDD:
  "[quote from its GDD Requirements Addressed or Context]"

What the GDD now says:
  "[quote from the current GDD]"

Assessment:
  [whether the decision still holds, and why]

Recommended action:
  [Keep as-is | Review and update | Mark Superseded and write a new ADR]
```

## 第 6 阶段：影响报告，然后是审查

在询问任何操作之前先展示完整报告：

```
## Design Change Impact Report
GDD: [filename]
Date: [today]
Changes detected: [N sections changed]
ADRs referencing this GDD: [M]

### Not Affected
[ADRs whose decisions still hold]

### Needs Review ([count])
[ADRs that may need updating]

### Likely Superseded ([count])
[ADRs whose assumptions the change contradicts]
```

**技术审查。** 读取上方的 `review_gate` 行。`skill-gates=skip`（solo 或 lean）：不
使用 agent；注明 `TD-CHANGE-IMPACT skipped — [Solo | Lean] mode`。`skill-gates=run`：
将审查交给 `technical-director` agent，关卡为 **TD-CHANGE-IMPACT**
（`.claude/docs/director-gates/td-change-impact.md`；该 agent 会自行读取它）。简报：

- **目标：** 在用户依据影响报告采取行动之前检查该报告。
- **提供给它：** 上述完整报告：变更摘要、每个受影响 ADR 及其分类和建议操作。
- **检查：** 没有 ADR 被低估分类；建议操作合理；没有遗漏对其他 ADR 或系统的连带影响。
- **返回：** APPROVE、CONCERNS、REJECT，或 NOT ASSESSED 并指明缺失的输入。
- **边界：** 它不编辑任何文件。

根据裁决采取行动：

- **APPROVE：** 进入第 7 阶段。
- **CONCERNS：** 展示被标记的 ADR 或操作，并询问："你希望如何继续？" 选项：修订
  影响评估 / 接受并保留所注明的顾虑 / 进一步讨论。
- **REJECT：** 不要进入第 7 阶段；先重新分析影响。
- **NOT ASSESSED：** 它不算批准（`.claude/docs/director-gates.md`）。指明缺失了什么，
  然后补充它并重新运行审查；或者，当用户选择在没有它的情况下继续时，进入第 7 阶段，
  并在报告和最终裁决行中注明 `TD-CHANGE-IMPACT: NOT ASSESSED — [input]`。

## 第 7 阶段：逐个处理 ADR

对于每个标记为需要审查或可能已被取代的 ADR，逐一询问："ADR-NNNN（[title]）——
[status]。你希望如何处理？" 选项：

- 将其标记为已被取代（我会编写新的 ADR）
- 就地更新它（小幅修订）：注明需要修订的内容；由用户编辑
- 保持原样（该变更不影响此决策）
- 暂时跳过（稍后再处理）

**标记为已被取代。** 询问 "我可以将 [ADR file] 的 Status 设为 Superseded 吗？" 若同意，
仅替换其 `## Status` 章节的正文：

```
bash .claude/scripts/md-section.sh replace docs/architecture/[adr-file].md "Status" <<'EOF'
Superseded — replacement pending (see docs/architecture/change-impact-[date]-[system-slug].md)
EOF
```

这是本技能唯一写入的形式。`adr-status.sh` 会将其读取为 Superseded，因此
`/dev-story` 和 `/create-stories` 会阻止那些仍指向它的故事。新的 ADR 写好后，会记录
它取代了哪一个。不要改动 ADR 中的其他任何内容：其内容保持不变。

## 第 8 阶段：可追溯性索引

当 `docs/architecture/requirements-traceability.md` 存在时，询问 "我可以将变更的需求
添加到可追溯性索引中吗？" 若同意，为每项变更的需求添加一行：

```markdown
## Superseded Requirements
| Date | GDD | Requirement | Changed To | ADRs Affected | Resolution |
|------|-----|-------------|------------|---------------|------------|
| [date] | [gdd] | [old requirement text] | [new requirement text] | ADR-NNNN | [Superseded/Updated/Valid] |
```

## 第 9 阶段：变更影响文档

询问 "我可以将变更影响报告写入
`docs/architecture/change-impact-[date]-[system-slug].md` 吗？" 它包含变更摘要、
影响分析、为每个 ADR 选择的处理方式，以及需要编写或更新的 ADR。

## 第 10 阶段：后续事项

根据处理结果：

- 标记为已被取代的 ADR："运行 `/architecture-decision [title]` 编写替代 ADR，然后再次
  运行 `/propagate-design-change` 检查覆盖情况。"
- 需要就地更新的 ADR：每个 ADR 中需要更改的字段。
- 受影响的 ADR 很多："更新完成后运行 `/architecture-review`，检查可追溯性矩阵是否仍然
  自洽。"

在第 9 阶段写入之后以 `Verdict: COMPLETE — change impact report saved` 结束，或在
用户拒绝写入时以 `Verdict: BLOCKED — user declined the write` 结束。
