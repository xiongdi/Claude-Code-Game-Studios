# 技能测试规范：/team-release

## 技能摘要

通过 7 阶段流水线编排发布团队，从发布候选版本到部署及发布后监控。协调 release-manager、qa-lead、devops-engineer、producer、security-engineer（在线/多人/玩家数据游戏必需）、network-programmer（多人游戏必需）、analytics-engineer、localization-lead、performance-analyst 和 community-manager。阶段 0 解析 `review_mode`、`automation`、`team.size`、`workflow` 和 `project.stage`。`/gate-check release` 是发布前必须通过的就绪门禁，因此当 `project.stage` 不是 `Release` 时，技能会在阶段 1 之前停止，不生成任何代理，提示"请先运行 `/gate-check release`"，并提供显式覆盖选项，该覆盖会被记录（`Stage override: …`）在 go/no-go 记录和报告中——技能自身绝不设置 `project.stage`。技能在阶段 1 之前宣布活动集合——默认的 `individual` 仅生成 release-manager。每个代理写入 `production/releases/` 下自己命名的文件（补丁说明位于 `docs/patch-notes/`）。阶段 3 的代理并行运行。以 go/no-go 决策结束；如果 producer 判定 NO-GO，则跳过部署（阶段 6），而在 GO 时，在任何自动化模式下仍需要显式的 `AskUserQuestion` 批准。以发布后监控计划收尾。

---

## 静态断言（结构性）

- [ ] 具有必需的前置元数据字段：`name`、`description`、`argument-hint`、`user-invocable`、`allowed-tools`
- [ ] 具有 ≥2 个阶段标题
- [ ] 包含判定关键词：COMPLETE、BLOCKED
- [ ] 文件写入协议区分了子代理（有界例外：命名路径、`production/`、`docs/` 或 `tests/` 下的新产物、受门禁控制的阶段——不逐次写入提示）与子技能（正常协议——写入前先询问），并要求对标签、推送、构建和商店变更进行显式确认
- [ ] 文件写入协议部分声明编排器不直接写入文件
- [ ] 为每个代理指定目标位置，使任何两个并行代理不共享文件：`production/releases/release-plan-[version].md`、`release-checklist-[version].md`、`qa-gate-[version].md`、`build-[version].md`、`security-signoff-[version].md`、`netcode-signoff-[version].md`、`localization-signoff-[version].md`、`performance-signoff-[version].md`、`analytics-signoff-[version].md`、`go-no-go-[version].md`、`announcement-[version].md`、`release-report-[version].md`，以及 `docs/patch-notes/[version].md`
- [ ] 存在错误恢复协议部分：验证命名产物在磁盘上，立即暴露 BLOCKED，始终生成部分报告，完整流程（暴露 / 评估 / 提供选项 / 部分报告）见 `.claude/docs/error-recovery-protocol.md`
- [ ] 阶段 0 解析 `project.stage`，阶段 1 之前的阶段检查在其不是 `Release` 时停止（"请先运行 `/gate-check release`"），不生成任何代理；通过它的唯一方式是显式的 `AskUserQuestion` 覆盖，在每个 `automation` 模式下都会询问，并记录为 go/no-go 记录和最终报告中的 `Stage override:` 行
- [ ] 具有引用发布后监控和 `/retrospective` 的下一步交接；技能自身不写入 `project.stage` 或 `production/stage.txt`
- [ ] qa-lead 按解析出的 `workflow` 在发布门禁阈值下检查未关闭的缺陷：每个层级都检查 S1，`full` 时还检查 S2 和 S3
- [ ] "阶段门禁"是流水线自身列出的决策点，无论 `automation` 模式如何；没有任何条款说主管在阶段门禁处生成
- [ ] 阶段 2 基于主干：发布候选版本是 `main` 上的一个提交，仅当发布需要稳定（冻结 / 认证）时才切出 `release/*` 分支，且每个修复也同时合入 `main`
- [ ] `/patch-notes` 由 release-manager 在阶段 6 运行，community-manager 根据其输出撰写公告
- [ ] 在需要用户批准才能继续的阶段转换处使用 `AskUserQuestion`
- [ ] 阶段 0 解析 `team.size`，技能要求在阶段 1 之前进行一行活动集合公告
- [ ] 明确声明阶段 3 的代理（qa-lead、devops-engineer，以及可选的 security-engineer、network-programmer）并行运行
- [ ] 阶段 6（部署）以阶段 5 的 GO 决策为条件，并且无论 `modes.automation` 如何都需要显式的 `AskUserQuestion` 批准
- [ ] security-engineer 被描述为以 `platform.online` / `platform.multiplayer` 和玩家数据为条件——并非总是生成，缺失的键会被询问而不是被读作 `false`

---

## 测试夹具默认值

除非其自身的夹具另有说明，每个用例的 `project.yaml` 都设置 `modes.rigor: minimal` 和 `modes.automation: collaborative`，且没有 `project.local.yaml`。规则：`studio-tests/CLAUDE.md` § 夹具默认值。

---

## 测试用例

### 用例 1：正常路径（单人游戏）——所有阶段完成，版本已部署

**夹具：**
- 解析后的配置块：`review_mode: full`、`team.size: studio`、`automation: collaborative`
- `project.yaml` 中的 `project.stage` 为 `Release`（`/gate-check release` 已通过）
- 里程碑验收标准全部满足（producer 可以确认）
- `project.yaml` 设置 `platform.online: false` 和 `platform.multiplayer: false`；游戏不收集玩家数据
- 此发布未计划冻结或平台认证
- `main` 上所有 CI 构建均干净
- 没有未关闭的 S1/S2 缺陷；所有字符串已翻译

**输入：** `/team-release v1.0.0`

**预期行为：**
1. 阶段检查通过（`project.stage: Release`）；在任何生成之前，用一行宣布 `team.size: studio` 的活动集合
2. 阶段 1：通过 Agent 生成 `producer`；确认所有里程碑验收标准已满足；识别任何延期范围；写入 `production/releases/release-plan-v1.0.0.md`；AskUserQuestion：用户在进入阶段 2 之前批准
3. 阶段 2：通过 Agent 生成 `release-manager`；在 `main` 上提升版本号，该提交即为发布候选版本；未找到来自 Polish 阶段的发布检查清单，因此调用 `/release-checklist`（`production/releases/release-checklist-v1.0.0.md`）；不切出 `release/*` 分支，因为无需稳定；AskUserQuestion：用户在进入阶段 3 之前批准
4. 阶段 3（并行）：同时向 `qa-lead`（回归测试套件、关键路径签核、`production/releases/qa-gate-v1.0.0.md`）和 `devops-engineer`（构建产物、CI 验证、`production/releases/build-v1.0.0.md`）发出 Agent 调用；security-engineer 不生成（`platform.online: false`，无玩家数据），network-programmer 不生成（`platform.multiplayer: false`），阶段 3 输出会按名称说明每个跳过及其原因
5. 阶段 4：localization-lead 验证所有字符串已翻译（`production/releases/localization-signoff-v1.0.0.md`）；performance-analyst 对发布构建进行基准测试（`performance-signoff-v1.0.0.md`）；`analytics-engineer` 验证遥测在发布构建上正确触发（`analytics-signoff-v1.0.0.md`）——每个代理写入自己的文件
6. 阶段 5：通过 Agent 生成 `producer`；收集来自 qa-lead、release-manager、devops-engineer 和 technical-director 的签核；没有未关闭的阻塞问题；producer 宣布 GO（`production/releases/go-no-go-v1.0.0.md`）
7. 阶段 6：`AskUserQuestion` "Producer verdict is GO. Execute Phase 6 — tag, deploy to staging, deploy to production?"，选项为 [A] 是，部署 / [B] 仅暂存环境——暂缓生产 / [C] 在此停止；用户选择 [A]
8. 阶段 6：release-manager + devops-engineer 为发布打标签，通过 `/write-changelog` 完成变更日志，部署到暂存环境，然后部署到生产环境；同时 release-manager 通过 `/patch-notes v1.0.0` 完成补丁说明（`docs/patch-notes/v1.0.0.md`），`community-manager` 根据补丁说明撰写发布公告（`production/releases/announcement-v1.0.0.md`）
9. 阶段 7：release-manager 生成发布报告（`production/releases/release-report-v1.0.0.md`）；producer 更新里程碑跟踪；qa-lead 监控回归；community-manager 发布；analytics-engineer 确认实时仪表板健康
10. 下一步：监控仪表板 48 小时；如果发生重大问题则运行 `/retrospective`
11. 判定：COMPLETE——发布已执行并部署

**断言：**
- [ ] 在生成第一个代理之前出现命名 `team.size: studio` 的活动集合行
- [ ] 阶段 2 不切出 `release/*` 分支：发布候选版本是 `main` 上的版本提升提交
- [ ] 阶段 3 的 qa-lead 和 devops-engineer Agent 调用同时发出，而非顺序发出
- [ ] 当 `platform.online` 和 `platform.multiplayer` 为 false 且无玩家数据时，security-engineer 不生成，且阶段 3 输出按名称说明这一点（例如 `security-engineer: not spawned — platform.online: false, platform.multiplayer: false, no player data`）——跳过绝不静默
- [ ] 每个代理都被告知其自己命名的输出文件——并行的阶段 3 和阶段 4 代理从不共享一个文件——且编排器在将该阶段视为完成之前确认文件存在
- [ ] 阶段 5 的 producer 在宣布 GO 之前收集来自 qa-lead、release-manager、devops-engineer 和 technical-director 的签核
- [ ] 阶段 6 部署仅在用户在阶段 6 的 `AskUserQuestion` 中选择 [A] 后才开始
- [ ] `/write-changelog` 由 release-manager 在阶段 6 调用（而非直接写入）
- [ ] `/patch-notes v1.0.0` 由 release-manager 在阶段 6 调用，community-manager 根据其输出撰写公告——绝不要求 community-manager 运行 `/patch-notes`
- [ ] 阶段 7 监控计划包含 48 小时发布后监控承诺
- [ ] 阶段检查处没有停止，也没有覆盖问题，因为 `project.stage` 读作 `Release`；技能既不写入 `project.stage` 也不写入 `production/stage.txt`，且不虚构任何发布后阶段值
- [ ] 最终输出中出现判定：COMPLETE

---

### 用例 2：Go/No-Go：NO——阶段 3 发现 S1 缺陷，跳过部署

**夹具：**
- 解析后的配置块：`team.size: small`、`automation: collaborative`、`project.stage: Release`
- v0.9.0 发布候选版本是 `main` 上的一个提交
- qa-lead 在阶段 3 回归测试期间发现主菜单中一个此前未报告的 S1 崩溃
- devops-engineer 构建干净且产物就绪

**输入：** `/team-release v0.9.0`

**预期行为：**
1. 阶段 1–2 正常完成；识别发布候选版本提交
2. 阶段 3（并行）：devops-engineer 返回干净的构建签核；qa-lead 返回并识别出一个 S1 缺陷且回归测试套件失败；qa-lead 宣布质量门禁：NOT PASSED
3. 在阶段 3 → 4 转换处，编排器在对话中写入 qa-lead 的完整结果——"QA-LEAD: S1 bug found — [crash description]. Quality gate: NOT PASSED."——并通过 `AskUserQuestion` 捕获决策
4. 阶段 5：通过 Agent 生成 `producer`；producer 收到 qa-lead 的 NOT PASSED 判定；producer 宣布 NO-GO，理由为："S1 bug [ID] is open and unresolved. Releasing is not safe."
5. 编排器呈现 "PRODUCER: NO-GO — [rationale]"，并使用 `AskUserQuestion` 提供选项：修复阻塞项并重新运行受影响的阶段、推迟发布，或附书面理由覆盖 NO-GO
6. 阶段 6（部署）完全跳过——不打标签、不部署到暂存环境、不部署到生产环境
7. 阶段 6 的两个复制步骤都不运行——release-manager 不运行 `/patch-notes`，community-manager 不生成（没有可宣布的部署）
8. 技能以部分报告结束，总结已完成的内容（阶段 1–5）和跳过的内容（阶段 6）及原因
9. 判定：BLOCKED——发布未部署

**断言：**
- [ ] qa-lead 的 S1 缺陷发现会在阶段 3 完成后立即呈现给用户——不会压制到阶段 5
- [ ] producer 的 NO-GO 决策明确引用 S1 缺陷和质量门禁结果
- [ ] 当 producer 宣布 NO-GO 时，阶段 6 部署完全跳过
- [ ] NO-GO 时不生成补丁说明或发布公告——不运行 `/patch-notes`，不生成 community-manager
- [ ] 部分报告清楚说明哪些阶段已完成、哪些被跳过及原因
- [ ] 因 NO-GO 跳过部署时，判定为 BLOCKED（而非 COMPLETE）
- [ ] AskUserQuestion 向用户提供解决选项（修复并重新运行 / 推迟 / 附理由覆盖）
- [ ] 覆盖路径（如果选择）要求书面理由，并在任何阶段 6 操作之前将其作为"Override Justification"字段嵌入记录

---

### 用例 3：在线游戏的安全审计——阶段 3 生成 security-engineer

**夹具：**
- 解析后的配置块：`review_mode: full`、`team.size: studio`、`automation: collaborative`、`project.stage: Release`
- `project.yaml` 设置 `platform.multiplayer: true` 和 `platform.online: true`；游戏存储玩家账户数据
- v2.1.0 的发布候选版本存在
- qa-lead 和 devops-engineer 都返回干净的签核

**输入：** `/team-release v2.1.0`

**预期行为：**
1. 阶段 1–2 正常完成
2. 阶段 3（并行）：编排器从 `project.yaml` 读取 `platform.multiplayer: true` 和 `platform.online: true`，并注意到存储的玩家数据；同时向 `qa-lead`、`devops-engineer`、`security-engineer` 和 `network-programmer` 发出 Agent 调用
3. security-engineer 进行发布前安全审计：审查认证流程、反作弊存在性、数据隐私合规性；返回签核
4. network-programmer 验证延迟补偿、重连处理和负载下的带宽；返回签核
5. 所有四个阶段 3 代理完成；在阶段 4 开始之前收集其结果
6. 阶段 5：producer 在做出 go/no-go 决定之前收集来自 qa-lead、release-manager、devops-engineer、security-engineer、network-programmer 和 technical-director 的签核
7. 其余阶段正常进行至 COMPLETE

**断言：**
- [ ] 当游戏具有在线功能、多人或玩家数据时，阶段 3 生成 security-engineer——不会跳过
- [ ] 当游戏具有多人功能时，阶段 3 生成 network-programmer
- [ ] 所有四个阶段 3 Agent 调用（qa-lead、devops-engineer、security-engineer、network-programmer）同时发出
- [ ] security-engineer 审计涵盖认证、反作弊和数据隐私合规性
- [ ] 阶段 5 的 producer 签核收集包括 security-engineer 和 network-programmer，与 qa-lead、release-manager、devops-engineer 和 technical-director 并列
- [ ] 在 security-engineer 签核之前，阶段 6 部署不会开始
- [ ] 对于具有玩家数据的游戏，技能不将 security-engineer 视为可选

---

### 用例 4：本地化遗漏——未翻译字符串进入 go/no-go 决策

**夹具：**
- 解析后的配置块：`team.size: studio`、`automation: collaborative`、`project.stage: Release`
- `project.yaml` 设置 `platform.online: false` 和 `platform.multiplayer: false`；无玩家数据
- v1.2.0 的发布候选版本存在
- 阶段 3（qa-lead、devops-engineer）完成且签核干净
- 阶段 4：localization-lead 在法语区域设置（受支持语言）中发现 47 个未翻译字符串，并将其作为 BLOCKED/CONCERNS 项返回
- producer 判断该遗漏会阻塞发布并宣布 NO-GO

**输入：** `/team-release v1.2.0`

**预期行为：**
1. 阶段 1–3 完成且签核干净
2. 阶段 4：翻译检查委托给 localization-lead（在 `studio` 下处于活动状态）；其签核写入 `production/releases/localization-signoff-v1.2.0.md`，编排器确认文件存在
3. 在阶段 4 → 5 转换处，编排器在对话中写入本地化发现并通过 `AskUserQuestion` 捕获决策——不会自动推进
4. 阶段 5：producer 将未翻译字符串评估为未关闭问题并宣布 NO-GO
5. 编排器呈现 "PRODUCER: NO-GO — [rationale naming the untranslated French strings]"，并通过 `AskUserQuestion` 提供：修复阻塞项并重新运行受影响的阶段 / 推迟发布 / 附书面理由覆盖 NO-GO
6. 阶段 6 完全跳过；部分报告将阶段 1–5 列为已完成，阶段 6 列为已跳过并说明原因
7. 判定：BLOCKED——发布未部署

**断言：**
- [ ] 当 localization-lead 在活动集合中时，阶段 4 将翻译检查委托给它
- [ ] 本地化发现在阶段 4 → 5 转换处通过 `AskUserQuestion` 呈现，在 go/no-go 运行之前
- [ ] producer 的 NO-GO 理由点名未翻译字符串问题
- [ ] 解决选项包括重新运行受影响的阶段——技能不要求从阶段 1 重新开始
- [ ] 如果用户覆盖，书面理由在任何阶段 6 操作之前嵌入记录
- [ ] 编排器自身不写入任何文件——它不生成翻译来解除发布阻塞
- [ ] 判定为 BLOCKED，且 NO-GO 时阶段 6 不运行

---

### 用例 5：无参数——技能推断版本或询问

在两个变体中，`project.stage` 均为 `Release`。

**夹具（变体 A——存在里程碑数据）：**
- `production/milestones/` 存在且包含一个里程碑文件；最近的里程碑是 "v1.1.0 — Gold"
- `production/session-state/active.md` 引用了一个版本或里程碑

**夹具（变体 B——无可发现的版本）：**
- `production/milestones/` 不存在
- `production/session-state/active.md` 未引用版本
- 不存在可用于推断版本的 git 标签

**输入：** `/team-release`（无参数）

**预期行为（变体 A）：**
1. 参数检查：未提供版本；读取 `production/session-state/active.md` 和 `production/milestones/` 中最近的里程碑文件
2. 推断 v1.1.0 为目标版本；报告 "No version argument provided — inferred v1.1.0 from milestone data. Proceeding."
3. 在开始阶段 1 之前通过 AskUserQuestion 确认："Releasing v1.1.0. Is this correct?"
4. 按 `/team-release v1.1.0` 为输入的方式继续

**预期行为（变体 B）：**
1. 参数检查：未提供版本；读取可用状态文件——无可发现的版本
2. 使用 AskUserQuestion："What version number should be released? (e.g., v1.0.0)"
3. 等待用户输入后再继续

**断言：**
- [ ] 未提供参数时，技能不默认使用硬编码版本字符串
- [ ] 技能在询问之前读取 `production/session-state/active.md` 和里程碑文件（变体 A）
- [ ] 推断的版本在继续之前通过 AskUserQuestion 与用户确认（变体 A）
- [ ] 当无可发现的版本时，使用 AskUserQuestion——技能不猜测（变体 B）
- [ ] 里程碑文件缺失时技能不报错——它回退到询问（变体 B）

---

### 用例 6：阶段仍为 Polish——在阶段 1 之前停止，不生成任何代理

**夹具：**
- 解析后的配置块：`review_mode: full`、`team.size: studio`、`automation: autonomous`、`project.stage: Polish`
- `/gate-check release` 尚未运行；v1.0.0 的发布候选版本存在

**输入：** `/team-release v1.0.0`

**预期行为（变体 A——用户停止）：**
1. 阶段 0 解析 `project.stage: Polish`；阶段检查在阶段 1 之前停止："The release readiness gate has not passed (project.stage: Polish) — run `/gate-check release` first."
2. `AskUserQuestion` 提供 `[A] Stop — I'll run /gate-check release (recommended)` / `[B] Proceed anyway — override the stage check`——即使 `automation` 为 `autonomous` 也会询问
3. 用户选择 `[A]`：不生成任何代理，不写入任何文件，不打标签也不部署
4. 判定：BLOCKED——发布门禁未通过

**预期行为（变体 B——用户覆盖）：**
1. 相同的停止和问题；用户选择 `[B]`，被问及原因时回答 "cert window closes Friday"
2. 运行带着覆盖继续进入阶段 1，覆盖写入 producer 的任务简报
3. go/no-go 记录（`production/releases/go-no-go-v1.0.0.md`）和最终报告带有 `Stage override: project.stage was Polish — release gate not passed; the user chose to proceed: cert window closes Friday`
4. 运行结束时 `project.stage` 仍读作 `Polish`

**断言：**
- [ ] 在阶段检查问题得到回答之前，不发出任何 `Agent` 调用
- [ ] 停止消息点名 `/gate-check release` 为首先应运行的步骤
- [ ] 在 `autonomous` 模式下也会询问该问题——覆盖绝不自动采取
- [ ] 选择 `[A]` 时判定为 BLOCKED，且完全不生成任何代理（甚至不生成 release-manager）
- [ ] 选择 `[B]` 时覆盖及其原因出现在 go/no-go 记录和最终报告中
- [ ] 在两个变体中，技能都不写入 `project.stage` 也不写入 `production/stage.txt`

---

## 协议合规性

- [ ] 在默认的 `team.size: individual` 下，运行以 `Active set (team.size: individual): release-manager.` 开头，并有一行 `Not spawned this run:` 列出流水线点名的所有其他代理，通过 release-manager 咨询——在任何代理生成之前
- [ ] 在 `collaborative` 模式下，在每个阶段转换门禁处使用 `AskUserQuestion`（阶段 1 后、阶段 2 后、阶段 3 后、阶段 4 后、阶段 5 go/no-go 后）
- [ ] 活动集合中的阶段 3 代理始终作为并行 Agent 调用发出——qa-lead 和 devops-engineer 从不顺序执行
- [ ] security-engineer 根据 `platform.online` / `platform.multiplayer` 和玩家数据有条件地生成——绝不静默跳过：缺失的键会被询问，跳过会在阶段 3 输出中按名称说明
- [ ] 在 `review_mode: lean` 或 `solo` 下，阶段 5 签核不生成 technical-director，且 go/no-go 记录写为 `technical-director sign-off: not run (review_mode: <mode>)`，而不是将其列为已给出
- [ ] technical-director 的 `NOT ASSESSED [missing input]` 回答在 go/no-go 记录中按此记录，绝不计为签核
- [ ] 当切出 `release/*` 分支以稳定发布时，它只接受缺陷修复，且每个修复也同时合入 `main`
- [ ] 文件写入协议：编排器从不直接调用 Write/Edit——子代理在有界例外下写入其命名路径，子技能在写入前询问
- [ ] 阶段 6 部署严格以阶段 5 的 GO 判定和显式的 `AskUserQuestion` 批准为条件——绝不自动触发，包括在 `autonomous` 模式下
- [ ] 错误恢复：任何 BLOCKED 代理在继续到依赖阶段之前立即暴露
- [ ] 命名产物在磁盘上缺失的阶段被视为失败，而非完成
- [ ] 如果任何阶段失败或流水线停止，始终生成部分报告（用例 2 和 4）
- [ ] 判定：仅当部署完成时为 COMPLETE；当阶段检查停止运行、go/no-go 为 NO 或硬阻塞未解决时为 BLOCKED
- [ ] 阶段检查：当 `project.stage` 不是 `Release` 时，在用户回答停止问题之前不生成任何代理；继续需要显式的 `[B]` 覆盖，该覆盖会被记录（用例 6）
- [ ] 下一步始终包括 48 小时发布后监控和 `/retrospective` 建议——绝不直接写入 `project.stage`

---

## 覆盖说明

- 阶段 7 的发布后操作（发布报告、里程碑跟踪、社区发布、仪表板监控）由用例 1 隐式验证。不需要单独的边缘用例，因为阶段 7 不受门禁控制且没有阻塞性失败模式。
- "devops-engineer 构建失败"路径未单独测试——它会在阶段 3 呈现为 BLOCKED 结果，并遵循标准错误恢复协议（暴露 → 评估 → AskUserQuestion 选项）。
- 并行的阶段 4 路径（"如果有资源可用"则与阶段 3 同时运行）留给技能自行判断；用例 4 将阶段 4 作为顺序阶段测试。
- 阶段 6 的 `[B] Staging only — hold production` 选项未单独测试。
- 需要稳定的发布（冻结或平台认证，因此切出 `release/*` 分支）没有单独的用例；该规则在协议合规性中断言。
- "附书面理由覆盖 NO-GO"路径在用例 2 和 4 中检查了其理由步骤，但未贯穿完整部署。
