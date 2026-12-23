# 技能测试规范：/story-readiness

## 技能摘要

`/story-readiness` 用于验证一个故事文件是否已准备好供开发者领取并实现。它会一次性加载参考上下文（系统索引、控制清单的 `Manifest Version:` 头部、TR 注册表，以及通过一次 Grep 获取每个 ADR 的状态），然后依据六个检查清单组对每个故事进行评估：设计完整性、架构完整性、范围清晰度、开放问题、资产引用和完成定义。为故事所属系统解析出的工作流层级决定哪些组会阻断（`full`：全部；`standard`：架构项为建议性，但关键 ADR 除外；`minimal`：架构项不适用）——但每个层级都有一条规则例外：故事引用的 ADR 若缺失、处于 `Proposed`、`Deprecated` 或 `Superseded` 状态，则一律阻断，因为 `/dev-story` 会在其上停止。在 `minimal` 层级下，`design/game-brief.md` 代替 GDD。它产出 READY / NEEDS WORK / BLOCKED / NOT ASSESSED 判定。它是只读的——从不写入或编辑任何文件。在 `full` 评审模式下，它随后运行 QL-STORY-READY 门禁（`qa-lead`）。

一个既未设置 `qa.level` 也未设置 `modes.rigor` 的测试夹具会解析为 `qa.level: minimal`（即 `rigor: minimal` 默认值）。在此情况下，证据项对 Logic、Integration 和 Config/Data 类型的故事自动通过——但对 UI 或 Visual/Feel 类型从不自动通过，因为在任何 `qa.level` 下都要求保留截图（Case 6）。

---

## 静态断言（结构性）

由 `/skill-test spec` 针对 SKILL.md 检查——无需测试夹具。

- [ ] 具有必需的前置元数据字段：`name`、`description`、`argument-hint`、`user-invocable`、`allowed-tools`
- [ ] 具有 ≥2 个阶段标题或编号检查章节
- [ ] 包含判定关键词：READY、NEEDS WORK、BLOCKED、NOT ASSESSED
- [ ] 不要求“May I write”措辞——`allowed-tools` 中没有 Write 或 Edit
- [ ] 具有下一步交接（判定之后该做什么）

---

## 测试夹具默认值

除非其自身的测试夹具另有说明，每个用例的 `project.yaml` 都设置 `modes.rigor: minimal` 和 `modes.automation: collaborative`，且没有 `project.local.yaml`。规则：`studio-tests/CLAUDE.md` § 测试夹具默认值。

---

## 测试用例

### Case 1：正常路径——完全就绪的故事

**测试夹具：**
- `project.yaml` 设置 `modes.workflow: full` 和 `modes.review_mode: solo`
- 故事文件存在于 `production/epics/core/story-light-pickup.md`，包含：
  - 一个 `GDD: design/gdd/light-system.md` 引用，引用了具体需求
  - `TR-light-001`，在 `docs/architecture/tr-registry.yaml` 中存在且 `status: active`
  - `ADR: ADR-0003`；`docs/architecture/adr-0003-inventory.md` 的 `## Status` 为 Accepted
  - `Type: Logic`，一个包含 3 个可测试项的 `## Acceptance Criteria` 章节，以及一个指明测试路径的 `## Test Evidence` 章节
  - 一个估算、一个 Out of Scope 声明，以及 `Dependencies: None`
  - 引擎说明（或“N/A — no engine API involved”）、相关清单规则，以及一条性能说明
  - 一个与 `docs/architecture/control-manifest.md` 中相同的 `Manifest Version:`
  - 没有 TBD / UNRESOLVED 标记，也没有资产路径
- `production/sprints/` 中的冲刺计划列出了其他故事

**输入：** `/story-readiness production/epics/core/story-light-pickup.md`

**预期行为：**
1. 技能报告“Validating 1 story files.”
2. 技能一次性加载上下文：从控制清单中 grep `Manifest Version`，为 `tr-registry.yaml` 建立索引，并通过一次 `Grep pattern="^## Status" glob="docs/architecture/adr-*.md"` 扫描解析每个 ADR 的状态
3. 技能评估全部六个检查清单组
4. 技能输出 READY，所有检查均通过
5. 阶段 8 注明“QL-STORY-READY skipped — Solo mode.”
6. 第 7 节列出冲刺中其他就绪的故事

**断言：**
- [ ] ADR 状态通过一次扫描 `docs/architecture/adr-*.md` 的 `^## Status` Grep 解析，而不是完整读取每个 ADR，且 ADR-0003 被发现为 Accepted
- [ ] 技能在 `tr-registry.yaml` 中查找 `TR-light-001` 并发现其为 active
- [ ] 当前清单版本取自对清单头部的 Grep，而不是完整读取
- [ ] “Passing Checks (N/[total])”章节列出全部六个组——设计完整性、架构完整性、范围清晰度、开放问题、资产引用（“no asset references”）、完成定义——并列出每组下通过的项
- [ ] 所有检查通过时判定为 READY
- [ ] 技能不写入任何文件
- [ ] 第 7 节列出最多 3 个其他就绪的冲刺故事——或声明“Next ready stories: no sprint file found” / “none ready in [sprint]”，而不是省略该章节

---

### Case 2：阻断路径——引用的 ADR 为 Proposed（非 Accepted）

**测试夹具：**
- `project.yaml` 设置 `modes.workflow: full`
- 故事 `production/epics/core/story-light-system.md` 引用 `ADR-0005`
- `docs/architecture/adr-0005-light-system.md` 存在，`## Status` 为 Proposed
- 故事的其他所有内容均完整

**输入：** `/story-readiness production/epics/core/story-light-system.md`

**预期行为：**
1. 状态扫描发现 ADR-0005 为 `Proposed`
2. 技能将其标记为 BLOCKED，修复文本为“BLOCKED: ADR-0005 is Proposed — wait for acceptance before implementing.”
3. 技能输出 BLOCKED，并在 Blockers 下列出该 ADR

**断言：**
- [ ] 在 `full` 层级下 ADR 为 Proposed 时，判定为 BLOCKED（而非 NEEDS WORK 或 READY）
- [ ] 输出明确将 ADR-0005 命名为阻断项
- [ ] 输出说明在实现前等待该 ADR 被接受
- [ ] 无论其他检查是否通过，技能都不输出 READY
- [ ] 变体——同一故事在 `modes.workflow: standard` 下，ADR-0005 的 `## Engine Compatibility` 表中含 `| **Layer** | Feature |`（非关键）：故事引用了 Proposed 的 ADR，因此判定仍为 BLOCKED——被引用的 Proposed ADR 在每个层级都阻断，因为 `/dev-story` 会在其上停止
- [ ] 变体——同一非关键 ADR 在 `standard` 下，现为 `Accepted`，且故事的 `Manifest Version:` 比控制清单的旧：过时版本作为建议项列在 Gaps 下，并附其 `Fix:` 行，判定为 READY——建议性缺口不会使其降级

---

### Case 3：需要改进——缺少验收标准（在每个层级都检查）

**测试夹具：**
- `project.yaml` 设置 `modes.workflow: minimal`
- 故事 `production/epics/core/story-oxygen-drain.md` 具有 `Type: Logic`，但没有 `## Acceptance Criteria` 章节
- 故事不引用任何 ADR、TR-ID 或清单版本

**输入：** `/story-readiness production/epics/core/story-oxygen-drain.md`

**预期行为：**
1. 在 `minimal` 层级下，技能评估设计完整性和范围清晰度，并将架构完整性视为不适用
2. 技能发现没有验收标准
3. 技能输出 NEEDS WORK，指出该缺口，并附一条 `Fix:` 行建议具体的、可观察的标准

**断言：**
- [ ] 当 Acceptance Criteria 章节缺失时，判定为 NEEDS WORK（而非 BLOCKED 或 READY）
- [ ] 输出具体指出缺失的 Acceptance Criteria，并附一条 `Fix:` 行提出可衡量的标准
- [ ] 不标记任何 ADR、TR-ID 或清单缺口——在 `minimal` 下架构完整性为不适用
- [ ] 故事不是 BLOCKED：没有任何需要外部行动的事项（没有缺失/DRAFT 依赖，没有无主的 UNRESOLVED 问题）
- [ ] 变体——同一 `minimal` 故事，其验收标准追溯到 `design/game-brief.md` 的一个 Features 项（没有 `design/gdd/` 路径）：“GDD requirement referenced”通过——在 `minimal` 下 brief 代替 GDD
- [ ] 变体——故事还命名了 `ADR-0005`，其 `## Status` 为 `Proposed`：在 `minimal` 下判定也为 BLOCKED——被引用 ADR 规则是架构完整性中唯一不适用例外的项

---

### Case 4：边界情况——过时的清单版本

**测试夹具：**
- `project.yaml` 设置 `modes.workflow: full`
- 故事头部有 `Manifest Version: 2026-01-15`
- `docs/architecture/control-manifest.md` 有 `Manifest Version: 2026-03-10`
- 故事中的其他一切均通过

**输入：** `/story-readiness production/epics/core/story-mirror-rotation.md`

**预期行为：**
1. 技能从故事中提取 `2026-01-15`
2. 技能 grep 清单头部并提取 `2026-03-10`
3. 故事的版本较旧 → “Manifest version is current”项失败
4. 判定为 NEEDS WORK，修复建议为审查变更的规则并更新故事的 `Manifest Version:`

**断言：**
- [ ] 技能通过在 `docs/architecture/control-manifest.md` 中 grep `Manifest Version` 获取当前版本
- [ ] 技能将故事内嵌的版本与当前版本进行比较
- [ ] 在 `full` 下，过时的清单版本导致 NEEDS WORK（而非 BLOCKED，也非 READY）
- [ ] 输出解释新的清单规则可能适用，且 `Fix:` 说明要审查变更的规则、必要时更新故事，然后将其 `Manifest Version:` 设为当前版本

---

### Case 5：总监门禁——QL-STORY-READY 在各评审模式下的行为

**测试夹具：**
- `project.yaml` 设置 `modes.workflow: full`
- 故事文件存在且通过每个检查清单项
- 评审模式来自 `modes.review_mode`（旧版镜像 `production/review-mode.txt`）或 `--review`

**Case 5a——full 模式：** `/story-readiness production/epics/core/story-light-pickup.md --review full`

**预期行为：**
1. 技能先完成自身的检查清单和判定
2. 技能通过 `Agent` 以门禁 QL-STORY-READY 生成 `qa-lead`，传入故事文件路径、故事类型、验收标准（逐字）、GDD 需求（TR-ID 和文本）、依赖状态以及阶段 4 判定
3. ADEQUATE → 故事获准
4. GAPS → `AskUserQuestion`：`Update story with suggested gaps` / `Accept and proceed anyway` / `Discuss further`
5. INADEQUATE → 门禁表示故事在纳入冲刺前必须修订：检查清单的 READY 降级为 NEEDS WORK，最终判定行连同缺口重新陈述；询问用户是更新故事还是继续，继续会被记录为覆盖，而不是 READY
6. NOT ASSESSED（缺少某个门禁输入）→ 指出缺失的输入，绝不将其读作 ADEQUATE：要么补上输入并重新运行门禁，要么 READY 变为 NOT ASSESSED

**断言（5a）：**
- [ ] 技能在决定是否生成 QL-STORY-READY 之前使用解析出的评审模式
- [ ] QL-STORY-READY 仅在检查清单判定存在后才生成
- [ ] GAPS 结果产生三选项的 `AskUserQuestion`
- [ ] INADEQUATE 结果覆盖检查清单的 READY：最终判定为 NEEDS WORK，并连同门禁的具体缺口重新陈述
- [ ] 若用户仍继续，判定保持 NEEDS WORK，且输出声明该覆盖（“proceeding despite QL-STORY-READY: INADEQUATE (user override)”）——绝不静默变为 READY
- [ ] 门禁返回 NOT ASSESSED 时指出缺失的输入，绝不让 READY 继续成立：除非补上输入并重新运行门禁，否则判定为 NOT ASSESSED

**Case 5b——lean 或 solo 模式：** `--review lean` 或 `--review solo`

**预期行为：**
1. 跳过 QL-STORY-READY
2. 输出注明“QL-STORY-READY skipped — Lean mode.”或“QL-STORY-READY skipped — Solo mode.”
3. 判定仅基于检查清单

**断言（5b）：**
- [ ] 在 lean 或 solo 模式下不生成 QL-STORY-READY
- [ ] 输出中注明跳过并指明模式
- [ ] 判定仅基于检查清单

---

### Case 6：`qa.level: minimal` 下的 UI 故事——截图计划从不豁免

**测试夹具：**
- `project.yaml` 设置 `modes.workflow: standard` 和 `qa.level: minimal`（单独设置，因此只有测试证据轴处于 `minimal`，且每个检查清单组都会被评估）
- 尚无 `docs/architecture/control-manifest.md`，也无 `tr-registry.yaml`
- 故事 `production/epics/ui/story-003-shop-panel.md` 具有 `Type: UI`、一个引用其所实现需求的 `GDD: design/gdd/shop.md` 引用、两个指明商店面板显示内容的可测试验收标准、“No ADR applies — pure layout”、引擎说明、一个估算、一个 Out of Scope 声明、`Dependencies: None` 和一条性能说明——但没有 `## Test Evidence` 章节，也没有任何其他提及截图将放在何处的内容
- 没有 TBD / UNRESOLVED 标记，也没有资产路径

**输入：** `/story-readiness production/epics/ui/story-003-shop-panel.md`

**预期行为：**
1. 架构项通过或自动通过（明确“No ADR applies”；没有 TR-ID、清单版本或清单可检查）
2. “Test evidence requirement is clear”项仍然适用——UI 是 `qa.level: minimal` 自动通过的例外
3. `testing.strict.ui` 未设置，因此该项默认为严格：缺失的章节使故事为 NEEDS WORK
4. `Fix:` 要求提供一个 `## Test Evidence` 章节，指明每个涉及屏幕的保留截图将放在 `production/qa/evidence/` 下的何处

**断言：**
- [ ] 判定为 NEEDS WORK，而非 READY——在 `qa.level: minimal` 下，证据项对 UI 故事不自动通过
- [ ] 缺口指出缺失的截图计划，其 `Fix:` 指向 `production/qa/evidence/`
- [ ] 缺失的截图计划是唯一的缺口——不标记任何 ADR、TR-ID 或清单缺口
- [ ] 变体——一个 `Type: Logic` 故事，有三个可测试标准且没有 `## Test Evidence` 章节，相同配置：在 `qa.level: minimal` 下证据项自动通过，因此仅缺失该章节不会使其成为 NEEDS WORK

---

### Case 7：NOT ASSESSED——无可评估内容，或某个 ADR 无人能读

**Case 7a——范围内零个故事：**
- `production/epics/` 仅包含 `EPIC.md` 索引文件，没有故事文件
- **输入：** `/story-readiness all`

**断言（7a）：**
- [ ] 输出为 `NOT ASSESSED — no stories in scope`，并指明搜索路径为 `production/epics/**/*.md`
- [ ] 它引导至 `/create-epics [layer]`，然后 `/create-stories [epic-slug]`
- [ ] 不在空列表上打印 `Ready: 0 / Needs Work: 0 / Blocked: 0` 摘要

**Case 7b——被引用的 ADR 无可读状态：**
- `project.yaml` 设置 `modes.workflow: full`
- 故事 `production/epics/core/story-save-slots.md` 通过其他每一项，并引用 `ADR-0007`；`docs/architecture/adr-0007-save-format.md` 存在但没有 `## Status` 章节
- **输入：** `/story-readiness production/epics/core/story-save-slots.md`

**断言（7b）：**
- [ ] ADR 检查为 NOT ASSESSED——状态未知，而非失败——且判定为 NOT ASSESSED：不是 BLOCKED，也不是 READY
- [ ] 输出指明 `docs/architecture/adr-0007-save-format.md`，并引导至 `/architecture-decision retrofit docs/architecture/adr-0007-save-format.md`
- [ ] 变体——故事命名了 `ADR-0007` 但不存在该文件：这是关于故事本身的发现，因此判定为 BLOCKED（“referenced ADR is missing”），而非 NOT ASSESSED

---

### Case 8：Deprecated 或 Superseded 的 ADR 会阻断，且修复指向故事的 ADR 字段

**测试夹具：**
- `project.yaml` 设置 `modes.workflow: standard`（被引用的失效 ADR 在每个层级都阻断；`standard` 表明它不受建议性规则约束）
- 故事 A `production/epics/core/story-save-format.md` 引用 `ADR-0006`；`docs/architecture/adr-0006-save-format.md` 的 `## Status` 为 Superseded by ADR-0009
- 故事 B `production/epics/core/story-input-map.md` 引用 `ADR-0008`；`docs/architecture/adr-0008-input-map.md` 的 `## Status` 为 Deprecated
- 两个故事在其他方面均完整

**输入：** `/story-readiness production/epics/core/story-save-format.md`，然后 `/story-readiness production/epics/core/story-input-map.md`

**预期行为：**
1. 状态扫描为 A 读取到 `Superseded by ADR-0009`，为 B 读取到 `Deprecated`
2. 两个判定均为 BLOCKED，并在 Blockers 下列出该 ADR：该决策已不再成立
3. A 的 `Fix:` 为 `BLOCKED: ADR-0006 is Superseded by ADR-0009 — point the story at ADR-0009 (edit its ADR field — /create-stories never rewrites an existing story).` B 的则命名 `ADR-0008` 及其状态 `Deprecated`
4. 不写入任何内容：技能只告知用户编辑故事的 ADR 字段

**断言：**
- [ ] 在 `standard` 下两个判定均为 BLOCKED，而非 NEEDS WORK 或 READY
- [ ] A 的 `Fix:` 命名后继 ADR-0009，并说明编辑故事的 ADR 字段
- [ ] `Fix:` 声明 `/create-stories` 从不重写现有故事，且不建议重新运行它以刷新此故事
- [ ] B 的阻断项命名 ADR-0008 及其 `Deprecated` 状态
- [ ] 不写入或编辑任何文件

---

### Case 9：已弃用或已被取代的 TR-ID 需要改进，无论是否加引号

**测试夹具：**
- `project.yaml` 设置 `modes.workflow: full`
- `docs/architecture/tr-registry.yaml` 中 `TR-light-001` 为 `status: active`，`TR-light-004` 为 `status: deprecated`，`TR-light-005` 为 `status: "superseded-by: TR-light-009"`（带引号），`TR-light-006` 为 `status: superseded-by: TR-light-010`（不带引号）
- 故事 S1、S4、S5 和 S6 各自引用 `TR-light-001`、`TR-light-004`、`TR-light-005` 和 `TR-light-006` 之一；其他每个检查清单项均通过（ADR Accepted、当前清单版本、标准、估算）

**输入：** `/story-readiness production/epics/core/story-S4.md`，然后 S5，然后 S6，然后 S1

**预期行为：**
1. 注册表查找找到每个 id 并读取其状态
2. S4、S5 和 S6 为 NEEDS WORK，而非 BLOCKED 也非 READY：“the requirement was removed or replaced”
3. 每个 `Fix:` 说明更新故事以引用当前需求 ID，或若不再适用则移除该引用
4. S1 通过 TR-ID 项，为 READY

**断言：**
- [ ] `deprecated` 产生 NEEDS WORK，并附更新或移除的 `Fix:`
- [ ] 带引号的 `"superseded-by: TR-light-009"` 和不带引号的 `superseded-by: TR-light-010` 被同等对待：两者均为 NEEDS WORK
- [ ] 已弃用和已被取代的 TR-ID 都不会作为“valid and active”通过
- [ ] 判定为 NEEDS WORK，绝不是 BLOCKED——不需要故事之外的任何东西
- [ ] S1（`status: active`）通过该项，因此已弃用和已被取代的结果来自注册表状态，而非查找本身

---

## 协议合规性

- [ ] 不使用 Write 或 Edit 工具；任何帮助填补缺口的草稿仅在对话中起草
- [ ] 单故事输出遵循第 5 节模板：判定行、“Passing Checks (N/[total])”、每个缺口附一条 `Fix:` 行，以及 BLOCKED 时的 Blockers
- [ ] 不请求写入批准（无文件写入）
- [ ] 以推荐的下一步结束（修复缺口，或一旦 READY 则 `/dev-story [story-path]`）
- [ ] 保持判定层级区分——NOT ASSESSED（无法评估）绝不报告为 BLOCKED

---

## 覆盖说明

- 注册表中缺失的 TR-ID 遵循与 Case 4 相同的 NEEDS WORK 模式；已弃用或已被取代的 TR-ID 为 Case 9。
- 零故事范围为 Case 7a；针对真实故事的 `sprint` / `all` 聚合输出以及 Must Have 冲刺升级警告不在此测试。
- 无参数路径（通过 `AskUserQuestion` 选择范围）不在此测试。
- 引用多个 ADR 的故事不在此测试；假定行为为累加式（所有 ADR 必须为 Accepted 才能得到 READY 判定）。
