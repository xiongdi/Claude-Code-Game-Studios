# 技能测试规范：/quick-design

## 技能摘要

`/quick-design [变更的简要描述]` 为规模太小、不足以编写完整 GDD 的变更生成一份轻量级的快速设计规范（Quick Design Spec）。它首先将变更归类为**调优（Tuning）**、**微调（Tweak）**、**新增（Addition）**或**新小型系统（New Small System）**，并通过 `AskUserQuestion` 确认该分类，其中选项 `[F]` 会重定向到 `/design-system`。如果某项变更引入的系统具有显著的跨系统依赖、需要超过约一周的工作量，或改变了系统的核心规则，则会被重定向到 `/design-system`（判定结果 `REDIRECTED`）。

随后它扫描上下文（`design/gdd/` 中相关的 GDD、系统索引（若存在）、`design/quick-specs/` 中先前的规范——逐一列出名称，无论其一致还是冲突——以及针对调优变更的 `assets/data/`），按所属类别的格式起草规范，完整呈现并给出批准 / 修订 / 重定向选项，并在批准后询问“May I write this Quick Design Spec to `design/quick-specs/[kebab-case-title]-[YYYY-MM-DD].md`?”。规范所需的任何 GDD 编辑都会单独征求同意，并展示旧文本与新文本。最后以交接块和判定结果 `COMPLETE` 结束。

该技能没有总监关卡（director gate），也不解析 `review_mode`；按设计，快速规范会绕过 `/design-review` 和 `/review-all-gdds`。

---

## 静态断言（结构性）

由 `/skill-test spec` 对照 SKILL.md 检查——无需夹具。

- [ ] 具有必需的 frontmatter 字段：`name`、`description`、`argument-hint`、`user-invocable`、`allowed-tools`
- [ ] 具有 ≥2 个阶段标题
- [ ] 包含判定关键词：`COMPLETE`、`REDIRECTED`
- [ ] 包含“May I write”协作协议用语（针对快速规范文件，以及单独针对任何 GDD 更新）
- [ ] 末尾有下一步交接
- [ ] 说明按设计快速规范会绕过 `/design-review` 和 `/review-all-gdds`，并列出何时应重定向到完整流程
- [ ] 记录了将超规模变更重定向到 `/design-system` 的范围检查

---

## 总监关卡检查

无。该技能只解析 `automation` 和 `workflow`（不解析 `review_mode`），`allowed-tools` 中没有 `Agent` 工具，也不会生成任何总监或专家 agent。审查模式设置对其没有影响。

---

## 夹具默认值

除非各用例自身的夹具另有说明，每个用例的 `project.yaml` 都设置 `modes.rigor: minimal` 和 `modes.automation: collaborative`，且没有 `project.local.yaml`。规则：`studio-tests/CLAUDE.md` § 夹具默认值。

---

## 测试用例

### 用例 1：正常路径——对现有系统的微调

**夹具：**
- `design/gdd/movement.md` 存在，并在其详细规则中描述了冲刺无敌
- `design/gdd/systems-index.md` 存在
- `design/quick-specs/dash-cooldown-tuning-[earlier-date].md` 调整了 movement 中的冲刺冷却，未涉及无敌

**输入：** `/quick-design make dash invincible on frame 1`

**预期行为：**
1. 技能将该变更归类为微调，并询问“I've classified this as **Tweak** — [reason]. Is that correct?”，选项为 `[A]`–`[F]`
2. 上下文扫描读取 `design/gdd/movement.md` 的相关章节、系统索引和 `design/quick-specs/`，并报告“Found GDD at `design/gdd/movement.md`. Relevant section: [section]. Prior quick specs for this system: `design/quick-specs/dash-cooldown-tuning-[earlier-date].md` — agrees.”
3. 它按微调/新增格式起草：变更摘要、动机、设计差异（引用当前 GDD 规则）、新规则 / 数值、受影响的系统、验收标准、是否需要更新 GDD？
4. 它呈现完整草稿，然后询问 `[A] Approve — write it as shown` / `[B] Revise — I'll describe what to change` / `[C] This grew too large — redirect to /design-system instead`
5. 选择 `[A]` 时：“May I write this Quick Design Spec to `design/quick-specs/dash-invincibility-tweak-[YYYY-MM-DD].md`?”——若同意，则在需要时创建 `design/quick-specs/` 并写入文件
6. 由于该规范更改了 `movement.md` 中的一条规则，它随后单独询问“May I update `design/gdd/movement.md` — specifically the [section] section?”，并先展示旧文本与新文本
7. 它打印交接块（路径、类型、系统、GDD 更新状态）以及“Verdict: **COMPLETE**”

**断言：**
- [ ] 在任何上下文扫描或起草之前，分类通过 `AskUserQuestion` 得到确认
- [ ] 即使先前的冲刺冷却规范并不冲突，也会在上下文报告中列出其名称
- [ ] 草稿使用微调/新增格式，且其设计差异引用了当前 GDD 文本
- [ ] 在询问写入批准之前展示完整草稿
- [ ] 文件路径为 `design/quick-specs/[kebab-case-title]-[YYYY-MM-DD].md`，日期为当天
- [ ] GDD 编辑在快速规范写入之后单独征求同意，并展示旧文本与新文本
- [ ] 运行以交接块和判定结果 `COMPLETE` 结束

---

### 用例 2：失败路径——范围过大；重定向到 /design-system

**夹具：**
- 场景 (a)：请求为“redesign the entire combat system”
- 场景 (b)：已起草一份微调，在批准步骤用户选择 `[C] This grew too large — redirect to /design-system instead`

**输入：** (a) `/quick-design redesign the entire combat system` (b) `/quick-design allow combo to cancel into roll`

**预期行为：**
1. (a) 该变更改变了系统的核心规则，因此技能在起草前停止并重定向到 `/design-system`——直接重定向，或通过分类提示的选项 `[F]`
2. (b) 技能在批准步骤停止
3. 两种场景下均输出：“Verdict: **REDIRECTED** — use `/design-system` for this change.”
4. 不会在 `design/quick-specs/` 下写入任何文件

**断言：**
- [ ] (a) 检测到范围超限，技能在起草前停止
- [ ] (a) 即使技能在分类组件之前停止，也会打印判定行，而不仅是通过 `[F]`
- [ ] 消息中指明 `/design-system` 作为替代方案
- [ ] 不写入任何快速规范文件
- [ ] 判定结果为 `REDIRECTED`，而非 `COMPLETE`

---

### 用例 3：边界情况——超出文档化旋钮范围的调优变更

**夹具：**
- `design/gdd/player-controller.md` 有一个调优旋钮条目 `jump_height`，文档化范围为 3–5
- `assets/data/player.json` 中为 `jump_height: 5`
- 一份更早的快速规范 `design/quick-specs/jump-height-tuning-[earlier-date].md` 此前将 `jump_height` 设为 5

**输入：** `/quick-design increase jump height from 5 to 6 units`

**预期行为：**
1. 技能将该变更归类为调优并确认
2. 上下文扫描还会检查 `assets/data/` 中保存该数值的数据文件，并列出曾涉及该参数的先前快速规范，标记为冲突——它设置了本次变更所替换的数值
3. 草稿使用调优格式：单个变更表（参数、旧值、新值、理由）、调优旋钮映射和验收标准
4. 调优旋钮映射说明新值超出文档化范围，并解释为何应扩展该范围
5. 验收标准引用从 `assets/data/[file]` 读取该数值

**断言：**
- [ ] 由于变更是调优，会检查 `assets/data/` 中的数据文件
- [ ] 报告涉及 `jump_height` 的先前快速规范，而非静默地与之矛盾
- [ ] 草稿使用单表调优格式，而非微调/新增章节
- [ ] 调优旋钮映射说明该值超出文档化范围并解释扩展原因

---

### 用例 4：边界情况——无参数且无系统索引

**夹具：**
- 没有 `design/gdd/systems-index.md`
- `design/quick-specs/` 可能存在也可能不存在

**输入：** `/quick-design`（无参数）

**预期行为：**
1. 技能以纯文本提示要求用户描述变更
2. 在用户描述变更之前，它不显示分类组件、不自行选择变更，也不写入任何内容
3. 描述之后，它照常进行分类并确认
4. 上下文扫描注明“No systems index found — skipping dependency tier check.”并继续

**断言：**
- [ ] 无参数时，技能以纯文本要求描述，而非猜测变更
- [ ] 仅在用户描述变更后才进行分类
- [ ] 缺失的系统索引以文档化语句注明，且运行继续
- [ ] 在批准步骤之前不写入任何文件

---

### 用例 5：无总监关卡——审查模式无影响

**夹具：**
- 变更在范围内（一项新增：“add a parry window to the block mechanic”）
- `design/gdd/combat.md` 存在（在此层级自愿编写的 GDD），并描述了格挡机制
- `project.yaml` 中 `modes.review_mode: full` 且 `modes.workflow: minimal`

**输入：** `/quick-design add a parry window to the block mechanic`

**预期行为：**
1. 技能按正常流程运行；`review_mode` 不在其解析的键之中，也没有任何分支依赖它
2. 不生成任何类型的 agent（该技能没有 `Agent` 工具）
3. 规范经起草、批准，并在“May I write”之后写入
4. 流程说明（Pipeline Notes）指出按设计快速规范会绕过 `/design-review` 和 `/review-all-gdds`，并列出何时应重定向到 `/design-system`
5. 在 `workflow: minimal` 下，交接指示直接前往 `/dev-story` 而非 `/story-readiness`

**断言：**
- [ ] 不生成任何总监关卡或其他 agent
- [ ] `modes.review_mode: full` 不改变技能的行为
- [ ] 输出说明快速规范会绕过 `/design-review` 和 `/review-all-gdds`，并指明较大变更应使用 `/design-system`
- [ ] 在 `workflow: minimal` 下，交接直接指向 `/dev-story`

---

### 用例 6：边界情况——该系统没有 GDD（默认层级）

**夹具：**
- `project.yaml` 中 `modes.rigor: minimal`；`design/gdd/` 中没有系统 GDD
- `design/game-brief.md` 描述了跳跃；`production/epics/movement/story-002-jump.md` 以跳跃高度 5 实现了它

**输入：** `/quick-design increase jump height from 5 to 6 units`

**预期行为：**
1. 归类为调优并确认
2. 上下文扫描未找到 GDD，并报告“No GDD for movement — using the brief and `production/epics/movement/story-002-jump.md`”
3. 规范以 `design/game-brief.md` 作为其 GDD 引用起草、展示，并在“May I write”之后写入
4. 不提议 GDD 更新（没有可更新的 GDD）；交接前往 `/dev-story`

**断言：**
- [ ] 技能不会因为缺少 GDD 而停止，也不会重定向到 `/design-system`
- [ ] 报告列出它用来替代 GDD 的简报和故事
- [ ] 规范的 GDD 引用为 `design/game-brief.md`
- [ ] 在“May I write”批准之前不写入任何内容

---

## 协议合规性

- [ ] 在起草前对变更进行分类并确认；超规模变更重定向到 `/design-system`
- [ ] 规范格式与确认的类别匹配（调优表；微调/新增章节；新小型系统的精简 GDD）
- [ ] 在询问“May I write”之前展示完整草稿
- [ ] 在写入前询问“May I write this Quick Design Spec to `design/quick-specs/[kebab-case-title]-[YYYY-MM-DD].md`?”
- [ ] GDD 编辑单独征求同意，展示旧文本与新文本，且未经批准绝不执行
- [ ] 无总监关卡；不读取审查模式
- [ ] 以交接块和下一步（`/story-readiness`，或在 `minimal` 下为 `/dev-story`）结束

---

## 覆盖说明

- 新小型系统格式（概述、核心规则、调优旋钮、验收标准、系统索引）未经夹具测试。
- 批准步骤中的 `[B] Revise` 循环未单独测试。
- `guided` 和 `autonomous` 自动化模式未测试。
- 范围阈值属于判断性标准；技能的类别定义和重定向列表是权威定义，不通过计算工时来测试。
