# /design-system — 阶段 2：收集上下文

> 属于 `/design-system` 的一部分。`SKILL.md` 说明了何时读取本文件；它所解析的设置以及其后续标题下的规则在此处仍然适用。

## 2. 收集上下文（读取阶段）

**本文件包含：**

- 2a：必需读取
- 2b：依赖读取
- 2c：可选读取
- 2d：呈现上下文摘要
- 2e：技术可行性预检

在向用户询问任何问题**之前**，先读取所有相关上下文。这是该技能相对于临时设计的主要优势——它是有备而来的。按章节读取每个 GDD 和 ADR：使用 Grep 工具（模式 `^#`，内容模式）找到所需的标题，然后用 offset 和 limit 读取这些范围。

### 2a：必需读取

> **在 `minimal` 层级下**（design-system 在此层级为自愿使用）：读取 `design/game-brief.md` 以代替游戏概念，并**跳过系统索引读取**——在 `minimal` 层级下，`game-concept.md` 和 `systems-index.md` 均不存在。根据简报中相关的 MVP 功能及其核心循环进行编写。
>
> **此提示以项目层级为准，而非本系统的有效层级。** 当 `workflow_overrides.system_overrides` 将某个系统提升到 `minimal` 项目之上时，两者就会不同——`.claude/docs/settings-guidance.md` 所宣传的正是该覆盖存在的原因（“提升一个深度系统”）。这两个文件缺失是因为*项目*是 `minimal`；将*本系统*提升到 `standard` 或 `full` 并不会创建它们。因此，在 `minimal` 项目上，**即使对于被覆盖的系统**也要走此分支，并读取简报。
>
> 有效层级仍然支配所有下游内容——必需章节集（§1）、骨架（§3）、章节循环（§4）以及 §5a。只有此处的必需*读取*分支遵循项目层级。
>
> **然后在此处一次性从简报中推导出 `Category`、`Layer` 和 `Priority`。** 后续有六个步骤以你刚刚跳过的系统索引为键——§2e 的引擎领域、Section A 和 Section B 的推荐选项、Visual/Audio REQUIRED 表、§6 专家路由，以及 §5-pre 的快速参考——而它们都没有索引缺失的分支。被覆盖的系统在 `standard` 或 `full` 层级下会到达全部六个步骤，因此“跳过索引”会让它们完全没有输入。改为从简报中推导：
>
> - **`Category`**——`templates/systems-index.md` 中九个之一（`Core · Gameplay · Progression · Economy · Persistence · UI · Audio · Narrative · Meta`），根据简报所述该系统*做什么*来选择。
> - **`Layer`**——如果其他系统依赖它则为 `Foundation`，否则为 `Feature`。
> - **`Priority`**——如果简报的构建顺序列出了它则为 `MVP`，否则为 `Post-MVP`。
>
> 在本次运行的其余部分携带这三项，并将它们视为索引的答案。在 §5-pre 的快速参考中**将它们标记为推断**（*“Category: Gameplay（从简报推断——此层级无系统索引）”*），以免后续读者将推导误认为索引事实。**不要**编写系统索引来保存它们：`/map-systems` 拥有该文件（§5d）。
>
> 如果没有此规则，被覆盖的系统会解析为 `full`，落入下方的快速失败读取，并在第一步就以*“未找到游戏概念。请先运行 `/brainstorm`”*中止。

- **游戏概念**：读取 `design/gdd/game-concept.md`——若缺失则失败：
  > “未找到游戏概念。请先运行 `/brainstorm`。”
- **系统索引**：读取 `design/gdd/systems-index.md`——若缺失则失败：
  > “未找到系统索引。请先运行 `/map-systems` 来映射你的系统。”
- **目标系统**：在索引中查找该系统。若未列出，则警告：
  > “[system-name] 不在系统索引中。你想添加它，还是将其作为索引外系统进行设计？”
- **实体注册表**：如果 `design/registry/entities.yaml` 存在，列出该系统拥有的条目以及引用它的条目，每个条目完整列出：
  ```
  bash .claude/scripts/registry.sh slice design/gdd/[system-name].md
  ```
  `referenced_by:` 是一个块列表（键及其路径位于不同行），因此对路径执行 grep 会找到该行，但找不到拥有它的条目；`slice` 会打印拥有它的条目，无论其列表有多长。将这些作为**已知事实**保存在上下文中——即其他 GDD 已经确立、而本 GDD 不得与之矛盾的值。
- **反思日志**：如果 `docs/consistency-failures.md` 存在，则读取它。提取 Domain 与本系统类别匹配的条目。这些是反复出现的冲突模式——在阶段 2d 上下文摘要的“过往失败模式”下呈现它们，以便用户了解该领域此前在何处出现过错误。

### 2b：依赖读取

从系统索引中识别：
- **上游依赖**：本系统所依赖的系统（本系统必须尊重的决策）。
- **下游依赖方**：依赖本系统的系统（本系统必须满足的期望）。

对于每个存在的依赖 GDD，**只读取承载跨系统契约的四个章节**——而非整个 GDD：
```
Grep pattern="^## ([0-9]+\. )?(Dependencies|Formulas|Edge Cases|Tuning Knobs)" glob="design/gdd/[dep].md" output_mode="content" -A 20
```
- 关键接口与数据流（来自 Dependencies）
- 引用本系统输出的公式
- 假定本系统行为的边界情况
- 输入到本系统的调优旋钮

其中大部分已在 `entities.yaml` 中（在 2a 中加载）——注册表的 `formula_map`/`constant_map` 携带了所拥有的值及其 `source:`。优先使用注册表；章节 grep 补充它未包含的内容。

### 2c：可选读取

- **游戏支柱**：如果 `design/gdd/game-pillars.md` 存在，则读取它
- **现有 GDD**：如果 `design/gdd/[system-name].md` 存在，则读取它（继续，而非从头重新开始）
- **相关系统**：**不要**用 glob 读取 `design/gdd/*.md` 来搜寻“主题相关”的系统——对此没有确定性的代理，而这正是注册表旨在取代的读取。`entities.yaml`（2a）已经包含了相关 GDD 会提供的跨系统事实。如果已知某个具体的重叠，将其视为上述依赖并对其进行章节 grep；否则依赖注册表。

### 2d：呈现上下文摘要

在开始设计工作之前，向用户呈现简要摘要：

> **正在设计：[System Name]**
> - 优先级：[来自索引] | 层级：[来自索引]
> - 依赖于：[列表，注明哪些有 GDD、哪些尚未设计]
> - 被依赖于：[列表，注明哪些有 GDD、哪些尚未设计]
> - 需尊重的现有决策：[来自依赖 GDD 的关键约束]
> - 支柱对齐：[本系统主要服务于哪个（些）支柱]
> - **已知跨系统事实（来自注册表）：**
>   - [entity_name]: [attribute]=[value], [attribute]=[value]（由 [source GDD] 拥有）
>   - [item_name]: [attribute]=[value], [attribute]=[value]（由 [source GDD] 拥有）
>   - [formula_name]: variables=[list], output=[min–max]（由 [source GDD] 拥有）
>   - [constant_name]: [value] [unit]（由 [source GDD] 拥有）
>   *（这些值已锁定——如果本 GDD 需要不同的值，请在编写前提出冲突。不要静默使用不同的数字。）*
>
> 如果没有相关的注册表条目：省略“已知跨系统事实”部分。

如果任何上游依赖尚未设计，则警告：
> “[dependency] 还没有 GDD。我们需要对其接口做出假设。考虑先设计它，或者我们可以定义预期契约并将其标记为暂定。”

### 2e：技术可行性预检

在请用户开始设计之前，加载引擎上下文并呈现任何将影响设计的约束或知识缺口。

**步骤 1——确定本系统的引擎领域：**
将系统的类别（来自 systems-index.md）映射到引擎领域：

以 `systems-index.md` 的 `Category` 列为键。`templates/systems-index.md` 定义的全部九个类别都出现在此处；当某个类别跨越多个引擎领域时，选择与系统实际行为匹配的行，并说明你选择了哪一行。

| `Category` | 引擎领域 |
|-----------|--------------|
| `Gameplay` | 战斗 / 碰撞 / 移动用 **Physics**；AI 和寻路用 **Navigation**；无引擎表面的纯规则系统用 **Scripting** |
| `Core` | **Core**——场景管理、状态、资源加载；控制与按键绑定用 **Input** |
| `UI` | UI |
| `Audio` | Audio |
| `Narrative` | Scripting——对话、任务、过场动画 |
| `Progression` | Scripting——与存档相邻的规则逻辑，无专用领域 |
| `Economy` | Scripting——数据与规则逻辑，无专用领域 |
| `Persistence` | Core——保存/加载、设置、序列化 |
| `Meta` | Core——分析、教程、无障碍基础设施 |

> Animation、Rendering 和 Networking 是没有自己类别的引擎领域：需要它们的系统将是 `Gameplay` 或 `Core`。无论你从哪一行进入，都要说明你读取参考的领域。

**步骤 2——读取引擎上下文（如果可用）：**
- 识别引擎和版本：从 `project.yaml` 读取 `engine.name` 和 `engine.version`。独立解析每个字段——如果其键缺失或为空（包括 `project.yaml` 没有 `engine:` 块的情况），则回退到 `.claude/docs/technical-preferences.md`（`[TO BE CONFIGURED]` 值表示未设置）
- 如果引擎已配置，读取 `docs/engine-reference/[engine]/VERSION.md`
- 如果 `docs/engine-reference/[engine]/modules/[domain].md` 存在，则读取它。
  **如果它不存在，请按名称说明**——*“`docs/engine-reference/[engine]/modules/` 下没有 `[domain]` 的引擎参考；未针对固定引擎检查可行性”*——并将其带入 §5-pre。此处静默跳过与运行了可行性检查且未发现问题的结果无法区分，而这正是 `.claude/rules/skill-authoring.md` 义务 3 旨在阻止的失败。

  > **这不是罕见分支。** 上方的领域表为九个类别中的五个指定了 `Scripting` 和 `Core`（`Narrative`、`Progression`、`Economy` → Scripting；`Persistence`、`Meta` → Core），此外 `Gameplay` 和 `Core` 下各有一个子行。Godot 参考提供的是 `animation, audio, input, navigation, networking, physics, rendering, ui`——**没有 `scripting.md`，也没有 `core.md`**。因此大多数非 `Gameplay` 系统每次都会命中缺失分支：每次都要报告它。
- 读取 `docs/engine-reference/[engine]/breaking-changes.md` 中与领域相关的条目
- 找到领域匹配的 ADR，而无需为了解要过滤的字段而读取每个 ADR——先 grep Domain 字段，然后只读取匹配项：
  ```
  Grep pattern="\*\*Domain\*\*" glob="docs/architecture/adr-*.md" output_mode="content"
  ```
  只读取 Domain 与本系统类别匹配的 ADR（其 `## Decision` 和 `## Engine Compatibility` 章节）；跳过其余部分。

**步骤 3——呈现可行性简报：**

如果引擎参考文档存在，在开始设计前呈现：

```
## Technical Feasibility Brief: [System Name]
Engine: [name + version]
Domain: [domain]

### Known Engine Capabilities (verified for [version])
- [capability relevant to this system]
- [capability 2]

### Engine Constraints That Will Shape This Design
- [constraint from engine-reference or existing ADR]

### Knowledge Gaps (verify before committing to these)
- [post-cutoff feature this design might rely on — mark HIGH/MEDIUM risk]

### Existing ADRs That Constrain This System
- ADR-XXXX: [decision summary] — means [implication for this GDD]
  (or "None yet")
```

如果不存在引擎参考文档（引擎尚未配置），显示简短说明：
> “尚未配置引擎——跳过技术可行性检查。如果尚未配置，请在进入架构之前运行 `/setup-engine`。”

**步骤 4——在继续之前询问：**

使用 `AskUserQuestion`：
- “在开始之前有任何要添加的约束吗，还是我们带着这些已记录的约束继续？”
  - 选项：“带着这些已记录的约束继续”、“先添加一个约束”、“我需要检查引擎文档——在此暂停”

---

使用 `AskUserQuestion`：
- “准备好开始设计 [system-name] 了吗？”
  - 选项：“是的，开始吧”、“先给我看更多上下文”、“先设计一个依赖”

---
