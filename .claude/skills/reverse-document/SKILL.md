---
name: reverse-document
description: "Writes missing design or architecture docs, or a game's brief, from code. Use when code or prototypes have no docs."
argument-hint: "<type> <path> (e.g., 'design src/gameplay/combat', 'architecture Assets/Scripts/Core' or 'brief prototypes/my-game')"
user-invocable: true
allowed-tools: Read, Glob, Grep, Write, Edit, Bash(bash "*/.claude/skills/reverse-document/../../hooks/yaml-helper.sh" resolve_config *), Bash(bash .claude/scripts/game-read.sh *)
model: sonnet
# Read-only diagnostic skill — no specialist agent delegation needed
---

# 逆向文档

此技能分析现有实现（代码、原型、系统）并生成相应的设计或架构文档。适用于以下情况：
- 你在没有先写设计文档的情况下构建了一个功能
- 你继承了一个没有文档的代码库
- 你制作了一个机制的原型，需要将其正式化
- 你需要记录现有代码背后的“为什么”

---

## 工作流程

## 阶段 1：解析参数

**格式**：`/reverse-document <type> <path>`

**类型选项**：
- `design` → 生成游戏设计文档（GDD 章节）
- `architecture` → 生成架构决策记录（ADR）
- `concept` → 从原型生成概念文档
- `brief` → 为某人已经做好的浏览器游戏（一个 `.html` 文件或包含 `index.html` 的文件夹）生成一页式简报，其 Features 标记为已构建。**现在阅读 `references/from-a-game.md` 并遵循它**：对于游戏，它取代阶段 2 到 7。对于任何其他类型，不要加载它。

**路径**：要分析的目录或文件，位于代码根目录下——`src/` 为 Godot，`Assets/` 为 Unity，`Source/<Module>/` 为 Unreal（`.claude/docs/code-root-resolution.md`）
- `src/gameplay/combat/` → 所有战斗相关代码（Godot）
- `Assets/Scripts/Core/EventSystem.cs` → 特定文件（Unity）
- `Source/MyGame/Private/AI/` → 一个模块文件夹（Unreal）
- `prototypes/stealth-mech/` → 原型目录

!`bash "${CLAUDE_SKILL_DIR}/../../hooks/yaml-helper.sh" resolve_config --keys workflow,system_overrides,automation`

**自动化模式**：解析 `modes.automation`（`project.local.yaml` → `project.yaml` → 默认 `collaborative`）。每个问题和每次文件写入都遵循 `.claude/docs/automation-modes.md`（collaborative 总是询问 · guided 仅重大事项询问 · autonomous 记录并继续；`automation_always_ask` 类别总是提示）。

已在上面解析——按原样使用。无配置块 → 使用 `.claude/docs/config-resolution.md` 中的默认值。

**解析目标系统的工作流层级**：将 `<path>` 映射到系统名称，然后如果上面的配置块列出了该系统，则使用该系统的 `system_overrides` 行，否则使用项目的 `workflow` 值。它决定了生成多少文档——见阶段 5。每个层级的语义在 `.claude/docs/workflow-modes.md` 中。

> **解析层级——不要假设它。** `workflow-modes.md` 定义了每个层级*意味着什么*，但它无法说明*这个项目*被设置成了什么；请从上面的配置块中获取。这里的后果很大——在 `full` 下此技能会写一份 8 章节的 GDD，而在 `minimal` 下则是一页式简报，因此错误的层级会完全产生错误的产物。

**示例**：
```bash
/reverse-document design src/gameplay/magic-system
/reverse-document architecture Source/MyGame/Private/EntityComponent
/reverse-document concept prototypes/vehicle-combat
```

## 阶段 2：分析实现

**阅读并理解代码/原型**：

**对于设计文档（GDD）：**
- 识别机制、规则、公式
- 提取游戏数值（伤害、冷却时间、范围）
- 查找状态机、能力系统、进度系统
- 检测代码中处理的边界情况
- 映射依赖关系（哪些系统相互交互？）

**对于架构文档（ADR）：**
- 识别模式（ECS、单例、观察者等）
- 理解技术决策（线程、序列化等）
- 映射依赖关系和耦合
- 评估性能特征
- 查找约束和权衡

**对于概念文档（原型分析）：**
- 识别核心机制
- 提取涌现的游戏模式
- 记录哪些有效、哪些无效
- 查找技术可行性见解
- 记录玩家幻想 / 手感

## 阶段 3：提出澄清问题

询问意图；对方已经能读代码了：

**设计问题**：
- “我看到一个在[活动]期间会消耗的[资源]系统。这是为了：
  - 节奏控制（防止刷屏）？
  - 资源管理（策略深度）？
  - 还是其他什么？”
- “[机制]似乎是核心。这是核心支柱，还是辅助功能？”
- “[数值]随[因子]呈指数增长。是有意设计，还是需要重新平衡？”

**架构问题**：
- “你使用了服务定位器模式。选择它是为了：
  - 可测试性（模拟依赖）？
  - 解耦（减少硬引用）？
  - 还是从现有代码继承的？”
- “我看到手动内存管理而不是智能指针。是性能要求，还是遗留代码？”

**概念问题**：
- “原型强调潜行而非战斗。这是预期的支柱吗？”
- “玩家似乎利用抓钩来加速。这是特性还是缺陷？”

## 阶段 3b：充分性检查——这里有足够的内容可以记录吗？

**在阶段 4 之前运行此检查，如果失败则在此停止。** 此技能从实现中推断设计，因此当实现很单薄时，就没有什么可以*从中*推断——而下面的模板会欣然接受编造的内容，因为它的每个章节都是必填的。

统计阶段 2 实际发现的内容：

| 信号 | 什么算数 |
|---|---|
| 机制 | 具有可观察规则的具名行为——不是存根，不是空类 |
| 公式 | 从输入计算游戏数值的表达式 |
| 数值 | 具有使用位置的调优常量 |

**如果三项计数均为零，或者目标路径包含少于约 20 行非样板代码，则停止并说明：**

> “`[path]` 不包含足够的实现来进行逆向文档化。
> 发现：[N] 个机制，[N] 个公式，[N] 个调优数值。
> 逆向文档化从行为中推断设计；没有可读的行为，我产出的任何内容都只是披着设计文档格式的发明。
> 如果设计只存在于你的脑海中，`/design-system [name]` 才是捕获它的技能——它会询问而不是推断。”

**不要通过填充其余部分来在部分计数上继续。** 一个只有两个机制而没有公式的路径会得到一份包含两个机制和明确 `FORMULAS DISCOVERED: none found in the source` 的文档——见阶段 4。

## 阶段 4：呈现发现

在起草之前，展示你发现的内容：

```
I've analyzed [path]/. Here's what I found:

MECHANICS IMPLEMENTED:
- [mechanic-a] with [property] (e.g. timing windows, cooldowns)
- [mechanic-b] (e.g. interaction between two states)
- [resource] system (depletes on [action], regens on [condition])
- [state] system (builds up, triggers [effect])

FORMULAS DISCOVERED:
- [Output] = [formula using discovered variables]
- [Secondary output] = [formula]

UNCLEAR INTENT AREAS:
1. [Resource] system — pacing or resource management?
2. [Mechanic] — core pillar or supporting feature?
3. [Value] scaling — intentional design or needs tuning?

Before I draft the design document, could you clarify these points?
```

> **上面的每个章节都可能为空，空的章节必须说明这一点。** 在标题下写 `none found in the source`——绝不要省略标题（那读起来像是“没有查找过”），也绝不要根据这类系统通常具有的内容来填充它。方括号中的行是*形状*，不是配额：只有一个机制的源产生一行，而不是四行。
>
> 这在这里比在报告中更重要，因为此技能的输出不是报告——它是一份**设计文档**，而 `/design-review`、`/create-epics` 和 `/create-stories` 会将其解读为作者意图的陈述。GDD 中编造的公式不会停留在文档错误上；它会变成一项需求，然后变成一个故事，然后变成为了满足它而编写的代码。

等待用户澄清意图后再起草。

**如果用户没有回答 `UNCLEAR INTENT AREAS` 中的问题，不要仍然起草已解决的版本。** 那些问题存在是因为**代码无法告诉你为什么**——它记录的是构建了什么，而不是意图是什么，而两者之间的差距正是设计文档的全部内容。未回答的项目会原样带入草稿，作为文档中的开放问题，标记为 `INTENT UNKNOWN — inferred from implementation, not confirmed`。将推断的意图呈现为已确定的意图是整个技能的失败模式。

## 阶段 5：使用模板起草文档

根据类型，使用适当的模板：

| 类型 | 模板 | 输出路径 |
|------|----------|-------------|
| `design` | `templates/design-doc-from-implementation.md` | `design/gdd/[system-name].md` |
| `architecture` | `templates/architecture-doc-from-code.md` | `docs/architecture/[decision-name].md` |
| `concept` | `templates/concept-doc-from-prototype.md` | `prototypes/[name]/CONCEPT.md` 或 `design/concepts/[name].md` |
| `brief` | `.claude/docs/templates/game-brief.md`（`references/from-a-game.md`） | `prototypes/[name]/brief.md`，以及 `design/game-brief.md` |

**`design` 输出随工作流层级缩放**（在阶段 1 中解析）：
- **`full`** — 生成完整的 8 章节 GDD。
- **`standard`** — 生成 5 章节的 GDD（Overview、Detailed Design、Edge Cases、Dependencies、Acceptance Criteria；当恢复的系统定义了数值规则时 + Formulas）。跳过 Player Fantasy 和 Tuning Knobs。
- **`minimal`** — 生成一页式格式的**游戏简报**（`.claude/docs/templates/game-brief.md`），而不是 GDD。对于整个游戏（路径就是代码根目录本身），写 `design/game-brief.md`；对于单个逆向工程的系统，写 `design/[system-name]-brief.md`。

（`architecture`、`concept` 和 `brief` 输出与层级无关。）

**草稿结构**：
- 捕获**存在什么**（机制、模式、实现）
- 记录**为什么存在**（与用户澄清的意图）
- 识别**缺少什么**（未处理的边界情况、设计中的缺口）
- 标记**后续工作**（平衡调优、缺失的功能）

### 标记来源——必需，位于此技能所写每份文档的顶部

此处生成的文档与设计师手写的文档落在相同的路径、相同的格式，并且**每个下游消费者对两者一视同仁**。`/design-review` 检查其完整性，`/create-epics` 从中派生史诗，`/create-stories` 将其行转化为验收标准。没有任何地方会询问它来自哪里。

区别不是表面上的：作者编写的 GDD 陈述的是**意图**，而这份文档陈述的是**观察到的行为加上推断**。当它们不一致时，第一种情况下需要改变的是代码，第二种情况下需要改变的是文档——而除非文档说明，否则读者无法分辨自己拿着的是哪一种。

在标题正下方输出此内容：

```markdown
> **Reverse-documented from implementation** — generated by `/reverse-document`
> from `[path]` on `[date]`, at commit `[short-sha]`.
> This records what the code **does**; intent marked `INTENT UNKNOWN` below was
> inferred, not confirmed by the author. Where this document and the code
> disagree, do not assume the document is the requirement.
```

修订时保留此横幅。如果之后有人确认了意图并将文档采纳为作者编写的设计，移除它是他们的明确行为——而不是下一次编辑的副作用。

## 阶段 6：展示草稿并请求批准

**协作协议**：
```
I've drafted the [system-name] design document based on your code and clarifications.

[Show key sections: Overview, Mechanics, Formulas, Design Intent]

ADDITIONS I MADE:
- Documented [mechanic] as "[intent]" per your clarification
- Added edge cases not in code (e.g., what if [resource] hits 0 mid-[action]?)
- Flagged balance concern: [scaling type] scaling at [boundary condition]

SECTIONS MARKED AS INCOMPLETE:
- "[System] interaction with [other-system]" (not fully implemented yet)
- "[Variant or feature]" (only [subset] implemented so far)

May I write this to [output path]?
```

在提示中使用与层级相符的输出路径：对于 `full`/`standard` GDD 使用 `design/gdd/[system-name].md`，对于 `minimal` 简报使用 `design/[system-name]-brief.md`。

**在 `collaborative` 下**——等待批准；用户可能在写入前要求更改。**在 `guided` 下**——这是一个*新*文件，因此 `automation-modes.md:81` 仍然会询问它（“May I write?” 仅对新文件询问）；如果目标已存在，展示差异并继续，无需等待明确的“是”。**在 `autonomous` 下**——写入并记录决策。

## 阶段 7：写入带元数据的文档

批准后，使用特殊标记写入文件：

```markdown
---
status: reverse-documented
source: [path/]
date: [today]
verified-by: [User name]
---

# [System Name] Design

> **Note**: This document was reverse-engineered from the existing implementation.
> It captures current behavior and clarified design intent. Some sections may be
> incomplete where implementation is partial or intent was unclear.

[Rest of document...]
```

## 阶段 8：标记后续工作

写入后，建议下一步：

```
✅ Written to design/gdd/combat-system.md

FOLLOW-UP RECOMMENDED:
1. Run /balance-check on combat formulas (exponential scaling concern)
2. Create ADR for stamina system architecture decision
3. Implement missing edge cases:
   - Stamina depletion mid-combo behavior
   - Stagger state during dodge
4. Extend the design document when weapon variety is implemented

Would you like me to tackle any of these now?
```

---

## 模板选择逻辑

| 如果分析…… | 使用模板…… | 因为…… |
|----------------|-----------------|------------|
| `<code root>/gameplay/*` | design-doc-from-implementation.md | 游戏机制 → GDD |
| `<code root>/core/*`, `<code root>/ai/*` | architecture-doc-from-code.md | 核心系统 → ADR |
| `prototypes/*` | concept-doc-from-prototype.md | 实验 → 概念文档 |
| `<code root>/networking/*` | architecture-doc-from-code.md | 技术系统 → ADR |
| `<code root>/ui/*` | design-doc-from-implementation.md | UI/UX → 设计规范 |

---

## 示例会话：逆向文档化一个系统

```
User: /reverse-document design <code root>/gameplay/[system]

Agent: I'll analyze your [system] implementation to create a design document.
       [Reads code, discovers mechanics, formulas]

Agent: I've analyzed <code root>/gameplay/[system]/. Here's what I found:
       [Shows mechanics, formulas, unclear areas]

       Before drafting, could you clarify:
       1. [Resource] system intent?
       2. Is [mechanic] a core pillar?
       3. [Value] scaling — intentional or needs tuning?

User: 1. [Resource] is for pacing, prevent [unwanted behavior]
      2. [Mechanic] is core — I want [design intent]
      3. Yeah, exponential is too much, should be linear

Agent: Perfect, that clarifies the vision. Let me draft the design document.
       [Shows draft with clarified intent]

       May I write this to design/gdd/[system-name].md?

User: Yes, write it.

Agent: ✅ Written to design/gdd/[system-name].md
       ✅ Marked as [REVERSE-DOCUMENTED]
       ✅ Flagged [value] scaling for rebalancing

       Next steps:
       - Update [formula] to [corrected scaling]
       - Run /balance-check to validate [curve]
       - Document [mechanic] as core pillar in game-pillars.md
```

---

## 协作协议

此技能遵循协作设计原则：

1. **先分析**：阅读代码，理解实现
2. **询问意图**：询问“为什么”，而不仅仅是“什么”
3. **呈现发现**：展示发现，突出不明确之处
4. **用户澄清**：将意图与偶然区分开
5. **起草文档**：基于现实 + 意图创建文档
6. **展示草稿**：显示关键章节，解释新增内容
7. **获取批准**：“May I write to [filepath]?” 批准后：结论：**COMPLETE**——文档已生成。拒绝后：结论：**BLOCKED**——用户拒绝写入。
8. **标记后续**：建议相关工作，不要自动执行

**绝不假设意图。在记录“为什么”之前总是先询问。**
