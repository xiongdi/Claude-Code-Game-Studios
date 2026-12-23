# 可用技能（斜杠命令）

按阶段组织的 75 个斜杠命令。在 Claude Code 中输入 `/` 即可访问其中任意一个。

> **1.3.0 中已重命名：** `/help` 现为 `/next-step`，`/settings` 现为
> `/project-settings`，`/changelog` 现为 `/write-changelog`，因为其他
> AI 工具一直将这三个名称用于它们自己的命令。旧名称仍然
> 可用：每个旧名称会打印一行指明新名称的文字，然后运行新命令。

## 入门与导航

| 命令 | 用途 |
|---------|---------|
| `/start` | 首次入门引导——询问你当前所处的位置，然后引导你进入正确的工作流程 |
| `/next-step` | 上下文感知的“我接下来该做什么？”——读取当前阶段并提示所需的下一步 |
| `/project-stage-detect` | 完整项目审计——检测阶段、识别缺失项、推荐下一步 |
| `/setup-engine` | 配置引擎 + 版本、检测知识缺口、填充版本感知的参考文档 |
| `/adopt` | 棕地格式审计——检查现有 GDD/ADR/故事文件的内部结构，生成迁移计划 |
| `/project-settings` | 查看或更改项目配置——生效的合并值，或 `project.local.yaml` 中的本地覆盖 |

## 游戏设计

| 命令 | 用途 |
|---------|---------|
| `/brainstorm` | 使用专业工作室方法（MDA、SDT、Bartle、动词优先）进行引导式创意构思 |
| `/map-systems` | 将游戏概念分解为系统、映射依赖关系、确定设计顺序的优先级 |
| `/design-system` | 针对单个游戏系统进行引导式、逐节的 GDD 编写 |
| `/quick-design` | 针对小型改动的轻量级设计规格——调优、微调、少量新增 |
| `/review-all-gdds` | 跨所有设计文档进行 GDD 间一致性与游戏设计整体性审查 |
| `/propagate-design-change` | 当 GDD 修订时，找出受影响的 ADR 并生成影响报告 |

## 美术与资产

| 命令 | 用途 |
|---------|---------|
| `/art-bible` | 引导式、逐节的美术圣经编写——在资产制作开始前创建视觉识别规范 |
| `/asset-spec` | 根据 GDD、关卡文档或角色档案生成逐资产的视觉规格和 AI 生成提示词 |
| `/asset-audit` | 审计资产的命名规范、文件大小预算和管线合规性 |

## UX 与界面设计

| 命令 | 用途 |
|---------|---------|
| `/ux-design` | 引导式逐节 UX 规格编写（界面/流程、HUD 或模式库） |
| `/ux-review` | 验证 UX 规格与 GDD 的一致性、无障碍性和模式合规性 |

## 架构

| 命令 | 用途 |
|---------|---------|
| `/create-architecture` | 引导式编写主架构文档 |
| `/architecture-decision` | 创建架构决策记录（ADR） |
| `/architecture-review` | 验证所有 ADR 的完整性、依赖顺序和 GDD 覆盖度 |
| `/create-control-manifest` | 根据已接受的 ADR 生成扁平化的程序员规则表 |

## 故事与冲刺

| 命令 | 用途 |
|---------|---------|
| `/create-epics` | 将 GDD + ADR 转化为史诗——每个架构模块一个 |
| `/create-stories` | 将单个史诗拆分为可实现的故事文件 |
| `/dev-story` | 读取故事并实现它——路由到正确的程序员代理 |
| `/sprint-plan` | 生成或更新冲刺计划；初始化 sprint-status.yaml |
| `/sprint-status` | 快速的 30 行冲刺快照（读取 sprint-status.yaml） |
| `/story-readiness` | 在领取前验证故事是否已具备实现条件（READY/NEEDS WORK/BLOCKED） |
| `/story-done` | 实现后的 8 阶段完成审查；更新故事文件，提示下一个故事 |
| `/estimate` | 结构化工作量估算，包含复杂度、依赖关系和风险分解 |

## 审查与分析

| 命令 | 用途 |
|---------|---------|
| `/design-review` | 审查游戏设计文档的完整性和一致性 |
| `/code-review` | 针对文件或变更集的架构性代码审查 |
| `/balance-check` | 分析游戏平衡数据、公式和配置——标记异常值 |
| `/content-audit` | 审计 GDD 指定的内容数量与实际实现的内容 |
| `/scope-check` | 对照原始计划分析功能或冲刺范围，标记范围蔓延 |
| `/perf-profile` | 结构化性能剖析并识别瓶颈 |
| `/tech-debt` | 扫描、跟踪、排序并报告技术债务 |
| `/gate-check` | 验证在开发阶段之间推进的准备情况（PASS/CONCERNS/NOT ASSESSED/FAIL） |
| `/consistency-check` | 对照实体注册表扫描所有 GDD，以检测跨文档不一致（相互矛盾的数值、名称、规则） |
| `/security-audit` | 审计游戏的安全漏洞：存档篡改、作弊途径、网络漏洞利用、数据暴露和输入验证缺口 |

## QA 与测试

| 命令 | 用途 |
|---------|---------|
| `/qa-plan` | 为冲刺或功能生成 QA 测试计划 |
| `/smoke-check` | 在移交 QA 前运行关键路径冒烟测试关卡 |
| `/soak-test` | 为长时间游玩会话生成浸泡测试协议 |
| `/regression-suite` | 将测试覆盖映射到 GDD 关键路径，识别已修复但缺少回归测试的缺陷 |
| `/test-setup` | 为项目引擎搭建测试框架和 CI/CD 管线 |
| `/test-helpers` | 为测试套件生成引擎特定的测试辅助库 |
| `/test-evidence-review` | 对测试文件和手动证据文档进行质量审查 |
| `/test-flakiness` | 从 CI 运行日志中检测非确定性（不稳定）测试 |
| `/skill-test` | 验证技能文件的结构合规性和行为正确性 |
| `/skill-improve` | 使用测试-修复-重测循环改进技能——诊断、提出修复、重写、验证 |

## 制作

| 命令 | 用途 |
|---------|---------|
| `/milestone-review` | 审查里程碑进度并生成状态报告 |
| `/retrospective` | 进行结构化的冲刺或里程碑回顾 |
| `/bug-report` | 创建结构化的缺陷报告 |
| `/bug-triage` | 读取所有未关闭的缺陷，重新评估优先级与严重程度，分配负责人和标签 |
| `/reverse-document` | 根据现有实现生成设计或架构文档 |
| `/playtest-report` | 生成结构化的试玩报告或分析现有试玩笔记 |
| `/cut` | 完成游戏：根据简报和已构建内容提出删减项（由你逐项选择），维护一份打磨清单，对于要出售的游戏还会记录发布日期和功能冻结 |

## 发布

| 命令 | 用途 |
|---------|---------|
| `/release-checklist` | 为当前构建生成并验证发布前检查清单 |
| `/launch-checklist` | 完成跨所有部门的发布就绪验证 |
| `/write-changelog` | 根据 git 提交和冲刺数据自动生成变更日志 |
| `/patch-notes` | 根据 git 历史和内部数据生成面向玩家的补丁说明 |
| `/hotfix` | 带审计追踪的紧急修复工作流，绕过常规冲刺流程 |
| `/day-one-patch` | 为在黄金母版之后、公开发布之前或发布时发现的已知问题准备聚焦的首日补丁 |

## 创意与内容

| 命令 | 用途 |
|---------|---------|
| `/prototype` | 几个问题、一页简报，然后据此构建一个可玩的浏览器游戏，按本次会话的工作量完成，并在移交前进行简短的脚本化检查；若已设置引擎，则制作一次性的引擎原型或纸面原型（阶段 1） |
| `/vertical-slice` | 预制作验证——在承诺进入制作前完成制作质量的端到端构建（阶段 4） |
| `/onboard` | 为新贡献者或代理生成上下文相关的入门文档 |
| `/localize` | 本地化工作流：字符串提取、验证、翻译就绪度 |

## 团队编排

在单个功能领域上协调多个代理：

| 命令 | 协调对象 |
|---------|-------------|
| `/team-combat` | game-designer + gameplay-programmer + ai-programmer + technical-artist + sound-designer + qa-tester |
| `/team-narrative` | narrative-director + writer + world-builder + level-designer |
| `/team-ui` | ux-designer + ui-programmer + art-director + accessibility-specialist |
| `/team-release` | release-manager + qa-lead + devops-engineer + producer |
| `/team-polish` | performance-analyst + technical-artist + sound-designer + qa-tester |
| `/team-audio` | audio-director + sound-designer + technical-artist + gameplay-programmer |
| `/team-level` | level-designer + narrative-director + world-builder + art-director + systems-designer + qa-tester |
| `/team-live-ops` | live-ops-designer + economy-designer + community-manager + analytics-engineer |
| `/team-qa` | qa-lead + qa-tester + gameplay-programmer + producer |

## 与 Claude Code 内置技能的重叠

Claude Code 自带自己的技能，其中一个名称与 Claude Code Game Studios 的冲突。

| 你输入 | 你得到 | 用于 |
|---------|---------|-----------|
| `/code-review` | **Claude Code Game Studios 的**——项目技能优先占用裸名称 | 对照本项目的编码标准、SOLID、可测试性和控制清单进行架构审查。了解 ADR、故事和 `docs/architecture/`。 |
| `/review` | **Claude Code 内置的**审查——其 `/code-review` 的别名，被 Claude Code Game Studios 的技能遮蔽 | 审查拉取请求或普通 diff 中的正确性缺陷，不了解 Claude Code Game Studios 的设计文档或关卡。 |

两者都有用；它们回答的是不同的问题。在 `/dev-story` 期间以及 `/story-done` 之前，请使用 Claude Code Game Studios 的那个，因为它会检查关卡之后要检查的内容。当你想要对与故事无关的 diff 进行一般性审查时，请使用内置的那个。

Claude Code Game Studios **不会**关闭内置技能。`disableBundledSkills` 会移除所有内置技能，包括 `/debug`、`/security-review` 和 `/simplify`，而这些值得保留。如果你想隐藏某个内置技能，请在你自己的 `.claude/settings.local.json` 中使用 `skillOverrides`，而不是禁用整个集合。
