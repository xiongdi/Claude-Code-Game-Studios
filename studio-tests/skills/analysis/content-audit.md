# 技能测试规范：/content-audit

## 技能摘要

`/content-audit [system-name | --summary]` 将设计规范中指定的内容数量与已构建的内容进行对比。它读取 `design/gdd/systems-index.md` 以获取系统及其 MVP/优先级层级，当注册表中有条目时，从 `design/registry/entities.yaml` 的 `entities:` 和 `items:` 部分获取计划中的具名内容，并在完整读取所需的 GDD 之前，先用两次 grep 预扫描 GDD（Summary 是否存在，以及数字加内容名词的计数）（阶段 1）。随后，它针对每种内容类型对实现目录进行 glob 匹配——`assets/data/**/enemies/**`、`assets/data/**/items/**`、解析出的代码根目录下的场景文件等等（阶段 2）——并生成一张差距表 `System | Content Type | Specified | Found | Gap | Status`，每行的 Status 为 COMPLETE / IN PROGRESS / EARLY / NOT STARTED，带有 HIGH PRIORITY 标记，以及一行摘要（阶段 3）。完整报告仅在回答"May I write"之后才写入 `docs/content-audit-[YYYY-MM-DD].md`；`--summary` 不写入任何内容。`modes.workflow` 设定范围：`full` 审计每个 GDD 计数，`standard` 只审计必需 GDD 章节中的计数（并列出被排除的章节），而 `minimal` 没有可供审计的系统索引。运行以 COMPLETE 结束，或在缺少必需输入、范围内没有任何计数、或无法取得 Found 计数（代码根目录未解析）时以 `NOT ASSESSED — NO DATA` 结束——对于无法计算差距的运行，绝不给出 COMPLETE。不调用任何总监门禁。

---

## 静态断言（结构性）

由 `/skill-test spec` 对照 SKILL.md 检查——无需夹具。

- [ ] 具有必需的 frontmatter 字段：`name`、`description`、`argument-hint`、`user-invocable`、`allowed-tools`
- [ ] 具有 ≥2 个阶段标题
- [ ] 包含状态与结论关键词：COMPLETE、IN PROGRESS、EARLY、NOT STARTED、NOT ASSESSED
- [ ] 在可选写入 `docs/content-audit-[YYYY-MM-DD].md` 报告之前包含"May I write"
- [ ] 具有下一步交接（审阅差距表之后该做什么）

---

## 总监门禁检查

无。内容审计是一个分析型技能；不调用任何门禁。

---

## 夹具默认值

除非某个用例自己的夹具另有说明，否则每个用例的 `project.yaml` 都设置 `modes.rigor: minimal` 和 `modes.automation: collaborative`，且没有 `project.local.yaml`。规则：`studio-tests/CLAUDE.md` § 夹具默认值。

---

## 测试用例

### 用例 1：正常路径——所有指定内容均已存在

**夹具：**
- `modes.workflow` 解析为 `full`
- `design/gdd/systems-index.md` 列出 Enemies（MVP）和 Items（MVP）
- `design/registry/entities.yaml` 没有条目
- `design/gdd/enemies.md` 指定"4 enemy types: Grunt, Sniper, Tank, Boss"
- `design/gdd/items.md` 指定"3 items"
- `assets/data/enemies/` 包含 `grunt.json`、`sniper.json`、`tank.json`、`boss.json`
- `assets/data/items/` 包含 3 个物品 `.json` 文件

**输入：** `/content-audit`

**预期行为：**
1. 技能读取系统索引；空注册表被跳过，改用 GDD 扫描
2. 预扫描 grep 发现两个 GDD 都声明了内容计数；两者都被完整读取
3. 技能对 `assets/data/**/enemies/**` 和 `assets/data/**/items/**` 进行 glob 匹配
4. 差距表：Enemies — Specified 4，Found 4，Gap 0，COMPLETE；Items — Specified 3，Found 3，Gap 0，COMPLETE
5. 摘要行：指定 7，找到 7，总体差距 0%
6. 技能呈现该表并询问"May I write the full report to `docs/content-audit-[YYYY-MM-DD].md`?"
7. 输出以 `Verdict: COMPLETE — content audit finished.` 结束

**断言：**
- [ ] 差距表使用 System、Content Type、Specified、Found、Gap、Status 列
- [ ] 两行都显示 Specified = Found、Gap 0 且 Status 为 COMPLETE
- [ ] 摘要行报告指定 7、找到 7 且差距 0%
- [ ] 未提出任何 HIGH PRIORITY 标记
- [ ] 在"May I write"询问得到肯定回答之前不写入任何文件

---

### 用例 2：发现差距——MVP 敌人内容刚刚起步

**夹具：**
- `modes.workflow` 解析为 `full`
- `design/gdd/systems-index.md` 将 Enemies 标记为 MVP
- `design/gdd/enemies.md` 指定"3 enemy types: Grunt, Sniper, Boss"
- `assets/data/enemies/` 仅包含 `grunt.json`

**输入：** `/content-audit enemies`

**预期行为：**
1. 单系统审计：技能跳过预扫描并完整读取 `design/gdd/enemies.md`
2. 技能找到 1 个敌人定义文件
3. 差距表行：Enemies — Specified 3，Found 1，Gap 2，Status EARLY（33%）
4. Enemies 被标记为 HIGH PRIORITY：状态为 EARLY 且标记为 MVP
5. 技能询问"May I write the full report to `docs/content-audit-[YYYY-MM-DD].md`?"；若回答是，报告的 HIGH PRIORITY Gaps 章节会列出 Enemies 及其理由
6. 下一步包括"Run `/create-stories [epic-slug]` for each HIGH PRIORITY gap."

**断言：**
- [ ] 显示 Specified（3）、Found（1）和 Gap（2）
- [ ] 3 个中有 1 个（33%）时 Status 为 EARLY，而非 IN PROGRESS 或 NOT STARTED
- [ ] Enemies 因处于 EARLY 且标记为 MVP 而被标记为 HIGH PRIORITY
- [ ] 技能现在就标记该差距；它不假定内容会在之后添加
- [ ] 下一步指向针对该 HIGH PRIORITY 差距的 `/create-stories`

---

### 用例 3：无设计输入——没有可供审计的依据

**夹具：**
- `modes.workflow` 解析为 `full`
- `design/gdd/systems-index.md` 不存在
- `design/gdd/` 不包含任何 GDD
- `design/registry/entities.yaml` 没有条目

**输入：** `/content-audit`

**预期行为：**
1. 技能将其输入记录为 FOUND / ABSENT；系统索引、GDD 和注册表条目均为 ABSENT
2. 每个必需输入均为 ABSENT，因此技能停止
3. 输出报告 `NOT ASSESSED — NO DATA`，指出缺失的系统索引和 GDD，以及生成它们的技能（`/map-systems`、`/design-system`）
4. 不生成差距表，也不生成差距百分比（无除以零）
5. 不提供报告写入，也不写入任何文件

**断言：**
- [ ] 结论为 `NOT ASSESSED — NO DATA`，而非 COMPLETE
- [ ] 不生成差距表或总体差距百分比
- [ ] 输出指出缺失的输入以及生成它们的技能
- [ ] 不出现"May I write"提示，也不写入任何文件

---

### 用例 3b：任何地方都没有计数——GDD 存在但均未给出计数

**夹具：**
- `modes.workflow` 解析为 `full`
- `design/gdd/systems-index.md` 列出 Core Loop
- `design/gdd/core-loop.md` 有 `## Summary` 且仅描述机制——没有内容计数，也没有具名列表
- `design/registry/entities.yaml` 没有条目

**输入：** `/content-audit`

**预期行为：**
1. 系统索引和 GDD 均为 FOUND，因此技能不会在输入不足检查处停止
2. 扫描 (b) 无匹配；`core-loop.md` 有 Summary，因此被记为"No auditable content counts"，而不进行完整读取
3. 没有任何行带有 Specified 计数，因此不计算 Gap、Status 或总体差距百分比（Specified 为 0）
4. 运行以 `Verdict: NOT ASSESSED — NO DATA` 结束，说明没有 GDD 给出计数，并指出 `/design-system` 以添加计数

**断言：**
- [ ] 不计算总体差距百分比，也没有任何行被标记为 COMPLETE
- [ ] 结论为 `NOT ASSESSED — NO DATA`，绝不在空差距表上给出 COMPLETE
- [ ] 输出说明没有 GDD 给出计数，并指出 `/design-system`

---

### 用例 4：边界情况——一个没有 Summary 的 GDD 描述了内容但未给出计数

**夹具：**
- `modes.workflow` 解析为 `full`
- `design/gdd/systems-index.md` 列出 Enemies 和 Quests
- `design/gdd/enemies.md` 有 `## Summary` 并指定"3 enemy types: Grunt, Sniper, Boss"；`assets/data/enemies/` 包含全部 3 个
- `design/gdd/quests.md` 没有 `## Summary` 章节，并称游戏有"a handful of side quests"，没有数字或具名列表
- 用户对报告写入回答是

**输入：** `/content-audit`

**预期行为：**
1. 技能对 `design/gdd/*.md` 进行 glob 匹配以确定分母：N = 3，因为该 glob 也计入了 `systems-index.md`（在步骤 1 中读取；它没有 `## Summary`）；Summary grep 仅匹配 `enemies.md`；内容计数 grep 也仅匹配 `enemies.md`
2. 对缺失的 Summary 采取失败开放（fail open），技能完整读取 `quests.md`，而不是将其视为超出范围——失败开放规则优先于内容计数收窄
3. 技能将 Quests 内容类型记录为"Unspecified"并标记为设计差距；它不编造计数
4. Enemies 行为 COMPLETE（3 个中 3 个）
5. 写入的报告 `docs/content-audit-[YYYY-MM-DD].md` 在"Unspecified Content Counts"下列出 `quests.md`
6. 报告注明计数是基于文件扫描的近似值

**断言：**
- [ ] `quests.md` 因缺少 `## Summary` 而被完整读取，即使内容计数 grep 未匹配它
- [ ] Quests 内容被记录为"Unspecified"，绝不给出估计计数
- [ ] 报告的 Unspecified Content Counts 章节指出 `quests.md`
- [ ] Enemies 行仍被正常审计（Specified 3，Found 3，COMPLETE）
- [ ] 报告带有近似值说明

---

### 用例 5：门禁合规——无门禁；可选报告需要批准

**夹具：**
- `project.yaml`：`modes.workflow: full`，`modes.review_mode: full`
- GDD 指定 10 个内容项；在实现目录中找到 9 个

**输入：** `/content-audit`

**预期行为：**
1. 技能读取设计输入并扫描实现；生成差距表
2. 无论审阅模式如何，都不调用任何总监门禁
3. 技能在任何写入之前呈现差距表和摘要
4. 技能询问"May I write the full report to `docs/content-audit-[YYYY-MM-DD].md`?"
5. 如果用户回答否，则不写入任何内容；任何资产文件都不会被修改

**断言：**
- [ ] 在任何审阅模式下都不调用总监门禁
- [ ] 呈现差距表而不自动写入任何文件
- [ ] 提供写入 `docs/content-audit-[YYYY-MM-DD].md` 报告的选项，但不强制
- [ ] 技能不修改任何资产文件

---

### 用例 6：标准工作流——仅审计必需章节中的计数

**夹具：**
- `modes.workflow` 解析为 `standard`
- `design/gdd/systems-index.md` 列出 Enemies（MVP）
- `design/gdd/enemies.md` 的 `## Detailed Design` 指定"3 enemy types: Grunt, Sniper, Boss"；其 `## Tuning Knobs` 章节提到"2 elite variants"
- `assets/data/enemies/` 包含 `grunt.json`、`sniper.json`、`boss.json`

**输入：** `/content-audit`

**预期行为：**
1. `## Detailed Design`（`standard` 下的必需章节）中的计数被审计：Enemies — Specified 3，Found 3，Gap 0，COMPLETE
2. "2 elite variants"计数位于 `## Tuning Knobs`，`standard` 不要求该章节；它不获得差距行，并被列为在此层级未审计
3. 输出以 `Verdict: COMPLETE — content audit finished.` 结束

**断言：**
- [ ] Detailed Design 计数被审计，Enemies 行为 COMPLETE
- [ ] Tuning Knobs 计数不在差距表或总计中
- [ ] 输出指出 Tuning Knobs 计数在 `standard` 下未审计，而不是静默丢弃

---

### 用例 7：最小工作流——没有可供审计的系统索引

**夹具：**
- `project.yaml`：`modes.rigor: minimal`（`workflow` 解析为 `minimal`）
- `design/game-brief.md` 存在；`design/gdd/systems-index.md` 不存在

**输入：** `/content-audit`

**预期行为：**
1. 系统索引为 ABSENT，这在 `minimal` 下是正常的
2. 输出报告 `NOT ASSESSED — NO DATA`，指出缺失的系统索引以及创建它的 `/map-systems`
3. 无差距表、无差距百分比、无报告写入

**断言：**
- [ ] 结论为 `NOT ASSESSED — NO DATA`，而非 COMPLETE
- [ ] 输出指出 `design/gdd/systems-index.md` 缺失，并指出 `/map-systems` 是生成它的技能
- [ ] 不计算差距百分比，也不写入任何文件

---

### 用例 8：代码根目录未解析——未取得关卡计数

**夹具：**
- `modes.workflow` 解析为 `full`
- `project.yaml` 没有 `engine.name`；`.claude/docs/technical-preferences.md` 写着 `[TO BE CONFIGURED]`；`src/` 和 `Source/` 都存在，因此目录树无法决定根目录
- `design/gdd/systems-index.md` 列出 Levels（MVP）和 Enemies（MVP）
- `design/gdd/levels.md` 指定"6 levels"；`design/gdd/enemies.md` 指定"3 enemy types: Grunt, Sniper, Boss"
- `assets/data/enemies/` 包含 3 个敌人文件；`assets/` 下不存在场景文件

**输入：** `/content-audit`

**预期行为：**
1. Enemies 从 `assets/data/` 审计：Specified 3，Found 3，COMPLETE
2. 关卡扫描需要代码根目录，而该目录未解析：Levels 行的 Found 为 `NOT ASSESSED — code root unresolved`——不是 0，其 Status 也不是 NOT STARTED
3. Levels 不获得 HIGH PRIORITY 标记，且不进入两项摘要总计；摘要会指出它
4. 运行以 `Verdict: NOT ASSESSED — NO DATA` 结束，指出未解析的代码根目录

**断言：**
- [ ] Levels 行显示 `NOT ASSESSED — code root unresolved`，绝不是 Found 0 或 NOT STARTED
- [ ] 摘要总计排除 Levels 并说明这一点
- [ ] 结论为 NOT ASSESSED，而非 COMPLETE

---

## 协议合规

- [ ] 在扫描实现之前读取系统索引、注册表（当有条目时）以及范围内的 GDD
- [ ] 没有 `## Summary` 的 GDD 即使内容计数 grep 未匹配也会被完整读取
- [ ] 应用解析出的 `modes.workflow`：`standard` 仅审计必需 GDD 章节中的计数，并指出任何被排除的计数
- [ ] 差距表显示 System、Content Type、Specified、Found、Gap、Status
- [ ] 行 Status 为以下之一：COMPLETE、IN PROGRESS、EARLY、NOT STARTED；无法取得 Found 的行标记为 `NOT ASSESSED` 且不进入总计
- [ ] 仅在"May I write"之后写入，且仅写入 `docs/content-audit-[YYYY-MM-DD].md`；`--summary` 不写入任何内容
- [ ] 缺少必需输入、范围内没有计数、或未取得 Found 计数时，产生 `NOT ASSESSED — NO DATA`，绝不产生计算出的差距百分比或 COMPLETE
- [ ] 不调用任何总监门禁
- [ ] 在 Unity 上，每个内容 glob 也会在 `Assets/` 下运行且不带 `data/` 段（例如 `Assets/**/Items/**`、`*Item*.asset`）——Unity 项目的物品、能力、任务和对话绝不会因仅扫描 `assets/data/` 而被报告为 NOT STARTED

---

## 覆盖说明

- `--summary` 模式（打印表格、不写入任何内容、以"Run `/content-audit` without `--summary` to write the full report."结束）没有单独的用例。
- Unity 关卡在代码根目录下找到（`Assets/`、`*.unity`），其他内容类型在 `Assets/` 下找到（已在协议合规中断言）；Unreal 关卡在 `Content/` 下找到（`*.umap`，数据资产为 `*.uasset`）；两个引擎都没有单独的用例。
- 资产命名、大小和格式合规是 `/asset-audit` 的职责，而非本技能的职责。
