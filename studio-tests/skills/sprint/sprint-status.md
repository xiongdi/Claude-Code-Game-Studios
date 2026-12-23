# 技能测试规范：/sprint-status

## 技能摘要

`/sprint-status` 是一个 Haiku 层级的只读技能，用于生成简洁的冲刺快照。它使用由其参数指定的冲刺，或 `production/sprints/` 中最近修改的文件，并读取 `production/sprint-status.yaml` 作为故事状态的权威来源（当该 yaml 缺失时，回退到 markdown 扫描并给出警告）。它通过 grep 查找故事文件中的 `Last Updated` 字段，并在某个 In Progress 故事的日期超过 4 天时将其标记为 STALE。燃尽判定为 On Track / At Risk / Behind，由完成百分比与已消耗时间百分比对比得出，任何 STALE 故事都会将其升级为至少 At Risk。快速升级标记位于输出顶部：SPRINT AT RISK 关键标记、Must Haves 完成标记以及缺失故事标记。当不存在任何冲刺文件时，它会指向 `standard`/`full` 工作流下的 `/sprint-plan new`，并在 `minimal` 下报告构建顺序进度——此时，如果所有未完成故事均为 Blocked、Draft 或未设置状态，它会逐一列出它们（每个被阻塞的故事附带其阻塞项），并且绝不会报告构建顺序已完成。它从不写入文件，不调用任何 director gate，并且最多给出一条建议。

---

## 静态断言（结构性）

由 `/skill-test spec` 对照 SKILL.md 检查——无需 fixture。

- [ ] 具有必需的 frontmatter 字段：`name`、`description`、`argument-hint`、`user-invocable`、`allowed-tools`
- [ ] 具有 ≥2 个阶段标题或编号检查章节
- [ ] 包含燃尽判定关键词：On Track、At Risk、Behind
- [ ] 不要求使用 "May I write" 措辞（只读技能）
- [ ] 具有下一步交接（Recommendation 章节）

---

## Director Gate 检查

无。`/sprint-status` 是只读报告技能；不调用任何 gate。

---

## Fixture 默认值

除非其自身的 Fixture 另有说明，每个用例的 `project.yaml` 都设置 `modes.rigor: minimal` 和 `modes.automation: collaborative`，且没有 `project.local.yaml`。规则：`studio-tests/CLAUDE.md` § Fixture 默认值。

---

## 测试用例

### 用例 1：正常路径——混合冲刺，At Risk 且有一个被阻塞的 Must Have

**Fixture：**
- `production/sprints/sprint-004.md` 是最近修改的冲刺文件
- `production/sprint-status.yaml` 覆盖冲刺 4：它于 13 天前开始，7 天后结束（已消耗 65% 的时间）
- 该 yaml 列出 6 个故事：
  - 3 个为 `status: done`
  - 2 个为 `status: in-progress`，两者最后更新时间均在最近 2 天内
  - 1 个为 `status: blocked`、`priority: must-have`、`blocker: "Waiting on physics ADR acceptance"`

**输入：** `/sprint-status`

**预期行为：**
1. 技能选择 `sprint-004.md` 并读取 `production/sprint-status.yaml`
2. 技能计算出已消耗 65% 的时间，完成 3/6 = 50%——落后 15 个百分点
3. 一个被阻塞的 Must Have，且冲刺时间剩余 35%（低于 40%），会在顶部触发关键标记："SPRINT AT RISK: … Recommend replanning with `/sprint-plan update`。"
4. 技能输出状态表，Blocker 列中显示阻塞项，燃尽判定为 At Risk

**断言：**
- [ ] 输出包含 "Progress: 3/6 tasks (50%)" 以及列出全部 6 个故事的状态表
- [ ] 被阻塞的故事被点名，且其 Blocker 列中显示 "Waiting on physics ADR acceptance"
- [ ] 燃尽为 At Risk（完成 50% 对比已消耗时间 65%——落后 15 个百分点）
- [ ] SPRINT AT RISK 关键标记出现在顶部，建议使用 `/sprint-plan update`
- [ ] 技能不写入任何文件

---

### 用例 2：所有故事完成——On Track 且带完成标记

**Fixture：**
- `production/sprints/sprint-004.md` 是最近修改的冲刺文件
- `production/sprint-status.yaml` 覆盖冲刺 4：它于 5 天前开始，5 天后结束（已消耗 50% 的时间）
- 全部 5 个故事均为 `status: done`（3 个 `must-have`，2 个 `should-have`）

**输入：** `/sprint-status`

**预期行为：**
1. 技能读取 yaml——5/5 完成
2. 完成 100% 对比已消耗时间 50% → On Track
3. 完成标记出现在顶部："All Must Haves complete. Team can pull from Should Have backlog."
4. Must-Haves at Risk 显示为 "None."；Attention Needed 章节被省略
5. 技能以一条建议结束

**断言：**
- [ ] 燃尽为 On Track
- [ ] 完成标记 "All Must Haves complete. Team can pull from Should Have backlog." 出现在顶部
- [ ] 输出显示 "Progress: 5/5 tasks (100%)"
- [ ] 输出最多给出一条建议（或 "Sprint is on track — no action needed."）
- [ ] 不写入任何文件

---

### 用例 3：无冲刺文件——引导运行 /sprint-plan

**Fixture：**
- `production/sprints/` 目录不存在
- `project.yaml` 设置 `modes.workflow: standard`

**输入：** `/sprint-status`

**预期行为：**
1. 技能找不到任何冲刺文件
2. 在 `standard` 工作流下，技能报告："No sprint files found. Start a sprint with `/sprint-plan new`."
3. 技能停止

**断言：**
- [ ] 当不存在冲刺文件时，技能不报错也不崩溃
- [ ] 输出声明 "No sprint files found" 并建议 `/sprint-plan new`
- [ ] 技能就此停止——不输出燃尽判定，也不输出状态表
- [ ] 在 `standard` 下不使用 `workflow: minimal` 的构建顺序报告

---

### 用例 4：边界情况——过期的 In Progress 故事（被标记）

**Fixture：**
- `production/sprints/sprint-004.md` 是最近修改的冲刺文件
- `production/sprint-status.yaml` 覆盖冲刺 4：10 天冲刺，已过 5 天（已消耗 50% 的时间）；4 个故事——2 个 `done`，2 个 `in-progress`（完成 50%）
- `production/epics/combat/story-003-dash.md`（进行中）带有 `> **Last Updated**: [6 days before today]`
- `production/epics/combat/story-004-parry.md`（进行中）带有 `> **Last Updated**: [3 days before today]`
- 没有故事处于 Blocked

**输入：** `/sprint-status`

**预期行为：**
1. 技能通过一次 grep 在 `production/epics/**/story-*.md` 中查找 `Last Updated` 字段来解析日期
2. story-003 已 6 天——超过 4 天阈值——被标记为 STALE；story-004（3 天）不被标记
3. Attention Needed 表列出 story-003，包含其 Last Updated 日期、Days Stale 以及 STALE 备注
4. 仅按百分比为 On Track 的燃尽被升级为 At Risk，原因 "At Risk — 1 stale story(ies): …" 点名 story-003 及其自身年龄 6 天

**断言：**
- [ ] 日期来自故事文件的 `Last Updated` 字段，通过一次 grep 获取，而非来自 `active.md` 或逐个故事读取
- [ ] story-003（6 天）在 Attention Needed 中被点名标记为 STALE；story-004（3 天）不被标记
- [ ] 尽管完成 50% 对比已消耗时间 50%，燃尽仍为 At Risk，且升级原因将过期数量（1）与 story-003 自身年龄（6 天）作为两个独立数字给出
- [ ] 输出不将 "stale" 与 "Blocked" 混为一谈——story-003 保持其 IN PROGRESS 状态并附带 STALE 备注

---

### 用例 5：Gate 合规——只读；不调用 gate

**Fixture：**
- `production/sprints/sprint-004.md` 存在，且 `production/sprint-status.yaml` 列出 4 个故事（2 个 `done`，2 个 `in-progress`）并带有冲刺日期
- `project.yaml` 设置 `modes.review_mode: full`

**输入：** `/sprint-status`

**预期行为：**
1. 技能读取冲刺并生成状态快照
2. 无论审查模式如何，技能都不调用任何 director gate
3. 输出是带有燃尽判定（On Track、At Risk 或 Behind）的普通状态报告
4. 技能不提示用户批准，也不要求写入任何文件

**断言：**
- [ ] 在任何审查模式下都不调用 director gate
- [ ] 输出不包含任何 "May I write" 提示
- [ ] 技能无需用户交互即可完成并返回燃尽判定
- [ ] `review_mode` 不在技能解析的键之中（它解析 `story_granularity` 和 `workflow`）

---

### 用例 6：默认 Minimal 工作流——构建顺序进度，无冲刺文件

**Fixture：**
- `production/sprints/` 不存在
- `project.yaml` 既不设置 `modes.rigor` 也不设置 `modes.workflow`，因此注入块读取为 `workflow: minimal (rigor:minimal)`
- 注入的 `story-status.sh` 列表读取为：
  ```
  IN_REVIEW    production/epics/core/story-003-dash.md
  IN_PROGRESS  production/epics/core/story-002-jump.md
  TODO         production/epics/core/story-004-parry.md  (Ready)
  COMPLETE     1 of 4
  ```

**输入：** `/sprint-status`

**预期行为：**
1. 技能找不到任何冲刺文件；在 `workflow: minimal` 下，它报告构建顺序进度，而不是指向 `/sprint-plan`
2. 技能打印 "Build order: 1 of 4 stories complete"
3. 下一个是 story-003（In Review），即第一行——排在文件顺序中靠前的 story-002 之前；技能建议 `/story-done production/epics/core/story-003-dash.md`
4. 技能停止——不输出燃尽判定，不输出状态表，不写入

**断言：**
- [ ] 输出不说 "No sprint files found"，也不建议 `/sprint-plan new`
- [ ] 输出显示 "Build order: 1 of 4 stories complete"——`In Review` 故事不计为完成
- [ ] 下一个是 story-003，即列表第一行，附带 `/story-done` 及其路径——故事文件不会被重新排序为文件顺序
- [ ] 不输出燃尽判定，也不写入任何文件

---

### 用例 7：Minimal 工作流——所有未完成故事均为 Blocked 或 Draft

**Fixture：**
- `production/sprints/` 不存在；注入块读取为 `workflow: minimal (rigor:minimal)`
- 注入的 `story-status.sh` 列表读取为：
  ```
  BLOCKED      production/epics/core/story-003-dash.md  (Blocked)
  OTHER        production/epics/core/story-004-parry.md  (Draft)
  COMPLETE     2 of 4
  ```
- story-003 的文件带有备注 `BLOCKED: waiting on the dash animation`

**输入：** `/sprint-status`

**预期行为：**
1. 没有 `IN_REVIEW`、`IN_PROGRESS` 或 `TODO` 行，且 4 个故事中有 2 个已完成，因此没有 Next，构建顺序也未完成
2. 技能打印 "Build order: 2 of 4 stories complete"
3. 技能点名 story-003 及其阻塞项，并点名 story-004 及其状态 `Draft`
4. 技能给出一条建议——清除 story-003 的阻塞项——然后停止

**断言：**
- [ ] 输出绝不说构建顺序已完成——没有 "Build order done" 行，也没有三种方式
- [ ] 没有任何故事被呈现为 Next——既不是 Blocked 的 story-003，也不是 Draft 的 story-004
- [ ] story-003 被点名并附带其阻塞项 "waiting on the dash animation"，来自其 `BLOCKED:` 备注
- [ ] story-004 被点名并附带其原样状态 `Draft`
- [ ] 输出恰好给出一条建议，且不写入任何文件

---

## 协议合规

- [ ] 不使用 Write 或 Edit 工具（只读技能）
- [ ] 在燃尽判定之前呈现故事状态表
- [ ] 不请求批准
- [ ] 以最多一条推荐的下一步结束
- [ ] 声明 `model: haiku`（当使用声明的层级时：`.claude/docs/model-tiers.md`）

---

## 覆盖说明

- 在 `workflow: minimal` 下，全完成（"Build order done"）和 `STORIES none` 分支未被测试。
- 当 `production/sprint-status.yaml` 缺失时的 markdown 回退（及其 "No `sprint-status.yaml` found" 警告）未被测试。
- 没有日期的冲刺（"burndown assessment skipped"）未被测试。
- 通过参数选择特定冲刺（`/sprint-status 3`）未被测试；上述用例均使用最近修改的冲刺文件。
