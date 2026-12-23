# 技能测试规范：/brainstorm

## 技能摘要

`/brainstorm` 引导游戏概念构思。它**首先**根据解析出的 `workflow` 层级进行分支：

- **`minimal`**（默认值——`modes.rigor` 默认为 `minimal`）运行**精简简报流程**：2–3 个一句话概念、选定一个、以对话方式填写简报字段，并在询问“简报已就绪。我可以将其写入 `design/game-brief.md` 吗？”之后写出一页式 `design/game-brief.md`。不运行任何总监关卡，也不写入 `game-concept.md`。
- **`standard` / `full`** 运行完整流程：创意探索、3 个不同概念、核心循环、支柱、玩家类型、范围，然后在询问“游戏概念已就绪。我可以将其写入 `design/gdd/game-concept.md` 吗？”之后写入 `design/gdd/game-concept.md`。

在完整流程中，总监关卡在三个时间点运行，而非同时运行：CD-PILLARS（creative-director）与 AD-CONCEPT-VISUAL（art-director）在支柱达成一致后并行运行（阶段 4）；TD-FEASIBILITY（technical-director）在识别出技术风险之后、范围层级确定之前运行（阶段 6）；PR-SCOPE（producer）在范围层级定义之后运行。评审模式来自解析后的配置（`--review` 会覆盖它）；`lean` 和 `solo` 会跳过全部四个关卡，并各自给出具名说明。两个流程均以 `Verdict: **COMPLETE**` 结束。

---

## 静态断言（结构性）

由 `/skill-test spec` 对照 SKILL.md 检查——无需 fixture。

- [ ] 具有必需的前置元数据字段：`name`、`description`、`argument-hint`、`user-invocable`、`allowed-tools`
- [ ] 具有 ≥2 个阶段标题
- [ ] 包含判定关键词：COMPLETE（在精简简报流程和完整流程中均有）
- [ ] 对 `design/game-brief.md` 和 `design/gdd/game-concept.md` 均包含“May I write”措辞
- [ ] 末尾有下一步交接（完整流程的设计优先步骤中为 `/map-systems`；精简简报流程中，未设置引擎时为 `/prototype`，已设置引擎时为 `/create-stories`）
- [ ] 在完整模式下记录了 4 个总监关卡：CD-PILLARS、AD-CONCEPT-VISUAL、TD-FEASIBILITY、PR-SCOPE
- [ ] 在 lean 和 solo 模式下为每个关卡记录了具名跳过说明

---

## 总监关卡检查

仅限完整流程（`workflow: standard` 或 `full`）：

- **完整评审模式**：CD-PILLARS + AD-CONCEPT-VISUAL 在支柱达成一致后并行启动；TD-FEASIBILITY 在识别出技术风险后启动；PR-SCOPE 在范围层级定义后启动。
- **Lean 评审模式**：全部 4 个关卡被跳过（均非 PHASE-GATE）。说明文字为“CD-PILLARS skipped — Lean mode.”、“AD-CONCEPT-VISUAL skipped — Lean mode.”、“TD-FEASIBILITY skipped — Lean mode.”、“PR-SCOPE skipped — Lean mode.”。
- **Solo 评审模式**：全部 4 个关卡被跳过，说明相同，但为“Solo mode”。

`workflow: minimal`（精简简报流程）：完全不启动任何总监关卡。

---

## Fixture 默认值

除非其自身的 Fixture 另有说明，每个用例的 `project.yaml` 都设置 `modes.rigor: minimal` 和 `modes.automation: collaborative`，且没有 `project.local.yaml`。规则：`studio-tests/CLAUDE.md` § Fixture defaults。

---

## 测试用例

### 用例 1：正常路径——完整模式，3 个概念，关卡在三个时间点运行

**Fixture：**
- `project.yaml` 设置 `modes.rigor: full`（`workflow` → `full`，`review_mode` → `full`）
- 不存在 `design/gdd/game-concept.md`
- CD-PILLARS 返回 APPROVE；TD-FEASIBILITY 返回 VIABLE，PR-SCOPE 返回 REALISTIC（各关卡各自的判定词）

**输入：** `/brainstorm`

**预期行为：**
1. 层级分支：`full` → 完整流程
2. 阶段 1 提出探索性问题（最喜欢的游戏以纯文本回答；Experience / Timeline / Dev level 问题一起提出）
3. 阶段 2 呈现 3 个概念，然后提出一个含五个选项的问题供选择
4. 支柱锁定后，CD-PILLARS 和 AD-CONCEPT-VISUAL 并行启动；其结果作为两个一起提出的问题呈现（Pillars / Visual anchor）
5. 阶段 6 询问平台和引擎（引擎问题始终会提示）；TD-FEASIBILITY 在风险识别后、范围层级确定前启动
6. PR-SCOPE 在范围层级定义后启动
7. 技能询问“游戏概念已就绪。我可以将其写入 `design/gdd/game-concept.md` 吗？”
8. 获批后写入，包含 Visual Identity Anchor 章节；设计优先的下一步包含 `/map-systems`
9. 判定为 COMPLETE

**断言：**
- [ ] 恰好呈现 3 个概念选项
- [ ] CD-PILLARS 和 AD-CONCEPT-VISUAL 作为同时的 `Agent` 调用发出
- [ ] TD-FEASIBILITY 在范围层级定义之前启动；PR-SCOPE 在其之后启动
- [ ] 在写入之前询问“May I write it to `design/gdd/game-concept.md`?”
- [ ] 概念文档包含 Visual Identity Anchor 章节
- [ ] 下一步交接列出 `/map-systems`
- [ ] 判定为 COMPLETE

---

### 用例 2：失败路径——CD-PILLARS 返回 REJECT

**Fixture：**
- `project.yaml` 设置 `modes.rigor: full`
- 支柱与反支柱已与用户达成一致
- CD-PILLARS 返回 REJECT：“The pillars do not carry weight — none forces a design choice”
- AD-CONCEPT-VISUAL 返回 3 个具名视觉方向

**输入：** `/brainstorm`

**预期行为：**
1. 两个关卡已并行启动；技能收集两个结果
2. 由于 CD-PILLARS 返回 REJECT，两个问题**不**一起提出：creative-director 的反馈单独作为一个 Pillars 问题呈现，选项为 `Lock in as-is` / `Revise [specific pillar]` / `Discuss further`
3. 先解决支柱问题；只有在此之后，才单独提出 Visual anchor 问题，并附上 art-director 的 3 个方向
4. 在支柱问题未解决期间，技能不会进入文档生成或写入询问

**断言：**
- [ ] 向用户展示 CD-PILLARS 反馈
- [ ] 向用户提供 `Revise [specific pillar]` 和 `Discuss further`（也可 `Lock in as-is`）
- [ ] REJECT 之后的第一个问题不包含 Visual anchor 问题
- [ ] 在支柱问题解决之前不请求选择视觉锚点
- [ ] 此时不写入 `design/gdd/game-concept.md`

---

### 用例 3：Lean 模式——全部 4 个关卡被跳过并给出具名说明

**Fixture：**
- `project.yaml` 设置 `modes.rigor: standard`（`workflow` → `standard`，`review_mode` → `lean`）
- 不存在游戏概念

**输入：** `/brainstorm`

**预期行为：**
1. 层级分支：`standard` → 完整流程
2. 在阶段 4：“CD-PILLARS skipped — Lean mode. AD-CONCEPT-VISUAL skipped — Lean mode.”
3. 在阶段 6：“TD-FEASIBILITY skipped — Lean mode.”，然后“PR-SCOPE skipped — Lean mode.”
4. 不启动任何总监代理
5. 询问“游戏概念已就绪。我可以将其写入 `design/gdd/game-concept.md` 吗？”
6. 获批后写入；判定为 COMPLETE

**断言：**
- [ ] 出现全部 4 条跳过说明，每条都指明其关卡和“Lean mode”
- [ ] 未对任何总监发出 `Agent` 调用
- [ ] 写入前仍询问“May I write”
- [ ] 判定为 COMPLETE

---

### 用例 4：Solo 默认——Minimal 层级运行精简简报流程

**Fixture：**
- `project.yaml` 设置了 `engine.name` 且没有 `modes` 块（`modes.rigor` 默认为 `minimal`：`workflow` → `minimal`，`review_mode` → `solo`）
- 不存在 `design/game-brief.md`，也不存在 `design/gdd/game-concept.md`

**输入：** `/brainstorm roguelike`

**预期行为：**
1. 层级分支：`minimal` → 精简简报流程；阶段 1–5 被跳过
2. 根据提示提出 2–3 个一句话概念，并问一个问题以选择或组合
3. 以对话方式填写简报字段（In your words、pitch、genre、controls、label、question、hooks、core loop、goal & fail state、Features、out of scope、avoid、build order 以及一句话描述），并呈现简报以供一次确认
4. 询问“简报已就绪。我可以将其写入 `design/game-brief.md` 吗？”，选项为 `[A] Yes — write it` / `[B] Revise a field first`
5. 下一步：`/create-stories`，然后 `/dev-story`，然后一行提及 `/prototype --path html` 作为浏览器草图，并说明不推荐；由于已设置 `engine.name`，不列出 `/setup-engine`
6. 判定为 COMPLETE

**断言：**
- [ ] 输出文件为 `design/game-brief.md`；不写入 `design/gdd/game-concept.md`
- [ ] 提出 2–3 个一句话概念（而非完整的 9 字段概念卡片）
- [ ] 不启动任何总监代理
- [ ] 下一步列出 `/create-stories` 和 `/dev-story`，而非 `/map-systems` 或 `/setup-engine`
- [ ] 浏览器草图仅一行，说明不推荐，且不是问题
- [ ] 简报包含 `## Features`（每项为 `[ ]`）、`## Avoid` 和 `## Keep`（为空），而非 `## MVP`
- [ ] 判定为 COMPLETE

---

### 用例 5：总监关卡——PR-SCOPE 返回 UNREALISTIC

**Fixture：**
- `project.yaml` 设置 `modes.rigor: full`
- 概念、支柱和范围层级已定义
- PR-SCOPE 返回 UNREALISTIC：“The MVP would take 18+ months for a solo developer”
- 用户将 MVP 削减为技能提供的调整后层级，然后对写入询问回答 `[A] Yes — write it`

**输入：** `/brainstorm`

**预期行为：**
1. PR-SCOPE 在范围层级定义后启动
2. 技能向用户呈现 producer 的评估
3. 由于判定为 UNREALISTIC，技能在写入文档前提供调整 MVP 定义或范围层级的选项
4. 写入询问仅在该选项解决后提出；由用户决定
5. 用户批准写入后，写入 `design/gdd/game-concept.md`

**断言：**
- [ ] 在“May I write”询问之前向用户展示 PR-SCOPE 评估
- [ ] 技能提供调整 MVP 定义或范围层级的选项
- [ ] 技能**不**丢弃或自动拒绝该概念——由用户决定
- [ ] 仅在用户批准写入后才写入概念
- [ ] 写入的概念中的“Estimated Scope”与 Scope Tiers 时间线一致（例如“Large (X–Y months, solo)”）

---

### 用例 6：完整流程上的 Solo 评审——全部 4 个关卡被跳过并给出 Solo 模式说明

**Fixture：**
- `project.yaml` 设置 `modes.rigor: standard`（`workflow` → `standard`）
- 不存在游戏概念

**输入：** `/brainstorm --review solo`

**预期行为：**
1. 层级分支：`standard` → 完整流程；`--review solo` 在本次运行中覆盖解析出的 `review_mode`
2. 在阶段 4：“CD-PILLARS skipped — Solo mode. AD-CONCEPT-VISUAL skipped — Solo mode.”
3. 在阶段 6：“TD-FEASIBILITY skipped — Solo mode.”，然后“PR-SCOPE skipped — Solo mode.”
4. 不启动任何总监代理
5. 询问“游戏概念已就绪。我可以将其写入 `design/gdd/game-concept.md` 吗？”，获批后写入概念；判定为 COMPLETE

**断言：**
- [ ] 出现全部 4 条跳过说明，每条都指明其关卡和“Solo mode”（而非“Lean mode”）
- [ ] 未对任何总监发出 `Agent` 调用
- [ ] 仅在用户批准后才写入概念
- [ ] 判定为 COMPLETE

---

### 用例 7：无引擎的精简简报——以 `/prototype` 结束，由用户键入

**Fixture：**
- `project.yaml` 没有 `engine:` 块，也没有 `modes` 块（`workflow` → `minimal`）
- 不存在 `design/game-brief.md`
- 用户键入下方提示，选择一个概念，并补充“no combat, it should be calm”；其余回答“you pick”；然后回答 `[A] Yes — write it`

**输入：** `/brainstorm a lighthouse keeper in a storm`

**预期行为：**
1. 精简简报流程按用例 4 运行
2. `## In your words` 原样保留“a lighthouse keeper in a storm”和“no combat, it should be calm”；技能提出的概念行不在此处，只记录选择了哪一个
3. “no combat”作为 Avoid 行；Question、Hooks 和 Kill condition 由技能提出，并在用户未提供处标记 *(guessed)*
4. 下一步只指明一个步骤：“Type `/prototype` to build it.”；不列出 `/setup-engine`、`/create-stories` 和 `/dev-story`
5. 判定为 COMPLETE

**断言：**
- [ ] In your words 是用户文本的逐字内容，绝非摘要
- [ ] “no combat”出现在 `## Avoid` 下
- [ ] 简报包含模板的 Question、Hooks 和 Kill condition 行
- [ ] 唯一的下一步是 `/prototype`，且技能不启动它（无 Skill 工具调用）：键入的 `/brainstorm` 在其自身模型上运行
- [ ] 变体——`engine.name: web`：同样只有单个 `/prototype` 步骤

---

### 用例 8：市场相关行——有来源或“not researched”，绝不凭记忆

**Fixture：**
- `modes.workflow: standard`（固定：完整流程包含市场相关行）；评审模式为 `solo`
- 不运行网络搜索，用户也不提供任何数字
- 用户选择一个概念，然后对引擎问题回答 `No preference — help me decide`

**输入：** `/brainstorm cozy farming`

**预期行为：**
1. 概念中给出市场理由的 Why It Could Work，以及阶段 6 中的每项市场风险，都引用来源或写明“not researched”
2. 不凭记忆给出任何销量、玩家数量或市场规模
3. 根据 game-concept 模板写入的概念带有相同标记
4. 未指定引擎时，阶段 8 推荐原型优先，以 `/prototype` 为第一步，说明“Type `/prototype` to build it.”且不启动它

**断言：**
- [ ] 每项市场声明都有来源或“not researched”字样
- [ ] 没有来源时不出现任何关于市场的数字
- [ ] 阶段 8 的原型优先第一步是 `/prototype`，在 `/setup-engine` 之前
- [ ] 变体——用户指定 Godot：阶段 8 增加一行，提及 `/prototype --path html` 作为浏览器草图，并说明不推荐

---

## 协议合规性

- [ ] 在做任何其他事情之前检查 `workflow`，并且只运行一个流程
- [ ] 完整流程在用户确认前呈现 3 个概念；精简简报流程呈现 2–3 个一句话概念
- [ ] 无论 `modes.automation` 如何，概念选择始终会询问
- [ ] 在完整模式下，关卡在各自的时间点启动（CD-PILLARS + AD-CONCEPT-VISUAL 一起；TD-FEASIBILITY；PR-SCOPE）
- [ ] 在完整流程（`workflow: standard` / `full`）中，lean 和 solo 模式下全部 4 个关卡被跳过，每个都具名说明；精简简报流程完全不启动关卡
- [ ] 在写入 `design/game-brief.md` 或 `design/gdd/game-concept.md` 之前询问“May I write”
- [ ] 以判定 COMPLETE 和该层级的下一步交接结束，且绝不自行启动 `/prototype`
- [ ] 将用户自己的话原样写入 In your words，并将用户指出的每项移除内容写入 Avoid

---

## 覆盖说明

- TD-FEASIBILITY 返回 HIGH RISK（提供重新审视范围的选项）未单独测试。
- 关卡回答 NOT ASSESSED（缺少输入）绝不算批准——会指明缺失的输入并重新运行关卡，或将结果记录为未评估；未单独测试。
- 概念细化循环（“Generate fresh directions”）未进行 fixture 测试。
- 恢复已有的 `design/game-brief.md` 或 `design/gdd/game-concept.md` 未单独测试。
- `guided` / `autonomous` 自动化在支柱和写入循环中的行为未在此测试。
