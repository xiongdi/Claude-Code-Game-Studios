# 游戏工作室智能体架构——快速入门指南

## 这是什么？

这是一套用于游戏开发的完整 Claude Code 智能体架构。它将 49 个专业 AI 智能体组织成一个工作室层级结构，模拟真实的游戏开发团队，并定义了各自的职责、委派规则和协作协议。其中包含面向 Godot、Unity 和 Unreal 的引擎专家智能体——每个引擎都配有专门负责主要引擎子系统的子专家。所有设计智能体和模板均基于成熟的游戏设计理论（MDA 框架、自我决定理论、心流状态、Bartle 玩家类型）。请使用与你的项目相匹配的引擎套件。

## 默认路径：极简严谨度

主路径从一款游戏开始，而不是从引擎开始：

1. `/prototype`（或直接说“给我做个游戏”）——回答几个简短问题，然后生成一页纸的 `design/game-brief.md`，并据此构建一款可玩的浏览器游戏；在交付之前会先试玩并截图
2. 试玩它，然后用日常语言提出修改（“把跳跃调高一点”）——每项修改都会经过检查，由你决定接受或撤销
3. 扩展它——当你喜欢这款游戏时说“扩展它”，`/prototype` 会将其转换为项目根目录下的 Web 项目
4. 每次只做一个功能：用你自己的话描述下一个功能，`/prototype` 会构建它、检查它改动了什么，并询问是否将其保留为一次提交——故事（`/create-stories`，然后是 `/dev-story` 和 `/story-done`）仅在你要求时或工作室模式下才会使用；`/next-step` 了解这条路线

`/setup-engine` 用于 Web 以外的引擎（Godot、Unity、Unreal），或用于后续阶段；设置引擎后，`/prototype` 会在该引擎中构建一个一次性原型。`/prototype --spike` 用于快速测试单个机制。`/brainstorm` 在你还没有任何想法时提供帮助。

`modes.rigor` 默认为 `minimal`（`/start` 会根据你的描述推断该值，并在保存前显示；`/project-settings` 可随时更改）。在 `minimal` 模式下，一页纸的简报替代了概念文档、系统分解和逐系统 GDD。

在 `minimal` 模式下不会运行 `/gate-check`，因此 `project.stage` 会一直停留在 Concept。所有技能在任何层级下仍然可以运行。代价是：没有 GDD 在编码前发现设计问题。当游戏超出简报的承载范围时，可通过 `/project-settings` 提高严谨度；`standard` 和 `full` 是更长的流程，详见[新项目的第一步](#first-steps-for-a-new-project)。

## 如何使用

### 1. 理解层级结构

智能体分为三个层级：

- **第 1 层——总监**，负责高层决策（运行于 Opus）
  - `creative-director`——愿景与创意冲突解决
  - `technical-director`——架构与技术决策
  - `producer`——排期、协调与风险管理

- **第 2 层——部门负责人**，负责各自领域
  - `game-designer`、`lead-programmer`、`art-director`、`audio-director`、
    `narrative-director`、`qa-lead`、`release-manager`、`localization-lead`

- **第 3 层——专家**，在其领域内执行任务
  - 设计师、程序员、美术、编剧、测试人员、工程师

层级代表角色的资历。大多数智能体运行于你当前会话的模型；智能体文件自身的 `model:` 行会标明哪些不是（`.claude/docs/model-tiers.md`）。

### 2. 为任务选择合适的智能体

问问自己：“在真实工作室中，这属于哪个部门？”

| 我需要…… | 使用此智能体 |
|-------------|---------------|
| 设计一个新机制 | `game-designer` |
| 编写战斗代码 | `gameplay-programmer` |
| 创建着色器 | `technical-artist` |
| 编写对话 | `writer` |
| 规划下一个冲刺 | `producer` |
| 审查代码质量 | `lead-programmer` |
| 编写测试用例 | `qa-tester` |
| 设计关卡 | `level-designer` |
| 修复性能问题 | `performance-analyst` |
| 搭建 CI/CD | `devops-engineer` |
| 设计掉落表 | `economy-designer` |
| 解决创意冲突 | `creative-director` |
| 做出架构决策 | `technical-director` |
| 管理发布 | `release-manager` |
| 准备待翻译字符串 | `localization-lead` |
| 快速测试机制想法 | `prototyper` |
| 审查代码安全问题 | `security-engineer` |
| 检查无障碍合规性 | `accessibility-specialist` |
| 获取 Unreal Engine 建议 | `unreal-specialist` |
| 获取 Unity 建议 | `unity-specialist` |
| 获取 Godot 建议 | `godot-specialist` |
| 设计 GAS 能力/效果 | `ue-gas-specialist` |
| 定义 BP/C++ 边界 | `ue-blueprint-specialist` |
| 实现 UE 复制 | `ue-replication-specialist` |
| 构建 UMG/CommonUI 控件 | `ue-umg-specialist` |
| 设计 DOTS/ECS 架构 | `unity-dots-specialist` |
| 编写 Unity 着色器/VFX | `unity-shader-specialist` |
| 管理 Addressable 资源 | `unity-addressables-specialist` |
| 构建 UI Toolkit/UGUI 界面 | `unity-ui-specialist` |
| 编写地道的 GDScript | `godot-gdscript-specialist` |
| 编写 Godot C# 代码 | `godot-csharp-specialist` |
| 创建 Godot 着色器 | `godot-shader-specialist` |
| 构建 GDExtension 模块 | `godot-gdextension-specialist` |
| 规划实时活动和赛季 | `live-ops-designer` |
| 为玩家编写补丁说明 | `community-manager` |
| 头脑风暴新游戏创意 | 使用 `/brainstorm` 技能 |

### 3. 使用斜杠命令处理常见任务

| 命令 | 作用 |
|---------|-------------|
| `/start` | 首次引导——询问你当前所处阶段，并引导你进入正确的工作流 |
| `/next-step` | 上下文感知的“下一步做什么？”——读取你当前的阶段和产物 |
| `/project-stage-detect` | 分析项目状态、检测阶段、识别缺口 |
| `/setup-engine` | 配置引擎及版本，填充参考文档 |
| `/adopt` | 针对现有项目的棕地审计与迁移计划 |
| `/brainstorm` | 从零开始引导式游戏概念构思 |
| `/map-systems` | 将概念分解为系统、映射依赖关系、引导逐系统 GDD |
| `/design-system` | 针对单个游戏系统进行引导式、逐章节的 GDD 编写 |
| `/quick-design` | 针对小型改动的轻量级规格——调优、微调、次要新增 |
| `/review-all-gdds` | 跨 GDD 一致性与游戏设计理论审查 |
| `/propagate-design-change` | 查找受 GDD 变更影响的 ADR 和故事 |
| `/art-bible` | 引导式、逐章节的美术圣经编写——在资源制作前创建视觉识别规格 |
| `/asset-spec` | 根据 GDD 或角色档案生成逐资源的视觉规格和 AI 生成提示词 |
| `/ux-design` | 编写 UX 规格（界面/流程、HUD、交互模式） |
| `/ux-review` | 验证 UX 规格的无障碍性和 GDD 一致性 |
| `/create-architecture` | 游戏的主架构文档 |
| `/architecture-decision` | 创建 ADR |
| `/architecture-review` | 验证所有 ADR、依赖顺序、GDD 可追溯性——将索引写入 `docs/architecture/requirements-traceability.md` |
| `/create-control-manifest` | 根据已接受的 ADR 生成扁平化程序员规则表 |
| `/create-epics` | 将 GDD + ADR 转化为史诗（每个架构模块一个） |
| `/create-stories` | 将单个史诗拆分为可实现的故事文件 |
| `/dev-story` | 读取故事并实现它——路由到正确的程序员智能体 |
| `/sprint-plan` | 创建或更新冲刺计划 |
| `/sprint-status` | 快速 30 行冲刺快照 |
| `/story-readiness` | 在领取前验证故事是否已具备实现条件 |
| `/story-done` | 故事结束时的完成审查——验证验收标准 |
| `/estimate` | 生成结构化工作量估算 |
| `/design-review` | 审查设计文档 |
| `/code-review` | 审查代码质量和架构 |
| `/balance-check` | 分析游戏平衡数据 |
| `/asset-audit` | 审计资源合规性 |
| `/content-audit` | GDD 指定内容与已实现内容对比——查找缺口 |
| `/scope-check` | 检测相对于计划的范围蔓延 |
| `/perf-profile` | 性能分析与瓶颈识别 |
| `/tech-debt` | 扫描、跟踪并优先处理技术债务 |
| `/gate-check` | 验证阶段就绪度（PASS/CONCERNS/NOT ASSESSED/FAIL） |
| `/consistency-check` | 扫描所有 GDD 的跨文档不一致性（冲突的数值、名称、规则） |
| `/security-audit` | 审计安全漏洞：存档篡改、作弊途径、网络漏洞利用、数据暴露 |
| `/reverse-document` | 从现有代码生成设计/架构文档 |
| `/milestone-review` | 审查里程碑进度 |
| `/retrospective` | 运行冲刺/里程碑回顾 |
| `/bug-report` | 创建结构化缺陷报告 |
| `/playtest-report` | 创建或分析试玩反馈 |
| `/cut` | 提出削减项和打磨清单以完成游戏；为游戏上市确定日期 |
| `/onboard` | 为某个角色生成入职文档 |
| `/release-checklist` | 验证发布前检查清单 |
| `/launch-checklist` | 完整的上市就绪度验证 |
| `/write-changelog` | 根据 git 历史生成变更日志 |
| `/patch-notes` | 生成面向玩家的补丁说明 |
| `/hotfix` | 带审计追踪的紧急修复 |
| `/day-one-patch` | 为黄金母版后发现的问题准备聚焦的首日补丁 |
| `/prototype` | 几个问题、一页纸简报，然后是一款可玩的浏览器游戏供你继续开发；若已设置引擎，则构建一次性引擎原型（阶段 1） |
| `/vertical-slice` | 生产质量的端到端构建——验证完整游戏循环（阶段 4） |
| `/localize` | 本地化扫描、提取、验证 |
| `/team-combat` | 编排完整的战斗团队流程 |
| `/team-narrative` | 编排完整的叙事团队流程 |
| `/team-ui` | 编排完整的 UI 团队流程 |
| `/team-release` | 编排完整的发布团队流程 |
| `/team-polish` | 编排完整的打磨团队流程 |
| `/team-audio` | 编排完整的音频团队流程 |
| `/team-level` | 编排完整的关卡创建流程 |
| `/team-live-ops` | 为赛季、活动和发布后内容编排实时运营团队 |
| `/team-qa` | 编排完整的 QA 团队周期——测试计划、测试用例、冒烟检查、签核 |
| `/qa-plan` | 为冲刺或功能生成 QA 测试计划 |
| `/bug-triage` | 重新确定未解决缺陷的优先级、分配到冲刺、发现系统性问题趋势 |
| `/smoke-check` | 在 QA 交接前运行关键路径冒烟测试关卡（PASS/FAIL） |
| `/soak-test` | 为长时间游玩会话生成浸泡测试协议 |
| `/regression-suite` | 将覆盖率映射到 GDD 关键路径、标记缺口、维护回归套件 |
| `/test-setup` | 为项目引擎搭建测试框架 + CI 流水线（运行一次） |
| `/test-helpers` | 生成引擎特定的测试辅助库和工厂函数 |
| `/test-flakiness` | 从 CI 历史中检测不稳定测试，标记隔离或修复 |
| `/test-evidence-review` | 对测试文件和手动证据进行质量审查——ADEQUATE/INCOMPLETE/MISSING |
| `/skill-test` | 验证技能文件的合规性和正确性（static / spec / audit） |
| `/skill-improve` | 使用测试-修复-重测循环改进技能——诊断、提出修复、重写、验证 |

### 4. 使用模板创建新文档

模板位于 `.claude/docs/templates/`：

- `game-design-document.md`——用于新机制和系统
- `architecture-decision-record.md`——用于技术决策
- `architecture-traceability.md`——GDD 需求到 ADR 再到故事索引的示例布局（`/architecture-review` 会将自己的索引写入 `docs/architecture/requirements-traceability.md`）
- `risk-register-entry.md`——用于新风险
- `narrative-character-sheet.md`——用于新角色
- `test-plan.md`——用于功能测试计划
- `sprint-plan.md`——用于冲刺规划
- `milestone-definition.md`——用于新里程碑
- `level-design-document.md`——用于新关卡
- `game-pillars.md`——用于核心设计支柱
- `art-bible.md`——用于视觉风格参考
- `technical-design-document.md`——用于逐系统技术设计
- `post-mortem.md`——用于项目/里程碑回顾
- `sound-bible.md`——用于音频风格参考
- `release-checklist-template.md`——用于平台发布检查清单
- `changelog-template.md`——用于面向玩家的补丁说明
- `release-notes.md`——用于面向玩家的发布说明
- `incident-response.md`——用于实时事件响应手册
- `game-concept.md`——用于初始游戏概念（MDA、SDT、Flow、Bartle）
- `game-brief.md`——用于在 `rigor: minimal` 下替代概念文档的一页纸简报
- `pitch-document.md`——用于向利益相关者推介游戏
- `economy-model.md`——用于虚拟经济设计（汇/源模型）
- `faction-design.md`——用于阵营身份、背景故事和玩法角色
- `systems-index.md`——用于系统分解和依赖映射
- `project-stage-report.md`——用于项目阶段检测输出
- `design-doc-from-implementation.md`——用于将现有代码反向文档化为 GDD
- `architecture-doc-from-code.md`——用于将代码反向文档化为架构文档
- `concept-doc-from-prototype.md`——用于将原型反向文档化为概念文档
- `ux-spec.md`——用于逐界面 UX 规格（布局区域、状态、事件）
- `hud-design.md`——用于全游戏 HUD 理念、区域和元素规格
- `accessibility-requirements.md`——用于项目级无障碍层级和功能矩阵
- `interaction-pattern-library.md`——用于标准 UI 控件和游戏特定模式
- `player-journey.md`——用于按时间尺度划分的 6 阶段情感弧线和留存钩子
- `difficulty-curve.md`——用于难度轴、新手引导坡度和跨系统交互
- `test-evidence.md`——用于记录手动测试证据（截图、走查笔记）的模板

### 5. 遵循协作规则

1. 工作沿层级向下流动：总监 -> 负责人 -> 专家
2. 冲突沿层级向上升级
3. 跨部门工作由 `producer` 协调
4. 未经委派，智能体不得修改其领域之外的文件
5. 所有决策均需记录在案

## 新项目的第一步

**不知道从哪里开始？** 运行 `/start`。它会询问你当前所处阶段，并将你引导至正确的工作流。不会对你的游戏、引擎或经验水平做任何假设。

以下路径走的是 `standard`/`full` 流程。在 `rigor: minimal`（默认值）下，请改为遵循[默认路径](#the-default-path-rigor-minimal)。

如果你已经知道自己需要什么，可直接跳转到相关路径：

### 路径 A：“我完全不知道要做什么”

1. **运行 `/start`**（或 `/brainstorm open`）——引导式创意探索：什么让你兴奋、你玩过什么、你的限制条件
   - 生成 3 个概念，帮助你选择一个，定义核心循环和支柱
   - 产出游戏概念文档并推荐引擎
2. **验证概念**——运行 `/design-review design/gdd/game-concept.md`（如果 `/brainstorm` 写了一页纸简报，则为 `design/game-brief.md`）
3. **先试玩**——运行 `/prototype design/gdd/game-concept.md`：未设置引擎时，它会将该概念构建为可玩的浏览器游戏，以便在编写 GDD 之前测试核心想法是否有趣。已设置引擎时，它会在该引擎中构建一次性原型。`/prototype --spike [mechanic]` 用于快速测试单个机制
4. **设置引擎**——运行 `/setup-engine`（使用头脑风暴的推荐）
   - 配置 CLAUDE.md、检测知识缺口、填充参考文档
   - 将引擎、命名约定和性能预算写入 `project.yaml`（事实来源），并镜像到 `.claude/docs/technical-preferences.md`
   - 如果引擎版本比 LLM 的训练数据更新，它会从网络获取当前文档，以便智能体建议正确的 API
5. **分解为系统**——运行 `/map-systems` 映射所有系统和依赖关系
6. **设计每个系统**——运行 `/design-system [system-name]`（或 `/map-systems next`），按依赖顺序编写 GDD，并参考原型发现
7. **规划第一个冲刺**——在完成架构和 `/vertical-slice` 后，运行 `/sprint-plan new`
8. 开始构建

### 路径 B：“我知道要做什么”

如果你已经有游戏概念和引擎选择：

1. **设置引擎**——运行 `/setup-engine [engine] [version]`（例如 `/setup-engine godot 4.7`）——同时创建技术偏好
2. **编写游戏支柱**——委派给 `creative-director`
3. **分解为系统**——运行 `/map-systems` 枚举系统和依赖关系
4. **设计每个系统**——运行 `/design-system [system-name]`，按依赖顺序编写 GDD
5. **创建初始 ADR**——运行 `/architecture-decision`
6. **在 `production/milestones/` 中创建第一个里程碑**
7. **规划第一个冲刺**——运行 `/sprint-plan new`
8. 开始构建

### 路径 C：“我知道游戏，但不知道引擎”

如果你有概念但不知道哪个引擎合适：

1. **不带参数运行 `/setup-engine`**——它会询问你游戏的需求（2D/3D、平台、团队规模、语言偏好），并根据你的回答推荐引擎
2. 从第 2 步开始遵循路径 B

### 路径 D：“我已有现有项目”

如果你已经有设计文档、原型或代码：

1. **运行 `/start`**（或 `/project-stage-detect`）——分析现有内容、识别缺口并推荐下一步
2. **运行 `/adopt`**（如果你已有 GDD、ADR 或故事）——审计内部格式合规性，并构建带编号的迁移计划以填补缺口，同时不覆盖你现有的工作
3. **如有需要，配置引擎**——如果尚未配置，运行 `/setup-engine`
4. **验证阶段就绪度**——运行 `/gate-check` 查看你当前所处位置
5. **规划下一个冲刺**——运行 `/sprint-plan new`

## 文件结构参考

```
CLAUDE.md                          -- Master config (read this first, ~80 lines)
project.yaml                       -- Machine-readable project config (engine, modes, stage) — source of truth
.claude/
  settings.json                    -- Claude Code hooks and project settings
  agents/                          -- 49 agent definitions (YAML frontmatter)
  skills/                          -- 75 slash command definitions (YAML frontmatter)
  hooks/                           -- 15 event hooks (.sh, wired by settings.json) + yaml-helper.sh, update-check.sh
  rules/                           -- 14 path-specific rule files
  docs/
    quick-start.md                 -- This file
    technical-preferences.md       -- Legacy fallback for project.yaml config (mirror; see project.yaml at repo root)
    coding-standards.md            -- Coding and design doc standards
    coordination-rules.md          -- Agent coordination rules
    context-management.md          -- Context budgets and compaction instructions
    directory-structure.md         -- Project directory layout
    workflow-catalog.yaml          -- 7-phase pipeline definition (read by /next-step)
    setup-requirements.md          -- System prerequisites (Git Bash, jq, Python)
    settings-local-template.md     -- Personal settings.local.json guide
    CLAUDE-local-template.md       -- Personal CLAUDE.local.md guide (gitignored overrides)
    templates/                     -- 62 document templates (+ per-section guidance)
```
