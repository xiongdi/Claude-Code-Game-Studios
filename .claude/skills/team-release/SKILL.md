---
name: team-release
description: "Orchestrate the release team — release-manager, qa-lead, devops-engineer, producer — to execute a release from candidate to deployment."
argument-hint: "[version number or 'next'] [--review full|lean|solo]"
user-invocable: true
allowed-tools: Read, Glob, Grep, Write, Edit, Agent, AskUserQuestion, TaskCreate, TaskGet, TaskList, TaskUpdate, Bash(bash "*/.claude/skills/team-release/../../hooks/yaml-helper.sh" resolve_config *)
model: sonnet
---
# 团队发布

**参数检查：** 如果未提供版本号：
1. 读取 `production/session-state/active.md` 以及 `production/milestones/` 中最新的文件（如果存在），以推断目标版本。
2. 如果找到了版本：报告 "未提供版本参数 — 已从里程碑数据推断出 [version]。继续执行。" 然后用 `AskUserQuestion` 确认："正在发布 [version]。是否正确？"
3. 如果无法确定版本：使用 `AskUserQuestion` 询问 "应该发布哪个版本号？（例如 v1.0.0）"，并等待用户输入后再继续。不要默认使用硬编码的版本字符串。

当此技能被调用时，通过结构化流水线编排发布团队。

**决策点：** 在每个阶段转换时，使用 `AskUserQuestion` 将子代理的提案作为可选项呈现给用户。在对话中写出代理的完整分析，然后用简洁的标签记录决策。在 `collaborative` 模式下，用户必须在进入下一阶段前批准。在 `guided` 模式下，除非某个阶段为 BLOCKED，否则流水线自动推进；在 `autonomous` 模式下，它端到端运行，并通过 `log_decision` 记录每个阶段的结果。属于 `automation_always_ask` 类别（`is_always_ask_category` 辅助函数）的决策无论何种模式都会提示。参见 `.claude/docs/automation-modes.md`。

## 阶段 0：解析配置

!`bash "${CLAUDE_SKILL_DIR}/../../hooks/yaml-helper.sh" resolve_config --keys review_mode,automation,team.size,workflow,project.stage`

已在上面解析 — 直接使用；`--review` 会覆盖 `review_mode`。无配置块 → 使用 `.claude/docs/config-resolution.md` 中的默认值。

**阶段检查 — 在生成任何代理之前。** 此技能交付一次发布，而 `/gate-check release` 是必须先通过的准备就绪门禁；只有它的 PASS 才会将 `project.stage` 设为 `Release`。如果解析出的 `project.stage` 是其他任何值 — `Polish`、更早的阶段或未设置 — 在阶段 1 之前停止，不生成任何代理：

> "发布准备就绪门禁尚未通过（project.stage: [stage]）— 请先运行 `/gate-check release`。"

然后使用 `AskUserQuestion` 询问，在所有 `automation` 模式下 — 覆盖永远不会替用户做出：`[A] 停止 — 我将运行 /gate-check release（推荐）` / `[B] 仍然继续 — 覆盖阶段检查`。选择 `[A]` 时，结束运行：结论 **BLOCKED** — 发布门禁未通过。选择 `[B]` 时，询问（纯文本）原因，然后将覆盖记录为 `Stage override: project.stage was [stage] — release gate not passed; the user chose to proceed: [reason]`，写入阶段 1 简报、go/no-go 记录（`go-no-go-[version].md`）以及最终报告中。覆盖永远不会改变阶段本身。

`review_mode` 设定总监门禁的深度，而此流水线没有总监门禁：在任何 `review_mode` 下，下面的任何阶段都不会生成 CD-、TD-、PR- 或 AD-PHASE-GATE。它的阶段门禁是流水线自身的决策点（定义在下面的 `team.size` 下），在这些决策点上工作的代理是团队成员，而不是总监门禁。

`automation` 驱动上面的决策点说明。参见上面的决策点说明和 `.claude/docs/automation-modes.md`，了解每种模式如何改变流水线行为。

**`team.size`**：哪些代理处于活动状态（与 review_mode 的门禁深度和工作流文档正交）。
- **`individual`**（默认）：仅 `release-manager`。其他代理通过 release-manager 咨询，不单独生成。
- **`small`**：+ `producer` + `devops-engineer` + `qa-lead` + `community-manager`。
- **`studio`**：+ `security-engineer` + `analytics-engineer` + `localization-lead` + `performance-analyst`，以及当游戏为多人游戏时的 `network-programmer`（即文档中描述的完整流水线）。
在 `individual` 下需要的非核心代理会通过最近的活动核心代理路由，并附带一条信息性说明。**"阶段门禁"指任何以本流水线自身列出的 `AskUserQuestion` 决策点结束的阶段** — 上面决策点下的转换、阶段检查，或阶段 6 的部署问题 — **无论 `automation` 模式为何。** `guided` 和 `autonomous` 改变的是门禁如何通过（自动推进，或用 `log_decision` 记录），而不是它是否为门禁，因此下面的有界例外条件 (3) 在任何模式下都成立。被限制为"仅阶段门禁"的代理只在这些点生成，不在其他点生成。此活动集范围界定适用于下面的整个流水线：任何阶段如果点名了活动集之外的代理，都会通过最近的核心代理路由，而不是生成它。

**在阶段 1 之前宣布活动集 — 绝不要让这种收缩悄无声息。**
在生成任何东西之前，用一行说明本次运行实际会生成哪些代理，以及下面流水线点名但在解析出的 `team.size` 下**不会**生成哪些代理。例如：

> `Active set (team.size: <resolved>): <上面为该规模列出的代理>。`
> `Not spawned this run: <本流水线点名的其他所有代理> — consulted`
> `through <nearest active core agent>. Raise team.size (or modes.rigor) to widen.`

请直接根据上面的 `team.size` 列表和本文件自身流水线点名的代理来填写 — 不要照抄示例。两个集合因编排器而异。

下面的流水线读起来像是多代理扇出，而在发布的默认配置下它是一两个代理 — `team-release` 点名十个，运行一个；`team-narrative` 在五个阶段中点名六个，只运行 `writer`。**这种收缩是正确的**：`team.size` 以严谨度为前提，而狭窄的默认值是 token 杠杆。如果不说明这一点，读者就无法区分正确收缩的运行和损坏的流水线，而上面那条"通过最近的核心代理路由并附带信息性说明"的逐代理规则在路由时触发，从不说明整个运行的形态。

这与本文件其他地方跳过检查的报告规则相同：**一个被强制执行但从未被呈现的约束，对阅读输出的人来说，与从未被强制执行的约束无法区分。**

## 团队构成
- **release-manager** — 发布标签、版本管理、变更日志、补丁说明、部署
- **qa-lead** — 测试签核、回归测试套件、发布质量门禁
- **devops-engineer** — 构建流水线、构建产物、部署自动化
- **security-engineer** — 发布前安全审计（如果游戏有在线/多人功能或玩家数据则调用）
- **network-programmer** — 网络代码稳定性签核（如果游戏有多人模式则调用）
- **analytics-engineer** — 验证遥测事件正确触发且仪表板已上线
- **localization-lead** — 验证每个发布的字符串都已翻译
- **performance-analyst** — 将发布构建与其性能目标进行基准测试
- **community-manager** — 发布公告和面向玩家的信息，基于补丁说明撰写
- **producer** — Go/no-go 决策、利益相关者沟通、排期

## 如何委派

使用 `Agent` 工具将每个团队成员作为子代理生成：
- `subagent_type: release-manager` — 发布标签、版本管理、变更日志、补丁说明、部署
- `subagent_type: qa-lead` — 测试签核、回归测试套件、发布质量门禁
- `subagent_type: devops-engineer` — 构建流水线、构建产物、部署自动化
- `subagent_type: security-engineer` — 针对在线/多人/数据功能的安全审计
- `subagent_type: analytics-engineer` — 遥测事件验证和仪表板就绪状态
- `subagent_type: community-manager` — 发布沟通，基于补丁说明撰写
- `subagent_type: producer` — Go/no-go 决策、利益相关者沟通
- `subagent_type: network-programmer` — 网络代码稳定性签核（如果游戏有多人模式则调用）
- `subagent_type: localization-lead` — 翻译完整性签核（阶段 4）
- `subagent_type: performance-analyst` — 对照目标的性能基准测试（阶段 4）

**为每个代理提供简报 — 不要倾倒上下文。** 只读取一次共享输入，并内联传递提炼后的简报：每个代理实际需要的那些行，绝不要为你已经读过的文档传递文件路径（拿到路径的代理会重新读取整个文件）。只有当你尚未读过且只有该代理需要的文档时，才传递路径。

**在每个代理提示的末尾加上返回契约：** "将你的完整输出写入 `[path]` — 该指定路径是你在下面有界例外下的写入授权，因此无需单独批准提示即可写入。只返回 (1) 写入的路径，(2) 不超过 5 条要点的决策摘要，(3) 任何 BLOCKED/CONCERNS 项，每项一行。不要复述你读过的文档。" 没有它，代理会把读过的所有内容都返回到此会话中。

**用真实路径替换 `[path]`。** 每个代理在 `production/releases/` 下一个文件，除了两个其位置固定在别处的代理。一个活动代理代替活动集之外的代理时，写入该代理的文件：

| 阶段 / 代理 | 写入到 | 目标位置由谁固定 |
|---|---|---|
| 1 producer | `production/releases/release-plan-[version].md` | 此技能 |
| 2 release-manager | `production/releases/release-checklist-[version].md` | `/release-checklist` |
| 3 qa-lead | `production/releases/qa-gate-[version].md` | 此技能 |
| 3 devops-engineer | `production/releases/build-[version].md` | 此技能 |
| 3 security-engineer | `production/releases/security-signoff-[version].md` | 此技能 |
| 3 network-programmer | `production/releases/netcode-signoff-[version].md` | 此技能 |
| 4 localization-lead | `production/releases/localization-signoff-[version].md` | 此技能 |
| 4 performance-analyst | `production/releases/performance-signoff-[version].md` | 此技能 |
| 4 analytics-engineer | `production/releases/analytics-signoff-[version].md` | 此技能 |
| 5 go/no-go | `production/releases/go-no-go-[version].md` | 此技能 |
| 6 release-manager | `docs/patch-notes/[version].md` | `/patch-notes` |
| 6 community-manager | `production/releases/announcement-[version].md` | 此技能 |
| 7 release-manager | `production/releases/release-report-[version].md` | 此技能 |

> **这十三个输出中的每一个都需要一个明确的目标位置。**
> `production/releases/` 是 `/release-checklist` 已经写入的位置，而
> `docs/patch-notes/[version].md` 是 `/patch-notes` 已经写入的位置，因此无论由哪个技能生成，发布记录都落在同一个地方。
>
> **每个代理一个单独的文件，而不是一个追加的记录。** 阶段 3 和阶段 4
> 并行生成代理；两个代理追加到同一个文件会产生竞争，失败者的部分会悄无声息地消失。

> **为什么这不违反协作协议。** `CLAUDE.md` 要求代理在 Write/Edit 之前询问 "May I write this to [filepath]?"。在此生成的子代理**无需**询问即可写入，这是一个刻意的、有界的例外，而不是疏忽 — 与已经为 `consistency-check` 追加到 `active.md` 所做的决定相同。该例外仅在以下三项全部成立时成立：(1) 路径是**你**在提示中点名的，因此用户在批准该阶段时也批准了目标位置；(2) 它是 `production/`、`docs/` 或 `tests/` 下的新产物，绝不是对现有源代码或配置的编辑；(3) 产生它的阶段本身在流水线推进之前由 `AskUserQuestion` 门控。超出这三项，代理必须询问。**不要通过为每个子代理单独询问来"修复"这一点** — 每个阶段每个代理一个提示会让编排器无法使用，这正是该例外存在的原因。

在流水线允许的地方并行启动独立代理（例如，阶段 3 的代理可以同时运行）。

## 流水线

### 阶段 1：发布规划
委派给 **producer**：
- 确认所有里程碑验收标准均已满足
- 识别本次发布中推迟的任何范围项
- 设定目标发布日期并通知团队
- 输出：带有范围确认的发布授权

### 阶段 2：发布候选
委派给 **release-manager**：
- 在 `main` 上的所有相关文件中提升版本号；携带版本提升的提交即为发布候选。开发基于主干 — 发布是 `main` 上的一个标签（在阶段 6 应用），而不是一个分支
- 确认 Polish 阶段的发布检查清单（`/release-checklist`，在 `/gate-check release` 之前运行）已针对此候选完成；仅当不存在时才现在运行它
- 仅当本次发布需要稳定化（冻结、平台认证）时，才从候选切出 `release/[version]` 分支 — 只在该分支上修复 bug，且每个修复也要落到 `main` 上
- 输出：发布候选提交（以及 `release/*` 分支，如果切出了的话）和检查清单

### 阶段 3：质量门禁（并行）
并行委派：
- **qa-lead**：执行完整回归测试套件。测试所有关键路径。验证没有处于 `/gate-check release` 针对此 `workflow` 所阻断的严重级别的未解决 bug：所有层级均为 S1，`full` 下还包括 S2 和 S3。签核质量。
- **devops-engineer**：为所有目标平台构建发布产物。验证构建干净且可复现。在 CI 中运行自动化测试。
- **security-engineer** *（如果游戏有在线功能、多人模式或玩家数据）*：进行发布前安全审计。审查身份验证、反作弊、数据隐私合规性。签核安全态势。
- **network-programmer** *（如果游戏有多人模式）*：签核网络代码稳定性。验证延迟补偿、重连处理和负载下的带宽使用。

当任一代理在活动集中时，根据 `project.yaml` 中的 `platform.online` 和 `platform.multiplayer`，以及游戏是否存储玩家数据来决定其条件。缺失的键不是 `false`：询问用户，而不是假设是离线游戏。基于这些理由跳过的代理会在阶段 3 输出中按名称说明 — 例如 `security-engineer: not spawned — platform.online: false, platform.multiplayer: false, no player data`。

### 阶段 4：本地化、性能和遥测
委派（如果资源可用，可与阶段 3 并行运行）：
- 验证所有字符串都已翻译（如果可用，委派给 **localization-lead**）
- 对照目标运行性能基准测试（如果可用，委派给 **performance-analyst**）
- **analytics-engineer**：验证所有遥测事件在发布构建上正确触发。确认仪表板正在接收数据。检查关键漏斗（新手引导、进度、变现（如适用））是否已埋点。
- 输出：本地化、性能和遥测签核 — 每个代理一个文件（见上表）

### 阶段 5：Go/No-Go
在委派之前，获取 **technical-director** 的发布签核。producer 无法生成代理，因此由编排器来做：仅在 `review_mode: full` 下生成 `technical-director` — 这是总监评审，不是 PHASE-GATE，因此 `lean` 和 `solo` 会跳过它。要求对发布候选的技术状态给出 GO、CONCERNS 或 NO-GO，或给出 NOT ASSESSED 并说明它无法读取的内容。当它未被生成时，go/no-go 记录写 `technical-director sign-off: not run (review_mode: <mode>)`，而不是将其列为已给出；NOT ASSESSED 的回答按原样记录，绝不计为签核。

委派给 **producer**，传递目前收集到的所有签核：
- 收集来自以下各方的签核：qa-lead、release-manager、devops-engineer、security-engineer（如果在阶段 3 生成）、network-programmer（如果在阶段 3 生成），以及 technical-director（如果在上面生成）
- 如果有阶段检查覆盖，将其作为 `Stage override:` 行带入 go/no-go 记录
- 评估任何未解决的问题 — 它们是阻断性的还是可以发布？
- 做出 go/no-go 决定
- 输出：带有理由的发布决策

**如果 producer 宣布 NO-GO：**
- 立即呈现该决定："PRODUCER: NO-GO — [理由，例如，阶段 3 发现 S1 bug]。"
- 使用 `AskUserQuestion` 提供选项：
  - 修复阻断项并重新运行受影响的阶段
  - 将发布推迟到更晚的日期
  - 以书面理由覆盖 NO-GO（用户必须提供书面理由）
- **完全跳过阶段 6** — 不要打标签、部署到预发布环境、部署到生产环境，或生成 community-manager。
- 生成一份部分报告，总结阶段 1–5 以及跳过了什么（阶段 6）及原因。
- 结论：**BLOCKED** — 发布未部署。

在用户选择"以书面理由覆盖 NO-GO"之后：
- 询问（纯文本，不是控件）："请描述覆盖 NO-GO 结论的理由。这将嵌入发布记录中。"
- 等待用户的书面理由。
- 在阶段 6 之前，将理由文本嵌入部分批准记录：追加一个 "⚠️ Override Justification: [用户文本]" 字段。
- 只有在此之后才继续阶段 6。

### 阶段 6：部署（如果 GO）

**此阶段始终需要明确的用户批准，无论
`modes.automation` 为何 — 包括 `autonomous` 模式。** 生产部署是
不可逆且高风险的；它不在可配置的
`automation_always_ask` 类别覆盖范围内，因此此技能无条件地守护它。
在打标签或部署之前，使用 `AskUserQuestion`：
- 提示："Producer 结论为 GO。执行阶段 6 — 打标签、部署到预发布环境、
  部署到生产环境？"
- 选项：`[A] 是，部署` / `[B] 仅预发布环境 — 暂缓生产` / `[C] 在此停止`

只有在明确批准之后，才委派给 **release-manager** + **devops-engineer**：
- 在版本控制中为发布打标签
- 定稿在 Polish 阶段起草的变更日志（`/write-changelog`），补充自门禁以来发生的变化
- 部署到预发布环境进行最终冒烟测试
- 部署到生产环境（仅当用户在上面批准了生产环境）
- 人工团队行动：发布后 48 小时内监控仪表板和错误率。在 48 小时节点使用 `/retrospective` 安排一次后续回顾。

与部署并行，委派给 **release-manager**：
- 使用 `/patch-notes [version]` 定稿在 Polish 阶段起草的补丁说明 — release-manager 拥有该技能及其 `git log` 步骤所需的 Bash 访问权限；`community-manager` 两者都没有

然后将这些补丁说明交给 **community-manager**：
- 准备发布公告（商店页面更新、社交媒体、社区帖子）
- 如果发布了任何 S3+ 问题，起草已知问题帖子
- 输出：所有面向玩家的发布沟通内容，准备好在部署确认时发布

### 阶段 7：发布后
- **release-manager**：生成发布报告（发布了什么、推迟了什么、指标）
- **producer**：更新里程碑跟踪，与利益相关者沟通
- **qa-lead**：监控传入的 bug 报告以发现回归
- **community-manager**：发布所有面向玩家的沟通内容，监控社区情绪
- **analytics-engineer**：确认实时仪表板健康；如果任何关键事件缺失则发出警报
- 保留阶段 6 的 48 小时监控窗口：发布后 48 小时内观察 bug、仪表板和社区情绪（release-manager 自身的观察持续到其 72 小时报告）
- 如果出现问题，安排发布后回顾

## 错误恢复协议

**首先，验证产物。** 如果返回契约指定了路径，在将该阶段视为完成之前检查该路径是否存在 — **一个不在磁盘上的指定产物就是失败的阶段，无论回复读起来多么流畅。** 代理可能消耗整个阶段并返回一段看似合理的前言却什么都没写，这既不是 BLOCKED，也不是错误，也不是"无法完成"，因此下面的触发器永远不会触发。以未满足的契约重新恢复它；上下文通常还在。

如果任何生成的代理返回 BLOCKED、错误或无法完成：**立即呈现它，不要越过它所阻断的依赖继续，并始终生成部分报告。** 完整流程：`.claude/docs/error-recovery-protocol.md`。

常见阻断项：
- 输入文件缺失（找不到故事、GDD 缺失）→ 重定向到创建它的技能
- ADR 状态为 Proposed → 不要实现；一旦决定，用 `/architecture-decision accept ADR-NNNN` 接受它
- 范围过大 → 通过 `/create-stories` 拆分为两个故事
- ADR 与故事之间的指令冲突 → 呈现冲突，不要猜测

## 文件写入协议

所有文件写入（发布检查清单、变更日志、补丁说明、部署脚本）都
委派给子代理和子技能。两者遵循**不同**的规则，而这一区别
在这里比在流水线中任何其他地方都更重要：

- **通过 `Agent` 生成的子代理**遵循上面在"为什么这不违反协作协议"下记录的**有界例外** — 路径是你点名的，产物是 `production/`、`docs/` 或 `tests/` 下的新文件，且该阶段由 `AskUserQuestion` 门控。在这些边界内，子代理**不会**在每次写入时提示；超出边界则必须询问。
- **子技能**不是子代理，该例外不适用于它们。它们遵循正常的协作协议，在写入前询问。

此编排器不直接写入文件。这里没有任何内容授权对外或不可逆的操作 — 标签、推送、构建和商店页面更改无论适用上述哪条规则都需要明确确认。

## 输出

一份总结报告，涵盖：发布版本、范围、质量门禁结果、go/no-go 决策、部署状态和监控计划。

结论：**COMPLETE** — 发布已执行并部署。
结论：**BLOCKED** — 发布已停止；阶段检查阻止了它，go/no-go 为 NO，或存在未解决的硬阻断项。

## 后续步骤

- 发布后监控仪表板 48 小时。
- 如果发布期间发生了重大问题，运行 `/retrospective`。
- 除非阶段检查被覆盖，否则 `project.stage` 读作 `Release`：`/gate-check release` 是 Polish → Release 的准备就绪门禁，在此技能之前运行。覆盖之后，阶段仍然读作原来的值。只有 `/gate-check` 会更改 `project.stage`（在 PASS 时，或用户接受了其风险的 CONCERNS 时），因此此技能从不写入它或 `production/stage.txt`。`Release` 是 `project.stage` 枚举中的终末阶段 — 没有发布后阶段值。将上线/发布后状态记录在发布报告中，而不是 `project.stage` 中。
