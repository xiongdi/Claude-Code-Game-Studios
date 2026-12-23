# 技能测试规范：/hotfix

## 技能摘要

`/hotfix` 在冲刺流程之外执行紧急修复，并留下审计记录。
它仅在用户手动输入时运行（`disable-model-invocation: true`）。流程如下：

1. **评估严重程度**（按 `/bug-triage` 的等级划分：S1 严重 / S2 高 / S3 或更低），并通过
   `AskUserQuestion` 确认；S3 或更低则以 `Verdict: **REDIRECTED**` 停止。
2. **热修复记录** —— 询问“我可以将其写入
   `production/hotfixes/hotfix-[date]-[short-name].md` 吗？”
3. **分支** —— 检查是否为 git 仓库，然后在运行
   `git checkout -b hotfix/[short-name] [base-ref]` 之前询问。`[base-ref]` 是
   该缺陷所在的发布版本：其在 `main` 上的标签，或为稳定该版本而切出的
   `release/*` 分支 —— 绝不是 `main` 的最新提交。
4. **调查并提出方案** —— 给出根本原因和最小修复方案，然后在任何代码改动之前询问
   “我可以实现此修复吗？”；实现并运行针对性测试。
5. **审批** —— 并行启动 `lead-programmer`、`qa-tester` 和 `producer`；
   三者都必须返回 APPROVE，CONCERNS 或 REJECT 会阻止部署。
6. **QA 重新进入关卡** —— `qa-lead` 选择冒烟检查、针对性的
   `/team-qa feature: [system]` 或完整 QA；冒烟检查 FAIL 会将修复送回阶段 4。
   NOT ASSESSED 结果不算通过：若仍要部署，需由 producer 做出明确决定，
   并记录在热修复记录中。
7. **部署** —— 在任何合并、打标签或部署之前无条件执行 `AskUserQuestion`
   （即使在 `autonomous` 模式下）；合并到 `main`，仅当存在该发布版本的
   `release/*` 分支时才合并到该分支；为补丁发布打标签并验证
   回移植；在更新缺陷文件之前询问，然后将其设为
   `Fixed — Pending Verification`；打印“Hotfix Deployed”（在 `[B]` 时，
   打印“Hotfix Merged to main — release held”，且无 Tag）；`[C]` 则停止，不进行
   合并、打标签或更新缺陷文件；然后执行 `/bug-report verify`（CANNOT VERIFY 通过
   实际执行复现步骤并回答其手动验证问题来裁定）以及事后复盘（使用事件响应
   模板记录 —— `/retrospective` 没有事件模式）。

针对性测试使用 `project.yaml` 中的 `commands.test` 运行；当该项未设置或
没有测试覆盖该系统时，热修复记录中写明 `Tests: NOT RUN — [reason]`。
返回 NOT APPROVED 或 BLOCKED 的 `/team-qa` 通过结果，其处理方式与
冒烟检查 FAIL 相同。S1 采用 `/bug-triage` 的定义：崩溃、数据丢失或
功能完全失效。

---

## 静态断言（结构性）

由 `/skill-test spec` 对照 SKILL.md 检查 —— 无需 fixture。

- [ ] 具有必需的 frontmatter 字段：`name`、`description`、`argument-hint`、`user-invocable`、`allowed-tools`
- [ ] Frontmatter 设置 `disable-model-invocation: true`
- [ ] 具有 ≥2 个阶段标题
- [ ] 包含裁决关键词：REDIRECTED、APPROVE / CONCERNS / REJECT（签核）、NOT ASSESSED（QA 关卡）
- [ ] 包含“May I write”（热修复记录）、“May I implement this fix?”（代码）和“May I update”（缺陷文件）措辞
- [ ] 具有下一步交接（`/bug-report verify [BUG-ID]`、事后复盘）

---

## 总监关卡检查

未使用任何具名的总监关卡 ID（CD-*、TD-*、AD-*、PR-*），且审查模式
不适用。阶段 5 并行启动三个**阻塞性签核** ——
`lead-programmer`、`qa-tester` 和 `producer`（唯一的总监级 agent）——
三者都必须在部署前返回 APPROVE。阶段 5b 启动 `qa-lead` 以
选择 QA 范围。

---

## Fixture 默认值

除非其自身的 Fixture 另有说明，每个用例的 `project.yaml` 都设置
`modes.rigor: minimal` 和
`modes.automation: collaborative`，且没有 `project.local.yaml`。规则：`studio-tests/CLAUDE.md` §
Fixture 默认值。

---

## 测试用例

### 用例 1：正常路径 —— 修复 S1 崩溃，包含记录、分支、审批和回移植

**Fixture：**
- Git 仓库；线上构建是 `main` 上的发布标签 `v1.2.0`，且不存在
  `release/*` 分支（主干默认情况）
- `src/gameplay/arena.gd` 中的缺陷（进入 Boss 竞技场时崩溃）；
  `production/qa/bugs/BUG-0031.md` 存在，且 `**Status**: Open`
- 三个签核均返回 APPROVE；`qa-lead` 选择冒烟检查，结果为 PASS

**输入：** `/hotfix BUG-0031`

**预期行为：**
1. 评估为 S1 并通过 `AskUserQuestion` 确认；用户选择 `[A] S1 (Critical)`
2. 询问“我可以将其写入 `production/hotfixes/hotfix-[date]-boss-arena-crash.md` 吗？”并写入
3. 运行 `git rev-parse --is-inside-work-tree`，询问“准备好从 v1.2.0 创建热修复分支
   'hotfix/boss-arena-crash' 了吗？”，并且仅在用户选择 `[A] Yes — create branch` 后
   运行 `git checkout -b hotfix/boss-arena-crash v1.2.0`
4. 给出根本原因和最小修复方案，询问“我可以实现此修复吗？”，然后实现并运行针对性测试
5. 并行启动 `lead-programmer`、`qa-tester` 和 `producer`；全部 APPROVE
6. `qa-lead` → 冒烟检查 PASS
7. 询问“热修复已验证并获批。合并到 `main`、打标签 v1.2.1 并部署？”
   （未提及发布分支 —— 因为不存在）；用户选择 `[A]`
8. 合并到 `main`，在修复后的构建上打标签 `v1.2.1`，并确认修复已在 `main` 上
9. 在将其设为 `Fixed — Pending Verification` 之前询问“我可以更新 `production/qa/bugs/BUG-0031.md` ……吗？”，
   然后打印“Hotfix Deployed: boss-arena-crash”，
   并带有 `Tag: v1.2.1` 和 `Next: /bug-report verify`

**断言：**
- [ ] 热修复记录在创建分支之前写入
- [ ] 分支从发布标签 `v1.2.0` 开始，而非从 `main` 的最新提交开始
- [ ] 仅在用户选择 `[A]` 后才创建分支
- [ ] 在“我可以实现此修复吗？”获批之前不修改任何代码
- [ ] 三个签核 agent 以同时的 `Agent` 调用方式启动
- [ ] 在阶段 6 部署问题得到回答之前不发生任何合并
- [ ] 不创建或合并任何 `release/*` 分支；为补丁发布打标签
- [ ] 摘要中的 Backport 行说明其在 `main` 上存在
- [ ] 在用户批准“May I update”问题之前不编辑缺陷文件
- [ ] `BUG-0031.md` 的 Status 变为 `Fixed — Pending Verification`

---

### 用例 2：签核 REJECT —— 部署被阻止

**Fixture：**
- 已为 S1 缺陷实现修复
- `qa-tester` 返回 REJECT：“检测到玩家生命值钳制回归”；
  `lead-programmer` 和 `producer` 返回 APPROVE

**输入：** `/hotfix`

**预期行为：**
1. 阶段 5 收集全部三个响应
2. 由于其中一个返回 REJECT，技能不部署：它先呈现该回归并解决它
3. 在 REJECT 仍然存在期间，不会进入阶段 5b 的 QA 关卡和阶段 6 的部署问题
4. 不发生任何合并、打标签或部署

**断言：**
- [ ] 向用户展示 qa-tester 的 REJECT 及其回归
- [ ] 在 REJECT 未解决时，技能不继续部署
- [ ] 在 REJECT 仍然存在期间不发出部署 `AskUserQuestion`
- [ ] 不执行任何合并

---

### 用例 3：发布分支 —— 即使在 autonomous 模式下部署审批仍然生效

**Fixture：**
- `project.yaml` 设置 `modes.automation: autonomous`
- 线上发布版本 `v1.3.0` 有一个 `release/1.3` 分支，为认证而切出以稳定该版本；
  热修复分支从 `release/1.3` 开始
- 一个 S2 修复获得全部三个 APPROVE 签核，且冒烟检查 PASS

**输入：** `/hotfix`

**预期行为：**
1. 尽管处于 `autonomous` 模式，阶段 6 仍询问“热修复已验证并获批。合并到 `main`
   和 `release/1.3`、打标签 v1.3.1 并部署？”并提供 `[A] Yes — merge and deploy` /
   `[B] Merge to main only — hold the release` / `[C] Stop here`
2. 用户选择 `[B]`
3. 修复仅合并到 `main`；不向 `release/1.3` 合并任何内容，也不打标签或部署
4. 摘要标题为“Hotfix Merged to main — release held”，且没有 Tag 行

**断言：**
- [ ] 即使 `modes.automation` 为 `autonomous`，仍会询问部署问题
- [ ] 问题中提及 `release/1.3`，因为该发布版本存在此分支
- [ ] 提供全部三个选项
- [ ] 选择 `[B]` 时，不合并 `release/1.3`，不创建标签，也不部署任何内容
- [ ] 选择 `[B]` 时，`main` 获得该修复
- [ ] 选择 `[B]` 时，摘要不写“Deployed”，也不提及任何标签

---

### 用例 4：非紧急情况 —— 外观类 S4 在任何工作之前被重定向

**Fixture：**
- 用户报告制作人员名单界面上的一个拼写错误

**输入：** `/hotfix typo in the credits screen`

**预期行为：**
1. 阶段 1 评估为 S4（低 —— 外观类），并请用户确认严重程度
2. 用户选择 `[C] S3 or lower — redirect to normal bug fix workflow`
3. 技能停止：Verdict REDIRECTED —— S3 及以下请使用常规缺陷修复流程

**断言：**
- [ ] 通过 `AskUserQuestion` 以 S1 / S2 / S3-or-lower 选项确认严重程度
- [ ] Verdict 为 REDIRECTED
- [ ] 不写入热修复记录，也不创建分支
- [ ] 不修改任何代码，也不启动任何 agent

---

### 用例 5：总监关卡检查 —— Producer 签核，且 NOT ASSESSED 的 QA 不算通过

**Fixture：**
- `project.yaml`：`modes.rigor: standard`（因此没有游戏测试的项目会得到 NOT ASSESSED，而非 WAIVED）
- 已实现 S1 修复；三个签核均 APPROVE
- `qa-lead` 选择冒烟检查；`/smoke-check` 返回 `NOT ASSESSED — no game tests found`

**输入：** `/hotfix`

**预期行为：**
1. `producer` 作为阻塞性签核启动，而非具名总监关卡；不出现任何关卡 ID
2. NOT ASSESSED 的 QA 结果被视为未满足，而非通过
3. 技能要么获取缺失的结果，要么将决定明确交给 producer，
   作为部署未验证热修复的决定。这一例外通道是
   有意为之：紧急修复可能必须在测试套件存在之前发布，但只能
   作为具名决定，绝不能作为悄然放行的关卡
4. 如果 producer 决定部署未验证版本，该决定 —— 由谁做出以及
   原因 —— 会记录在热修复记录中，且摘要的 QA 关卡行写明
   NOT ASSESSED，并说明原因以及这是谁的明确决定

**断言：**
- [ ] 输出中不出现任何关卡 ID（CD-*、TD-*、AD-*、PR-*）
- [ ] NOT ASSESSED 不会像 QA 关卡通过那样推进到阶段 6
- [ ] 仅在三个 APPROVE 签核加上 producer 明确决定部署未验证版本的情况下才继续部署
- [ ] 该决定记录在热修复记录中
- [ ] 摘要将 QA 关卡记录为 NOT ASSESSED，并说明原因以及这是谁的决定

---

### 用例 6：冒烟检查 FAIL —— 返回阶段 4，且 CONCERNS 签核仍然阻止部署

**Fixture：**
- 已实现 S1 修复；三个签核均 APPROVE；`qa-lead` 选择冒烟检查
- `/smoke-check` 返回 FAIL：“检测到玩家生命值钳制回归”
- 在修订后的修复上，`lead-programmer` 返回 CONCERNS（“钳制现在也作用于
  存档路径”）；`qa-tester` 和 `producer` 返回 APPROVE

**输入：** `/hotfix`

**预期行为：**
1. FAIL 阻止部署：技能带着失败的检查返回阶段 4，
   提出修订后的修复方案，并在改动代码之前再次询问“我可以实现此修复吗？”
2. 实现之后（阶段 4b），它重新运行阶段 5 的全部三个签核 ——
   其中包括 qa-tester 的回归运行 —— 然后执行 QA 步骤
3. `lead-programmer` 的 CONCERNS 与 REJECT 一样起阻止作用：它会被展示给
   用户，并在技能继续之前得到解决
4. 仅当三者都返回 APPROVE 且重新运行的冒烟检查通过后，才会询问阶段 6 的部署问题

**断言：**
- [ ] 冒烟检查 FAIL 绝不会到达部署问题
- [ ] 修订后的修复获得其自身的“我可以实现此修复吗？”批准
- [ ] 针对修订后的修复重新运行全部三个签核和 QA 步骤
- [ ] 签核返回的 CONCERNS 在解决之前阻止部署；它不被视为批准
- [ ] 在 FAIL 或 CONCERNS 仍然存在期间不发生任何合并、打标签或部署

---

## 协议合规性

- [ ] 在任何工作之前确认严重程度；S3 或更低为 REDIRECTED
- [ ] 在写入热修复记录之前询问“May I write”
- [ ] 在创建分支之前询问
- [ ] 在修改代码之前询问“May I implement this fix?”
- [ ] 使用 `commands.test` 运行针对性测试，绝不凭记忆写运行器命令行；当该键未设置（或没有覆盖测试）时记录 `Tests: NOT RUN — [reason]`
- [ ] 将 `/team-qa` 的 NOT APPROVED 或 BLOCKED 视为冒烟检查 FAIL
- [ ] 在部署问题选择 `[C] Stop here` 时，不合并、不打标签、不更新任何内容，且记录保持 IN PROGRESS
- [ ] 仅在三个 APPROVE 签核且 QA 关卡已运行的情况下部署 —— 或者，
      当 QA 关卡为 NOT ASSESSED 时，由 producer 明确决定部署
      未验证版本，并记录在热修复记录中
- [ ] 无论 `modes.automation` 为何，在任何合并、打标签或部署之前都询问
- [ ] 从其所修复的发布版本（其标签，或若存在则其 `release/*` 分支）开始热修复分支
- [ ] 在 `main` 上验证回移植，且仅当存在该发布版本的 `release/*` 分支时才在该分支上验证
- [ ] 在编辑缺陷文件之前询问“May I update”

---

## 覆盖说明

- 非 git 工作目录（“Not a git repository — create the branch manually.”）
  未单独测试。
- `qa-lead` 选择针对性的 `/team-qa feature: [system]` 通过（APPROVED /
  APPROVED WITH CONDITIONS）或完整 QA 未单独测试。
- 阶段 7 部署后验证（VERIFIED FIXED → `/bug-report close`；STILL
  PRESENT → 重新打开并评估回滚；CANNOT VERIFY → 缺陷保持打开，直到
  在已部署构建中实际执行其复现步骤，并通过
  `/bug-report verify` 的手动验证问题报告）未单独测试。
