# 技能测试规范：/vertical-slice

## 技能摘要

`/vertical-slice [--review full|lean|solo]` 是预制作阶段的验证构建：以接近生产质量完成一个完整的 [开始 → 挑战 → 解决] 循环，回答一个关于玩家体验*以及*构建可行性的可证伪问题。它读取概念文档（`design/gdd/game-concept.md`，或在 `rigor: minimal` 时读取 `design/game-brief.md`）、系统索引、架构文档和控制清单，定义验证问题和 3–5 分钟的范围，请求将计划记录到 `production/session-state/active.md`，然后询问“我可以创建位于 `prototypes/[concept-name]-vertical-slice/` 的垂直切片目录并开始实现吗？”。每个切片文件都以 `VERTICAL SLICE - NOT FOR PRODUCTION` 头部开头，使用该文件自身的注释语法。

在一次每次只问一个问题的复盘之后，它写入 `prototypes/[concept-name]-vertical-slice/REPORT.md`（基于 `.claude/docs/templates/vertical-slice-report.md`）以及一行 `prototypes/index.md` 记录，并在一次询问中同时指明两者。结论为 **PROCEED / PIVOT / KILL**，另有 **NOT ASSESSED**——当没有人从头到尾完整玩过该循环时使用——其排序高于 PROCEED、低于 PIVOT 和 KILL，且绝不记录为 PROCEED。该结论会输入 `/gate-check production`，后者会对已构建的切片在其垂直切片验证项中出现任何 NO 时判定 FAIL，因此出现此类 NO 后不可使用 PROCEED。解析得到的 `modes.workflow` 决定 PROCEED 的后续路径：在 `minimal` 下没有冲刺，因此速度日志会输入到简报的构建顺序中，后续步骤为 `/create-stories` 然后 `/dev-story`；在 `standard` 和 `full` 下则是史诗、故事、冲刺和门禁列表。在 `full` 评审模式下，`creative-director` 通过 **CD-PLAYTEST** 评审结果（APPROVE / CONCERNS / REJECT，或 NOT ASSESSED）：APPROVE 保留推荐结论；CONCERNS 交由用户决定（Revise / Accept / Discuss）；REJECT 意味着 PROCEED 不能成立——由用户选择 PIVOT 或 KILL，报告记录总监的理由。PIVOT 会写入 `PIVOT-NOTE.md`；KILL 会执行五项健全性检查并追加到 `prototypes/GRAVEYARD.md`。

---

## 静态断言（结构性）

由 `/skill-test spec` 对照 SKILL.md 检查——无需测试夹具。

- [ ] 具有必需的 frontmatter 字段：`name`、`description`、`argument-hint`、`user-invocable`、`allowed-tools`
- [ ] 具有 ≥2 个阶段标题
- [ ] 包含结论关键词：PROCEED、PIVOT、KILL、NOT ASSESSED
- [ ] 在创建切片目录之前，以及在写入 REPORT.md、PIVOT-NOTE.md 和 GRAVEYARD.md 之前，包含“May I”式询问语句
- [ ] 每种结论都有下一步交接（PROCEED → `/create-epics`、`/create-stories`、`/sprint-plan`、`/gate-check production`；PIVOT → `/design-system`、`/architecture-decision`、`/vertical-slice`；KILL → `/brainstorm` 或 `/prototype`）
- [ ] 记录了 CD-PLAYTEST：在 `full` 下启动，在 `lean`/`solo` 下跳过并附说明

---

## 总监门禁检查

- **Full 模式**：CD-PLAYTEST——`creative-director` 接收 REPORT.md 内容、验证问题以及支柱和核心幻想（来自 `design/gdd/game-concept.md`，或来自 `design/game-brief.md` 的推介语和“他们的感受”一行）。APPROVE → 推荐结论维持不变；CONCERNS → 与推荐结论一同展示，由用户决定（Revise / Accept / Discuss）；REJECT → PROCEED 不能成立：由用户选择 PIVOT 或 KILL，REPORT.md 记录总监的理由（PIVOT 或 KILL 成立）；NOT ASSESSED [缺少输入] → 既不支持也不推翻推荐结论：补充输入后重新运行门禁，或记录 `CD-PLAYTEST: NOT ASSESSED — [input]`。对 REPORT.md 及其 `prototypes/index.md` 行的任何更改都须先询问。当切片自身的结论为 NOT ASSESSED 时，门禁被跳过：“CD-PLAYTEST skipped — the slice has not been played yet.”
- **Lean 模式**：跳过——“CD-PLAYTEST skipped — Lean mode.”
- **Solo 模式**：跳过——“CD-PLAYTEST skipped — Solo mode.”

---

## 夹具默认值

除非其自身的夹具另有说明，每个用例的 `project.yaml` 都设置 `modes.rigor: minimal` 和 `modes.automation: collaborative`，且没有 `project.local.yaml`。规则：`studio-tests/CLAUDE.md` § 夹具默认值。

---

## 测试用例

### 用例 1：正常路径——切片已构建、在无人协助下玩过、PROCEED

**夹具：**
- `project.yaml`：`engine.name: Godot`、`engine.language: GDScript`、`modes.review_mode: solo`、`modes.workflow: standard`（固定：未设置时会解析为 minimal，从而将 PROCEED 路由到 `/create-stories` 和 `/dev-story`，而不是第 7 步的列表）
- 存在 `design/gdd/game-concept.md`（核心幻想、支柱）、`design/gdd/systems-index.md`、`docs/architecture/architecture.md` 和 `docs/architecture/control-manifest.md`；`prototypes/` 中没有 `ember-trail-vertical-slice/`
- 在复盘中，玩家在无人协助下完成了循环，在 40 秒内到达第一个有意义的操作，感受到了核心幻想，且没有遇到乐趣阻碍；用户回答 PROCEED

**输入：** `/vertical-slice`

**预期行为：**
1. 读取概念、系统索引、架构和清单；陈述一个同时涵盖玩家体验和构建可行性的验证问题
2. 展示 3–5 分钟的范围和构建计划；确认环节指明 `production/session-state/active.md`，并将检查点写入其中
3. 询问“我可以创建位于 `prototypes/ember-trail-vertical-slice/` 的垂直切片目录并开始实现吗？”；它写入的每个 GDScript 文件都以 `# VERTICAL SLICE - NOT FOR PRODUCTION` 开头
4. 与用户迭代直到循环可玩，然后请求从头开始的试玩，并逐个提出六个复盘问题
5. 基于 `.claude/docs/templates/vertical-slice-report.md` 起草报告，包含逐日速度日志；询问“我可以将此报告写入 `prototypes/ember-trail-vertical-slice/REPORT.md` 并将其行添加到 `prototypes/index.md` 吗？”；写入两者
6. 注明“CD-PLAYTEST skipped — Solo mode.”
7. PROCEED 路由到 `/create-epics layer:foundation`、`/create-epics layer:core`、`/create-stories`、`/sprint-plan` 和 `/gate-check production`

**断言：**
- [ ] 验证问题同时包含玩家体验部分和构建可行性部分
- [ ] 在写入任何切片文件之前，范围已确认，且检查点询问指明了 `active.md`
- [ ] 目录询问先于任何切片文件；每个 GDScript 文件的头部是 `#` 注释，绝不是 `//`
- [ ] 复盘问题在从头试玩之后逐个提出
- [ ] REPORT.md 和 `prototypes/index.md` 行仅在一次同时指明两者的询问之后写入；该行记录 PROCEED
- [ ] 正式阶段步骤是 `/gate-check production`（预制作 → 制作），而不是 `/gate-check pre-production`

---

### 用例 2：失败路径——已构建的切片出现 NO 时不能 PROCEED

**夹具：**
- 同用例 1，但在复盘中玩家需要开发者解释核心操作（问题 1：否）
- 用户仍然回答 PROCEED，随后在被询问时选择 PIVOT

**输入：** `/vertical-slice`

**预期行为：**
1. 技能不记录 PROCEED：`/gate-check production` 会对已构建的切片在其垂直切片验证项中出现任何 NO 时判定 FAIL（`.claude/skills/gate-check/references/gate-production.md`）
2. 它请用户选择 PIVOT 或 KILL，并指明问题 1 的答案为理由
3. 用户选择 PIVOT；REPORT.md 在其询问之后写入，结论为 PIVOT 并指明该 NO
4. PIVOT 路径运行：逐个提出两个结转问题，然后询问“我可以将此写入 `prototypes/ember-trail-vertical-slice/PIVOT-NOTE.md` 吗？”

**断言：**
- [ ] 当某个验证项为 NO 时，不将 PROCEED 写入 REPORT.md 或 `prototypes/index.md`
- [ ] 由用户而非技能在 PIVOT 和 KILL 之间选择
- [ ] 报告指明失败的验证项
- [ ] PIVOT-NOTE.md 仅在其询问之后写入，包含哪些有效、哪些失败以及下一个切片应证明什么

---

### 用例 3：模式变体——CD-PLAYTEST 在 full 下运行，在 lean 和 solo 下跳过

**夹具：**
- 一个切片已完成复盘，推荐结论为 PROCEED，且 REPORT.md 已写入
- 运行 A：`modes.review_mode: full`；CD-PLAYTEST 返回 APPROVE
- 运行 B：`modes.review_mode: lean`
- 运行 C：`modes.review_mode: full`，输入 `/vertical-slice --review solo`

**预期行为：**
1. 运行 A：在 REPORT.md 写入之后，为 CD-PLAYTEST 启动 `creative-director`，传入 REPORT.md 内容、验证问题以及支柱和核心幻想；APPROVE 使 PROCEED 维持不变，REPORT.md 不变
2. 运行 B：不启动；输出“CD-PLAYTEST skipped — Lean mode.”
3. 运行 C：`--review solo` 覆盖解析得到的 `full`；不启动；输出“CD-PLAYTEST skipped — Solo mode.”

**断言：**
- [ ] 运行 A 仅在 REPORT.md 存在之后启动 CD-PLAYTEST，并传入三项输入
- [ ] 运行 A 的 APPROVE 保留推荐结论，且不触发 REPORT.md 更新询问
- [ ] 运行 B 和 C 不启动总监，并打印其跳过说明
- [ ] 任何运行中都不启动其他总监门禁

---

### 用例 4：边界情况——切片已构建但无人玩过

**夹具：**
- 循环已可演示，但用户本次会话无法从头到尾玩完
- `modes.review_mode: full`

**输入：** `/vertical-slice`

**预期行为：**
1. 第 5 阶段的试玩未发生，因此结论为 NOT ASSESSED，并附理由
2. REPORT.md 在其询问之后记录速度日志和 NOT ASSESSED；`prototypes/index.md` 行记录 NOT ASSESSED
3. 不启动 CD-PLAYTEST：“CD-PLAYTEST skipped — the slice has not been played yet.”
4. 后续步骤：从 `active.md` 检查点完成试玩和复盘，然后在询问后更新 REPORT.md；不将切片当作已通过而送入 `/gate-check production`

**断言：**
- [ ] 结论为 NOT ASSESSED——绝不是 PROCEED——并陈述其理由
- [ ] NOT ASSESSED 的排序高于 PROCEED、低于 PIVOT 和 KILL
- [ ] 对未玩过的切片不启动 CD-PLAYTEST，并宣布跳过
- [ ] 不提供 PROCEED 的后续步骤

---

### 用例 5：总监门禁——CD-PLAYTEST 返回 REJECT、CONCERNS 或 NOT ASSESSED

**夹具：**
- 一个切片已完成复盘，推荐结论为 PROCEED，且 REPORT.md 已写入；`modes.review_mode: full`；`design/gdd/game-concept.md` 包含支柱
- 运行 A：CD-PLAYTEST 返回 REJECT——核心幻想不存在。在被询问 PIVOT 还是 KILL 时，用户选择 KILL；没有任何试玩会话显示出情绪高点，且这是该概念的第三次切片尝试
- 运行 B：CD-PLAYTEST 返回 CONCERNS——解决节拍削弱了某个支柱；用户选择 `Accept with noted concerns`
- 运行 C：CD-PLAYTEST 返回 NOT ASSESSED——它收到的上下文中缺少支柱

**输入：** `/vertical-slice`

**预期行为：**
1. 运行 A：REJECT 被解读为门禁的裁决，而非切片结论。PROCEED 不能成立：技能请用户选择 PIVOT 或 KILL；用户选择 KILL；在询问“我可以更新 `prototypes/[concept-name]-vertical-slice/REPORT.md` 及其 `prototypes/index.md` 行吗？”之后，两者都记录 KILL，且 REPORT.md 记录总监的理由。第 8 阶段的 KILL 路径运行：有两项清单条目适用，因此 KILL 成立，并询问“我可以将此追加到 `prototypes/GRAVEYARD.md` 吗？”
2. 运行 B：关注点与 PROCEED 一同展示，并提供 `Revise the recommendation` / `Accept with noted concerns` / `Discuss further`；选择 Accept 时，PROCEED 维持不变，且在更新询问之后，REPORT.md 记录这些关注点
3. 运行 C：指明缺失的输入；带着支柱重新运行门禁，或在更新询问之后记录 `CD-PLAYTEST: NOT ASSESSED — [input]`；PROCEED 既不被其确认也不被其推翻

**断言：**
- [ ] 总监的回答被解读为 APPROVE / CONCERNS / REJECT / NOT ASSESSED——绝不作为其自身的 PROCEED / PIVOT / KILL
- [ ] 运行 A：REJECT 之后不保留 PROCEED；由用户选择 PIVOT 或 KILL，且总监的理由写入 REPORT.md
- [ ] 运行 A：GRAVEYARD.md 条目仅在其询问之后追加，并附具体的终止理由
- [ ] 运行 B：由用户决定；仅当用户修改时推荐结论才改变
- [ ] 运行 C：NOT ASSESSED 不被当作 APPROVE
- [ ] 每次 REPORT.md / `prototypes/index.md` 更新都在一次同时指明两者的询问之后进行

---

### 用例 6：Minimal 工作流——PROCEED 路由到故事，速度日志输入简报

**夹具：**
- `project.yaml`：`engine.name: Godot`、`engine.language: GDScript`、`modes.workflow: minimal`、`modes.review_mode: solo`（固定：本用例测试 `minimal` 的 PROCEED 路径，与用例 1 相反）
- `design/game-brief.md` 包含推介语、“他们的感受”一行以及三个功能的构建顺序；没有 `design/gdd/game-concept.md`，没有冲刺计划，也没有 `production/sprints/`
- 在复盘中，玩家在无人协助下完成了循环，在 40 秒内到达第一个有意义的操作，感受到了核心幻想，且没有遇到乐趣阻碍；用户回答 PROCEED

**输入：** `/vertical-slice`

**预期行为：**
1. 读取简报代替概念文档，并如用例 1 那样构建
2. 报告的逐日速度日志被描述为输入到简报的构建顺序中，而非冲刺规划（“在 `workflow: minimal` 下没有冲刺，因此输入到简报的构建顺序中”）
3. PROCEED 打印 minimal 路径：`/create-stories`（基于简报），然后对第一个故事运行 `/dev-story`。技能声明“此列表的其余部分是 `standard`/`full` 路径”
4. 不将 `/create-epics layer:foundation`、`/create-epics layer:core` 和 `/sprint-plan` 步骤作为后续步骤提供

**断言：**
- [ ] 工作流从 `project.yaml`（`modes.workflow: minimal`）解析，而非仅凭 rigor 预设假定
- [ ] PROCEED 的后续步骤是 `/create-stories` 然后 `/dev-story`
- [ ] 在 `minimal` 下不推荐 `/create-epics` 和 `/sprint-plan` 作为后续步骤
- [ ] 速度日志与简报的构建顺序关联，且不引用或创建任何冲刺计划
- [ ] REPORT.md 和 `prototypes/index.md` 行仍在一次同时指明两者的询问之后记录 PROCEED

---

## 协议合规性

- [ ] 在定义验证问题之前读取概念文档（或在 `minimal` 下读取简报）
- [ ] 在构建之前确认范围；在将计划记录到 `active.md` 之前以及在创建 `prototypes/[concept-name]-vertical-slice/` 之前询问
- [ ] 将切片文件保留在 `prototypes/` 下，每个文件都以自身注释语法包含 `VERTICAL SLICE - NOT FOR PRODUCTION` 头部
- [ ] 在写入 REPORT.md（及其 `prototypes/index.md` 行）、PIVOT-NOTE.md、GRAVEYARD.md 以及任何门禁后的报告更新之前询问
- [ ] 在验证项为 NO 之后绝不记录 PROCEED，也绝不为无人玩过的切片记录 PROCEED
- [ ] 在 CD-PLAYTEST 之前应用评审模式，并在跳过时打印跳过说明
- [ ] 以按结论区分的后续步骤结束

---

## 覆盖说明

- 多轮构建循环、第 3 天的沉没成本停止以及逐日速度日志需要实际运行才能验证。
- 在重新运行时读取先前的 `PIVOT-NOTE.md` 以框定新的验证问题，这一点未测试。
- `rigor: minimal` 的 PROCEED 路径即用例 6。简报的推介语和“他们的感受”一行在 CD-PLAYTEST 输入中代替支柱，这一点未测试，因为该门禁在 `full` 之外被跳过。
- 健全性清单给出 0–1 项的 KILL（改为建议一次有针对性的 PIVOT）未测试。
- 联网游戏限制（本地切片无法验证网络手感）属于建议性文本，未测试。
