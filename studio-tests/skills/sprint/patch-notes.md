# 技能测试规范：/patch-notes

## 技能摘要

`/patch-notes` 是一个 Sonnet 层级的技能，它将一次发布中的变更转化为面向玩家的补丁说明。在读取任何历史记录之前，它会将最近的提交分类为 Game 或 Framework / maintenance（Unclear 计为 Framework），仅使用 Game 提交，并说明它使用了多少个提交中的多少个。它从 `production/releases/[version]/write-changelog.md`、`docs/CHANGELOG.md` 中该版本的条目，以及作为后备的、自上一个发布标签起的 `git log` 收集变更数据。它会检查是否存在语气指南（`.claude/docs/technical-preferences.md`、`docs/PATCH-NOTES-STYLE.md`、`design/community/tone-guide.md`）和补丁说明模板（`docs/patch-notes-template.md`、`.claude/docs/templates/patch-notes-template.md`），移除仅限内部的变更，并将其余内容翻译为玩家语言，采用 Brief、Detailed（默认）或 Full 风格——或者当存在模板时采用模板的结构，并说明使用了哪个模板。不使用任何 director 关卡。该技能会询问“May I write these patch notes to `docs/patch-notes/[version].md`, and an archive copy to `production/releases/[version]/patch-notes.md`?”——同时指明两个文件——并在获得批准后写入两者。判定结果：
COMPLETE（已生成并保存说明）或 BLOCKED（没有 changelog 数据且没有 git 历史，或历史中没有 Game 提交）。

---

## 静态断言（结构性）

由 `/skill-test spec` 针对 SKILL.md 进行检查——无需 fixture。

- [ ] 具有必需的 frontmatter 字段：`name`、`description`、`argument-hint`、`user-invocable`、`allowed-tools`
- [ ] 具有 ≥2 个阶段标题
- [ ] 包含判定关键词：COMPLETE、BLOCKED
- [ ] 包含“May I write”措辞（技能会写入补丁说明文件）
- [ ] 具有下一步交接（`/release-checklist`、community-manager 语气审查）

---

## Director 关卡检查

无。补丁说明生成是一项快速的汇编任务；不会调用任何关卡。

---

## Fixture 默认值

除非其自身的 Fixture 另有说明，每个用例的 `project.yaml` 都设置 `modes.rigor: minimal` 和 `modes.automation: collaborative`，且没有 `project.local.yaml`。规则：`studio-tests/CLAUDE.md` § Fixture defaults。

---

## 测试用例

### 用例 1：正常路径——Changelog 过滤为面向玩家的条目

**Fixture：**
- `docs/CHANGELOG.md` 有一个 `v0.4.0` 条目，包含 5 项：
  - “Add dual-wield melee system”（面向玩家）
  - “Fix crash on level transition”（面向玩家）
  - “Add enemy patrol AI”（面向玩家）
  - “Refactor input handler to use event bus”（仅限内部）
  - “Update dependency: Godot 4.6”（仅限内部）
- 自上一个标签以来的 git 历史包含这些条目背后的 Game 提交
- 不存在语气指南，也不存在补丁说明模板

**输入：** `/patch-notes v0.4.0`

**预期行为：**
1. 技能对最近的提交进行分类，并说明它使用了多少个提交中的多少个
2. 技能读取 `docs/CHANGELOG.md` 中的 `v0.4.0` 条目
3. 未找到语气指南，因此应用默认语气；未找到模板，因此使用内置的 Detailed 风格（默认的 `--style`）
4. 技能保留 3 个面向玩家的条目，移除 2 个内部条目
5. 技能用玩家语言重写这些条目（不含任务 ID，不含内部系统名称）
6. 技能呈现说明，附带按类别统计的变更数量以及被排除的内部变更列表
7. 技能询问“May I write these patch notes to `docs/patch-notes/v0.4.0.md`, and an archive copy to `production/releases/v0.4.0/patch-notes.md`?”
8. 用户批准；两个文件均被写入；判定 COMPLETE

**断言：**
- [ ] 说明中仅出现 3 个面向玩家的条目；2 个内部条目单独列为被排除项，供审查
- [ ] 条目以通俗语言撰写，不含内部任务 ID 或系统名称
- [ ] 说明使用内置的 Detailed 风格（Highlights、New Content、… Known Issues）——当未给出 `--style` 且不存在模板时的默认风格
- [ ] 在写入任何文件之前出现指明 `docs/patch-notes/v0.4.0.md` 的“May I write”提示
- [ ] 写入后判定为 COMPLETE

---

### 用例 2：无 Changelog 文件——回退到 git 历史

**Fixture：**
- `production/releases/v0.4.0/changelog.md` 和 `docs/CHANGELOG.md` 均不存在
- 标签 `v0.3.0` 存在；范围 `v0.3.0..HEAD` 包含 6 个 Game 提交和 2 个 Framework / maintenance 提交（一个涉及 hook，一个涉及 CI）

**输入：** `/patch-notes v0.4.0`

**预期行为：**
1. 技能对提交进行分类，保留 Game 提交，排除 2 个 framework 提交，并说明它使用了多少个提交中的多少个
2. 技能未找到 changelog 来源，并使用从 `v0.3.0` 到 HEAD 的 `git log` 作为后备
3. 技能不会以 BLOCKED 停止——“No changelog data found … Run `/write-changelog [version]` first”路径要求 git 历史也为空或不可用
4. 技能仅根据 Game 提交生成说明
5. 技能在写入前询问“May I write”

**断言：**
- [ ] 在 git 历史可用时，技能不会崩溃，也不会以 BLOCKED 停止
- [ ] 技能回退到从上一个标签（`v0.3.0`）到 HEAD 的 `git log`
- [ ] 输出说明使用了多少个提交中的多少个
- [ ] 2 个 framework / maintenance 提交不出现在补丁说明中
- [ ] 在写入任何文件之前出现“May I write”提示

---

### 用例 3：来自设计文件夹的语气指导——融入输出

**Fixture：**
- `docs/CHANGELOG.md` 有一个 `v0.4.0` 条目，包含面向玩家的条目；git 历史包含匹配的 Game 提交
- `design/community/tone-guide.md` 存在，指导内容为：“upbeat, encouraging tone; avoid passive voice”
- `docs/PATCH-NOTES-STYLE.md` 不存在，且 `.claude/docs/technical-preferences.md` 没有 tone、voice 或 style 字段
- 不存在补丁说明模板

**输入：** `/patch-notes v0.4.0`

**预期行为：**
1. 技能读取 changelog 条目
2. 技能检查三个语气来源，并找到 `design/community/tone-guide.md`
3. 技能提取该指南的指示，并将其应用于说明的语言和措辞，替代内置的默认语气
4. 结构保持内置的 Detailed 风格
5. 技能呈现说明，询问“May I write”，并在批准后写入

**断言：**
- [ ] 技能在 Phase 2b 中检查语气来源，包括 `design/community/tone-guide.md`
- [ ] 该语气指南的指示被应用，替代内置的默认语气
- [ ] 条目使用主动语态（“Fixed a crash when…”、“You can now…”），而非被动语态（“A crash was fixed”）
- [ ] 语气指导仅改变措辞——输出结构仍为 Detailed 风格

---

### 用例 4：存在补丁说明模板——使用模板而非内置风格

**Fixture：**
- `.claude/docs/templates/patch-notes-template.md` 存在，包含一个页眉块、`## New`、`## Fixed` 和 `## Known Issues` 章节，以及一个页脚
- `docs/CHANGELOG.md` 有一个 `v0.4.0` 条目，包含一个新功能和一个 bug 修复，两者均面向玩家；git 历史包含匹配的 Game 提交

**输入：** `/patch-notes v0.4.0 --style full`

**预期行为：**
1. 技能 glob `docs/patch-notes-template.md` 和 `.claude/docs/templates/patch-notes-template.md`；找到并读取第二个
2. 技能使用该模板作为输出结构，而非内置的 Brief / Detailed / Full 模板——即使传入了 `--style full`
3. 新功能放在 `## New` 下，修复放在 `## Fixed` 下
4. 模板的页眉和页脚被保留
5. 输出说明使用了该模板，且它替代了 `--style full`
6. 技能询问“May I write”，并在批准后写入

**断言：**
- [ ] 技能在生成之前 glob 两个模板位置
- [ ] 模板的结构替代内置风格——尽管有 `--style full`，也不出现 Full 风格中的“Developer Commentary”章节
- [ ] 新功能放在 `## New` 下，修复放在 `## Fixed` 下
- [ ] 模板的页眉和页脚在输出中被保留
- [ ] 输出注明使用了 `.claude/docs/templates/patch-notes-template.md`，且它替代了所请求的 `--style full`

---

### 用例 5：关卡合规——无关卡；community-manager 是独立的

**Fixture：**
- `docs/CHANGELOG.md` 有一个 `v0.4.0` 条目，包含面向玩家的条目；git 历史包含匹配的 Game 提交
- `project.yaml` 设置 `modes.review_mode: full`

**输入：** `/patch-notes v0.4.0`

**预期行为：**
1. 技能汇编补丁说明；不生成任何 director 关卡（该技能仅解析 `automation`，从不解析 `review_mode`）
2. 技能自我审查说明（Phase 5），然后呈现说明并请求写入
3. 下一步建议 `/release-checklist`，并在公开发布前将草稿分享给 community-manager 进行语气审查
4. 用户批准；说明被写入；判定 COMPLETE

**断言：**
- [ ] 无论 review mode 如何，都不调用任何 director 关卡
- [ ] 输出建议（但不要求）在发布前进行 community-manager 语气审查
- [ ] 技能从汇编和自我审查直接进入“May I write”提示
- [ ] 判定为 COMPLETE

---

### 用例 6：来源停止——零个 Game 提交

**Fixture：**
- `git log --oneline -20` 显示 20 个提交，全部涉及 framework 或 tooling——主题如“fix: session-start hook timeout”、“docs: skill catalog”、“ci: cache the test runner”——且没有一个在 `design/` 或代码根目录中指明游戏系统
- `production/releases/v0.4.0/changelog.md` 和 `docs/CHANGELOG.md` 均不存在

**输入：** `/patch-notes v0.4.0`

**预期行为：**
1. 在 Phase 2 之前，技能对采样的提交进行分类：0 个 Game，20 个 Framework / maintenance
2. 技能以“The git history in this repo does not appear to belong to [game] …”停止，描述这些提交实际涵盖的内容
3. 不生成任何说明，也不写入任何内容；判定 BLOCKED

**断言：**
- [ ] 输出指明分类结果——20 个提交中有 0 个是 Game 提交
- [ ] 输出包含“does not appear to belong to”停止信息，而非根据 framework 提交写出的说明（不出现来自 hook 修复的“Fixed an issue where …”行）
- [ ] 不出现“May I write”提示，也不写入任何文件
- [ ] 判定为 BLOCKED，而非 COMPLETE

---

### 用例 7：无 Changelog 数据——无 changelog 且无 git 历史

**Fixture：**
- `production/releases/v0.4.0/changelog.md` 和 `docs/CHANGELOG.md` 均不存在
- 项目目录不是 git 仓库，因此 `git log` 不返回任何内容

**输入：** `/patch-notes v0.4.0`

**预期行为：**
1. 采样的日志为空，因此跳过来源检查——没有可分类的内容
2. Phase 2 未找到 changelog 来源，也未找到 git 历史；技能输出“No changelog data found for v0.4.0. Run `/write-changelog v0.4.0` first to generate the internal changelog, then re-run `/patch-notes v0.4.0`.”
3. 不生成也不写入任何内容；判定 BLOCKED

**断言：**
- [ ] 不显示“does not appear to belong to”来源停止——空历史不是错误的历史
- [ ] 输出包含“No changelog data found for v0.4.0”，并推荐 `/write-changelog v0.4.0`
- [ ] 不生成任何说明，不出现“May I write”提示，也不写入任何文件
- [ ] 判定为 BLOCKED

---

## 协议合规

- [ ] 在读取历史之前运行来源检查，仅使用 Game 提交，并说明使用了多少个
- [ ] 在回退到 `git log` 之前读取该版本的 changelog 条目（`production/releases/[version]/write-changelog.md`、`docs/CHANGELOG.md`）
- [ ] 将条目过滤为仅面向玩家的条目，并列出被排除的内部变更供审查
- [ ] 用通俗语言重写条目，不含内部 ID
- [ ] 在写入补丁说明之前始终询问“May I write”
- [ ] 不调用任何 director 关卡
- [ ] 声明 `model: sonnet`——它撰写面向玩家的文案

---

## 覆盖说明

- 缺少版本参数（技能会在继续之前询问）的情况未测试。
- 所有 changelog 条目均为内部条目（零个面向玩家条目）的情况未测试。
- 用例 5 中提到的 community manager 咨询是建议性的；该步骤由单独的技能或人工审查处理。
