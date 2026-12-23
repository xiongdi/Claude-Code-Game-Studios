# /create-architecture — 阶段 0：加载全部上下文

> 属于 `/create-architecture` 的一部分。`SKILL.md` 说明了何时读取本文件；它所解析的设置以及其后续标题下的规则在此仍然适用。

## 阶段 0：加载全部上下文

**本文件内容：**

- 0a. 引擎上下文（关键）
- 0b. 设计上下文 + 技术需求提取
- 0c. 现有架构决策
- 0d. 生成知识缺口清单
- 0e. 现有架构文档

在做任何其他事情之前，按以下顺序加载完整的项目上下文：

### 0a. 引擎上下文（关键）

完整阅读四份项目级引擎文档——它们篇幅不大，且每一部分都会被用到：

1. `docs/engine-reference/[engine]/VERSION.md`
   → 提取：引擎名称、版本、LLM 知识截止时间、截止后风险等级
2. `docs/engine-reference/[engine]/breaking-changes.md`
   → 提取：所有 HIGH 和 MEDIUM 风险变更
3. `docs/engine-reference/[engine]/deprecated-apis.md`
   → 提取：应避免使用的 API
4. `docs/engine-reference/[engine]/current-best-practices.md`
   → 提取：与训练数据不同的截止后最佳实践

然后**只阅读本游戏实际使用其领域的模块文档**——而不是整个 `modules/` 目录：

5. `docs/engine-reference/[engine]/modules/` — 用 glob 确定其中存在哪些文件，然后与 `design/gdd/systems-index.md` 中出现的领域进行匹配（与 ADR 模板使用相同的领域词汇：Physics、Rendering、UI、Audio、Navigation、Animation、Networking、Core、Input）。阅读匹配的模块；跳过其余的。
   → 提取：各领域的当前 API 模式

   没有多人系统的游戏在编写架构时不需要加载网络模块，而加载它的成本与需要它的游戏相同。**如果领域匹配不明确，就阅读该模块**——在此处遗漏一条引擎约束的代价远高于一次多余的读取，因为本阶段正是这些约束被固化进架构的地方。

如果未配置引擎，则停止并提示：
> "未配置引擎。请先运行 `/setup-engine`。在不知道目标引擎及其版本的情况下无法编写架构。"

### 0b. 设计上下文 + 技术需求提取

加载已批准的设计文档，并从每份文档中提取技术需求。按章节阅读每份文档：用 Grep 工具（模式 `^#`，内容模式）找到所需的标题，然后用 offset 和 limit 读取这些范围。

1. `design/gdd/game-concept.md` — 游戏支柱、类型、核心循环
2. `design/gdd/systems-index.md` — 所有系统、依赖关系、优先级层级

**在阅读其中任何一份之前，先检查两者是否都存在。此处两者都不是可选的，且两者都需要缺失分支**——§0a 会因引擎未配置而停止，而这两份文档同样重要：

- **`systems-index.md` 缺失** — 停止：
  > "未找到系统索引。请先运行 `/map-systems`。在没有它的情况下编写的架构会为无人梳理过的系统凭空发明层级，而下游的每个 ADR、史诗和故事都会继承这一发明。"
  在 `minimal` 模式下索引不是必需的（见 SKILL.md 中的 `workflow` 列表）——说明这一点，并改为从简报继续。
- **`game-concept.md` 缺失** — 在 `standard`/`full` 模式下，停止并指向 `/brainstorm`。在 `minimal` 模式下，改为阅读 `design/game-brief.md`；如果它也不存在，则停止——没有可供架构设计依据的设计记录。
- **存在但为空或仍为模板占位符** — 视为缺失。存在但为空是最像"存在"的情况。

不要在部分读取的情况下继续并稍后再做说明。本阶段正是设计假设被固化进 ADR 的地方，在此处做出的假设会被下游所有环节重新推导，而不是被重新检查。
3. 项目配置 — 来自 `project.yaml` 的 `naming.*` 和 `performance.*`（对于任何缺失或为空的键，回退到 `.claude/docs/technical-preferences.md`）；来自 `.claude/docs/technical-preferences.md` 的允许库和禁止模式（尚未迁移到 project.yaml）
4. **`design/gdd/` 中的每一份 GDD** — 从承载技术需求的章节中提取技术需求，**而不是从整个文件中提取**。先确定分母（glob `design/gdd/*.md`，计数为 **N**），然后：
   ```
   Grep pattern="^## (Detailed Rules|Detailed Design|Formulas|Dependencies|Tuning Knobs|Acceptance Criteria)" glob="design/gdd/*.md" output_mode="content" -A 40
   ```
   Overview 和 Player Fantasy 是叙述性的，不隐含任何架构；被扫描的集合才是规则、数值和跨系统契约所在之处。接受 `## Detailed Rules` 或 `## Detailed Design` 任一名称——设计标准与 GDD 模板在名称上不一致，但它们指代同一章节。

   当一份 GDD 匹配到**零个**章节时（它早于该模板——零匹配意味着"非结构化"，绝不是"没有需求"），或者当被扫描的章节引用了其自身之外的材料时，完整阅读该 GDD。**绝不要把缺失的章节当作缺失的需求**：报告任何未贡献内容的 GDD，而不是让它悄无声息地从下面的基线中消失。

   对每一份 GDD，提取：
   - 游戏规则所隐含的数据结构
   - 已声明或隐含的性能约束
   - 系统所需的引擎能力
   - 跨系统通信模式（谁与谁通信、如何通信）
   - 必须持久化的状态（存档/读档影响）
   - 线程或时序要求

构建一份**技术需求基线**——一份跨所有 GDD 提取出的全部需求的扁平列表，编号为 `TR-[system]-[NNN]`，即 TR 注册表的 ID 格式。这是架构必须覆盖的完整集合。

**ID 来自 TR 注册表，而不是来自一次新的计数。** 故事和 ADR 会引用 TR-ID，而 `/architecture-review` 会将它们永久保留在 `docs/architecture/tr-registry.yaml` 中。在重新运行时从 001 开始编号的基线会给某项需求分配一个与故事已引用的 ID 不同的 ID。因此，在编号之前：

- **注册表存在且有条目：** 读取 `docs/architecture/tr-registry.yaml`。与同一系统的 `active` 条目匹配的需求（意图相同，措辞可能不同）保留该条目的 ID。跳过 `deprecated` 和 `superseded-by` 条目；它们是有意退役的。其他所有需求都是**临时的**：从 `bash .claude/scripts/registry.sh next-id tr <system>` 开始编号，使其无法复用已注册或已退役的 ID，并标记为 `(provisional)`。`/architecture-review` 会将其注册并赋予永久 ID。
- **注册表缺失，或 `requirements: []`：** 所有 ID 都是临时的。在基线的标题行中说明这一点，以免有人将它们当作永久 ID 引用。

按如下形式呈现：

```
## Technical Requirements Baseline
Extracted from [N] GDDs | [X] total requirements | [R] registered, [P] provisional
(TR registry: [read, E entries | absent | empty])

| Req ID | GDD | System | Requirement | Domain |
|--------|-----|--------|-------------|--------|
| TR-combat-001 | combat.md | Combat | Hitbox detection per-frame | Physics |
| TR-combat-002 | combat.md | Combat | Combo state machine | Core |
| TR-inventory-001 (provisional) | inventory.md | Inventory | Item persistence | Save/Load |
```

这份基线会输入到后续的每一个阶段。到本次会话结束时，不应有任何 GDD 需求缺少支持它的架构决策。

### 0c. 现有架构决策

为了解**已经决定了什么以及属于哪个领域**，扫描 ADR 头部——不要为了生成一份编号和领域列表而完整阅读每一份 ADR：
```
Grep pattern="^## (Status|Summary)" glob="docs/architecture/adr-*.md" output_mode="content" -A 4
Grep pattern="\*\*Domain\*\*" glob="docs/architecture/adr-*.md" output_mode="content"
```
`## Summary`（两句话说明做了什么以及为什么）加上 `## Status` 和引擎兼容性中的 `Domain` 字段，恰好就是"决定了什么及其领域"。根据扫描结果列出找到的 ADR、它们的状态和领域。只有当本次会话中的新决策会与某份 ADR 冲突且你需要其推理时，才完整阅读该特定 ADR——而不是为了构建清单。按章节阅读它：用 Grep 工具（模式 `^#`，内容模式）找到标题，然后用 offset 和 limit 读取这些范围。

### 0d. 生成知识缺口清单

在继续之前，显示一份结构化摘要：

```
## Engine Knowledge Gap Inventory
Engine: [name + version]
LLM Training Covers: up to approximately [version]
Post-Cutoff Versions: [list]

### HIGH RISK Domains (must verify against engine reference before deciding)
- [Domain]: [Key changes]

### MEDIUM RISK Domains (verify key APIs)
- [Domain]: [Key changes]

### LOW RISK Domains (in training data, likely reliable)
- [Domain]: [no significant post-cutoff changes]

### Systems from GDD that touch HIGH/MEDIUM risk domains:
- [GDD system name] → [domain] → [risk level]
```

使用 `AskUserQuestion`：
- 提示："一个或多个引擎领域属于 HIGH RISK——LLM 在这些领域的知识可能不可靠。这些领域的架构建议在付诸行动之前应与引擎文档交叉核对。你希望如何继续？"
- 选项：
  - `[A] 继续——在输出中全程标记 HIGH RISK 领域`
  - `[B] 让我先查看引擎参考——在此暂停`
  - `[C] 告诉我哪些领域是 HIGH RISK 以及原因`

### 0e. 现有架构文档

Glob `docs/architecture/architecture.md`。如果它存在，本次运行会更新它——绝不会在未询问的情况下替换它。读取其 `## Document Status` 块及其 `##` 标题，然后使用 `AskUserQuestion`：
- 提示："架构文档已存在（v[N]，[最后更新日期]）。本次运行应该做什么？"
- 选项：`[A] 就地更新选定的章节` / `[B] 重写整个文档——替换现有文件` / `[C] 停止`

选择 `[A]` 时，询问要更新哪些章节。阶段 1–6 只编写这些章节，并说明跳过了哪些；阶段 7 只替换这些章节并将 `Version` 提升到 N+1，其余所有章节保持不变。`[B]` 会运行完整的流程，且阶段 7 的询问会说明它将替换现有文件。

焦点区域参数（`layers`、`data-flow`、`api-boundaries`、`adr-audit`）相当于选择了该单个章节的 `[A]`：它只运行其对应阶段（1、3、4 或 5），并由阶段 7 写入该章节。阶段 7b 仍会在更新后的文档上运行——更新稿与初稿一样需要评审，在会评审初稿的评审模式下进行。如果没有现有文档，就没有可更新的内容——说明这一点，并改为提供完整流程。

---
