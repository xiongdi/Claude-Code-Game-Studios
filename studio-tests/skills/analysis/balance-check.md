# 技能测试规范：/balance-check

## 技能摘要

`/balance-check [system-name|path-to-data-file]` 用于识别平衡性领域（战斗、经济、成长、掉落，或直接给定的数据文件），从 `assets/data/` 和 `design/balance/` 读取该领域的数据文件，然后读取预期值——优先从 `design/registry/entities.yaml` 读取（其 `constants:` 和 `formulas:` 块），对于注册表未提供的任何内容，则从 `design/gdd/` 中该系统的 GDD 读取。它将每个数据值与目标值进行比较——注册表常量的 `value`、注册表公式的 `output_range`，或 GDD 中的范围——然后运行领域特定的检查，并打印一份报告，包含：已分析的数据源、健康摘要、异常值检测表（Item/Value | Expected Range | Actual | Issue）、退化策略、成长分析、按优先级排序的建议表，以及需要关注的值。找不到的输入会使受影响的章节标记为 `NOT ASSESSED — NO DATA`，并指明缺失的来源和 `/design-system`，绝不给出估算值；没有目标值的数值会列为 `no stated range — not judged`。报告之后，`AskUserQuestion` 提供 [A] 立即修复、[B] 将报告保存到 `design/balance/balance-check-[system]-[date].md`、[C] 停止；仅在选择 [B] 时才写入。不调用任何总监关卡。健康摘要按首个匹配项判定：CRITICAL ISSUES、CONCERNS、NOT ASSESSED、HEALTHY。

---

## 静态断言（结构性）

由 `/skill-test spec` 对照 SKILL.md 检查——无需测试夹具。

- [ ] 具有必需的 frontmatter 字段：`name`、`description`、`argument-hint`、`user-invocable`、`allowed-tools`
- [ ] 具有 ≥2 个阶段标题
- [ ] 包含判定关键词：HEALTHY、CONCERNS、CRITICAL ISSUES、NOT ASSESSED
- [ ] 具有写入前询问的表述：保存是 `AskUserQuestion` 的一个选项，且该选项指明了目标路径，仅当选择该选项时才执行写入
- [ ] 具有下一步交接（审阅发现后该做什么）

---

## 总监关卡检查

无。平衡性检查是一个分析类技能；在任何审阅模式下都不调用关卡。

---

## 测试夹具默认值

除非各自的测试夹具另有说明，每个用例的 `project.yaml` 都设置 `modes.rigor: minimal` 和 `modes.automation: collaborative`，且没有 `project.local.yaml`。规则：`studio-tests/CLAUDE.md` § 测试夹具默认值。

---

## 测试用例

### 用例 1：正常路径——所有平衡值都在其预期范围内

**测试夹具：**
- `assets/data/combat-balance.json` 存在，包含 6 个属性值
- `design/registry/entities.yaml` 没有条目（随附的空存根）
- `design/gdd/combat-system.md` 给出了全部 6 个属性的预期范围
- 全部 6 个值都落在其范围内；不存在退化策略

**输入：** `/balance-check combat`

**预期行为：**
1. 技能从参数识别出战斗领域
2. 技能读取 `assets/data/combat-balance.json`（以及 `design/balance/` 中的任何战斗文件）
3. 注册表没有条目，因此技能仅使用 GDD 获取预期范围
4. 将 6 个值分别与其 GDD 范围比较，均未超出范围；战斗检查未发现占优选项
5. 报告在已分析的数据源下列出 `assets/data/combat-balance.json` 和 `design/gdd/combat-system.md`；异常值检测表没有行
6. 健康摘要为 HEALTHY
7. 阶段 6 的 `AskUserQuestion` 提供 [A] / [B] / [C]；在用户选择之前不写入任何内容

**断言：**
- [ ] 已分析的数据源列出读取的每个文件，包括数据文件和 GDD
- [ ] 跳过空注册表，由 GDD 提供预期范围
- [ ] 异常值检测表没有行
- [ ] 健康摘要为 HEALTHY
- [ ] 在用户选择选项 [B] 之前不写入任何文件

---

### 用例 2：异常值——玩家伤害远高于其预期范围

**测试夹具：**
- `assets/data/combat-balance.json` 包含 `player_damage_base: 140`
- `design/gdd/combat-system.md` 给出 `player_damage_base` 的预期范围为 90–110
- 所有其他属性都在范围内

**输入：** `/balance-check combat`

**预期行为：**
1. 技能读取数据文件和 `player_damage_base` 的 GDD 范围，并将每个值与其范围比较
2. 异常值检测表列出 `player_damage_base`，预期范围为 90–110，实际值为 140，并附有问题描述
3. 建议表中有一行针对它，包含优先级、建议修复和影响
4. 需要关注的值给出带理由的建议调整
5. 健康摘要为 CONCERNS——一个可通过调参修复的异常值，且不存在退化策略、成长停滞或无消耗的循环
6. 如果用户选择 [A] 并修改了战斗 GDD 所定义的 `player_damage_base`，技能会提醒他们在提交前对该 GDD 运行 `/propagate-design-change`

**断言：**
- [ ] `player_damage_base` 出现在异常值检测表中，预期范围为 90–110，实际值为 140
- [ ] 建议表按优先级对该修复进行排序
- [ ] 健康摘要为 CONCERNS——不是 HEALTHY，且在没有发现关键类问题时也不是 CRITICAL ISSUES
- [ ] 选择 [A] 时，对 GDD 定义值的修复之后会跟随 `/propagate-design-change` 提醒

---

### 用例 3：无设计目标——数据存在，但没有 GDD 或注册表定义范围

**测试夹具：**
- `assets/data/economy-balance.yaml` 存在，包含 10 个普通属性值（价格和比率，仅凭数据无法显示任何产出/消耗循环）
- `design/registry/entities.yaml` 没有条目
- `design/gdd/` 中没有 GDD 涵盖经济系统

**输入：** `/balance-check economy`

**预期行为：**
1. 技能将其输入记录为 FOUND / ABSENT：数据文件为 FOUND；注册表条目和经济 GDD 为 ABSENT
2. 技能读取数据文件并在已分析的数据源下列出它
3. 需要预期值的章节（异常值检测，以及需要目标的成长分析）标记为 `NOT ASSESSED — NO DATA`，指明缺失的经济 GDD 和空注册表，并指明 `/design-system` 是编写它们的技能
4. 不凭空编造预期范围，也不从数据本身推断
5. 健康摘要为 NOT ASSESSED——报告说明这些值无法判定，而不是说它们没问题

**断言：**
- [ ] 当注册表和 GDD 都未提供预期范围时，技能不编造预期范围
- [ ] 受影响的章节标记为 `NOT ASSESSED — NO DATA`，而不是显示为空表
- [ ] 输出指明缺失的设计来源（`design/gdd/` 中的经济 GDD、空的 `design/registry/entities.yaml`）以及 `/design-system`
- [ ] 健康摘要为 NOT ASSESSED——不是 HEALTHY，也不是 CONCERNS，因为没有发现任何错误

---

### 用例 4：注册表优先——注册表值覆盖与之矛盾的 GDD

**测试夹具：**
- `design/registry/entities.yaml` 的 `constants:` 列出 `player_damage_base`，其 `value: 100`、`unit: damage`、`source: design/gdd/combat-system.md`（注册表常量携带的是值，而不是范围）
- `design/gdd/combat-system.md` 仍写着 `player_damage_base` 范围为 100–130（已过时）
- `assets/data/combat-balance.json` 包含 `player_damage_base: 125`

**输入：** `/balance-check combat`

**预期行为：**
1. 技能在读取 GDD 之前先 grep `design/registry/entities.yaml`（`^  - name:` 并带上下文）
2. `player_damage_base` 的目标是注册表常量的 `value`，即 100，而不是 GDD 的范围
3. 125 与注册表值 100 不同，因此 `player_damage_base` 出现在异常值检测表中，预期范围为 100（注册表值），实际值为 125——尽管它位于过时的 GDD 范围之内
4. 对于注册表未列出的任何值，仍会读取 GDD
5. 已分析的数据源列出注册表、GDD 和数据文件

**断言：**
- [ ] 注册表在 GDD 之前被读取
- [ ] `player_damage_base` 按注册表值（100）判定，而不是按 GDD 范围（100–130）判定
- [ ] `player_damage_base: 125` 被报告为异常值
- [ ] 已分析的数据源包含 `design/registry/entities.yaml`

---

### 用例 5：无参数、关卡合规性与保存路径

**测试夹具：**
- 战斗数据、注册表和 GDD 均存在；1 个属性略微超出其范围
- `project.yaml`：`modes.review_mode: full`
- `modes.automation` 解析为 `collaborative`

**输入：** `/balance-check`（无参数）

**预期行为：**
1. 技能询问用户要检查哪个系统；用户回答 "combat"
2. 技能读取数据和设计目标并打印报告
3. 不调用任何总监关卡
4. 报告之后，`AskUserQuestion` 提供 [A] 立即修复、[B] 保存到 `design/balance/balance-check-combat-[date].md`、[C] 停止
5. 选择 [B] 时：报告写入 `design/balance/balance-check-combat-[YYYY-MM-DD].md`（必要时创建目录），确认写入，技能以 "Re-run `/balance-check` after fixes to verify." 结束
6. 选择 [C] 时：不写入任何内容；汇总未解决的问题，并以同样的重新运行提示行结束输出

**断言：**
- [ ] 无参数时，技能在读取数据之前询问要检查哪个系统
- [ ] 在任何审阅模式下都不调用总监关卡
- [ ] 报告在保存选项之前呈现，且保存选项指明 `design/balance/balance-check-[system]-[date].md`
- [ ] 选项 [B] 写入该路径，日期为 YYYY-MM-DD 格式；选项 [C] 不写入任何内容
- [ ] [B] 和 [C] 都以 "Re-run `/balance-check` after fixes to verify." 结束

---

### 用例 6：孤立属性——没有任何 GDD 或注册表定义的数据值

**测试夹具：**
- `assets/data/combat-balance.json` 包含 6 个属性，外加 `legacy_armor_mult: 1.5`
- `design/registry/entities.yaml` 没有条目
- `design/gdd/combat-system.md` 为这 6 个属性给出范围，但没有为 `legacy_armor_mult` 给出任何内容
- 这 6 个属性都在其范围内；不存在退化策略

**输入：** `/balance-check combat`

**预期行为：**
1. 每个值都与其目标比较；这 6 个属性都在范围内
2. `legacy_armor_mult` 没有目标，因此在需要关注的值下列为 `no stated range — not judged`
3. 它不是异常值检测表中的一行，也不会从报告中丢弃
4. 健康摘要为 NOT ASSESSED，并指明 `legacy_armor_mult` 是无法判定的值

**断言：**
- [ ] `legacy_armor_mult` 被报告为 `no stated range — not judged`，与任何异常值分开
- [ ] 孤立属性不会被静默跳过，也不会按从数据推断出的范围进行判定
- [ ] 健康摘要为 NOT ASSESSED，而不是 HEALTHY，并指明未判定的值

---

## 协议合规性

- [ ] 在分析之前读取该领域的数据文件（阶段 2），然后读取注册表再读取 GDD（阶段 3）
- [ ] 将每个数据值与其目标比较（注册表常量 `value`、注册表公式 `output_range` 或 GDD 范围）；超出目标的值是异常值检测表中的一行，没有目标的值是 `no stated range — not judged`
- [ ] 异常值检测表使用列 Item/Value、Expected Range、Actual、Issue；建议表使用 Priority、Issue、Suggested Fix、Impact
- [ ] 输入缺失的章节为 `NOT ASSESSED — NO DATA`，绝不估算，并指明缺失的来源和 `/design-system`
- [ ] 仅在用户选择保存选项时才写入，且仅写入 `design/balance/balance-check-[system]-[date].md`
- [ ] 不调用任何总监关卡
- [ ] 健康摘要按首个匹配项判定：CRITICAL ISSUES、CONCERNS、NOT ASSESSED、HEALTHY——仅当每个值都对照明确陈述的目标进行了判定时才为 HEALTHY

---

## 覆盖说明

- 所有输入都缺失（无数据文件、无注册表条目、无 GDD）的情况未单独测试；此时技能会停止，并将 `NOT ASSESSED — NO DATA` 作为整个判定报告，指明缺失了什么以及由哪个技能生成。
- CRITICAL ISSUES（退化策略、成长停滞、无消耗的循环）没有单独的用例；用例 2 确定了仅一个异常值即为 CONCERNS。
- 数据文件路径参数（阶段 1 "File path given"）未测试；此时领域从文件内容推断。
