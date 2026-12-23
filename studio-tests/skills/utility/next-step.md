# 技能测试规范：/next-step

## 技能摘要

`/next-step` 告诉用户当前处于流水线的哪个位置，以及下一步该做的一件事。它是只读的，并声明使用 Haiku 层级（`model: haiku`），该层级仅在用户于 Manual 模式下输入 `/next-step` 时使用——在 auto 模式下，或当 Claude 自行启动该技能时，由会话模型运行它（`.claude/docs/model-tiers.md`）。在运行之前，它会收到解析后的配置块（`project.stage`、`workflow`）以及 `.claude/scripts/story-status.sh` 的输出；它自己读取会话检查点（Step 3）。随后它读取 `.claude/docs/workflow-catalog.yaml`，通过一次调用 `bash .claude/scripts/artifact-check.sh --phase [phase]` 解析当前阶段的步骤完成情况，并在 Production 阶段读取 `production/sprint-status.yaml`。

当 `workflow` 解析为 `minimal`（默认值，因为 `modes.rigor` 默认为 `minimal`）时，它会跳过阶段阶梯，读取会话检查点（Step 3），并沿最小路径前进（Step 4m）：引擎 → `design/game-brief.md` → 故事 → `/dev-story` ↔ `/story-done`。可选参数是**用户刚刚完成或卡住的内容**——技能用它来推进到所命名步骤之后，其中的困惑性语言会添加一个升级页脚。它不是主题过滤器。

输出是一个简短的 "Where You Are" 块，包含 `✓ Done`、恰好一个 `→ Next up`、可选的 `~ Also available`，以及 `Coming up after that`。结论行为 `Verdict: **COMPLETE** — next steps identified.`。不写入任何文件，也不调用任何 director gate。

---

## 静态断言（结构性）

由 `/skill-test spec` 对照 SKILL.md 检查——无需 fixture。

- [ ] 具有必需的前置元数据字段：`name`、`description`、`argument-hint`、`user-invocable`、`allowed-tools`
- [ ] 前置元数据设置 `model: haiku`
- [ ] 具有 ≥2 个阶段标题
- [ ] 包含结论关键词：COMPLETE
- [ ] 不包含 "May I write" 语言，且 `allowed-tools` 中没有 Write 或 Edit（该技能为只读）
- [ ] 具有下一步交接（一个 `→ Next up` 推荐加上升级路径）

---

## Director Gate 检查

无。`/next-step` 是只读导航技能。不适用任何 director gate。

---

## Fixture 默认值

除非其自身的 Fixture 另有说明，每个用例的 `project.yaml` 都设置 `modes.rigor: minimal` 和 `modes.automation: collaborative`，且没有 `project.local.yaml`。规则：`studio-tests/CLAUDE.md` § Fixture defaults。

---

## 测试用例

### 用例 1：正常路径 — Production 阶段且有活跃冲刺

**Fixture：**
- `project.yaml` 设置 `project.stage: Production` 和 `modes.rigor: standard`（因此 `workflow` 解析为 `standard`）
- `production/sprints/sprint-004.md` 存在
- `production/sprint-status.yaml` 列出一个 `status: in-progress` 的故事、两个 `status: ready-for-dev`、三个 `status: done`，以及一个带有 `blocker` 字段的 `status: blocked`
- `production/session-state/active.md` 有一个 STATUS 块，指明进行中的故事

**输入：** `/next-step`

**预期行为：**
1. 技能从配置块中获取 `project.stage: Production` 和 `workflow: standard`
2. 技能读取 `.claude/docs/workflow-catalog.yaml` 并运行 `bash .claude/scripts/artifact-check.sh --phase production`
3. 技能读取 `production/sprint-status.yaml`：进行中的故事是"当前活跃"，ready-for-dev 的故事是"下一步"，done 的故事计为已完成，被阻塞的故事连同其 `blocker` 文本一起被点名
4. 由于 `active.md` 显示有活跃任务，它会在顶部被醒目地呈现："It looks like you were working on [story]"
5. 输出使用 Step 7 的形状，标题为 `## Where You Are: Production`，并带有单个 `→ Next up (REQUIRED)` 步骤
6. 结论为 COMPLETE

**断言：**
- [ ] 标题为 `## Where You Are: Production`
- [ ] 标题下方有一行标注路径为 studio 模式（`workflow: standard`），说明它适合团队、长期项目或想要完整文档的人；步骤不变
- [ ] 读取了 `production/sprint-status.yaml`；进行中的故事被呈现为当前活跃
- [ ] 被阻塞的故事连同其 `blocker` 字段一起出现
- [ ] 恰好显示一个 `→ Next up (REQUIRED)` 步骤（而不是所有技能的列表）
- [ ] 来自 `active.md` 的进行中故事在顶部被呈现（"It looks like you were working on …"）
- [ ] 结论为 COMPLETE
- [ ] 不写入任何文件

---

### 用例 2：Concept 阶段 — 已配置引擎，无概念文档

**Fixture：**
- `project.yaml` 设置 `project.stage: Concept`、`modes.rigor: full` 和 `engine.name: "Godot"`（使用 `full`，因为在 `standard` 下，美术圣经仅在存在视觉资产故事时才被要求——`.claude/docs/workflow-modes.md`——而 Concept 阶段的项目没有故事可供判断）
- 没有 `design/gdd/game-concept.md`、没有 `design/art/art-bible.md`、没有 `design/gdd/systems-index.md`、没有冲刺文件

**输入：** `/next-step`

**预期行为：**
1. 技能将 `Concept` 映射到目录阶段 `concept`
2. `artifact-check.sh --phase concept` 报告 `engine-setup` 为 PRESENT（通过 `project.yaml` 中的 `engine.name` 匹配），而 `game-concept`、`art-bible`、`map-systems` 为 ABSENT
3. `✓ Done` 列出 Engine Setup
4. `→ Next up (REQUIRED)` 是 **Game Concept Document**，命令为 `/brainstorm`
5. `Coming up after that` 列出 Art Bible（`/art-bible`）和 Systems Map（`/map-systems`）
6. 结论为 COMPLETE

**断言：**
- [ ] 标题为 `## Where You Are: Concept`
- [ ] Engine Setup 显示在 `✓ Done` 下（而非报告为缺失）
- [ ] `→ Next up` 是通过 `/brainstorm` 的 Game Concept Document
- [ ] `/art-bible` 和 `/map-systems` 按此顺序出现在 "Coming up after that" 下
- [ ] 不推荐任何 Production 阶段技能（例如 `/dev-story`、`/sprint-plan`）
- [ ] 结论为 COMPLETE

---

### 用例 3：未记录阶段 — 从产物推断阶段

**Fixture：**
- `project.yaml` 设置 `modes.rigor: standard` 且没有 `project.stage`
- 没有 `production/stage.txt`
- `design/gdd/game-concept.md` 和 `design/gdd/systems-index.md` 存在
- 没有 `docs/architecture/adr-*.md`、没有 `production/epics/**/story-*.md`，代码根目录为空

**输入：** `/next-step`

**预期行为：**
1. 配置块报告 `project.stage` 未设置
2. 技能应用 Step 2 的产物推断（最先进的匹配胜出）：`design/gdd/systems-index.md` 存在且没有更进一步的产物 → `systems-design`
3. 技能以 Step 7 的形状正常报告推断出的阶段
4. `→ Next up (REQUIRED)` 是通过 `/design-system` 的 System GDDs。目录中的 `design-system` 步骤只有一个 `note:` 检查，因此 `artifact-check.sh` 报告它为 `NO_CHECK` 并附注——这是一个 **MANUAL** 步骤：技能会询问是否已有任何系统 GDD 完成，而不是断言一个都没有
5. 输入中没有困惑性语言，因此不显示 Step 9 升级块
6. 结论为 COMPLETE

**断言：**
- [ ] 未记录阶段时技能不会停止或报错
- [ ] 推断出的阶段是 Systems Design（标题 `## Where You Are: Systems Design`），而非 Concept
- [ ] `→ Next up` 是通过 `/design-system` 的 System GDDs
- [ ] 技能询问用户是否已有任何系统 GDD 完成（MANUAL 步骤），而不是将 System GDDs 报告为已完成或未开始
- [ ] 不显示 "Need more detail?" 升级块（`/project-stage-detect`、`/gate-check`、`/start`）
- [ ] 结论为 COMPLETE

---

### 用例 4：参数 — 用户说出已完成的步骤并表示不确定

**Fixture：**
- `project.yaml` 设置 `project.stage: Systems Design` 和 `modes.rigor: standard`
- `design/gdd/systems-index.md` 列出两个 MVP 系统，均为 `Status: Approved`，且两个系统 GDD 都存在
- 没有 `design/gdd/gdd-cross-review-*.md`
- 目录中的 `design-review` 步骤没有产物检查（`NO_CHECK`）

**输入：** `/next-step just finished design-review, not sure what's next`

**预期行为：**
1. 参数被解读为用户刚刚完成的步骤（Step 5），而非主题过滤器
2. 技能推进到 Per-System Design Review 之后，即使其产物检查为 `NO_CHECK`
3. `→ Next up (REQUIRED)` 是通过 `/review-all-gdds` 的 Cross-GDD Review
4. "not sure" 是困惑性语言，因此追加 Step 9 的 "Need more detail?" 块，包含 `/project-stage-detect`、`/gate-check` 和 `/start`
5. 不显示 `/project-settings` 严格度行：用户听起来并未被流程压垮，且项目尚未超出 `standard`（没有触发 `settings-guidance.md § 4` 的触发条件）
6. 结论为 COMPLETE

**断言：**
- [ ] Per-System Design Review 因用户点名而被视为已完成
- [ ] `→ Next up` 是通过 `/review-all-gdds` 的 Cross-GDD Review
- [ ] 升级块列出 `/project-stage-detect`、`/gate-check` 和 `/start`
- [ ] 不出现 `/project-settings` 严格度变更行
- [ ] 结论为 COMPLETE

---

### 用例 5：Director Gate 检查 — 最小路径，无 gate 且无 gate-check 路由

**Fixture：**
- `project.yaml` 有 `engine.name: "Godot"` 且没有 `modes` 块（`modes.rigor` 默认为 `minimal`，因此 `workflow` 解析为 `minimal`）
- `design/game-brief.md` 存在
- `production/epics/core/story-001.md` 为 `Status: Complete`，`story-002.md` 为 `Status: In Progress`，`story-003.md` 为 `Status: Ready`
- 无论是 `active.md`（其 CHECKPOINT 将 story-002 命名为当前任务，**Next step:** 为对其执行 `/dev-story`）还是 git 日志（没有提交提及 story-002）都没有表明 story-002 的实现已写入

**输入：** `/next-step`

**预期行为：**
1. `workflow: minimal` 使技能跳过 Step 2 的其余部分；`project.stage` 不被映射
2. 技能读取 `active.md` 的 STATUS 和 CHECKPOINT 块（Step 3），然后进入 Step 4m
3. 技能运行 `bash .claude/scripts/artifact-check.sh --path minimal`
4. 注入的 `story-status.sh` 列表将 story-002 放在第一个 `IN_PROGRESS` 行；技能不重新运行脚本，也不重新排序故事
5. 输出使用最小形状：`## Where You Are: Minimal path — 1 of 3 stories complete`，其中 `✓ Done` 给出已完成故事的数量，而非其标题
6. `→ Next up` 是 story-002，命令为 `/dev-story [story-002 path]`
7. 没有阶段标签，没有 gate 行；概念文档、美术圣经、系统地图、GDD、冲刺计划和 `/gate-check` 均不被呈现为必需
8. 不生成任何 director 代理，也不调用任何写入工具

**断言：**
- [ ] 标题为 `Minimal path — 1 of 3 stories complete`
- [ ] 在选择下一步之前读取了 `active.md` 的检查点（Step 3 在 `minimal` 下运行）
- [ ] `→ Next up` 是通过 `/dev-story` 的 story-002，而非 story-003
- [ ] 不出现 `/gate-check` 行，也不出现 "Approaching … gate" 行
- [ ] Game concept、art bible、systems map 和 GDD 不被列为下一步
- [ ] 不调用任何 director gate，输出中不出现 gate ID
- [ ] 不调用任何写入工具
- [ ] 结论为 COMPLETE

---

### 用例 6：最小路径 — 检查点表明工作已写入

**Fixture：**
- 同用例 5，但 `active.md` 的 CHECKPOINT 为 **Next step:** `/story-done production/epics/core/story-002.md`（即 `/dev-story` 完成一个故事时写入的内容）

**输入：** `/next-step`

**预期行为：**
1. Step 3 在 `minimal` 下运行并找到检查点的下一步
2. story-002 仍在第一个 `IN_PROGRESS` 行，但 `active.md` 表明其实现已写入，因此 `→ Next up` 是 story-002，命令为 `/story-done [story-002 path]`
3. 结论为 COMPLETE

**断言：**
- [ ] `→ Next up` 是通过 `/story-done` 的 story-002，而非 `/dev-story`
- [ ] story-002 不被计为或列为已完成
- [ ] 结论为 COMPLETE

---

### 用例 7：最小路径 — 只剩一个被阻塞的故事和一个未知状态

**Fixture：**
- 同用例 5，但 `story-002.md` 为 `Status: Blocked`（其文件说明它在等待玩家精灵的美术）且 `story-003.md` 为 `Status: Draft`

**输入：** `/next-step I'm stuck`

**预期行为：**
1. 注入的列表没有 `IN_REVIEW`、`IN_PROGRESS` 或 `TODO` 行：story-002 在 `BLOCKED` 行，story-003 在 `OTHER` 行（`Draft`）
2. 技能点名 story-002 及其阻塞项，以及 story-003 及其所写状态，并说明接下来无法构建任何内容
3. 它**不**说构建顺序已完成，也不提供所有故事 Complete 分支的"三种前进方式"
4. `→ Next up` 是清除其中第一个——story-002 的阻塞项
5. "stuck" 是困惑性语言，因此追加 Step 9 的 "Need more detail?" 块——但不含其 `/gate-check` 行，因为最小路径没有阶段 gate
6. 结论为 COMPLETE

**断言：**
- [ ] story-002 连同其阻塞项被点名；story-003 连同状态 `Draft` 被点名
- [ ] 两个故事都不被推荐给 `/dev-story` 或 `/story-done`
- [ ] 输出不说构建顺序已完成
- [ ] 标题为 `Minimal path — 1 of 3 stories complete`
- [ ] 出现升级块且没有 `/gate-check` 行
- [ ] 结论为 COMPLETE

---

### 用例 8：最小路径，无游戏简报 — 已构建的游戏被记录，而非重新头脑风暴

**Fixture：**
- `project.yaml` 有 `engine.name: "Godot"` 且没有 `modes` 块（`workflow` 解析为 `minimal`）
- 没有 `design/game-brief.md`、没有 `design/gdd/game-concept.md`、`production/epics/` 下没有故事
- Run A：`src/` 有 12 个 `.gd` 文件。Run B：`src/` 有 3 个 `.gd` 文件

**输入：** `/next-step`

**预期行为：**
1. `workflow: minimal` 进入 Step 4m；`artifact-check.sh --path minimal` 报告 `engine-setup` 为 PRESENT，`game-brief` 不为 PRESENT
2. Run A：代码根目录已包含游戏（10 个或更多源文件，与 Step 2 用于 `production` 的测试相同），因此 `→ Next up` 是通过 `/reverse-document design src/` 的游戏简报，它从已构建的内容写入 `design/game-brief.md`
3. Run B：代码根目录尚不是游戏，因此 `→ Next up` 是通过 `/brainstorm` 的游戏简报
4. 两者中 `/create-stories` 都紧随其后出现在 "Coming up after that" 下
5. 结论为 COMPLETE

**断言：**
- [ ] Run A 的 `→ Next up` 是 `/reverse-document design src/`（Godot 的代码根目录），而非 `/brainstorm`，后者在已构建的游戏上会启动一个新想法
- [ ] Run B 的 `→ Next up` 是 `/brainstorm`
- [ ] 10 个源文件的阈值决定两者：12 个文件路由到 `/reverse-document`，3 个文件则不
- [ ] 不将阶段标签、概念文档、美术圣经、系统地图或 `/gate-check` 呈现为必需
- [ ] 结论为 COMPLETE，且不写入任何文件

### 用例 9：最小路径，无引擎 — 主路径优先

**Fixture：**
- `project.yaml` 没有 `engine` 键且没有 `modes` 块（`workflow` 解析为 `minimal`）
- Run A：`prototypes/` 下没有任何内容。Run B：`prototypes/flood-racer/index.html` 存在（已制作一个一次性游戏）

**输入：** `/next-step`

**预期行为：**
1. Step 4m；`artifact-check.sh --path minimal` 报告 `engine-setup` 不为 PRESENT
2. Run A：尚未制作游戏，因此 `→ Next up` 是 `/prototype`（制作一个游戏），`/setup-engine` 在 "Coming up after that" 下
3. Run B：游戏已制作，因此有一行说明去玩它并用平实语言要求更改，且 `→ Next up` 是 `/setup-engine` 以将其发展为项目
4. 结论为 COMPLETE

**断言：**
- [ ] Run A 的 `→ Next up` 是 `/prototype`，而非 `/setup-engine`
- [ ] Run B 的 `→ Next up` 是 `/setup-engine`，其上方有"玩后更改"行
- [ ] 在 `minimal` 下不出现 studio 模式行、阶段标签或 `/gate-check`
- [ ] 变体——`prototypes/` 下没有任何内容，但 `src/` 有 12 个源文件：`→ Next up` 是 `/setup-engine`，与此更改之前相同（现有代码库不会被送往 `/prototype`）
- [ ] 结论为 COMPLETE，且不写入任何文件

---

### 用例 10：最小路径，已设置引擎，无简报 — 主路径仍然优先

**Fixture：**
- `project.yaml` 有 `engine.name: Godot` 且没有 `modes` 块（`workflow` 解析为 `minimal`）；没有 `design/game-brief.md`；`src/` 有 2 个文件
- Run A：`prototypes/` 下没有任何内容。Run B：`prototypes/flood-racer-concept/` 存在（已制作一个引擎原型；它不写入简报）

**输入：** `/next-step`

**预期行为：**
1. Step 4m；`engine-setup` 为 PRESENT，`game-brief` 不为 PRESENT
2. Run A：`→ Next up` 是 `/prototype`（用一行说出游戏；在引擎上，做一个快速的一次性构建），`/brainstorm` 在 "Coming up after that" 下供尚无想法的人使用
3. Run B：`→ Next up` 是 `/brainstorm`，它写入一页简报
4. 结论为 COMPLETE

**断言：**
- [ ] Run A 的 `→ Next up` 是 `/prototype`，而非 `/brainstorm`
- [ ] Run B 的 `→ Next up` 是 `/brainstorm`（已制作的原型不会被送回 `/prototype`）
- [ ] 变体——`src/` 有 12 个源文件：`→ Next up` 是 `/reverse-document design src`，如用例 8
- [ ] 结论为 COMPLETE，且不写入任何文件

---

## 协议合规性

- [ ] 使用注入的配置块获取 `project.stage` 和 `workflow`，而非重新读取它们
- [ ] 通过一次 `artifact-check.sh` 调用解析步骤完成情况，而非每个步骤一次 Glob
- [ ] 恰好给出一个主要（`→ Next up`）推荐
- [ ] 从不自动运行推荐的技能
- [ ] 就 `MANUAL` 步骤询问用户，而非假定它们已完成或未完成
- [ ] 不写入任何文件
- [ ] 所有用例的结论均为 COMPLETE

---

## 覆盖说明

- `sprint-status.yaml` 中每个故事都完成的用例未单独测试；届时 Step 8 的 gate 警告将适用。
- 在 `workflow: full` 下，每个可选步骤都列在 `~ Also available` 下；用例 2 仅在 `full` 下运行以便美术圣经为必需，且不断言该列表。
- 最小路径的"每个故事 Complete"分支（三种前进方式：玩构建、`/create-stories`、`/project-settings`）未单独测试。
- 已构建游戏且无简报的 `/reverse-document` 路由是用例 8；Unity（`Assets/`）和 Unreal（`Source/<Module>/`）的代码根目录未提供 fixture。
