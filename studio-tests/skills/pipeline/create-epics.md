# 技能测试规范：/create-epics

## 技能摘要

`/create-epics` 读取范围内的 GDD、架构文档、已接受的 ADR 和 TR 注册表，并将每个系统转化为一个映射到某个架构模块的 epic。系统按层级顺序处理（Foundation → Core → Feature → Presentation），同一层级内按 `systems-index.md` 的顺序处理。每个 epic 都会先呈现（层级、GDD、架构模块、管辖 ADR、引擎风险、ADR 覆盖率、未追溯需求），并在写入任何内容之前询问用户 "Shall I create Epic: [name]?"。

Epic 写入 `production/epics/[epic-slug]/EPIC.md`，每个 epic 都在其各自的 "May I write `production/epics/[epic-slug]/EPIC.md` and add its row to `production/epics/index.md` (creating it if absent)?" 询问之后写入，该询问会指明随后要创建或更新的索引文件。已存在的 EPIC.md 绝不会被覆盖：用户可选择就地更新（保留其 Stories 表）或跳过。在 `full` 评审模式下，PR-EPIC 门禁（producer）在该层级的所有 epic 定义完成之后、写入任何文件之前运行；在 `lean` 和 `solo` 模式下则跳过并附注说明。评审模式来自 `resolve_config`（`review_mode`），每次运行可通过 `--review` 覆盖。判定结果：COMPLETE（已写入 N 个 epic）或 BLOCKED（用户拒绝了所有 epic、在门禁处停止，或未找到符合条件的系统）。

---

## 静态断言（结构性）

由 `/skill-test spec` 对照 SKILL.md 检查——无需 fixture。

- [ ] 具有必需的前置元数据字段：`name`、`description`、`argument-hint`、`user-invocable`、`allowed-tools`
- [ ] 具有 ≥2 个阶段标题
- [ ] 包含判定关键词：COMPLETE、BLOCKED
- [ ] 包含 "May I write" 协作协议用语（逐 epic 审批）
- [ ] 结尾有下一步交接（`/create-stories [epic-slug]`）
- [ ] 记录了 PR-EPIC 门禁行为：在 full 模式下运行；在 lean/solo 下跳过

---

## Director 门禁检查

在 `full` 模式下：PR-EPIC（`producer`，`.claude/docs/director-gates/pr-epic.md`）在当前层级的所有 epic 定义完成之后、写入任何 epic 文件之前运行一次。判定结果：REALISTIC → 继续执行写入询问；CONCERNS → `AskUserQuestion`，提供 `[A] Proceed as planned` / `[B] Revise epic boundaries` / `[C] Stop`；UNREALISTIC → 提议拆分或合并 epic、修订、再次呈现修订后的 epic，并在写入前重新运行门禁。CONCERNS 的 `[B]` 同样会在门禁重新运行前再次呈现修订后的 epic。NOT ASSESSED [missing input] → 绝不解读为 REALISTIC：要么补充输入并重新运行门禁，要么继续运行，并在输出和 Verdict 行中注明 `PR-EPIC: NOT ASSESSED — [input]`。

在 `lean` 模式下：跳过 PR-EPIC。输出注明："PR-EPIC skipped — Lean mode."

在 `solo` 模式下：跳过 PR-EPIC。输出注明："PR-EPIC skipped — Solo mode."

---

## Fixture 默认值

除非其自身的 Fixture 另有说明，每个用例的 `project.yaml` 都设置 `modes.rigor: minimal` 和 `modes.automation: collaborative`，且没有 `project.local.yaml`。规则：`studio-tests/CLAUDE.md` § Fixture defaults。

---

## 测试用例

### 用例 1：正常路径——两个已批准的 GDD 创建两个 epic

**Fixture：**
- `project.yaml`：`engine.name: Godot`、`modes.workflow: full`、`modes.review_mode: lean`
- `design/gdd/systems-index.md` 列出 2 个 Foundation 系统
- 两个系统在 `design/gdd/` 中都有已批准的 GDD，且各自带有 `## Summary`
- `docs/architecture/architecture.md` 为每个系统都有一个模块
- 已接受的 ADR 覆盖 `docs/architecture/tr-registry.yaml` 中两个系统的所有 TR-ID；第一个系统有两个管辖 ADR，其 Engine Compatibility 将 Knowledge Risk 评为 LOW 和 HIGH
- `docs/architecture/control-manifest.md` 存在
- 没有 `production/epics/` 目录

**输入：** `/create-epics layer: foundation`

**预期行为：**
1. Glob `design/gdd/*.md`（排除 systems-index 及其他非系统文档）以确定 N，然后 Grep `^## Summary` 以界定 Foundation 系统的范围
2. 读取 2 个范围内的 GDD、`architecture.md`、范围内 ADR 的 Decision / GDD Requirements Addressed / Engine Compatibility 部分、TR 注册表以及 manifest 头部；报告 "Loaded 2 GDDs, [M] ADRs, engine: …"
3. 对每个系统：呈现 epic 块并询问 "Shall I create Epic: [name]?"
4. 注明 "PR-EPIC skipped — Lean mode."
5. 对每个 epic：询问 "May I write `production/epics/[epic-slug]/EPIC.md` and add its row to `production/epics/index.md` (creating it if absent)?"，并在批准后写入两者
6. 创建或更新 `production/epics/index.md`
7. 判定：COMPLETE — 已写入 2 个 epic；下一步 `/create-stories [epic-slug]`

**断言：**
- [ ] 在任何写入询问之前，每个 epic 块都已展示，且已询问 "Shall I create Epic: [name]?"
- [ ] "May I write" 按每个 epic 分别询问（而非两个一起只问一次）
- [ ] 文件落在 `production/epics/[epic-slug]/EPIC.md`
- [ ] 每个 EPIC.md 包含 Layer、GDD path、Architecture Module、Governing ADRs 表、GDD Requirements 表、Definition of Done
- [ ] 第一个 epic 的 Engine Risk 为 HIGH——取其管辖 ADR 中的最高值，而非第一个值或平均值
- [ ] Definition of Done 要求 Logic 和 Integration 故事在 `tests/`（Godot 测试根目录）下提供通过的测试，并要求 Visual/Feel 和 UI 故事在 `production/qa/evidence/` 中保留截图——UI 需覆盖每个触及的界面，Visual/Feel 还需负责人签核
- [ ] 出现 "PR-EPIC skipped — Lean mode."；未启动 producer
- [ ] `production/epics/index.md` 在写入之后创建或更新，且仅在指明它的询问之后
- [ ] 判定为 COMPLETE，并指明 `/create-stories [epic-slug]`

---

### 用例 2：失败路径——未找到系统 GDD

**Fixture：**
- `project.yaml`：`modes.workflow: full`
- `design/gdd/` 仅包含 `game-concept.md` 和 `systems-index.md`（没有系统 GDD）

**输入：** `/create-epics all`

**预期行为：**
1. Glob `design/gdd/*.md` 并排除非系统文档——N = 0
2. 报告 "No system GDDs found in `design/gdd/` — run `/design-system` first" 并停止
3. 不呈现任何 epic，不运行门禁，不写入任何文件

**断言：**
- [ ] `game-concept.md` 和 `systems-index.md` 不计为系统 GDD
- [ ] 打印 "No system GDDs found … run `/design-system` first" 消息
- [ ] 不显示任何 "Shall I create Epic" 或 "May I write" 询问，也不写入任何 EPIC.md 或 index.md
- [ ] 判定为 BLOCKED（未找到符合条件的系统），而非 COMPLETE

---

### 用例 3：Director 门禁——Full 模式在写入前启动 PR-EPIC

**Fixture：**
- 2 个已批准的 GDD、架构、ADR、TR 注册表和 control manifest，同用例 1
- `project.yaml`：`modes.workflow: full`、`modes.review_mode: full`——固定工作流，因为未设置时会解析为 `minimal`，此时技能读取 brief 而非 GDD，门禁根本不会介入
- PR-EPIC 返回 REALISTIC

**输入：** `/create-epics layer: foundation`

**Full 模式预期行为：**
1. 两个 epic 均被呈现并通过 "Shall I create Epic: [name]?" 接受
2. 通过 `Agent` 以门禁 PR-EPIC 启动 `producer`，接收 epic 结构摘要、层级、里程碑时间线和团队容量
3. 在 REALISTIC 时：逐 epic 的 "May I write" 询问继续进行
4. 批准后写入 epic 文件

**断言（full 模式）：**
- [ ] PR-EPIC 在两个 epic 都定义完成后启动一次
- [ ] PR-EPIC 在任何 "May I write" 询问之前运行
- [ ] 在 PR-EPIC 解决之前不写入任何 EPIC.md

**Fixture（单次运行覆盖）：**
- 同一项目，`modes.workflow: full`、`modes.review_mode: full`
- 输入：`/create-epics layer: foundation --review lean`

**覆盖预期行为：**
1. `--review lean` 覆盖解析出的 `full`
2. 跳过 PR-EPIC——在输出中注明
3. "May I write" 询问直接继续

**断言（覆盖）：**
- [ ] 输出中出现 "PR-EPIC skipped — Lean mode."
- [ ] 未启动 producer agent，写入询问直接跟随 epic 定义

---

### 用例 4：边界情况——full 工作流下的未追溯需求

**Fixture：**
- `project.yaml`：`modes.workflow: full`、`modes.review_mode: solo`
- 一个已批准的 Foundation GDD，其系统在 `tr-registry.yaml` 中有 5 个 TR-ID；已接受的 ADR 覆盖其中 3 个（2 个未追溯）

**输入：** `/create-epics [system-name]`

**预期行为：**
1. Epic 块显示 "GDD Requirements Covered by ADRs: 3 / 5"，并在 "Untraced Requirements" 下列出 2 个未追溯的 TR-ID
2. 警告："⚠️ 2 requirements in [system] have no ADR. The epic can be created, but `/create-stories` will write their stories with no governing ADR (`ADR: N/A`) and `Status: Ready` — nothing downstream blocks them, so they would be implemented without architectural guidance. Run `/architecture-decision` first if they need a decision, or proceed and accept the gap."
3. 询问 "Shall I create Epic: [name]?"，提供 `[A] Yes, create it` / `[B] Skip this epic` / `[C] Pause — I need to write ADRs first`
4. 选择 [A] 时：注明 "PR-EPIC skipped — Solo mode."，询问 "May I write"，且 EPIC.md 的 GDD Requirements 表将 2 行标记为 `❌ No ADR`

**断言：**
- [ ] 在创建询问之前显示覆盖率计数和 2 个未追溯的 TR-ID
- [ ] 未追溯需求警告指明 `/architecture-decision`，并说明下游实际会发生什么：故事以 `Ready` 写入且没有管辖 ADR——它不声称这些故事会被 Blocked
- [ ] 提供选项 `[C] Pause — I need to write ADRs first`
- [ ] 写入的 EPIC.md 将未追溯行标记为 `❌ No ADR`（而非静默丢弃）

---

### 用例 5：Director 门禁——PR-EPIC 返回 CONCERNS

**Fixture：**
- 2 个已批准的 GDD、架构、ADR、TR 注册表和 control manifest，同用例 1
- `project.yaml`：`modes.workflow: full`、`modes.review_mode: full`
- PR-EPIC 返回 CONCERNS（某个 epic 的范围过大）

**输入：** `/create-epics layer: foundation`

**预期行为：**
1. 启动 PR-EPIC 并返回 CONCERNS 及具体反馈
2. 技能在任何写入询问之前呈现 producer 的评估
3. `AskUserQuestion`："Producer raised concerns about the epic structure. How do you want to proceed?"，提供 `[A] Proceed as planned — I accept the producer's concerns` / `[B] Revise epic boundaries — split or merge as recommended` / `[C] Stop — I want to reconsider the scope`
4. 选择 [B]：从步骤 4 起修订 epic 定义并重新运行 PR-EPIC
5. 选择 [C]：停止，判定：BLOCKED — 用户希望重新考虑 epic 范围

**断言：**
- [ ] 在任何 "May I write" 询问之前向用户显示 producer 的 CONCERNS
- [ ] 门禁未解决时技能不写入 epic
- [ ] 提供全部三个选项（[A] 继续 / [B] 修订 / [C] 停止）
- [ ] 选择 [B] 会再次呈现修订后的 epic，并在任何写入询问之前重新运行 PR-EPIC
- [ ] 选择 [C] 以判定：BLOCKED 结束且不写入任何文件

---

### 用例 6：边界情况——某个系统已存在 EPIC.md

**Fixture：**
- 同用例 1（`modes.workflow: full`、`modes.review_mode: lean`）
- `production/epics/[first-slug]/EPIC.md` 已存在，其头部有 `**Stories**: 3 stories`，并有一个 3 行的 `## Stories` 表；`production/epics/index.md` 中已有其行，标注 `3 stories`
- 第二个系统没有 EPIC.md

**输入：** `/create-epics layer: foundation`

**预期行为：**
1. 两个 epic 均被呈现并通过 "Shall I create Epic: [name]?" 接受
2. 对第一个系统，技能不覆盖：询问 "An EPIC.md already exists for [name]. Update it in place, or skip it?"，提供 `[A] Update in place — keep its Stories table` / `[B] Skip this epic`；用户选择 [A]
3. 更新会重写除 `Stories` 之外的头部字段、Overview、Governing ADRs、GDD Requirements 和 Definition of Done，并保持 `**Stories**` 行和 `## Stories` 表原样不变
4. 对第二个系统，随后进行正常的 "May I write `…/EPIC.md` and add its row to `production/epics/index.md`…?" 询问
5. `production/epics/index.md` 为第一个 epic 保留一行，仍为 `3 stories`，并为第二个 epic 新增一行

**断言：**
- [ ] 在任何写入之前检测到已存在的文件，并提供更新 / 跳过——不覆盖它
- [ ] 更新后，`**Stories**` 头部行和全部 3 行 `## Stories` 保持不变
- [ ] 索引中第一个 epic 没有重复行，且不会将其重置为 `Not yet created`
- [ ] 第二个系统的 EPIC.md 仅在其自身的 "May I write" 询问之后写入

---

### 用例 7：Standard 层级——没有 `## Summary` 的 GDD，一个未追溯的非关键需求

**Fixture：**
- `project.yaml`：`modes.workflow: standard`、`modes.review_mode: solo`
- `design/gdd/systems-index.md` 列出一个 Foundation 和一个 Core 系统；两个 GDD 都早于 `## Summary`（Summary 扫描均未匹配到它们）
- `docs/architecture/architecture.md` 为每个系统都有一个模块，且 `docs/architecture/tr-registry.yaml` 保存两个系统的 TR-ID
- Foundation 系统的 TR-ID 由一个已接受的 Foundation 层 ADR 覆盖；Core 系统的一个 TR-ID 没有 ADR
- `docs/architecture/control-manifest.md` 不存在

**输入：** `/create-epics all`

**预期行为：**
1. Glob `design/gdd/*.md` 得 N = 2；`^## Summary` 扫描返回 0 个匹配
2. 注明一次："No `## Summary` sections found across 2 GDDs — scoping from `systems-index.md` instead of Summary."，并完整读取两个范围内的 GDD
3. 在没有 control manifest 的情况下继续（存在则读取，在 `standard` 下非必需）
4. Core epic 将其未追溯的 TR-ID 作为仅信息性内容列在 "Untraced Requirements" 下——不发出 ⚠️ 未追溯需求警告，不阻塞任何内容
5. 注明 "PR-EPIC skipped — Solo mode."；每个 epic 在其自身询问之后写入

**断言：**
- [ ] 零匹配的 Summary 扫描如实报告，且两个系统仍在范围内——不解读为 "范围内无内容"
- [ ] 缺失 control manifest 在 `standard` 下不会中止运行
- [ ] 列出未追溯的非关键需求，但不发出 ⚠️ 警告
- [ ] 两个 epic 均被写入，各自在其自身的 "May I write" 询问之后

---

## 协议合规性

- [ ] 在任何 "May I write" 询问之前向用户展示 epic 定义
- [ ] "May I write" 按每个 epic 分别询问，而非整个批次只问一次
- [ ] 已存在的 EPIC.md 按用户选择就地更新或跳过——绝不覆盖
- [ ] PR-EPIC 门禁（若启用）在写入询问之前运行——而非之后
- [ ] 跳过的门禁在输出中按名称和模式注明
- [ ] EPIC.md 内容仅来源于 GDD、ADR 和架构文档——不凭空编造
- [ ] 从不创建故事；每个已创建的 epic 以下一步交接 `/create-stories [epic-slug]` 结束

---

## 覆盖说明

- Feature 和 Presentation 层级遵循与 Foundation 和 Core 相同的逐 epic 模式——层级特定顺序未单独测试。
- `minimal` 层级（可选；从 `design/game-brief.md` 分解，没有它则停止）未提供 fixture。
- `## Summary` 部分采用行（0 < M < N）未单独测试；零匹配行见用例 7。
- PR-EPIC 的 UNREALISTIC 处理（修订、再次呈现修订后的 epic、重新运行门禁）、NOT ASSESSED 门禁答复，以及无参数时的 "Which layer or system…" 询问均未单独测试。
