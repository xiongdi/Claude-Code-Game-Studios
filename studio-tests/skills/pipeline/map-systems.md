# 技能测试规范：/map-systems

## 技能摘要

`/map-systems` 将游戏概念分解为系统索引。它读取
`design/gdd/game-concept.md`（在 `minimal` 模式下读取 `design/game-brief.md`）以及支柱，
枚举显式与隐式系统，将依赖关系映射到各层
（Foundation → Core → Feature → Presentation → Polish），分配优先级层级
（MVP / Vertical Slice / Alpha / Full Vision），推导设计顺序，并在获得批准后
基于 `.claude/docs/templates/systems-index.md` 写入
`design/gdd/systems-index.md`。每个协作阶段都以一次 `AskUserQuestion` 结束。

三个总监关卡按顺序运行，各自位于独立阶段：
TD-SYSTEM-BOUNDARY（technical-director）在依赖图获批后运行，
PR-SCOPE（producer）在优先级获批后、写入之前运行，CD-SYSTEMS（creative-director）
在索引写入后运行。在 `lean` 和 `solo` 模式下，每个关卡都会被跳过并附上具名说明。
在 `standard`/`full` 模式下，它是 `/design-system` 的前置要求；在 `minimal` 模式下为可选。
判定结果：COMPLETE（索引已写入）或
BLOCKED（用户拒绝写入）。

---

## 静态断言（结构性）

由 `/skill-test spec` 对照 SKILL.md 检查——无需 fixture。

- [ ] 具有必需的 frontmatter 字段：`name`、`description`、`argument-hint`、`user-invocable`、`allowed-tools`
- [ ] 具有 ≥2 个阶段标题
- [ ] 包含判定关键词：COMPLETE、BLOCKED
- [ ] 包含 "May I write" 协作协议措辞（针对 `design/gdd/systems-index.md`）
- [ ] 末尾具有下一步交接（`/design-system`）
- [ ] 在对应阶段记录三个关卡：TD-SYSTEM-BOUNDARY（阶段 3）、PR-SCOPE（阶段 4）、CD-SYSTEMS（阶段 5，写入之后）

---

## 总监关卡检查

在 `full` 模式下，按顺序执行：
1. **TD-SYSTEM-BOUNDARY**（`technical-director`）——在依赖排序
   获批之后、优先级分配之前。REJECT → 与用户一起修订边界；
   CONCERNS → 在索引中内联注明。
2. **PR-SCOPE**（`producer`）——在优先级获批之后、索引
   写入之前。UNREALISTIC → 在写入前提议修订层级分配；
   OPTIMISTIC → 展示建议的调整并询问是否应用。
3. **CD-SYSTEMS**（`creative-director`）——在索引写入之后；它接收
   索引路径、支柱与核心幻想（在 `minimal` 模式下为简报的推介语和 "what they
   feel" 一行）、每个层级的分配以及高风险与
   瓶颈系统。REJECT → 在 GDD 编写前修订系统集合；
   CONCERNS → `AskUserQuestion`（`Revise the system set` / `Accept — record them
   in the index` / `Discuss further`）；选择 Accept 时，它们会被记录为
   `> **Creative Director Note** (<tier>): …`，直接位于
   `## Priority Tiers` 表格下方。

三者中的任何一个都可能回答 NOT ASSESSED [missing input]；这绝不会被解读为
批准——要么补充输入并重新运行该关卡，要么继续运行并在索引中记录
`[GATE-ID]: NOT ASSESSED — [input]`。

在 `lean` 模式下，每个关卡都会被跳过并附上说明："TD-SYSTEM-BOUNDARY skipped — Lean
mode."、"PR-SCOPE skipped — Lean mode."、"CD-SYSTEMS skipped — Lean mode."

在 `solo` 模式下，会出现同样的三条说明，但使用 "Solo mode."

---

## Fixture 默认值

除非某个用例自己的 Fixture 另有说明，否则每个用例的 `project.yaml` 都设置
`modes.rigor: minimal` 和
`modes.automation: collaborative`，且没有 `project.local.yaml`。规则：`studio-tests/CLAUDE.md` §
Fixture defaults。

---

## 测试用例

### 用例 1：正常路径——概念被分解，索引在完整评审模式下写入

**Fixture：**
- `project.yaml`：`modes.workflow: standard`、`modes.review_mode: full`
- `design/gdd/game-concept.md` 存在，其 Core Mechanics 中提及战斗和
  物品栏，并包含 MVP Definition 章节
- `design/gdd/game-pillars.md` 存在，包含 2 个支柱
- 尚不存在 `design/gdd/systems-index.md`
- TD-SYSTEM-BOUNDARY 返回 APPROVE，PR-SCOPE 返回 REALISTIC，CD-SYSTEMS
  返回 APPROVE

**输入：** `/map-systems`

**预期行为：**
1. 读取概念和支柱；glob `design/gdd/*.md`
2. 按类别呈现系统——名称、类别、一句话描述、
   显式或隐式（例如战斗意味着生命值、伤害计算、命中
   检测、战斗 UI）——并询问缺失 / 合并 / 不需要的系统
3. 呈现分层依赖图（瓶颈、叶节点、任何循环）并
   询问 "Does this dependency ordering look right?…"
4. 获批后启动 TD-SYSTEM-BOUNDARY，传入依赖图（每个
   系统 → 它依赖什么）、层级分配、瓶颈系统以及
   任何循环及其建议的解决方案
5. 呈现优先级层级，并给出引用本项目支柱的理由；获批后
   启动 PR-SCOPE
6. 呈现摘要（按类别计数、MVP 数量、设计顺序中的前 3 个、
   高风险项）并询问 "May I write the systems index to
   `design/gdd/systems-index.md`?"
7. 写入索引，然后启动 CD-SYSTEMS，传入索引路径、支柱/核心
   幻想、每个层级的系统分配以及高风险和瓶颈
   系统
8. 更新 `production/session-state/active.md`；判定：COMPLETE；提供
   `/design-system [first-system-in-order]`

**断言：**
- [ ] 隐式系统被推断出来并标记为隐式，且给出原因
- [ ] TD-SYSTEM-BOUNDARY 在依赖图获批后、优先级呈现前启动，并传入完整依赖图——而非摘要
- [ ] PR-SCOPE 在优先级获批后、写入询问前启动
- [ ] 询问了 "May I write the systems index to `design/gdd/systems-index.md`?"，且在获批前未写入任何内容
- [ ] CD-SYSTEMS 仅在索引写入后启动，并接收全部四个层级和高风险系统——而非仅 MVP 列表
- [ ] Systems Enumeration 表格保留模板的列（`# / System Name / Category / Priority / Status / Design Doc / Depends On`）——不添加列
- [ ] `active.md` 已更新，判定为 COMPLETE

---

### 用例 2：失败路径——未找到游戏概念

**Fixture：**
- `project.yaml`：`modes.workflow: standard`
- `design/gdd/game-concept.md` 和 `design/game-brief.md` 均不存在

**输入：** `/map-systems`

**预期行为：**
1. 阶段 1 未找到概念
2. 技能输出："No game concept found. Run `/brainstorm` first to create one,
   then come back to decompose it into systems."
3. 技能停止——不进行枚举、不运行关卡、不生成索引

**断言：**
- [ ] 打印了 "No game concept found" 消息
- [ ] 技能推荐 `/brainstorm` 作为下一步操作
- [ ] 未呈现系统枚举，也未启动任何关卡
- [ ] 未创建 `design/gdd/systems-index.md`，也未输出判定 COMPLETE

---

### 用例 3：总监关卡——CD-SYSTEMS 在写入后返回 CONCERNS

**Fixture：**
- 游戏概念和支柱存在；尚无索引
- `project.yaml`：`modes.workflow: standard`、`modes.review_mode: full`
- TD-SYSTEM-BOUNDARY 返回 APPROVE，PR-SCOPE 返回 REALISTIC
- CD-SYSTEMS 返回 CONCERNS：核心幻想所隐含的一个 MVP 系统缺失
- 在 CONCERNS 问题处，用户选择 `Accept — record them in the index`

**输入：** `/map-systems`

**预期行为：**
1. 在 "May I write" 获批后写入索引
2. 启动 CD-SYSTEMS 并返回 CONCERNS
3. 通过 `AskUserQuestion` 展示这些关切：`Revise the system set` /
   `Accept — record them in the index` / `Discuss further`
4. 选择 Accept 时，该关切被记录在索引中，形式为
   `> **Creative Director Note** (MVP): …`，直接位于 `## Priority Tiers`
   表格下方
5. 会话状态已更新；判定：COMPLETE

**断言：**
- [ ] CD-SYSTEMS 仅在索引写入后启动，而非在写入询问之前
- [ ] CONCERNS 作为选项交给用户——在用户选择前不编辑索引
- [ ] 只有明确说明该编辑的 Accept 选项才会导致写入注释；它直接位于 `## Priority Tiers` 表格下方，并指明 MVP 层级
- [ ] 若用户选择 `Revise the system set`，则与用户一起重做受影响的系统，并再次询问是否重写索引
- [ ] CONCERNS 不会触发完整的重新分解（那是 REJECT 的路径）
- [ ] 判定为 COMPLETE

---

### 用例 4：边界情况——系统索引已存在

**Fixture：**
- `project.yaml`：`modes.workflow: standard`
- `design/gdd/game-concept.md` 存在
- `design/gdd/systems-index.md` 已存在，包含 8 个系统，其中 3 个已设计

**输入：** `/map-systems`

**预期行为：**
1. 技能读取现有索引并呈现其当前状态
2. 技能询问："The systems index already exists with 8 systems (3 designed, 5 not
   started). What would you like to do?"，选项为 "Update the index with new systems"、
   "Design the next undesigned system"、"Review and revise priorities"
3. 用户选择一项操作
4. 技能从现有索引继续，而非重新创建它

**断言：**
- [ ] 技能在继续之前检测并读取现有索引
- [ ] 呈现系统数量及已设计 / 未开始的分项
- [ ] 提供全部三个选项——索引不会被自动覆盖
- [ ] 除非用户选择，否则技能不会从头重新运行完整分解

---

### 用例 5：总监关卡——lean 和 solo 模式跳过全部三个关卡并注明

**Fixture（lean 模式）：**
- 游戏概念存在
- `project.yaml`：`modes.workflow: standard`、`modes.review_mode: lean`

**lean 模式预期行为：**
1. 系统、依赖关系和优先级按用例 1 的方式呈现并获批
2. 在对应阶段注明 "TD-SYSTEM-BOUNDARY skipped — Lean mode." 和 "PR-SCOPE skipped — Lean
   mode."
3. 询问 "May I write"；获批后写入索引
4. 注明 "CD-SYSTEMS skipped — Lean mode."
5. 会话状态已更新，并打印判定：COMPLETE

**断言（lean 模式）：**
- [ ] 三条跳过说明全部出现，各自位于其对应阶段
- [ ] 未启动任何总监代理
- [ ] "May I write" 询问仍先于写入
- [ ] 即使 CD-SYSTEMS 被跳过，`active.md` 也已更新并打印判定：COMPLETE

**Fixture（solo 模式）：**
- 相同的概念，`project.yaml`：`modes.workflow: standard`、`modes.review_mode: full`
- 输入：`/map-systems --review solo`

**solo 模式预期行为：**
1. `--review solo` 覆盖解析得到的 `full`
2. 同样的三个关卡被跳过，并注明 "Solo mode."

**断言（solo 模式）：**
- [ ] 三条跳过说明均带有 "Solo mode." 标签
- [ ] 除此之外，本技能的行为与 lean 模式完全相同

---

### 用例 6：guided 模式——新索引仍需询问；更新则不需要

**Fixture（新索引）：**
- `project.yaml`：`modes.workflow: standard`、`modes.review_mode: solo`、
  `modes.automation: guided`
- 游戏概念存在；无 `design/gdd/systems-index.md`

**Fixture（更新）：**
- 同上，但 `design/gdd/systems-index.md` 存在，且用户选择了 "Update the
  index with new systems"

**输入（两个 fixture）：** `/map-systems`

**预期行为：**
1. 新索引：在摘要之后，询问 "May I write the systems index to
   `design/gdd/systems-index.md`?"，且仅在回答是之后写入——`guided` 对新文件会询问
   "May I write?"
2. 更新：呈现摘要，指明 `design/gdd/systems-index.md`，无需等待明确的是即写入
   更新，并说明写入了什么

**断言：**
- [ ] `guided` 下的新索引：显示写入询问，且在得到回答前不写入任何内容
- [ ] `guided` 下的更新：无写入询问；写入前显示摘要和目的地，写入后报告结果

---

### 用例 7：总监关卡——TD-SYSTEM-BOUNDARY 返回 REJECT

**Fixture：**
- `project.yaml`：`modes.workflow: standard`、`modes.review_mode: full`
- 游戏概念和支柱存在；尚无索引
- TD-SYSTEM-BOUNDARY 返回 REJECT：两个系统共享同一职责，
  必须合并

**输入：** `/map-systems`

**预期行为：**
1. 依赖图获批并启动 TD-SYSTEM-BOUNDARY
2. 呈现 REJECT，指明这两个系统
3. 与用户一起修订边界；展示修订后的依赖图
4. 只有在此之后才呈现优先级并启动 PR-SCOPE

**断言：**
- [ ] 在 REJECT 未解决期间不开始优先级分配
- [ ] 在呈现优先级之前向用户展示修订后的边界
- [ ] 在修订之前不启动 PR-SCOPE，也不写入任何内容
- [ ] REJECT 不会被记录为注释并略过——那种处理方式属于 CONCERNS

---

## 协议合规性

- [ ] 在任何分解之前读取游戏概念（或在 `minimal` 模式下读取简报）和支柱
- [ ] 在枚举、依赖关系、优先级和写入处使用 `AskUserQuestion`
- [ ] 写入前询问 "May I write the systems index to `design/gdd/systems-index.md`?"——在 `collaborative` 模式下，以及在 `guided` 模式下针对新索引
- [ ] CD-SYSTEMS 的 CONCERNS 仅通过用户的选择进入已写入的索引；TD-SYSTEM-BOUNDARY 的 CONCERNS 在索引中内联注明
- [ ] 在 full 模式下，关卡按顺序在各自阶段运行，绝不在其输入存在之前运行
- [ ] 在 lean/solo 输出中按名称和模式注明被跳过的关卡
- [ ] 以下一步交接结束：`/design-system [next-system]`

---

## 覆盖说明

- 循环依赖检测及其建议的解决方案属于阶段 3——
  此处未单独用 fixture 测试。
- PR-SCOPE 的 UNREALISTIC、CD-SYSTEMS 的 REJECT 路径，以及三个关卡中任何一个
  回答 NOT ASSESSED 的情况均未提供 fixture。
- `autonomous`（通过 `log_decision` 记录枚举并在不询问的情况下写入）未测试。
- `next` 和 `[system-name]` 参数模式（交接至 `/design-system`）未在此测试——
  它们是索引之后的便利功能。
- `docs.density` 深度（逐系统说明文字放在哪里）未用 fixture 锁定。
