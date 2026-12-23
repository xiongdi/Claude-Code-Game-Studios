---
name: design-review
description: "Reviews one design document for completeness, internal consistency, implementability, and design standards. Before handing to programmers."
argument-hint: "[path-to-design-doc] [--review full|lean|solo]"
user-invocable: true
allowed-tools: Read, Glob, Grep, Write, Edit, Agent, AskUserQuestion, Bash(bash "*/.claude/skills/design-review/../../hooks/yaml-helper.sh" resolve_config *), Bash(bash .claude/scripts/review-receipts.sh check *), Bash(bash .claude/scripts/review-receipts.sh hash *), Bash(bash .claude/scripts/gdd-structure-check.sh *), Bash(grep -E '^  - name:' design/registry/entities.yaml), Bash(grep -n -i -E *)
model: sonnet
---

!`bash "${CLAUDE_SKILL_DIR}/../../hooks/yaml-helper.sh" resolve_config --keys review_mode,automation,workflow,system_overrides`

以上为解析结果——直接使用；`--review` 会覆盖 `review_mode`。`--depth` 是同一标志在 1.1 之前的名称：将 `--depth <mode>` 完全等同于 `--review <mode>` 处理，并说明一次它已被重命名。若两者同时给出，`--review` 优先，`--depth` 被忽略——请说明这一点。无配置块 → 使用 `.claude/docs/config-resolution.md` 中的默认值。

# 设计评审


## 阶段 0：解析参数


完整的检查模式见 `.claude/docs/director-gates.md`。各个门禁的定义位于 `.claude/docs/director-gates/[gate-id].md`——由被派生的 agent 读取其自己的门禁文件；不要在父会话中读取它。


每次 `AskUserQuestion` 调用都遵循 `.claude/docs/automation-modes.md`（协作模式始终询问 · 引导模式仅重大事项询问 · 自主模式记录并继续；`automation_always_ask` 类别始终提示）。

**`workflow`** 针对被评审的 GDD——若配置块中列出了 `<system>` 的 `system_overrides` 行则使用该行，否则使用项目值。校验范围遵循层级：
- `full`——校验全部 8 个章节；任何缺失章节都会阻止批准。
- `standard`——5 个必需章节（Overview、Detailed Rules、Edge Cases、Dependencies、Acceptance Criteria）缺失时阻止批准；仅当系统定义了数值规则（速率、曲线、阈值、成本——类别只是提示，不是判断依据）时，Formulas 缺失才阻止批准；Player Fantasy 和 Tuning Knobs 为建议性（警告，绝不阻止），除非 `workflow_overrides` 要求它们。
- `minimal`——不期望存在 GDD；若存在，则以建议性方式校验 5 个标准章节。

解析出的模式控制本次评审的彻底程度：

- **`full`**：完整评审——所有阶段 + 专家 agent 委派（阶段 3b）
- **`lean`**：所有阶段，无专家 agent——更快，单会话分析
- **`solo`**：仅阶段 1-4，无委派，无阶段 5 下一步提示——在从其他技能内部调用时使用

---

## 阶段 1：加载文档

**先做新鲜度检查——对未变更文档的重复评审会付出全部成本并复现相同结论。** 运行：

```
Bash: bash .claude/scripts/review-receipts.sh check "design/gdd/reviews/[doc-name]-review-log.md" "[target-doc-path]" "design/registry/entities.yaml" ".claude/skills/design-review/SKILL.md"
```

注册表被纳入检查，是因为本次评审会查阅它以获取跨文档事实——一个未变更的 GDD 对照一个*已变更*的注册表评审，可能得出不同结论，因此只有当**每一行**都显示 `UNCHANGED` 时跳过才是安全的（从未存在过的注册表不会出现在输出中，也不会阻止跳过）。本技能文件也被纳入，是因为技能变更后评审方式会不同。该检查还会比较日志中标记的每一个其他文件——相关 GDD、概念或简报以及叙事文件，即先前评审读取过的文件——并对已不存在的文件打印 `GONE:`。

然后读取最新条目的 `Review mode:` 行。仅当该评审的模式与当前解析出的模式相同或更深（`full` > `lean` > `solo`），且其 workflow 相同或更深（`full` > `standard` > `minimal`）时，该评审才**覆盖**本次运行。没有该行的条目写于该行存在之前，不覆盖任何内容。

- **全部 `UNCHANGED`** 且日志最新条目带有结论——将其呈现出来：*"该文档与 [date] 的上次评审（[mode] 评审，结论：[verdict]）逐字节相同。"* 若该结论为 APPROVED 且该评审覆盖本次运行，则通过 `AskUserQuestion` 提供：
  `[A] 使用先前结论（推荐）` / `[B] 仍然重新评审`——
  `guided` 采用 [A] 并注明；`autonomous` 通过 `log_decision` 记录并使用先前结论。若结论为 APPROVED 但本次要求的评审比日志记录的更深，请说明——*"那是一次 [mode] 评审，workflow 为 [tier]；本次运行要求 [mode]，[tier]。"*——并提供 `[A] 以 [mode] 重新评审（推荐）` / `[B] 使用先前的 [mode] 结论`；`guided` 和 `autonomous` 都重新评审（`autonomous` 通过 `log_decision` 记录）。若结论为 NEEDS REVISION 或 MAJOR REVISION NEEDED，请直白说明：该文档自评审失败以来未发生变更——先前的发现仍然成立；下一步是修订文档，而不是重新评审它。提供从日志中显示先前发现的选项。
- **目标文档和本技能文件 `UNCHANGED`，仅注册表或其他被标记的跨文档文件为 `CHANGED`、`NEW` 或 `GONE`**——除跨文档事实外，先前结论仍然成立：对照已变更文件重新核验文档中的值并重新给出结论；若出现冲突或该评审不覆盖本次运行，则升级为完整重新评审。
- **目标文档或本技能文件为 `CHANGED` 或 `NEW`，或 `RECEIPT: NONE`**——继续执行下面的完整评审。**不要提供跳过读取或重新分析未变更章节的部分/增量重新评审。** 按章节范围的重新评审会漏掉完整评审能发现的缺陷，且几乎或完全节省不了什么。"自上次评审以来未变更"仅意味着与当时评审的内容逐字节相同——它并不说明那次评审本身是否完整，而且即使被要求扫描全部内容，注意力也会收窄到被标记的变更上。

完整读取目标设计文档。此步骤需要整个 GDD：按标题分段读取（用 Grep 工具查找：模式 `^#`，content 模式），因为对超过 40 KB 的文件进行整文件 Read 会被拒绝。读取 CLAUDE.md 以了解项目上下文和标准。

**对于跨文档事实，优先使用注册表而非同级 GDD。** 若 `design/registry/entities.yaml` 存在**且列出了本系统的条目**，则对其执行 grep——这些是本 GDD 不得与之矛盾的既定事实，它们取代了通过读取同级 GDD 来重新发现这些事实：
```
Grep pattern="source: design/gdd/[system].md" path="design/registry/entities.yaml" output_mode="content" -A 6
Grep pattern="design/gdd/[system].md" path="design/registry/entities.yaml" output_mode="content" -B 8
```
第一条查找本系统**拥有**的条目——`-A 6` 上下文包含其 `referenced_by:` 块。第二条查找**引用**本系统的条目——`referenced_by:` 是一个块序列（键与其路径位于不同行），因此用 `-B 8` 上下文匹配路径以看到所属条目，而不是用 `referenced_by.*name` 单行匹配（它永远匹配不到块形式）。

**若 `design/registry/entities.yaml` 不存在，或未列出本系统的条目**——该文件以空存根形式发布，因此在 `/design-system` 填充它之前这是默认情况——则回退到读取目标文档在 Dependencies 章节中列出的相关 GDD。将读取范围限定为这些，而不是所有"隐含"的文件。不要对 `design/gdd/` 全部执行 glob 读取。

**依赖图校验：** 对于 Dependencies 章节中列出的每个系统，使用 Glob 检查其 GDD 文件是否存在于 `design/gdd/` 中。标记任何尚不存在的——这些是下游作者将会遇到的断裂引用。

**设定/叙事一致性：** 若 `design/gdd/game-concept.md`（或在 `rigor: minimal` 时的一页简报 `design/game-brief.md`）或 `design/narrative/` 中的任何文件存在，则读取它。记录本 GDD 中任何与既定世界规则、基调或设计支柱相矛盾的机制选择。在阶段 3b 中将此上下文传递给 `game-designer`。

**先前评审检查：** 检查 `design/gdd/reviews/[doc-name]-review-log.md` 是否存在。若存在，读取最近一条条目——记录给出的结论以及列出的阻塞项。本次会话是一次重新评审；跟踪先前条目是否已得到处理。

---

## 阶段 2：完整性检查

**步骤 2a——以确定性方式收集章节存在情况（不读取文档）：**

```
Bash: bash .claude/scripts/gdd-structure-check.sh [target-doc-path]
```

它打印一个 `PRESENT:` 列表，并在适用时打印 `ABSENT:` 列表和 `PLACEHOLDER:` 列表（存在但仅包含 `[To be designed]` 的章节：尚未编写，因此在检查清单中将其视为缺失）。它仅报告**存在情况**，不做 REQUIRED/ADVISORY 判断——那是步骤 2b 的工作。它已经接受 `## Detailed Design` 作为满足 `Detailed Rules` 要求，因此不要将其标记为缺失。

**步骤 2b——应用层级。** 使用步骤 2a 的列表，对照下面的设计文档标准检查清单进行评估。**按解析出的 workflow 层级（阶段 0）将每个章节标记为 REQUIRED 或 ADVISORY。** 缺失的 REQUIRED 章节会阻止批准；缺失的 ADVISORY 章节作为建议呈现，但不阻止批准。

被报告为 PRESENT 的章节若只是空标题，仍可能评审失败——对结论实际依赖的任何章节进行抽查阅读。

- [ ] 有 Overview 章节（一段摘要）——所有层级均为 REQUIRED
- [ ] 有 Player Fantasy 章节（预期感受）——`full` 为 REQUIRED；`standard` 为 ADVISORY
- [ ] 有 Detailed Rules 章节（无歧义的机制）——`full`/`standard` 为 REQUIRED。GDD 模板将此章节命名为 `## Detailed Design`（它包含 Core Rules / States / Interactions 子标题）；接受**任一**标题作为满足此要求——当存在 `## Detailed Design` 章节时，不要将 "Detailed Rules" 标记为缺失。
- [ ] 有 Formulas 章节（所有数学均以变量定义）——`full` 为 REQUIRED；在 `standard` 下，只要系统定义了数值规则（速率、曲线、阈值、成本、伤害、掉落权重）即为 REQUIRED，否则为 ADVISORY。系统的 `Category` 只是提示，不是判断依据——不要仅凭类别标记就判定此项通过
- [ ] 有 Edge Cases 章节（处理异常情况）——`full`/`standard` 为 REQUIRED
- [ ] 有 Dependencies 章节（列出其他系统）——`full`/`standard` 为 REQUIRED
- [ ] 有 Tuning Knobs 章节（识别可配置值）——`full` 为 REQUIRED；`standard` 为 ADVISORY，除非 `workflow_overrides.tuning_knobs`
- [ ] 有 Acceptance Criteria 章节（可测试的成功条件）——`full`/`standard` 为 REQUIRED

---

## 阶段 3：一致性与可实现性

**内部一致性：**
- 公式产生的值是否与所描述的行为相符？
- 边界情况是否与主要规则矛盾？
- 依赖是否双向（另一个系统是否知道本系统）？

**可实现性：**
- 规则是否足够精确，使程序员无需猜测即可实现？
- 是否存在细节缺失的"含糊其辞"章节？
- 是否考虑了性能影响？
- 每条验收标准是否可独立测试？标记每一条不可独立测试的，并引用它——"感觉平衡"、"正常工作"、"性能良好"都不是标准——并给出可度量的改写。在 `full` 模式下 `qa-lead` 也会检查它们（阶段 3b）；在 `lean` 和 `solo` 模式下没有专家运行，因此此主评审检查是唯一的检查。

**跨系统一致性：**
- 这是否与任何现有机制冲突？
- 这是否与其他系统产生非预期的交互？
- 这是否与游戏既定的基调和支柱一致？

**注册表值，无论 GDD 在何处陈述它们。** 在表格、目录条目或变体说明中重述的值，与 Detailed Rules 中的值一样，都会与注册表矛盾，而按章节阅读使这些正文很容易被略读。列出注册表的条目名称（`grep -E '^  - name:' design/registry/entities.yaml`），然后对整个目标文档一次性搜索所有这些名称及其携带的数值键，不区分大小写，将每个 `_` 写作 `[_ ]`，以便 `goblin_scout` 也能匹配 "Goblin scouts"：

```
grep -n -i -E 'goblin[_ ]scout|iron[_ ]sword|health|value[_ ]gold' [target-doc-path]
```

无论它位于哪个章节，都将它打印的每一行与注册表核对。若某行给某条目赋予了不同的值，即使只是针对一个房间、变体、等级或例外，也与所属 GDD 矛盾：将其列在 Required Before Implementation 下，附上行号、本文档的值和注册表的值。若没有注册表条目，则对相关 GDD 定义的实体和值运行同样的搜索。

---

## 阶段 3b：对抗性专家评审（仅 full 模式）

**在 `lean` 或 `solo` 模式下跳过此阶段。**

**此阶段在 full 模式下是强制性的。** 不要跳过它。

**在派生任何 agent 之前**，打印此通知：
> "完整评审：正在并行派生专家 agent。这通常需要 8–15 分钟。使用 `--review lean` 可获得更快的单会话分析。"

### 步骤 1——识别 GDD 涉及的所有领域

使用**已在阶段 1 加载的 GDD**——不要重新读取它——识别存在的每个领域。一个 GDD 可以同时涉及多个领域——要彻底。常见信号：

| 若 GDD 包含…… | 派生这些 agent |
|------------------------|-------------------|
| 成本、价格、掉落、奖励、经济 | `economy-designer` |
| 战斗属性、伤害、生命值、DPS | `game-designer`、`systems-designer` |
| AI 行为、寻路、目标选择 | `ai-programmer` |
| 关卡布局、生成、波次结构 | `level-designer` |
| 玩家成长、XP、解锁 | `economy-designer`、`game-designer` |
| UI、HUD、菜单、面向玩家的显示 | `ux-designer`、`ui-programmer` |
| 对话、任务、故事、设定 | `narrative-director` |
| 动画、手感、时机、爽感 | `gameplay-programmer` |
| 多人、同步、复制 | `network-programmer` |
| 音频提示、音乐触发 | `audio-director` |
| 性能、绘制调用、内存 | `performance-analyst` |
| 引擎特定的模式或 API | 主引擎专家（来自 `engine.name` 的 `<engine>-specialist`——Godot→`godot-specialist`，Unity→`unity-specialist`，Unreal→`unreal-specialist`，Web→`lead-programmer`；回退到 `technical-preferences.md` 中 `## Engine Specialists` 的 Primary 行） |
| 验收标准、测试覆盖 | `qa-lead` |
| 数据模式、资源结构 | `systems-designer` |
| 任何玩法系统 | `game-designer`（始终） |

对所有描述玩法机制或面向玩家规则的 GDD 派生 `game-designer`。
对所有包含公式或系统交互规则的 GDD 派生 `systems-designer`。
这些是最常见的基线——但对于纯 UI 规格、音频规格或设定文档并非必需。使用上面的领域表来确定哪些专家真正相关。

### 步骤 2——并行派生所有相关专家

本技能中的 `Agent` 会派生一个子 agent：一个拥有自己上下文窗口的独立 Claude 会话，而不是任务跟踪。发出真正的 `Agent` 调用，而不是自己撰写专家的观点。从全新上下文开始的专家能发现本会话已经视为理所当然的内容，因此模拟评审不是专家评审。

同时发出所有 `Agent` 调用。不要逐个派生。

**以对抗性方式提示每位专家：**
> "这里是 [system] 的 GDD 以及主评审到目前为止的结构性发现。
> 你的工作不是验证这个设计——你的工作是找出问题。
> 从你的领域专长出发质疑设计选择。什么是错误的、
> 规格不足的、可能引发问题的，或完全缺失的？
> 要具体且批判。欢迎与主评审持不同意见。
> 按章节读取 GDD：用 Grep 工具查找标题（模式 `^#`，
> content 模式），并用 offset 和 limit 读取这些范围。"

**各 agent 类型的附加说明：**

- **`game-designer`**：将你的评审锚定在本 GDD 的 B 节中陈述的 Player Fantasy 上。这个设计是否真正实现了那种幻想？玩家是否会感受到预期的体验？标记任何服务于可实现性但削弱所述感受的规则。

- **`systems-designer`**：对 GDD 中的每个公式，代入边界值（最小和最大合理输入）。报告是否有任何输出退化——负值、除以零、无穷大，或在极端情况下出现无意义的结果。

- **`qa-lead`**：评审每条验收标准。标记任何不可独立测试的——像"感觉平衡"、"正常工作"、"性能良好"这样的短语不是 AC。为任何未通过此测试的提出具体改写。

### 步骤 3——资深负责人评审

在所有专家回复后，派生 `creative-director` 作为**资深评审者**：
- 提供：GDD、所有专家的发现、他们之间的任何分歧
- 询问："综合这些发现。最重要的问题是什么？你同意专家们的意见吗？你对这个设计的总体结论是什么——APPROVED、NEEDS REVISION 还是 MAJOR REVISION NEEDED？"
- creative-director 的综合成为阶段 4 中的**最终结论**，使用本技能的结论用词——绝不使用 READY 或 REJECT 之类的门禁用词。

### 步骤 4——呈现分歧

若专家之间或与 creative-director 之间存在分歧，不要静默地选择一种观点。在阶段 4 中明确呈现分歧，以便用户裁决。

用来源标记每项发现：`[game-designer]`、`[economy-designer]`、`[creative-director]` 等。

---

## 阶段 4：输出评审

```
## Design Review: [Document Title]
Specialists consulted: [list agents spawned]
Re-review: [Yes — prior verdict was X on YYYY-MM-DD / No — first review]

### Completeness: [X/N sections present, where N is the count REQUIRED at this project's `modes.workflow`]
[List only sections missing that are REQUIRED at this tier. Mark ADVISORY gaps
separately as "advisory at `standard`" — do not list them as missing.]

> **N is not 8 unless `workflow: full`.** The tier table earlier in this skill is
> authoritative: 8 required at `full`, 5 at `standard` (+ Formulas when the system
> defines numeric rules), 0 at `minimal`. Do not hardcode `/8` here: reporting a
> `standard` project as "5/8 missing Player Fantasy, Formulas, Tuning Knobs"
> warns about three sections that project's own configuration says it does not
> need, which trains the reader to ignore the review.

### Dependency Graph
[List each declared dependency and whether its GDD file exists on disk]
- ✓ enemy-definition-data.md — exists
- ✗ loot-system.md — NOT FOUND (file does not exist yet)

### Registry Values
[The whole-document search from Phase 3: the terms searched, how many lines it
printed, and each conflict with its line number. With nothing to search, say so:
"No registry entries or related-GDD values: values not cross-checked."]

### Required Before Implementation
[Numbered list — blocking issues only. Each item tagged with source agent.]

### Recommended Revisions
[Numbered list — important but not blocking. Source-tagged.]

### Specialist Disagreements
[Any cases where agents disagreed with each other or with the main review.
Present both sides — do not silently resolve.]

### Nice-to-Have
[Minor improvements, low priority.]

### Senior Verdict [creative-director]
[Creative director's synthesis and overall assessment.]

### Scope Signal
Estimate implementation scope based on: dependency count, formula count,
systems touched, and whether new ADRs are required.
- **S** — single system, no formulas, no new ADRs, <3 dependencies
- **M** — moderate complexity, 1-2 formulas, 3-6 dependencies
- **L** — multi-system integration, 3+ formulas, may require new ADR
- **XL** — cross-cutting concern, 5+ dependencies, multiple new ADRs likely
Label clearly: "Rough scope signal: M (producer should verify before sprint planning)"

### Verdict: [APPROVED / NEEDS REVISION / MAJOR REVISION NEEDED / NOT ASSESSED]

> **`NOT ASSESSED` when the review could not actually be performed.**
> The other three verdicts are all claims about the design's quality, so each one
> asserts that the document was read and judged. Use `NOT ASSESSED` instead when
> the target document is absent, unreadable, or empty of the sections being
> reviewed, or when a document it depends on is missing so the criteria cannot be
> applied. **Name what was unavailable and which skill produces it.**
>
> `APPROVED` is the dangerous default here: a review that could not find its
> input has not approved anything, and this verdict is consumed downstream as a
> sign-off. `NOT ASSESSED` outranks `APPROVED` in any aggregate — it does not
> outrank the two revision verdicts, because a known problem is more actionable
> than an unknown one.
```

本技能是只读的——阶段 4 期间不写入任何文件。

---

## 阶段 5：下一步

对所有收尾交互使用 `AskUserQuestion`。绝不用纯文本。

**第一个控件——下一步做什么：**

若为 APPROVED（首次通过，无需修订），直接进入 systems-index 控件、review-log 控件，然后是最终收尾控件。不要显示单独的"下一步做什么"控件——最终收尾控件已涵盖下一步。

若为 NOT ASSESSED，则未评审任何内容：不提供跟踪更新，直接进入最终收尾控件，并以产生缺失输入的技能开头（例如对不存在的 GDD 使用 `/design-system [system]`）。

若为 NEEDS REVISION 或 MAJOR REVISION NEEDED，根据发现构建选项：
- `[A] 立即修订 GDD——一并处理阻塞项`
- `[B] 到此为止——在单独的会话中修订`
- `[C] 按原样接受并继续`——仅当所有发现都是建议性（Required Before Implementation 为空）时才包含。有任何阻塞项时，只提供 [A] 和 [B]。

**若用户选择 [A]——立即修订：**

处理所有阻塞项，仅在无法仅凭 GDD 和现有文档解决该问题时才询问设计决策。在进行任何编辑之前，将所有设计决策问题归入单个多标签 `AskUserQuestion`——不要为每个阻塞项单独中断修订过程。

所有修订完成后，显示汇总表（阻塞项 → 应用的修复），并使用 `AskUserQuestion` 显示**修订后收尾控件**：

- 提示："修订完成——已解决 [N] 个阻塞项。下一步做什么？"
- 注明当前上下文使用情况：若上下文超过约 50%，添加："（推荐：重新评审前执行 /clear——本会话已使用 X% 上下文。完整重新评审会运行 5 个 agent，需要干净的上下文。）"
- 选项：
  - `[A] 在新会话中重新评审——在 /clear 后运行 /design-review [doc-path]`
  - `[B] 暂时接受修订——在系统索引中标记为 In Review；重新评审决定是否 Approved`
  - `[C] 转到下一个系统——/design-system [next-system]（设计顺序中的第 #N 个）`
  - `[D] 到此为止`

在协作和引导模式下，绝不用纯文本结束修订流程——始终用此控件收尾。在自主模式下，总结结果并通过 `log_decision` 记录。

**第二个控件——跟踪记录（合并，用于 APPROVED 路径）：**

当结论为 APPROVED 时，使用单个带 `multiSelect: true` 的 `AskUserQuestion` 批量处理两项跟踪更新：
- 提示："结论：APPROVED。我现在可以更新跟踪记录。选择你希望我完成的任何一项："
- 选项：
  - `将 systems-index.md 中 [system] 的状态更新为 'Approved'`
  - `向 design/gdd/reviews/[doc-name]-review-log.md 追加批准条目`

若选择了 review-log 选项，按下面的格式追加。在显示最终收尾控件之前执行两个选中的操作。

当结论为 NEEDS REVISION 或 MAJOR REVISION NEEDED 时，像之前一样使用单独的控件：

使用第二个 `AskUserQuestion`：
- 提示："我可以更新 `design/gdd/systems-index.md`，将 [system] 标记为 [Needs Revision / In Review] 吗？"——修订尚未完成时用 `Needs Revision`（该确切字符串），修订已应用并等待重新评审后用 `In Review`。此提示绝不提供 `Approved`：修订结论不是批准。
- 选项：`[A] 是——更新它` / `[B] 否——保持原样`

使用第三个 `AskUserQuestion`：
- 提示："我可以将此评审摘要追加到 `design/gdd/reviews/[doc-name]-review-log.md` 吗？这会创建修订历史，以便未来的重新评审跟踪变更内容。"
- 选项：`[A] 是——追加到评审日志` / `[B] 否——跳过`

若选择是，按此格式追加条目：
```
## Review — [YYYY-MM-DD] — Verdict: [APPROVED / NEEDS REVISION / MAJOR REVISION NEEDED]
Review mode: [full / lean / solo] · Workflow: [full / standard / minimal]
Scope signal: [S/M/L/XL]
Specialists: [list]
Blocking items: [count] | Recommended: [count]
Summary: [2-3 sentence summary of key findings from creative-director verdict]
Prior verdict resolved: [Yes / No / First review]
Findings:
- [BLOCKING] [section]: [one-line finding]
- [RECOMMENDED] [section]: [one-line finding]
[output of: Bash: bash .claude/scripts/review-receipts.sh hash "[target-doc-path]" "design/registry/entities.yaml" ".claude/skills/design-review/SKILL.md" [every other file this review read for cross-document facts: the related GDDs in design/gdd/, design/gdd/game-concept.md or design/game-brief.md, the design/narrative/ files] — a file that does not exist prints `not stamped, no such file` and is left out]
```

发现规则：每项发现一行，以其所在章节命名；当结论没有发现时写 `- none`。这是供修订历史的人类读者阅读的文档，不是技能会读回的机制。

哈希行是阶段 1 在下次运行时读取的回执，用于检测逐字节相同的重复评审——这是唯一真正安全的跳过形式，因为输入可证明是相同的，而不仅仅是相信先前评审已充分覆盖。标记评审读取过的每个文件：阶段 1 的检查会在下次运行时比较每个被标记的文件，无论它是否点名该文件。无论结论如何都始终包含它——一个先前评审 FAILED 的未变更文档，正是跳过冗余重新评审节省最多的情况（先前的发现原样成立）。

---

**最终收尾控件——在所有文件写入完成后始终显示：**

在 systems-index 和 review-log 控件得到回答后，检查项目状态并显示最后一个 `AskUserQuestion`：

在构建选项之前，读取：
- `design/gdd/systems-index.md`——查找任何 Status 为 In Review 或 Needs Revision 的系统（刚评审的那个除外）。按章节读取：用 Grep 工具查找标题（模式 `^#`，content 模式），并用 offset 和 limit 读取这些范围。
- 统计 `design/gdd/` 中的 `.md` 文件数（排除 game-concept.md、systems-index.md），以确定是否值得提供 `/review-all-gdds`（≥2 个 GDD）
- 按设计顺序查找下一个 Status 为 Not Started 的系统

动态构建选项列表——只包含真正是下一步的选项：
- `[_] 运行 /design-review [other-gdd-path]——[system name] 仍为 [In Review / Needs Revision]`（若另一个 GDD 需要评审则包含）
- `[_] 运行 /consistency-check——验证本 GDD 的值不与现有 GDD 冲突`（若存在 ≥1 个其他 GDD 则始终包含）
- `[_] 运行 /review-all-gdds——对所有已设计系统进行整体设计理论评审`（若存在 ≥2 个 GDD 则包含）
- `[_] 运行 /design-system [next-system]——设计顺序中的下一个`（始终包含，写出实际系统名）
- `[_] 到此为止`

仅对包含的选项分配字母 A、B、C……。将最推进流程的选项标记为 `(recommended)`。

在协作和引导模式下，文件写入后绝不用纯文本结束技能——始终用此控件收尾。在自主模式下，打印下一步并通过 `log_decision` 记录。
