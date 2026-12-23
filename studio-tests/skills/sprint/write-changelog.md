# 技能测试规范：/write-changelog

## 技能摘要

`/write-changelog` 是一个 Sonnet 层级的技能，它根据自上一个发布标签以来的 git 提交生成两份变更日志——一份内部变更日志和一份面向玩家的变更日志。在使用注入的历史记录之前，它会将每个提交归类为 Game 或 Framework / maintenance（Unclear 计为 Framework），只使用 Game 提交，并说明它使用了多少个提交中的多少个；如果 Game 提交为零，它会停止。如果完全没有历史记录（不是 git 仓库，或没有提交），它会跳过该检查并在 Phase 1 停止。它会读取 `production/sprints/` 中的冲刺计划和 `design/gdd/` 中的 GDD 以获取上下文，并将变更分类为 New Features、Improvements、Bug Fixes、Balance Changes、Technical Debt / Refactoring（仅内部变更日志）、Known Issues 和 Miscellaneous。内部变更日志以 Metrics 部分结尾，该部分统计没有任务引用的提交数。如果没有标签，它会将范围限定为 `git log --oneline -n 100`，而不是读取完整日志。不使用任何 director 门禁。该技能会询问“May I write this changelog to `docs/CHANGELOG.md`?”，并提供 append / overwrite / decline 选项。判定结果：写入后为 CHANGELOG WRITTEN，用户拒绝写入时为 COMPLETE，没有历史记录或没有属于游戏的提交时为 BLOCKED。

---

## 静态断言（结构性）

由 `/skill-test spec` 对照 SKILL.md 检查——无需 fixture。

- [ ] 具有必需的前置元数据字段：`name`、`description`、`argument-hint`、`user-invocable`、`allowed-tools`
- [ ] 具有 ≥2 个阶段标题
- [ ] 包含判定关键词：CHANGELOG WRITTEN、COMPLETE、BLOCKED
- [ ] 包含“May I write”措辞（技能会写入变更日志）
- [ ] 具有下一步交接（面向玩家的发布使用 `/patch-notes`，以及 `/release-checklist`）

---

## Director 门禁检查

无。变更日志生成是一项快速的汇编任务；不会调用任何门禁。

---

## Fixture 默认值

除非各自的 Fixture 另有说明，每个用例的 `project.yaml` 都设置 `modes.rigor: minimal` 和 `modes.automation: collaborative`，且没有 `project.local.yaml`。规则：`studio-tests/CLAUDE.md` § Fixture defaults。

---

## 测试用例

### 用例 1：正常路径——自上一个发布标签以来的多个冲刺

**Fixture：**
- Git 历史中有一个标签 `v0.3.0`；它是注入的标签列表中最新的标签
- 自该标签以来：跨冲刺 006、007、008 的 12 个提交——全部为 Game 提交（机制、内容、bug 修复），并提及出现在 `design/` 中的系统
- `production/sprints/sprint-006.md` 到 `sprint-008.md` 存在，并列出了其任务 ID 出现在提交消息中的故事
- `docs/CHANGELOG.md` 尚不存在

**输入：** `/write-changelog`

**预期行为：**
1. 技能将注入的提交归类为 Game 或 Framework / maintenance，并说明它使用了多少个提交中的多少个
2. 技能读取 `git log --oneline v0.3.0..HEAD`
3. 技能读取 `production/sprints/` 中冲刺 006–008 的冲刺计划，以获取变更背后的上下文
4. 技能将变更分类为 New Features、Improvements、Bug Fixes、Balance Changes、Technical Debt / Refactoring、Known Issues 和 Miscellaneous，并包含 Metrics 部分
5. 技能输出内部变更日志和面向玩家的变更日志
6. 技能询问“May I write this changelog to `docs/CHANGELOG.md`?”，选项为 [A] append、[B] overwrite、[C] no
7. 用户选择 [B]；文件被创建；判定为 CHANGELOG WRITTEN

**断言：**
- [ ] 变更日志覆盖 `v0.3.0..HEAD` 中的提交，且输出说明它使用了多少个注入提交中的多少个
- [ ] 条目使用该技能的分节集合——New Features、Improvements、Bug Fixes、Balance Changes、Technical Debt / Refactoring、Known Issues、Miscellaneous——而不是通用的 Features/Fixes 划分
- [ ] 在分类之前，读取 `production/sprints/` 中所覆盖冲刺的冲刺计划以获取上下文
- [ ] 两份变更日志都在“May I write”提示之前呈现，且在批准之前不写入任何内容
- [ ] 写入后判定为 CHANGELOG WRITTEN

---

### 用例 2：未找到 Git 标签——使用有界范围

**Fixture：**
- Git 仓库有 20 个提交且没有标签；全部 20 个都是 Game 提交
- 注入的标签列表为空
- `docs/CHANGELOG.md` 不存在

**输入：** `/write-changelog`

**预期行为：**
1. 技能找不到用于锚定范围的标签
2. 技能使用 `git log --oneline -n 100` 限定范围——它不会读取无界的完整日志
3. 全部 20 个提交都落在 100 个提交的界限内，因此窗口到达历史起点，技能无需请求起始引用
4. 技能说明它使用了多少个提交
5. 技能汇编分类后的变更日志，并在写入前询问“May I write”

**断言：**
- [ ] 没有 git 标签时技能不会报错
- [ ] 范围使用有界的 `git log --oneline -n 100` 读取，绝不使用无界的完整日志
- [ ] 全部 20 个提交都被覆盖，且技能不请求起始引用（界限到达第一个提交）
- [ ] 输出说明使用了 20 个提交中的多少个
- [ ] 尽管缺少标签，变更日志仍按分节组织

---

### 用例 3：提交消息没有任务 ID——按内容分类，在 Metrics 中计数

**Fixture：**
- 自上一个标签以来的 git 日志有 8 个 Game 提交
- 3 个提交引用了与冲刺故事匹配的任务 ID（例如 `[STORY-012]`）
- 5 个提交没有任务 ID：“tweak dash cooldown 0.8 -> 0.6”、“fix player clipping through ledge”、“add footstep sounds”、“level tweaks”、“combat cleanup”

**输入：** `/write-changelog`

**预期行为：**
1. 技能根据每个提交所更改的内容对其进行分类，无论它是否有任务 ID
2. “tweak dash cooldown 0.8 -> 0.6”归入 Balance Changes；“fix player clipping through ledge”归入 Bug Fixes
3. “combat cleanup”表示清理，且未指明修复、功能或调优，因此归入 Technical Debt / Refactoring——仅出现在内部变更日志中
4. “level tweaks”过于模糊，无法自信分类，归入 Miscellaneous
5. Metrics 部分报告 `Commits without task reference: 5`
6. 技能询问“May I write”，并在批准后写入

**断言：**
- [ ] 无论是否有任务 ID，提交都按内容分类——未标记的“tweak dash cooldown 0.8 -> 0.6”归入 Balance Changes，而不是单独的 no-ID 分组
- [ ] “combat cleanup”在内部变更日志中列于 Technical Debt / Refactoring 下，且不出现在面向玩家的变更日志中
- [ ] “level tweaks”过于模糊无法分类，列于 Miscellaneous 下
- [ ] Metrics 部分包含 `Commits without task reference: 5`
- [ ] 没有提交被静默丢弃——全部 8 个都出现在某个分节中

---

### 用例 4：已存在 CHANGELOG.md——新条目置于顶部，旧条目保留

**Fixture：**
- `docs/CHANGELOG.md` 已存在，包含 `v0.2.0` 和 `v0.3.0` 的分节
- 自 `v0.3.0` 标签以来存在新的 Game 提交

**输入：** `/write-changelog`

**预期行为：**
1. 技能汇编自 `v0.3.0` 以来的新条目
2. 在询问之前，技能检查 `docs/CHANGELOG.md` 是否存在——它存在，因此推荐 [A] append
3. 技能询问“May I write this changelog to `docs/CHANGELOG.md`?”，选项为 [A] append（推荐）、[B] overwrite、[C] no
4. 用户选择 [A]；新条目被置于文件顶部（最新在前）；`v0.2.0` 和 `v0.3.0` 分节保持完整；判定为 CHANGELOG WRITTEN

**断言：**
- [ ] 技能在询问之前检查 `docs/CHANGELOG.md` 是否存在，并因其存在而推荐 [A] append
- [ ] 提示提供 append、overwrite 和 decline 作为不同选项
- [ ] 选择 [A] 时，新条目被置于文件顶部（最新在前），而不是底部，也不是替换文件
- [ ] 写入的文件中保留现有的 `v0.2.0` 和 `v0.3.0` 条目

---

### 用例 5：门禁合规——无门禁；拒绝写入以 COMPLETE 结束

**Fixture：**
- Git 历史自上一个标签以来有 Game 提交
- `project.yaml` 设置 `modes.review_mode: full`

**输入：** `/write-changelog`

**预期行为：**
1. 技能汇编两份变更日志；不生成任何 director 门禁（该技能只解析 `automation`，从不解析 `review_mode`）
2. 技能从呈现变更日志直接进入写入提示
3. 用户选择 [C] No——我会手动复制
4. 技能停止且不写入；判定为 COMPLETE

**断言：**
- [ ] 无论审查模式如何，都不调用任何 director 门禁
- [ ] 输出不引用任何门禁结果
- [ ] 技能从呈现变更日志直接进入“May I write”提示
- [ ] 选择 [C] 时，不写入任何文件，判定为 COMPLETE，而不是 CHANGELOG WRITTEN

---

### 用例 6：来源停止——零个 Game 提交

**Fixture：**
- 注入的 30 个提交全部涉及框架或工具——主题如“fix: session-start hook timeout”、“docs: skill catalog”、“ci: cache the test runner”——且没有一个提及 `design/` 或代码根目录中的游戏系统
- `docs/CHANGELOG.md` 不存在

**输入：** `/write-changelog`

**预期行为：**
1. 技能对每个注入提交进行分类：0 个 Game，30 个 Framework / maintenance
2. 技能以“The git history in this repo does not appear to belong to [game] …”停止，并描述这些提交实际覆盖的内容
3. 不生成变更日志，也不写入任何内容；判定为 BLOCKED

**断言：**
- [ ] 输出说明分类结果——30 个提交中有 0 个是 Game 提交
- [ ] 输出包含“does not appear to belong to”停止语，而不是由框架提交构建的变更日志（不会从 hook 修复中复制出“Fixed an issue where …”）
- [ ] 不出现“May I write”提示，也不写入任何文件
- [ ] 判定为 BLOCKED——不是 COMPLETE，也不是 CHANGELOG WRITTEN

---

### 用例 7：无历史记录——不是 git 仓库

**Fixture：**
- 项目目录不是 git 仓库，因此两个注入的历史块都为空
- `docs/CHANGELOG.md` 不存在

**输入：** `/write-changelog`

**预期行为：**
1. 注入的提交列表为空，因此跳过来源检查——没有可分类的内容
2. Phase 1 的 `git rev-parse --is-inside-work-tree` 失败；技能输出“No git history found. A changelog is built from commits …”
3. 不生成也不写入任何内容；判定为 BLOCKED

**断言：**
- [ ] 不显示“does not appear to belong to”来源停止——空历史不是错误的历史
- [ ] 输出说明未找到 git 历史，并提供提交工作或直接提供变更列表的选项
- [ ] 不生成变更日志，不出现“May I write”提示，也不写入任何文件
- [ ] 判定为 BLOCKED

---

## 协议合规

- [ ] 将注入的提交归类为 Game 或 Framework / maintenance，并只使用 Game 提交
- [ ] 在汇编之前读取 git 日志和 `production/sprints/` 中的冲刺计划
- [ ] 在写入变更日志之前始终询问“May I write”
- [ ] 不调用任何 director 门禁
- [ ] 写入后判定为 CHANGELOG WRITTEN，拒绝写入时为 COMPLETE，没有历史记录或没有 Game 提交时为 BLOCKED
- [ ] 声明 `model: sonnet`——它编写面向玩家的文案

---

## 覆盖说明

- 尚无提交的 git 仓库（与用例 7 相同的 Phase 1 停止）未单独测试。
- 没有标签且提交超过 100 个（技能会说明这一点并请求起始引用，而不是扩大范围）未测试。
- 这些测试未明确区分合并提交与压缩提交；这是 git 日志解析阶段的实现细节。
- 对于面向玩家的输出，应在 `/write-changelog` 之后运行 `/patch-notes` 技能；该交接在 patch-notes 规范中验证。
