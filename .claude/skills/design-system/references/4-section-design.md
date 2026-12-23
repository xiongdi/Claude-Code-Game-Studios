# /design-system — 阶段 4：逐节设计

> 属于 `/design-system` 的一部分。`SKILL.md` 说明了何时阅读本文件；它所解析的设置以及其后续标题下的规则在此仍然适用。

## 4. 逐节设计

**本文件内容：**

- 章节循环
- 各章节专属指引
- 章节 A：概述
- 章节 B：玩家幻想
- 章节 C：详细设计（核心规则、状态、交互）
- 章节 D：公式
- 章节 E：边界情况
- 章节 F：依赖关系
- 章节 G：调参旋钮
- 章节 H：验收标准
- 可选章节：视觉/音频、游戏手感、UI 需求、交叉引用、待解决问题

**只编写解析后的层级所要求的章节**（§1）。在 `standard` 层级，遍历涵盖 A（概述）、C（详细设计）、E（边界情况）、F（依赖关系）、H（验收标准）——当系统定义了数值规则时再加上 D（公式）（见 §1；类别只是提示，不是判定依据）；跳过 B（玩家幻想）和 G（调参旋钮），除非 `workflow_overrides.tuning_knobs: true` 强制要求 G。在 `full` 层级，遍历全部八节（A–H）。在 `minimal` 层级，GDD 是可选的——如果自愿编写，则遍历标准集合。任何 `system_overrides.<system>` 层级已在 §1 中并入解析后的层级。

按顺序遍历每个必需章节。对**每个章节**，遵循以下循环：

### 章节循环

```
Context  ->  Questions  ->  Options  ->  Decision  ->  Draft  ->  Approval  ->  Write
```

1. **上下文**：说明本节需要包含的内容，并揭示依赖 GDD 中对其构成约束的任何相关决策。

2. **问题**：提出针对本节的具体澄清问题。对受限问题使用 `AskUserQuestion`，对开放式探索使用对话文本。

3. **选项**：当本节涉及设计选择（而不仅仅是文档记录）时，提出 2-4 种方案及其优缺点。在对话文本中解释推理，然后使用 `AskUserQuestion` 记录决策。

4. **决策**：用户选择一种方案或提供自定义方向。

5. **草稿**：在对话文本中写出本节内容以供审阅。标记任何关于尚未设计的依赖的临时假设。

6. **批准**：依据解析后的 `modes.automation` 模式（`.claude/docs/automation-modes.md`）：

   **在 `collaborative` 模式下**：紧接草稿之后——在**同一**响应中——使用 `AskUserQuestion`，而不是纯文本，并且不要跳过此步骤：纯文本的询问很容易被忽略。
   - 提示："Approve the [Section Name] section?"
   - 选项：`[A] Approve — write it to file` / `[B] Make changes — describe what to fix` / `[C] Start over`

   草稿和批准控件必须在同一响应中一起出现：只有草稿而没有控件，会让用户面对空白提示而无路可走。

   **在 `guided` 模式下**：在草稿之后立即写入该章节，并附上一行简要总结说明所决定的内容。跳过逐节控件；多章节编写规则（不做逐节确认）适用。

   **在 `autonomous` 模式下**：直接写入该章节，并调用 `log_decision`，参数为 `Decision point: Approve [Section Name] section`、`Chosen: [A] Approve`、`Category: minor`。

7. **写入**：使用 Edit 工具将占位符替换为已批准的内容。始终在 `old_string` 中包含章节标题以确保唯一性——绝不要只匹配 `[To be designed]`，因为多个章节使用相同的占位符，而 Edit 工具要求唯一匹配。使用此模式：
   ```
   old_string: "## [Section Name]\n\n[To be designed]"
   new_string: "## [Section Name]\n\n[approved content]"
   ```
   确认写入。

8. **注册表冲突检查**（仅限章节 C 和 D——详细设计与公式）：写入后，扫描章节内容中出现在注册表里的实体名称、物品名称、公式名称和数值常量。对每个匹配项：
   - 将刚写入的值与注册表条目进行比较。
   - 如果不同：**立即揭示冲突**，然后再开始下一章节。不要静默继续。
     > "Registry conflict: [name] is registered in [source GDD] as [registry_value].
     > This section just wrote [new_value]. Which is correct?"
   - 如果是新的（不在注册表中）：将其标记为注册表注册的候选（将在阶段 5 处理）。

写入每个章节后，用已完成的章节名称更新 `production/session-state/active.md`。使用 Glob 检查文件是否存在——如果不存在则用 Write 创建，如果存在则用 Edit 更新。

### 各章节专属指引

每个章节都有独特的设计考量，其中一些会运行一个专家步骤：你在本次对话中通过专家的视角（`references/lens-*.md`）审视该章节。**此处的任何步骤都不会启动 agent。**

**每个被跳过的专家步骤都会被声明。** 当下面某章节的审阅模式检查跳过其专家时——在 `lean` 和 `solo` 中都是如此——打印该章节的说明并注明其运行模式，例如 "`creative-director` not consulted — Lean mode. Review manually before production." 未经过其专家而起草的章节必须在输出中说明这一点，无论哪种模式跳过了它。

---

### 章节 A：概述

**目标**：一段陌生人读了也能理解的文字。

**在构建控件之前推导推荐选项**：从系统索引中读取系统的类别和层级（阶段 2 已在上下文中），然后为每个标签页确定推荐选项：
- **框架标签页**：以 `Category` 列为键（`Core · Gameplay · Progression · Economy · Persistence · UI · Audio · Narrative · Meta`）。面向玩家——`Gameplay`、`UI`、`Audio`、`Narrative` → 推荐 `[C] Both`。内部——`Core`、`Persistence`、`Meta` → 推荐 `[A]`。混合——`Economy`、`Progression` → `[C] Both`。**当层级与类别不一致时的决胜规则**（`Foundation` 层级的 `Gameplay` 系统是常见情况）：**类别优先**——框架描述的是本节*关于*什么，而面向玩家的系统无论位于依赖图的何处，都保持面向玩家。
- **ADR 引用标签页**：Glob `docs/architecture/adr-*.md`，并在任何 ADR 的 GDD Requirements 部分中 grep 系统名称。如果找到匹配的 ADR → 推荐 `[A] Yes — cite the ADR`。如果未找到 → 推荐 `[B] No`。
- **幻想标签页**：Foundation/Infrastructure 层级 → 推荐 `[B] No`。所有其他类别 → 推荐 `[A] Yes`。

在每个标签页的相应选项文本后追加 `(Recommended)`。

**框架问题（在起草之前询问）**：使用 `AskUserQuestion` 的多标签页控件：
- 标签页 "Framing" — "How should the overview frame this system?" 选项：`[A] As a data/infrastructure layer (technical framing)` / `[B] Through its player-facing effect (design framing)` / `[C] Both — describe the data layer and its player impact`
- 标签页 "ADR ref" — "Should the overview reference the existing ADR for this system?" 选项：`[A] Yes — cite the ADR for implementation details` / `[B] No — keep the GDD at pure design level`
- 标签页 "Fantasy" — "Does this system have a player fantasy worth stating?" 选项：`[A] Yes — players feel it directly` / `[B] No — pure infrastructure, players feel what it enables`

使用这些答案来塑造草稿。**在 `collaborative` 模式下，不要自己回答这些问题并自动起草**——控件必须出现。在 `guided` 和 `autonomous` 模式下，这是一个次要的框架决策：选择上面推导出的推荐选项，用一行说明，然后继续（这正是预先推导推荐选项的全部意义）。适用于本次章节遍历中每一个"在起草之前询问"的控件，而不仅仅是这一个。

**要问的问题**：
- 用一句话说，这个系统是什么？
- 玩家如何与之交互？（主动/被动/自动）
- 这个系统为什么存在——没有它游戏会失去什么？

**交叉引用**：检查描述是否与系统索引对其的描述一致。标记差异。

**设计与实现的边界**：概述问题必须停留在行为层面——系统*做什么*，而不是*如何构建*。如果在概述期间出现实现问题（例如，"Should this use an Autoload singleton or a signal bus?"），将其记为"→ becomes an ADR"并继续。实现模式属于 `/architecture-decision`，而不是 GDD。GDD 描述行为；ADR 描述用于实现该行为的技术方案。

---

### 章节 B：玩家幻想

**目标**：情感目标——玩家应该*感受到*什么。

**在构建控件之前推导推荐选项**：从阶段 2 的上下文中读取系统的类别和层级：
以 `Category` 列为键（`Core · Gameplay · Progression · Economy · Persistence · UI · Audio · Narrative · Meta`）：
- 面向玩家——`Gameplay`、`UI`、`Audio`、`Narrative` → 推荐 `[A] Direct`
- 内部——`Core`、`Persistence`、`Meta` → 推荐 `[B] Indirect`
- 混合——`Economy`、`Progression` → 推荐 `[C] Both`

**当层级与类别不一致时，类别优先**——与上面的框架标签页相同的决胜规则。

在相应选项文本后追加 `(Recommended)`。

**框架问题（在起草之前询问）**：使用 `AskUserQuestion`：
- 提示："Is this system something the player engages with directly, or infrastructure they experience indirectly?"
- 选项：`[A] Direct — player actively uses or feels this system` / `[B] Indirect — player experiences the effects, not the system` / `[C] Both — has a direct interaction layer and infrastructure beneath it`

使用答案来恰当地构建玩家幻想章节。不要假设答案。

**要问的问题**：
- 这个系统服务于什么情感或力量幻想？
- 哪些参考游戏完美呈现了这种感觉？具体是什么创造了它？
- 这是"你乐于参与的系统"还是"你不会注意到的底层设施"？

**交叉引用**：必须与游戏支柱一致。如果该系统服务于某个支柱，引用相关的支柱文本。

**审阅模式检查**（在专家步骤之前应用）：
- `solo` → 跳过专家步骤。不经其起草该章节。添加说明："`creative-director` not consulted — Solo mode. Review manually before production."
- `lean` → 跳过，除非这是具有高实现风险的章节（仅限章节 D 和 H）。对于其他章节，不经其起草。
- `full` → 按下文所述运行。

**专家步骤（在 `full` 中为强制）**：在给出框架答案之后、起草之前，阅读 `references/lens-creative-director.md`，并根据系统名称、框架答案、游戏支柱、用户提到的任何参考游戏以及概念摘要，在其下写出 2-3 个候选的玩家幻想框架：每个都锚定到一个玩家时刻和一条引用的支柱，使用游戏既定的语气。将它们与草稿一起呈现给用户；由用户选择。

**没有该步骤就不要起草章节 B。** 框架答案告诉我们幻想是*什么类型*；视角塑造*如何描述它*——语气、语言、要锚定的具体玩家时刻。

---

### 章节 C：详细设计（核心规则、状态、交互）

**目标**：程序员无需提问即可实现的无歧义规范。

这通常是最大的章节。将其拆分为子章节：

1. **核心规则**：基本机制。对顺序流程使用编号规则，对属性使用项目符号。
2. **状态与转换**：如果系统有状态，映射每个状态和每个有效转换。使用表格。
3. **与其他系统的交互**：对每个依赖（上游和下游），说明流入什么数据、流出什么数据，以及谁拥有接口。

**要问的问题**：
- 逐步带我走一遍这个系统的典型使用过程
- 玩家面临哪些决策点？
- 玩家不能做什么？（约束与能力同样重要）

**审阅模式检查**（在专家步骤之前应用）：
- `solo` → 跳过专家步骤。不经其起草该章节。添加说明并列出它们："`[the Section 6 routing table's Primary and Supporting Agents for this category]` not consulted — Solo mode. Review manually before production."
- `lean` → 跳过，除非这是具有高实现风险的章节（仅限章节 D 和 H）。对于其他章节，不经其起草。
- `full` → 按下文所述运行。

**专家步骤（在 `full` 中为强制）**：在起草章节 C 之前：
- 在路由表（本技能的第 6 节）中查找系统类别，并取其 Primary 和 Supporting 角色
- 阅读 `references/lens-specialists.md`，并依次通过每个选定的角色审视系统名称、概念摘要、支柱集合和依赖 GDD 摘录
- 在草稿之前，为每个角色展示一个简短块（其补充和警告），以角色命名
- 通过 `AskUserQuestion` 向用户揭示角色之间的任何分歧，或用户想法与支柱或依赖 GDD 之间的任何分歧，将双方立场作为选项
- 仅在此之后起草

**没有该步骤就不要起草章节 C。** 从一个角度看到的规则会遗漏其他角色能捕捉到的缺口。

**交叉引用**：对列出的每个交互，验证其与依赖 GDD 所规定的内容一致。如果某个依赖定义了一个值或公式，而本系统期望不同的东西，标记冲突。

---

### 章节 D：公式

**目标**：每个数学公式，变量已定义、范围已指定、边界情况已注明。

**完成引导——始终以这个确切结构开始每个公式：**

```
The [formula_name] formula is defined as:

`[formula_name] = [expression]`

**Variables:**
| Variable | Type | Range | Source | Description |
|----------|------|-------|--------|-------------|
| [name] | float/int | [min–max] | data file / calculated / constant | [what it represents] |

**Output Range:** [min] to [max] under normal play; [behaviour at extremes]
**Example:** [worked example with real numbers]
```

不要写 `[Formula TBD]`，也不要用散文描述公式而不带变量表。没有定义变量的公式无法在不猜测的情况下实现。

> **这些列与 `templates/guidance/game-design-document-guide.md` 完全一致；不要重命名它们。** `Source` 列将编码标准规则*"gameplay values must be data-driven (external config), never hardcoded"*带入设计文档——标记为 `data file` 的变量是调参旋钮，标记为 `constant` 的是有意的例外，而在 `Symbol` 列下这种区别是看不见的。在有助于理解的地方，将符号放在表达式本身中。

**要问的问题**：
- 这个系统执行哪些核心计算？
- 缩放应该是线性的、对数的还是分段的？
- 在游戏早期/中期/后期，输出范围应该是多少？

**审阅模式检查**（在专家步骤之前应用）：
- `solo` → 跳过专家步骤。不经其起草该章节。添加说明："`systems-designer` not consulted — Solo mode. Review manually before production."
- `lean` → 跳过，除非这是具有高实现风险的章节（仅限章节 D 和 H）。对于其他章节，不经其起草。
- `full` → 按下文所述运行。

**专家步骤（在 `solo` 之外为强制）**：在提出任何公式或平衡值之前，阅读 `references/lens-systems-designer.md`：
- **始终应用其章节 D 检查**：根据核心规则（章节 C）、用户的调参目标和依赖 GDD 的平衡上下文，提出带变量表和输出范围的公式，并将每个变量在其最小值、最大值和 0 处运行，以找出系统无法使用的值。
- **对于经济/成本系统，还要应用其成本检查**：成本曲线和比率相对于进度。
- 通过 `AskUserQuestion` 将提案以及发现的任何边界问题呈现给用户审阅
- 用户决定；你写入文件
- **不要在没有背后推理的情况下提供公式值或平衡数字。** 没有平衡设计专业知识的用户无法评估原始数字。

**交叉引用**：如果某个依赖 GDD 定义了一个公式，其输出流入本系统，则明确引用它。不要重新发明——连接起来。

---

### 章节 E：边界情况

**目标**：明确处理异常情况，使其不会变成 bug。

**完成引导——将每个边界情况格式化为：**
- **If [condition]**：[exact outcome]。[rationale if non-obvious]

示例（将术语调整为游戏的领域）：
- **If [resource] reaches 0 while [protective condition] is active**：保持在最小值直到条件结束，然后施加后果。
- **If two [triggers/events] fire simultaneously**：按 [defined priority order] 解决；平局使用 [defined tiebreak rule]。

不要写"handle appropriately"之类的模糊条目——每个都必须指明确切的条件和确切的解决方式。没有解决方式的边界情况是待解决的设计问题，而不是规范。

**要问的问题**：
- 在零时会发生什么？在最大值时？在超出范围的值时？
- 当两条规则同时适用时会发生什么？
- 如果玩家发现了非预期的交互会发生什么？（识别退化策略）

**审阅模式检查**（在专家步骤之前应用）：
- `solo` → 跳过专家步骤。不经其起草该章节。添加说明："`systems-designer` not consulted — Solo mode. Review manually before production."
- `lean` → 跳过，除非这是具有高实现风险的章节（仅限章节 D 和 H）。对于其他章节，不经其起草。
- `full` → 按下文所述运行。

**专家步骤（在 `full` 中为强制）**：在最终确定边界情况之前，将 `references/lens-systems-designer.md` 中的章节 E 检查应用于已完成的章节 C 和 D（从文件中重新阅读它们），寻找你的初稿遗漏的公式和规则空间中的边界情况。对于叙事系统，还要应用 `references/lens-specialists.md` 中的 narrative-director 行。呈现发现并询问用户要包含哪些。

**交叉引用**：对照依赖 GDD 检查边界情况。如果某个依赖定义了本系统可能违反的下限、上限或解决规则，标记它。

---

### 章节 F：依赖关系

**目标**：映射每个系统连接，包括方向和性质。

本节已从上下文收集阶段部分预填。呈现系统索引中已知的依赖并询问：
- 有没有我遗漏的依赖？
- 对每个依赖，具体的数据接口是什么？
- 哪些依赖是硬依赖（没有它系统无法运作）vs. 软依赖（有它增强但没有它也能运作）？

**交叉引用**：本节必须双向一致。如果本系统列出"depends on Combat"，那么 Combat GDD 应该列出"depended on by [this system]"。标记任何单向依赖以供修正。

---

### 章节 G：调参旋钮

**目标**：每个设计师可调整的值，包括安全范围和极端行为。

**要问的问题**：
- 设计师应该能够在不改代码的情况下调整哪些值？
- 对每个旋钮，设置得太高会破坏什么？太低呢？
- 哪些旋钮相互影响？（改变 A 使 B 变得无关）

**审阅模式检查**（在专家步骤之前应用）：
- `solo` → 跳过专家步骤。自己从章节 D 的变量表推导旋钮。添加说明："`systems-designer` not consulted — Solo mode. Review manually before production."
- `lean` → 跳过，除非章节 D 定义了一个其旋钮相互影响的公式（改变一个使另一个失效）。
- `full` → 按下文所述运行。

**专家步骤**：如果公式复杂，应用 `references/lens-systems-designer.md` 中的章节 G 检查，从公式变量推导调参旋钮。

> 此步骤使用 `systems-designer` 视角，与章节 D 的守卫已经告诉 `solo` 运行跳过的视角相同。如果没有上面的守卫，`solo` 会为公式跳过专家，然后为从这些相同公式推导出的旋钮咨询它。

**交叉引用**：如果某个依赖 GDD 列出了影响本系统的调参旋钮，在此引用它们。不要创建重复的旋钮——指向真相来源。

---

### 章节 H：验收标准

**目标**：可测试的条件，证明系统按设计工作。

**完成引导——将每个标准格式化为 Given-When-Then：**
- **GIVEN** [initial state], **WHEN** [action or trigger], **THEN** [measurable outcome]

示例（将术语调整为游戏的领域）：
- **GIVEN** [initial state], **WHEN** [player action or system trigger], **THEN** [specific measurable outcome].
- **GIVEN** [a constraint is active], **WHEN** [player attempts an action], **THEN** [feedback shown and action result].

至少包含：章节 C 中每条核心规则一个标准，章节 D 中每个公式一个标准。不要写"the system works as designed"——每个标准都必须能被 QA 测试员在不阅读 GDD 的情况下独立验证。

> **当章节 D 未被编写时**（在此层级公式是可选的，因为系统没有定义数值规则），没有公式需要覆盖，标准仅来自章节 C——用一行说明这一点，而不是静默地写更少的标准。**如果章节 D 被跳过但章节 C 陈述了一个量**——一个速率、阈值、成本或曲线——那就是 §1 的测试在事后被满足：停下来，告诉用户本系统需要公式，并在最终确定标准之前编写它。标准无法验证 GDD 从未定义的数字。
>
> **该升级仅适用于 `standard`。** 它重新运行 §1 的*条件性*公式测试，而 §1 在 `minimal` 直接禁用了该条件——*"the conditional Formulas rule does NOT re-apply at minimal"*。在 `minimal`，章节 C 中的量是预期的，并且**不会**把公式拉回来：在核心规则中内联陈述该值以使其保持可实现，然后继续。在 `full`，章节 D 是无条件要求的，因此这种情况不会出现。如果不带此范围来读，这两条规则对任何定义了速率的 `minimal` 系统相互矛盾——而大多数系统都是如此。

**审阅模式检查**（在专家步骤之前应用）：
- `solo` → 跳过专家步骤。不经其起草该章节。添加说明："`qa-lead` not consulted — Solo mode. Review manually before production."
- `lean` → 跳过，除非这是具有高实现风险的章节（仅限章节 D 和 H）。对于其他章节，不经其起草。
- `full` → 按下文所述运行。

**专家步骤（在 `solo` 之外为强制）**：在最终确定验收标准之前，阅读 `references/lens-qa-lead.md`，并对照已完成的章节 C、D 和 E（从文件中重新阅读它们）检查标准：可独立测试、覆盖每条核心规则和每个公式。向用户揭示任何缺口或不可测试的标准。

**要问的问题**：
- 证明其有效的最小测试集是什么？
- 这个系统获得什么性能预算？（帧时间、内存）
- QA 测试员会首先检查什么？

**交叉引用**：包含验证跨系统交互有效的标准，而不仅仅是本系统孤立运行。

---

### 可选章节：视觉/音频、游戏手感、UI 需求、交叉引用、待解决问题

这五个是模板章节，**不**在 §1 的八节之中。它们在此处受管辖，而不是由层级管辖：§1 的逐层级列表决定*必需*集合，而此块独立决定其余部分。因此在此处添加章节永远不会改变某层级的章节数量。

视觉/音频和游戏手感对某些类别是**必需的**——不是可选的。在询问之前确定要求级别：

**以 `systems-index.md` 的 `Category` 列为键**——`templates/systems-index.md` 定义的九个值。九个值中的每一个都在下面恰好出现一次，因此没有任何遗漏：

**视觉/音频对以下类别是必需的（强制——不要提供跳过选项）：**
- `Gameplay` — 战斗、AI、潜行、移动、交互：玩家看到其解决的一切
- `UI` — HUD、菜单、物品栏界面、对话 UI
- `Narrative` — 对话、任务、过场动画、背景故事传递
- `Audio` — 按定义

> **`Gameplay` 属于此列表。** 它是 `/map-systems` 分配给战斗、AI 和移动的类别——大多数动作游戏中最大的桶。

对于必需的系统：**在起草本节之前运行 art-director 步骤**：阅读 `references/lens-specialists.md` 的视觉/音频部分，并根据系统名称、游戏概念、游戏支柱以及美术圣经第 1–4 节（如果存在），指定：(1) 本系统事件的 VFX 和视觉反馈要求，(2) 任何动画或视觉风格约束，(3) 哪些美术圣经原则最直接适用于本系统。呈现它；不要将视觉系统的本节留作 `[To be designed]`。

**审阅模式检查**（在专家步骤之前应用）：
- `solo` → 跳过专家步骤。不经其起草该章节。添加说明："`art-director` not consulted — Solo mode. Review manually before production."
- `lean` → 跳过，除非本系统的视觉反馈对其至关重要（一个 `Gameplay` 或 `UI` 系统，其事件是玩家游玩时所读取的）。否则不经其起草。
- `full` → 按下文所述运行。

> 即使上面的步骤措辞为强制（*"do NOT leave this section as `[To be designed]`"*），此块仍然适用。`director-gates.md` 的 *"solo → no director gates anywhere"* 管辖的是 director **门禁**，而不是专家步骤，因此它不能决定此步骤——由本块决定。

**游戏手感对 `Gameplay` 和 `UI` 是必需的（强制——不要提供跳过选项）**——这些类别的系统由玩家直接操作，其中响应性、重量感和干脆感是设计目标而非润色。对其他七个类别是可选的。模板的指南本身就论证了这一点：手感*"drives animation budgets, input handling architecture, and hitbox timing. Retrofitting feel targets after implementation is expensive."*

**只要依赖关系章节提到了另一个 GDD，交叉引用就是必需的。** 该规则是推导出来的，而不是以类别为键：如果本文档在任何地方引用了另一个系统的机制、值或规则，该引用就属于该表。当依赖关系没有提到任何东西时，写*"None — this system references no other GDD"*，而不是留下占位符。`/review-all-gdds` 阶段 2c 在该表存在时会读取它。

对于其余五个类别——`Core`、`Progression`、`Economy`、`Persistence`、`Meta`——视觉/音频是可选的：在必需章节之后提供可选章节。

> **在 `minimal`，不强制任何东西。** §1 说自愿的 `minimal` GDD 是*"exactly the 5 standard sections"*，这与使视觉/音频或游戏手感成为强制的类别规则相矛盾。§1 优先：在 `minimal`，两者都降为可选，整个集合通过下面的控件处理。

使用 `AskUserQuestion`：
- "The required sections for this workflow tier are complete. Which of the remaining template sections do you want to define?"
  - 选项："All of them"、"Just Cross-References and open questions"、"Skip — I'll add these later"
  - 在问题中只列出仍然未完成的：视觉/音频、游戏手感、UI 需求、交叉引用、待解决问题**减去**本系统的类别或依赖已在上文使其成为强制的任何项。提供跳过规则刚刚使其成为必需的章节，正是必需章节被跳过的方式。
  - **推荐选项**：当系统有任何依赖、UI 界面或面向玩家的反馈时选 "All of them"；否则选 "Just Cross-References and open questions"。`autonomous` 需要一个标记的推荐才能选择：没有它，无人值守的运行没有可依据的选择，就会跳过。

此处**不要**陈述章节数量。必需集合取决于层级（§1：`full` 为 8，`standard` 为 5 + 条件性公式，自愿 `minimal` 为 5），因此固定的"8 required sections are complete"在低于 `full` 的每次运行中都是错误的——它告诉 `standard` 层级的用户存在 8 个章节，而实际只编写了 6 个。

对于**视觉/音频**（非必需系统）：如果需要细节，与 `art-director` 和 `audio-director` 协调。在 GDD 阶段通常一个简短说明就足够了。

> **资产规格标记**：在视觉/音频章节写入真实内容后，输出此通知：
> "📌 **Asset Spec** — Visual/Audio requirements are defined. After the art bible is approved, run `/asset-spec system:[system-name]` to produce per-asset visual descriptions, dimensions, and generation prompts from this section."

对于 **UI 需求**：对于复杂的 UI 系统，与 `ux-designer` 协调。写入本节后，检查它是否包含真实内容（不仅仅是 `[To be designed]` 或说明本系统没有 UI 的注释）。如果它确实有真实的 UI 需求，立即输出此标记：

> **📌 UX Flag — [System Name]**：本系统有 UI 需求。在阶段 4（预制作）中，在编写史诗**之前**运行 `/ux-design`，为本系统贡献的每个屏幕或 HUD 元素创建 UX 规范。引用 UI 的故事应引用 `design/ux/[screen].md`，而不是直接引用 GDD。
>
> 如果你更新系统索引，请在其中为本系统注明这一点。

对于**待解决问题**：记录设计过程中出现但未完全解决的任何内容。每个问题都应该有一个负责人和目标解决日期。

---
