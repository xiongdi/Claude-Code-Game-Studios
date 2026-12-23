# project.yaml — 效果映射

> ## 只读一个章节，绝不要读整个文件
>
> 本文档非常庞大，远超任何一次查询所需。它按每个设置一个章节组织，标题为
> `## <key>`，因此读者可以只取自己需要的章节。
>
> **因此，完整打开它的代价是你所需代价的许多倍。** 要查询某个设置：
>
> ```
> Grep pattern="^## modes.review_mode" path=".claude/docs/effects-map.md" -A 40
> ```
>
> 读取你所需键对应的章节，然后停止。技能对其自身参考文件已经采用的同一规则
> ——`/gate-check` 只加载目标阶段的那一行，并说“绝不要加载其他行”——同样适用于此，
> 而这是框架中最大的文件。
>
> 引用本文档的某个章节，绝不要引用整个文件。诸如“完整 schema 见
> effects-map.md”这样的指引会诱使读者完整读取如此大小的文件，而接受这一邀请的代价是
> 无声的。请改为指明你需要的 `## <key>` 章节。

本文档定义了每个 `project.yaml` 设置在所有读取它的技能中实际起什么作用。它是受版本跟踪的权威参考。

**目的：** 当技能读取某个设置时，本文档是该值对该技能行为意味着什么的权威来源。实现者在添加新设置或改变技能对某设置的响应方式时更新此文件。

**每个设置的格式：**
- 优先级链——当多个来源同时存在时哪个来源胜出
- 各值的意图——该值用平实语言意味着什么
- 技能行为表——每个技能在每个值下具体发生什么变化

**覆盖范围：** 本文档覆盖受每个设置影响最大的技能。未列出的技能（例如 `ux-review`、`balance-check`、`test-flakiness`、`test-helpers`、`test-setup`、`soak-test`、`perf-profile`、`launch-checklist`、`release-checklist`、`skill-test`、`skill-improve`、`vertical-slice`）不受 `project.yaml` 设置的有意义影响，无需在此列出。只有当技能的行为确实会因某个设置值而分支时，才添加该技能。

**本地覆盖模式：** `project.yaml` 作为共享团队配置提交到 git。每位开发者的覆盖存放在 `project.local.yaml`（被 gitignore）。所有设置的优先级链：`project.local.yaml` → `project.yaml` → 旧版镜像 → `modes.rigor` 展开 → 硬编码默认值。展开步骤仅适用于 `rigor` 所前置的六个旋钮（`modes.workflow`、`docs.density`、`qa.level`、`modes.story_granularity`、`modes.review_mode`、`team.size`），正因如此它们**没有**硬编码默认值——参见 `modes.rigor` 章节。
**密钥不属于这两个文件中的任何一个——请使用环境变量。** 完整设计（包括哪些设置可以在本地覆盖的白名单）见下文“本地覆盖模式”章节。

---

## 本地覆盖模式 — `project.local.yaml`

`project.local.yaml` 文件让每位开发者可以覆盖特定设置供自己使用，而不影响团队。该文件被 gitignore，永不提交。

### 工作原理

优先级链（每个设置）：`project.local.yaml` → `project.yaml` → 硬编码默认值

如果某个设置存在于 `project.local.yaml` 中，该值胜出。如果不存在，则使用 `project.yaml` 中的值。如果那里也没有，则由硬编码默认值接管。

---

### 深度合并语义

当两个文件都设置了某个嵌套值时，只有显式设置的键会被覆盖。同一块中的兄弟键会被保留。

示例：

`project.yaml`：
```yaml
testing:
  strict:
    logic: true
    integration: true
    visual: false
```

`project.local.yaml`（稀疏覆盖）：
```yaml
testing:
  strict:
    logic: false
```

技能看到的有效配置：`logic: false, integration: true, visual: false`。
只有显式设置的 `logic` 键被覆盖；兄弟键来自 `project.yaml`。

---

### 白名单——哪些设置可以在本地覆盖

只有个人体验类设置可以在本地覆盖。项目范围的事实（引擎、阶段、命名约定、磁盘上必须存在什么）锁定在 `project.yaml`，因为开发者之间的分歧会破坏团队协作。

判断某个设置属于哪一侧的规则：

> **如果某个设置影响磁盘上存在哪些产物或它们长什么样，它就必须锁定在 `project.yaml`。如果某个设置只改变你的个人体验（为你生成哪些 agent、你是否收到提示、你的本地 CI 绕过），它可以在本地覆盖。**

**可在本地覆盖**（仅个人体验——对磁盘上的产物无影响）：

| 设置 | 为什么本地覆盖合理 |
|---------|-------------------------------|
| `modes.review_mode` | 你个人想要多少 AI 审查 |
| `modes.automation` | AI 多久提示你一次 |
| `modes.automation_always_ask` | 你个人的安全类别 |
| `team.size` | 为你的审查生成哪些 agent（审查深度不同，产物不变） |
| `testing.strict.*`（每种类型） | 失败是否阻塞你的本地工作（CI 仍执行 project.yaml 默认值） |
| `performance.enforce` | 预算违规是否阻塞你的本地工作（CI 执行项目默认值） |
| `features.session_state` | 你的会话跟踪偏好 |
| `features.token_budget_warn_at` | 你个人的成本阈值 |
| `features.read_guard` | 你对大型设计文档的整文件读取是否被拒绝 |
| `features.read_guard_kb` | 超过多大时被拒绝 |
| `updates.check` | 你是否看到新版本行；为你关闭它不会影响队友 |

**锁定在 `project.yaml`**（项目范围——若本地设置会造成产物分歧）：

| 设置 | 为什么必须项目范围 |
|---------|----------------------------|
| `schema_version`、`framework.*` | 文件元数据，不是偏好——**豁免于下方报告**，因为携带 `schema_version: 1` 的 `project.local.yaml` 按原样是正确的 |
| `project.name`、`version`、`genre`、`kind`、`stage` | 项目身份 |
| `engine.*`、`specialists.*` | 整个团队必须使用同一引擎 |
| `naming.*` | 代码约定必须在团队内保持一致 |
| `platform.*` | 游戏事实（在哪些平台发布） |
| `performance.target_framerate`、`frame_budget_ms`、`draw_call_limit`、`memory_ceiling_mb` | 游戏预算，共享目标 |
| `accessibility.target` | 游戏承诺，项目范围 |
| `cadence.*` | 冲刺/里程碑长度影响团队协作 |
| `modes.rigor` | 前置下面四个——因同样原因锁定 |
| `modes.workflow` 和 `workflow_overrides` | 影响编写的文档中哪些章节是必需的 |
| `modes.story_granularity` | 影响仓库中故事的大小——团队必须一致 |
| `docs.density` | 影响编写的文档有多深——团队必须产出一致的文档 |
| `qa.level` | 影响故事在磁盘上必须包含哪些测试证据 |
| `qa.coverage_minimum` | 项目质量门槛 |
| `strict_gate_checks` | 影响 `project.stage` 是否推进——项目范围的写入 |
| `commands.*` | 构建/测试命令是项目事实 |
| `testing.framework` | 整个项目使用一个框架 |

> **手动写入 `project.local.yaml` 的锁定键会被报告，而不是被吞掉。**
> `/project-settings --local` 拒绝写入锁定键，但该文件本意是手动编辑的，而那条路径没有防护：
> 其中的 `modes.rigor: full` 是一个带有合法值的真实键，因此枚举校验会放行它，然后解析过程
> 从不针对该路径查询本地文件——设置消失，用户看到的是他们试图覆盖的默认值，而任何地方都没有报错。
> 每个检查都校验了**值**；没有任何东西校验**位置**。`yaml-helper.sh` 中的
> `validate_local_scope` 现在会在 `resolve_config` 的 `notes:` 行上指出此类键。
> 它**警告而从不调和**：它不编辑文件，不开始遵循该键，也不改变解析——锁定设置决定磁盘上存在哪些产物，
> 因此悄悄应用它恰好会产生此表所防止的分歧。干净的文件保持沉默——只有当某个键确实放错位置时你才会被告知。

---

### `/project-settings --local` 标志行为

```
/project-settings workflow=minimal               → writes to project.yaml (team-wide)
/project-settings --local automation=autonomous  → writes to project.local.yaml (just you)
```

**行为规则：**

- 默认（无标志）：写入 `project.yaml`
- `--local` 标志：写入 `project.local.yaml`（若不存在则创建）
- 对锁定设置使用 `--local` → 错误：
  > *“`<setting>` 不能在本地覆盖——它是项目范围的设置。
  > 使用 `/project-settings <setting>=<value>`（不带 `--local`）为整个团队更改它。”*
- 当同一设置当前在本地被覆盖时写入 `project.yaml` → 警告：
  > *“此设置当前在 `project.local.yaml` 中被本地覆盖。
  > 写入 `project.yaml` 不会影响你的有效值。”*

---

### 读取时的 schema 校验

当技能或钩子读取任一文件时：

| 问题 | 行为 |
|-------|----------|
| 未知键（拼写错误或过时设置） | 会话启动警告：*“`project.local.yaml` 有未知键 `modes.automaton`——拼写错误？已忽略。”* 不阻塞（与未来设置向前兼容）。 |
| 不在枚举中的无效值（例如 `automation: chaotic`） | 硬错误：技能退出并解释有效值。 |
| 类型不匹配（例如整数字段被设为字符串） | 硬错误：技能退出并说明期望的类型。 |

---

### 创建与错误处理

| 场景 | 行为 |
|----------|----------|
| 全新项目上的 `/start` | 只创建 `project.yaml`。不创建 `project.local.yaml`。 |
| 当 local.yaml 不存在时执行 `/project-settings --local <x>=<y>` | 创建仅包含该设置的 `project.local.yaml`。 |
| `project.local.yaml` 存在但 `project.yaml` 不存在 | 硬错误：*“`project.yaml` 缺失——运行 `/start` 创建一个。本地覆盖需要一个基础。”* |
| 两个文件都存在 | 先读取 `project.yaml`，在其上深度合并 `project.local.yaml`。正常操作。 |
| 两个文件设置同一个键 | `project.local.yaml` 胜出。不提示。 |

---

### 两位开发者冲突场景——以及为什么白名单能防止它们

**文件级冲突（`project.yaml`）：**
标准 git 合并冲突。每位开发者的 `project.local.yaml` 被 gitignore，永不与另一位开发者的冲突。正常的 git 工作流处理团队范围的更改。

**逻辑不一致（由白名单防止）：**

白名单所防止的示例：

> Sarah 在本地设置 `modes.workflow: minimal` 以跳过 GDD 要求。她不写 GDD，
> 因为她的本地模式不要求它们。Mike 使用团队的 `project.yaml` 值 `standard` 运行
> `/gate-check`；gate-check 看到缺失的 GDD 并失败。

这不会发生，因为 `modes.workflow` 锁定在 `project.yaml`。`qa.level`、`docs.density`、
`strict_gate_checks`、`naming.*` 以及所有其他影响磁盘上存在哪些产物的设置同样如此。

个人体验设置（`automation`、`review_mode`、`team.size`、`testing.strict.*`、
`performance.enforce`）可以自由分歧而不影响任何人。

---

### 更严格的审查者审查更宽松的审查者的工作

一个常见的担忧：“如果我的队友的审查设置比我更严格呢？他们的 `/gate-check` 或
`/design-review` 会在我的工作中标记问题吗？”

答案取决于你谈论的是哪种差异：

**审查深度不同，项目要求相同（健康）：**

- 队友 A：本地 `review_mode: full`、`automation: collaborative`、`testing.strict.logic: true`
- 队友 B：本地 `review_mode: solo`、`automation: autonomous`、`testing.strict.logic: false`
- 两者都受相同的 project.yaml 锁定设置约束（例如 `workflow: standard`、`qa.level: standard`）

B 编写了一份满足 `workflow: standard` 的 GDD（所有 5 个必需章节都存在）。
B 的 `/design-review` 以 `review_mode: solo` 运行——快速咨询性检查，不生成专家。
B 继续前进。

之后 A 以 `review_mode: full` 审查同一份 GDD——生成 5–15 位专家，发现 B 的较轻审查
遗漏的打磨机会和边缘情况。A 将发现作为 PR 评论或后续问题提交。B 处理重要的那些。

**这是正常的团队协作。** 不同的审查者发现不同的问题正是拥有多位审查者的价值。
磁盘上的产物相同；只有审查深度不同。此场景不会造成任何项目状态分歧。

**要求不同（由白名单防止）：**

如果 `qa.level` 可以在本地覆盖：

- B 在本地设置 `qa.level: minimal`。B 的故事不包含测试证据。
- B 的 `/story-done` 在没有证据的情况下接受该故事。故事在磁盘上标记为 Complete。
- A 拉取。A 的 `qa.level: standard` 要求证据。A 的 `/story-done` 本会拒绝它。
- A 的下一次 `/gate-check` 失败，因为 B 的多个“Complete”故事缺少证据。

这就是产物分歧问题。为防止它，`qa.level` 锁定在 `project.yaml`。团队共同商定要求什么；
个人只覆盖自己的个人体验，绝不覆盖团队的标准。

**要记住的模式：**

| 差异类型 | 结果 |
|----------------|---------|
| 审查深度不同（review_mode、team.size） | 更严格的审查者暴露更多发现——健康。产物不变。 |
| 失败时的本地严格度不同（testing.strict.*、performance.enforce） | 更严格的开发者的本地 /story-done 更早阻塞——他们在本地修复。CI 使用 project.yaml 默认值，因此团队范围的质量门槛保持不变。 |
| 产物要求不同（workflow、qa.level、docs.density 等） | **不可能发生——这些是锁定的。** 团队在 project.yaml 中一次性商定。 |

---

### CI 行为

CI 环境没有 `project.local.yaml`——该文件被 gitignore，在全新克隆中从不出现。因此 CI 始终针对 `project.yaml` 默认值运行：严格的项目标准，没有开发者特定的覆盖。

这是有意为之且重要的：

| 设置 | 本地默认值（用于快速迭代） | CI 默认值（`project.yaml`） |
|---------|----------------------------------|------------------------------|
| `modes.review_mode`（可在本地覆盖） | 单开发者用 `solo` | `lean`（团队通常的选择——阶段门始终运行） |
| `testing.strict.logic`（可在本地覆盖） | 快速 WIP 提交用 `false` | `true`（失败的测试阻塞 CI） |
| `modes.automation`（可在本地覆盖） | 单人流程用 `autonomous` | `collaborative`（团队的协作协议，但 CI 反正不会提问——这在 CI 上基本是空操作） |

开发者可以在本地以宽松的门迭代，但 CI 使用严格的项目默认值捕获问题。无论任何单个开发者的本地配置如何，团队的质量门槛都在 CI 层面得到执行。

---

### 密钥——绝不在任一文件中

`project.yaml` 和 `project.local.yaml` 用于**偏好和配置**，绝不用于**密钥**。API 密钥、令牌和凭据属于：

- **环境变量**（生产/CI 首选）
- **`.env` 文件**（被 gitignore，本地开发）
- **操作系统钥匙串**（当与支持它的服务集成时）

当技能需要 API 密钥时（例如 `/asset-spec` 调用 Midjourney），它从环境读取，而不是从 `project.yaml`。`project.yaml` 只存储使用**哪个**生成器（`art.generator: midjourney`），而不是它的 API 密钥。

CI 环境通常没有 `project.local.yaml`（被 gitignore，不在克隆中）——因此 CI 始终针对 `project.yaml` 默认值运行。这是正确行为：CI 使用严格的项目默认值，本地工作使用更宽松的开发者覆盖。

---

## modes.review_mode

**控制：** 技能执行期间生成多少专家和总监 agent
**值：** `full` | `lean` | `solo`
**默认：** *无*——由 `modes.rigor` 提供（`minimal`（默认）产生 `solo`；`standard` 产生 `lean`；`full` 产生 `full`）
**设置者：** `/project-settings`，或 `migrate-v1-config.sh`（由 `/adopt` 运行）在它继承 v1.0 的 `production/review-mode.txt` 时。`/start` 和 `/adopt` 从不自己写入它——未设置时，它跟随 `modes.rigor`
**读取者：** 见下方技能表

**优先级链（所有技能）：** 内联参数标志 → `project.yaml` 中的 `modes.review_mode` → `production/review-mode.txt`（旧版回退） → `modes.rigor` 展开（无终端默认值；`minimal`→`solo`，`standard`→`lean`，`full`→`full`）

> **design-review 遵循标准链。** `modes.review_mode` 控制 design-review 的深度，
> 其内联标志为 `--review`，与其他所有感知 review-mode 的技能一致，且未设置任何值时
> 它像它们一样跟随 `modes.rigor`：`minimal`（默认）时为 `solo`，`standard` 时为 `lean`。

> **hotfix / day-one-patch 例外：** 这些技能是紧急或发布关键流水线。它们从不受
> `review_mode` 门控——所有 agent 始终运行。

> **九个 `team-*` 编排器中的 `review_mode`。** `review_mode` 设置总监门深度：
> `full` 生成流水线指定的每个总监门，`lean` 跳过总监门，除非它们是 PHASE-GATE 类型，
> `solo` 完全跳过门生成。没有团队流水线生成 PHASE-GATE（`/gate-check` 是它们唯一的生成者），
> 因此在编排器中 `lean` 和 `solo` 行为相同，而 `full` 增加两件事：
> `/team-release` 的技术总监发布签核，以及在 `team.size: small` 时，
> `/team-narrative` 的 `localization-lead` 和 `world-builder`。
>
> 在编排器之外，下方*核心技能*表中的技能按该表所述读取 `review_mode`。

---

### 值意图

| 值 | 意图 |
|-------|--------|
| `full` | 所有总监和专家门激活。最适合团队、学习，或任何希望对每个决策获得详尽 AI 反馈的人。 |
| `lean` | 仅阶段门——跳过每技能的总监签核。`rigor: standard` 的值。在质量与 token 成本之间平衡。 |
| `solo` | 无门，无总监生成（流水线自身的审查，例如 `/team-narrative` 的 ND-CONSISTENCY，仍会运行）。最快。用于自信的单人迭代。默认值，来自 `rigor: minimal`。 |

---

### 核心技能（当前感知 review-mode）

| 技能 | full | lean | solo |
|-------|------|------|------|
| **design-review** | 在 Phase 3b 生成 5–15 位专家 agent | 无专家 agent——仅单会话分析 | 仅 Phase 1–4，无委派，无下一步提示 |
| **gate-check** | 总监小组并行运行——**宽度由 `modes.workflow` 设置**，而非此轴 | 总监小组并行运行——同样的宽度规则；阶段门始终运行 | 仅产物存在性检查，不生成总监 |
| **design-system** | 所有章节专家 + CD-GDD-ALIGN 签核门 | 仅 D 和 H 章节的专家（+ 当其旋钮交互时的 G，+ 当视觉反馈是核心时的 Visual/Audio）；跳过 CD-GDD-ALIGN | 无章节专家；跳过 CD-GDD-ALIGN |
| **art-bible** | 第 1–4 和 9 章节用 `art-director`，第 5–8 章节在其视角下，AD-ART-BIBLE 在技能内运行 | 同样的章节划分，跳过 AD-ART-BIBLE | 同样的章节划分，跳过 AD-ART-BIBLE |
| **architecture-decision** | 引擎专家 + TD-ADR 门 | 引擎专家；跳过 TD-ADR | 引擎专家；跳过 TD-ADR |
| **create-architecture** | TD-ARCHITECTURE + LP-FEASIBILITY agent，并行 | 两者都跳过 | 两者都跳过 |
| **brainstorm** | CD-PILLARS、AD-CONCEPT-VISUAL、TD-FEASIBILITY、PR-SCOPE | 全部跳过 | 全部跳过 |
| **map-systems** | TD-SYSTEM-BOUNDARY、PR-SCOPE、CD-SYSTEMS | 全部跳过 | 全部跳过 |
| **story-done** | QL-TEST-COVERAGE + LP-CODE-REVIEW | 两者都跳过 | 两者都跳过 |
| **sprint-plan** | PR-SPRINT 可行性检查 | 跳过 | 跳过 |
| **create-epics** | PR-EPIC 范围检查 | 跳过 | 跳过 |
| **create-stories** | QL-STORY-READY + 测试用例规格 | 跳过 | 跳过 |
| **prototype** | CD-PLAYTEST 审查——APPROVE 保留建议；CONCERNS 和 REJECT 交给用户，由用户决定 | 跳过——建议未经审查即成立 | 跳过——建议未经审查即成立 |
| **milestone-review** | PR-MILESTONE 可行性检查 | 跳过——无生产者裁决 | 跳过——无生产者裁决 |
| **playtest-report** | CD-PLAYTEST 创意评估 | 跳过 | 跳过 |
| **story-readiness** | QL-STORY-READY 验收标准检查 | 跳过 | 跳过 |
| **create-control-manifest** | TD-MANIFEST（技术总监）审查 | 跳过 | 跳过 |
| **propagate-design-change** | TD-CHANGE-IMPACT（技术总监）审查 | 跳过 | 跳过 |

---

### 不读取 `modes.review_mode` 的技能

这些技能在 `full`、`lean` 和 `solo` 下运行方式相同。它们都不接受 `--review` 标志。

| 技能 | 每个级别都运行什么 |
|-------|--------------------------|
| **review-all-gdds** | Phase 2 一致性检查和 Phase 3 设计理论检查，并行 |
| **architecture-review** | 主引擎专家的检查在引擎审计之后于技能内运行，从其视角（未配置引擎时记录为 NOT ASSESSED） |
| **dev-story** | 核心程序员路由，加上引擎专家对每个代码故事的检查 |
| **code-review** | 配置引擎时，一个全新上下文的引擎助手（主专家，带代码、着色器和 UI 视角）；可测试性检查在技能内运行 |
| **security-audit** | 生成 `security-engineer` 运行审计 |

---

### 团队编排技能（流水线行为——不同的关系）

团队技能是执行流水线，不是审查门。在其中 `review_mode` 只设置总监门深度；`team.size` 挑选 agent（见 `## team.size`），而流水线自身的审查步骤在每个模式下都运行。

| 技能 | full | lean | solo |
|-------|------|------|------|
| **所有九个 `team-*`** | 流水线指定的每个总监门 | 仅 PHASE-GATE 类型的门 | 无总监门 |
| **team-release** | + 在 go/no-go 决定之前的技术总监发布签核 | 不运行签核——记录为 `not run (review_mode: lean)` | 不运行签核——记录为 `not run (review_mode: solo)` |
| **team-narrative** | ND-CONSISTENCY；在 `team.size: small` 时，+ `localization-lead` 和 `world-builder` | ND-CONSISTENCY；在 `small` 时，仅 `narrative-director` + `writer` | 当 `narrative-director` 活跃时 ND-CONSISTENCY 仍运行 |

---

### 特殊情况与说明

- **gate-check** 是唯一 `full` 和 `lean` 行为相同的技能——阶段门始终运行。只有 `solo` 跳过它们。这是有意为之：阶段门是最低质量门槛，不是可选附加项。**运行多少总监是另一个轴**——`modes.workflow` 设置小组宽度（`minimal` → 仅 PR，`standard` → TD + PR，`full` → 全部四个），因为总监是 Opus 级别，小项目不应支付与大项目相同的四总监小组。缩小宽度从不软化裁决：运行者中最严格的裁决仍然胜出，且 `/gate-check` 会指出它跳过的视角。
- **art-bible** 在每个模式下都为第 1–4 和 9 章节生成 `art-director`；它在 `.claude/skills/art-bible/references/` 中按专家的视角自己起草第 5–8 章节，并自己运行 AD-ART-BIBLE 检查清单，仅在 `full` 时。
  **design-system** 不同：`lean` 只保留其高风险章节的专家（D 和 H，加上当它们重要时的 G 和 Visual/Audio），`solo` 在没有专家的情况下起草每个章节，且每个被跳过的生成都会按名称宣布。
  因此，决定 `art-bible` **成本**的不是 `review_mode`，而是 `modes.workflow`，通过总共编写多少章节——`standard` 要求第 1–4 章节，而非全部 9 个，且 Phase 1 推荐该层级的集合。第 2–4 章节共享一次调用，5–6 是一次草稿；逐章节批准和写入文件不变。
- **dev-story** 核心程序员路由（gameplay-programmer、ui-programmer 等）无论模式如何始终运行——只有针对 HIGH 风险故事的可选引擎专家升级受门控。
- **hotfix** 和 **day-one-patch** 豁免——所有 agent 始终运行。
- 当门被跳过时，技能在继续之前发出：`"[GATE-ID] skipped — [mode] mode."`。这在所有技能中一致。

---

## modes.rigor

**控制：** 项目整体承载多少流程——`/start` 询问的单个问题，它设置下面六个旋钮
**值：** `minimal` | `standard` | `full`
**默认：** `minimal`——见 `.claude/hooks/yaml-helper.sh` 中 `_yaml_helper_defaults` 上方的理由块。简版：更重的层级到达可运行代码的成本更高，却没有产生更好的结果。
**设置者：** `/start`（Phase 4：从用户描述推断，显示，在同意时保存）、`/project-settings`
**读取者：** 没有直接读取者——它通过它所提供的六个旋钮被*间接*读取

**优先级链：** `project.yaml` 中的 `modes.rigor` → 硬编码默认值 `minimal`
（**锁定**——不能从 `project.local.yaml` 覆盖，就像它所前置的四个*磁盘上*旋钮——`modes.workflow`、`docs.density`、`qa.level`、`modes.story_granularity`——因为那五个改变磁盘上存在哪些产物。它同样前置的两个个人体验旋钮 `modes.review_mode` 和 `team.size` 仍可在本地覆盖。）

---

### 展开表

| `modes.rigor` | `modes.workflow` | `docs.density` | `qa.level` | `modes.story_granularity` | `modes.review_mode` | `team.size` |
|---|---|---|---|---|---|---|
| `minimal` *（默认）* | `minimal` | `terse` | `minimal` | `coarse` | `solo` | `individual` |
| `standard` | `standard` | `balanced` | `standard` | `balanced` | `lean` | `individual` |
| `full` | `full` | `thorough` | `full` | `fine` | `full` | `studio` |

### 它前置，而非替换

展开位于**每个显式来源之下、终端默认值之上**：

```
project.local.yaml → project.yaml → legacy file → rigor expansion → default
```

该顺序是向后兼容保证，也是迁移免费的原因。三个值得明确说明的后果：

- **现有的 `project.yaml` 行为完全相同。** 如果它已设置 `docs.density: terse`，第 2 步在查询展开之前就给出答案——因此无论 `rigor` 是否存在，该值及其报告的来源（`project.yaml`）都不变。无需迁移，无需提升 `schema_version`。
- **覆盖双向生效。** 与 `workflow_overrides` 的**布尔标志**不同——它们是累加的且仅更严格——显式旋钮可以比 rigor 级别所暗示的*更宽松*。
  （`workflow_overrides.system_overrides` 也是双向的——它替换一个层级；只有标志是仅更严格的。）
  继承仅更严格的规则会使“全面但紧凑”无法表达，而这是文档一直引用的唯一非对角情形。
- **`modes.workflow` 保留 `workflow_overrides.system_overrides`。** 按系统的层级仍胜过由 rigor 派生的项目层级。`workflow` 被前置而非折叠掉，正是因为它驱动约 5 种不同行为，并拥有唯一的按系统覆盖机制。

因此这六个被前置的旋钮在 `_yaml_helper_defaults` 中**没有条目**。那里的终端默认值会在展开之前给出答案，使 `rigor` 对任何没有同时设置子旋钮的人成为空操作。

### 来源

派生值报告其来源为 `rigor:<level>`，因此词汇表是
`{project.local.yaml, project.yaml, <legacy path>, rigor:<level>, default, unset}`。
`/project-settings` 将其渲染为 `(derived from rigor: standard)`，并强制将五个追加到其 view-all 列表——它们都不是任一 YAML 文件的叶子，因此仅枚举文件叶子会恰好隐藏用户刚刚选择的设置。

---

## modes.workflow

**控制：** 代码开始之前需要多少设计文档——文档的 token/时间成本与到达可运行代码的速度之间的权衡
**值：** `full` | `standard` | `minimal`
**默认：** *无*——由 `modes.rigor` 提供（`minimal`（默认）产生 `minimal`；`standard` 产生 `standard`；`full` 产生 `full`）
**设置者：** `/start`（通过 `modes.rigor`）、`/project-settings`
**读取者：** 见下方技能表

**优先级链：** `project.yaml` 中的 `modes.workflow` → `modes.rigor` 展开 → *（无硬编码默认值）*

> **为什么中间级别是 `standard`，而不是 `indie`。** 开发者类型标签会把“开发者类型”与“流程级别”混为一谈。`standard` 描述的是*流程量*，而非用户，并与 `minimal` 和 `full` 干净配对。

> **宽松，而非限制：** `workflow` 控制什么是必需的——而不是什么是允许的。任何技能都可以在任何 workflow 级别运行。该设置改变 gate-check 执行什么以及完整性检查校验什么，而不是用户可以调用什么。

> **`minimal` 底线：** 即使在 minimal 模式下，代码开始之前也需要引擎选择和一份填好的 **`design/game-brief.md`**——简报的构建顺序字段就是计划，因此没有单独的 `sprint-plan` 步骤。两者都只需几分钟，并防止下游的真实问题。其他一切都可以跳过。

> **通过 `workflow_overrides` 的逃生舱：** 想要*几乎*标准集合外加一个额外要求（例如始终强制 Edge Cases）的用户使用 `workflow_overrides`，而不是升级到 `full`。见下一章节。

---

### 值意图

| 值 | Token/时间成本 | 代码前必需 | 最适合 |
|-------|----------------|---------------------|----------|
| `full` | 高 | 每个系统全部 8 个 GDD 章节、完整架构、所有 ADR、art bible、每屏 UX 规格 | 设计正确性比速度更重要的项目——团队、商业作品、学习完整流水线 |
| `standard` | 平衡 | 每个系统 5 个 GDD 章节、一份架构文档、关键 ADR、游戏概念、系统索引 | 已超出简报范围的项目——多个交互系统，或需要别人实现的设计 |
| `minimal` | 低 | 一页 `design/game-brief.md` + 引擎选择（简报中的构建顺序 = 计划；无单独冲刺计划） | **默认。** 快速到达代码——小范围、jam 项目，或设计已在你脑中。项目增长时提高它 |

**standard 必需的 GDD 章节：** Overview、Detailed Rules、Edge Cases、Dependencies、Acceptance Criteria。
**standard 条件性：** Formulas——当系统**定义数值规则**时必需：速率、曲线、阈值、成本、伤害、掉落权重，或任何平衡调整会调校的值。仅当系统不定义此类值时可选。

> **测试是系统定义了什么，而不是它叫什么。** `systems-index.md` 中的 `Category`
> 列是一个*提示*——`Gameplay`、`Economy` 和 `Progression` 系统几乎总是符合——但它不是测试，
> 一个定义了数值规则的 `Core`、`UI` 或 `Persistence` 系统也符合。
>
> 不要将其重述为“当系统类别是 combat、economy、progression 或 AI 时必需”。那四个 token
> 不是 `/map-systems` 写入的词汇：`templates/systems-index.md` 将类别定义为 `Core ·
> Gameplay · Progression · Economy · Persistence · UI · Audio · Narrative ·
> Meta`，并将**combat 和 AI 列为 `Gameplay` 下的示例系统**。因此，完全按模板指示分类的
> combat 系统不匹配这四个中的任何一个，Formulas 被悄悄丢弃，而该系统最可能需要它。
> `coding-standards.md` 和 `rules/design-docs.md` 已经陈述了“有数学”测试；技能被调和到它们，
> 而不是反过来。

> **Edge Cases 在 `standard` 时必需。** 跳过它会在实现期间持续产生“等等，如果 X 是 null 会怎样？”
> 的债务。这 5 个必需章节是产生可实现代码的最低要求。

> **Art bible 在 `standard` 时是条件性的。** 仅当项目中存在视觉资产故事时才必需。以代码为重点的项目在 `standard` 级别可以完全跳过它。

---

### 编写技能

| 技能 | full | standard | minimal |
|-------|------|----------|---------|
| **design-system** | 全部 8 个章节必需 | 5 个必需章节 + 条件性 Formulas；跳过 Player Fantasy、Tuning Knobs | 不要求——游戏简报替代 GDD。仍可自愿运行。 |
| **art-bible** | 全部 9 个章节必需 | 仅当存在视觉资产故事时必需；必需时至少第 1–4 章节 | 不要求。仍可自愿运行。 |
| **create-architecture** | 完整架构——所有层、模块所有权、数据流、API 边界、完整 ADR 审计 | 简化——仅系统层图 + 关键 ADR 列表 | 不要求。仍可自愿运行。 |
| **ux-design** | 每屏 UX 规格必需 | 仅核心屏幕（主菜单、HUD、主游戏循环） | 不要求。仍可自愿运行。 |
| **map-systems** | 在 design-system 之前必需 | 在 design-system 之前必需 | 不要求 |
| **architecture-decision** | 必需 ADR 列表上的所有 ADR 必须完成 | 仅关键 ADR——Foundation 层系统 | 不要求 |

---

### 审查与校验技能

| 技能 | full | standard | minimal |
|-------|------|----------|---------|
| **design-review** | 校验全部 8 个章节——任何缺失章节阻塞批准 | 校验 5 个必需章节；缺失的可选章节警告但不阻塞 | 不适用——没有 GDD 可审查 |
| **review-all-gdds** | 校验所有 GDD 的全部 8 个章节 | 校验所有 GDD 的 5 个必需章节；可选章节仅作为建议呈现 | 不适用 |
| **architecture-review** | 完整可追溯性矩阵——所有 GDD、所有 ADR | 缩小范围——仅架构文档 + 关键 ADR | 不适用 |
| **consistency-check** | 针对所有 GDD 章节的完整实体注册表交叉检查 | 仅针对必需章节的实体注册表检查 | 无意义——没有 GDD 可检查 |
| **content-audit** | 针对所有 GDD 规格的完整内容计数审计 | 有限审计——仅统计必需章节中的规格 | 无法运行——不存在系统索引 |

---

### 阶段门执行（gate-check）

`gate-check` 是 workflow 影响最明显的地方——产物检查清单因阶段和模式而异。

| 门 | full | standard | minimal |
|------|------|----------|---------|
| Concept → Systems Design | game-concept.md、支柱、Visual Identity Anchor | 仅 game-concept.md | 仅 `design/game-brief.md`（内容检查，非章节检查） |
| Systems Design → Technical Setup | systems-index、所有 MVP GDD 已审查（8 章节）、跨 GDD 审查 | systems-index、5 章节 GDD 已审查、跨 GDD 审查可选 | 不适用——简报与代码之间无门；门以该说明 PASS |
| Technical Setup → Pre-Production | 引擎、art bible 第 1–4+ 章节、3+ ADR、架构、UX 规格已开始 | 引擎、仅当有视觉资产时 art bible、关键 ADR、架构 | 引擎已配置（必需底线） |
| Pre-Production → Production | 冲刺计划、完整 art bible、epics、UX 规格、control manifest；推荐 Vertical Slice 及其 playtest（缺失 → CONCERNS） | epics、冲刺计划；推荐完整 art bible、UX 规格、control manifest；推荐 Vertical Slice | 简报的 Build order + `production/epics/` 下的故事；Vertical Slice 项被去掉——核心循环有趣且端到端运行，在当前构建上检查 |
| Production → Polish | 核心机制、测试、smoke 检查、QA 签核、3+ playtest | 核心机制、smoke 检查、端到端可玩、1+ playtest、无未解决的 S1 bug | smoke 检查、端到端可玩、无未解决的 S1 bug |
| Polish → Release | 所有功能、内容完整、本地化（每语言 `/localize qa`）、QA、smoke、无未解决的 S1–S3 bug、最新的 `/security-audit` 无未解决的 CRITICAL/HIGH | 所有功能、smoke、无未解决的 S1 bug、安全审计 | smoke、无未解决的 S1 bug |

<!-- gate-check reconciliation: at `full` and `standard` the Vertical Slice
     keeps its long-standing "recommended, not blocking → CONCERNS if absent;
     FAIL if built-and-broken" status — the tier table never upgrades it to a
     hard blocker. At `minimal` its items drop, and two checks on the current
     build replace them. The genuinely-required floor item at this gate is the
     sprint plan at `standard`/`full`; at `minimal` there is no separate
     sprint-plan step — the brief's Build order plus stories is the floor at
     `minimal`. -->

**总监小组宽度**（`/gate-check` Section 4b）是 workflow 在此的第二个效果。总监是 Opus 级别，因此小组按项目规模设定，而非固定为四个：

| `workflow` | 小组 | 总监 |
|---|---|---|
| `full` | 4 | `creative-director`、`technical-director`、`producer`、`art-director` |
| `standard` | 2 | `technical-director`、`producer` |
| `minimal` | 1 | `producer` |

`review_mode` 仍是决定小组是否运行的轴（`solo` 完全跳过它）；workflow 只决定它有多宽。缩小宽度从不软化裁决——运行者中最严格的裁决仍然胜出，且 `/gate-check` 会指出未运行的视角。

---

### 规划与实现技能

| 技能 | full | standard | minimal |
|-------|------|----------|---------|
| **create-epics** | 要求所有 GDD 已批准（8 章节） | 要求 5 章节 GDD 已批准 | **跳过**（Option A）——无单独 epic 文档。`/create-stories` 直接读取 `design/game-brief.md` 并自行合成隐式 epic 容器。 |
| **create-stories** | 要求必需列表上的所有 ADR 存在 | 要求关键 ADR 存在 | 无 ADR 要求 |
| **dev-story** | 要求 TR 注册表 + 管辖 ADR——缺失时阻塞，且对 `Proposed`、`Deprecated` 或 `Superseded` 的 ADR 阻塞；缺失 control manifest 警告 | TR 注册表可选；仅对缺失、`Proposed`、`Deprecated` 或 `Superseded` 的被引用 ADR 阻塞 | 无 TR 注册表或 ADR 要求——针对 `design/game-brief.md` 实现；缺失、`Proposed`、`Deprecated` 或 `Superseded` 的被引用 ADR 仍阻塞 |
| **story-readiness** | 完整 TR 注册表 + ADR + control manifest 校验；任何缺失、`Proposed`、`Deprecated` 或 `Superseded` 的被引用 ADR 阻塞 | TR 注册表可选；关键 ADR 检查，且任何缺失、`Proposed`、`Deprecated` 或 `Superseded` 的被引用 ADR 阻塞 | 验收标准检查（简报代替 GDD）；任何缺失、`Proposed`、`Deprecated` 或 `Superseded` 的被引用 ADR 仍阻塞 |
| **story-done** | 完整 GDD 可追溯性 + ADR 一致性检查 | 5 章节 GDD 可追溯性检查 | 仅验收标准检查 |
| **qa-plan** | 从全部 8 个 GDD 章节派生的完整测试计划 | 从 5 个必需章节派生的测试计划 | 仅从验收标准派生的测试计划 |
| **regression-suite** | 从包括 Edge Cases 在内的所有章节映射关键路径 | 从必需章节（包括 Edge Cases）映射关键路径 | 仅 smoke 测试覆盖 |
| **release-checklist** | `production/qa/bugs/` 中未解决的 S1、S2 或 S3 bug 使其 Quality Gates 项失败 | 未解决的 S1 失败；未解决的 S2/S3 列为风险 | 未解决的 S1 失败；未解决的 S2/S3 列为风险 |
| **launch-checklist** | 零未解决的 S1–S3 bug，无例外 | 零未解决的 S1；S2 或记录在案的例外 | 零未解决的 S1；S2 或记录在案的例外 |
| **team-release** | qa-lead 验证无未解决的 S1–S3 bug | qa-lead 验证无未解决的 S1 bug | qa-lead 验证无未解决的 S1 bug |

---

### 支持技能

| 技能 | full | standard | minimal |
|-------|------|----------|---------|
| **project-stage-detect** | 检查所有文档类型；缺失 art bible 或 UX 规格标记为缺口 | 调整期望——仅当存在视觉资产故事时标记 art bible；不标记非核心 UX 规格 | `design/game-brief.md` + 引擎存在 = 正常状态；不因缺失 GDD 标记缺口 |
| **adopt** | 跨所有文档类型的完整格式合规审计 | 审计范围缩减到仅必需文档 | 仅 `design/game-brief.md` 格式检查 |
| **reverse-document** | 从代码生成完整 8 章节 GDD | 从代码生成 5 章节 GDD | 从代码生成 `design/game-brief.md` |
| **propagate-design-change** | 跨所有 ADR 的完整级联影响分析 | 仅检查关键 ADR 的引用 | 不适用 |
| **help** | 完整产物检测——将所有缺失文档作为下一步呈现 | 将“缺失什么”调整为仅必需文档——可选文档不作为缺口呈现 | `design/game-brief.md` + 引擎存在 = 下一步是代码 |

---

### 项目中途更改 workflow

当通过 `/project-settings` 更改 `workflow` 时，技能发出信息性说明：

> “Workflow 已从 [old] 更改为 [new]。运行 `/content-audit` 查看现在什么是必需的或多余的。
> 无自动迁移——现有文件保持原位。”

没有文档被自动删除、自动生成或阻塞。该设置只影响*未来*的执行。

---

## workflow_overrides

**控制：** 覆盖所选 workflow 级别的可选细粒度要求
**位置：** **`project.yaml` 的顶层**——`modes:` 的兄弟，*不是*它的子项
**值：** 带子标志的对象（见下文）
**默认：** 全部 false / 空
**设置者：** `/project-settings`
**读取者：** `/design-system`、`/design-review`、`/art-bible`、`/gate-check`、`/review-all-gdds`、`/qa-plan`

> **为什么特别指出位置。** `resolve_config` 从文档根读取
> `workflow_overrides.system_overrides.*`（`yaml-helper.sh`），且所有 14 个消费技能文件
> grep 同一顶层路径。嵌套在 `modes:` 下仍是有效 YAML，因此不会报错——该设置只是从不被读取。
> 如果你从任何地方复制了 `workflow_overrides` 块，检查其缩进：它属于文档根，绝不在 `modes:` 下。

**优先级链：** 三个 `workflow_overrides` **布尔标志**（`edge_cases`、`tuning_knobs`、`art_bible_strict`）在所选 `workflow` 级别之上是*累加的*——它们使事情更严格，从不更宽松。它们都没有可以退出 workflow 级别所施加要求的取值。

> **`workflow_overrides.system_overrides` 不是标志，也不是累加的——它双向替换一个层级。**
> 此规则不延伸到它。在 `full` 项目上，`system_overrides.inventory: minimal` 确实将该系统的必需章节降为零。
> 这是有意的——见 `.claude/docs/workflow-modes.md § workflow_overrides`。将累加规则陈述在整个键上是错误的：
> 该保证从未对 `system_overrides` 成立，因此不要依赖它作为安全网。

---

### 字段

```yaml
workflow_overrides:
  edge_cases: false          # force Edge Cases section required (no-op at standard since already required; relevant at minimal)
  tuning_knobs: false        # force Tuning Knobs section required (relevant at standard, no-op at full)
  art_bible_strict: false    # force all 9 art bible sections required regardless of asset stories
  system_overrides: {}       # per-system tier overrides — see below
```

### 按系统覆盖

```yaml
workflow_overrides:
  system_overrides:
    combat: full              # combat-system GDD requires full (8 sections) regardless of project workflow
    boss-encounters: full
    inventory: minimal        # inventory needs no GDD — the game brief covers it (minimal = no required sections)
```

`system_overrides` 是 `system_name: workflow_level` 的映射。命名的系统使用覆盖；所有其他系统使用项目级 `workflow`。

---

### 受影响的技能

| 技能 | workflow_overrides 如何改变行为 |
|-------|----------------------------------------|
| **design-system** | 先读取 `system_overrides[system_name]`；回退到项目 `workflow`。应用覆盖特定的章节要求。 |
| **design-review** | 同样的查找——对命名系统按覆盖层级而非项目默认值校验。 |
| **art-bible** | 如果 `art_bible_strict: true`，无论 `workflow` 级别如何都要求全部 9 个章节。 |
| **gate-check** | 在校验所有必需 GDD 是否完整时考虑 `system_overrides`。`system_overrides.combat: full` 的系统会阻塞门，直到 combat 的全部 8 个章节存在。 |
| **review-all-gdds** | 按每个 GDD 的有效层级（项目 workflow + 任何系统覆盖）校验它。 |

---

## modes.automation

**控制：** 技能在行动前是否请求决策和批准，还是推荐并继续——用户控制与速度之间的权衡
**值：** `collaborative` | `guided` | `autonomous`
**默认：** `collaborative`
**设置者：** `/start`、`/project-settings`
**读取者：** 所有使用 `AskUserQuestion` 或写入文件的 69 个技能

**优先级链：** `project.yaml` 中的 `modes.automation` → 硬编码默认值

> **与 review_mode 和 workflow 不同，此设置不是按技能的表。** 它定义了适用于所有技能的通用交互规则。按技能分解会把同一答案重复 68 次。

> **覆盖 COLLABORATIVE-DESIGN-PRINCIPLE.md：** `guided` 和 `autonomous` 模式有意放宽该文档中定义的 Q→O→D→Draft→Approval 协议。这是可选的。`collaborative` 完全保留该协议。

> **安全网——`automation_always_ask`：** 即使在 `autonomous` 模式下，某些类别的决策可以配置为始终提示。见下一章节。

---

### 值意图

| 值 | 速度 | 控制 | 什么改变 |
|-------|-------|---------|--------------|
| `collaborative` | 最慢 | 完全——每个决策都是用户的 | 当前行为。严格遵循 Q→O→D→Draft→Approval。 |
| `guided` | 平衡 | 高——重大决策是用户的，次要决策自动继续 | AI 对次要决策陈述推荐并继续。AskUserQuestion 保留给重大/不可逆决策。 |
| `autonomous` | 最快 | 低——AI 决定、记录并继续 | 无 AskUserQuestion（`automation_always_ask` 中的类别除外）。无草稿审查。无写入批准。所有决策记录到决策日志。 |

---

### 各模式的通用规则

#### collaborative（当前行为——无变化）

- 每个多选项决策都调用 `AskUserQuestion`
- 每个设计选择都呈现 2–4 个选项及优缺点
- 每次文件写入前显示完整草稿并批准
- 每次写入前询问“May I write this to [filepath]?”
- 骨架创建前询问“May I create [filepath] with skeleton?”
- 多章节编写技能中逐章节批准
- 多文件更改需要显式批准整个变更集

#### guided

- 仅对**重大决策**调用 `AskUserQuestion`（见下方分类）
- 次要决策：AI 内联陈述推荐并继续——例如
  *“这里采用静态工具模式——它符合现有架构。除非你想改变方向，否则继续。”*
- 对现有文件的更新：写入前简要显示草稿——在简短摘要后继续，不等待明确的“是”
- 仅对**新文件**询问“May I write?”，且新文件等待答案——对现有文件的更新直接继续
- 仍为重大决策呈现选项，但上限为 2 个选择并附明确推荐
- 多章节编写：立即写入每个已批准章节，无逐章节确认提示

#### autonomous

- 无 `AskUserQuestion` 调用，**除了** `automation_always_ask` 中列出的类别
- 无草稿审查
- 无“May I write?”提示——直接写入
- 为每个决策挑选推荐选项而不呈现替代方案
- 所有决策立即记录到 `production/session-logs/decision-log.md`，包含：时间戳、技能、决策点、所选选项、理由
- 用户在会话后审查决策日志以审计所做的选择

#### 每个模式——没有答案的问题

- 返回为跳过、被关闭或空的问题**不是答案**，在每个模式和每个工具上都是如此（被关闭的问题、将每个问题都返回为跳过的无头运行、没有选择任何内容的回复）
- 不写入任何内容，不更改任何模式或设置，也不代表它挑选任何选项；问题以纯文本再次询问，并指明什么在等待它
- `autonomous`：模式未要求的问题照常决定并记录；`automation_always_ask` 类别或豁免技能会再次询问
- 在无人能回答的地方（CI、无头），技能停止并报告正在等待什么，而不是自行选择

---

### 重大与次要决策分类（guided 模式）

**重大——在 guided 模式下始终使用 AskUserQuestion：**

| 决策类型 | 示例 |
|---------------|---------|
| 选择系统名称或文档路径 | “这个系统应该叫什么？” |
| 互斥的设计方向 | “实时还是回合制？” |
| 任何门控下游工作的选择 | 引擎选择、架构方法 |
| 范围变更 | “砍掉这个功能还是推迟截止日期？” |
| 任何不经过大量返工就无法更改的决策 | 核心循环机制 |

**次要——AI 在 guided 模式下推荐并继续：**

| 决策类型 | 示例 |
|---------------|---------|
| 接下来处理哪个章节 | “接下来转到 Edge Cases” |
| 可选章节的包含 | “添加 Visual Notes 章节——适合该系统” |
| 格式和结构选择 | 标题级别、表格还是散文 |
| 为已决定的方向添加细节 | 已批准方法内的子选项 |
| 阶段完成后的下一步路由 | “现在运行 design-review” |

---

### 按类别受影响的技能

**编写技能——影响最大。** 每个在 `collaborative` 下每份文档暂停 10–15 次。在 `guided` 下降至 2–3 次，在 `autonomous` 下为零。

`brainstorm`、`design-system`、`art-bible`、`create-architecture`、`ux-design`、`map-systems`、`architecture-decision`、`create-epics`、`create-stories`、`sprint-plan`、`prototype`

**审查技能——中等影响。** 在呈现发现后暂停以询问下一步做什么。在 `guided` 下路由决策自动继续。在 `autonomous` 下采取推荐路径并记录。

`design-review`、`architecture-review`、`gate-check`、`review-all-gdds`、`story-readiness`、`story-done`、`milestone-review`、`playtest-report`

**团队编排技能——中等影响。** 在阶段之间暂停以签到。在 `guided` 下除非 BLOCKED，否则流水线自动推进。在 `autonomous` 下完整流水线端到端运行。

`team-combat`、`team-ui`、`team-audio`、`team-qa`、`team-release`、`team-narrative`、`team-polish`、`team-level`、`team-live-ops`

**实现技能——较低影响。** 在编写代码前为架构问题暂停。在 `guided` 下只有真正模糊的决策才停止。在 `autonomous` 下挑选常规方法并记录。

`dev-story`、`code-review`

**设置与实用技能——最低影响。** 为初始配置或路由问题暂停。在 `guided` 下自动应用默认值。在 `autonomous` 下无需提示即采用推荐默认值。

`start`、`adopt`、`setup-engine`、`retrospective`、`localize`、`propagate-design-change`、`asset-spec`、`smoke-check`、`qa-plan`、`story-readiness`

---

### 豁免——忽略 automation 设置的技能

这些技能无论设置如何始终表现为 `collaborative`。原因已注明。

| 技能 | 为什么始终 collaborative |
|-------|--------------------------|
| **hotfix** | 紧急决策——用户必须在任何行动前批准范围和风险 |
| **gate-check** | 结果必须被审查——没有用户确认的门裁决违背其目的 |
| **day-one-patch** | 发布关键——每个行动都需要显式签核 |
| **setup-engine** | 影响整个项目的一次性不可逆选择 |

---

### 决策日志格式（autonomous 模式）

写入 `production/session-logs/decision-log.md`——仅追加。

```markdown
## [timestamp] — [skill-name]

**Decision point:** [what was being decided]
**Options considered:** [list of options that would have been presented]
**Chosen:** [what was picked]
**Reason:** [one-line rationale]
**Category:** [scope_changes | file_deletions | schema_changes | etc., or "minor"]
```

如果文件不存在，则创建它。它从不被截断——每个会话追加到现有日志。

---

## modes.automation_always_ask

**控制：** 无论 automation 模式如何都始终触发 AskUserQuestion 的决策类别
**值：** 类别名称列表
**默认：** `[scope_changes, file_deletions, schema_changes]`
**设置者：** `/project-settings`
**读取者：** 所有尊重 `modes.automation` 的技能

> **使 `autonomous` 安全。** 没有它，`autonomous` 就是“AI 字面上做所有事，不问任何问题”。有了它，AI 做大多数事，但在你特别指名的破坏性或不可逆决策上停止。

---

### 可识别的类别

| 类别 | 此类别中的决策示例 |
|----------|----------------------------------------|
| `scope_changes` | 砍掉功能、推迟截止日期、拆分/合并 epic、移除验收标准 |
| `file_deletions` | 移除故事、删除 GDD、移除系统、移除测试文件 |
| `schema_changes` | 更改 project.yaml、故事模板、control manifest、ADR 模板、GDD 模板 |
| `architecture_decisions` | 创建新 ADR、替换 ADR、系统边界更改 |
| `version_bumps` | 引擎版本更改、框架版本提升、依赖主版本更改 |
| `external_calls` | 在 autonomous 模式下调用外部 API（资产生成、AI 服务） |

该列表是这些字符串的 YAML 列表。技能检查当前决策是否属于配置的类别之一，并无论 `automation` 值如何都提示。

---

### 受影响的技能

| 技能 | 通常触发的类别 |
|-------|--------------------------------|
| **scope-check** | `scope_changes` |
| **propagate-design-change** | `schema_changes`、`architecture_decisions` |
| **architecture-decision** | `architecture_decisions` |
| **setup-engine** | `version_bumps`、`schema_changes` |
| **story-done** | `file_deletions`（当移除/替换测试文件时） |
| **asset-spec** | `external_calls`（当调用外部生成器时） |

---

## modes.story_granularity

**控制：** 每个故事有多大，以及每个 epic/冲刺有多少故事
**值：** `coarse` | `balanced` | `fine`
**默认：** *无*——由 `modes.rigor` 提供（`minimal`（默认）产生 `coarse`；`standard` 产生 `balanced`；`full` 产生 `fine`）
**设置者：** `/start`（通过 `modes.rigor`）、`/project-settings`
**读取者：** `/create-stories`、`/sprint-plan`、`/sprint-status`、`/story-readiness`

**优先级链：** `project.yaml` 中的 `modes.story_granularity` → `modes.rigor` 展开 → *（无硬编码默认值）*

---

### 值意图

| 值 | 故事形态 | 每冲刺故事数 | 最适合 |
|-------|-------------|-------------------|----------|
| `coarse` | 1 故事 = 1 功能。每个 3–5 天工作。每故事 5–10 个 AC。默认值，来自 `rigor: minimal`。 | 2–4 | 单人开发者、原型制作、“我知道我在构建什么” |
| `balanced` | 1 故事 = 1 任务。每个 1–2 天工作。每故事 2–4 个 AC。`rigor: standard` 的值。 | 6–10 | 大多数项目 |
| `fine` | 1 故事 = 1 个 AC。每个数小时工作。易于代码审查。频繁 /story-done。 | 15–25 | 团队、学习、任何需要细粒度交接的情况 |

---

### 受影响的技能

| 技能 | coarse | balanced | fine |
|-------|--------|----------|------|
| **create-stories** | 每个故事携带 5–10 个 AC，覆盖整个功能 | 每个故事携带 2–4 个 AC，覆盖一个任务 | 每个故事携带 1 个 AC；故事名 = AC 重述 |
| **sprint-plan** | 根据速度每冲刺分配 2–4 个故事。 | 每冲刺分配 6–10 个故事。 | 每冲刺分配 15–25 个故事。 |
| **sprint-status** | 燃尽图以功能大小的块读取。 | 燃尽图以任务大小的块读取。 | 燃尽图以 AC 大小的块读取。 |

---

## docs.density

**控制：** 编写的文档中每个章节有多深——独立于哪些章节是必需的
**值：** `terse` | `balanced` | `thorough`
**默认：** *无*——由 `modes.rigor` 提供（`minimal`（默认）产生 `terse`；`standard` 产生 `balanced`；`full` 产生 `thorough`）
**设置者：** `/start`（通过 `modes.rigor`）、`/project-settings`
**读取者：** `/design-system`、`/art-bible`、`/create-architecture`、`/ux-design`、`/map-systems`、`/brainstorm`

**优先级链：** `project.yaml` 中的 `docs.density` → `modes.rigor` 展开 → *（无硬编码默认值）*

> **与 `workflow` 不同，但默认不独立。** `workflow` 控制存在哪些章节；`density` 控制每个章节有多深。
> `modes.rigor` 一起设置两者，因此不询问时你得到的是对角情形（`rigor: full` → 8 个章节*且*详尽散文）。
> 非对角情形仍可达到，这正是 `rigor` 双向覆盖的原因：`rigor: full` + 显式 `docs.density: terse`
> 给出“所有章节但每个都紧凑”——“全面但紧凑”模式，两个旋钮单独都无法表达。

---

### 值意图

| 值 | 每章节输出风格 |
|-------|--------------------------|
| `terse` | 要点。每章节 2–5 行。跳过理由和叙述框架。跳过“在这个游戏中……”之类的序言。只保留实现所需的事实。默认值，来自 `rigor: minimal`。 |
| `balanced` | 带轻度理由的段落。在有用处提供示例。`rigor: standard` 的值。 |
| `thorough` | 完整散文。每个决策的理由。示例、考虑过的替代方案、设计历史。 |

---

### 与 workflow 的组合矩阵

|  | docs.density: terse | balanced | thorough |
|---|---|---|---|
| **workflow: minimal** | 要点形式的游戏简报 *（默认）* | 散文形式的游戏简报 | 游戏简报 + 理由 |
| **workflow: standard** | 5 章节，要点 | 5 章节，段落 | 5 章节 + 示例 |
| **workflow: full** | 8 章节，要点 *（全面但紧凑）* | 8 章节，段落 *（当前 full）* | 8 章节 + 理由 + 示例 |

---

### 受影响的技能

| 技能 | terse | balanced | thorough |
|-------|-------|----------|----------|
| **design-system** | 每个 GDD 章节 2–5 个要点。跳过 Player Fantasy 序言。 | 带关键决策解释的段落。 | 完整散文、决策历史、考虑过的替代方案。 |
| **art-bible** | 每个 art bible 章节是约束 + 引用的要点列表。 | 解释每个视觉选择的段落。 | 完整散文，包括风格探索、引用、每个选择的理由。 |
| **create-architecture** | 层图 + 决策要点。无长篇论述。 | 图 + 层选择的段落解释。 | 完整散文，含每层的理由、权衡、考虑过的替代方案。 |
| **ux-design** | 线框描述 + 交互要点。 | 线框 + 流程的段落描述。 | 完整散文，包括用户研究摘要、替代流程考虑。 |
| **map-systems** | 单行系统描述。 | 每系统简短段落 + 依赖说明。 | 完整的逐系统理由 + 关系分析。 |
| **brainstorm** | 支柱要点 + 概念要点。 | 支柱 + 概念及简短理由。 | 支柱 + 概念 + 详尽理由 + 替代方案。 |

---

## testing.framework

**控制：** 项目使用哪个测试框架——驱动 CI 中的测试运行器命令和按引擎的假设
**值：** 引擎特定（见表格）
**默认：** 由 `/setup-engine` 根据引擎选择自动填充
**设置者：** `/setup-engine`、`/project-settings`
**读取者：** `/test-helpers`——唯一引用它的技能。`/qa-plan`、`/dev-story`、`/regression-suite`、`/test-setup` 和 `/smoke-check` **不**指名该键，尽管它们是看似合理的读取者。
  *（由 grep 派生。像 `session_state_enabled()` 这样的基于助手的读取不会显示，因此将此列表视为已验证的下限，而非上限。）*

**优先级链：** `project.yaml` 中的 `testing.framework` → 引擎默认值

> **从 `technical-preferences.md` 迁移而来。**

---

### 引擎默认值

| 引擎 | 默认测试框架 | 替代方案 |
|--------|------------------------|--------------|
| Godot | `gdunit4` | `godot-test`、`WAT` |
| Unity | `unity-test-framework` | `nunit`、自定义 |
| Unreal | `unreal-automation` | Google Test、自定义 |

---

### 受影响的技能

| 技能 | 如何使用 `testing.framework` |
|-------|--------------------------------|
| **qa-plan** | 针对框架惯用法（断言风格、fixture 模式、参数化测试）定制的测试计划 |
| **dev-story** | 在实现简报中将测试框架名称传递给程序员子 agent |
| **regression-suite** | 测试文件命名和发现模式匹配框架约定 |
| **test-setup** | 为引擎搭建正确的测试布局（Godot 的 gdUnit4 在 `addons/gdUnit4/` + `tests/` 下；Unity 的 `Assets/Tests/` asmdefs；Unreal 的 `Source/<Module>/Private/Tests/`） |
| **smoke-check** | 调用框架适当的测试运行器 |

---

## testing.strict

**控制：** 失败或缺失的测试证据是否阻塞故事关闭，还是产生警告并让工作继续——按测试类型
**值：** `{logic, integration, visual, ui, config}` → `true | false` 的映射
**默认：** `{logic: true, integration: true, visual: true, ui: true, config: false}`
**设置者：** `/project-settings`
**读取者：** `story-done`、`story-readiness`、`gate-check`、`smoke-check`、`dev-story`、`test-evidence-review`

> **按类型，而非单个布尔值。** 全局 `testing.strict: true|false` 强制全有或全无：要么所有测试失败都阻塞，要么都不阻塞。按类型匹配大多数团队的实际工作方式——严格的逻辑和视觉门，咨询性的 smoke 检查。

> **与 `qa.level` 组合：** `qa.level` 控制证据是否必需。`testing.strict` 控制当证据存在时失败是否阻塞。如果 `qa.level: minimal`，严格映射实际上被忽略（不要求证据意味着没有什么可严格的）。

---

### 各类型的值意图

| 类型 | `true` | `false` |
|------|--------|---------|
| `logic`（公式、AI、状态机） | 单元测试失败阻塞——故事无法关闭 | 失败警告——故事可带警告关闭 |
| `integration`（多系统） | 集成测试失败阻塞 | 失败警告 |
| `visual`（动画、VFX、手感） | 缺失/失败的截图证据阻塞（默认） | 仅咨询——故事可关闭 |
| `ui`（菜单、HUD、屏幕） | 缺失屏幕截图阻塞（默认） | 仅咨询——故事可关闭 |
| `config`（平衡调校） | 失败的 smoke 检查阻塞 | 仅咨询——故事可关闭（默认） |

---

### 受影响的技能

| 技能 | strict.[type]: true | strict.[type]: false |
|-------|---------------------|----------------------|
| **story-done** | 该类型的故事在测试/证据失败时无法关闭 | 故事可关闭；警告记录在故事文件中 |
| **story-readiness** | 在实现前校验测试要求存在——缺失时阻塞 | 校验但不阻塞——作为警告呈现 |
| **gate-check** | 该类型的 CI 失败阻塞阶段转换 | 该类型的 CI 失败作为关注点呈现，而非阻塞项 |
| **smoke-check** | 失败的 smoke（config 严格）阻塞 QA 交接 | 失败的 smoke 被标记但交接继续 |
| **dev-story** | 引用测试要求——缺失时将故事标记为不可验证 | 引用测试要求——仅咨询 |
| **test-evidence-review** | 该类型证据的缺口是阻塞项（运行以 CONCERNS 结束） | 缺口是咨询性的 |

> **未设置键的解析。** 每个技能读取 `testing.strict.<type>`；如果缺失，它读取
> `testing.strict` 作为普通布尔值（旧版形式）；如果仍缺失，它回退到硬编码默认值。
> 对于 `story-done`、`story-readiness`、`gate-check` 和 `dev-story`，硬编码默认值是上面的
> 按类型默认映射（logic/integration/visual/ui 严格，config 咨询性）。**`smoke-check` 是例外**：
> 它是构建健康门，因此未设置的 `testing.strict.config` 默认为*严格*（FAIL 阻塞 QA 交接）——
> 保留其 v1.0 行为。只有显式的 `testing.strict.config: false` 才使失败的 smoke 成为咨询性。

---

## qa.level

**控制：** 将故事标记为 Done 需要什么测试证据
**值：** `minimal` | `standard` | `full`
**默认：** *无*——由 `modes.rigor` 提供（`minimal`（默认）产生 `minimal`；`standard` 产生 `standard`；`full` 产生 `full`）
**设置者：** `/start`（通过 `modes.rigor`）、`/project-settings`
**读取者：** `/story-done`、`/story-readiness`、`/dev-story`、`/smoke-check`、`/gate-check`、`/qa-plan`、`/regression-suite`、`/team-qa`、`/test-evidence-review`、`/create-stories`、`/retrospective`、`/test-setup`

**优先级链：** `project.yaml` 中的 `qa.level` → `modes.rigor` 展开 → *（无硬编码默认值）*

> **与 `testing.strict` 不同的轴。** `qa.level` = 要求什么证据。`testing.strict` = 失败是否阻塞。想要“最小 QA”的用户设置 `qa.level: minimal`，严格映射实际上成为空操作。

---

### 值意图

| 方面 | minimal | standard | full |
|--------|---------|----------|------|
| 逻辑故事 | 不要求测试，不标记缺口 | 要求单元测试（strict.logic 控制阻塞） | 单元测试，且每个验收标准都被覆盖 |
| 集成故事 | 不要求测试 | 要求集成测试或 playtest 文档 | 同上 + 回归覆盖 |
| 视觉故事 | 要求截图 + 负责人签核——外观从不豁免（strict.visual 控制阻塞） | 同上 | 同上 |
| UI 故事 | 要求每个触及屏幕的截图——从不豁免（strict.ui 控制阻塞） | 同上 | 同上 |
| 配置/数据故事 | 不要求证据 | smoke 检查咨询性 | 要求 smoke 检查（阻塞，除非 `testing.strict.config: false`） |
| /story-done 测试门 | 仅验收标准，除了 UI 和 Visual/Feel 截图，后者从不豁免 | 按故事类型执行 | 对每个故事类型执行 |
| /gate-check 阶段执行 | 无测试门 | 逻辑 + 集成必须通过 | 完整覆盖 + 回归套件 |
| /dev-story 路由提示 | 无“Test required: ...”行 | 包含按类型的测试要求 | 按类型，且每个标准必须被覆盖 |
| 回归套件要求于 | 从不 | Polish 阶段 | Production 阶段 |
| 最适合 | Jam 游戏、一次性原型、快速迭代 | 大多数项目 | 商业、主机认证、学习、偏执的团队 |

---

### 受影响的技能

| 技能 | minimal | standard | full |
|-------|---------|----------|------|
| **story-done** | 仅验收标准检查——不要求测试证据，除了 UI 和 Visual/Feel 截图，后者从不豁免 | 要求按类型证据；严格度来自 `testing.strict`；超过一半标准未测试则阻塞 | 要求按类型证据；配置/数据 smoke 报告默认阻塞；任何未测试标准阻塞 |
| **story-readiness** | 不校验测试要求，除了 UI 和 Visual/Feel 截图要求 | 校验按故事类型的测试要求 | 校验测试要求 + 覆盖目标 |
| **dev-story** | 路由提示无“Test required”行 | 将按类型测试要求传递给程序员 agent | 按类型要求，且每个标准必须被测试覆盖 |
| **smoke-check** | 可选；无游戏测试（WAIVED）时，若设置了 `commands.smoke`（否则 `commands.build`）则运行它，启动和关键路径检查承载裁决；无人启动的构建为 NOT ASSESSED | 阶段转换前必需 | 每次提交前必需 |
| **gate-check** | 阶段转换时无测试执行 | 逻辑 + 集成测试必须通过 | 完整覆盖检查 + 回归套件 |
| **qa-plan** | 完全跳过或最小 smoke 计划 | 按故事类型的完整计划 | 完整计划 + 每系统覆盖目标 |
| **regression-suite** | 不生成 | 在 Polish 阶段入口生成 | 在 Production 阶段入口生成 |
| **team-qa** | 无测试的逻辑、集成或配置/数据故事为 WAIVED；其在手动 QA 中的验收标准走查是其证据 | 自动化测试是这些类型的证据 | 同上 |
| **test-evidence-review** | 无测试证据的故事为 WAIVED，而非 MISSING；现有测试中的缺口为 ADVISORY；截图从不豁免 | 审查按类型证据；BLOCKING/ADVISORY 来自 `testing.strict` | 同上 |

---

## qa.coverage_minimum

**控制：** 在 `qa.level: full` 时执行的最低代码覆盖率百分比
**值：** 整数 0–100，或 `null` 表示未设置
**默认：** `null`
**设置者：** `/project-settings`
**读取者：** 仅 `/gate-check`。`/story-done` 不引用该键，且没有 CI 运行器读取它。
  *（由 grep 派生。像 `session_state_enabled()` 这样的基于助手的读取不会显示，因此将此列表视为已验证的下限，而非上限。）*

**优先级链：** `project.yaml` 中的 `qa.coverage_minimum` → 若为 `null` 则不执行

> **仅在 `qa.level: full` 时有意义。** 在 minimal 和 standard 时被忽略。在 standard 或 minimal 级别设置非 null 值会在会话启动时发出警告：
> *“coverage_minimum 已设置但 qa.level 不是 full——该值将不会被执行。”*

> **实现是引擎特定的。** 覆盖率测量因引擎而异：
> - Godot：gdunit4 覆盖率报告（markdown 导出）
> - Unity：Unity Test Framework 覆盖率（xml 导出）
> - Unreal：来自 clang 标志的 gcov 风格覆盖率
> Claude Code Game Studios 不统一这些——gate-check 读取引擎适当的报告。

---

## strict_gate_checks

> ### 保留——未实现
>
> **没有技能或钩子读取此设置。设置它没有效果。** 下面的一切描述的是预期设计，而非当前行为。
>
> 设置时不会检查该值，也没有任何东西读取它。

**控制：** 阶段门失败是阻塞阶段转换还是仅警告
**值：** `true` | `false`
**默认：** `true`
**设置者：** `/project-settings`
**读取者：** 尚无（预期读取者：`/gate-check`）

**优先级链：** `project.yaml` 中的 `strict_gate_checks` → 硬编码默认值 `true`

> **与 `review_mode: solo` 不同。** `review_mode: solo` *完全*跳过门——总监甚至不运行。`strict_gate_checks: false` 正常运行门，但将裁决视为咨询性。

---

### 值意图

| 值 | 行为 |
|-------|----------|
| `true` | 默认。FAIL 或 BLOCKING-CONCERNS 裁决停止阶段转换。`project.stage` 不推进。用户必须处理发现并重新运行门。 |
| `false` | 所有门裁决都是咨询性的。`/gate-check` 仍运行并报告发现。`project.stage` 在用户确认时推进，无论裁决如何。 |

---

### 受影响的技能

| 技能 | true | false |
|-------|------|-------|
| **gate-check** | FAIL 裁决在写入新阶段前停止执行；CONCERNS 裁决提示用户但默认为“停留在当前阶段”。 | 所有裁决作为信息呈现；询问用户“仍然推进？”默认是。 |

---

## team.size

**控制：** 默认哪些 agent 活跃——单人开发者不应在每次更改上得到工作室级别的门控
**值：** `individual` | `small` | `studio`
**默认：** *无*——由 `modes.rigor` 提供（`minimal`/`standard` 产生 `individual`，`full` 产生 `studio`）
**设置者：** `/start`（通过 `modes.rigor`）、`/project-settings`
**读取者：** 所有 `team-*` 技能、`/gate-check`、所有通过 `Agent` 生成 agent 的技能

**优先级链：** `project.local.yaml` 中的 `team.size` → `project.yaml` → `modes.rigor` 展开（`full` → `studio`，否则 `individual`） → 无终端默认值。可在本地覆盖——它是个人体验旋钮，不是磁盘上的产物。

> **`minimal`/`standard` 时为 `individual`，`full` 时为 `studio`。** Claude Code Game Studios 的受众
> 绝大多数是单人独立开发者，因此两个较轻的 rigor 层级将 `team.size` 解析为 `individual`——
> `minimal`（默认）或 `standard` 项目每个角色得到一个活跃 agent，而非 15 个（包括总监和负责人）。
> 只有 `rigor: full` 才选择完整的 `studio` 名册；大项目上的较小团队显式设置 `team.size: small`，
> 它胜过由 rigor 派生的值。

> **与 `workflow` 不同的轴。** `workflow` 控制*要求哪些文档*。`team.size` 控制*存在哪些 agent 来制作它们*。`workflow: full` 上的单人开发者仍不需要全部 49 个 agent——他们需要从较小的活跃集合获得相同的覆盖。

---

### 各值的活跃 agent 集合

| 值 | 活跃集合 | 说明 |
|-------|-----------|-------|
| `individual` | 核心 8 个：`producer`、`game-designer`、`gameplay-programmer`、引擎专家（引擎驱动）、`technical-artist`、`sound-designer`、`qa-tester`、`writer`。**默认。** | 总监和 lead-* 仅在显式调用时运行（例如通过 `/architecture-decision`）。核心 8 个之外的专家通过其最近的核心 agent 路由。每个 `team-*` 技能按值命名自己的集合，可能位于核心 8 个之外（`team-release` 运行 `release-manager`）；每个技能自己的 `team.size` 列表是权威的，下方受影响的技能表镜像它。 |
| `small` | 核心 15 个：总监（CD、TD、PR）+ 负责人（LP、AD、QL、ND）+ game-designer + systems-designer + 引擎专家 + technical-artist + sound-designer + qa-tester + ux-designer + writer | `team-*` 技能添加它们的 `small` 集合（见下文）；大多数仅在 `studio` 时达到完整流水线。 |
| `studio` | 全部 49 个 agent 可用。引擎子专家（例如与 `unity-specialist` 分开的 `unity-dots-specialist`）在相关时路由。`team-combat`、`team-ui` 和 `team-polish` 中的对抗性审查通过。 | 商业作品、学习完整组织图、有并行工作的大型团队。 |

---

### 受影响的技能

| 技能 | individual | small | studio |
|-------|------|-------|--------|
| **team-combat** | 单个 agent（gameplay-programmer）运行流水线；仅当标记 AI 工作时升级到 ai-programmer | 如文档所述的默认流水线 | 默认 + 主引擎专家可使用其子专家 + 对抗性审查通过（Phase 5 的 qa-tester 寻找它如何被破坏） |
| **team-narrative** | 仅 writer；仅当显式支柱冲突时调用 narrative-director | narrative-director + writer，在 `review_mode: full` 时 + localization-lead 和 world-builder | 全部六个叙事 agent，无论 review mode 如何 |
| **team-ui** | ui-programmer + ux-designer | + accessibility-specialist + art-director | + 引擎 UI 专家 + 对抗性审查通过（Phase 4 的审查者寻找它在哪里不符合规格） |
| **team-audio** | 仅 sound-designer | + audio-director + technical-artist + gameplay-programmer | + accessibility-specialist + 主引擎专家 |
| **team-level** | 仅 level-designer | + systems-designer + art-director + qa-tester | + narrative-director + world-builder + accessibility-specialist |
| **team-qa** | 仅 qa-tester；qa-lead 仅在阶段门调用 | qa-lead + qa-tester 流水线 | qa-lead + 每故事 qa-tester 生成 + 签核 |
| **team-release** | 仅 release-manager | + producer + devops-engineer + qa-lead + community-manager | + security-engineer + analytics-engineer + localization-lead + performance-analyst，且当游戏是多人时 + network-programmer |
| **team-polish** | performance-analyst + technical-artist；无程序员活跃，因此 Phase 2 的优化列表交给 `/dev-story` | + sound-designer + qa-tester + engine-programmer（实现 Phase 2 的优化列表），且当 Phase 1 将原因追溯到内容创作工具时 + tools-programmer | engine-programmer，如 small 时，+ 对抗性审查通过（Phase 5 的 qa-tester 寻找它如何被破坏） |
| **team-live-ops** | live-ops-designer + economy-designer | + analytics-engineer + community-manager | + writer + narrative-director |
| **gate-check** | 小组宽度是 `modes.workflow` 的轴，而非此轴（门始终运行）——`team.size` 只影响每个总监审查内的专家深度 | 总监与 individual 相同；总监审查内的专家使用 small 集合 | 同上加引擎子专家 |
| **architecture-decision** | TD-ADR（在 `full` review mode 下）+ 主引擎专家 | 同上 | 同上——任何规模都无子专家或对抗性审查者 |

---

### 特殊情况

- `team.size` 不决定总监是否运行：`/gate-check` 的小组遵循 `review_mode` 和 `modes.workflow`，且没有 `team-*` 流水线生成总监阶段门。在团队技能中，“阶段门”是其自身流水线列出的决策点之一，无论 `automation` 模式如何。
- `individual` 不禁用 agent——它只改变默认哪些活跃。任何 agent 仍可按名称调用。
- 当 `team.size: individual` 且需要非核心 agent 时（例如多人故事的 `network-programmer`），技能发出信息性说明并通过最近活跃的核心 agent 路由。

---

## platform.multiplayer

**控制：** 项目是否包含实时在线多人——决定路由哪些专家以及要求哪些架构章节
**值：** `true` | `false`
**默认：** 无——未设置不是 `false`
**设置者：** `/project-settings`
**读取者：** `security-audit`、`team-release`（以及 `security-engineer` agent）

**优先级链：** `project.yaml` 中的 `platform.multiplayer` → 未设置（`platform.*` 锁定在 `project.yaml`，因此 `project.local.yaml` 不能设置它）。除 `/project-settings` 外没有东西写入它，因此在大多数项目上它未设置：`/security-audit` 和 `/team-release` 询问游戏是否多人，而不是将未设置读作 `false`。

> **与 `platform.online` 不同。** `multiplayer` 是*特指实时多人*（网络专家、netcode 审查、复制架构）。`platform.online` 覆盖其他所有在线内容（云存档、排行榜、遥测）。见下一章节。

> **这是项目属性，不是模式。** 它描述游戏是什么，而非流水线如何运作。它位于 `platform` 中，与 `targets`、`primary_input` 和 `gamepad_support` 并列——不在 `modes` 中。

---

### 值意图

| 值 | 含义 |
|-------|---------|
| `true` | 游戏有实时在线多人。`/security-audit` 运行其 netcode 类别并将 HIGH 发现评为发布阻塞；`/team-release` 添加 `network-programmer` 的签核。 |
| `false` | 无实时多人。`/security-audit` 跳过 netcode 类别并说明；`/team-release` 不生成 `network-programmer`。 |

---

### 受影响的技能

| 技能 | multiplayer: true | multiplayer: false |
|-------|------------------|-------------------|
| **security-audit** | 包括 netcode 审查——认证、复制、作弊向量 | 跳过 netcode 审查，且报告说明 |
| **team-release** | `network-programmer` 包含在发布签核流水线中 | `network-programmer` 排除 |

没有其他技能读取此键：`/dev-story`、`/create-architecture` 和 `/gate-check` 从它们面前的故事、GDD 或架构决定网络范围。

---

## platform.online

**控制：** 项目是否有任何在线功能（排行榜、云存档、遥测、IAP）
**值：** `true` | `false`
**默认：** 无——未设置不是 `false`
**设置者：** `/project-settings`
**读取者：** `security-audit`、`team-release`（以及 `security-engineer` agent）

**优先级链：** `project.yaml` 中的 `platform.online` → 未设置（`platform.*` 锁定在 `project.yaml`，因此 `project.local.yaml` 不能设置它）。除 `/project-settings` 外没有东西写入它：`/security-audit` 和 `/team-release` 询问而不是将未设置读作 `false`。

> **独立于 `platform.multiplayer`。** 带 Steam Cloud 和排行榜的单人游戏是 `online: true, multiplayer: false`。这两个设置有不同的专家路由影响。

---

### 值意图

| 值 | 含义 |
|-------|---------|
| `true` | 项目包含在线服务（云存档、排行榜、成就、遥测、IAP、任何在运行时调用外部 API 的东西）。当此值或 `platform.multiplayer` 为 true 或未设置时，`/security-audit` 运行 Category 2（网络和多人——包括明文令牌检查）；`/team-release` 添加 `security-engineer` 签核。 |
| `false` | 项目完全离线。仅当 `platform.multiplayer` 也为 false 时，`/security-audit` 才跳过 Category 2。 |

---

### 受影响的技能

| 技能 | online: true | online: false |
|-------|--------------|---------------|
| **security-audit** | Category 2（网络）运行——服务器权威、数据包校验、速率限制、明文令牌 | 仅当 `platform.multiplayer` 也为 false 时跳过 Category 2 |
| **team-release** | 当游戏在线或存储玩家数据时 `security-engineer` 签核 | 无在线驱动的安全签核 |

没有其他技能读取此键：`/create-architecture`、`/dev-story`、`/team-live-ops` 和 `/gate-check` 从它们面前的文档决定在线范围。

---

## platform.cert_tier

> ### 已接线——此设置生效
>
> `/launch-checklist` 和 `/release-checklist` 都解析它并按其四个值分支——`none` 不发出认证章节，
> `itch` 和 `steam` 发出其商店的要求，`console` 发出完整平台认证——并在未设置时询问哪些平台在范围内。

**控制：** 认证目标——限定 `/launch-checklist` 要求什么
**值：** `none` | `itch` | `steam` | `console`
**默认：** *无*——未设置保持未设置，因此技能会询问
**设置者：** `/project-settings`——没有其他东西写入它，因此在你设置之前它保持未设置（且技能会询问）
**读取者：** `/launch-checklist`、`/release-checklist`

**优先级链：** `project.yaml` 中的 `platform.cert_tier` → 未设置（不替换默认值：未设置是缺失的决策，`none` 是已做出的决策，技能必须区分它们）

---

### 值意图

| 值 | 要求的合规 | 最适合 |
|-------|---------------------|----------|
| `none` | 无认证 | 内部发布、alpha、jam 游戏（显式选择——未设置不是 `none`） |
| `itch` | itch.io 上传要求（构建大小、页面设置、年龄标签） | 独立网页/桌面发布 |
| `steam` | Steamworks 集成、商店页面、成就、depot 构建、系统要求、通用内容规则 | 商业 PC 发布 |
| `console` | 平台认证（PlayStation/Xbox/Switch）——重度合规：TRC/XR/Lotcheck、存档数据规则、控制器映射规则、年龄评级委员会 | 主机发布 |

---

### 受影响的技能

| 技能 | none | itch | steam | console |
|-------|------|------|-------|---------|
| **launch-checklist** | 仅内部发布——无外部要求 | + itch.io 页面设置、butler 上传、构建大小 | + Steamworks 集成、商店页面、成就 depot、通用内容检查 | + 平台特定 TRC、认证提交、主机存档格式合规 |
| **release-checklist** | 仅 smoke 通过 + 版本提升 | + itch.io 页面上线、构建上传到 butler | + Steam 商店页面上线、depot 推送、成就上线 | + 平台提交被接受、年龄评级委员会通过 |

---

## accessibility.target

> ### 保留——未实现
>
> **没有技能或钩子读取此设置。设置它没有效果。** 下面的一切描述的是预期设计，而非当前行为。
>
> 设置时会检查该值的拼写是否有效，然后忽略它。
> 下面描述的 accessibility-specialist 路由和 Polish 阶段审计**在任何级别都不发生**——
> `/team-ui`、`/team-level`、`/team-polish` 和 `/gate-check` 不读取此设置，`/start` 也不询问它。

**控制：** 无障碍承诺级别——路由无障碍专家并门控审计要求
**值：** `none` | `standard` | `aaa`
**默认：** `none`
**设置者：** `/project-settings`
**读取者：** 尚无（预期读取者：`/team-ui`、`/team-level`、`/team-polish`、`/gate-check`）

**优先级链：** `project.yaml` 中的 `accessibility.target` → 硬编码默认值 `none`

> **默认是 `none`，不是 `standard`。** 大多数 Claude Code Game Studios 用户是单人开发者和 jam 游戏制作者——默认 `standard` 会为无障碍专家只是开销的项目自动生成它。`/start` 不询问它；你用 `/project-settings` 设置它。

---

### 值意图

| 值 | 要求的功能 | 专家路由 |
|-------|-------------------|--------------------|
| `none` | 不执行任何 | 不生成 `accessibility-specialist` |
| `standard` | 色盲安全调色板、任何语音内容的字幕、按键重映射 | `accessibility-specialist` 在 team-ui、team-level 中运行 |
| `aaa` | 完整 Game Accessibility Guidelines：运动、视觉、听觉、认知类别 | `accessibility-specialist` 在所有 team-* 技能中运行；Polish 阶段强制审计 |

---

### 受影响的技能

| 技能 | none | standard | aaa |
|-------|------|----------|-----|
| **team-ui** | 不生成 accessibility-specialist | accessibility-specialist 包含在 HUD/菜单审查中 | accessibility-specialist 包含在每个屏幕 + 无障碍审计通过 |
| **team-level** | 不生成 accessibility-specialist | accessibility-specialist 审查关卡的色盲安全和标识 | accessibility-specialist 审查完整的移动/音频/认知考虑 |
| **team-polish** | 无无障碍通过 | 添加最终无障碍通过 | 完成前要求完整无障碍审计 |
| **gate-check** | 任何阶段无无障碍检查 | Polish 门检查标准要求的功能 | Polish 门要求完整 Game Accessibility Guidelines 合规审计 |

---

## cadence.sprint_length 和 cadence.milestone_length

> ### 保留——未实现
>
> **没有技能或钩子读取此设置。设置它没有效果。** 下面的一切描述的是预期设计，而非当前行为。
>
> 此文件之外没有任何引用。

**控制：** 用于规划的默认冲刺和里程碑时长
**值：**
- `sprint_length`：`1w` | `2w` | `3w` | `4w` | `none`
- `milestone_length`：`4w` | `6w` | `8w` | `12w`
**默认：** `sprint_length: 2w`、`milestone_length: 8w`
**设置者：** `/project-settings`
**读取者：** 尚无（预期读取者：`/sprint-plan`、`/milestone-review`、`/sprint-status`、未来的速度跟踪）

**优先级链：** `project.yaml` 中的 `cadence.*` → 硬编码默认值

> **`sprint_length` 的 `none`** 意味着连续流 / kanban 风格——无冲刺边界。
> 然后按需手动调用 `/sprint-plan`。速度跟踪按周而非按冲刺。

---

### 受影响的技能

| 技能 | 什么改变 |
|-------|--------------|
| **sprint-plan** | 容量计算为 `sprint_length × team.size velocity baseline`。`none` 使技能改为发出连续流计划。 |
| **milestone-review** | 回顾范围的里程碑窗口 = `milestone_length`。 |
| **sprint-status** | 燃尽图 x 轴跨越 `sprint_length`。 |
| **retrospective** | 冲刺回顾按 `sprint_length` 节奏触发（或当 sprint_length 为 `none` 时按周）。 |

---

## performance.target_framerate 和 performance.frame_budget_ms

**控制：** 帧率目标及其每帧毫秒预算
**值：** 整数（例如 `60`、`16.67`）
**默认：** 无——未设置意味着从未承诺过预算
**设置者：** 用户，手动或通过 `/project-settings`
**读取者：** `/perf-profile`、`/gate-check`、`/team-polish`

## performance.draw_call_limit 和 performance.memory_ceiling_mb

**控制：** 每帧 draw call 上限和总内存上限
**值：** 整数
**默认：** 无——未设置意味着从未承诺过预算
**设置者：** 用户，手动或通过 `/project-settings`
**读取者：** `/perf-profile`、`/gate-check`、`/team-polish`

> **每个设置都需要在此文件中有自己的 `## ` 标题，而不仅仅是一行表格。**
> 死设置审计从这些标题派生它检查什么，因此仅在表格内提及的设置对它不可见——
> 如果它失去读取者，它既不能被报告为 DEAD，如果它获得读取者也不能被捕获。
> 位于审计视野之外的设置，正是已记录但已死的条目，或工作但被列为已死的条目，不被注意地存活的方式。
>
> **未设置不是零，也不是默认值。** 没人设置的预算不是被满足的预算——`/perf-profile`
> 必须对没有承诺目标的指标报告 `NOT ASSESSED`，而不是对照占位符测量。针对虚构预算计算、
> 背后没有 profiler 数据的余量数字读起来像通过，而实际上不是；见 `.claude/rules/skill-authoring.md`
> 中的义务 1 和 2。

## performance.enforce

**控制：** 性能预算违规是警告还是阻塞
**值：** `warn` | `block` | `off`
**默认：** `warn`
**设置者：** `/project-settings`
**读取者：** `/perf-profile`、`/gate-check`、CI 运行器

**优先级链：** `project.local.yaml` 中的 `performance.enforce` → `project.yaml` → 硬编码默认值 `warn`，由 `resolve_config --keys performance.enforce` 解析

> **从解析后的块读取它，绝不直接从 `project.yaml` 读取。** 该键在 `/project-settings --local` 白名单上。`/perf-profile` Phase 0 和 `/gate-check` Section 3 是上表承诺的两个读取者——一个经过枚举校验、被接受并显示而没有任何东西读取它的键，正是此警告所防范的失败。

> **镜像 `testing.strict` 模式。** 定义当 `performance.target_framerate`、`frame_budget_ms`、`draw_call_limit` 或 `memory_ceiling_mb` 中定义的预算被超出时发生什么。

---

### 值意图

| 值 | 行为 |
|-------|----------|
| `warn` | 默认。profile 运行将违规标记为发现。CI 记录它们但不失败。`/gate-check` 将它们作为关注点呈现，而非阻塞项。 |
| `block` | profile 失败阻塞 CI。`/gate-check` 将违规视为 FAIL 裁决（从 Polish 阶段起）。 |
| `off` | 性能预算仅信息性——无 profile 运行受门控，无发现呈现。 |

---

## project.stage

**控制：** 当前开发阶段——决定 gate-check 校验什么以及预期存在哪些产物
**值：** `Concept` | `Systems Design` | `Technical Setup` | `Pre-Production` | `Production` | `Polish` | `Release`
**默认：** `Concept`
**设置者：** `/gate-check` 在 PASS 时，或在用户显式接受的 CONCERNS 时（接受的风险被记录）；FAIL 从不推进它——绝不手动设置
**读取者：** `gate-check`、`project-stage-detect`、`next-step`、`day-one-patch`、`team-release`、`launch-checklist`、`release-checklist`、`map-systems`、`team-qa`、`adopt`

> **阶段数：** 本文档使用 gate-check 实现的 7 阶段现实：
> `Concept | Systems Design | Technical Setup | Pre-Production | Production | Polish | Release`

> **这是项目属性，不是模式。** 它记录项目在其生命周期中的位置。只有 `/start`（在入职时）和 `/gate-check` 写入它——`/gate-check` 在 PASS 裁决且用户确认时，或在 CONCERNS 裁决且用户显式接受其风险时（它们被记录）；FAIL 从不推进它。绝不在会话中途手动写入它，除非纠正错误的自动检测。

> **旧版回退 + 双写。** 阶段首先从 `project.yaml` 中的 `project.stage` 读取，然后旧版 `production/stage.txt`，然后产物自动检测。当 `/gate-check` 推进阶段时，它双写 `project.yaml` 和 `production/stage.txt`，因此尚未迁移的钩子仍能正确解析。`/start` 也双写初始阶段。旧版 `.txt` 文件在 `.claude/scripts/migrate-v1-config.sh --finalize` 时退役。

---

### 阶段推进与门要求

每一行是从该阶段推进必须通过的门。

| 从阶段 | 通过所需的关键产物 | gate-check 写入 |
|------------|-------------------------------|-------------------|
| **Concept** | `game-concept.md`、设计支柱、Visual Identity Anchor | `Systems Design` |
| **Systems Design** | `systems-index.md`、所有 MVP GDD 已审查、跨 GDD 一致性检查 | `Technical Setup` |
| **Technical Setup** | 引擎已配置、art bible 第 1–4 章节（在 `standard` 时，仅当存在视觉故事）、3+ ADR、架构文档、可追溯性索引、测试框架、无障碍和交互模式文档 | `Pre-Production` |
| **Pre-Production** | epics 已定义、首个冲刺计划、UX 规格、control manifest（推荐 Vertical Slice，非必需） | `Production` |
| **Production** | 核心机制已实现、主路径可玩、smoke 检查通过、QA 签核 | `Polish` |
| **Polish** | 所有功能完成、内容完成、本地化、安全审计、无未解决的 S1–S3 bug | `Release` |

门按 `modes.workflow` 调整——见 `modes.workflow` 章节了解 `standard` 和 `minimal` 级别要求什么。

---

### 受影响的技能

| 技能 | 如何使用阶段 |
|-------|------------------|
| **gate-check** | 读取当前阶段以确定校验哪个门。在 PASS 时写入下一阶段，或在用户显式接受的 CONCERNS 时。 |
| **project-stage-detect** | 首先读取 `project.stage`——如果已设置，将其用作权威。仅当缺失时才回退到启发式检测。 |
| **help** | 使用阶段确定“你在流水线中的位置”并呈现正确的下一步。 |
| **sprint-status** | 在状态摘要中显示当前阶段。 |
| **day-one-patch** | 仅当阶段是 `Release` 或 `Polish` 时继续；否则说明尚不合适。 |
| **team-release** | 除非阶段是 `Release`，否则在 Phase 1 之前停止（“先运行 `/gate-check release`”）；继续需要显式覆盖，记录在 go/no-go 记录和报告中。从不写入阶段。 |

---

## project.goal

**控制：** 这个人想从游戏中得到什么：jam 参赛作品、用来学习的东西、爱好、作品集作品，还是用来卖的游戏
**值：** `jam` | `learn` | `hobby` | `portfolio` | `sell` | `early_access` | `publisher` | `mobile` | `other`
**默认：** 无。没有值的读取者从该人的话语中猜测，否则为 `hobby`
**设置者：** `/start`，它从该人的回答中猜测，在假设卡上显示供其更改，且仅在 `Save them` 时写入；`/project-settings`；`/cut`，仅当该人在其屏幕上更改目标时
**读取者：** `prototype`（一次性卡片的 Your goal 行，以及当参考游戏的名称或美术会随销售目标一起发布时交接的说明）；`cut`（`sell`、`early_access` 和 `publisher` 会被询问目标日期并提供冻结日期；其他目标不获得日期）

> **项目属性，不是模式。** 它不改变任何门或任何必需产物。它从不作为自己的问题被询问：`/start` 在卡片上显示其猜测，而没有该键的项目照常工作。

---

## project.kind

> ### 保留——未实现
>
> **没有技能或钩子读取此设置。设置它没有效果。** 下面的一切描述的是预期设计，而非当前行为。
>
> 此文件之外没有任何引用。

**控制：** 这是什么类型的项目——路由技能子集
**值：** `game` | `tool` | `engine` | `mod` | `library`
**默认：** `game`
**设置者：** 无
**读取者：** 无（下表是未构建的设计）

---

### 值意图

| 值 | 含义 | 什么被停用 |
|-------|---------|-------------------|
| `game` | 默认。完整 Claude Code Game Studios 框架适用。 | 无 |
| `tool` | 开发者工具，不是游戏 | 跳过 art bible、叙事、关卡设计、playtest |
| `engine` | 游戏之下的自定义引擎或库 | 完全跳过游戏特定关注点（叙事、美术、playtest） |
| `mod` | 现有游戏的 mod | 跳过引擎设置；假设父引擎；缩减架构范围 |
| `library` | 可复用库 | 强调测试 + API 设计；设计文档更轻；无资产流水线 |

---

### 受影响的技能

| 技能 | game | tool | engine | mod | library |
|-------|------|------|--------|-----|---------|
| **brainstorm** | 完整游戏概念输出 | 工具概念输出（用户、问题、解决方案） | 引擎概念（目标用例、范围） | Mod 概念（什么改变） | 库概念（API 表面、目标消费者） |
| **art-bible** | 在适当的 workflow 级别必需 | 跳过 | 跳过 | 可选（取决于视觉范围） | 跳过 |
| **map-systems** | 完整游戏系统分解 | 工具子系统 | 引擎子系统 | 修改系统映射 | 库模块映射 |
| **playtest-report** | 在适当阶段必需 | 跳过或替换为用户测试 | 跳过 | 必需（兼容性测试） | 跳过或替换为 API 使用测试 |
| **setup-engine** | 游戏引擎设置 | 跳过或替换为构建工具设置 | 自指——引擎就是项目 | 假设父引擎 | 跳过或替换为库脚手架 |

---

## engine.code_root

**控制：** 存放游戏代码的文件夹，当它不是引擎的通常文件夹时（Godot `src/`、Unity `Assets/`、Unreal `Source/`、Web `src/`；引擎表，`.claude/engines/engines.tsv`）
**值：** 相对于项目根的文件夹路径，带 `/`，例如 `scripts` 或 `Source/MyGame`；`.` 表示项目根本身（扁平网页游戏）
**默认：** 未设置——引擎的文件夹（`.claude/docs/code-root-resolution.md`）
**设置者：** 手动，或 `/project-settings engine.code_root=<folder>`。仅 `project.yaml`：像每个 `engine.*` 键一样，它由团队共享，绝不从 `project.local.yaml` 读取
**读取者：** `yaml-helper.sh` 中的 `resolve_code_root`（因此 `validate-commit.sh`、`detect-gaps.sh`、`session-start.sh`、`statusline.sh`）和 `project-state.sh`（因此 `code-markers.sh` 以及读取其 `code_root` 行的技能）

无法使用的值——不存在该文件夹、磁盘上大小写不同、`..`、绝对路径，或框架文件夹（`.claude`、`.git`、`production`、`design`、`docs`、`tests`、`studio-tests`、`prototypes`）——使代码根**无效**，且每个代码检查报告 NOT ASSESSED 并说明原因。它从不回退到引擎的文件夹：一个读作 `src/` 的拼写错误否则会扫描不到任何东西并看起来干净。

---

## engine.test_root

**控制：** 存放测试的文件夹，当它不是引擎的通常文件夹时（Godot 和 Web `tests/`、Unity `Assets/Tests/`、Unreal `Source/<Module>/Private/Tests/`；引擎表，`.claude/engines/engines.tsv`）
**值：** 相对于项目根的文件夹路径，带 `/`，例如 `spec`；对于测试与代码并排的项目，为代码根本身
**默认：** 未设置——引擎的行决定
**设置者：** 手动，或 `/project-settings engine.test_root=<folder>`。仅 `project.yaml`，像每个 `engine.*` 键一样
**读取者：** `yaml-helper.sh` 中的 `resolve_test_root`，通过 `resolve_config` 的 `engine_row` 行

检查与 `engine.code_root` 相同，除了它可以命名 `tests`：坏值是**无效**的并说明原因，且从不回退到引擎的文件夹。

---

## engine.name 和 specialists

**控制：** 代码实现、审查和架构校验时路由到哪些引擎特定专家 agent
**值：** `Godot` | `Unity` | `Unreal` | `Web`（带大写：检查区分大小写，因此 `web` 读作未设置）
**默认：** `[UNSET]`——必须通过 `/setup-engine` 配置
**设置者：** `/setup-engine`；`/prototype` 的 grow 步骤（One-shot 5）在未设置时写入 `Web` 和 `engine.version`，且从不更改已设置的值
**读取者：** `dev-story`、`code-review`、`architecture-decision`、`create-architecture`、`team-combat`、`team-ui`、`team-audio`

> **当前存储在 `technical-preferences.md` 中**，而非 `project.yaml`。YAML 扩展后，`engine.name` 和专家路由表移到 `project.yaml specialists` 块。技能行为不变——只有源文件改变。

> **这是项目属性，不是模式。** 引擎选择驱动专家路由，就像 `platform.multiplayer` 驱动网络路由——技能响应关于项目的事实，而非流程偏好。

---

### 按引擎的专家路由

| 引擎 | 语言/代码专家 | 着色器专家 | UI 专家 | 额外专家 |
|--------|--------------------------|-------------------|---------------|----------------------|
| **Godot** | `godot-gdscript-specialist`（GDScript）或 `godot-csharp-specialist`（C#）——由 `engine.language` 驱动 | `godot-shader-specialist` | `godot-specialist` | `godot-gdextension-specialist` |
| **Unity** | `unity-specialist` | `unity-shader-specialist` | `unity-ui-specialist` | `unity-addressables-specialist`、`unity-dots-specialist` |
| **Unreal** | `unreal-specialist` | `unreal-specialist` | `ue-umg-specialist` | `ue-gas-specialist`、`ue-blueprint-specialist`、`ue-replication-specialist` |
| **Web** | `lead-programmer`（无 web 专家 agent；引擎检查针对 `docs/engine-reference/web/`） | `lead-programmer` | `lead-programmer` | 无 |
| **[UNSET]** | 不生成专家——发出警告 | 不生成专家 | 不生成专家 | 无 |

---

### 受影响的技能

| 技能 | 如何使用 engine.name |
|-------|------------------------|
| **dev-story** | 将代码故事路由到程序员 agent，然后将更改的文件交给语言专家（未设置时为通用引擎专家）进行引擎 API 检查。 |
| **code-review** | 用配置的代码、着色器和 UI 专家的视角块为正在审查的文件类型向其一个引擎助手提供简报。 |
| **architecture-decision** | 编写前加载 `docs/engine-reference/[engine]/VERSION.md`。生成引擎专家以校验 ADR 的 API 正确性和截止后兼容性。 |
| **create-architecture** | 根据引擎选择在架构文档中包含引擎特定约束和模式。 |
| **team-combat / team-ui / team-audio** | 生成其流水线命名的引擎专家：team-combat 主引擎专家（从 `team.size: small` 起），team-ui 引擎 UI 专家（`specialists.ui`，在 `studio` 时），team-audio 主引擎专家（在 `studio` 时）。其他六个 `team-*` 技能不生成任何。 |

---

## commands

> **自运行并观察步骤起生效。** 此块在 v1.1 的大部分时间里是保留的——由 `/setup-engine` 写入，
> 无任何东西读取。随着解析检查和 smoke 门落地，`test`、`smoke` 和 `build` 获得了读取者；
> `run` 最后获得其读取者，当 `/dev-story` Phase 6 步骤 4 开始启动游戏以查看它时。
> 底部的按技能表现在是当前行为，而非意图。`validate-push.sh` 曾被列为读取者，但从来不是。

**控制：** 用于构建、测试、运行和 smoke 测试项目的显式 shell 命令
**值：** 字符串——shell 可执行命令
**默认：** `[UNSET]`——由 `/setup-engine` 用引擎典型默认值填充
**设置者：** `/setup-engine`、`/project-settings`
**写入者：** `/setup-engine`、`/project-settings`。**读取者：** `test`——`/smoke-check`、`/hotfix`（缩小到受影响的套件）、`/bug-report`（验证模式，缩小到受影响的套件）、`/day-one-patch`（定向修复，以及当设置时更广泛的回归——未设置时为 NOT ASSESSED）、`/dev-story`（Godot 解析检查可执行文件解析）、`/test-setup`（Unreal 上的 `<Project>.` 过滤器根）、`project-coherence.sh`；`smoke`——`/dev-story`（Unity 解析检查）、`/smoke-check`（当测试为 WAIVED 时的构建检查）；`build`——`/smoke-check`（当测试为 WAIVED 且 `smoke` 未设置时的构建检查）、`project-coherence.sh`；`run`——`/dev-story`（Phase 6 步骤 4，运行并观察步骤）。`/launch-checklist` 和 `/regression-suite` 命名这些命令但不运行它们。
  *（由 grep 派生。基于助手的读取不会显示，因此将此列表视为已验证的下限，而非上限。）*

**优先级链：** `project.yaml` 中的 `commands.*` → 引擎典型默认值 → 无可用命令

> **为什么显式：** 没有此块，Claude Code Game Studios 必须猜测调用项目的引擎典型约定。按项目显式更好——覆盖项目自定义构建的情况（例如，一个 Godot 项目使用 gdunit4 进行测试，但使用自定义导出脚本进行构建）。

---

### 字段

每个命令可以是简单字符串（在所有操作系统上使用）或感知操作系统的映射：

**简单形式**（一个命令，在每个操作系统上使用）：
```yaml
commands:
  build: "godot --headless --export-debug '<PRESET>'"   # ask; see the note below
  test:  "godot --headless -s -d --remote-debug tcp://127.0.0.1:0 res://addons/gdUnit4/bin/GdUnitCmdTool.gd -a res://tests --ignoreHeadlessMode"
  run:   "godot --path . --windowed --resolution 1280x720"
  smoke: "godot --headless --quit-after 5"
```

注意 `build` 是简单形式最不适合的一行：导出预设命名一个*平台*，因此单个构建字符串仅对构建一个平台的项目可移植。其他三行真正与操作系统无关。

**感知操作系统的形式**（每个操作系统不同命令）：
```yaml
commands:
  build:
    default: "godot --headless --export-debug 'Linux/X11'"
    windows: "godot.exe --headless --export-debug 'Windows Desktop'"
    macos:   "godot --headless --export-debug 'macOS'"
  test:
    default: "godot --headless -s -d --remote-debug tcp://127.0.0.1:0 res://addons/gdUnit4/bin/GdUnitCmdTool.gd -a res://tests --ignoreHeadlessMode"
  run:
    default: "godot --path . --windowed --resolution 1280x720"
  smoke:
    default: "godot --headless --quit-after 5"
```

**解析规则：** 如果值是字符串，在任何操作系统上按原样使用。如果值是映射，技能/钩子读取当前操作系统并挑选匹配的键（`linux`、`windows`、`macos`）。如果没有操作系统特定的键匹配，回退到 `default`。

这解决了 Windows/Linux/macOS 路径和二进制名称差异，而不破坏白名单（commands 保持锁定在 project.yaml——操作系统特定的键在锁定文件内，而非本地覆盖）。

| 字段 | 目的 |
|-------|---------|
| `build` | 用于 CI 或发布的完整项目构建。`/smoke-check` 仅在 `commands.smoke` 未设置时将其作为 WAIVED 路径构建检查运行；`project-coherence.sh`（`/smoke-check` 首先运行它）检查它命名的导出预设，且 `/launch-checklist` 只询问构建是否产生有效产物。 |
| `test` | 运行完整测试套件。由 `/smoke-check` 运行，并由 `/hotfix`、`/bug-report`（验证模式）和 `/day-one-patch` 缩小到受影响的套件运行；`project-coherence.sh` 检查它命名的运行器。`/regression-suite` **不**运行它。 |
| `run` | 以固定分辨率窗口化启动**游戏**——不是编辑器。由 `/dev-story` Phase 6 步骤 4 用于观察功能并保留截图；见 `.claude/docs/run-and-observe.md` 了解追加到它的按引擎捕获标志。 |
| `smoke` | 最小“它能启动吗？”检查。由 `/dev-story` 作为 Unity 解析检查（Phase 6 步骤 2）运行，并由 `/smoke-check` 在 `qa.level: minimal` 豁免测试时作为构建检查运行。 |

---

### 引擎默认值

当 `/setup-engine` 运行时，它根据引擎选择填充 `commands`——除了 **build** 行，它必须**询问**。构建产物由项目定义的字符串命名（Godot 导出预设、Unity 构建目标），此仓库中没有引擎参考能提供它。见 `/setup-engine` §“The Godot `build` row must not hardcode `'Linux/X11'`”。

| 引擎 | build | test | run | smoke |
|--------|-------|------|-----|-------|
| Godot | `godot --headless --export-debug '<PRESET>'` | `godot --headless -s -d --remote-debug tcp://127.0.0.1:0 res://addons/gdUnit4/bin/GdUnitCmdTool.gd -a res://tests --ignoreHeadlessMode` | `godot --path . --windowed --resolution 1280x720` | `godot --headless --quit-after 5` |
| Unity | `"<Unity editor>" -batchmode -quit -projectPath . -buildTarget <TARGET> -build<PLATFORM>Player Builds/<Target>/<Game>.exe` | `"<Unity editor>" -batchmode -runTests -projectPath . -testPlatform EditMode -testResults test-results/editmode.xml` | `Builds/<Target>/<Game>.exe -screen-width 1280 -screen-height 720 -screen-fullscreen 0` | `"<Unity editor>" -batchmode -quit -projectPath . -logFile -` |
| Unreal | `"<UE root>/Engine/Binaries/DotNET/AutomationTool/AutomationTool.exe" BuildCookRun -project="$(pwd -W 2>/dev/null || pwd)/<project>.uproject" -platform=Win64 -build -cook` (confirm per project) | `"<UE root>/Engine/Binaries/Win64/UnrealEditor-Cmd.exe" "$(pwd -W 2>/dev/null || pwd)/<project>.uproject" -ExecCmds="Automation RunTests <project>.; Quit" -unattended -nullrhi -stdout -FullStdOutLogOutput` | `"<UE root>/Engine/Binaries/Win64/UnrealEditor.exe" "$(pwd -W 2>/dev/null || pwd)/<project>.uproject" -game -windowed -ResX=1280 -ResY=720` | `"<UE root>/Engine/Binaries/Win64/UnrealEditor-Cmd.exe" "$(pwd -W 2>/dev/null || pwd)/<project>.uproject" -game -nullrhi -unattended -stdout -ExecCmds="Quit"` |

Unreal 行是 Windows 的。`/setup-engine` 在 Linux 上写入 Linux 块（`Engine/Build/BatchFiles/RunUAT.sh`、`Engine/Binaries/Linux/UnrealEditor`），在 macOS 上只写 `build`，将 `test`、`run` 和 `smoke` 留为未设置，并在 `project.yaml` 中加注释请你通过 `/project-settings` 设置它们——见 `docs/engine-reference/unreal/current-best-practices.md`，“Command Line”。

> **`<PRESET>` 和 `<TARGET>` 是占位符，不是要复制的值。** Godot 导出预设是操作者输入到 `export_presets.cfg` 的任何字符串；随附的默认值是按平台的（`Windows Desktop`、`macOS`、`Web`、`Linux/X11`）。复制一个你没有的预设名会给你一个以 `Unknown export preset` 失败的构建命令；复制一个你*有*但并非本意的预设名会给你一个成功并构建错误平台的命令。第二个是危险的。如果尚无预设——很常见，因为 `/setup-engine` 通常在项目有任何预设之前运行——写 `[TO BE CONFIGURED]` 而不是猜测名称。

用户按需通过 `/project-settings commands.<field>=<value>` 或直接编辑 `project.yaml` 按项目覆盖。

---

### 受影响的技能

| 技能 | 如何使用 `commands` |
|-------|------------------------|
| **smoke-check** | 运行 `commands.test`，或未设置时引擎的默认值；在 Unreal 上它先构建编辑器目标。QA 交接的关键路径。 |
| **launch-checklist** | 发出一个检查清单**项**，询问构建是否产生有效产物。它**不**运行 `commands.build`；验证是人工步骤。 |
| **validate-push.sh** | **不**读取 `commands.*`。它对推送到受保护分支（`main`/`master`/`release/*`）发出警告，且不运行任何构建或 smoke 命令——其中的阻塞路径被注释掉，因此它从不使推送失败。 |
| **dev-story** | Phase 6 步骤 2 是解析检查：Godot 上 `.claude/scripts/godot-parse-check.gd`，Unity 上 `commands.smoke`，Unreal 上编辑器目标构建。Phase 6 步骤 4 运行 `commands.run`——窗口化游戏启动——以观察功能并保留截图（`.claude/docs/run-and-observe.md`）。 |
| **regression-suite** | 通过 **glob 测试文件名**映射覆盖。它**不**调用 `commands.test`，因此这里的覆盖意味着“存在测试文件”，绝不是“测试通过”。 |

---

## naming

**控制：** 项目的代码命名约定
**值：** 见下方字段列表
**默认：** 引擎特定（由 `/setup-engine` 自动填充）
**设置者：** `/setup-engine`、`/project-settings`
**读取者：** `/adopt`、`/architecture-review`、`/asset-spec`、`/create-architecture`、`/create-control-manifest`、`/dev-story`、`/vertical-slice`——每个从 `project.yaml` 读取 `naming.*` 并将约定送入简报、清单或规格。**不是 `/code-review`，也不是 `validate-commit.sh`**。
  *（读取者列表由 grep 派生，因此将其视为已验证的下限而非上限——通过助手读取值的技能不会显示。）*

> **这些约定是指导，不是门。** 它们通过被传入简报、清单和规格到达你的项目，供编写代码的人使用。没有任何东西检查结果：`/code-review` 不针对它们校验文件，`validate-commit.sh` 不对违规发出警告——两者都不包含任何命名逻辑。如果你需要执行，必须添加它。
>
> **资产文件名。** 当 Godot 的 `assets/` 下的文件名称中有大写字母、空格或连字符时，`validate-assets.sh` 发出警告（它期望小写加下划线），且它不接受配置输入。`/asset-spec` 根据 `naming.*` 指定资产名称。Unity 的 `Assets/` 和 Unreal 的 `Content/` 不做命名检查：那些引擎以 PascalCase 命名资产。在 Godot-C# 上，`/setup-engine` 设置 `naming.files: PascalCase`，钩子会对完全按 `/asset-spec` 指定的资产发出警告。`naming.files` 按其自身示例（`PlayerController.cs`）描述**源**文件，且没有键管辖资产文件名，因此在那里将钩子的命名警告视为咨询性。

> **从 `technical-preferences.md` 移来**，该文件正在被删除。命名约定是项目上每个人共享的项目级事实，因此它们属于 `project.yaml`，与其余结构化配置并列。

---

### 字段

| 字段 | 值 | Godot 默认 | Unity 默认 | Unreal 默认 | Web 默认 |
|-------|--------|---------------|---------------|----------------|-------------|
| `classes` | `PascalCase` \| `snake_case` \| `camelCase` | PascalCase | PascalCase | PascalCase | PascalCase |
| `variables` | `snake_case` \| `camelCase` | snake_case | camelCase | camelCase | camelCase |
| `constants` | `SCREAMING_SNAKE` \| `PascalCase` | SCREAMING_SNAKE | SCREAMING_SNAKE | SCREAMING_SNAKE | SCREAMING_SNAKE |
| `signals`（Godot）/ `events`（Unity、Unreal） | `past_tense` \| `on_event_name` | past_tense | on_event_name | OnEventName | on_event_name |
| `files` | `snake_case` \| `PascalCase` \| `kebab-case` | snake_case | PascalCase | PascalCase | kebab-case |
| `scenes` / `prefabs` | `snake_case` \| `PascalCase` | snake_case | PascalCase | PascalCase | snake_case |

> **`signals` 与 `events`：** Godot 原生使用信号；Unity 使用 C# 事件或 UnityEvents；Unreal 使用委托和动态多播。该字段在 project.yaml 中保持命名为 `signals` 以跨引擎一致——无论引擎如何，都解释为“类事件回调”。

---

### 受影响的技能

| 技能 | 如何使用命名 |
|-------|--------------------|
| **dev-story** | 将命名约定作为实现上下文的一部分传递给程序员子 agent |
| **create-control-manifest** | 将约定作为清单行发出（classes、variables、signals/events、files、constants） |
| **asset-spec** | 按配置的约定指定资产命名 |
| **create-architecture** / **architecture-review** | 与 `performance.*` 一起作为项目配置读取 |
| **vertical-slice** / **adopt** | 作为项目配置读取；`/adopt` 以 MEDIUM 严重度审计合规性 |

没有技能或钩子*针对*这些约定校验代码——见上方说明。

---

## features.session_state

**控制：** harness 是否运行完整会话跟踪流水线（钩子、日志文件、`active.md` 检查点），还是依赖骨架优先的输出文件进行恢复
**值：** `off` | `on`
**默认：** `on`
**设置者：** `/project-settings`
**读取者：** 五个钩子——`session-start.sh`（仅其恢复预览）、`pre-compact.sh`、`session-stop.sh`、`log-agent.sh` 和 `log-agent-stop.sh`。没有技能读取它，`statusline.sh` 也不读取。

> **`on` 是推荐设置。** 长格式技能预先写入自描述的骨架文件，这本身就覆盖了大部分任务中途恢复；会话流水线增加会话启动时的检查点预览、会话归档和子 agent 计数。仅为了节省该预览的 token 才将其设为 `off`。

> **优先级链：** `project.local.yaml` 中的 `features.session_state` → `project.yaml` → 硬编码默认值 **`on`**。钩子通过 `yaml-helper.sh` 中的 `session_state_enabled()` 读取它，并在 `off` 时提前退出。技能不读取它：`/dev-story` 和 `/story-done` 无论其值如何都更新 `active.md` 中的检查点。

> **默认是 `on`，有意为之。** `.claude/docs/context-management.md` 告诉你依赖 `production/session-state/active.md` 作为崩溃恢复检查点，因此默认关闭它会悄悄拿走恢复、会话归档和子 agent 计数。`off` 节省的——检查点预览，每次会话启动最多约 750 token——是显式选择退出（`/project-settings features.session_state=off`），绝不是静默默认。

> **`session-start.sh` 是按块门控的，不是顶部。** 它的冲刺、里程碑和 git 上下文不是会话状态流水线的一部分；只有 `active.md` 恢复预览受门控。它的检查也是失败开放的——该钩子有条件地 source `yaml-helper.sh`，未定义的函数为假值，这会不可见地抑制恢复检查点。

---

### 值意图

| 值 | 意图 |
|-------|--------|
| `off` | 通过骨架优先输出文件恢复。长格式技能在开始前写入完整骨架（所有章节标题、空正文）。如果上下文清除或压缩，agent 读取骨架 + 相关文档并恢复。五个会话状态钩子什么都不做，因此无日志；技能仍更新 `active.md` 中的检查点，但会话启动不显示它。每次会话启动最多节省约 750 token。 |
| `on` | 完整会话跟踪。会话停止归档、压缩日志和 agent 审计日志全部活跃。每次会话启动添加检查点预览，上限 25 行或 3,000 字符（最多约 750 token）。压缩钩子记录到磁盘，不向 Claude 的上下文添加任何内容。 |

---

### 钩子行为

> **实现说明：** 功能标志检查位于每个钩子脚本内部，而非 harness 级别。每个感知会话状态的钩子在其顶部调用 `yaml-helper.sh` 中的 `session_state_enabled()`（对 `project.local.yaml` 然后 `project.yaml` 的 awk 读取），如果值为 `off` 则静默退出无输出——除了 `session-start.sh`，它只跳过其恢复预览。这确保 harness 始终触发钩子——由钩子决定是否行动。

| 钩子 | session_state: off | session_state: on |
|------|--------------------|-------------------|
| **session-start.sh** | 正常运行（git/冲刺上下文）——跳过 `active.md` 检查点预览 | 完整运行，包括 `active.md` 检查点预览 |
| **detect-gaps.sh** | 不变运行——缺口检测独立于会话状态 | 不变运行 |
| **pre-compact.sh** | 空操作——静默退出（无压缩日志追加） | 向 `compaction-log.txt` 追加一行且不打印任何内容（PreCompact 输出从不到达 Claude；`session-start.sh` 恢复上下文） |
| **session-stop.sh** | 空操作——静默退出 | 当 `active.md` 已更改时将其归档到 `session-log.md`，追加提交和未提交文件名，将生成计数写入 `session-cost.md`；不打印任何内容 |
| **log-agent.sh** | 空操作——静默退出 | 追加到 agent-audit.log |
| **log-agent-stop.sh** | 空操作——静默退出 | 追加到 agent-audit.log |

---

### 按模式的文件存在性

| 文件 | session_state: off | session_state: on |
|------|--------------------|-------------------|
| `production/session-state/active.md` | 仍由技能写入；会话启动不显示它 | 由技能写入；会话启动显示其检查点 |
| `production/session-logs/session-log.md` | 不写入 | 每个会话 `active.md` 的仅追加归档 |
| `production/session-logs/compaction-log.txt` | 不写入 | 压缩事件的仅追加时间戳日志 |
| `production/session-logs/agent-audit.log` | 不写入 | agent 生成/完成事件的仅追加日志 |

---

### 骨架优先模式（session_state: off 恢复机制）

长格式技能必须将骨架文件作为其第一个动作写入——在任何章节讨论开始之前。骨架包含所有章节标题、空正文，以及每章节的 `<!-- STATUS: incomplete -->` 标记。

```markdown
# Combat System — GDD

## Overview
<!-- STATUS: incomplete -->

## Player Fantasy
<!-- STATUS: incomplete -->

## Detailed Rules
<!-- STATUS: incomplete -->
...
```

随着每个章节被批准并写入，标记变为 `<!-- STATUS: done -->`。恢复时（在 /clear 或压缩之后），agent 读取骨架，识别哪些章节是 `done` 与 `incomplete`，读取相关 ADR 和系统索引，并在第一个 `incomplete` 章节恢复。无需 `active.md`。

**要求实现骨架优先的技能：**

| 技能 | 输出文件 | 骨架写入时机 |
|-------|-------------|----------------------|
| **design-system** | `design/gdd/[system].md` | Phase 1（章节讨论）之前 |
| **art-bible** | `design/art/art-bible.md` | 从 `.claude/docs/templates/art-bible.md`，在询问之后，当第 1 章节被批准时 |
| **create-architecture** | `docs/architecture/architecture.md` | 非骨架优先：在 Phase 7 询问之后一次性写入（现有文档就地更新） |
| **ux-design** | `design/ux/[screen].md` | 屏幕讨论之前 |
| **create-stories** | `production/epics/[epic-slug]/story-NNN-[slug].md` | 非骨架优先：在 Step 6 写入，在询问命名每个文件之后 |
| **create-epics** | `production/epics/[epic-slug]/EPIC.md` | 非骨架优先：在其按 epic 的“May I write `production/epics/[epic-slug]/EPIC.md` and add its row to `production/epics/index.md`”询问之后写入 |
| **map-systems** | `design/gdd/systems-index.md` | 系统枚举之前 |
| **brainstorm** | `design/gdd/game-concept.md`（`standard`/`full`）· `design/game-brief.md`（`minimal`） | 概念讨论之前 |

> **关于 agent 的说明：** `world-builder` 和 `narrative-director` 是 agent，不是可调用技能——它们没有 SKILL.md 文件。这些 agent 的长格式输出通过上述技能（design-system、art-bible 等）产生，这些技能负责骨架优先执行。

---

### 状态行行为

> **阶段检测始终独立于会话状态。** `statusline.sh` 无论 `session_state` 值如何都从 `project.yaml` 的 `project.stage` 或产物启发式自动检测阶段，面包屑也是如此：`statusline.sh` 从不读取 `session_state`。（在 `workflow: minimal` 时，状态行显示故事计数而非阶段。）

| 功能 | session_state: off | session_state: on |
|---------|--------------------|-------------------|
| 上下文 % 显示 | 始终显示 | 始终显示 |
| 模型显示 | 始终显示 | 始终显示 |
| 阶段显示 | 来自 project.yaml 或启发式——除了在 `workflow: minimal` 时，`Minimal · <done>/<total> stories`（或在任何故事存在之前 `Minimal · brief`）替换它 | 同上 |
| Epic/Feature/Task 面包屑 | 从 `active.md` 中的 `<!-- STATUS -->` 块解析（不受门控） | 从 `active.md` 中的 `<!-- STATUS -->` 块解析 |

---

### 受影响的技能

技能以两种方式与会话状态交互：**推断**（读取 `active.md` 以解析缺失参数）和**提取**（完成工作后追加 SESSION EXTRACT 块）。两者都不受门控：没有技能读取 `session_state`，因此无论其值如何两者都发生。

#### 推断——读取 `active.md` 以填充缺失参数的技能

当 `active.md` 没有可推断的内容时，这些技能必须显式接收参数。如果无参数调用，它们应提示用户而不是静默失败。

| 技能 | 从 `active.md` 推断什么 | 找不到时的回退 |
|-------|----------------------------------|---------------------|
| **dev-story** | 活跃故事路径（当未给参数时） | 提示用户故事路径 |
| **story-done** | 进行中的故事路径（当未给参数时） | 提示用户故事路径 |
| **team-release** | 目标版本（当未给参数时） | 提示用户版本 |
| **team-qa** | 活跃冲刺（当未给参数时） | 提示用户冲刺文件 |
| **help** | 当前任务和 STATUS 块用于上下文感知建议 | 无会话上下文响应——仅从冲刺/epics 呈现下一步 |

#### 提取——将会话状态写入 active.md 的技能

这些技能在完成工作后写入结构化块，无论 `session_state` 是什么。`/dev-story` 和 `/story-done` 覆盖 `<!-- CHECKPOINT -->` 块；其他追加 SESSION EXTRACT。

| 技能 | 写入 active.md 的内容 |
|-------|-----------------------------|
| **dev-story** | 检查点：故事路径、下一步、阻塞项、更改的文件、运行结果 |
| **story-done** | 检查点：裁决、故事路径、下一个故事、技术债务计数 |
| **architecture-review** | 裁决、TR 覆盖计数、新 TR-ID、GDD 标记、ADR 缺口、报告路径 |
| **prototype** | 原型范围、当前阶段、关键决策 |
| **vertical-slice** | 切片概念、当前阶段、阻塞项 |
| **team-qa** | QA 阶段评论、阻塞问题 |
| **map-systems** | 任务记录：已枚举系统、当前阶段 |

---

### Token 成本摘要

| 场景 | session_state: off | session_state: on |
|----------|--------------------|-------------------|
| 每次会话启动 | 约 500 token（仅 git/冲刺上下文） | 约 500–1,250 token（+ 检查点预览，最多约 750） |
| 每次压缩事件 | 0（压缩钩子输出从不到达 Claude） | 0（仅记录到磁盘） |
| 每次会话结束 | 0 | 仅文件 I/O（无对话 token） |
| /clear 后恢复 | 读取骨架 + 2–3 份文档（约 1,000–3,000 token） | 读取 `active.md`（约 200–500 token） |

> **注意：** `off` 的恢复成本（读取骨架 + 文档）仅在确实需要恢复时支付。`on` 的会话启动成本每次会话都支付，无论是否需要恢复。

---

## features.token_budget_warn_at

> ### 保留——未实现
>
> **没有技能或钩子读取此设置。设置它没有效果。** 下面的一切描述的是预期设计，而非当前行为。
>
> 设置时不会检查该值，也没有任何东西读取它。
> 任何阈值都不会发出警告。

**控制：** 会话警告触发的上下文使用阈值
**值：** 0.0 到 1.0 之间的浮点数
**默认：** `0.7`（70% 时警告）
**设置者：** `/project-settings`
**读取者：** 尚无（预期读取者：`session-start.sh`、`statusline.sh`）

**优先级链：** `project.yaml` 中的 `features.token_budget_warn_at` → 硬编码默认值 `0.7`

> 当会话上下文使用超过阈值时呈现警告。帮助注重成本的用户在失控会话之前执行 `/clear`。设为 `1.0` 以禁用。

---

### 行为

| 阈值 | 触发什么 |
|-----------|-----------|
| 低于 `warn_at` | 无警告 |
| 等于或高于 `warn_at` | `statusline.sh` 以黄色显示上下文使用；下一次会话启动钩子发出单行说明：*“上次会话达到 [X]% 上下文——如果继续工作请考虑 /clear。”* |
| 90%+ | 无论 `warn_at` 值如何，黄色变为红色 |

---

## features.read_guard

**控制：** 是否拒绝大型设计文档的整文件 Read
**值：** `on` | `off`；`true` 和 `false` 也可用
**默认：** `on`
**设置者：** `/project-settings`
**读取者：** `validate-read.sh`（PreToolUse Read），通过 `.claude/scripts/read-guard.sh check`

> **优先级链：** `project.local.yaml` 中的 `features.read_guard` → `project.yaml` → 默认 **`on`**。

对 `design/`、`docs/architecture/` 或 `production/session-state/` 下超过 `features.read_guard_kb` 的文件进行无 offset 且无 limit 的 Read 会被拒绝。拒绝会列出文档的标题及其行号，因此下一次调用用 offset 和 limit 读取一个章节。范围读取始终通过，因此没有技能会被守卫卡住；图像和 PDF 从不检查。它阻塞而非警告，因为警告会让整个读取发生，而读取就是成本。

---

## features.read_guard_kb

**控制：** `features.read_guard` 拒绝整文件读取的大小阈值
**值：** 整数 KB（1 KB = 1,024 字节）
**默认：** `40`
**设置者：** `/project-settings`
**读取者：** `validate-read.sh`，通过 `.claude/scripts/read-guard.sh check`

> **优先级链：** `project.local.yaml` 中的 `features.read_guard_kb` → `project.yaml` → 默认 **`40`**。不是整数的值被忽略，且 `read-guard.sh check` 在其 `threshold` 行上指出它。

按文件大小，而非行数：token 成本跟随字节，且一行表格可以是 2 KB。40 KB 约 10,000 token，位于每个随附模板之上（最大的是 33 KB）。

---

## updates.check

**控制：** 会话启动是否告诉你 Claude Code Game Studios 有更新的发布
**值：** `true` | `false`
**默认：** `true`
**设置者：** `/project-settings`（`/project-settings --local updates.check=false` 仅为你关闭它）
**读取者：** `session-start.sh`，通过 `update-check.sh`

> 当有更新的发布时，会话启动显示一行：*“更新：Claude Code Game Studios 1.3.1 已发布（此项目为 1.3.0）。更改内容和升级方法：<release page>——要停止此通知：/project-settings --local updates.check=false”*。不下载或更改任何内容；升级仍由你决定（`UPGRADING.md`）。

> **优先级链：** `project.local.yaml` 中的 `updates.check` → `project.yaml` → 默认 **`true`**。不是 `true` 或 `false` 的值被跳过并在会话启动 schema 错误中指名。当设置了 `CI` 环境变量时检查也关闭：那里没人读取会话启动。

---

### 如何检查

- 每天最多一次，后台任务向 GitHub 询问最新发布（`api.github.com/repos/Donchitos/Claude-Code-Game-Studios/releases/latest`）并将答案存储在 `~/.cache/claude-code-game-studios/latest-release`（当设置了 `$XDG_CACHE_HOME` 时在其下）。该文件按用户且在每个项目之外，因此 `git status` 保持干净，且一次检查覆盖机器上的每个项目。
- 会话启动只读取该文件。它不进行网络调用且从不等待；新答案从下一次会话起显示。
- 离线，或既无 `curl` 也无 `wget` 时，它保持沉默。缓存保留最后答案，外加一行 `error=` 说明上次检查失败的原因。
- 从不提供预发布版本。
- 比较的版本是框架自身钩子文件携带的版本，而非 `framework.version`：保留你的 `project.yaml` 的升级会让该数字落后，而该行会宣布你已经拥有的发布。
- 为 `false` 时，不读取任何内容也不请求任何内容。

---

## schema_version

**控制：** 此文件符合哪个版本的 project.yaml schema
**值：** 整数
**默认：** `1`（对于 Claude Code Game Studios v1.1）
**设置者：** `/start`、`/adopt`
**读取者：** 所有解析 project.yaml 的技能和钩子（用于迁移安全）

> 让未来的 Claude Code Game Studios 版本检测并迁移旧的 project.yaml 文件。迁移逻辑将文件中的 `schema_version` 与当前 Claude Code Game Studios 的期望版本比较。如果更新，警告。如果更旧，运行迁移。

---

### 迁移行为

| project.yaml schema_version | 当前 Claude Code Game Studios 期望 | 行为 |
|----------------------------|---------------------|----------|
| 匹配期望 | — | 正常操作 |
| 低于期望 | — | `/adopt` 警告并提供迁移；技能带弃用警告运行 |
| 高于期望 | — | 所有技能警告：“此 project.yaml 由更新的 Claude Code Game Studios 版本创建。某些设置可能被忽略。” |
| 缺失 | — | 视为旧版（v1.1 之前）；下次 `/adopt` 时提示迁移 |

---

## framework

**控制：** 跟踪哪个 Claude Code Game Studios 版本创建或最后触及此项目
**值：** `framework.version`（semver 字符串）+ `framework.last_upgraded`（ISO 日期）
**默认：** 在每个发布时盖入模板的 `project.yaml`
**设置者：** 模板；`/start`（通过 `set-stage.sh`）、`/setup-engine` 和 `/gate-check` 将它们创建的 `project.yaml` 写入该块，且 `migrate-v1-config.sh`（由 `/adopt` 运行）将它构建的 `project.yaml` 写入 `framework.version`
**读取者：** 没有技能因它分支——它是文件元数据，不是行为设置。它出现在 `/start`、`/gate-check`、`/project-settings` 和 `/setup-engine` 中，作为它们**写入或显示**的 `project.yaml` 块的一部分，也出现在 `yaml-helper.sh` 中。
  *（上述四个技能已验证指名它；是否每个读取它还是仅发出它未被区分，因此这里说“出现在”，而非“读取者”。）*

---

### 字段

```yaml
framework:
  version: "1.3.0"
  last_upgraded: "2026-10-18"
```

| 字段 | 目的 |
|-------|---------|
| `version` | 创建项目（或最后更新到——见 `UPGRADING.md`）的 Claude Code Game Studios 版本。 |
| `last_upgraded` | 最近一次模板更新的 ISO 日期。 |

---

### 受影响的技能

无。没有技能或钩子读取 `framework.version` 或 `last_upgraded`——`/adopt` 不查询它们，也没有钩子检查它们的年龄。它们记录项目来自哪个模板版本；`UPGRADING.md` 是升级路径。

---

## 从 v1.0 → v1.1 的迁移

当 v1.0 Claude Code Game Studios 项目升级到 v1.1 时，迁移工具（通过 `/adopt` 运行）将旧版文件转换为 `project.yaml`。此章节规定预期行为。

### 检测

当以下情况时，项目被检测为需要迁移：
- 仓库根**不**存在 `project.yaml`，且
- 存在一个或多个旧版文件：
  - `production/stage.txt`
  - `production/review-mode.txt`
  - `.claude/docs/technical-preferences.md`

### 保留

| 旧版来源 | 迁移到 |
|---------------|-------------|
| `production/stage.txt`（单行） | `project.stage` |
| `production/review-mode.txt`（单行） | `modes.review_mode` |
| `.claude/docs/technical-preferences.md` → “Engine & Language”章节 | `engine.name`、`engine.version`、`engine.language`、`engine.rendering`、`engine.physics` |
| `technical-preferences.md` → “Input & Platform”章节 | `platform.targets`、`platform.primary_input`、`platform.gamepad_support`、`platform.touch_support` |
| `technical-preferences.md` → “Naming Conventions”章节 | `naming.classes`、`naming.variables`、`naming.constants`、`naming.signals`、`naming.files`、`naming.scenes` |
| `technical-preferences.md` → “Performance Budgets”章节 | `performance.target_framerate`、`performance.frame_budget_ms`、`performance.draw_call_limit`、`performance.memory_ceiling_mb` |
| `technical-preferences.md` → “Testing”章节 | `testing.framework`、`qa.coverage_minimum`（仅裸数字——散文被报告以供手动输入） |
| `technical-preferences.md` → “Engine Specialists”章节 | `specialists.code`、`specialists.shader`、`specialists.ui`、`specialists.additional` |

**值重命名——`review_mode: none` → `solo`。** v1.0 使用 `none` 表示“无总监审查”层级；v1.1 将该层级重命名为 `solo`（枚举是 `full | lean | solo`）。迁移**强制**将旧版 `none` 转为 `solo`，并在迁移报告的 Warnings 中报告重命名。这是唯一记录在案的值重命名，因此它被映射并标记，而非原样保留：原样写入 `none` 会产生枚举无效的 `project.yaml`，`resolve_config` 会拒绝它并回退到 `modes.rigor` 值——在 `standard` 时那是 `lean`，审查*开启*——反转用户的意图。`--finalize` 保留检查应用同样的映射，因此它不会错误地拒绝。每个*其他*非 v1.1 阶段/审查值是分叉，不是重命名：原样保留并标记以供手动解决，绝不强制。旧版文件中缺失的设置（新的 v1.1 设置如 `qa.level`、`docs.density`、`team.size` 等）获得 v1.1 schema 的硬编码默认值。

### 清理（可选，非破坏性）

迁移在 v1.1 中是**非破坏性的**：旧版文件不自动删除。迁移产生 `project.yaml` 并将旧版文件留在原位。钩子和技能先读取 `project.yaml`；如果特定键缺失，它们回退到旧版文件。

仅当用户运行 `.claude/scripts/migrate-v1-config.sh --finalize`（由 `/adopt` 驱动，它在 Phase 2g 自动检测 v1.0 项目）时才删除旧版文件。清理步骤在删除前验证每个旧版文件的内容已保留在 `project.yaml` 中。

### 失败模式

| 问题 | 行为 |
|---------|----------|
| 旧版文件格式错误（无法解析） | 迁移按文件发出警告，保持其不变，继续处理其他文件。`project.yaml` 获得可解析的值 + 其余部分的默认值。 |
| 解析的值不匹配 v1.1 枚举（例如来自分叉的 `stage: Alpha`） | 迁移在 `project.yaml` 中写入原始值并附 `_migration_warning` 注释。用户手动解决。 |
| `project.yaml` 和旧版文件都存在（脑裂） | 迁移工具拒绝运行。错误：“project.yaml 和旧版文件都存在——在迁移前解决哪个是权威。” |
| 分叉的 `technical-preferences.md` 中的自定义章节 | 自定义内容记录到 `production/migration-report.md`，作为“未迁移——请手动整合。” |

### 迁移报告

每次迁移运行都写入 `production/migration-report.md`：

- 检测到的源文件
- 保留的值（按文件 → 按设置）
- 应用的默认值（对于 v1.1 新设置）
- 遇到的警告（格式错误、枚举不匹配等）
- 手动审查项

用户在运行 `--finalize` 之前阅读报告。

---

## 完整示例 `project.yaml`

一个包含每个设置的完整 project.yaml，展示单人 Godot 项目的合理默认值。在编写或迁移时将其用作参考形状。

```yaml
schema_version: 1

framework:
  version: "1.3.0"
  last_upgraded: "2026-10-18"

project:
  name: "Forge Knights"
  genre: "ARPG"
  version: "0.1.0"
  stage: Concept             # Concept | Systems Design | Technical Setup | Pre-Production | Production | Polish | Release
  kind: game                 # game | tool | engine | mod | library
  goal: hobby                # jam | learn | hobby | portfolio | sell | early_access | publisher | mobile | other

modes:
  review_mode: lean          # full | lean | solo
  workflow: standard         # minimal | standard | full
  automation: collaborative  # collaborative | guided | autonomous
  automation_always_ask:     # decision categories that always prompt regardless of mode
    - scope_changes
    - file_deletions
    - schema_changes
  story_granularity: balanced  # coarse | balanced | fine

# TOP-LEVEL, not nested under `modes:` — resolve_config reads
# `workflow_overrides.system_overrides.*` from the document root
# (yaml-helper.sh), and every skill greps the same top-level path.
# Nesting it under `modes:` parses as valid YAML and is silently never read.
workflow_overrides:
  edge_cases: false          # force GDD Edge Cases section required
  tuning_knobs: false        # force GDD Tuning Knobs section required
  art_bible_strict: false    # force all 9 art bible sections regardless of asset stories
  system_overrides: {}       # { combat: full, inventory: minimal }

docs:
  density: balanced          # terse | balanced | thorough

testing:
  framework: gdunit4         # engine-specific — auto-populated by /setup-engine
  strict:
    logic: true              # unit test failures BLOCK story closure
    integration: true        # integration test failures BLOCK
    visual: true             # missing screenshot BLOCKS
    ui: true                 # missing screenshot BLOCKS
    config: false            # advisory only

qa:
  level: standard            # minimal | standard | full
  coverage_minimum: null     # integer 0-100; only enforced at level: full

strict_gate_checks: true     # phase gate failures block stage transition

team:
  size: individual           # individual | small | studio

platform:
  multiplayer: false         # real-time multiplayer
  online: false              # any online features (leaderboards, cloud, telemetry)
  targets: [PC]              # [PC, Mobile, Web, Console]
  primary_input: "Keyboard/Mouse"
  gamepad_support: "Full"    # Full | Partial | None
  touch_support: "None"      # Full | Partial | None
  cert_tier: none            # none | itch | steam | console

engine:
  name: "Godot"              # Godot | Unity | Unreal | Web — set by /setup-engine
  version: "4.7"
  language: "GDScript"       # GDScript | C# | C++ | Blueprint
  rendering: "Forward+"
  physics: "Jolt"

specialists:                 # auto-populated by /setup-engine
  code: "godot-gdscript-specialist"
  shader: "godot-shader-specialist"
  ui: "godot-specialist"
  additional: ["godot-gdextension-specialist"]

naming:
  classes: PascalCase        # PascalCase | snake_case | camelCase
  variables: snake_case
  constants: SCREAMING_SNAKE
  signals: past_tense        # past_tense | on_event_name (engine-interpreted)
  files: snake_case
  scenes: snake_case

accessibility:
  target: none               # none | standard | aaa

cadence:
  sprint_length: "2w"        # 1w | 2w | 3w | 4w | none
  milestone_length: "8w"     # 4w | 6w | 8w | 12w

performance:
  target_framerate: 60
  frame_budget_ms: 16.67
  draw_call_limit: null
  memory_ceiling_mb: null
  enforce: warn              # warn | block | off

commands:                    # simple string OR OS-aware map per command
  build: "godot --headless --export-debug '<PRESET>'"   # your export_presets.cfg name
  test: "godot --headless -s -d --remote-debug tcp://127.0.0.1:0 res://addons/gdUnit4/bin/GdUnitCmdTool.gd -a res://tests --ignoreHeadlessMode"
  run: "godot --path . --windowed --resolution 1280x720"
  smoke: "godot --headless --quit-after 5"

features:
  session_state: on          # off | on
  token_budget_warn_at: 0.7  # 0.0-1.0; warn at this context % usage
  read_guard: on             # on | off; true and false also work. Refuse whole-file reads of large design docs
  read_guard_kb: 40          # the size, in KB, over which they are refused

updates:
  check: true                # false: no new-release line at session start
```

以及一个最小稀疏 `project.local.yaml` 示例——一位想在本地使用 autonomous 模式的开发者：

```yaml
modes:
  automation: autonomous
features:
  session_state: on
```

只存在被覆盖的键；其他一切从 `project.yaml` 级联。见“本地覆盖模式”章节了解可在本地覆盖/不可覆盖的完整白名单。
