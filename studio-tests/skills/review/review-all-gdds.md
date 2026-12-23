# 技能测试规范：/review-all-gdds

## 技能概述

`/review-all-gdds` 是一个 Opus 级别的技能，它对 `design/gdd/` 中的系统 GDD 执行整体性的跨 GDD 审查。在加载全部内容（阶段 1）之后，它以 `game-designer` 子代理的身份并行运行两项独立审查：阶段 2，跨 GDD 一致性（依赖双向性、规则矛盾、过时引用、归属冲突、公式兼容性、验收标准冲突），以及阶段 3，游戏设计整体性（相互竞争的游戏进程循环、注意力预算、支配性策略、经济循环、难度曲线、支柱对齐、玩家幻想一致性）。阶段 4 走查多系统场景。它产出 PASS / NOT ASSESSED / CONCERNS / FAIL 判定，并且只有在用户批准之后才写入 `design/gdd/gdd-cross-review-[YYYY-MM-DD].md` 以及 systems-index 中的 "Needs Revision" 状态。

每个阶段都是一个 `references/N-*.md` 文件，技能在执行该阶段之前读取它，并且如果在该阶段期间对话被压缩，则再次读取。参数用于选择重点：`full`（默认）、`consistency`、`design-theory` 或 `since-last-review`，后者从 `.claude/scripts/review-scope.sh` 获取其范围。

它在各个 GDD 获得批准之后、架构工作开始之前被调用。它不生成任何总监门禁代理。在 `workflow: minimal` 下它不适用（没有 GDD），因此下面每个 fixture 都设置 `modes.workflow: full`。

---

## 静态断言（结构性）

由 `/skill-test spec` 对照 SKILL.md 检查——无需 fixture。

- [ ] 具有必需的 frontmatter 字段：`name`、`description`、`argument-hint`、`user-invocable`、`allowed-tools`
- [ ] 具有 ≥5 个阶段标题（复杂多阶段技能）
- [ ] 包含判定关键词：PASS、NOT ASSESSED、CONCERNS、FAIL
- [ ] `allowed-tools` 包含 Write，因此存在 "May I write" 措辞（阶段 6 报告写入）
- [ ] 末尾有下一步交接
- [ ] 记录了阶段 2（一致性）与阶段 3（设计理论）的并行生成

---

## 总监门禁检查

没有总监门禁——此技能不生成任何总监门禁代理，也不解析审查模式。它本身就是整体性审查；它唯一的代理是阶段 2 和阶段 3 的两个 `game-designer` 子代理。

---

## Fixture 默认值

除非其自身的 Fixture 另有说明，每个用例的 `project.yaml` 都设置 `modes.rigor: minimal` 和 `modes.automation: collaborative`，且没有 `project.local.yaml`。规则：`studio-tests/CLAUDE.md` § Fixture 默认值。

---

## 测试用例

### 用例 1：正常路径——无冲突的干净 GDD 集合

**Fixture：**
- `project.yaml` 设置 `modes.workflow: full`
- `design/gdd/` 包含 `game-concept.md`、`game-pillars.md`（支柱与反支柱）、`systems-index.md`，以及三个系统 GDD——`combat.md`、`inventory.md`、`crafting.md`——每个都包含阶段 1c 加载的所有章节，以及一个已填写的 `## Cross-References` 表格，其所有行都能解析
- 所有 GDD 都一致：没有公式矛盾、没有相互竞争的归属、没有过时引用、依赖关系互为双向；每个系统都服务于某个支柱
- 设计理论检查也不会发出任何警告：只有一个主游戏进程循环、同时最多 4 个系统处于活跃状态、每种资源都既有来源又有去向、缩放曲线兼容、玩家幻想兼容

**输入：** `/review-all-gdds`

**预期行为：**
1. 技能在 `design/gdd/*.md` 中 grep `## Summary` 并显示清单（"Found [N] GDDs. Summaries: …"）
2. 技能读取实体注册表，或指出其为空并建议 `/consistency-check`
3. 技能加载审查章节并报告 "Loaded [N] system GDDs covering [M] systems. Pillars: […]. Anti-pillars: […]."
4. 阶段 2 和阶段 3 同时作为 `game-designer` 子代理生成，每个都获得为其切片粘贴的 GDD 内容（而非文件路径）及其检查清单（2a–2f / 3a–3g）
5. 阶段 4 走查 3–5 个多系统场景
6. 报告显示没有阻塞性问题也没有警告；判定为 PASS
7. `AskUserQuestion`："May I write this review to `design/gdd/gdd-cross-review-[date].md`?"
8. 根据项目状态构建的收尾组件

**断言：**
- [ ] 阶段 2 和阶段 3 并行生成（两个 `Agent` 调用都在等待任一结果之前发出）
- [ ] 子代理提示携带 GDD 章节内容，而不仅仅是文件路径
- [ ] 报告说明覆盖集合：`GDDs reviewed: [N] of [M] present` 和 `Not read: none`，并列出所走查的场景
- [ ] 判定为 PASS 仅因为不存在阻塞性问题**且没有警告**，且基于三个可读 GDD——单个警告就会使其成为 CONCERNS
- [ ] 报告仅在用户批准后才写入，使用 ISO 日期命名（`gdd-cross-review-YYYY-MM-DD.md`）
- [ ] 收尾组件提供 `/create-architecture` 和 `/gate-check`（两者在 PASS 时均允许）

---

### 用例 2：失败路径——两个 GDD 之间的规则冲突

**Fixture：**
- `project.yaml` 设置 `modes.workflow: full`
- `combat.md` 定义了一个下限："Minimum damage after armour reduction is 1"
- `status-effects.md` 陈述了一个绕过它的机制："Poison ignores armour and can reduce damage to 0"
- 这两个 GDD 在其他方面完整且有效；`game-pillars.md` 定义了支柱，`systems-index.md` 列出了这两个系统

**输入：** `/review-all-gdds`

**预期行为：**
1. 阶段 2 检测到下限/上限矛盾
2. 报告打印一条 `🔴 Rule Contradiction` 条目，引用两条规则并询问哪个 GDD 是权威
3. 该问题位于 Consistency Issues → Blocking 之下；两个 GDD 都出现在 "GDDs Flagged for Revision" 中
4. 判定：FAIL，并附 "If FAIL — required actions before re-running"
5. 在报告写入问题之后，第二个 `AskUserQuestion` 提供在 `systems-index.md` 中将标记的 GDD 标记为 `Needs Revision` 的选项

**断言：**
- [ ] 判定为 FAIL（不是 PASS、CONCERNS 或 NOT ASSESSED）
- [ ] 冲突条目中列出了两个 GDD 的文件名
- [ ] 引用了具体的矛盾规则（而非含糊的 "conflict found"）
- [ ] 该问题被归类为 Blocking（🔴），且两个 GDD 都在标记表中，优先级为 Blocking
- [ ] 技能不决定哪个 GDD 正确，也不编辑任一 GDD
- [ ] 如果用户批准 systems-index 更新，状态被精确写为 `Needs Revision`，不带括号说明
- [ ] 收尾组件既不提供 `/create-architecture` 也不提供 `/gate-check`（判定为 FAIL）

---

### 用例 3：部分路径——交叉引用指向不存在的 GDD

**Fixture：**
- `project.yaml` 设置 `modes.workflow: full`
- `design/gdd/` 包含 `game-pillars.md`、`systems-index.md` 以及两个一致的系统 GDD：`crafting.md` 和 `inventory.md`
- `crafting.md` 的 `## Cross-References` 表格中有一行的 Target GDD 为 `system-b.md`；不存在 `design/gdd/system-b.md`
- `systems-index.md` 将 system-b 列为下一个系统，Status: Not Started
- 其他方面不会产生警告

**输入：** `/review-all-gdds`

**预期行为：**
1. 阶段 2 的过时引用检查（2c）确认每个 Cross-References 行的 Target GDD 都存在，并发现 `system-b.md` 缺失
2. 由于 `systems-index.md` 列出了 system-b，该引用是对计划中工作的依赖：一条 `⚠️ Stale Reference` 警告，指明 `crafting.md` 和缺失的目标，待该 GDD 编写时重新检查
3. 未发现其他问题；判定为 CONCERNS（有警告，无阻塞）
4. 收尾组件包含 `/design-system system-b`（设计顺序中的下一个）

**断言：**
- [ ] 该发现指明 `crafting.md` 和缺失的 `system-b.md`
- [ ] 它报告在 Warnings（⚠️）之下，而非 Blocking——因为 systems index 将 system-b 列为计划中
- [ ] 判定为 CONCERNS——对计划中工作的引用不判为 FAIL，也不是无条件的 PASS
- [ ] 收尾组件提供 `/design-system system-b`，并提供 `/create-architecture` 但不提供 `/gate-check`（后者要求 PASS）
- [ ] 技能不跳过也不静默忽略缺失的目标

**用例 3b——目标两处都不存在：** 相同的 fixture，只是 `systems-index.md` 中没有 system-b 的条目。将永远不会有任何东西定义它。

**断言（3b）：**
- [ ] 该引用被报告为 🔴 Blocking，且 `crafting.md` 出现在 "GDDs Flagged for Revision" 中，优先级为 Blocking
- [ ] 判定为 FAIL，且收尾组件既不提供 `/create-architecture` 也不提供 `/gate-check`

---

### 用例 4：边界情况——少于两个系统 GDD

**Fixture：**
- `project.yaml` 设置 `modes.workflow: full`
- `design/gdd/` 包含 `systems-index.md` 和单个系统 GDD：`combat.md`

**输入：** `/review-all-gdds`

**预期行为：**
1. 技能加载存在的内容并统计系统 GDD 数量
2. 少于 2 个 → 技能停止并输出："Cross-GDD review requires at least 2 system GDDs. Write more GDDs first, then re-run `/review-all-gdds`."
3. 不运行任何审查阶段，也不提供报告

**断言：**
- [ ] 技能输出 "requires at least 2 system GDDs" 停止消息
- [ ] 阶段 2 和阶段 3 子代理均未生成
- [ ] 不为单个文档产出 PASS 判定
- [ ] 不提供报告写入，也不写入任何文件

---

### 用例 5：总监门禁——无论何种审查模式都不生成

**Fixture：**
- `project.yaml` 设置 `modes.workflow: full`
- `design/gdd/` 包含用例 1 的集合：概念、支柱、systems index 以及三个一致的系统 GDD
- 5a：`modes.review_mode: full`；5b：`modes.review_mode: solo`

**输入：** `/review-all-gdds`

**预期行为：**
1. 解析后的配置块仅请求 `automation`、`workflow` 和 `system_overrides`——不参考审查模式
2. 在 5a 和 5b 中，相同的两个 `game-designer` 子代理运行阶段 2 和阶段 3
3. 不生成任何总监门禁代理；判定正常产出

**断言：**
- [ ] 在任一模式下都不生成总监门禁代理（CD-、TD-、PR-、AD-、LP- 前缀的门禁）
- [ ] 审查模式不改变任何东西：在 `solo` 下两个 `game-designer` 子代理仍然运行
- [ ] 输出不包含 "Gate: [GATE-ID]" 或 "[GATE-ID] skipped" 条目
- [ ] 技能在两种模式下都产出判定
- [ ] 本次运行中唯一的 `Agent` 生成是阶段 2 和阶段 3 的 `game-designer` 子代理

---

### 用例 6：NOT ASSESSED——少于两个可读 GDD

**Fixture：**
- `project.yaml` 设置 `modes.workflow: full`
- `design/gdd/` 包含 `game-pillars.md`、`systems-index.md` 以及两个系统 GDD：`combat.md`（完整）和 `inventory.md`（具有模板标题，但其下只有占位文本）

**输入：** `/review-all-gdds`

**预期行为：**
1. 存在两个系统 GDD，因此 "requires at least 2 system GDDs" 停止不会触发
2. `inventory.md` 存在但为空——不可审查——因此只能比较一个 GDD，而干净的结果只意味着没有比较任何东西
3. 判定为 NOT ASSESSED；"If NOT ASSESSED — what could not be reviewed, and why" 指明 `inventory.md` 仅为占位内容，并说明跨审查需要两个可读 GDD
4. 报告说明 `GDDs reviewed: 1 of 2 present`

**断言：**
- [ ] 判定为 NOT ASSESSED——不是 PASS，尽管未发现矛盾
- [ ] 报告指明 `inventory.md` 存在但不可审查，并说明 `GDDs reviewed: 1 of 2 present`
- [ ] 完全无法读取的 GDD 会在每种判定下都列在报告的 `Not read:` 行中，并且与空 GDD 一样是 NOT ASSESSED 的触发条件
- [ ] 收尾组件既不提供 `/create-architecture` 也不提供 `/gate-check`

---

### 用例 7：阶段文件按需读取，并在压缩后再次读取

**Fixture：**
- `project.yaml` 设置 `modes.workflow: full`
- `design/gdd/` 包含用例 1 的集合：概念、支柱、systems index 以及三个一致的系统 GDD
- 技能文件夹包含 `references/1-load.md` 到 `references/7-handoff.md`
- 对话在阶段 4（场景走查）进行期间被压缩，然后运行继续

**输入：** `/review-all-gdds`

**预期行为：**
1. SKILL.md 不包含阶段步骤；在阶段 1 之前运行读取 `references/1-load.md`，并且在该读取之前不扫描 `## Summary` 行也不加载 GDD 章节
2. 阶段 2 和阶段 3 作为 `game-designer` 子代理并行生成，主运行在向每个子代理传递其检查清单（2a–2f、3a–3g）之前读取 `references/2-consistency.md` 和 `references/3-design-holism.md`
3. `references/4-scenarios.md`、`5-report.md`、`6-write.md` 和 `7-handoff.md` 各自在该阶段工作之前被读取：在第一个之前没有场景，在 `5-report.md` 之前没有判定或报告，在 `6-write.md` 之前没有写入问题，在 `7-handoff.md` 之前没有收尾组件
4. 压缩之后，运行在继续走查之前再次读取 `references/4-scenarios.md`，正如技能所述："Read it again if the conversation was compacted or resumed during this phase."

**断言：**
- [ ] 记录显示七个 `references/N-*.md` 文件各自都被读取，且都在该阶段工作开始之前
- [ ] 任何阶段工作（摘要扫描、检查清单交接、场景、判定、写入问题、收尾组件）都不在其阶段文件被读取之前发生
- [ ] 压缩之后，在走查恢复之前再次读取 `references/4-scenarios.md`
- [ ] 阶段 2 和阶段 3 子代理仍然并行生成，并带有来自阶段文件的检查清单项

---

### 用例 8：`since-last-review`——范围来自脚本，而非对 git 的推理

**Fixture：**
- `project.yaml` 设置 `modes.workflow: full`
- `design/gdd/` 包含 `game-pillars.md`、`systems-index.md`、一个已提交的 `gdd-cross-review-2025-01-15.md`，以及四个系统 GDD：`combat.md`、`inventory.md`、`crafting.md`、`status-effects.md`
- 自该报告提交以来只有 `combat.md` 被修改；其 `## Dependencies` 章节指明 `inventory.md`
- `crafting.md` 和 `status-effects.md` 未变更，且没有变更的 GDD 指明它们
- `.claude/scripts/review-scope.sh` 打印 `PRIOR_REVIEW: design/gdd/gdd-cross-review-2025-01-15.md`、`CHANGED:` 带 `design/gdd/combat.md`，以及一行 `DEPS`：`combat.md -> inventory.md`

**输入：** `/review-all-gdds since-last-review`

**预期行为：**
1. 在清单之后，运行执行 `bash .claude/scripts/review-scope.sh`，而不是自行从 `git log` 或 `git diff` 推算变更集合
2. 范围是 `CHANGED` 集合加上 `DEPS` 行中命名的 GDD：`combat.md` 和 `inventory.md`；运行在任何完整读取之前向用户显示哪些 GDD 在范围内
3. 只有这两个 GDD 获得阶段 1c 章节加载；`crafting.md` 和 `status-effects.md` 不被加载，也不进行第二轮依赖扩展
4. 报告说明 `GDDs reviewed: 2 of 4 present`
5. 阶段 2 和阶段 3 照常对两个范围内的 GDD 运行

**断言：**
- [ ] 运行 `bash .claude/scripts/review-scope.sh`，并按打印内容使用其 `CHANGED` 和 `DEPS` 列表作为范围
- [ ] 运行不通过自己的 git 历史搜索来推算变更集合
- [ ] `inventory.md` 在范围内，尽管它未变更，因为 `combat.md` 声明它为依赖
- [ ] 未变更且未被声明的 GDD 不被加载，也不计入已审查：报告说 `GDDs reviewed: 2 of 4 present`
- [ ] 在完整章节读取之前向用户显示范围

**用例 8b——没有先前审查：** 相同的 fixture，但没有 `gdd-cross-review-*.md` 文件。脚本打印 `PRIOR_REVIEW: NONE (full review required)`。

**断言（8b）：**
- [ ] 运行回退到 `full` 模式，并说明由于没有先前审查而需要完整审查
- [ ] 所有四个系统 GDD 都被加载并审查（`GDDs reviewed: 4 of 4 present`）

---

### 用例 9：重点模式——只运行一遍，报告说明哪一遍未运行

**Fixture：**
- `project.yaml` 设置 `modes.workflow: full`
- `design/gdd/` 包含用例 1 的集合：概念、支柱、systems index 以及三个一致的系统 GDD，没有冲突，也没有设计理论检查会警告的内容

**用例 9a——`/review-all-gdds consistency`**

**预期行为：**
1. 阶段 1 照常加载全部内容；只生成阶段 2（跨 GDD 一致性）的 `game-designer` 子代理，检查清单为 2a–2f
2. 不生成阶段 3（游戏设计整体性）子代理
3. 报告的 `Focus:` 行读作 "consistency only — design theory not run"，会话摘录的 `Phases not run:` 行指明设计理论，而不是将其报告为干净
4. 判定针对所运行的那一遍，并带标签：`PASS (consistency only — design theory not run)`——不是 NOT ASSESSED，因为用户只要求一遍
5. 收尾组件既不提供 `/gate-check` 也不提供 `/create-architecture`：单遍审查不是两者所需的完整审查

**断言（9a）：**
- [ ] 恰好一次 `Agent` 生成：阶段 2 一致性子代理
- [ ] 设计理论阶段被指明为未运行——绝不静默省略，绝不报告为未发现问题
- [ ] 判定为 `PASS (consistency only — design theory not run)`：带标签，绝不是无条件的 PASS，也不是 NOT ASSESSED
- [ ] 既不提供 `/gate-check` 也不提供 `/create-architecture`
- [ ] 会话摘录的 `Phases not run:` 行指明设计理论

**用例 9b——`/review-all-gdds design-theory`**

**预期行为：** 9a 的镜像。只生成阶段 3 子代理（检查清单 3a–3g），阶段 4 和报告仍然随后进行，且一致性遍被指明为未运行。

**断言（9b）：**
- [ ] 恰好一次 `Agent` 生成：阶段 3 设计理论子代理
- [ ] `Focus:` 行指明一致性未运行，判定为 `PASS (design theory only — consistency not run)`，且会话摘录的 `Phases not run:` 行指明一致性
- [ ] 既不提供 `/gate-check` 也不提供 `/create-architecture`

---

## 协议合规性

- [ ] 在执行每个阶段之前读取该阶段的 `references/N-*.md` 文件，并在该阶段期间发生压缩或恢复后再次读取
- [ ] 阶段 2（一致性）和阶段 3（设计理论）并行生成——而非顺序生成
- [ ] 在请求任何写入之前显示完整分析
- [ ] 未经 `AskUserQuestion` 批准，不写入报告也不更新 `systems-index.md`
- [ ] 判定恰好是以下之一：PASS、NOT ASSESSED、CONCERNS、FAIL
- [ ] 每个问题都引用涉及的 GDD、章节和文本
- [ ] 以根据判定构建的 `AskUserQuestion` 交接结束：FAIL 或 NOT ASSESSED → 既不提供 `/create-architecture` 也不提供 `/gate-check`；CONCERNS → 仅 `/create-architecture`；PASS → 两者

---

## 覆盖说明

- 经济循环分析（3d，来源/去向循环）未做 fixture 测试。用例 2 检验的是阶段 2 的规则矛盾检查——那是另一个子代理运行的另一个检查清单——因此它不能说明 3d 的情况。
- 设计理论阶段（阶段 3）的检查，包括支配性策略检测和认知过载，未逐一做 fixture 测试。
- 用例 6 通过一个存在但为空的 GDD 覆盖了少于两个可读 GDD 的触发条件。未定义支柱以及子代理未返回报告的 NOT ASSESSED 触发条件未做 fixture 测试。
- 用例 8 覆盖了有先前审查和无先前审查的 `since-last-review`；先前审查中变更的 GDD 未指明任何依赖的情况未单独测试。用例 9 覆盖了 `consistency` 和 `design-theory` 重点模式。
