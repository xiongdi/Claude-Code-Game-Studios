# /design-system — 阶段 5：设计后验证

> 属于 `/design-system` 的一部分。`SKILL.md` 说明了何时阅读本文件；它解析出的设置以及其后续标题下的规则在此处仍然适用。

## 5. 设计后验证

**本文件内容：**

- 5-pre：撰写摘要
- 5a：自检
- 5a-bis：创意总监支柱评审
- 5b：更新实体注册表
- 5c：提供设计评审
- 5d：更新系统索引
- 5e：更新会话状态
- 5f：建议后续步骤

在所有章节写完之后：

### 5-pre：撰写摘要

现在撰写 `## Summary` 及其 `> **Quick reference**` 行——在设计已经存在之后，这样摘要提炼的是真实内容而非意图。此步骤**在每个层级**都会运行，包括 `standard` 以及自愿选择的 `minimal` GDD：摘要正是让后续技能能够扫描 20 份 GDD 并决定完整阅读哪一份的依据（`/create-epics`、`/architecture-review`、`/review-all-gdds` 都会对其执行 grep），因此缺少摘要的 GDD 会悄无声息地迫使这些使用方退回完整阅读。

- **摘要正文**：2–3 句话——这个系统是什么、它为玩家做什么、它为何存在于本游戏中。不要使用行话；没看过该 GDD 的读者应能从中了解它是否与自己的任务相关。
- **快速参考**：`Layer` 和 `Priority` 来自系统索引（`design/gdd/systems-index.md`）；`Key deps` 来自刚刚撰写的依赖关系章节（系统名称，或 `None`）。

替换骨架中的 `[To be designed]` 摘要占位符。然后像对待其他章节一样，应用章节循环中的写入步骤。

### 5a：自检

从文件中重新读取完整的 GDD（不要凭对话记忆——文件才是事实来源）。此步骤需要整份 GDD：按标题分段读取（使用 Grep 工具查找：模式 `^#`，内容模式），因为对超过 40 KB 的文件执行整文件 Read 会被拒绝。验证：
- `## Summary` 及其快速参考已填写（不是占位符）
- **本系统有效层级所要求的**每个章节都有真实内容（不是占位符）——§1：`full` 为 8 个，`standard` 为 5 个 + 条件性公式，自愿选择的 `minimal` 为 5 个。不要按固定的 8 个来验证：低于 `full` 时，那样会把一份正确撰写的 GDD 报告为不完整
- 公式引用了已定义的变量
- 边界情况都有解决方案
- 依赖关系都列出了接口
- 验收标准是可测试的

### 5a-bis：创意总监支柱评审

**评审模式检查**——在运行 CD-GDD-ALIGN 之前应用：
- `solo` → 跳过。注明："CD-GDD-ALIGN skipped — Solo mode." 继续执行步骤 5b。
- `lean` → 跳过（不是 PHASE-GATE）。注明："CD-GDD-ALIGN skipped — Lean mode." 继续执行步骤 5b。
- `full` → 按以下方式运行。

在最终确定 GDD 之前，由你自己在此对话中运行门禁 **CD-GDD-ALIGN**——不要为此启动 `creative-director` 或任何代理；门禁文件中关于由启动的代理读取它的说明，以及门禁索引中的启动步骤，在本技能中不适用。阅读 `.claude/docs/director-gates/cd-gdd-align.md`，并将其 Prompt 作为检查清单，结合 `references/lens-creative-director.md` 中的 CD-GDD-ALIGN 部分，应用于磁盘上已写好的 GDD（按章节重新读取），对照游戏支柱（来自 `design/gdd/game-concept.md` 或 `design/gdd/game-pillars.md`；若两者都不存在，则使用 `design/game-brief.md` 中的推介和"what they feel"一行）、MDA 美学目标，以及 GDD 的玩家幻想章节——或者，当本层级未撰写该章节时，说明这一点。为每项发现指明其所属章节。

按照 `director-gates.md` 中的标准规则处理裁决（APPROVE / CONCERNS / REJECT）。
在 `Revise flagged items` 时，或为解决 REJECT，每个被标记的章节都要重新运行其章节循环——按其章节的评审模式检查所指示的方式咨询其专家——并在写入它的 Edit 之前，通过其"Approve the [Section Name] section?"控件重新批准；然后记录 `REVISED [date]`。
`NOT ASSESSED` 的回答永远不是批准：指明缺失的输入，然后补充它并重新运行门禁，或记录 `NOT ASSESSED`。
解决之后，在 GDD 状态头部记录裁决：
`> **Creative Director Review (CD-GDD-ALIGN)**: APPROVED [date] / CONCERNS (accepted) [date] / REVISED [date] / NOT ASSESSED [date] — [missing input]`

---

### 5b：更新实体注册表

扫描已完成的 GDD，找出应被注册的跨系统事实：
- 带有属性或掉落物的具名实体（敌人、NPC、首领）
- 带有数值、权重或类别的具名物品
- 带有已定义变量和输出范围的具名公式
- 在多个位置按值引用的具名常量

**首先检查注册表是否存在**——§2a 在*"如果它存在"*时读取它，而此步骤需要同样的防护。在 `standard` 及以下层级，该文件常常不存在，而对缺失路径执行 grep 不会返回任何内容，这与"尚无候选被注册"无法区分：

- **不存在**——说明这一点，并询问是否创建它：
  *"`design/registry/entities.yaml` 不存在。我可以创建它并写入这 [N] 个条目吗？"* 如果用户拒绝，跳过 5b 并说明注册表未被写入——不要把跳过当作干净通过。
- **存在但为空**——每个列表都是 `[]`，或唯一的匹配位于注释块内。将其视为存在，注册候选条目，但要说明你发现的状态：*"注册表存在且为空——全部 [N] 个条目都是新的。"* 随附模板的注释带有完整成形的示例，引用了 `design/gdd/inventory.md` 并带有看似真实的数值（`base_inventory_slots: 20`、`gold_carry_limit: 9999`），因此 §2a 的注册表 grep 在空注册表上会返回**注释行**——而 §2d 随后会把这些编造的数值呈现给用户，称其为*"These values are locked."* 只匹配位于生效的 `entities:`/`items:`/`formulas:`/`constants:` 键之下的条目，绝不匹配被注释的示例。
- **存在**——对每个候选条目，检查它是否已被注册：

```
Grep pattern="  - name: [candidate_name]" path="design/registry/entities.yaml"
```

呈现一份摘要：
```
Registry candidates from this GDD:
  NEW (not yet registered):
    - [entity_name] [entity]: [attribute]=[value], [attribute]=[value]
    - [item_name] [item]: [attribute]=[value], [attribute]=[value]
    - [formula_name] [formula]: variables=[list], output=[min–max]
  ALREADY REGISTERED (referenced_by will be updated):
    - [constant_name] [constant]: value=[N] ← matches registry ✅
```

询问："我可以更新 `design/registry/entities.yaml`，加入这 [N] 个新条目，并更新现有条目的 `referenced_by` 吗？"（如果文件原本不存在且用户批准创建它，措辞是*创建*而非*更新*，并且没有需要合并的 `referenced_by` 数组。）

如果同意：追加新条目并更新 `referenced_by` 数组。未经先将其作为冲突提出，绝不修改现有的 `value` / 属性字段。

写入之后，运行 `bash .claude/scripts/registry.sh validate`，并在继续之前修复关于本次写入新增或修改条目的每一行（DUPLICATE、STATUS 或 LAYOUT 行，或针对其指明路径的 PATH_MISSING 行）；关于其他条目的行应向用户指明，而不是未经请求就修复。如果脚本缺失或没有输出，说明注册表检查未运行，然后对照文件头部的规则重新读取你写入的条目。

### 5c：提供设计评审

呈现一份完成摘要：

> **GDD Complete: [System Name]**
> - Sections written: [list]
> - Provisional assumptions: [list any assumptions about undesigned dependencies]
> - Cross-system conflicts found: [list or "none"]

> **To validate this GDD, open a fresh Claude Code session and run:**
> `/design-review design/gdd/[system-name].md`
>
> **Never run `/design-review` in the same session as `/design-system`.** The reviewing
> agent must be independent of the authoring context. Running it here would inherit
> the full design history, making independent critique impossible.

**绝不提供在当前会话内运行 `/design-review` 的选项。** 始终引导用户打开一个新窗口。

### 5d：更新系统索引

在 GDD 完成之后（以及可选地经过评审之后）：

**首先检查系统索引是否存在。** §2a 在 `minimal` 时跳过它，因为该层级从不写入它，而此步骤需要与 §5b 相同的防护。这一点在带有 `system_overrides` 提升的 `minimal` 项目上最为重要——此时有效层级为 `standard` 或 `full`，而 §5 中其他任何地方都没有提示该文件可能不存在。

- **不存在**——用一行说明（*"no `design/gdd/systems-index.md` at this workflow tier; nothing to update"*）并跳到 §5e。**不要**提议创建它：`/map-systems` 拥有该文件，而在此处写入的存根会是一个只列出一个系统的系统索引。
- **存在**——继续：

- 按章节读取系统索引：使用 Grep 工具查找你需要的标题（模式 `^#`，内容模式），并用 offset 和 limit 读取这些范围
- 更新目标系统的行：
  - 如果运行了 design-review 且裁决为 APPROVED：Status → "Approved"
  - 如果运行了 design-review 且裁决为 NEEDS REVISION 或 MAJOR REVISION NEEDED：Status → "Needs Revision"（正是这个字符串——`/design-review` 只在修订应用之后才设置 "In Review"）
  - 如果跳过了 design-review：Status → "Designed"（待评审）
  - 如果用户选择了 "I'll review it myself first"：Status → "Designed"
  - Design Doc：链接到 `design/gdd/[system-name].md`
- 更新 Progress Tracker 的计数

询问："我可以更新位于 `design/gdd/systems-index.md` 的系统索引吗？"

### 5e：更新会话状态

用以下内容更新 `production/session-state/active.md`：
- Task: [system-name] GDD
- Status: Complete（如果运行了 design-review 则为 In Review）
- File: design/gdd/[system-name].md
- Sections: [按名称列出实际撰写的章节]——**绝不用固定计数**；§5a 禁止按 `/8` 验证，同样的理由也适用于记录它。低于 `full` 时，一份正确撰写的 GDD 少于 8 个章节，而在会话状态中写入 "All 8 written" 会让下一位读者误以为一份完整的 GDD 是不完整的
- Next: [根据设计顺序建议下一个系统]

### 5f：建议后续步骤

在 `workflow: minimal` 时，当某个故事把你送到这里（一个 `deepen — <system>` 故事），说"Next: type `/dev-story <that story>`"并且不要询问任何内容：除非对方主动要求，否则省略 `/consistency-check` 和 `/gate-check`。否则：

使用 `AskUserQuestion`：
- "What's next?"
  - 选项：
    - "Run `/consistency-check` — verify this GDD's values don't conflict with existing GDDs (recommended before designing the next system)"
    - "Design next system ([next-in-order])" — 如果仍有未设计的系统
    - "Fix review findings" — 如果 design-review 标记了问题
    - "Stop here for this session"
    - "Run `/gate-check`" — 如果已设计了足够多的 MVP 系统

---
