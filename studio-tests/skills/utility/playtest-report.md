# 技能测试规范：/playtest-report

## 技能摘要

`/playtest-report` 有两种模式。`new` 输出一份空白的试玩报告模板，并以判定 COMPLETE 结束，不保存任何内容；`analyze [path]` 从文件中读取原始笔记，交叉引用设计文档，用结构化的发现填充模板，并标记与设计意图相冲突的观察结果。缺陷（崩溃、帧率下降）归入 Bugs Encountered 表格，而不是 Gameplay Flow → Pain points 之下。模板包含以下章节：Session Info、Test Focus、First Impressions、Gameplay Flow（哪些地方做得好、痛点、困惑、惊喜）、Bugs Encountered、Feature-Specific Feedback、Quantitative Data、Overall Assessment 和 Top 3 Priorities。

发现结果被归入四个类别并分别路由：设计变更交给 `/propagate-design-change [path]`，平衡性调整交给 `/balance-check [system]`，缺陷交给 `/bug-report`，打磨项交给 `production/` 待办清单。在 `full` 评审模式下，技能会为门禁 **CD-PLAYTEST** 启动 `creative-director`；在 `lean` 和 `solo` 模式下则跳过该门禁并附上说明。随后它会询问"May I write this playtest report to `production/qa/playtests/playtest-[date]-[tester].md`?"。判定为 **COMPLETE**。

---

## 静态断言（结构性）

由 `/skill-test spec` 对照 SKILL.md 检查——无需夹具。

- [ ] 具有必需的前置元数据字段：`name`、`description`、`argument-hint`、`user-invocable`、`allowed-tools`
- [ ] 具有 ≥2 个阶段标题
- [ ] 包含判定关键词：COMPLETE
- [ ] 在写入报告之前包含"May I write"协作协议用语
- [ ] 具有下一步交接（设计变更后为 `/design-review`，缺陷修复后为 `/bug-triage`）

---

## 总监门禁检查

- **Full 模式**：CD-PLAYTEST —— `creative-director` 对照游戏支柱与核心幻想评审报告（APPROVE / CONCERNS / REJECT，或在缺少输入时为 NOT ASSESSED），在发现结果完成分类之后、报告保存之前进行
- **Lean 模式**：跳过 CD-PLAYTEST（非 PHASE-GATE）；说明"CD-PLAYTEST skipped — Lean mode."
- **Solo 模式**：跳过 CD-PLAYTEST；说明"CD-PLAYTEST skipped — Solo mode."

---

## 夹具默认值

除非某个用例自身的 Fixture 另有说明，否则每个用例的 `project.yaml` 都设置 `modes.rigor: minimal` 和 `modes.automation: collaborative`，且没有 `project.local.yaml`。规则：`studio-tests/CLAUDE.md` § Fixture defaults。

---

## 测试用例

### 用例 1：正常路径 —— 分析笔记，发现结果按类别路由

**Fixture：**
- `production/qa/notes/session-01.md` 保存一名测试者的笔记："framerate drops every time the forest area loads"、"I could not work out how to open the first door" 和 "the second boss hits far too hard"
- `design/gdd/` 保存教程和战斗 GDD；教程 GDD 说明第一扇门用于教授交互键
- 评审模式：`solo`

**输入：** `/playtest-report analyze production/qa/notes/session-01.md`

**预期行为：**
1. 技能读取笔记并交叉引用设计文档
2. 技能填充模板；帧率下降归入 Bugs Encountered 表格
3. 阶段 3 以四个类别呈现发现结果：门的困惑作为设计变更，Boss 伤害作为平衡性调整，帧率下降作为缺陷
4. 路由：对教程 GDD 使用 `/propagate-design-change`，对战斗使用 `/balance-check`，对帧率下降使用 `/bug-report`
5. 技能注明"CD-PLAYTEST skipped — Solo mode."并询问"May I write this playtest report to `production/qa/playtests/playtest-[date]-[tester].md`?"
6. 获得批准后写入文件；判定为 COMPLETE

**断言：**
- [ ] 帧率下降出现在 Bugs Encountered 表格中，而不是 Gameplay Flow 之下
- [ ] 发现结果以四个类别呈现（设计、平衡、缺陷、打磨）
- [ ] 每个类别都路由到其指定的技能（`/propagate-design-change`、`/balance-check`、`/bug-report`）
- [ ] "May I write"在写入之前指明 `production/qa/playtests/playtest-[date]-[tester].md`
- [ ] 判定为 COMPLETE

---

### 用例 2：New 模式 —— 输出空白模板

**Fixture：**
- 任意项目状态

**输入：** `/playtest-report new`

**预期行为：**
1. 技能选择 `new` 模式
2. 技能输出空白模板，包含所有章节标题及其未填充的方括号占位符
3. 不读取任何笔记文件，也不编造任何发现结果
4. 该模式在输出模板后结束：无路由、无总监门禁、无保存询问，判定为 COMPLETE —— 输出空白模板；未保存任何内容

**断言：**
- [ ] 输出包含标题 Session Info、Test Focus、First Impressions、Gameplay Flow、Bugs Encountered、Feature-Specific Feedback、Quantitative Data、Overall Assessment 和 Top 3 Priorities
- [ ] 占位符（例如 `[Date]`、`[Name/ID]`）保持未填充
- [ ] 不读取任何笔记文件，也不编造任何发现结果
- [ ] 无"May I write"询问，也不写入任何文件
- [ ] 判定为 COMPLETE

---

### 用例 3：观察结果与设计意图冲突

**Fixture：**
- `design/gdd/crafting.md` 说明制作是玩家每次游玩都会参与的核心循环
- `production/qa/notes/session-02.md` 记录测试者在 40 分钟内从未打开过制作菜单
- 评审模式：`solo`

**输入：** `/playtest-report analyze production/qa/notes/session-02.md`

**预期行为：**
1. 技能读取笔记并交叉引用 `design/gdd/crafting.md`
2. 技能将该观察结果标记为与设计意图冲突
3. 阶段 3 将其归入"Design changes needed"类别
4. 路由指明对 `design/gdd/crafting.md` 使用 `/propagate-design-change`
5. 在"May I write"询问之后保存报告；判定为 COMPLETE

**断言：**
- [ ] 制作相关的观察结果被明确标记为与 GDD 的意图冲突
- [ ] 它被归类为设计变更，而不是打磨项
- [ ] 建议对受影响的 GDD 使用 `/propagate-design-change`
- [ ] 写入后判定为 COMPLETE

---

### 用例 4：边界情况 —— Full 评审模式下无可用支柱

**Fixture：**
- 评审模式：`full`
- `design/gdd/game-concept.md` 和 `design/game-brief.md` 均不存在
- `production/qa/notes/session-03.md` 保存试玩笔记

**输入：** `/playtest-report analyze production/qa/notes/session-03.md`

**预期行为：**
1. 技能对发现结果进行结构化整理和分类
2. 技能为 CD-PLAYTEST 启动 `creative-director`，传入报告内容和正在验证的假设
3. 由于两个支柱来源都不存在，提示中写明"No pillars available — assess against the hypothesis alone."，而不是省略支柱
4. 总监的评估在保存询问之前呈现

**断言：**
- [ ] CD-PLAYTEST 被启动（评审模式为 `full`）
- [ ] 门禁提示说明没有可用支柱，而不是静默地不传入任何支柱
- [ ] 技能不编造支柱
- [ ] 评估在"May I write"之前显示

---

### 用例 5：总监门禁 —— 按评审模式执行 CD-PLAYTEST

**Fixture：**
- `design/gdd/game-concept.md` 存在并包含支柱
- `production/qa/notes/session-04.md` 保存试玩笔记
- 运行三次：`--review full`、`--review lean`、`--review solo`
- 在 full 运行中，`creative-director` 返回 CONCERNS

**输入：** `/playtest-report analyze production/qa/notes/session-04.md --review [mode]`

**预期行为：**
1. Full：在阶段 3 分类之后，为 CD-PLAYTEST 启动 `creative-director`，传入报告内容、来自 `game-concept.md` 的支柱以及假设；呈现其 CONCERNS 评估，并在报告中添加 `## Creative Director Assessment` 章节
2. Lean：不启动总监；说明"CD-PLAYTEST skipped — Lean mode."
3. Solo：不启动总监；说明"CD-PLAYTEST skipped — Solo mode."
4. 三次运行随后都询问"May I write"，并以判定 COMPLETE 结束

**断言：**
- [ ] 在 full 模式下，CD-PLAYTEST 在报告保存之前启动 `creative-director`
- [ ] 在 CONCERNS 时，报告新增 `## Creative Director Assessment` 章节，包含判定和反馈
- [ ] 在 lean 模式下，跳过说明指明 CD-PLAYTEST 和 Lean mode
- [ ] 在 solo 模式下，跳过说明指明 CD-PLAYTEST 和 Solo mode
- [ ] 任何模式下都不启动其他总监门禁

---

## 协议合规性

- [ ] `analyze` 在填充模板之前读取笔记文件并交叉引用设计文档
- [ ] 发现结果被归类为设计 / 平衡 / 缺陷 / 打磨，并路由到指定的后续动作
- [ ] 在启动 CD-PLAYTEST 之前应用评审模式，并在跳过时打印跳过说明
- [ ] 在询问是否保存之前呈现总监的评估（full 模式）
- [ ] 在写入之前询问"May I write this playtest report to `production/qa/playtests/playtest-[date]-[tester].md`?"
- [ ] 以判定 COMPLETE 和后续步骤（`/design-review`、`/bug-triage`）结束

---

## 覆盖说明

- CD-PLAYTEST 的 REJECT 判定遵循与 CONCERNS 相同的路径（添加评估章节），不单独测试；APPROVE 仅添加一条批准说明。NOT ASSESSED（总监缺少输入）会添加该章节并指明缺失内容，且绝不会被解读为批准；不单独测试。
- 在 `modes.workflow: minimal` 下，由 `design/game-brief.md` 取代 `game-concept.md`，而 brief 没有支柱：其一句话推介和"Who it's for / what they feel"一行会代替支柱传入；不单独测试。
- 视频或截图附件不测试；报告仅为文本。
