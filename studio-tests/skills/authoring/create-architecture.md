# 技能测试规范：/create-architecture

## 技能摘要

`/create-architecture` 生成主架构文档 `docs/architecture/architecture.md`。阶段 0 加载上下文，并在缺少前置条件时提前停止：引擎参考文档（无引擎 → `/setup-engine`）、`design/gdd/systems-index.md`（在 `standard`/`full` 下缺失 → `/map-systems`），以及 `design/gdd/game-concept.md`（缺失 → `/brainstorm`；在 `minimal` 下由单页的 `design/game-brief.md` 代替）。它从每个 GDD 中承载需求的章节提取技术需求基线（`TR-[system]-[NNN]`），从各 ADR 的头部信息中清点现有 ADR，并在撰写前展示引擎知识缺口清单，附带一次 `AskUserQuestion`。

阶段 1–4（分层图、模块归属、数据流、API 边界）各自先展示再获得批准。阶段 5 审计现有 ADR，并将每条基线需求映射到 ADR 覆盖情况；未被覆盖的需求成为必需的新 ADR。阶段 7 以 `[A]/[B]/[C]` 选项询问“所有章节已批准。我可以写入主架构文档吗？”。阶段 7b 收集 TD-ARCHITECTURE 和 LP-FEASIBILITY 评审，并排展示，并在将签核记录到文档状态章节之前询问。阶段 8 更新 `production/session-state/active.md` 并打印固定的交接模板。

已存在的 `docs/architecture/architecture.md` 绝不会未经询问就被替换：阶段 0e 提供就地更新所选章节（提升文档版本）、重写文档或停止。聚焦领域参数（`layers`、`data-flow`、`api-boundaries`、`adr-audit`）即为选定一个章节的该更新流程；若尚无文档，则改为提供完整走查。

---

## 静态断言（结构性）

由 `/skill-test spec` 对照 SKILL.md 检查——无需夹具。

- [ ] 具有必需的前置元数据字段：`name`、`description`、`argument-hint`、`user-invocable`、`allowed-tools`
- [ ] 具有 ≥2 个阶段标题
- [ ] 包含各门禁自身措辞中的签核结论关键词：`APPROVE`、`CONCERNS`、`FEASIBLE`，以及 `REVISED after …` 记录
- [ ] 包含写入前询问的措辞：通过 `AskUserQuestion` 请求写入批准（“May I write the master architecture document?”、“May I update the Document Status section…”）
- [ ] 结尾有下一步交接（`/architecture-decision`、`/architecture-review`、`/create-control-manifest`）
- [ ] 为 `docs/architecture/architecture.md` 记录了一致的写入模型——文件首次创建的时间以及每个已批准章节写入的时间
- [ ] 记录了门禁行为：完整模式下运行 TD-ARCHITECTURE + LP-FEASIBILITY；在 lean/solo 下各自跳过并附具名说明
- [ ] 记录了缺少引擎、系统索引和游戏概念时的停止分支
- [ ] 记录了改造流程：检测到已存在的 `docs/architecture/architecture.md`，并在任何重写之前提供更新所选章节的选项

---

## 总监门禁检查

评审模式来自解析后的 `review_mode`（`project.yaml` 中的 `modes.review_mode`）；`--review full|lean|solo` 会为单次运行覆盖它。

在 `full` 模式下：`docs/architecture/architecture.md` 写入后，由 TD-ARCHITECTURE（`technical-director`）和 LP-FEASIBILITY（`lead-programmer`）对其进行评审。两者都是被派生的代理，各自读取自己的门禁文件（`.claude/docs/director-gates/td-architecture.md`、`lp-feasibility.md`）；它们的输入相互独立，因此同时派生，并在步骤 3 展示之前收集两份结论。父会话从不读取这些文件：它向 TD-ARCHITECTURE 传递文档路径、技术需求基线（TR-ID 及数量）、带状态的 ADR 列表以及引擎知识缺口清单。

在 `lean` 模式下：两者都不是 PHASE-GATE，因此都被跳过。输出注明“TD-ARCHITECTURE and LP-FEASIBILITY skipped — Lean mode.”

在 `solo` 模式下：两者都被跳过，并注明“TD-ARCHITECTURE and LP-FEASIBILITY skipped — Solo mode.”

---

## 夹具默认值

除非某个用例自身的夹具另有说明，每个用例的 `project.yaml` 都设置 `modes.rigor: minimal` 和 `modes.automation: collaborative`，且没有 `project.local.yaml`。规则：`studio-tests/CLAUDE.md` § 夹具默认值。

---

## 测试用例

### 用例 1：正常路径——新建架构文档，完整模式，评审通过

**夹具：**
- `project.yaml` 具有 `engine.name: Godot`、`modes.review_mode: full`、`modes.workflow: full`
- `docs/engine-reference/godot/` 具有 `VERSION.md`、`breaking-changes.md`、`deprecated-apis.md`、`current-best-practices.md` 和 `modules/`
- `design/gdd/game-concept.md` 和 `design/gdd/systems-index.md` 存在且有真实内容
- `design/gdd/combat.md` 和 `design/gdd/inventory.md` 遵循 GDD 模板
- `docs/architecture/adr-0001-event-bus.md` 存在（`Status: Accepted`）
- 没有 `docs/architecture/architecture.md`
- TD-ARCHITECTURE 返回 APPROVE；LP-FEASIBILITY 返回 FEASIBLE

**输入：** `/create-architecture`

**预期行为：**
1. 阶段 0a 读取四份引擎文档，以及仅与系统索引中领域匹配的 `modules/` 文档
2. 阶段 0b 对每个 GDD 中承载需求的章节（Detailed Rules/Design、Formulas、Dependencies、Tuning Knobs、Acceptance Criteria）执行 Grep，并展示技术需求基线，其 ID 形如 `TR-combat-001 (provisional)`（尚无 TR 注册表）
3. 阶段 0c 通过 `## Status`/`## Summary` 和 `**Domain**` 的 Grep 构建 ADR 清单，而非完整读取
4. 阶段 0d 展示引擎知识缺口清单，并询问 `[A] Proceed — flag HIGH RISK domains…` / `[B] Let me check the engine reference first…` / `[C] Show me which domains are HIGH RISK and why`
5. 阶段 1–4：每个提案（分层图、归属图、每个数据流场景、API 边界）在下一个之前展示并获得批准，每次批准都记录到 `production/session-state/active.md`——在阶段 7 之前不会向架构文档写入任何内容
6. 阶段 7：一段摘要，然后“所有章节已批准。我可以写入主架构文档吗？”，选项为 `[A] Yes — write…` / `[B] Show me the full draft inline first…` / `[C] Not yet…`
7. 阶段 7b：TD-ARCHITECTURE（被传入文档路径、TR 基线、带状态的 ADR 列表和知识缺口清单）和 LP-FEASIBILITY 评审已写入的文档；两份评估并排展示；用户选择 `Accept — proceed to handoff`
8. 展示拟议的文档状态块，然后询问“May I update the Document Status section with the sign-off results?”
9. 阶段 8 向 `production/session-state/active.md` 写入摘要，并打印交接内容，标题为“Architecture Complete”、“Run These ADRs Next”、“Gate-Check Readiness”；其 **Then:** 行先指明 `/architecture-review`，评审通过后指明 `/create-control-manifest`，就绪块指明 `/gate-check pre-production`

**断言：**
- [ ] 基线使用 `TR-[system]-[NNN]` ID，且由扫描的 GDD 章节构建，而非整文件读取
- [ ] 知识缺口清单及其三选项 `AskUserQuestion` 出现在阶段 1 之前
- [ ] 每个章节在请求批准之前先展示
- [ ] 主文档仅在阶段 7 的 `AskUserQuestion` 批准之后写入
- [ ] TD-ARCHITECTURE 和 LP-FEASIBILITY 在文档写入后各自作为代理（`technical-director`、`lead-programmer`）派生，且两份结论在步骤 3 之前收集
- [ ] TD-ARCHITECTURE 按名称被传入其四项上下文；父会话不读取门禁文件
- [ ] 文档状态签核仅在“May I update”批准之后写入
- [ ] 交接使用固定模板标题，无结尾评论
- [ ] 交接指明 `/gate-check pre-production`——绝不使用 `[stage]` 占位符，因为在本技能运行期间它会解析为已经通过的门禁
- [ ] 在阶段 7 询问之前，`docs/architecture/architecture.md` 不会被写入，哪怕部分内容；阶段 2–4 的批准进入会话状态

---

### 用例 2：评审有顾虑——LP-FEASIBILITY 返回 CONCERNS

**夹具：**
- 与用例 1 相同，直到阶段 7b
- LP-FEASIBILITY 返回 CONCERNS：“Save/load path has no owning module for serialisation”
- 场景 (a)：TD-ARCHITECTURE 返回 APPROVE
- 场景 (b)：TD-ARCHITECTURE 返回 NOT ASSESSED，并指明一项它无法读取的上下文

**输入：** `/create-architecture`

**预期行为：**
1. 步骤 3 并排展示技术总监评估和首席程序员结论，包括具体顾虑
2. `AskUserQuestion`：`Accept — proceed to handoff` / `Revise flagged items first` / `Discuss specific concerns`
3. 若选择 Accept：拟议的文档状态为 `LP-FEASIBILITY: [date] — CONCERNS (accepted)`，且仅在“May I update the Document Status section…”回答为是之后应用
4. 若选择 Revise：被标记的章节重新起草并按阶段 1–4 的方式获得批准，修订后的文档通过阶段 7 的询问一次性写入，随后状态为 `LP-FEASIBILITY: [date] — REVISED after CONCERNS`
5. 对于返回 CONCERNS 的评审，技能不会记录 `FEASIBLE`
6. (b) 步骤 4 提议 `TD-ARCHITECTURE: [date] — NOT ASSESSED — [missing input]`，绝不写 `APPROVE`，且交接的第一行写 `NOT ASSESSED`

**断言：**
- [ ] 顾虑文本与 TD 评估一同展示给用户
- [ ] 向用户提供 Accept / Revise flagged items first / Discuss specific concerns
- [ ] 接受时记录 `CONCERNS (accepted)`，而非 `FEASIBLE`
- [ ] 修订时记录 `REVISED after CONCERNS`，且修订后的文档在其章节获批后一次性写入
- [ ] 未经“May I update”批准，不写入任何文档状态变更
- [ ] (b) NOT ASSESSED 评审连同其缺失输入一起记录，绝不记录为批准

---

### 用例 3：Lean 与 Solo 模式——两项评审均跳过，仅凭用户批准写入

**夹具：**
- 与用例 1 相同的项目，但场景 (a)：`project.yaml` 具有 `modes.review_mode: lean`
- 场景 (b)：相同项目，以 `--review solo` 调用

**输入：** (a) `/create-architecture` (b) `/create-architecture --review solo`

**预期行为：**
1. 阶段 0–7 按用例 1 运行；文档在阶段 7 批准后写入
2. 在阶段 7b 两项评审都不运行；输出注明 (a)“TD-ARCHITECTURE and LP-FEASIBILITY skipped — Lean mode.” (b)“TD-ARCHITECTURE and LP-FEASIBILITY skipped — Solo mode.”
3. 步骤 4 展示文档状态块，两行均为 `skipped — [mode] mode`，并在应用前询问；随后技能继续进入阶段 8 交接，不因跳过的评审而阻塞

**断言：**
- [ ] 不派生 `technical-director` 或 `lead-programmer`，且在 lean 或 solo 模式下不应用任何 TD-ARCHITECTURE 评审
- [ ] 跳过说明同时指明两个门禁和模式
- [ ] (b) `--review solo` 参数为该次运行覆盖解析后的 `review_mode`
- [ ] 文档仅凭用户批准写入，且完成不被阻塞
- [ ] 文档状态记录两项评审在该模式下被跳过（在其询问之后），以便文档说明为何没有签核
- [ ] 仍打印阶段 8 交接

---

### 用例 3b：评审拒绝——不提供 Accept

**夹具：**
- 与用例 1 相同的项目，处于 `full` 模式；`technical-director` 返回 `TD-ARCHITECTURE: REJECT`（某个 Core 系统依赖 Presentation 层模块）；`lead-programmer` 返回 `LP-FEASIBILITY: FEASIBLE`

**输入：** `/create-architecture`

**预期行为：**
1. 两项评审在阶段 7b 并行派生
2. 步骤 3 并排展示 `TD-ARCHITECTURE: REJECT` 和 `LP-FEASIBILITY: FEASIBLE`
3. `AskUserQuestion` 提供 `Revise flagged items first` 和 `Discuss specific concerns`——**不**提供 `Accept`
4. 选择 `Revise flagged items first` 时，被标记的章节重新起草并按阶段 1–4 的方式获得批准，修订后的文档通过阶段 7 的询问一次性写入
5. 不记录任何批准；步骤 4 记录 `REVISED after REJECT`，交接的第一行携带相同值

**断言：**
- [ ] `technical-director` 和 `lead-programmer` 调用在等待任一结果之前发出
- [ ] 当 REJECT 仍成立时，`Accept — proceed to handoff` 不是选项
- [ ] 修订后的文档在重新起草的章节获批后一次性写入——而非逐章节写入
- [ ] 本次运行的文档状态绝不将 TD-ARCHITECTURE 显示为 APPROVE；交接行写 `REVISED after REJECT`

---

### 用例 4：边界情况——系统索引缺失或为空

**夹具：**
- 已配置引擎；`design/gdd/game-concept.md` 存在
- 场景 (a)：`modes.workflow: standard`，没有 `design/gdd/systems-index.md`
- 场景 (b)：`modes.workflow: standard`，`design/gdd/systems-index.md` 存在但仅含模板占位符
- 场景 (c)：`modes.workflow: minimal`，没有系统索引，没有游戏概念，`design/game-brief.md` 存在

**输入：** `/create-architecture`

**预期行为：**
1. 技能在读取任一设计文件之前先检查两者是否存在
2. (a) 停止并提示：“No systems index found. Run `/map-systems` first…”——不构建基线，不写入文件
3. (b) 将仅含占位符的索引视为缺失，并以相同方式停止
4. (c) 说明在 `minimal` 下不需要系统索引，读取 `design/game-brief.md` 代替概念文档，并继续

**断言：**
- [ ] (a) 技能以 `/map-systems` 消息停止且不写入任何内容
- [ ] (b) 存在但仅含占位符的系统索引被视为缺失
- [ ] (c) 在 `minimal` 下技能说明不需要索引，并从游戏简报继续
- [ ] 在 `standard`（a、b）下，缺少设计文件时没有运行能越过阶段 0b；在 `minimal`（c）下简报代替两者，仅当简报也缺失时才停止

---

### 用例 5：ADR 审计——拟议 ADR 与未覆盖需求

**夹具：**
- 与用例 1 相同，另有 `docs/architecture/adr-0002-save-format.md`，其 `Status: Proposed`
- 另有 `design/gdd/crafting.md`，写于 GDD 模板之前，不含任何被扫描的章节标题
- 基线需求 `TR-combat-002`（连招状态机）未被任何 ADR 的 GDD Requirements Addressed 章节或决策文本覆盖

**输入：** `/create-architecture`

**预期行为：**
1. 阶段 0b 的章节 Grep 在 `crafting.md` 中无匹配，因此技能完整读取它并说明这一点，其需求以 `TR-crafting-NNN` 进入基线——零匹配的 GDD 绝不会被视为没有需求
2. 阶段 0c 列出 ADR-0001（Accepted）和 ADR-0002（Proposed）及其领域
3. 阶段 5 展示 ADR 质量表和可追溯性表，将 `TR-combat-002` 标记为 `❌ GAP`，并给出已覆盖/缺口计数
4. 该缺口列在必需的新 ADR 下，按层分组且 Foundation 在前，形式为 `/architecture-decision [title] → covers: TR-combat-002`
5. 阶段 8 的“Gate-Check Readiness”在“Accept ADRs”下列出 ADR-0002，在“Write ADRs”下列出尚未编写的 ADR
6. “Run These ADRs Next”按优先级顺序列出阶段 6 中至多三个 ADR

**断言：**
- [ ] `crafting.md` 未匹配任何被扫描章节，被完整读取并报告，且向基线贡献 TR-ID
- [ ] ADR 状态来自头部扫描，ADR-0002 被报告为 Proposed
- [ ] `TR-combat-002` 被标记为 GAP，并成为指明其所覆盖 TR-ID 的必需新 ADR
- [ ] 必需的新 ADR 按层分组，Foundation 在前
- [ ] “Gate-Check Readiness”在“Accept ADRs”下列出 ADR-0002
- [ ] “Run These ADRs Next”列出不超过三条

---

### 用例 6：已存在的架构文档——就地更新，绝不未经询问覆盖

**夹具：**
- 与用例 1 相同的项目，但 `project.yaml` 具有 `modes.review_mode: lean`
- 场景 (a)：`docs/architecture/architecture.md` 存在，`Version: 2`，所有章节均已写入；用户选择 `[A] Update chosen sections in place` 并选择 Data Flow
- 场景 (b)：没有 `docs/architecture/architecture.md`；输入为 `/create-architecture layers`

**输入：** (a) `/create-architecture` (b) `/create-architecture layers`

**预期行为：**
1. (a) 阶段 0e 找到该文档，读取其文档状态和标题，并询问“An architecture document already exists (v2, [last updated]). What should this run do?”，选项为 `[A] Update chosen sections in place` / `[B] Rewrite the whole document — replaces the existing file` / `[C] Stop`
2. (a) 仅撰写阶段 3（Data Flow）；输出说明跳过了哪些阶段
3. (a) 阶段 7 的询问指明 Data Flow 章节以及从 v2 到 v3 的变更；回答为是时，仅用 `Edit` 替换 `## Data Flow`，且 `Version` 变为 3
4. (a) 文档的其他所有章节保持不变，交接指明 v3
5. (b) 技能说明没有可供 `layers` 聚焦领域更新的架构文档，并改为提供完整走查；在用户回答之前不写入任何内容

**断言：**
- [ ] (a) 在任何撰写之前检测到已存在的文档，替换它始终只能是用户明确的 `[B]` 选择
- [ ] (a) 仅重新撰写并写入所选章节；其他章节保持原样
- [ ] (a) 版本被提升，而非重置为 v1.0
- [ ] (b) 无文档时的聚焦领域运行不写入任何内容，并提供完整走查

---

### 用例 7：带 TR 注册表重跑——已注册 ID 被复用，新 ID 为暂定

**夹具：**
- 与用例 1 相同的项目，但 `/architecture-review` 已运行：`docs/architecture/tr-registry.yaml` 持有 `TR-combat-001`（`requirement: "Hitbox detection per-frame"`，`status: active`）和 `TR-combat-002`（`requirement: "Old combo timing"`，`status: deprecated`）
- `design/gdd/combat.md` 仍描述逐帧命中框检测，并新增连招状态机；`design/gdd/inventory.md` 没有注册表条目

**输入：** `/create-architecture`

**预期行为：**
1. 阶段 0b 在给基线编号之前读取 `docs/architecture/tr-registry.yaml`
2. 命中框检测保留 `TR-combat-001`
3. 连招状态机从 `registry.sh next-id tr combat`（`TR-combat-003`）编号，而非 `TR-combat-002`，并标记为 `(provisional)`
4. 物品栏需求从 `TR-inventory-001 (provisional)` 起编号
5. 基线的标题行给出已注册和暂定数量，并说明已读取注册表

**断言：**
- [ ] 没有已注册 ID 被分配给不同需求，且已弃用的 `TR-combat-002` 不被复用
- [ ] 每个不在注册表中的 ID 都标记为 `(provisional)`
- [ ] 无注册表时（用例 1），标题说明注册表缺失，且每个 ID 都是暂定的

---

## 协议合规性

- [ ] 缺少引擎时在撰写前停止；在 `standard`/`full` 项目上缺少系统索引或游戏概念时停止；在 `minimal` 下从 `design/game-brief.md` 继续，仅当它同样缺失时才停止
- [ ] 每个章节在请求批准之前完整展示
- [ ] 写入批准使用带标签选项的 `AskUserQuestion`，而非纯文本询问
- [ ] 对 `docs/architecture/architecture.md` 遵循一致的写入模型，且未经用户选择绝不替换已存在的文档
- [ ] TD-ARCHITECTURE 和 LP-FEASIBILITY 仅在完整模式下运行；lean/solo 打印跳过说明，指明每个门禁和模式
- [ ] 文档状态签核仅在“May I update”批准之后记录
- [ ] 以固定交接模板和下一步（`/architecture-decision`、`/architecture-review`、`/create-control-manifest`）结束

---

## 覆盖说明

- 在聚焦领域参数中，仅无现有文档时的 `layers` 有夹具测试（用例 6 b）。针对现有文档的聚焦领域运行遵循用例 6 (a) 的更新路径，但未单独测试。
- “未配置引擎”的停止仅作结构性断言。
- `workflow: standard`（仅系统分层图和关键 ADR 列表）在阶段 0b 之后未做夹具测试；用例 4 仅检验其停止分支。
- `docs.density` 深度变化以及 `guided` / `autonomous` 自动化模式未测试。
