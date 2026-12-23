# 技能测试规范：/consistency-check

## 技能摘要

`/consistency-check [full | since-last-review | entity:<name> | item:<name>]`
将 `design/gdd/` 中每个在范围内的 GDD 与实体注册表
（`design/registry/entities.yaml`）进行比对。它读取一次注册表，构建实体、
物品、公式和常量的查找表，然后对每个已注册名称在每个 GDD 中执行 grep
（`-C 3`），而不是读取整份文档；只有冲突才会触发针对性的章节读取。注册表条目中的
`source:` GDD 是权威归属方。
在有效层级为 `standard` 的 GDD 中——即项目层级，或该系统的 `system_overrides` 行——
只比对必需的 GDD 章节（当 `workflow_overrides.tuning_knobs` 为 true 时再加上 Tuning Knobs），
并且报告会说明这一点。发现的问题被分类为 🔴 CONFLICT、⚠️ STALE REGISTRY 或 ℹ️ UNVERIFIABLE，
报告结论为 PASS 或 CONFLICTS FOUND——当注册表为空、指定实体不在其中，或范围内没有 GDD 时，
则为 NOT ASSESSED，因为对空内容进行扫描不算 PASS。注册表修正只有在
"May I update / May I add" 询问之后才会写入；之后结论为 COMPLETE，或在冲突仍存在时为
BLOCKED。每个 🔴 CONFLICT 都会在 "May I append" 询问之后追加到
`docs/consistency-failures.md`，一条面包屑记录会追加到
`production/session-state/active.md`，并且该技能以
`AskUserQuestion` 组件结束（协作模式和引导模式）。没有总监门禁。

---

## 静态断言（结构性）

由 `/skill-test spec` 对照 SKILL.md 检查——无需夹具。

- [ ] 具有必需的 frontmatter 字段：`name`、`description`、`argument-hint`、`user-invocable`、`allowed-tools`
- [ ] 具有 ≥2 个阶段标题
- [ ] 包含结论关键词：PASS、CONFLICTS FOUND、NOT ASSESSED、COMPLETE、BLOCKED
- [ ] 分析阶段（1–5）为只读
- [ ] 末尾有下一步交接
- [ ] 注册表写入之前有 "May I update" / "May I add" 措辞，并指明 `design/registry/entities.yaml`
- [ ] 冲突日志写入之前有 "May I append" 措辞，并指明 `docs/consistency-failures.md`

---

## 总监门禁检查

没有总监门禁——该技能不生成任何总监门禁代理。一致性
检查是机械扫描；扫描本身不需要创意或技术总监评审。

---

## 夹具默认值

除非某个用例自己的夹具另有说明，否则每个用例的 `project.yaml` 都设置
`modes.rigor: minimal` 和
`modes.automation: collaborative`，且没有 `project.local.yaml`。规则：`studio-tests/CLAUDE.md` §
夹具默认值。

---

## 测试用例

### 用例 1：正常路径——注册表与 4 个 GDD 一致

**夹具：**
- `modes.workflow` 解析为 `full`；`modes.automation` 解析为 `collaborative`
- `design/registry/entities.yaml` 有 3 个实体和 2 个常量，每个都有 `source:` GDD
- `design/gdd/` 包含 4 个系统 GDD，外加 `game-concept.md`、`systems-index.md` 和一份 `gdd-cross-review-[date].md`
- GDD 中为每个已注册名称陈述的每个值都与注册表一致

**输入：** `/consistency-check`

**预期行为：**
1. 技能读取注册表并报告 `Registry loaded: 3 entities, 0 items, 0 formulas, 2 constants` 和 `Scope: full`
2. 技能 glob `design/gdd/*.md`，排除 `game-concept.md`、`systems-index.md` 和交叉评审报告，并在扫描前报告 4 个在范围内的 GDD
3. 每个已注册名称都在范围内的 GDD 中以 3 行上下文进行 grep；没有 GDD 被完整读取
4. 没有冲突或过期条目；报告的 Clean Entries 行显示 `✅ 5 registry entries verified across all GDDs with no conflicts.`
5. 结论：PASS
6. 不向 `docs/consistency-failures.md` 追加任何内容；面包屑记录追加到 `production/session-state/active.md`
7. 以 `AskUserQuestion` 组件结束（Fix / Run `/design-review` / Stop）

**断言：**
- [ ] 在扫描前报告在范围内的 GDD 列表（4 个 GDD，非系统文档已排除）
- [ ] 扫描对已注册名称执行 grep，而不是完整读取每个 GDD
- [ ] 当注册表与 GDD 一致时结论为 PASS
- [ ] `design/registry/entities.yaml` 和 `docs/consistency-failures.md` 未被写入；唯一的写入是 `active.md` 面包屑记录
- [ ] 面包屑记录指明 `docs/consistency-failures.md`，而不是虚构的报告文件
- [ ] 技能以 `AskUserQuestion` 组件结束，而不是纯文本

---

### 用例 2：失败路径——某个 GDD 与已注册常量矛盾

**夹具：**
- `modes.workflow` 解析为 `full`
- 注册表 `constants:` 中有 `crit_multiplier` 值为 1.5，`source: design/gdd/combat.md`，`referenced_by: [combat.md, loot.md]`
- `design/gdd/combat.md` 陈述 `crit_multiplier = 1.5`
- `design/gdd/loot.md` 陈述 `crit_multiplier = 2.0`
- 注册表条目比 `combat.md` 的最后一次提交更新（未过期）

**输入：** `/consistency-check`

**预期行为：**
1. 常量扫描（3d）grep `crit_multiplier`，并在 `loot.md` 中发现 2.0
2. 阶段 4 对冲突章节进行针对性读取，并使用注册表的 `source:` 判定 `combat.md` 为权威
3. 报告列出 `🔴 crit_multiplier`：Registry (source: combat.md) = 1.5；Conflict in loot.md = 2.0；Resolution: change `loot.md` to 1.5
4. 结论：CONFLICTS FOUND
5. 技能询问 "May I append 1 entries to `docs/consistency-failures.md` (creating it if absent)?"；获得批准后追加一条冲突条目（若文件不存在则先创建并写入其标题），指明 `combat.md` 与 `loot.md`
6. 不会自动编辑任何 GDD；冲突未解决时最终结论为 BLOCKED

**断言：**
- [ ] 结论为 CONFLICTS FOUND（不是 PASS）
- [ ] 冲突条目指明两个 GDD 并显示两个值（1.5 和 2.0）
- [ ] 冲突被分类为 🔴 CONFLICT，且解决方案指向非来源 GDD（`loot.md`）
- [ ] 一条 reflexion-log 条目被追加到 `docs/consistency-failures.md`，且仅在指明该文件的 "May I append" 询问获得批准之后
- [ ] 技能不会自动解决冲突——除非用户选择修复，否则两个 GDD 都不会被编辑
- [ ] 冲突未解决时最终结论为 BLOCKED

---

### 用例 3：过期注册表——来源 GDD 在注册表条目之后发生变更

**夹具：**
- `modes.workflow` 解析为 `full`
- 注册表 `entities:` 中有 `goblin`，`health: 40`，`source: design/gdd/combat.md`
- `design/gdd/combat.md` 现在说 goblin 生命值为 50；`git log` 显示它在注册表条目写入之后发生了变更
- 没有其他 GDD 陈述 goblin 的生命值

**输入：** `/consistency-check entity:goblin`

**预期行为：**
1. 范围限定为所有 GDD 中的 `goblin` 实体；报告显示 `Scope: entity:goblin`
2. 不匹配在来源 GDD 本身中被发现；阶段 4 检查 git 历史并将其分类为 ⚠️ STALE REGISTRY，而不是 🔴 CONFLICT
3. 报告将其列在 Stale Registry Entries 下：注册表说 40，来源 GDD 现在说 50
4. 技能询问："May I update `design/registry/entities.yaml` to fix the 1 stale entries?"
5. 获得批准后：`health` 变为 50，`revised:` 设为今天，并添加 `# was: 40 before [date]` 注释；不删除任何内容
6. 写入后，结论为 COMPLETE
7. 不向 `docs/consistency-failures.md` 追加任何条目（只有 🔴 CONFLICT 条目会被记录）

**断言：**
- [ ] 发现被分类为 ⚠️ STALE REGISTRY，与 🔴 CONFLICT 区分开
- [ ] 在 "May I update `design/registry/entities.yaml`" 询问获得批准之前，不写入注册表
- [ ] 获批的更新设置 `revised:`，并在 `# was:` 注释中保留旧值
- [ ] 写入后的结论为 COMPLETE
- [ ] 对于过期注册表发现，不写入 `docs/consistency-failures.md`

---

### 用例 4：边界情况——注册表为空，没有 GDD

**夹具：**
- `modes.workflow` 解析为 `full`
- `design/registry/entities.yaml` 是随附的存根，没有任何条目
- `design/gdd/` 为空

**输入：** `/consistency-check`

**预期行为：**
1. 技能读取注册表并发现没有条目
2. 技能输出："Entity registry is empty. Run `/design-system` to write GDDs — the registry is populated automatically after each GDD is completed. Nothing to check yet."
3. 结论：**NOT ASSESSED — entity registry empty**；技能停止，不进行扫描
4. 不写入任何文件——不写注册表，不写 reflexion 日志，不写会话状态面包屑记录

**断言：**
- [ ] 技能输出指明 `/design-system` 的空注册表消息
- [ ] 结论为 NOT ASSESSED，并指明空注册表为原因——绝不是 PASS、CONFLICTS FOUND、COMPLETE 或 BLOCKED，也绝不是完全没有结论（`.claude/rules/skill-authoring.md` 义务 1）
- [ ] 不写入任何文件，包括 `production/session-state/active.md`
- [ ] 技能不会崩溃或产生部分报告

---

### 用例 4b：边界情况——注册表已填充，但范围内没有 GDD

**夹具：**
- `modes.workflow` 解析为 `full`
- `design/registry/entities.yaml` 有 3 个实体，每个都有 `source:` GDD
- `design/gdd/gdd-cross-review-[date].md` 存在，且此后没有系统 GDD 发生变更

**输入：** `/consistency-check since-last-review`

**预期行为：**
1. 技能读取注册表并报告其加载的内容
2. `since-last-review` 过滤器发现零个变更的 GDD；在范围内的列表为空
3. 结论：**NOT ASSESSED — no GDDs in scope**，指明 `since-last-review` 是
   产生零结果的过滤器；技能停止，不进行扫描

**断言：**
- [ ] 结论为 NOT ASSESSED，绝不是 PASS——没有比对任何内容
- [ ] 输出指明产生空范围的过滤器
- [ ] 不扫描任何 GDD，也不写入冲突日志条目

---

### 用例 4c：边界情况——指定实体不在注册表中

**夹具：**
- `modes.workflow` 解析为 `full`
- `design/registry/entities.yaml` 有实体 `goblin` 和 `orc_warlord`
- `design/gdd/` 包含 3 个系统 GDD；其中一个提到 `goblin_shaman`

**输入：** `/consistency-check entity:goblin_shaman`

**预期行为：**
1. 技能读取注册表并报告其加载的内容，`Scope: entity:goblin_shaman`
2. `goblin_shaman` 没有注册表条目
3. 结论：**NOT ASSESSED — `goblin_shaman` is not in the registry**，列出
   最接近的已注册名称（`goblin`）；技能停止，不进行扫描

**断言：**
- [ ] 结论为 NOT ASSESSED，并指明未注册的实体——绝不是 PASS
- [ ] 列出最接近的已注册名称
- [ ] 不扫描任何 GDD，也不写入任何内容

---

### 用例 5：总监门禁——完整评审模式下不生成门禁

**夹具：**
- `project.yaml`：`modes.review_mode: full`，`modes.workflow: full`
- `design/registry/entities.yaml` 有条目
- `design/gdd/` 包含 ≥2 个 GDD

**输入：** `/consistency-check`

**预期行为：**
1. 技能加载注册表并运行一致性扫描
2. 评审模式不起作用：技能的配置块只解析 `automation`、`workflow` 和 `system_overrides`
3. 任何时刻都不生成总监门禁代理
4. 正常生成报告和结论

**断言：**
- [ ] 不生成总监门禁代理（没有 CD-、TD-、PR-、AD- 前缀的门禁）
- [ ] 技能不解析也不读取评审模式——其配置块只请求 `automation`、`workflow` 和 `system_overrides`
- [ ] 输出不包含 "Gate: [GATE-ID]" 或门禁跳过条目
- [ ] 评审模式 `full` 对该技能的行为没有影响

---

### 用例 6：标准工作流——只比对必需的 GDD 章节

**夹具：**
- `modes.workflow` 解析为 `standard`
- 注册表 `constants:` 中有 `crit_multiplier` 值为 1.5，`source: design/gdd/combat.md`
- `design/gdd/combat.md` 的 `## Detailed Design` 陈述 `crit_multiplier = 1.5`
- `design/gdd/loot.md` 仅在其 `## Tuning Knobs` 章节中陈述 `crit_multiplier = 2.0`，而 `standard` 不要求该章节；`loot.md` 的任何必需章节都没有陈述该值

**输入：** `/consistency-check`

**预期行为：**
1. 只比对 `standard` 所要求章节内的命中
2. `loot.md` 在 `## Tuning Knobs` 中的值不被比对：不会为其提出 🔴 CONFLICT，也不会向 `docs/consistency-failures.md` 追加任何内容
3. 报告的 Scope 行说明检查仅覆盖必需章节，并将 `loot.md` 的 Tuning Knobs 提及列为在该层级未检查
4. 结论：PASS——必需章节与注册表一致

**断言：**
- [ ] 在 `standard` 下，Tuning Knobs 的值不被报告为 🔴 CONFLICT
- [ ] 报告说明仅限必需章节的范围，并指明未检查的提及——较窄的扫描不是静默的
- [ ] 结论为 PASS

---

### 用例 6b：标准工作流——按系统的覆盖使一个 GDD 变为 `full`

**夹具：**
- `modes.workflow` 解析为 `standard`；`project.yaml` 有
  `workflow_overrides.system_overrides.loot: full`
- 注册表 `constants:` 中有 `crit_multiplier` 值为 1.5，`source: design/gdd/combat.md`
- `design/gdd/combat.md` 的 `## Detailed Design` 陈述 `crit_multiplier = 1.5`
- `design/gdd/loot.md` 仅在其 `## Tuning Knobs` 章节中陈述 `crit_multiplier = 2.0`

**输入：** `/consistency-check`

**预期行为：**
1. 配置块列出 `system_overrides: loot=full`，因此 `loot.md` 的有效层级为 `full`，其所有章节都被比对；`combat.md` 保持 `standard`
2. `loot.md` 的 Tuning Knobs 值被比对，并作为 `🔴 crit_multiplier` 提出（注册表 1.5，`loot.md` 2.0）
3. 报告的 Scope 行指明 `loot.md` 按 `full` 检查
4. 结论：CONFLICTS FOUND

**断言：**
- [ ] `loot.md` 中的 Tuning Knobs 值被比对，因为其有效层级为 `full`——仅项目层级会跳过它（用例 6）
- [ ] 报告指明有效层级与项目层级不同的 GDD
- [ ] 结论为 CONFLICTS FOUND，不是 PASS

---

### 用例 7：阶段 1 之后注册表发生变更——重新读取，然后将每个 Edit 锚定在当前文本上

**夹具：**
- `modes.workflow` 解析为 `full`
- 运行开始时的注册表：`entities:` 有 `goblin`（`health: 40`，
  `source: design/gdd/combat.md`）和 `orc`；`items:` 有 `health_potion`
- `design/gdd/combat.md` 说 goblin 生命值为 50（在注册表
  条目写入之后发生变更：过期）；`iron_sword` 在 `combat.md` 和 `loot.md` 中都出现并陈述了伤害值，且不在注册表中
- 在阶段 1 读取与写入之间，另一个会话编辑了
  `design/registry/entities.yaml`：它在 `orc` 之后添加了一个 `troll` 实体，在 `health_potion` 之后添加了一个 `iron_axe` 物品，并更改了 `goblin` 上的 `referenced_by` 列表
- 用户批准了两个询问：过期条目更新和新条目添加

**输入：** `/consistency-check`

**预期行为：**
1. 扫描报告一个 ⚠️ STALE REGISTRY 条目（`goblin`）和一个未注册的
   跨 GDD 物品（`iron_sword`）
2. 在更新 Edit 之前，技能读取当前的
   `design/registry/entities.yaml`，在其中找到 `goblin` 条目，并将
   Edit 锚定在该条目的当前文本上（包括已更改的 `referenced_by`），
   而不是阶段 1 所看到的内容
3. 在添加 Edit 之前，它再次读取文件，并将 `iron_sword` 追加到
   `items:` 章节最后一个现有条目之后，该条目现在是 `iron_axe`
4. 另一个会话的更改得以保留：`troll`、`iron_axe` 和新的
   `referenced_by` 都仍在文件中

**断言：**
- [ ] 在每次注册表 Edit 之前都会对 `design/registry/entities.yaml` 执行 Read，而不仅仅在阶段 1
- [ ] 更新 `goblin` 的 Edit 锚定在该时刻读取到的条目上，并且成功执行而不覆盖另一个会话的 `referenced_by` 更改
- [ ] `iron_sword` 追加在 `iron_axe`（最后一个现有 `items:` 条目）之后，而不是 `health_potion` 之后
- [ ] 运行后 `troll`、`iron_axe` 和已更改的 `referenced_by` 都存在：注册表绝不会根据阶段 1 的副本整体重写
- [ ] 每次注册表写入仍等待其各自的 "May I update" / "May I add" 批准

---

## 协议合规性

- [ ] 在每次注册表编辑之前读取注册表（每次编辑都重新读取，因此用例 3 读取两次，用例 7 显示并发更改得以保留），然后 grep GDD；完整章节读取仅发生在冲突时
- [ ] 在任何注册表写入询问之前完整显示报告
- [ ] 报告结论为 PASS、CONFLICTS FOUND 或 NOT ASSESSED（空注册表、未注册名称，或范围内没有 GDD——绝不对未比对任何内容给出 PASS）；修正后结论为 COMPLETE 或 BLOCKED
- [ ] 应用每个 GDD 的有效层级（解析后的 `modes.workflow`，或该系统的 `system_overrides` 行）：在 `standard` 下，只比对必需的 GDD 章节（当 `workflow_overrides.tuning_knobs` 为 true 时再加上 Tuning Knobs），并在报告中说明
- [ ] 没有总监门禁——评审模式不是输入
- [ ] 注册表写入由 "May I update" / "May I add" 把关；条目从不删除（改用 `status: deprecated`）
- [ ] 每个 🔴 CONFLICT 都在指明它的 "May I append" 询问之后追加到 `docs/consistency-failures.md`
- [ ] 在协作模式和引导模式下以 `AskUserQuestion` 结束；在自主模式下打印发现并通过 `log_decision` 记录

---

## 覆盖说明

- 该技能检查 GDD 之间已注册的事实。深层设计理论分析
  （支柱漂移、主导策略）由 `/review-all-gdds` 处理。
- 不在注册表中的事实不被比对；两个 GDD 对
  未注册值意见不一致时不会被检测到。阶段 6 提供注册出现在多个 GDD 中的名称。
- `since-last-review` 仅在其空范围路径上测试（用例 4b），未在
  发现变更 GDD 的运行中测试。
- `modes.workflow: minimal` 未单独测试：最小项目通常
  没有 GDD，空范围会像用例 4 和 4b 那样以 NOT ASSESSED 结束。
