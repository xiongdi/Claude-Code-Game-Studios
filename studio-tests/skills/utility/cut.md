# 技能测试规范：/cut

## 技能摘要

`/cut` 根据游戏简报完成一款游戏。它只在被要求时运行（`/cut`、"what should I cut?"、"how do I finish this?"），并作用于 `design/game-brief.md` 所描述的游戏。阶段 1 运行 `cut-read.sh` 获取观察行：带编号和标记的 Features 列表、Keep、Avoid 和 Out of scope、Dates 行、`project.goal`、已构建的游戏（一次性原型取最后一条检查记录，过期时再运行一次且从不修复；项目则取 smoke 命令）、手感日志的最后一份检查清单、打磨清单，以及追溯到某个 Features 条目的故事。没有简报时它停止，并在存在 GDD 时指明 `/scope-check`。

阶段 2 按固定顺序提出删减项，每项都附上基于现有内容的理由，且绝不提出 Keep 行点名的条目；打磨行只来自来源（检查失败、smoke 失败、人），每行以 `· from: <source>` 结尾。阶段 3 询问目标日期，并且仅对 `sell`、`early_access` 和 `publisher` 提出位于其 70% 处的冻结日期；其他任何目标都不给日期。未设置的目标会用 `/start` 的表格猜测并显示为 *guessed*；只有当人在屏幕上更改它时才会写入（通过 `config-set.sh`）。阶段 4 用一个屏幕显示 Writes 行并询问选择，支持多选。阶段 5 运行 `cut-apply.sh`（将 `[-]` 移入 Out of scope、标记、Dates 行、打磨行、被删减故事的 Blocked 状态、移动条目后故事的重新编号），并对恰好这些文件做一次提交，选择即为提交指令。在 `autonomous` 模式下它只写入打磨清单并报告提案；删减和日期等待处理。冻结日期会被记录但从不强制执行。不适用任何 director 关卡。

---

## 静态断言（结构性）

由 `/skill-test spec` 对照 SKILL.md 检查，无需 fixture。

- [ ] 具有必需的 frontmatter 字段：`name`、`description`、`argument-hint`、`user-invocable`、`allowed-tools`
- [ ] 具有 ≥2 个阶段标题
- [ ] 解析 `automation` 并指明 `collaborative`、`guided` 和 `autonomous`
- [ ] 在选择之前于 Writes 行上列出每一处写入，且在此之前不写入任何内容
- [ ] 绝不提出 Keep 行点名的条目
- [ ] 仅对 `sell`、`early_access` 和 `publisher` 询问日期
- [ ] 具有下一步交接（对剩余尚未完成的条目使用 `/create-stories`）

---

## Director 关卡检查

无。`/cut` 提出建议；由人选择。不调用任何关卡。

---

## Fixture 默认值

除非其自身的 Fixture 另有说明，每个用例的 `project.yaml` 都设置 `modes.rigor: minimal` 和 `modes.automation: collaborative`，且没有 `project.local.yaml`。规则：`studio-tests/CLAUDE.md` § Fixture defaults。

---

## 测试用例

### 用例 1：面向销售的一次性原型——提出删减项，询问日期

**Fixture：**
- `project.goal: sell`
- `design/game-brief.md` 中的 "Drowned Tower" 以及 `prototypes/drowned-tower/brief.md` 中的相同文本；Features 为 `[x] Climb one floor`、`[ ] Ghost companion`、`[x] Tide rises`、`[ ] Boss rush mode`；Keep 点名了潮汐；Out of scope 写着 "no boss fights"
- `prototypes/drowned-tower/evidence/check-run.yaml` 比所有游戏文件都新，其中 `base.readable` 失败且未标记为有意为之

**输入：** `/cut`

**预期行为：**
1. 运行 `cut-read.sh`；其行显示两份简报、`dates asked` 和一条新记录
2. 首先提出 "Boss rush mode"（Out of scope 排除了 boss fights），并附上该理由
3. 绝不提供 "Tide rises"（Keep 行点名了潮汐）
4. 打磨部分为 readable 失败显示一行，`· from: readable check of <date>`
5. 在一次调用中询问删减选择（多选）以及何时发布；然后运行 `cut-read.sh --target <date>` 并询问 "Freeze on <date>?"，提供 `Freeze then` / `Another date`
6. 选择后：运行 `cut-apply.sh`，带上两个 `--brief` 路径、`--cut 4 "<reason>"`、`--dates` 和 `--polish`；对 `wrote` 行所指名的文件做一次提交 `docs: cut Boss rush mode · dates · polish list (1 rows)`

**断言：**
- [ ] Writes 行在选择之前列出两份简报和 `design/polish-list.md`
- [ ] Out of scope 中的删减行为 `- [-] Boss rush mode · cut: <reason> (<date>)`
- [ ] Dates 行为 `**Dates:** target <date> (release) · freeze <date>`，使用 ISO 日期
- [ ] 没有任何内容说冻结日期会被强制执行

---

### 用例 2：爱好目标——不给日期

**Fixture：** 同用例 1，但 `project.goal: hobby`

**输入：** `/cut`

**预期行为：**
1. `cut-read.sh` 显示 `dates not_asked`
2. 屏幕上没有 Dates 行，也不询问日期
3. 选择与写入同用例 1，但不带 `--dates`

**断言：**
- [ ] 不询问、不显示、不写入任何目标日期或冻结日期
- [ ] 不写入 `project.goal`

---

### 用例 3：未设置目标——猜测并显示为猜测

**Fixture：** 同用例 1，但没有 `project.goal`；简报的 In your words 写着 "I want to put it on Steam"

**输入：** `/cut`

**预期行为：**
1. `cut-read.sh` 显示 `goal - unset` 和 `dates guess`
2. 用 `/start` 的目标表格猜测为 `sell`，并显示 `Goal: sell (guessed)`
3. 像 `sell` 一样询问日期
4. 不写入 `project.goal`

**断言：**
- [ ] 目标显示为 *guessed*
- [ ] 除非人在屏幕上更改目标，否则不运行 `config-set.sh`

---

### 用例 4：在屏幕上更改目标

**Fixture：** 同用例 2（`hobby`）

**输入：** `/cut`，然后 "actually I want to sell it"

**预期行为：**
1. 运行 `bash .claude/scripts/config-set.sh project.goal sell`
2. 立即询问日期

**断言：**
- [ ] `project.goal` 是唯一写入的 `project.yaml` 键

---

### 用例 5：没有简报

**Fixture：** 没有 `design/game-brief.md`；存在 `design/gdd/combat.md`

**输入：** `/cut`

**预期行为：**
1. `cut-read.sh` 打印 `brief none` 并以 1 退出
2. 说明 /cut 依据简报的 Features 列表工作，并指明 `/scope-check`；停止

**断言：**
- [ ] 不写入任何内容，也不询问任何内容

---

### 用例 6：过期记录

**Fixture：** 同用例 1，但 `prototypes/drowned-tower/config.js` 在记录之后被修改

**输入：** `/cut`

**预期行为：**
1. `cut-read.sh` 显示 `record ... stale prototypes/drowned-tower/config.js`
2. 运行一次检查（`one-shot-check.sh`，然后 `--record`）且不修复任何内容；再次运行 `cut-read.sh`
3. 打磨行来自新记录

**断言：**
- [ ] 不更改任何游戏文件

---

### 用例 7：带故事的项目，autonomous 模式

**Fixture：** 一个已成长的项目（根目录有 `package.json`，`engine.name: Web`），`project.goal: sell`，`modes.automation: autonomous`；故事 `story-001`（`Brief MVP feature 2`，Ready）和 `story-002`（`Brief MVP feature 4`，Ready）

**输入：** `/cut`

**预期行为：**
1. 运行 `timeout 900 npm run smoke`；失败会成为一条打磨行
2. 不询问任何内容；用 `cut-apply.sh --polish` 写入打磨清单
3. 报告提议的删减项以及日期等待人处理；不提交任何内容

**断言：**
- [ ] 不传入 `--cut` 或 `--dates`
- [ ] 不进行提交

---

### 用例 8：带故事的删减条目，以及将其恢复

**Fixture：** 同用例 7，但 `modes.automation: collaborative`

**输入：** `/cut`，选择条目 2；之后 "bring back Ghost companion"

**预期行为：**
1. `cut-apply.sh --cut 2` 移动该条目；`story-001` 的 Status 变为 `Blocked — BLOCKED: cut by /cut <date>: <reason>`，其 Requirement 变为 `Brief Out of scope: Ghost companion`；`story-002` 变为 `Brief MVP feature 3`
2. 提交包含两个故事
3. "Bring back" 运行 `cut-apply.sh --back "Ghost companion" not_yet`：该条目成为最后一个 Features 条目，`story-001` 指向其新编号并重新变为 Ready

**断言：**
- [ ] 不删除任何故事文件
- [ ] 重新编号的故事在 Writes 行上被点名

---

## 协议合规性

- [ ] 在询问选择之前，在一个屏幕上显示提案、打磨行和日期
- [ ] 在写入之前于 Writes 行上列出每个文件，且在选择之前不写入任何内容
- [ ] 使用 question 工具询问，支持多选；没有该工具时，列出带编号的选项并结束本轮；被跳过或关闭的问题以纯文本再次询问
- [ ] 仅对 `wrote` 路径做一次提交，选择即为提交指令；没有 git 时，说明 "Not committed"
- [ ] 在 `autonomous` 模式下，只写入打磨清单，将删减和日期留在报告中，且不提交任何内容
- [ ] 仅当人在屏幕上更改时才写入 `project.goal`
- [ ] 以下一步结束：在冻结前构建剩余内容（项目中用 `/create-stories`）并逐项处理打磨清单
