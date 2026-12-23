# 技能测试规范：/propagate-design-change

## 技能摘要

`/propagate-design-change` 处理 GDD 修订向架构的级联传播。
给定一个已变更的 GDD 路径，它会向 git 询问发生了什么变更（先 `git diff HEAD`，再查看最后一次提交），汇总变更的章节，检查实体注册表以确定需要重新检查的下游 GDD，然后通过扫描 `## GDD Requirements Addressed` 表格以及对 GDD 基名进行正文 grep，找出所有引用该 GDD 的 ADR，并且只读取这一受影响集合。每个受影响的 ADR 会被分类为 Still Valid / Needs Review / Likely Superseded，并且在采取任何行动之前会展示完整的 Design Change Impact Report。

在 `full` 评审模式下，TD-CHANGE-IMPACT 门禁（technical-director）会在解决流程之前评审该报告；在 `lean`/`solo` 模式下则跳过并附注说明。随后用户逐个 ADR 做出决定（Mark Superseded / Update in place / Keep as-is / Skip），并且每一处文件变更——ADR 状态行、可追溯性索引、`docs/architecture/change-impact-[date]-[system].md` 报告——都有各自的询问。级联范围遵循变更系统的工作流层级（`full` 为全部 ADR，`standard` 为关键 ADR 加上引用该 GDD 的 ADR，`minimal` 不适用）。
判定结果：COMPLETE（影响报告已保存）或 BLOCKED（用户拒绝写入）。

---

## 静态断言（结构性）

由 `/skill-test spec` 对照 SKILL.md 检查——无需测试夹具。

- [ ] 具有必需的 frontmatter 字段：`name`、`description`、`argument-hint`、`user-invocable`、`allowed-tools`
- [ ] 具有 ≥2 个阶段标题
- [ ] 包含判定关键词：COMPLETE、BLOCKED
- [ ] 对其修改的每个文件都包含 "May I" 先询问后写入的措辞
- [ ] 结尾有下一步交接（`/architecture-decision`、`/architecture-review`）
- [ ] 记录了在做出任何变更之前先展示影响报告
- [ ] 记录了门禁 TD-CHANGE-IMPACT：在 full 中运行，在 lean/solo 中跳过

---

## 总监门禁检查

一个门禁：**TD-CHANGE-IMPACT**（`technical-director`，`.claude/docs/director-gates/td-change-impact.md`），在 Design Change Impact Report 展示之后、逐 ADR 解决工作流之前启动。

- `full` → 携带完整影响报告（变更摘要、分类、建议操作）启动
- `lean` → 跳过；输出注明 "TD-CHANGE-IMPACT skipped — Lean mode."
- `solo` → 跳过；输出注明 "TD-CHANGE-IMPACT skipped — Solo mode."

判定处理：APPROVE → 进入解决工作流；CONCERNS → 通过 `AskUserQuestion` 提供 `Revise the impact assessment` / `Accept with noted concerns` / `Discuss further`；REJECT → 不进行解决；先重新分析影响；NOT ASSESSED [missing input] → 绝不视为 APPROVE：要么补充输入并重新运行门禁，要么继续运行并在报告和 Verdict 行中注明 `TD-CHANGE-IMPACT: NOT ASSESSED — [input]`。

---

## 测试夹具默认值

除非其自身的 Fixture 另有说明，每个用例的 `project.yaml` 都设置 `modes.rigor: minimal` 和 `modes.automation: collaborative`，且没有 `project.local.yaml`。规则：`studio-tests/CLAUDE.md` § Fixture defaults。

---

## 测试用例

### 用例 1：正常路径——GDD 公式变更影响两个引用 ADR 中的一个

**Fixture：**
- `project.yaml`：`modes.workflow: full`、`modes.review_mode: lean`
- `design/gdd/combat.md` 在其 Formulas 章节中有一处未提交的伤害公式编辑
- `docs/architecture/` 中有 4 个 ADR；ADR-0003 和 ADR-0005 在 `## GDD Requirements Addressed` 中列出了 `combat.md`；ADR-0003 的决策基于旧公式，ADR-0005 的决策不依赖它
- `docs/architecture/requirements-traceability.md` 存在

**输入：** `/propagate-design-change design/gdd/combat.md`

**预期行为：**
1. 验证文件存在；运行 `git diff HEAD -- design/gdd/combat.md` 并从差异块中推导出变更的章节
2. 打印 Change Summary（已变更/未变更章节、关键变更）
3. 对 ADR 进行 glob（N = 4），grep 需求表和 `combat` 基名，并报告 "Loaded 4 ADRs by scan. 2 reference combat.md (…)"
4. 读取 ADR-0003 和 ADR-0005（先用 `wc -c` 检查大小），并将 ADR-0003 分类为 Needs Review 或 Likely Superseded，ADR-0005 分类为 Still Valid
5. 展示 Design Change Impact Report
6. 注明 "TD-CHANGE-IMPACT skipped — Lean mode."
7. 询问 "ADR-0003 ([title]) — [status]. What would you like to do?" 并提供四个选项；不对 ADR-0005 发起解决询问
8. 询问 "May I update the traceability index?" 和 "May I write the change impact report to `docs/architecture/change-impact-[date]-combat.md`?"
9. 判定：COMPLETE——变更影响报告已保存

**断言：**
- [ ] 变更内容取自 `git diff`，而不是通过阅读两份完整文档得出
- [ ] 只有 2 个引用 ADR 被完整读取；另外 2 个不会被描述为已验证未受影响
- [ ] 在任何解决询问或写入之前展示完整影响报告
- [ ] 对每个 Needs Review / Likely Superseded 的 ADR 逐个发起解决询问
- [ ] 每处文件变更（ADR 状态、可追溯性索引、影响报告）都有各自的询问
- [ ] 出现 "TD-CHANGE-IMPACT skipped — Lean mode."
- [ ] 影响报告写入后判定为 COMPLETE

---

### 用例 2：零匹配——"无影响"与"无法追溯"

**Fixture（存在表格）：**
- `project.yaml`：`modes.workflow: full`
- `design/gdd/combat.md` 有一处未提交的编辑
- 3 个 ADR，每个都有 `## GDD Requirements Addressed` 章节，但表格和正文中均未提及 `combat.md`

**输入（两个夹具相同）：** `/propagate-design-change design/gdd/combat.md`

**预期行为（存在表格）：**
1. 两次扫描均返回 0，N = 3
2. 对 `## GDD Requirements Addressed` 的含匹配文件检查结果非空
3. 报告 "No ADR references combat.md — no architecture impact."

**Fixture（不存在表格）：**
- 相同的 GDD 编辑；3 个 ADR，均不包含 `## GDD Requirements Addressed` 章节，且均未提及 `combat.md`

**预期行为（不存在表格）：**
1. 两次扫描均返回 0，N = 3；章节检查结果也为空
2. 报告 "3 ADRs found, none contains a 'GDD Requirements Addressed' section — traceability cannot be computed (a `gate-pre-production` blocker). Run `/architecture-decision retrofit [adr]`."

**断言：**
- [ ] 存在表格时，打印 "no architecture impact" 消息
- [ ] 不存在表格时，技能不会报告 "no impact"——而是报告无法计算可追溯性，并给出 `/architecture-decision retrofit [adr]`，即该技能可解析的形式
- [ ] 两个夹具中均不发起逐 ADR 解决询问，也不编辑任何 ADR
- [ ] 未找到引用时技能不会报错或崩溃

---

### 用例 3：边界情况——有历史的 GDD 出现空差异

**Fixture：**
- `project.yaml`：`modes.workflow: full`
- `design/gdd/combat.md` 已提交，没有未提交的变更，且最后一次提交未触及它

**输入：** `/propagate-design-change design/gdd/combat.md`

**预期行为：**
1. `git diff HEAD -- design/gdd/combat.md` 为空
2. `git diff HEAD~1 HEAD -- design/gdd/combat.md` 也为空
3. 报告 "no uncommitted or last-commit changes to `design/gdd/combat.md`" 并询问要传播哪个修订
4. 不报告 "no impact"，且在选定修订之前不扫描 ADR

**断言：**
- [ ] 两次 diff 都被尝试，先工作树，再最后一次提交
- [ ] 打印 "no uncommitted or last-commit changes" 报告
- [ ] 询问用户要传播哪个修订
- [ ] 空差异不会被报告为 "no impact"

---

### 用例 4：边界情况——未提供参数

**Fixture：**
- `design/gdd/` 中存在多个 GDD

**输入：** `/propagate-design-change`（无参数）

**预期行为：**
1. 技能检测到未提供参数
2. 技能失败并输出："Usage: `/propagate-design-change design/gdd/[system].md`
   Provide the path to the GDD that was changed."
3. 不执行任何 diff、扫描或分析

**断言：**
- [ ] 未提供参数时技能输出用法消息
- [ ] 用法示例显示 `design/gdd/[system].md` 路径格式
- [ ] 没有目标 GDD 时不执行 `git diff` 或 ADR 扫描
- [ ] 技能不会在无用户输入的情况下静默选择一个 GDD

---

### 用例 5：总监门禁——TD-CHANGE-IMPACT 在 full 模式下返回 CONCERNS

**Fixture：**
- `project.yaml`：`modes.workflow: full`、`modes.review_mode: full`
- 一处 GDD 编辑使一个引用 ADR 被分类为 Needs Review
- TD-CHANGE-IMPACT 返回 CONCERNS：另一个 ADR 被分类过低

**输入：** `/propagate-design-change design/gdd/[system].md`

**预期行为：**
1. 展示 Design Change Impact Report
2. 通过 `Agent` 启动 `technical-director`，门禁为 TD-CHANGE-IMPACT，并传入完整报告
3. 呈现 CONCERNS，并指出被标记的 ADR
4. `AskUserQuestion`：`Revise the impact assessment` / `Accept with noted concerns` / `Discuss further`
5. 仅在该回答之后才开始逐 ADR 解决工作流

**断言：**
- [ ] TD-CHANGE-IMPACT 在展示影响报告之后、任何解决询问之前启动
- [ ] 门禁收到完整报告（变更摘要、分类、建议操作）
- [ ] CONCERNS 指出被标记的 ADR，并提供全部三个选项
- [ ] 在 CONCERNS 得到回答之前，不写入任何 ADR、可追溯性或报告文件
- [ ] `full` 模式下不出现 "TD-CHANGE-IMPACT skipped" 注释

---

### 用例 6：工作流层级——`minimal` 在级联前停止；`standard` 缩小范围

**Fixture（minimal）：**
- `project.yaml` 未设置任何 `modes` 键——`modes.rigor` 默认为 `minimal`，因此工作流解析为 `minimal`
- `design/gdd/loot.md` 有一处未提交的编辑

**Fixture（standard）：**
- `project.yaml`：`modes.workflow: standard`、`modes.review_mode: solo`
- `design/gdd/loot.md` 有一处未提交的编辑
- 4 个 ADR，按其 Engine Compatibility 的 `Layer` 划分：ADR-0001（Foundation，事件总线，未提及 `loot.md`）、ADR-0002（Foundation，存档系统，在 `## GDD Requirements Addressed` 中列出 `loot.md`）、ADR-0006（Feature，掉落表，仅在正文中提及 `loot.md`）、ADR-0007（Feature，敌人 AI，未提及）

**输入（两个夹具相同）：** `/propagate-design-change design/gdd/loot.md`

**预期行为（minimal）：**
1. diff 和 Change Summary 照常运行
2. 在 ADR 步骤："No ADR cascade at minimal workflow — design change recorded; no architecture impact analysis." 然后技能停止

**预期行为（standard）：**
1. 范围内集合为 Foundation ADR 加上任何引用 `loot.md` 的 ADR：ADR-0001、ADR-0002 和 ADR-0006，因此 N = 3；ADR-0007 不在范围内
2. 报告 "Loaded 3 ADRs by scan. 2 reference loot.md (1 via requirements table, 1 via prose reference only)."
3. 仅完整读取 ADR-0002 和 ADR-0006；注明 "TD-CHANGE-IMPACT skipped — Solo mode."

**断言：**
- [ ] Minimal：不 glob 或读取任何 ADR，不启动或注明任何门禁，也不发起任何写入询问
- [ ] Standard：ADR-0007 不被计数或读取，且它和 ADR-0001 都不会被描述为已验证未受影响
- [ ] Standard：ADR-0006 中仅正文的引用被基名 grep 捕获
- [ ] Standard：Foundation ADR 通过 `**Layer**` 行找到（`Grep pattern="\*\*Layer\*\*" glob="docs/architecture/adr-*.md"`），而不是从标题猜测
- [ ] 变体——ADR-0007 没有 `**Layer**` 行：它被视为关键（存疑时视为关键）并加入范围内集合，因此 N = 4

---

## 协议合规性

- [ ] 在生成影响报告之前对 GDD 做 diff 并扫描 ADR
- [ ] 在任何解决询问之前完整展示影响报告
- [ ] 逐个 ADR 询问解决方式——绝不对整个集合做单一决定
- [ ] 每处文件变更前都询问 "May I"；ADR 内容绝不被删除，只标记为 Superseded
- [ ] TD-CHANGE-IMPACT 在 `full` 中运行，在 `lean`/`solo` 中跳过并附具名注释
- [ ] 以与解决方式匹配的后续操作结尾（Superseded ADR 用 `/architecture-decision`，受影响较多时用 `/architecture-review`）

---

## 覆盖说明

- 在 `standard` 项目上通过 `system_overrides` 固定为 `minimal` 的系统（其变更为 N/A）没有单独的夹具；用例 6 通过项目默认值达到 `minimal`。
- 通过 `design/registry/entities.yaml` 产生的下游 GDD 影响未单独进行夹具测试。
- 没有 git 历史的 GDD（"appears to be a new GDD, not a revision"）以及不存在的路径未单独测试。
- TD-CHANGE-IMPACT 的 APPROVE、REJECT 和 NOT ASSESSED 路径未单独测试。
- 故事和史诗不在本技能范围内——它只级联到 ADR 和可追溯性索引。
