---
name: map-systems
description: "Decompose a concept into individual systems, map dependencies, prioritize design order, create the systems index."
argument-hint: "[next | system-name] [--review full|lean|solo]"
user-invocable: true
allowed-tools: Read, Glob, Grep, Write, Edit, AskUserQuestion, TaskCreate, TaskGet, TaskList, TaskUpdate, Agent, Bash(bash "*/.claude/skills/map-systems/../../hooks/yaml-helper.sh" resolve_config *)
model: sonnet
---

!`bash "${CLAUDE_SKILL_DIR}/../../hooks/yaml-helper.sh" resolve_config --keys review_mode,automation,workflow,docs.density,project.stage`

以上已解析——按原样使用；`--review` 会覆盖 `review_mode`。若无输出块 →
使用 `.claude/docs/config-resolution.md` 中的默认值。

# 系统映射


当此技能被调用时：

## 解析参数

两种模式：

- **无参数**：`/map-systems` — 运行完整的分解工作流（阶段 1-5）
  以创建或更新系统索引。
- **`next`**：`/map-systems next` — 从索引中挑选优先级最高的未设计系统，
  并移交给 `/design-system`（阶段 6）。


完整的检查模式见 `.claude/docs/director-gates.md`。各个门禁的定义位于 `.claude/docs/director-gates/[gate-id].md` —— 被生成的 agent 会读取自己的门禁文件；不要在父会话中读取它。


每次 `AskUserQuestion` 调用都遵循 `.claude/docs/automation-modes.md`
（协作模式始终询问 · 引导模式仅询问重大事项 · 自主模式记录并继续；
`automation_always_ask` 类别始终提示）。在协作模式下，系统列表、依赖关系、
优先级和写入批准是彼此独立的问题：每个问题都会等待其答案后，下一步才会运行。

**`docs.density`** —— 它控制每个小节的*深度*，而 `workflow`
控制哪些小节存在。`modes.rigor` 会同时设置两者；若要单独调整深度，请显式设置
`docs.density`：`terse`（默认，通过 `rigor: minimal`）= 每个系统一行描述；
`balanced` = 每个系统一段简短说明 + 依赖关系注释（`rigor: standard`）；
`thorough` = 完整的逐系统理由说明 + 关系分析。将其应用于
你撰写的每个小节。

> **逐系统说明文字应放在哪里。** `templates/systems-index.md` 的 Systems
> Enumeration 是一个固定列的表格，没有描述列，因此在
> `balanced` 和 `thorough` 下，说明文字应放在 `## Overview` 中——在 `balanced` 下每个系统一段简短说明，
> 在 `thorough` 下再加上关系分析——
> 以及 `## Dependency Map` 的层级注释中。**不要向枚举表格添加列**
> ——它是 `.claude/docs/templates/systems-index.md` 中的固定契约，其使用方
> （`/design-system` §6 和 §7、`/create-epics`）都是按照它所定义的列编写的。
> 加宽该表格属于模式变更，而不是格式选择。
>
> **使用方实际如何读取它。** 没有任何程序按位置解析此表格。
> 提到 `systems-index.md` 的两个脚本
> （`gdd-structure-check.sh:51`、`review-scope.sh:40`）在 `case` 语句中**按文件名**匹配它，
> 完全不解析任何列；两个技能则**按名称**以 **`Category` 列**为键
> （`design-system:229`、`:780`）。因此 `Category` 是绝不能重命名或删除的列，
> 而该表格之所以是固定契约，是因为每个使用方都是按照模板所定义的列集合编写的。
> 在 `terse` 下，该表格加上一段 `## Overview` 就是全部输出。

**`workflow`**（见 `.claude/docs/workflow-modes.md`）：
- `full` / `standard` — 在 `/design-system` 之前必需（必须先映射系统，
  才能编写逐系统 GDD）。
- `minimal` — 非必需（游戏简报取代系统索引）。仍可自愿运行。

---

## 阶段 1：读取概念（必需上下文）

读取游戏概念及任何现有设计工作。这为系统分解提供原始素材。
按小节读取每个文档：使用 Grep 工具（模式 `^#`，内容模式）找到所需标题，
然后用 offset 和 limit 读取这些范围。

**必需：**
- 读取 `design/gdd/game-concept.md`（在 `minimal` 下，改为读取 `design/game-brief.md`）
  —— **若两者都找不到，则以清晰消息失败**：
  > "未找到游戏概念。请先运行 `/brainstorm` 创建一个，然后再回来
  > 将其分解为系统。"

**可选（若存在则读取）：**
- 读取 `design/gdd/game-pillars.md` —— 支柱约束优先级和范围
- 读取 `design/gdd/systems-index.md` —— 若存在，则从上次中断处**继续**
  （更新，而不是从头重建）
- Glob `design/gdd/*.md` —— 检查哪些系统 GDD 已存在

**若系统索引已存在：**
- 读取它并向用户展示当前状态
- 使用 `AskUserQuestion` 询问：
  "系统索引已存在，包含 [N] 个系统（[M] 个已设计，[K] 个未开始）。
  你想做什么？"
  - 选项："用新系统更新索引"、"设计下一个未设计的系统"、
    "审查并修订优先级"

---

## 阶段 2：系统枚举（协作）

提取并识别游戏所需的所有系统。这是本技能的核心创意部分——
它需要人类判断，因为概念文档很少明确枚举每个系统。

### 步骤 2a：提取显式系统

扫描游戏概念中直接提到的系统和机制：
- 核心机制小节（最明确）
- 核心循环小节（暗示哪些系统驱动每个循环层级）
- 技术考量小节（网络、程序化生成等）
- MVP 定义小节（必需功能 = 必需系统）

### 步骤 2b：识别隐式系统

对每个显式系统，识别它所暗示的**隐藏系统**。游戏总是
需要比概念文档提到的更多系统。使用此推断模式：

- "物品栏"暗示：物品数据库、装备槽位、重量/容量规则、
  物品栏 UI、用于存档/读档的物品序列化
- "战斗"暗示：伤害计算、生命值系统、命中检测、状态效果、
  敌人 AI、战斗 UI（血条、伤害数字）、死亡/重生
- "开放世界"暗示：流式加载/分块、LOD 系统、快速旅行、地图/小地图、
  兴趣点追踪、世界状态持久化
- "多人游戏"暗示：网络层、大厅/匹配、状态同步、
  反作弊、网络 UI（延迟、玩家列表）
- "制作"暗示：配方数据库、材料采集、制作 UI、
  成功/失败机制、配方发现/学习
- "对话"暗示：对话树系统、对话 UI、选择追踪、NPC
  状态管理、本地化钩子
- "成长"暗示：XP 系统、升级机制、技能树、解锁
  追踪、成长 UI、成长存档数据

在对话文本中解释每个隐式系统为何需要（并举例）。

### 步骤 2c：用户审查

按类别组织展示枚举结果。对每个系统，显示：
- 名称
- 类别
- 简短描述（1 句话）
- 它是显式的（来自概念）还是隐式的（推断的）

然后使用 `AskUserQuestion` 收集反馈：
- "这个列表是否缺少系统？"
- "其中是否有系统应该合并或拆分？"
- "是否有列出的系统是本游戏不需要的？"

**在 `collaborative` 下** —— 迭代直到用户批准枚举结果。
**在 `guided` 下** —— 询问一次，应用答案并继续；不要循环。
**在 `autonomous` 下** —— 不要询问。通过 `log_decision` 记录枚举结果及其推断出的系统，
然后继续。

---

## 阶段 3：依赖映射（协作）

对每个系统，确定它依赖什么。如果系统 A 在没有系统 B 先存在的情况下
无法运作，则系统 A "依赖"系统 B。

### 步骤 3a：映射依赖关系

对每个系统，列出其依赖项。使用这些依赖启发式：
- **输入/输出依赖**：系统 A 产生系统 B 需要的数据
- **结构依赖**：系统 A 提供系统 B 接入的框架
- **UI 依赖**：每个玩法系统都有一个对应的 UI 系统
  依赖于它（但 UI 在玩法系统之后设计）

### 步骤 3b：按依赖顺序排序

将系统排列成层级：
1. **基础层**：零依赖的系统（最先设计和构建）
2. **核心层**：仅依赖基础层系统的系统
3. **功能层**：依赖核心层系统的系统
4. **表现层**：包裹玩法系统的 UI 和反馈系统
5. **打磨层**：元系统、教程、分析、无障碍

### 步骤 3c：检测循环依赖

检查依赖图中是否存在环。若发现：
- 向用户高亮显示
- 提出解决方案（接口抽象、同时设计、通过在两个系统之间
  定义契约来打破循环）

### 步骤 3d：向用户展示

以分层列表展示依赖图。高亮显示：
- 任何循环依赖
- 任何"瓶颈"系统（许多其他系统依赖它们——这些是高风险）
- 任何没有依赖方的系统（叶节点——风险较低，可以较晚设计）

使用 `AskUserQuestion` 询问："这个依赖排序看起来正确吗？是否有
我遗漏的依赖，或应该移除的依赖？"

**审查模式检查** —— 在生成 TD-SYSTEM-BOUNDARY 之前应用：
- `solo` → 跳过。注明："TD-SYSTEM-BOUNDARY 已跳过 —— Solo 模式。" 继续优先级分配。
- `lean` → 跳过（不是 PHASE-GATE）。注明："TD-SYSTEM-BOUNDARY 已跳过 —— Lean 模式。" 继续优先级分配。
- `full` → 照常生成。

**依赖映射获批后，在继续优先级分配之前，通过 `Agent` 使用门禁 TD-SYSTEM-BOUNDARY（`.claude/docs/director-gates/td-system-boundary.md`）生成 `technical-director`。**

传入：依赖图（每个系统 → 它依赖什么）、层级分配、瓶颈系统，以及任何循环依赖及其拟议解决方案。

展示评估结果。若为 REJECT，与用户修订系统边界，展示修订后的依赖图，
然后才进入优先级分配。若为 CONCERNS，在系统索引中内联注明并继续。
若为 NOT ASSESSED [缺少输入]，它不算 APPROVE：指出缺少什么，然后补充并重新运行门禁，
或在索引草稿中注明 `TD-SYSTEM-BOUNDARY: NOT ASSESSED — [input]` 后继续。

---

## 阶段 4：优先级分配（协作）

根据每个系统所需的里程碑，将其分配到优先级层级。

### 步骤 4a：基于概念自动分配

使用这些启发式进行初始分配：
- **MVP**：概念中"MVP 必需"小节提到的系统，加上它们的
  基础层依赖
- **垂直切片**：在一个区域内提供完整体验所需的系统
- **Alpha**：所有剩余的玩法系统
- **完整愿景**：打磨、元系统和锦上添花的系统

### 步骤 4b：用户审查

以表格展示优先级分配。对每个层级，解释系统
为何被放在那里。

使用 `AskUserQuestion` 询问："这些优先级分配符合你的愿景吗？
哪些系统应该提高或降低优先级？"

在对话中解释理由："我把 [系统] 放在 MVP，因为核心循环
需要它——没有 [系统]，30 秒循环无法运作。"

**如何表述理由** —— 这约束的是你*说*什么，而不是你写的列。
两个表格都没有 `Why` 列：Systems Enumeration 是
`# / Name / Category / Priority / Status / Design Doc / Depends On`，而
Recommended Design Order 是 `Order / System / Priority / Layer / Agent(s) /
Est. Effort`。理由存在于上方的对话中，以及（对于用户在会话结束后仍应看到的内容）
索引的 `## Overview` 段落中。不要为此发明一列。

将技术必要性与玩家体验理由混合。纯粹的技术论证——"伤害系统需要伤害数学"——
当该系统直接塑造玩家感受时，单独使用是不够的。好的理由会同时点明两者，
并引用它所服务的支柱：
- "核心循环所需——没有它，玩家的主要选择就没有
  后果（支柱 [N]：[支柱名称]）"
- "这是 [系统] 的身份得以确立之处——这里的属性定义
  正是让它感觉不同于 [兄弟系统] 的原因"
- "之后每个经济决策的基础——玩家必须先理解
  成本，建立在其上的任何选择才有意义"

> **用*本项目*的内容填写方括号。** 方括号中的槽位不是
> 装饰。从另一个游戏的示例中复制的理由会带有那个
> 游戏的词汇，而不是本游戏的。

**审查模式检查** —— 在生成 PR-SCOPE 之前应用：
- `solo` → 跳过。注明："PR-SCOPE 已跳过 —— Solo 模式。" 继续步骤 4c。
- `lean` → 跳过（不是 PHASE-GATE）。注明："PR-SCOPE 已跳过 —— Lean 模式。" 继续步骤 4c。
- `full` → 照常生成。

**优先级获批后，在写入索引之前，通过 `Agent` 使用门禁 PR-SCOPE（`.claude/docs/director-gates/pr-scope.md`）生成 `producer`。**

从索引传入该门禁的字段：完整愿景范围（索引中的每个系统）、MVP 定义（MVP 层级的系统）、
范围层级（每个里程碑层级的系统数量，附估计实现量——系统数量 × 平均复杂度）、
所述项目时间线作为时间线估计，以及团队规模。

展示评估结果。PR-SCOPE 回答 REALISTIC / OPTIMISTIC / UNREALISTIC。
若为 UNREALISTIC，在写入索引前提出修订优先级层级分配。
若为 OPTIMISTIC，展示 producer 建议的调整，并询问是否在写入前将其应用到层级；
若用户拒绝，注明并继续。若为 NOT ASSESSED [缺少输入]——通常是团队规模或时间线——
它不算 REALISTIC：指出缺少什么，然后补充并重新运行门禁，
或在索引草稿中注明 `PR-SCOPE: NOT ASSESSED — [input]` 后继续。

### 步骤 4c：确定设计顺序

结合依赖排序 + 优先级层级，得出最终设计顺序：
1. MVP 基础层系统优先
2. MVP 核心层系统其次
3. MVP 功能层系统第三
4. 垂直切片的基础层/核心层系统
5. ……依此类推

这是团队编写 GDD 的顺序。

---

## 阶段 5：创建系统索引（写入）

### 步骤 5a：起草文档

使用 `.claude/docs/templates/systems-index.md` 中的模板，用阶段 2-4 的所有数据
填充系统索引：
- 填写枚举表格
- 填写依赖图
- 填写推荐设计顺序
- 填写高风险系统
- 填写进度追踪器（所有系统初始为"未开始"，除非 GDD 已存在）

### 步骤 5b：批准

展示文档摘要：
- 按类别统计的系统总数
- MVP 系统数量
- 设计顺序中的前 3 个系统
- 任何高风险项

**在 `automation: collaborative` 下** —— 询问："我可以将系统索引写入
`design/gdd/systems-index.md` 吗？" 等待批准。仅在得到
"是"之后才写入文件。

**在 `automation: guided` 下** —— **新建**索引会得到同样的"我可以写入……吗？"
问题，因为 `.claude/docs/automation-modes.md` 规定 `guided` 对新文件询问"我可以
写入吗？"。当索引已存在时，展示上述摘要，
说明目标位置（`design/gdd/systems-index.md`），并直接写入更新，无需
等待明确的"是"。之后说明你写了什么。

**审查模式检查** —— 在生成 CD-SYSTEMS 之前应用：
- `solo` → 跳过。注明："CD-SYSTEMS 已跳过 —— Solo 模式。" 继续步骤 5c。
- `lean` → 跳过（不是 PHASE-GATE）。注明："CD-SYSTEMS 已跳过 —— Lean 模式。" 继续步骤 5c。
- `full` → 照常生成。

**系统索引写入后，通过 `Agent` 使用门禁 CD-SYSTEMS（`.claude/docs/director-gates/cd-systems.md`）生成 `creative-director`。**

传入：系统索引路径；游戏支柱和核心幻想——来自 `design/gdd/game-concept.md`，
或在 `minimal` 下来自 `design/game-brief.md` 的推介语和"它们给人的感觉"一行（该文件没有支柱）；
每个层级的优先级层级分配（MVP / 垂直切片 / Alpha / 完整愿景）；
以及依赖图中的高风险和瓶颈系统。

展示评估结果。若为 REJECT，在 GDD 编写开始前与用户修订系统集合。
若为 CONCERNS，展示它们并使用 `AskUserQuestion`：`修订系统集合` / `接受——将其记录在索引中` / `进一步讨论`。
选择*修订*时，与用户重做受影响的系统，并在重写索引前再次询问。
选择*接受*时——该选项名称即表明编辑，因此选择它即是询问——将其记录在系统索引中，作为一条 `> **Creative Director Note**`
放在 **`## Priority Tiers` 表格的正下方**，注明每个
关注点适用的层级——例如 `> **Creative Director Note** (MVP): …`。
`templates/systems-index.md` 有一个 Priority Tiers *定义表格*，而不是
每个层级一个小节，因此没有"层级小节顶部"可写入——不要
指示写入者去那里。若为 NOT ASSESSED [缺少输入]，它不算 APPROVE
（`.claude/docs/director-gates.md`）：指出缺少什么，然后补充并
重新运行门禁，或在同一位置记录 `> **Creative Director Note**:
CD-SYSTEMS NOT ASSESSED — [input]` 之前先询问。

### 步骤 5c：更新会话状态

写入后，若 `production/session-state/active.md` 不存在则创建它，然后用以下内容更新：
- 任务：系统分解
- 状态：系统索引已创建
- 文件：design/gdd/systems-index.md
- 下一步：设计各个系统 GDD

**结论：COMPLETE** —— 系统索引已写入 `design/gdd/systems-index.md`。
若用户拒绝：**结论：BLOCKED** —— 用户未批准写入。

---

## 阶段 6：设计各个系统（移交给 /design-system）

进入此阶段的条件：
- 用户在创建索引后对设计系统回答"是"
- 用户调用 `/map-systems [system-name]`
- 用户调用 `/map-systems next`

### 步骤 6a：选择系统

- 若提供了系统名称，在系统索引中找到它
- 若使用了 `next`，挑选优先级最高的未设计系统（按设计顺序）
- 若用户刚完成索引，询问：
  "你现在想开始设计各个系统吗？设计顺序中的第一个系统是 [名称]。
  或者你更愿意在此停止，稍后再回来？"

使用 `AskUserQuestion` 询问："现在开始设计 [system-name]、选择另一个
系统，还是在此停止？"

### 步骤 6b：移交给 /design-system

选定系统后，调用 `/design-system [system-name]` 技能。

`/design-system` 技能处理完整的 GDD 编写流程：
- 从游戏概念、系统索引和依赖 GDD 收集上下文
- 立即创建文件骨架
- 逐一走完所有 8 个必需小节（协作式、增量式）
- 交叉引用现有文档以防止矛盾
- 路由到专家 agent 获取领域专业知识
- 每个小节一经批准即写入文件
- 完成后运行 `/design-review`
- 更新系统索引

**不要在此重复 /design-system 工作流。** 本技能负责系统
*索引*；`/design-system` 负责各个系统的 *GDD*。

### 步骤 6c：循环或停止

`/design-system` 完成后，使用 `AskUserQuestion`：
- "继续下一个系统（[下一个系统名称]）？"
- "选择另一个系统？"
- "本次会话在此停止？"

若继续，返回步骤 6a。

---

## 阶段 7：建议下一步

系统索引创建后（或设计了一些系统后），使用 `AskUserQuestion` 展示下一步操作：

- "系统索引已写入。你接下来想做什么？"
  - [A] 开始设计 GDD —— 运行 `/design-system [first-system-in-order]`
  - [B] 运行 `/gate-check systems-design` —— 概念 → 系统设计门禁；仅当 `project.stage` 仍为 Concept 时提供此项
  - [C] 运行 `/gate-check technical-setup` —— 系统设计 → 技术设置门禁，在 MVP 系统已有 GDD 后
  - [D] 本次会话在此停止

**门禁检查选项（[C]）值得了解**：`/gate-check technical-setup` 检查系统设计阶段
所需的产物是否存在，并在你确定架构之前运行阶段门禁总监。
CD-SYSTEMS 和 TD-SYSTEM-BOUNDARY 是本技能自己的门禁——它们在 `full` 审查模式下
在此运行，而不是在 `/gate-check` 中。

任何单个 GDD 完成后：
- "在新的会话中运行 `/design-review design/gdd/[system].md` 以验证质量"
- "当所有 MVP GDD 完成后运行 `/gate-check technical-setup`"

---

## 协作协议

**适用于 `collaborative` 模式（默认）。** 对于 `guided` 和
`autonomous` 模式，见 `.claude/docs/automation-modes.md`——以下规则
描述的是协作模式的要求，而非普遍行为。

本技能在每个阶段都遵循协作设计原则：

1. 每一步都遵循 **提问 -> 选项 -> 决定 -> 草稿 -> 批准**
2. 在每个决策点使用 **AskUserQuestion**（解释 -> 捕获模式）：
   - 阶段 2："缺少系统？合并或拆分？"
   - 阶段 3："依赖排序正确吗？"
   - 阶段 4："优先级分配符合你的愿景吗？"
   - 阶段 5："我可以写入系统索引吗？"
   - 阶段 6："开始设计、选择其他，还是停止？" 然后移交给 `/design-system`
3. 每次写入文件前询问 **"我可以写入 [filepath] 吗？"**
4. **增量写入**：每设计完一个系统后更新系统索引
5. **移交**：单个 GDD 的编写由 `/design-system` 负责，它处理
   增量式小节写入、交叉引用、设计审查和索引更新
6. **会话状态更新**：在每个里程碑后写入 `production/session-state/active.md`
   （索引已创建、系统已设计、优先级已更改）

**绝不**自动生成完整系统列表并在未经审查的情况下写入。
**绝不**在未经用户确认的情况下开始设计系统。
**始终**展示枚举、依赖关系和优先级以供用户验证。

## 上下文窗口感知

若上下文在任何时候达到或超过 70%，追加此提示：

> **上下文接近上限（≥70%）。** 系统索引已保存到
> `design/gdd/systems-index.md`。请打开新的 Claude Code 会话继续
> 设计各个 GDD——运行 `/map-systems next` 从上次中断处继续。

---

## 建议的下一步

- 运行 `/design-system [first-system-in-order]` 编写第一个 GDD（使用索引中的设计顺序）
- 运行 `/map-systems next` 始终自动挑选优先级最高的未设计系统
- 每个 GDD 编写完成后，在新的会话中运行 `/design-review design/gdd/[system].md`
- 当所有 MVP GDD 编写并审查完成后，运行 `/gate-check technical-setup`
