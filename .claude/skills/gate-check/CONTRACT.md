# /gate-check — 交接契约

## 在流水线中的角色
通过审计必需的产物和质量检查，验证项目是否已准备好从一个开发阶段推进到下一个阶段，产出 PASS / NOT ASSESSED / CONCERNS / FAIL 判定（NOT ASSESSED 优先于 PASS——一个无法检查其部分范围的关卡并未确立就绪状态；优先级顺序见 SKILL.md 的判定章节），并且——在 PASS 且用户确认时，或在 CONCERNS 且用户明确接受所列风险时——将新阶段名称写入 `project.yaml` 中的 `project.stage`（以及为向后兼容而保留的旧版 `production/stage.txt`）。

## 所需输入

### 必须存在的文件
| 文件 | 必需字段 / 章节 | 只读？ |
|------|---------------------------|-----------|
| `project.yaml`（`project.stage`，回退 `production/stage.txt`） | 阶段名称（未提供参数时使用，用于自动检测当前阶段） | 是 |
| `project.yaml`（`modes.workflow`，跟随 `modes.rigor`——默认为 `minimal`；`workflow_overrides.system_overrides.*`、`workflow_overrides.art_bible_strict`） | 工作流层级——选择每个关卡的产物清单（第 2b 节）；验证 MVP GDD 时解析按系统的覆盖设置 | 是 |
| `docs/engine-reference/[engine]/VERSION.md` | 引擎版本、截止后风险等级（在引擎验证检查期间读取） | 是 |
| `.claude/docs/technical-preferences.md` | 当 `project.yaml` 中缺少或为空时，作为 `engine.*`、`naming.*` 和 `performance.*` 的旧版回退；禁用模式的唯一来源（从未迁移）。在质量检查中引用 | 是——仅当 `project.yaml` 中缺少相应键时才需要 |
| `docs/consistency-failures.md` | 带领域标签的条目，作为提高审查力度的上下文呈现（存在则读取；不存在则跳过） | 是 |

### 阶段特定输入（根据目标关卡读取子集）
| 目标关卡 | 检查的关键文件 |
|-------------|------------------|
| Concept → Systems Design | `design/gdd/game-concept.md`；支柱要么在其中，**要么**在可选的 `design/gdd/game-pillars.md` 中——在 `minimal` 层级，改为 `design/game-brief.md`（支柱检查取消） |
| Systems Design → Technical Setup | `design/gdd/systems-index.md`、`design/gdd/` 中所有 MVP GDD、跨 GDD 审查报告 |
| Technical Setup → Pre-Production | `docs/architecture/` ADR（≥3）、`docs/engine-reference/[engine]/deprecated-apis.md`、`docs/architecture/architecture.md`、`docs/architecture/requirements-traceability.md`、`design/accessibility-requirements.md`、`design/ux/interaction-patterns.md` |
| Pre-Production → Production | `production/sprints/`（首个冲刺计划）、`docs/architecture/control-manifest.md`、`production/epics/`（Foundation + Core 层史诗）、`design/ux/hud.md`、`design/ux/` 关键界面规格；建议项而非阻塞项：`prototypes/*-vertical-slice/REPORT.md` 及其在 `production/qa/playtests/` 中的试玩——在 `minimal` 层级，仅需一份填写完整的 `design/game-brief.md` 及其构建顺序和 `production/epics/` 下的故事（无冲刺计划；其余项取消，包括垂直切片项——取而代之的是对当前构建的两项检查：核心循环是否有趣，以及它是否能端到端运行） |
| Production → Polish | 代码根子系统（按 `.claude/docs/code-root-resolution.md` 解析）、引擎的测试根——`tests/unit/` + `tests/integration/`（Godot、Web）、`Assets/Tests/`（Unity）、`Source/<Module>/Private/Tests/`（Unreal）——所有 Logic 故事均已覆盖、`production/qa/smoke-*.md`（PASS 或 PASS WITH WARNINGS）、`production/qa/playtests/`（≥3 次会话） |
| Polish → Release | 所有 Must Have 故事的完整故事测试证据、QA 签核报告、本地化检查、`production/qa/` QA 计划、发布清单输出、变更日志、最新的全范围 `production/security/security-audit-*.md`（以及之后任何 `quick` 重跑） |

### 前置条件
- 目标阶段参数必须是以下之一：`systems-design`、`technical-setup`、`pre-production`、`production`、`polish`、`release`；若省略，则从 `project.yaml` 中的 `project.stage`（回退 `production/stage.txt`）自动检测，并验证下一次转换
- 该技能不要求同一会话中已运行任何先前的技能，但会将缺失的前置条件（例如缺少 ADR、缺少试玩报告）作为阻塞项呈现在判定中

## 产生的输出

### 写入的文件
| 文件 | 保证的字段 / 章节 | 备注 |
|------|------------------------------|-------|
| `production/gate-checks/gate-[phase]-[date].md`（或用户选择的路径） | 完整清单及逐项状态、阻塞项列表、建议、判定、验证链说明 | 仅在用户批准后写入（"May I write this gate check report to production/gate-checks/?"） |
| `project.yaml`（`project.stage`）+ 旧版 `production/stage.txt` | 新阶段名称（为向后兼容而双写） | 仅在判定为 PASS 且用户明确确认时写入，或判定为 CONCERNS 且用户明确接受所列风险时写入；在 FAIL 或 NOT ASSESSED 时绝不写入 |

### 输出保证
- 关卡报告始终包含：产物清单（含文件大小或 "MISSING"）、质量检查结果、阻塞项列表（PASS 时为空）、建议，以及验证链说明——此外，当用户在 CONCERNS 下推进时，还包含一个 `### Accepted Risks` 章节（每项关注点、由用户接受、注明日期）
- `project.stage`（以及旧版 `production/stage.txt`）仅在确认的 PASS 时，或在用户明确接受风险后的 CONCERNS 时更新为新阶段名称——绝不推测性写入
- 任何无法自动验证的项目都会标记为 `MANUAL CHECK NEEDED`，并在判定最终确定前询问用户

## 不可变性规则
- 读取但不修改：`design/gdd/` 中的所有 GDD、`docs/architecture/` 中的所有 ADR、`docs/architecture/control-manifest.md`、`docs/architecture/tr-registry.yaml`、`.claude/docs/technical-preferences.md`（旧版回退）、`docs/engine-reference/[engine]/VERSION.md`、`docs/engine-reference/[engine]/deprecated-apis.md`、`production/epics/` 中的所有故事文件、`production/sprints/` 中的所有冲刺文件、`production/qa/playtests/` 中的所有试玩文件、代码根中的源文件（仅 Grep）、引擎测试根下的测试文件（通过 Bash 运行）
- 修改：`project.yaml`（仅 `project.stage`）+ 旧版 `production/stage.txt`（两者仅在确认的 PASS 或已接受的 CONCERNS 覆盖时）、`production/gate-checks/[report].md`（新文件，需用户批准）
- 不修改故事文件、ADR、GDD 或任何源/测试代码

## 硬性约束（绝不违反）
- 除非判定为 PASS 且用户已明确确认推进，或判定为 CONCERNS 且用户已明确接受每一项所列风险（记录在报告的 `### Accepted Risks` 中），否则绝不写入阶段（无论是 `project.yaml` 的 `project.stage` 还是旧版 `production/stage.txt`）
- 在 FAIL 或 NOT ASSESSED 判定下，在任何情况下都绝不写入阶段——没有任何覆盖能将二者变为阶段变更
- 绝不自动推进阶段——即使是 PASS 判定，也需要用户明确确认后才写入文件
- 对无法自动验证的项目绝不假定为 PASS——始终标记为 `MANUAL CHECK NEEDED` 并询问用户
- 绝不阻止用户工作——判定仅决定是否写入阶段；CONCERNS 覆盖会在关卡报告中记录已接受的风险
- 对于目标关卡尚不要求的产物，绝不向主管报告 "none"——那是 "not expected before [phase]"（或 "not required at `workflow: [tier]`"），不构成发现项；"none" 仅保留给关卡要求但实际不存在的产物
- 在最终确定判定之前，始终在起草判定后运行验证链（5 个质疑问题）
- 如果在 Pre-Production → Production 关卡中任何垂直切片验证项为 NO，则无论其他所有检查如何，判定自动为 FAIL，在 `full` 和 `standard` 层级均如此；在 `minimal` 层级，切片项取消，对任一当前构建检查（核心循环是否有趣、是否能端到端运行）回答 "no" 同样为 FAIL（层级削减放宽的是必须*存在*的内容，绝不会让损坏的构建变得可通过）
- 工作流层级削减（第 2b 节）只会*放宽*要求（Required → 缺失时 CONCERNS，或取消）；绝不会增加要求。唯一增加要求的例外是 `workflow_overrides`：通过 `system_overrides` 将某个系统固定到高于项目的层级时，在该系统的 GDD 满足更高章节数之前会阻塞关卡；而 `art_bible_strict: true` 会强制要求完整的美术圣经，无论层级如何
- gate-check 遵循 `modes.workflow`，但不受 `modes.automation` 约束——协作提示协议（协作协议章节）始终适用；阶段关卡绝不自动运行

## 下游技能期望
**下一个技能（PASS 时）：** 因关卡而异

| 通过的关卡 | 启用的下游技能 |
|-------------|-------------------------|
| Concept → Systems Design | `/map-systems`——或当 `design/gdd/systems-index.md` 已存在时，对第一个系统使用 `/design-system` |
| Systems Design → Technical Setup | 先 `/create-architecture`——主架构和 ADR 工作计划（它需要引擎，因此若未配置则先 `/setup-engine`）——然后 `/architecture-decision` |
| Technical Setup → Pre-Production | 若 `docs/architecture/control-manifest.md` 尚不存在，则 `/create-control-manifest`，然后 `/vertical-slice`；一旦切片验证了核心循环，则 `/create-epics` 和 `/create-stories` |
| Pre-Production → Production | `/dev-story`、`/sprint-plan`、`/story-readiness` |
| Production → Polish | `/perf-profile`、`/playtest-report`、`/smoke-check` |
| Polish → Release | `/launch-checklist`、`/team-release`（发布清单、变更日志和安全审计在此关卡之前完成） |

- 下游技能从 `project.yaml`（回退 `production/stage.txt`）读取 `project.stage`，以确认其阶段处于活动状态后再继续
- `/create-epics` 读取 `docs/architecture/control-manifest.md`——在 `full` 层级为必需，在 `standard` 层级存在则读取——而 Pre-Production → Production 关卡会检查它

## 已知脆弱点
- `project.yaml` 中的 `project.stage`（以旧版 `production/stage.txt` 作为回退）是权威的阶段指示器——如果其中任一在 `/gate-check` 之外被手动编辑为错误值，未来会话中的自动检测将不正确；绝不要在 `/gate-check` 的阶段写入之外编辑它们
- Production → Polish 关卡通过 Bash 运行测试套件。如果测试运行器命令未配置或无法启动（例如 `addons/gdUnit4/` 未安装 gdUnit4），测试检查将产生 `NOT ASSESSED`，其优先级高于 PASS——因此关卡无法凭借一个从未运行的套件来推进阶段。若同时发现关注点，判定为 CONCERNS，且在该检查为 NOT ASSESSED 期间不提供其覆盖选项
- Pre-Production → Production 关卡有一个硬性的垂直切片验证块；任何主观清单项（例如 "核心机制手感良好"）都需要当事人回答问题——如果用户未实际游玩构建就作答，可能出现虚假的 PASS
- `production/gate-checks/` 中的关卡报告文件不会被任何下游技能验证完整性；因会话中断而写入的部分报告看起来与完整报告完全相同
- `docs/consistency-failures.md` 是可选上下文，用于调整审查力度，但不改变正式清单；如果该文件存在但已过时，提高审查力度的信号可能指向已解决的问题
