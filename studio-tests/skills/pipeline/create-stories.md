# 技能测试规范：/create-stories

## 技能摘要

`/create-stories` 将单个 epic 拆分为可供开发者使用的 story 文件。在
`standard`/`full` 工作流下，它读取 `production/epics/[epic-slug]/EPIC.md`、
该 epic 的 GDD、起约束作用的 ADR（按章节限定范围读取，绝不无界读取）、控制清单中本层的规则，以及 TR 注册表中本系统的条目。在 `minimal` 下，它改为从
`design/game-brief.md` 合成一个隐式 epic，并且只有在写入询问中明确提到该 epic 的 `EPIC.md` 之后才写入它。

每个 story 按类型分类（Logic / Integration / Visual/Feel / UI /
Config/Data），这决定了其必需的测试证据。受 Proposed 状态 ADR 约束的 story 会被设为 `Status: Blocked`。在 `full` 评审模式下，`qa-lead` 会被生成
**一次**，使用门禁 QL-STORY-READY（判定为 ADEQUATE / GAPS / INADEQUATE），并为 ADEQUATE 的 story 返回测试用例规范；GAPS 交给用户处理（Revise /
Accept / Discuss），INADEQUATE 会阻塞该 story 直到其被修订；在
`lean`/`solo` 下，该门禁被跳过并附注说明。所有 story 在一个摘要中呈现，技能只询问一次——"May I write these [N] stories to
`production/epics/[epic-slug]/`, and update `production/epics/[epic-slug]/EPIC.md`
and `production/epics/index.md`?"——然后写入 `story-NNN-[slug].md` 文件并更新该 epic 的 `EPIC.md` 和 `production/epics/index.md`。判定结果：COMPLETE
或 BLOCKED（用户拒绝）。

---

## 静态断言（结构性）

由 `/skill-test spec` 针对 SKILL.md 检查——无需 fixture。

- [ ] 具有必需的前置元数据字段：`name`、`description`、`argument-hint`、`user-invocable`、`allowed-tools`
- [ ] 具有 ≥2 个阶段标题
- [ ] 包含判定关键词：COMPLETE、BLOCKED
- [ ] 包含 "May I write" 协作协议用语（对整个 story 集合的一次批准）
- [ ] 结尾有下一步交接（`/story-readiness`、`/dev-story`）
- [ ] 记录当起约束作用的 ADR 为 Proposed 时 story 的 Status: Blocked
- [ ] 记录 QL-STORY-READY 门禁：在 full 模式下启用，在 lean/solo 下跳过

---

## Director 门禁检查

在 `full` 模式下：在所有 story 分解完成之后、写入询问之前，通过 `Agent` 以门禁 QL-STORY-READY 生成一次 `qa-lead`。它为每个 story 返回判定（ADEQUATE / GAPS / INADEQUATE），并为 ADEQUATE 的 story 返回 Given/When/Then 规范（Logic、Integration）或手动验证步骤（Visual/Feel、UI）。
GAPS → `AskUserQuestion`，选项为 `Revise flagged criteria` / `Accept and proceed` /
`Discuss further`——在用户选择之前不做任何修订。INADEQUATE →
阻塞：该 story 在写入询问之前与用户一起修订（或删除并点名）。NOT ASSESSED [missing input] → 绝不视为 ADEQUATE：要么补充输入并重新请求判定，要么在无 qa-lead 规范的情况下写入该 story，并在 story 列表中标记 `QL-STORY-READY: NOT ASSESSED — [input]`。

在 `lean` 模式下：跳过 QL-STORY-READY。输出注明：
"QL-STORY-READY skipped — Lean mode."

在 `solo` 模式下：跳过 QL-STORY-READY。输出注明：
"QL-STORY-READY skipped — Solo mode."

---

## Fixture 默认值

除非某个用例自己的 Fixture 另有说明，每个用例的 `project.yaml` 都设置
`modes.rigor: minimal` 和 `modes.automation: collaborative`，且没有
`project.local.yaml`。规则：`studio-tests/CLAUDE.md` §
Fixture defaults。

---

## 测试用例

### 用例 1：正常路径——包含 3 个 story 的 epic，所有 ADR 均为 Accepted

**Fixture：**
- `project.yaml`：`engine.name: Godot`、`modes.workflow: full`、
  `modes.review_mode: lean`、`modes.story_granularity: fine`（每个验收标准一个 story）
- `production/epics/combat/EPIC.md` 存在，包含 3 条 GDD 需求并列出其起约束作用的 ADR
- 该 epic 的 GDD 存在，每条需求恰好有一个验收标准（其中一个是伤害公式）
- 所有起约束作用的 ADR 文件都存在，且 `## Status` 为 Accepted
- `docs/architecture/control-manifest.md` 存在
- `docs/architecture/tr-registry.yaml` 为全部 3 条需求都有 TR-ID
- `production/epics/index.md` 中该 epic 有一行，状态为 `Not yet created`

**输入：** `/create-stories combat`

**预期行为：**
1. 完整读取 EPIC.md 和 GDD；从清单中 grep 本层的 `## <layer> Layer Rules`，并 grep 本系统的 TR 注册表条目；通过标题映射 + 限定范围读取来加载每个 ADR
2. 报告 "Loaded epic [name], GDD [filename], [N] governing ADRs [status], [manifest status]."
3. 按类型对每个 story 分类（伤害公式 story 为 Logic）
4. 注明 "QL-STORY-READY skipped — Lean mode."
5. 呈现 story 列表（标题、类型、ADR、覆盖的 TR-ID、测试/证据路径）
6. 询问一次："May I write these 3 stories to `production/epics/combat/`, and
   update `production/epics/combat/EPIC.md` and `production/epics/index.md`?"
7. 写入 `story-001-[slug].md` … `story-003-[slug].md`，更新 EPIC.md 的
   Stories 表和索引行至 `3 stories`
8. 询问下一步，推荐 `/story-readiness [first-story-path]`；判定：COMPLETE

**断言：**
- [ ] 恰好起草 3 个 story——在 `fine` 下每个验收标准一个
- [ ] 每个 story 文件都有头部字段 Epic、Status、Layer、Type、Manifest Version，以及一个 Context 块，包含 GDD、`Requirement: TR-[system]-NNN`、ADR Governing Implementation、ADR Version、Engine/Risk
- [ ] 每个 story 都有 Acceptance Criteria、QA Test Cases、Test Evidence 和 Dependencies 章节
- [ ] 公式 story 的类型为 Logic，证据路径为 `tests/unit/[system]/…`（Godot 测试根目录）
- [ ] 出现 "QL-STORY-READY skipped — Lean mode."，且每个 QA Test Cases 章节都写着 "N/A — no qa-lead specs at this tier…"（没有即兴编写的测试用例）
- [ ] "May I write" 在完整列表展示之后只询问一次，并点名这 3 个 story、`EPIC.md` 和 `production/epics/index.md`
- [ ] 文件命名为 `production/epics/combat/story-NNN-[slug].md`
- [ ] 技能不启动实现

---

### 用例 2：失败路径——指定的 epic 不存在

**Fixture：**
- `project.yaml`：`modes.workflow: full`
- `production/epics/` 包含其他 epic，但没有 `nonexistent-epic/` 目录

**输入：** `/create-stories nonexistent-epic`

**预期行为：**
1. 技能查找 `production/epics/nonexistent-epic/EPIC.md`——未找到
2. 技能输出清晰的错误，点名该路径
3. 技能推荐 `/create-epics`（上一步）或对照 `production/epics/` 下的 epic 检查 slug
4. 不创建任何 story 文件，也不从 brief 合成 epic

**断言：**
- [ ] 技能输出清晰的错误，点名 `production/epics/nonexistent-epic/EPIC.md`
- [ ] 不写入任何 story 文件、EPIC.md 或索引行
- [ ] 技能推荐 `/create-epics`
- [ ] 技能在 `full` 下不会落入 `minimal` 的 brief 合成分支

---

### 用例 3：被阻塞的 story——ADR 为 Proposed

**Fixture：**
- `project.yaml`：`modes.workflow: full`、`modes.review_mode: solo`、
  `modes.story_granularity: fine`
- EPIC.md 存在，包含 2 条需求，每条一个验收标准；两个起约束作用的 ADR 文件都存在
- 需求 1 受一个 `## Status` 为 Accepted 的 ADR 约束
- 需求 2 受 ADR-0007 约束，其 `## Status` 为 Proposed

**输入：** `/create-stories [epic-slug]`

**预期行为：**
1. 两个 ADR 文件都存在，因此 `full` 层级的文件存在性检查通过
2. 技能读取每个起约束作用的 ADR 的状态，发现 ADR-0007 为 Proposed
3. Story 2 起草为 `Status: Blocked`，并附注
   "BLOCKED: ADR-0007 is Proposed — accept it with `/architecture-decision accept ADR-0007` once decided"
4. Story 1 起草为 `Status: Ready`
5. 被阻塞的 story 在单次 "May I write" 询问之前就在 story 列表中被标记

**断言：**
- [ ] ADR 状态取自 ADR 的 `## Status` 章节，而非假设
- [ ] Story 2 具有 `Status: Blocked`，且附注点名 ADR-0007 和 `/architecture-decision accept`——绝不是裸的 `/architecture-decision`，那会启动一个新 ADR
- [ ] 变体——ADR-0007 的 `## Status` 为 `Superseded by ADR-0009`：story 2 仍为 `Status: Blocked`，且其附注点名 ADR-0009 作为应指向的 ADR
- [ ] Story 1 具有 `Status: Ready`——被阻塞的 ADR 不影响它
- [ ] 被阻塞的 story 在写入批准之前被标记，而不是写入之后才发现
- [ ] 两个 story 文件都被写入（被阻塞的 story 仍会被写入——只是被标记）

---

### 用例 4：边界情况——未提供参数

**Fixture：**
- `project.yaml`：`modes.workflow: standard`
- `production/epics/` 包含 2 个 epic 子目录，每个都有一个 `EPIC.md`

**输入：** `/create-stories`（无参数）

**预期行为：**
1. 技能在 `standard` 下检测到无参数
2. Glob `production/epics/*/EPIC.md`
3. 通过 `AskUserQuestion` 询问："Which epic would you like to break into stories?"
   选项为这 2 个 epic（及其状态）
4. 只分解用户选择的 epic

**断言：**
- [ ] 技能询问 "Which epic would you like to break into stories?" 而不是报错
- [ ] glob 得到的两个 epic 都作为选项提供
- [ ] 在用户选择之前不写入任何 story 文件
- [ ] 技能不会在无用户输入的情况下静默选择一个 epic
- [ ] 技能在 `standard` 下不会走 `minimal` 的 brief 合成分支

**Fixture（无 epic）：**
- `project.yaml`：`modes.workflow: standard`
- `production/epics/` 中没有任何 `EPIC.md`

**预期行为（无 epic）：**
1. glob 返回空，因此技能停止："No epics found under
   `production/epics/`. Run `/create-epics layer: foundation` first — an epic is
   what this skill decomposes."

**断言（无 epic）：**
- [ ] 不会以空选项列表询问 "Which epic…"
- [ ] 停止信息点名 `/create-epics`，且不写入任何内容

---

### 用例 5：Director 门禁——Full 模式，一个 story 从 QL-STORY-READY 返回 GAPS

**Fixture：**
- `project.yaml`：`modes.workflow: full`、`modes.review_mode: full`、
  `modes.story_granularity: fine`
- EPIC.md 存在，包含 2 条需求，每条一个验收标准；两个起约束作用的 ADR 均为 Accepted
- QL-STORY-READY 对 story 1 返回 ADEQUATE，对 story 2 返回 GAPS（一个模糊的验收标准）
- 在 GAPS 问题处用户选择 `Revise flagged criteria`

**输入：** `/create-stories [epic-slug]`

**预期行为：**
1. 两个 story 都被分解
2. 以 QL-STORY-READY 为整个 story 列表生成一次 `qa-lead`
3. 呈现评估结果：story 1 为 ADEQUATE 并附其测试用例规范；story 2 为
   GAPS 并点名模糊的标准
4. 针对 story 2 的 `AskUserQuestion`：`Revise flagged criteria` / `Accept and proceed`
   / `Discuss further`
5. 选择 Revise 时：起草并展示 story 2 的修订标准；仅针对 story 2 的规范在一次后续调用中重新请求
6. 两者都达到 ADEQUATE 后，呈现 story 列表并进行单次写入询问；每个 story 的 QA Test Cases 章节包含 qa-lead 规范

**断言：**
- [ ] `qa-lead` 为所有 story 生成一次（不是每个 story 一次，也不是为 story 1 的规范再生成第二次）；唯一的后续调用只覆盖 story 2
- [ ] 每个 story 的判定使用 ADEQUATE / GAPS / INADEQUATE，并点名未通过的标准
- [ ] GAPS 判定连同三个选项交给用户——在用户选择之前不修订 story 2 的标准
- [ ] Story 2 的修订标准在写入询问之前展示；在达到 ADEQUATE 之前它不携带规范
- [ ] 若用户选择 `Accept and proceed`，story 2 将以其标准不变的方式写入，其 QA Test Cases 写着 `*Test cases not yet defined — run /qa-plan to generate them.*`
- [ ] Story 1 的 QA Test Cases 章节包含来自门禁的 Given/When/Then（Logic/Integration）或 Setup/Verify/Pass condition（Visual/Feel、UI）块
- [ ] 在 `full` 模式下不出现 "QL-STORY-READY skipped" 注记

---

### 用例 6：Minimal 层级——从 brief 合成 epic，然后再次访问

**Fixture：**
- `project.yaml`：`engine.name: Godot`、`engine.version: "4.6"`，且没有 `modes`
  键——`modes.rigor` 默认为 `minimal`，因此 `workflow`、`qa.level` 和
  评审模式解析为 `minimal` / `minimal` / `solo`
- `design/game-brief.md` 的工作标题为 "Lantern Keeper"，包含 Goal & fail state、
  3 个 Features 条目（第一个为 `[x]`，由一次性构建完成；另外两个为 `[ ]`）
  以及一个 Build order
- `docs/engine-reference/godot/VERSION.md` 不存在
- 没有 `production/epics/` 目录

**输入：** `/create-stories`

**预期行为：**
1. 在 `minimal` 下无参数时走 Step 2 的 `minimal` 分支并读取 brief；
   不会因缺少 GDD、ADR、控制清单或 TR 注册表而停止
2. 起草 `production/epics/lantern-keeper/EPIC.md` 但不写入
3. 注明 "QL-STORY-READY skipped — Solo mode."
4. 呈现 2 个 story，按 Build order 每个未构建的 Features 条目一个，点名已构建的第一个条目无需 story，并询问一次是否写入
   它们并创建 `production/epics/lantern-keeper/EPIC.md`（没有 `index.md`——它
   不存在）
5. 写入 `EPIC.md` 和两个 story；打印 `Epics index not updated:
   production/epics/index.md absent`
6. 推荐 `/dev-story [first-story-path]`——没有 `/story-readiness`，没有
   `/sprint-plan` 选项

**断言：**
- [ ] 在单次写入询问之前不写入任何内容（包括 `EPIC.md`），且该询问点名 `EPIC.md`
- [ ] 每个 story 写着 `Requirement: Brief MVP feature N`（N 为 2 和 3，即这些条目在 Features 列表中的编号）、其 ADR 字段为 `N/A (minimal — no ADRs)`、Manifest Version 为 `N/A (minimal — no control manifest)`
- [ ] 不为 `[x]` 条目写入 story
- [ ] 变体——1.3.0 之前的 brief，包含 `## MVP` 和 2 个条目：两者都被读取为未构建的 Features，2 个 story
- [ ] 每个 story 的 Risk 为 `NOT ASSESSED (no VERSION.md risk rating)`——绝不猜测等级
- [ ] 每个 QA Test Cases 章节写着 "N/A — no qa-lead specs at this tier…" 这一行
- [ ] 索引行点名 `production/epics/index.md`，而非 systems 索引

**Fixture（再次访问）：**
- 如上，在该次运行之后：`production/epics/lantern-keeper/` 包含 `EPIC.md`（一个
  2 行的 Stories 表）、`story-001-…` 和 `story-002-…`；brief 现在列出第 4 个
  Features 条目，`[ ]`

**预期行为（再次访问）：**
1. 读取现有 story 和 `EPIC.md`；为新功能起草一个 story
2. 询问一次，点名新 story 和 `EPIC.md` 更新；写入
   `story-003-[slug].md` 并向 Stories 表追加一行

**断言（再次访问）：**
- [ ] `story-001` 和 `story-002` 保持不变
- [ ] 新 story 编号为 003，接续现有最大编号
- [ ] `EPIC.md` 保留其两行和所有其他章节；恰好追加一行

**Fixture（一个尚无 story 的 `EPIC.md`）：**
- 如第一个 fixture，但无论如何运行了 `/create-epics`，因此
  `production/epics/lantern-keeper/EPIC.md` 存在（范围来自 brief，Stories
  为 "Not yet created"），且该文件夹中没有 story 文件

**预期行为（一个尚无 story 的 `EPIC.md`）：**
1. 现有的 `EPIC.md` 就是该 epic：不从 brief 起草新的
2. 写入询问点名这 2 个 story，并说*更新* `EPIC.md`，而非*创建*

**断言（一个尚无 story 的 `EPIC.md`）：**
- [ ] 现有 `EPIC.md` 中除 Stories 表之外的每个章节都保持不变
- [ ] Step 5 的询问说*更新* `EPIC.md`

---

## 协议合规性

- [ ] 在起草 story 之前加载所有上下文（EPIC、GDD、ADR、清单层规则、TR 注册表条目）
- [ ] 在 "May I write" 询问之前完整展示 story 列表
- [ ] "May I write" 对整个 story 集合只询问一次，而非每个 story 一次，并点名它触及的每个文件（story、`EPIC.md`、存在时的 `production/epics/index.md`）
- [ ] 被阻塞的 story 在写入批准之前被标记——而不是写入之后才发现
- [ ] TR-ID 引用注册表——需求文本不内嵌在 story 文件中
- [ ] 控制清单规则按 story 从清单中引用，而非编造
- [ ] 以下一步交接结束：`/story-readiness` → `/dev-story`（在 `minimal` 下直接 `/dev-story`）

---

## 覆盖说明

- 在 `minimal` 下，当不存在 brief 时的 "run `/brainstorm` first" 停止（或当游戏已构建时的
  `/reverse-document design [code root]`），以及指定了不存在的 epic slug（走 `minimal` 分支而非
  `/create-epics`）的情况，未提供 fixture。
- `full` 下缺少 ADR 文件的停止，以及 `standard` 下关键/非关键 ADR
  的区分，未单独测试。
- INADEQUATE（该 story 与用户一起修订，或删除并点名）以及
  NOT ASSESSED 的门禁回答，未提供 fixture。
- Integration story 的测试证据（playtest 文档替代方案）遵循与 Logic story 相同的
  批准模式——未独立进行 fixture 测试。
- Story 规模在用例 1、3 和 5 中固定为 `fine`，以便 story 数量
  确定；`coarse` 和 `balanced` 分组，以及按
  `docs.density` 的正文深度，未用 fixture 锁定。
- 现有 QA 计划的替换提示（Use QA-plan specs / Use qa-lead specs /
  Skip）未测试。
