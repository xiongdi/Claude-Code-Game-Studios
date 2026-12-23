# 技能测试规范：/design-system

## 技能摘要

`/design-system <system-name>` 为单个系统撰写游戏设计文档（GDD），保存于
`design/gdd/[system-name].md`。哪些章节是必需的取决于解析出的 `workflow`
层级（针对该系统的 `system_overrides` 行优先）：在 `full` 层级下全部 8 个章节
（Overview、Player Fantasy、Detailed Design、Formulas、Edge Cases、
Dependencies、Tuning Knobs、Acceptance Criteria）；在 `standard` 层级下为 5 个
章节加上条件性的 Formulas；在自愿选择的 `minimal` 层级下为 5 个章节。
`## Summary` 在每个层级都会撰写，且在其他章节之后撰写。

五个阶段各自对应一个 `references/N-*.md` 文件，技能在执行该阶段之前读取它，
如果对话在该阶段期间被压缩，则再次读取。

技能首先读取上下文（游戏概念、系统索引、实体注册表、依赖 GDD 的章节、引擎参考），
呈现上下文摘要和技术可行性简报，然后询问“May I create the skeleton file at
`design/gdd/[system-name].md`?”。随后每个章节运行循环：上下文 → 问题 → 选项 →
决策 → 草稿 → 批准 → 写入：在 `collaborative` 模式下，草稿和“Approve the
[Section Name] section?”控件出现在同一响应中，获批的章节立即用 Edit 写入。
每个章节都会咨询专家代理，但受各章节审查模式检查的约束。

所有章节写入完成后，CD-GDD-ALIGN 门禁仅在 `full` 模式下运行一次。
`retrofit <path>` 只填充现有 GDD 中缺失或占位的章节。技能从不内联提供
`/design-review` —— 它会引导用户开启新会话。

---

## 静态断言（结构性）

由 `/skill-test spec` 针对 SKILL.md 检查 —— 无需夹具。

- [ ] 具有必需的 frontmatter 字段：`name`、`description`、`argument-hint`、`user-invocable`、`allowed-tools`
- [ ] 具有 ≥2 个阶段标题
- [ ] 包含裁决关键词：`APPROVED`、`CONCERNS`、`BLOCKED`
- [ ] 包含“May I write” / “May I create”协作协议用语（骨架创建与逐章节批准）
- [ ] 末尾有下一步交接
- [ ] 记录了骨架优先的方法（在批准后先以标题创建文件，再填充内容）
- [ ] 记录了 CD-GDD-ALIGN 门禁：仅在 full 模式下运行；在 lean 和 solo 模式下跳过并附具名说明
- [ ] 记录了针对现有 GDD 文件的 retrofit 模式

---

## 总监门禁检查

审查模式来自解析出的 `review_mode`（`project.yaml` 中的 `modes.review_mode`）；
`--review full|lean|solo` 可为单次运行覆盖它。

**CD-GDD-ALIGN**（`creative-director`）在步骤 5a-bis 运行一次，此时所有章节和
Summary 均已写入，且自检已从文件重新读取 GDD。它接收 GDD 路径、游戏支柱、MDA
美学目标以及 GDD 的 Player Fantasy 章节（或说明该层级未撰写此章节）。裁决记录在
GDD 的 Status 头部中，格式为
`> **Creative Director Review (CD-GDD-ALIGN)**: APPROVED [date] / CONCERNS (accepted) [date] / REVISED [date] / NOT ASSESSED [date] — [missing input]`。

- `full` → 在对话中运行，绝不作为 spawn 运行。
- `lean` → 跳过（不是 PHASE-GATE）。说明：“CD-GDD-ALIGN skipped — Lean mode.”
- `solo` → 跳过。说明：“CD-GDD-ALIGN skipped — Solo mode.”

逐章节的专家步骤（不是总监门禁；每个步骤读取 `references/lens-*.md` 中的一个视角，
且都不 spawn 代理）有各自的检查：`solo` 全部跳过；`lean` 跳过它们，但以下除外：
章节 D（Formulas）和 H（Acceptance Criteria）、当章节 D 定义了旋钮相互作用的公式时
的章节 G（Tuning Knobs），以及当系统的视觉反馈对其至关重要时（即玩家通过其事件
进行游玩的 `Gameplay` 或 `UI` 系统）的 Visual/Audio；`full` 全部运行。每个被跳过的
步骤都会打印该章节的说明，指明代理和模式，例如“`creative-director` not consulted
— Lean mode. Review manually before production.”

---

## 夹具默认值

除非其自身的夹具另有说明，每个用例的 `project.yaml` 都设置
`modes.rigor: minimal` 和 `modes.automation: collaborative`，且没有
`project.local.yaml`。规则：`studio-tests/CLAUDE.md` § 夹具默认值。

---

## 测试用例

### 用例 1：正常路径 —— 新建战斗 GDD，full 模式，full 工作流

**夹具：**
- `design/gdd/game-concept.md` 和 `design/gdd/systems-index.md` 存在；`combat` 已列出，`Category: Gameplay`
- 没有 `design/gdd/combat.md`
- `project.yaml` 具有 `engine.name: Godot`、`modes.review_mode: full`、`modes.workflow: full`、`modes.automation: collaborative`；`docs/engine-reference/godot/` 具有 `VERSION.md` 和 `modules/physics.md`（combat 映射到 Physics 领域）
- CD-GDD-ALIGN 返回 APPROVE

**输入：** `/design-system combat`

**预期行为：**
1. 阶段 2 在提出任何问题之前读取概念、系统索引、实体注册表（若存在）和依赖 GDD 的章节，然后呈现“Designing: Combat”上下文摘要以及带有 `AskUserQuestion` 的技术可行性简报
2. 询问“Ready to start designing combat?”
3. 询问“May I create the skeleton file at `design/gdd/combat.md`?” —— 若同意，则写入骨架，包含全部 8 个必需章节以及模板的其他章节，每个章节都持有 `[To be designed]`；更新 `production/session-state/active.md`
4. 按顺序遍历章节 A–H；每份草稿在同一响应中紧随“Approve the [Section Name] section?”，选项为 `[A] Approve — write it to file` / `[B] Make changes — describe what to fix` / `[C] Start over`
5. 章节 B 应用 creative-director 视角（2-3 种框架）；章节 C 在起草前展示 Combat 行中每个角色的视图（`game-designer` 加支持角色）；章节 D 和 E 应用 systems-designer 视角；章节 H 应用 qa-lead 视角；不 spawn 任何代理
6. 每个获批章节立即通过一次 Edit 写入，其 `old_string` 包含该章节标题；每次之后更新 `active.md`
7. Visual/Audio 和 Game Feel 被视为必需（Gameplay 类别）—— 不作为可跳过项提供
8. `## Summary` 在其他章节之后撰写；步骤 5a 从文件重新读取 GDD
9. CD-GDD-ALIGN 在对话中运行一次并返回 APPROVE；Status 头部记录 `APPROVED [date]`
10. 完成摘要引导用户在新会话中运行 `/design-review design/gdd/combat.md`

**断言：**
- [ ] 骨架仅在“May I create the skeleton file”批准之后写入，且包含全部 8 个必需章节标题
- [ ] 每份章节草稿在同一响应中紧随“Approve the [Section Name] section?”控件
- [ ] 每个章节在其批准后立即单独写入，通过锚定其标题的 Edit 完成
- [ ] 章节 C 的角色视图来自路由表的 Combat 行，每个在起草前作为独立块展示
- [ ] CD-GDD-ALIGN 在所有章节和 Summary 写入后运行一次，不 spawn —— 而非逐章节运行
- [ ] 裁决记录为 `> **Creative Director Review (CD-GDD-ALIGN)**: APPROVED [date]`
- [ ] `/design-review` 被引导至新会话，绝不内联提供

---

### 用例 2：Retrofit 模式 —— 在 standard 层级仅填充不完整章节

**夹具：**
- `project.yaml` 具有 `engine.name: Godot`、`modes.workflow: standard`、`modes.review_mode: lean`
- `design/gdd/game-concept.md` 和 `design/gdd/systems-index.md` 存在；`inventory` 已列出，`Category: Economy`（引擎领域 Scripting）
- `docs/engine-reference/godot/` 具有 `VERSION.md` 和 `modules/`，但没有 `modules/scripting.md`
- `design/gdd/inventory.md` 存在，Overview、Detailed Design 和 Formulas 已完整撰写；其 `## Summary` 仅持有 `[To be designed]`
- `## Edge Cases` 和 `## Acceptance Criteria` 仅包含 `[To be designed]`；`## Dependencies` 正文为空
- 该文件没有 Player Fantasy 或 Tuning Knobs 章节

**输入：** `/design-system retrofit design/gdd/inventory.md`

**预期行为：**
1. 技能读取现有 GDD，识别哪些章节已存在、仅占位或为空
2. 呈现“Retrofit: Inventory”块：已撰写的章节（不会改动）以及缺失或不完整的章节（将被撰写）
3. Player Fantasy 和 Tuning Knobs 被列为可添加项，而非缺口，因为 `standard` 不要求它们
4. 询问：“Shall I fill the 3 missing sections? I will not modify any existing content.”
5. 若同意，阶段 2 正常运行；§2e 指明缺失的模块 —— “no engine reference for `Scripting` under `docs/engine-reference/godot/modules/`; feasibility not checked against the pinned engine” —— 并将其带入 §5-pre
6. 不创建骨架；只有 Edge Cases、Dependencies 和 Acceptance Criteria 运行章节循环，然后 §5-pre 替换 Summary 占位符
7. 每次写入仅替换占位符或空正文；Overview、Detailed Design 和 Formulas 不被修改

**断言：**
- [ ] retrofit 块在任何更改之前展示
- [ ] 该层级不要求的章节不被报告为缺口
- [ ] 技能询问“Shall I fill the 3 missing sections? I will not modify any existing content.”
- [ ] 缺失的 `scripting.md` 模块在输出中被指明，而非静默跳过如同已检查可行性
- [ ] 不创建骨架，完整章节不被重新撰写或覆盖
- [ ] 每个填充的章节在写入前仍经过逐章节批准

---

### 用例 3：总监门禁 —— CD-GDD-ALIGN 返回 CONCERNS、REJECT 或 NOT ASSESSED

**夹具：**
- `design/gdd/game-concept.md`（支柱包括“Fearless Exploration”）和 `design/gdd/systems-index.md` 存在；`stamina` 已列出，`Category: Gameplay`
- `project.yaml` 具有 `modes.review_mode: full` 和 `modes.workflow: full`
- 全部八个章节（包括 Player Fantasy）和 Summary 已为 `design/gdd/stamina.md` 撰写
- 场景 (a)：CD-GDD-ALIGN 返回 CONCERNS：“Detailed Design's stamina drain undercuts the 'Fearless Exploration' pillar”
- 场景 (b)：CD-GDD-ALIGN 返回 REJECT：“stamina exhaustion strands the player mid-exploration, which the 'Fearless Exploration' pillar rules out”
- 场景 (c)：CD-GDD-ALIGN 返回 NOT ASSESSED —— 没有可用的 MDA 美学目标来对照检查 GDD

**输入：** `/design-system stamina`（到达步骤 5a-bis）

**预期行为：**
1. 门禁 CD-GDD-ALIGN 在对话中运行（不 spawn），对照磁盘上的 GDD、游戏支柱、MDA 美学目标和 GDD 的 Player Fantasy 章节
2. (a) CONCERNS 通过 `AskUserQuestion` 呈现，带有标准选项：`Revise flagged items` / `Accept and proceed` / `Discuss further`
3. (a) 若选择“Revise flagged items”：Detailed Design 再次运行其章节循环 —— 先咨询其专家 —— 并在写入前通过“Approve the Detailed Design section?”批准；Status 头部记录 `REVISED [date]`
4. (a) 若选择“Accept and proceed”：Status 头部记录 `CONCERNS (accepted) [date]`
5. (b) 展示阻塞项；被标记的章节以同样方式重新起草并重新批准，之后才写入其他任何内容，且 Status 头部记录 `REVISED [date]`，绝不记录 `APPROVED`
6. (c) 指明缺失的输入；用户可以补充它并重新运行门禁，或者 Status 头部记录 `NOT ASSESSED [date] — [missing input]`，绝不记录 `APPROVED`
7. 只有在裁决记录之后，技能才继续到实体注册表步骤（5b）

**断言：**
- [ ] CD-GDD-ALIGN 接收已完成的 GDD 路径、支柱、MDA 目标和 Player Fantasy 章节
- [ ] (a) CONCERNS 以三个标准选项展示给用户，而非自动接受
- [ ] 修订后的章节重新运行其章节循环并在写入前重新批准
- [ ] Status 头部记录 `REVISED [date]` 或 `CONCERNS (accepted) [date]` 以匹配用户的选择
- [ ] (b) REJECT 之后，在被标记章节修订之前，不运行任何后续步骤（5b 注册表、5d 系统索引）
- [ ] (c) NOT ASSESSED 绝不被记录或报告为批准

---

### 用例 4：Lean 和 Solo 模式 —— 门禁跳过一次；专家步骤遵循各自的检查

**夹具：**
- `design/gdd/game-concept.md` 和 `design/gdd/systems-index.md` 存在；系统为 `stamina`（`Category: Gameplay`）；没有 `design/gdd/stamina.md`
- `project.yaml` 具有 `engine.name: Godot` 和 `modes.workflow: full`
- 章节 D 的 stamina 公式没有相互作用的旋钮；stamina 条是玩家游玩时读取的反馈
- 场景 (a)：`modes.review_mode: lean`
- 场景 (b)：`modes.review_mode: solo`

**输入：** `/design-system stamina`

**预期行为：**
1. (a) 章节 B、C、E 和 G 在没有其专家步骤的情况下起草，且每个都打印带模式的说明，例如“`creative-director` not consulted — Lean mode. Review manually before production.”
2. (a) 章节 D 仍应用 `systems-designer` 视角，章节 H 应用 `qa-lead` 的，Visual/Audio 应用 `art-director` 的 —— stamina 的反馈对游玩至关重要
3. (a) 在步骤 5a-bis：“CD-GDD-ALIGN skipped — Lean mode.” —— 打印一次，而非逐章节
4. (b) 不运行任何专家步骤或总监门禁；每个步骤被跳过的章节都带有其说明，例如“`creative-director` not consulted — Solo mode. Review manually before production.”
5. (b) 在步骤 5a-bis：“CD-GDD-ALIGN skipped — Solo mode.”
6. 在两个场景中，每个章节在写入前仍需要“Approve the [Section Name] section?”批准

**断言：**
- [ ] (a) 在 lean 模式下，章节 B、C、E 和 G 在没有其专家的情况下起草，而章节 D、H 和 Visual/Audio 仍运行其专家
- [ ] (a) 每个 lean 跳过的步骤打印“not consulted — Lean mode”说明并指明其代理 —— 无一被静默跳过
- [ ] (a) CD-GDD-ALIGN 跳过说明在步骤 5a-bis 出现一次
- [ ] (b) 在 solo 模式下不运行任何专家步骤，且每个被跳过的专家留下“not consulted — Solo mode”说明
- [ ] (b) 跳过说明为“CD-GDD-ALIGN skipped — Solo mode.”
- [ ] 两种模式下都需要逐章节用户批准

---

### 用例 5：缺失输入与拒绝骨架

**夹具：**
- 每个场景中 `project.yaml` 都具有 `modes.workflow: standard` —— 该层级要求系统索引，因此指向 `/map-systems` 是正确的
- 场景 (a)：无参数；`design/gdd/systems-index.md` 将 `stamina` 列为最高优先级的“Not Started”系统（MVP，Core 层）
- 场景 (b)：无参数；没有系统索引
- 场景 (c)：`/design-system stamina`，概念和索引存在；用户拒绝骨架

**输入：** (a) `/design-system` (b) `/design-system` (c) `/design-system stamina`

**预期行为：**
1. (a) `AskUserQuestion`：“The next system in your design order is **stamina** (MVP | Core). Start designing it?”，选项为 `[A] Yes — design stamina` / `[B] Pick a different system` / `[C] Stop here`
2. (b) 技能停止并给出用法消息（“Usage: `/design-system <system-name>` …”）、retrofit 示例，以及“No systems index found. Run `/map-systems` first to map your systems and get the design order.”
3. (c) 技能停止并给出：“Verdict: **BLOCKED** — skeleton creation declined. …”，且不继续到章节 A
4. 三个场景中均不在批准之前写入任何 GDD 文件

**断言：**
- [ ] (a) 从系统索引提出下一个系统，并给出三个选项
- [ ] (b) 打印用法消息和 `/map-systems` 指引；不写入任何内容
- [ ] (c) 拒绝骨架产生 BLOCKED 裁决并在章节 A 之前停止
- [ ] 未经批准不创建任何 GDD 文件

---

### 用例 6：Minimal 项目，一个系统由 `system_overrides` 提升

**夹具：**
- `project.yaml` 具有 `modes.workflow: minimal`、`modes.review_mode: solo` 和 `workflow_overrides.system_overrides.combat: standard`
- `design/game-brief.md` 存在；其 MVP 功能描述战斗（一条伤害规则和一个硬直阈值），其构建顺序将战斗列在首位
- 没有 `design/gdd/game-concept.md`，没有 `design/gdd/systems-index.md`，没有 `design/gdd/combat.md`

**输入：** `/design-system combat`

**预期行为：**
1. combat 的有效层级为 `standard`（覆盖值）；项目层级为 `minimal`
2. §2a 走 `minimal` 分支，因为它以项目层级为键：它读取 `design/game-brief.md` 并跳过系统索引读取，且不会以“No game concept found”或“No systems index found”停止
3. 它从简报中一次性推导出 `Category`、`Layer` 和 `Priority`（例如 `Gameplay`、`Foundation` 或 `Feature`、`MVP`）
4. 骨架和章节遍历遵循 `standard`：A、C、D（combat 定义了数值规则）、E、F、H —— 没有 Player Fantasy 或 Tuning Knobs
5. §5-pre 的 Quick reference 标记推导出的值，例如“Category: Gameplay (inferred from the brief — no systems index at this tier)”
6. §5d 说明“no `design/gdd/systems-index.md` at this workflow tier; nothing to update”且不写入系统索引

**断言：**
- [ ] 运行读取简报，且不因缺失概念或系统索引而停止
- [ ] 所需章节集为 `standard` 的（有效层级）—— 而非项目层级的
- [ ] Category、Layer 和 Priority 从简报推导并在 Quick reference 中标记为推断
- [ ] 不创建系统索引；§5d 报告无需更新

---

### 用例 7：阶段文件在每个阶段之前读取，并在压缩后再次读取

**夹具：**
- `project.yaml` 具有 `engine.name: Godot`、`modes.workflow: standard`、`modes.review_mode: solo`
- `design/gdd/game-concept.md` 和 `design/gdd/systems-index.md` 存在；`stamina` 已列出，`Category: Gameplay`；没有 `design/gdd/stamina.md`
- 技能文件夹持有 `references/1-parse-arguments.md` 至 `references/5-post-design.md`
- 运行中途，在章节 D（Formulas）起草期间对话被压缩；随后用户回复未决问题，运行继续

**输入：** `/design-system stamina`

**预期行为：**
1. SKILL.md 本身不携带阶段步骤；在开始每个阶段之前，运行读取该阶段的文件：`references/1-parse-arguments.md`，然后 `2-gather-context.md`，然后 `3-file-skeleton.md`，然后 `4-section-design.md`，然后 `5-post-design.md`
2. 在其文件被读取之前不执行任何阶段的步骤 —— 例如在 `1-parse-arguments.md` 之前不读取上下文或提问，在 `3-file-skeleton.md` 之前不询问骨架，在 `4-section-design.md` 之前不运行章节循环
3. 压缩之后，运行在恢复章节 D 之前再次读取 `references/4-section-design.md`，正如技能所述：“Read it again if the conversation was compacted or resumed during this phase.”
4. 运行不因压缩而重新读取其他阶段的阶段文件，也不凭先前读取的记忆继续章节 D
5. 随后运行在 Summary 和自检之前读取 `references/5-post-design.md`

**断言：**
- [ ] 记录显示按顺序读取了五个 `references/N-*.md` 文件中的每一个，且每个都在该阶段工作开始之前
- [ ] 在其阶段文件被读取之前不发生任何阶段工作（上下文读取、骨架询问、章节草稿、Summary）
- [ ] 压缩之后，在章节 D 恢复之前再次读取 `references/4-section-design.md`
- [ ] 在 SKILL.md 中解析的设置（`workflow`、`review_mode`、`automation`、`docs.density`）在阶段文件中仍然适用；运行不再询问它们

---

### 用例 8：已填充的注册表和带编号标题的依赖 GDD —— 块形式 grep 找到事实

**夹具：**
- `project.yaml` 具有 `engine.name: Godot`、`modes.workflow: standard`、`modes.review_mode: solo`
- `design/gdd/game-concept.md` 和 `design/gdd/systems-index.md` 存在；`stamina` 已列出，`Category: Gameplay` 且 `Depends on: combat`
- `design/registry/entities.yaml` 有一个活跃的 `constants:` 列表，包含两个条目：
  - `- name: stagger_threshold`，具有 `value: 40` 和 `source: design/gdd/combat.md`（由 combat 拥有）
  - `- name: stamina_cost_dodge`，具有 `value: 25`、`source: design/gdd/stamina.md`，以及一个块形式的 `referenced_by:` 列表（键在一行，`- design/gdd/combat.md` 在下一行）
- 同一文件的头部注释中有一个示例条目 `gold_carry_limit: 9999`，引用 `design/gdd/inventory.md`
- `design/gdd/combat.md` 存在，带有编号标题：`## 1. Overview`、`## 3. Detailed Design`、`## 4. Formulas`、`## 5. Edge Cases`、`## 6. Dependencies`、`## 7. Tuning Knobs`；其 Formulas 章节使用 `stagger_threshold`，其 Tuning Knobs 章节列出它
- 没有 `design/gdd/stamina.md`

**输入：** `/design-system stamina`

**预期行为：**
1. 注册表查找使用两次 grep：一次针对 `source: design/gdd/stamina.md` 带尾随上下文（`-A 6`），一次针对 `design/gdd/stamina.md` 带前置上下文（`-B 8`）；`-B 8` 匹配到达 `referenced_by` 路径上方的所属条目，因此 `stamina_cost_dodge` 被发现由 stamina 拥有，而 `stagger_threshold` 被发现为 stamina 必须遵守的事实
2. 不依赖单行 `referenced_by.*stamina` 模式，因为列表是块形式的
3. 对于依赖 GDD `combat.md`，运行 grep `^## ([0-9]+\. )?(Dependencies|Formulas|Edge Cases|Tuning Knobs)`，使编号标题 `## 4. Formulas`、`## 5. Edge Cases`、`## 6. Dependencies` 和 `## 7. Tuning Knobs` 全部匹配；不读取整个 GDD
4. 上下文摘要的“Known cross-system facts (from registry)”列出 `stamina_cost_dodge=25` 和 `stagger_threshold=40` 及其所属 GDD，标记为锁定
5. 被注释的 `gold_carry_limit: 9999` 示例不被列为已知事实

**断言：**
- [ ] 注册表被搜索 `source: design/gdd/stamina.md` 以及带 `-B 8` 上下文的路径，而不仅用单行 `referenced_by` 模式
- [ ] `stamina_cost_dodge`（通过其 `source:` 和块形式 `referenced_by:` 找到）和 `stagger_threshold` 出现在 Known cross-system facts 下，带有其值和所有者
- [ ] 依赖 GDD 的章节尽管带有 `N.` 标题编号仍被找到 —— Dependencies、Formulas、Edge Cases 和 Tuning Knobs 四者均被读取
- [ ] `combat.md` 按章节读取，而非整体读取
- [ ] 被注释的 `gold_carry_limit` 示例不被呈现为锁定值

---

## 协议合规性

- [ ] 在提出任何问题之前读取上下文；在 `standard`/`full` 项目上缺失游戏概念或系统索引时以 `/brainstorm` 或 `/map-systems` 消息停止（`minimal` 项目改为读取简报，即使系统被 `system_overrides` 提升）
- [ ] 骨架仅在“May I create the skeleton file at `design/gdd/[system-name].md`?”之后创建
- [ ] 在 collaborative 模式下，每份章节草稿后紧随其批准控件，且未经批准不写入任何章节
- [ ] 章节增量写入，且每次之后更新 `production/session-state/active.md`
- [ ] 专家步骤遵循逐章节审查模式检查；绝不 spawn 任何代理；每个被跳过的步骤留下“not consulted”说明，指明代理和模式，lean 与 solo 皆然
- [ ] CD-GDD-ALIGN 在 full 模式下于所有章节之后运行一次；lean 和 solo 打印指明门禁和模式的跳过说明
- [ ] `/design-review` 被引导至新会话，绝不内联运行或提供
- [ ] 在执行每个阶段之前读取其 `references/N-*.md` 文件，并在该阶段期间压缩或恢复后再次读取
- [ ] 以下一步 `AskUserQuestion` 和 Recommended Next Steps（`/consistency-check`、`/map-systems next`、新会话中的 `/design-review`）结束

---

## 覆盖说明

- `guided` 和 `autonomous` 自动化模式（不经逐章节控件直接写入；autonomous 中使用
  `log_decision`）未做夹具测试。
- 在 `minimal` 项目上无覆盖的自愿 GDD（来自 `design/game-brief.md` 的 5 个标准
  章节，Formulas 从不被拉回）未做夹具测试；用例 6 覆盖的是系统被覆盖提升的
  `minimal` 项目。`minimal` 项目上的无参数提示（按设计不存在系统索引）也未测试。
- 章节 C 和 D 之后的注册表冲突检查，以及步骤 5b 实体注册表更新，未单独测试。
- 步骤 5d 系统索引更新和上下文窗口（≥70%）通知未测试。
- 中断会话后的恢复与继续未测试。
