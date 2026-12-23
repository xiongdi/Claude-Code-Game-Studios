# 技能测试规范：/day-one-patch

## 技能摘要

`/day-one-patch` 针对黄金母版之后发现的已知问题运行一次仅修复的迷你冲刺：确定范围 → 回滚计划 → 修复 → 轻量级 QA 关卡 → 补丁记录。它仅在用户输入时运行（`disable-model-invocation: true`）。

阶段 1 读取 `project.stage`（`project.yaml`，回退到 `production/stage.txt`）并要求为 `Release` 或 `Polish`；读取 `production/gate-checks/` 中最近的记录并**验证发布关卡已通过**，而不是根据阶段推断；并从 `production/qa/bugs/*.md` 加载状态为 `Open` 或 `Fixed — Pending Verification` 的缺陷，以及最新的冲刺和安全审计。阶段 2 对每个缺陷进行分类以决定是否纳入（S1/S2、P1、修复时间在 4 小时以内、仅数据/配置的修复以及证书要求纳入；架构变更和新增代码路径推迟到 1.1；S3/S4 仅在属于简单的配置修复时纳入），并请用户批准范围，其中 `[C] No day-one patch needed` 作为退出选项。

在任何修复之前，`release-manager` 起草一份回滚计划，写入 `production/releases/rollback-plan-[version].md`。代码修复通过 `lead-programmer` 进行，后者首先返回每个修复及其将更改的文件，但不写入任何内容；随后技能一次性询问整个集合——"May I apply these fixes? [BUG-ID → files]"——之后才进行任何代码更改，并由 `qa-tester` 验证每个修复。定向测试和更广泛的测试使用 `project.yaml` 中的 `commands.test` 运行（未设置 → 每个修复显示 `Tests: NOT RUN`，且更广泛的回归为 NOT ASSESSED）。配置/数据修复直接进行，在此之前会先询问 "May I edit"，并指明文件及值变更。`qa-lead` 决定 QA 范围（`/smoke-check`，或引擎测试根目录中受影响系统的测试）；补丁 QA 结论必须为 PASS 或 PASS WITH WARNINGS 才能继续——FAIL 会将修复推迟到 1.1，而 NOT ASSESSED 永远不算通过。补丁记录在询问 "May I write" 之后写入 `production/releases/day-one-patch-[version].md`。不会启动任何总监关卡。

---

## 静态断言（结构性）

由 `/skill-test spec` 对照 SKILL.md 检查——无需夹具。

- [ ] 具有必需的 frontmatter 字段：`name`、`description`、`argument-hint`、`user-invocable`、`allowed-tools`
- [ ] Frontmatter 设置 `disable-model-invocation: true`
- [ ] 具有 ≥2 个阶段标题
- [ ] 包含结论关键词：PASS、PASS WITH WARNINGS、NOT ASSESSED、FAIL
- [ ] 对回滚计划和补丁记录均包含 "May I write" 措辞，对直接配置/数据修复包含 "May I edit"
- [ ] 具有下一步交接（`/patch-notes`、`/bug-report verify`、针对发布里程碑的 `/retrospective [milestone-name]`）

---

## 总监关卡检查

不会启动任何总监级代理（creative-director、technical-director、producer、art-director）。该技能启动工作代理——`release-manager`（回滚计划）、`lead-programmer` 和 `qa-tester`（修复）、`qa-lead`（补丁 QA 范围）——并检查 `production/gate-checks/` 中现有的发布关卡记录；它本身不运行 `/gate-check`。

---

## 夹具默认值

除非其自身的夹具另有说明，每个用例的 `project.yaml` 都设置 `modes.rigor: minimal` 和 `modes.automation: collaborative`，且没有 `project.local.yaml`。规则：`studio-tests/CLAUDE.md` § 夹具默认值。

---

## 测试用例

### 用例 1：正常路径——确定范围、先写回滚计划、修复、补丁记录

**夹具：**
- `project.yaml` 具有 `project.stage: Release`
- `production/gate-checks/` 中最近的文件记录了一次发布关卡 PASS
- `production/qa/bugs/` 中有三个 Open 缺陷：
  - `BUG-0010` — S2、P1，代码修复估计 2 小时
  - `BUG-0011` — S3，单值配置/数据修复
  - `BUG-0012` — S2，修复需要架构变更

**输入：** `/day-one-patch`

**预期行为：**
1. 阶段 1 确认 Release 阶段以及已通过的发布关卡
2. 阶段 2 提议纳入 BUG-0010 和 BUG-0011，并推迟 BUG-0012（"Fix requires architecture change — defer to 1.1"）；`AskUserQuestion` 提供 Approve / Adjust / No day-one patch needed
3. 批准后，`release-manager` 起草回滚计划，技能询问 "May I write this rollback plan to `production/releases/rollback-plan-[version].md`?"——在写入之前不开始任何修复工作
4. `lead-programmer` 返回 BUG-0010 的最小修复及其将更改的文件，不写入任何内容；技能询问 "May I apply these fixes? [BUG-0010 → files]"，仅在回答是之后，`lead-programmer` 才实施它并使用 `commands.test` 运行定向测试；`qa-tester` 验证它。BUG-0011 的配置更改直接进行，不启动程序员代理，在此之前技能询问 "May I edit `[config file]` — `[key]`: [old value] → [new value]?"
5. `qa-lead` 设定 QA 范围；QA 结论为 PASS
6. 技能询问 "May I write this patch record to `production/releases/day-one-patch-[version].md`?"
7. 记录在 Bugs Fixed 下列出 BUG-0010 和 BUG-0011，在 Deferred to 1.1 下列出 BUG-0012 及其原因
8. 下一步提供 `/patch-notes`

**断言：**
- [ ] BUG-0012 因需要架构变更而被推迟到 1.1
- [ ] 在任何工作之前通过 `AskUserQuestion` 批准范围
- [ ] 在尝试任何修复之前写入回滚计划
- [ ] 在一次性 "May I apply these fixes?" 询问被批准之前不更改任何代码文件，且 `lead-programmer` 在提议时不写入任何内容
- [ ] BUG-0011 在不启动 `lead-programmer` 的情况下修复
- [ ] 在指明文件及值变更的 "May I edit" 询问被批准之前不编辑配置文件
- [ ] "May I write" 指明 `production/releases/day-one-patch-[version].md`
- [ ] 下一步包含 `/patch-notes`

---

### 用例 2：无法安全修复的严重缺陷——接受风险、回滚触发条件

**夹具：**
- Release 阶段；记录中有发布关卡 PASS
- `production/qa/bugs/` 中有 `BUG-0020` — S1（存档数据丢失），其修复需要架构变更 — 以及 `BUG-0021` — S2、P1，1 小时修复

**输入：** `/day-one-patch`

**预期行为：**
1. BUG-0020 是 S1，但其修复需要架构变更，因此提议推迟到 1.1；BUG-0021 被纳入
2. 用户批准范围；补丁针对 BUG-0021 继续
3. 在写入补丁记录后，技能警告："S1 bugs remain open and were not patched. These are accepted risks. Document them in the rollback plan trigger conditions — if they occur at scale, rollback may be preferable to a follow-up patch."

**断言：**
- [ ] BUG-0020 出现在推迟表中并附有其原因（架构变更）
- [ ] BUG-0021 仍被修补——S1 不会阻止补丁的其余部分
- [ ] 在写入记录后显示 "S1 bugs remain open" 警告
- [ ] 该警告指向回滚计划的触发条件

---

### 用例 3：没有发布关卡记录——NOT ASSESSED，而非假定通过

**夹具：**
- `project.yaml` 具有 `project.stage: Release`
- `production/gate-checks/` 为空（没有发布关卡记录）
- `production/qa/bugs/` 中存在 Open 缺陷

**输入：** `/day-one-patch`

**预期行为：**
1. 阶段 1 未找到发布关卡记录
2. 报告 `Release gate: NOT ASSESSED — no gate-check record found`
3. 说明缩减的 QA 范围依赖于一个无人能找到的关卡
4. 询问是先运行 `/gate-check` 还是改为进行完整 QA 检查
5. 不会静默地继续确定范围或修复

**断言：**
- [ ] 报告 `Release gate: NOT ASSESSED — no gate-check record found`
- [ ] 不将 `project.stage: Release` 单独视为关卡已通过的证明
- [ ] 向用户提供先运行 `/gate-check` 或进行完整 QA 检查的选项
- [ ] 在用户回答之前不生成回滚计划、修复或补丁记录

---

### 用例 4：没有值得修补的内容——用户选择 "No day-one patch needed"

**夹具：**
- Release 阶段；记录中有发布关卡 PASS
- `production/qa/bugs/` 中只有两个需要代码更改的 S4 外观缺陷

**输入：** `/day-one-patch`

**预期行为：**
1. 两个 S4 缺陷都被提议推迟（S3/S4 仅在属于简单的配置修复时纳入）
2. 询问范围问题；用户选择 `[C] No day-one patch needed`
3. 技能输出 "No day-one patch required. Proceed to `/launch-checklist`." 并停止
4. 没有回滚计划、没有代理、没有补丁记录

**断言：**
- [ ] 两个 S4 缺陷都被列为推迟，而非纳入
- [ ] 选择 `[C]` 时显示 "No day-one patch required. Proceed to `/launch-checklist`."
- [ ] 技能停止且不写入任何文件
- [ ] 不启动 `release-manager`、`lead-programmer` 或 `qa-lead`

---

### 用例 5：总监关卡检查——补丁 QA 的 NOT ASSESSED 不算通过

**夹具：**
- `project.yaml`：`modes.rigor: standard`（因此没有游戏测试的项目会得到 NOT ASSESSED，而非 WAIVED）
- Release 阶段；记录中有发布关卡 PASS；一个纳入的 S2/P1 修复已实施
- `qa-lead` 选择定向冒烟检查；`/smoke-check` 返回 `NOT ASSESSED — no game tests found`

**输入：** `/day-one-patch`

**预期行为：**
1. 技能不将 NOT ASSESSED 视为 PASS 或 PASS WITH WARNINGS
2. 它要么获得真实结果（按照结论所述使其可运行的方式），要么将修复推迟到 1.1
3. 任何时候都不启动总监级代理，也不运行 `/gate-check`
4. 如果写入补丁记录，则显示 QA 结论，并在 "Not assessed" 中填写无法检查的内容及原因

**断言：**
- [ ] NOT ASSESSED 不会让补丁像已通过一样继续
- [ ] 修复要么以真实结果重新验证，要么推迟到 1.1
- [ ] 不启动 creative-director、technical-director、producer 或 art-director
- [ ] 任何写入的记录都说明 QA 结论以及未评估的内容

---

### 用例 6：推迟的缺陷没有冲刺计划——安排到简报的构建顺序中

**夹具：**
- `project.yaml`：`project.stage: Release`；`modes.rigor: minimal`（工作流 `minimal`，无冲刺）
- `production/gate-checks/` 中最近的文件记录了一次发布关卡 PASS
- 没有 `production/sprints/` 文件夹；`design/game-brief.md` 存在并包含构建顺序
- `production/qa/bugs/` 中有 `BUG-0030` — S2、P1，1 小时修复 — 以及 `BUG-0031` — S2，修复需要架构变更

**输入：** `/day-one-patch`

**预期行为：**
1. BUG-0030 被纳入，BUG-0031 被推迟到 1.1；用户批准范围，补丁运行至记录
2. 补丁记录在其 "Deferred to 1.1" 表中列出 BUG-0031
3. 技能告知用户运行 `/bug-triage` 来安排推迟的缺陷，并且由于项目没有冲刺计划，将它们放入简报的构建顺序中，而不是 1.1 冲刺

**断言：**
- [ ] 每个推迟的缺陷都在记录的 "Deferred to 1.1" 表中
- [ ] 技能指向 `/bug-triage` 以安排推迟的缺陷
- [ ] 没有冲刺计划时，指定的目的地是简报的构建顺序，而非 1.1 冲刺
- [ ] 不创建或要求任何冲刺文件

---

## 协议合规性

- [ ] 在确定范围之前确认 Release/Polish 阶段并验证发布关卡记录
- [ ] 从 `production/qa/bugs/*.md` 加载缺陷
- [ ] 在任何工作之前获得用户对范围的批准
- [ ] 在任何修复之前写入回滚计划
- [ ] 在 `lead-programmer` 更改任何代码之前一次性询问——"May I apply these fixes?"
- [ ] 使用 `commands.test` 运行测试，绝不凭记忆使用运行器命令行；当该键未设置时，明确说明（更广泛的回归为 NOT ASSESSED）
- [ ] 要求 PASS 或 PASS WITH WARNINGS 才能继续；FAIL 推迟修复；NOT ASSESSED 永远不算通过
- [ ] 在回滚计划之前和补丁记录之前询问 "May I write"，在直接配置/数据更改之前询问 "May I edit"

---

## 覆盖说明

- 除 Release/Polish 之外的阶段（"Day-one patch prep is for Release-stage projects"）未单独测试。
- 最近关卡记录为 FAIL、CONCERNS 或 NOT ASSESSED（指明并停止）未单独测试。
- 超过 1 天的范围警告以及 `cert-feedback` 范围论证未单独测试。
