# Claude Code Game Studios -- 完整工作流指南

> **如何使用 Agent 架构从零开始到发布一款游戏。**
>
> 本指南将带你走完游戏开发的每一个阶段，使用 49 个 agent 系统、75 个斜杠命令和 15 个自动化 hook。本指南假定你已安装 Claude Code，并在项目根目录下工作。
>
> 整个流水线包含 7 个阶段。在 `rigor: standard` 和 `full` 下，每个阶段都有一个正式的门禁（`/gate-check`），必须通过才能继续推进。在 `rigor: minimal`（默认值）下，没有任何环节要求门禁；参见[默认路径](#the-default-path-rigor-minimal)。权威的阶段顺序定义在 `.claude/docs/workflow-catalog.yaml` 中，由 `/next-step` 读取。

---

## 目录

1. [快速开始](#quick-start)
2. [默认路径：Rigor Minimal](#the-default-path-rigor-minimal)
3. [阶段 1：概念](#phase-1-concept)
4. [阶段 2：系统设计](#phase-2-systems-design)
5. [阶段 3：技术设置](#phase-3-technical-setup)
6. [阶段 4：预制作](#phase-4-pre-production)
7. [阶段 5：制作](#phase-5-production)
8. [阶段 6：打磨](#phase-6-polish)
9. [阶段 7：发布](#phase-7-release)
10. [横切关注点](#cross-cutting-concerns)
11. [附录 A：Agent 快速参考](#appendix-a-agent-quick-reference)
12. [附录 B：斜杠命令快速参考](#appendix-b-slash-command-quick-reference)
13. [附录 C：常见工作流](#appendix-c-common-workflows)

---

## 快速开始

### 你需要什么

开始之前，请确保你具备：

- 已安装并可正常工作的 **Claude Code**
- **Git**，以及 Git Bash（Windows）或标准终端（Mac/Linux）
- **jq**（可选但推荐——如果缺失，hook 会回退到 `grep`）
- **Python 3**（必需——每个 skill 和 hook 都通过它读取 `project.yaml`；没有它，所有设置都会静默回退到默认值）

### 第 1 步：克隆并打开

```bash
git clone <repo-url> my-game
cd my-game
```

### 第 2 步：运行 /start

如果这是你的第一次会话：

```
/start
```

这个引导式入门流程会询问你当前所处的位置，并将你引导到正确的阶段：

- **路径 A**——帮我做一款游戏（可在浏览器中游玩）：引导至 `/prototype`，它会问几个简短的问题并构建一款浏览器游戏
- **路径 B**——有一个想法，或者还没有：引导至 `/brainstorm`，如果你有想法，会将其作为种子
- **路径 C**——概念清晰：引导至 `/prototype` 立即构建（不设置引擎）、`/brainstorm` 将其写下来，或直接进入 `/setup-engine`
- **路径 D**——已有工作：如果未设置引擎且最多只有一个概念，则引导至 `/setup-engine`；否则引导至 `/project-stage-detect`，然后对棕地迁移使用 `/adopt`

### 第 3 步：验证 Hook 是否正常工作

启动一个新的 Claude Code 会话。你应该会看到来自 `session-start.sh` hook 的输出：

```
=== Claude Code Game Studios -- Session Context ===
Branch: main
Recent commits:
  abc1234 Initial commit
===================================
```

如果看到这些内容，说明 hook 正常工作。如果没有，请检查 `.claude/settings.json`，确保 hook 路径与你的操作系统匹配。

### 第 4 步：随时寻求帮助

在任何时候，运行：

```
/next-step
```

它会从 `project.yaml` 中的 `project.stage` 读取你当前的阶段（回退到 `production/stage.txt`）——在 `rigor: minimal` 下，阶段永远不会移动，它会改为遵循最小路径——检查哪些产物已存在，并准确告诉你下一步该做什么。它会区分必需的下一步和可选的机会。

### 第 5 步：创建目录结构

目录会按需创建。系统期望如下布局：

```
src/                  # Game source code (Godot; Unity: Assets/, Unreal: Source/<Module>/)
  core/               # Engine/framework code
  gameplay/           # Gameplay systems
  ai/                 # AI systems
  networking/         # Multiplayer code
  ui/                 # UI code
  tools/              # Dev tools
assets/               # Game assets
  art/                # Sprites, models, textures
  audio/              # Music, SFX
  vfx/                # Particle effects
  shaders/            # Shader files
  data/               # JSON config/balance data
design/               # Design documents
  gdd/                # Game design documents
  narrative/          # Story, lore, dialogue
  levels/             # Level design documents
  balance/            # Balance spreadsheets and data
  ux/                 # UX specifications
docs/                 # Technical documentation
  architecture/       # Architecture Decision Records
  api/                # API documentation
  postmortems/        # Post-mortems
tests/                # Test suites
prototypes/           # One-shot browser games and throwaway engine prototypes
production/           # Sprint plans, milestones, releases
  sprints/
  milestones/
  releases/
  epics/              # Epic and story files (from /create-epics + /create-stories)
  playtests/          # Playtest reports
  session-state/      # Ephemeral session state (gitignored)
  session-logs/       # Session audit trail (gitignored)
```

> **提示：** 你不需要在第一天就创建所有这些目录。当你到达需要它们的阶段时再创建即可。重要的是，在创建时要遵循这个结构，因为**规则系统**会根据文件路径强制执行标准。`src/gameplay/` 中的代码会应用 gameplay 规则，`src/ai/` 中的代码会应用 AI 规则，依此类推——Unity 和 Unreal 的 `Gameplay/` 和 `AI/` 文件夹中的 C# 和 C++ 也是如此。

---

## 默认路径：Rigor Minimal

主路径从一款游戏开始，而不是从引擎开始：

1. `/prototype`（或者直接说“帮我做一款游戏”）——问几个简短的问题，然后生成一页纸的 `design/game-brief.md`，并据此构建一款可玩的浏览器游戏，在交付之前会进行游玩和截图
2. 游玩它，然后用平实的语言提出修改（“把跳跃调高一点”）。每项修改都会被检查，你可以接受或撤销它
3. 扩展它：当你喜欢这款游戏时说“扩展它”，`/prototype` 会将其转变为项目根目录下的一个 Web 项目
4. 每次会话一个功能：用你自己的话描述下一个功能，`/prototype` 会构建它、检查它触及的内容，并请求将其保留为一个提交。只有在你要它们时，或在工作室模式下，才使用故事（`/create-stories`，然后 `/dev-story` 和 `/story-done`）。`/next-step` 了解这条路径

`/setup-engine` 用于 Web 以外的引擎（Godot、Unity、Unreal），或用于以后；设置引擎后，`/prototype` 会在其中构建一个一次性的原型。`/prototype --spike` 是对单个机制的快速测试。当你还没有任何想法时，`/brainstorm` 会有所帮助。

`modes.rigor` 默认为 `minimal`（`/start` 会根据你的描述推断层级，并在保存前显示；`/project-settings` 可随时更改）。在 `minimal` 下，一页纸的简报取代了完整的概念文档、系统分解和每个系统的 GDD。

这条路径上没有任何环节运行 `/gate-check`，因此 `project.stage` 会停留在 Concept——这是预期行为。每个 skill 在任何层级下仍然可以运行；rigor 改变的是必需的内容，而不是允许的内容。

代价是：没有 GDD 来在设计问题进入代码之前发现它们。当游戏超出一页纸简报的规模时——多个相互影响的系统、由他人实现的设计、一个团队，或一个确定的发布日期——用 `/project-settings` 提高 rigor。现有文件会留在原处，`/next-step` 会显示新层级接下来要求什么。

本指南的其余部分描述的是 `standard`/`full` 流水线。

---

## 阶段 1：概念

### 本阶段会发生什么

你从“没有想法”或“模糊的想法”出发，形成一份结构化的游戏概念文档，其中定义了支柱和玩家旅程。这是你弄清楚**要做什么**以及**为什么做**的地方。

### 阶段 1 流水线

```
/brainstorm  -->  game-concept.md  -->  /design-review  -->  /setup-engine
     |                                        |                    |
     v                                        v                    v
  10 concepts     Concept doc with       Validation          Engine pinned in
  MDA analysis    pillars, MDA,          of concept          project.yaml
  Player motiv.   core loop, USP         document
                                                                   |
                                                                   v
                                                             /prototype
                                                  (browser game, or a 1-day engine prototype)
                                                        PROCEED ↓     PIVOT → /brainstorm
                                                                   |
                                                                   v (PROCEED)
                                                             /map-systems
                                                                   |
                                                                   v
                                                            systems-index.md
                                                            (all systems, deps,
                                                             priority tiers)
```

### 第 1.1 步：使用 /brainstorm 进行头脑风暴

这是你的起点。运行头脑风暴 skill：

```
/brainstorm
```

或者带上类型提示：

```
/brainstorm roguelike deckbuilder
```

**会发生什么：** 头脑风暴 skill 使用专业工作室技术，引导你完成一个协作式的 6 阶段构思过程：

1. 询问你的兴趣、主题和约束条件
2. 生成 10 个概念种子，并进行 MDA（机制、动态、美学）分析
3. 你挑选 2-3 个最喜欢的进行深入分析
4. 执行玩家动机映射和目标受众定位
5. 你选择获胜的概念
6. 将其形式化为 `design/gdd/game-concept.md`

概念文档包括：

- 电梯演讲（一句话）
- 核心幻想（玩家想象自己在做什么）
- MDA 分解
- 目标受众（Bartle 类型、人口统计特征）
- 核心循环图
- 独特卖点
- 可比作品及其差异化
- 游戏支柱（3-5 个不可协商的设计价值观）
- 反支柱（游戏有意避免的东西）

### 第 1.2 步：审查概念（可选但推荐）

```
/design-review design/gdd/game-concept.md
```

在继续之前验证结构和完整性。

### 第 1.3 步：选择你的引擎

```
/setup-engine
```

或者指定具体引擎：

```
/setup-engine godot 4.7
```

**/setup-engine 会做什么：**

- 将引擎、语言、专家、命名约定和性能预算写入 `project.yaml`（事实来源），并镜像到 `.claude/docs/technical-preferences.md`（人类可读的旧版回退）
- 检测知识缺口（引擎版本比 LLM 训练数据更新），并建议交叉参考 `docs/engine-reference/`
- 在 `docs/engine-reference/` 中创建版本固定的参考文档

**为什么这很重要：** 一旦你设置了引擎，系统就知道该使用哪些引擎专家 agent。如果你选择 Godot，像 `godot-specialist`、`godot-gdscript-specialist` 和 `godot-shader-specialist` 这样的 agent 就会成为你的首选专家。

### 第 1.4 步：将概念分解为系统

在编写各个 GDD 之前，先枚举你的游戏需要的所有系统：

```
/map-systems
```

这会创建 `design/gdd/systems-index.md`——一份主跟踪文档，它会：

- 列出你的游戏需要的每个系统（战斗、移动、UI 等）
- 映射系统之间的依赖关系
- 分配优先级层级（MVP、垂直切片、Alpha、完整愿景）
- 确定设计顺序（基础 > 核心 > 功能 > 表现 > 打磨）

这一步在进入阶段 2 之前是**必需的**。来自 155 份游戏复盘的研究证实，跳过系统枚举会在制作中多付出 5-10 倍的代价。

### 第 1.5 步：美术圣经

```
/art-bible
```

编写 `design/art/art-bible.md`，即每个资产都遵循的视觉标识。在概念获批后运行它；`/art-bible` 建议在 `/map-systems`（第 1.4 步）之前完成。第 1–4 节在 `/gate-check pre-production` 之前需要，全部 9 节在 `/gate-check production` 之前需要。在 `standard` 下，仅当游戏有视觉资产故事时才需要；在 `minimal` 下它是可选的。

### 阶段 1 门禁

```
/gate-check systems-design
```

**通过要求：**

- `design/gdd/game-concept.md` 有内容、游戏支柱，以及一个视觉标识锚点章节（在 `minimal` 下：`design/game-brief.md` 有内容）
- 推荐：一个概念原型，其 REPORT.md 显示 PROCEED

这是 `full` 的清单。`standard` 和 `minimal` 会去掉一些项目；门禁自己的文件 `.claude/skills/gate-check/references/gate-systems-design.md` 包含完整清单以及每个层级去掉的内容。

**判定：** PASS / CONCERNS / NOT ASSESSED / FAIL。PASS 会推进阶段。对于 CONCERNS，只有在你明确接受风险时才会推进，且风险会被记录；FAIL 永远不会推进。NOT ASSESSED 意味着某个必需项无法检查。

---

## 阶段 2：系统设计

### 本阶段会发生什么

你创建所有定义游戏如何运作的设计文档。此时还没有任何代码——这是纯粹的设计。系统索引中识别出的每个系统都有自己的 GDD，逐节编写、单独审查，然后对所有 GDD 进行交叉检查以确保一致性。

### 阶段 2 流水线

```
/map-systems next  -->  /design-system  -->  /design-review
       |                     |                     |
       v                     v                     v
  Picks next system    Section-by-section     Validates 8
  from systems-index   GDD authoring          required sections
                       (incremental writes)   APPROVED/NEEDS REVISION
       |
       |  (repeat for each MVP system)
       v
/review-all-gdds
       |
       v
  Cross-GDD consistency + design theory review
  PASS / CONCERNS / NOT ASSESSED / FAIL
```

### 第 2.1 步：编写系统 GDD

使用引导式工作流，按依赖顺序设计每个系统：

```
/map-systems next
```

这会挑选优先级最高的未设计系统，并移交给 `/design-system`，后者会引导你逐节创建其 GDD。

你也可以直接设计某个特定系统：

```
/design-system combat-system
```

**/design-system 会做什么：**

1. 读取你的游戏概念、系统索引以及任何上游/下游 GDD
2. 运行技术可行性预检查（领域映射 + 可行性简报）
3. 引导你逐一完成 8 个必需的 GDD 章节
4. 每个章节遵循：上下文 > 问题 > 选项 > 决策 > 草稿 > 批准 > 写入
5. 每个章节在批准后立即写入文件（可抵御崩溃）
6. 标记与现有已批准 GDD 的冲突
7. 按类别路由到专家 agent（数学用 systems-designer，经济用 economy-designer，故事系统用 narrative-director）

**8 个必需的 GDD 章节：**

| # | 章节 | 内容 |
|---|---------|---------------|
| 1 | **概述** | 系统的一段话摘要 |
| 2 | **玩家幻想** | 玩家使用此系统时想象/感受到什么 |
| 3 | **详细规则** | 无歧义的机制规则 |
| 4 | **公式** | 每个计算，包含变量定义和范围 |
| 5 | **边界情况** | 在奇怪情况下会发生什么？明确解决。 |
| 6 | **依赖关系** | 它连接到哪些其他系统（双向） |
| 7 | **调优旋钮** | 设计师可以安全更改哪些值，以及安全范围 |
| 8 | **验收标准** | 如何测试它是否有效？具体、可衡量。 |

外加一个**游戏手感**章节：手感参考、输入响应性（毫秒/帧）、动画手感目标（启动/激活/恢复）、冲击时刻、重量感配置。

### 第 2.2 步：审查每个 GDD

在下一个系统开始之前，验证当前系统：

```
/design-review design/gdd/combat-system.md
```

检查你的 `modes.workflow` 层级要求的章节（`full` 下全部 8 节，`standard` 下 5 节）的完整性、公式清晰度、边界情况解决、双向依赖关系和可测试的验收标准。

**判定：** APPROVED / NEEDS REVISION / MAJOR REVISION NEEDED / NOT ASSESSED。只有 APPROVED 的 GDD 才应继续。

### 第 2.3 步：无需完整 GDD 的小改动

对于调优更改、小补充或不值得完整 GDD 的微调：

```
/quick-design "add 10% damage bonus for flanking attacks"
```

这会在 `design/quick-specs/` 中创建一个轻量级规格，而不是完整的 8 节 GDD。用于调优、数值更改和小补充。

### 第 2.4 步：跨 GDD 一致性审查

在所有 MVP 系统 GDD 单独获批后：

```
/review-all-gdds
```

这会同时读取所有 GDD，并运行两个分析阶段：

**阶段 1——跨 GDD 一致性：**
- 依赖双向性（A 引用 B，B 是否引用 A？）
- 系统之间的规则矛盾
- 对已重命名或已移除系统的过时引用
- 所有权冲突（两个系统声称同一职责）
- 公式范围兼容性（系统 A 的输出是否适合系统 B 的输入？）
- 验收标准交叉检查

**阶段 2——设计理论（游戏设计整体性）：**
- 竞争性进度循环（两个系统是否争夺同一奖励空间？）
- 认知负荷（同时有超过 4 个活跃系统？）
- 主导策略（一种方法使所有其他方法都变得无关紧要）
- 经济循环分析（来源和消耗是否平衡？）
- 跨系统的难度曲线一致性
- 支柱对齐和反支柱违规
- 玩家幻想连贯性

**输出：** `design/gdd/gdd-cross-review-[date].md`，带有一个判定。

### 第 2.5 步：叙事设计（如适用）

如果你的游戏有故事、传说或对话，这是构建它们的时候：

1. **世界构建**——使用 `world-builder` 定义你世界的派系、历史、地理和规则
2. **故事结构**——使用 `narrative-director` 设计故事弧线、角色弧线和叙事节拍
3. **角色表**——使用 `narrative-character-sheet.md` 模板

### 阶段 2 门禁

```
/gate-check technical-setup
```

**通过要求：**

- `design/gdd/systems-index.md` 至少列出 MVP 系统，并映射其依赖关系
- 每个 MVP 系统都有 GDD，且每个都通过 `/design-review`（没有 MAJOR REVISION NEEDED）
- 来自 `/review-all-gdds` 的跨 GDD 审查报告，其判定不是 FAIL——也不是 NOT ASSESSED，后者意味着 GDD 无法比较

这是 `full` 的清单。`standard` 和 `minimal` 会去掉一些项目；门禁自己的文件 `.claude/skills/gate-check/references/gate-technical-setup.md` 包含完整清单以及每个层级去掉的内容。

---

## 阶段 3：技术设置

### 本阶段会发生什么

你做出关键的技术决策，将其记录为架构决策记录（ADR），通过审查进行验证，并生成一份控制清单，为程序员提供扁平、可操作的规则。你还会建立 UX 基础。

### 阶段 3 流水线

```
/create-architecture  -->  /architecture-decision (x N)  -->  /architecture-review
        |                          |                                   |
        v                          v                                   v
  Master architecture       Per-decision ADRs              Validates completeness,
  document covering         in docs/architecture/          dependency ordering,
  all systems               adr-*.md                       engine compatibility
                                                                      |
                                                                      v
                                                         /create-control-manifest
                                                                      |
                                                                      v
                                                         Flat programmer rules
                                                         docs/architecture/
                                                         control-manifest.md
        Also in this phase:
        -------------------
        /ux-design  -->  /ux-review
        Accessibility requirements doc  (/ux-design accessibility)
        Interaction pattern library     (/ux-design patterns)
        /test-setup  -->  test framework + CI workflow
```

### 第 3.1 步：主架构文档

```
/create-architecture
```

在 `docs/architecture/architecture.md` 中创建总体架构文档，涵盖系统边界、数据流和集成点。

### 第 3.2 步：架构决策记录（ADR）

对于每个重要的技术决策：

```
/architecture-decision "State Machine vs Behavior Tree for NPC AI"
```

**会发生什么：** 该 skill 引导你创建一份 ADR，包含：
- 上下文和决策驱动因素
- 所有选项及其优缺点和引擎兼容性
- 选定的选项及其理由
- 后果（正面、负面、风险）
- 依赖关系（Depends On、Enables、Blocks、Ordering Note）
- 涉及的 GDD 需求（通过 TR-ID 链接）

ADR 会经历一个生命周期：Proposed > Accepted > Superseded/Deprecated。

**在门禁检查之前至少需要 3 份基础层 ADR。**

**改造现有 ADR：** 如果你已经有来自棕地项目的 ADR：

```
/architecture-decision retrofit docs/architecture/adr-005.md
```

这会检测缺少哪些模板章节，并只添加那些，绝不覆盖现有内容。

### 第 3.3 步：架构审查

```
/architecture-review
```

一起验证所有 ADR：
- ADR 依赖的拓扑排序（检测循环）
- 引擎兼容性验证
- GDD 修订标记（根据 ADR 选择标记需要更新的 GDD 章节）
- TR-ID 注册表维护（`docs/architecture/tr-registry.yaml`）

### 第 3.4 步：控制清单

```
/create-control-manifest
```

获取所有 Accepted ADR，并生成一份扁平的程序员规则表：

```
docs/architecture/control-manifest.md
```

其中包含按代码层组织的必需模式、禁止模式和护栏。之后创建的故事会嵌入清单版本日期，以便检测过时。

### 第 3.5 步：无障碍需求

使用模板创建 `design/accessibility-requirements.md`。承诺一个层级（Basic / Standard / Comprehensive / Exemplary），并填写 4 轴功能矩阵（视觉、运动、认知、听觉）。

此文档在阶段 3 中是必需的，因为 UX 规格（在阶段 4 编写）会引用此层级——它是设计前提，而不是 UX 交付物。`/ux-design accessibility` 编写它；`/ux-design patterns` 启动交互模式库（`design/ux/interaction-patterns.md`），同一个门禁也会检查它。

### 第 3.6 步：测试框架

```
/test-setup
```

搭建引擎的测试根目录、`.github/workflows/tests.yml` 和一个示例测试；预制作门禁会检查它们。一旦有系统可测试，就可以接着使用 `/test-helpers`。

### 阶段 3 门禁

```
/gate-check pre-production
```

**通过要求：**

- 引擎已配置，`project.yaml` 已填充（引擎、命名、性能），且引擎参考文档存在
- 美术圣经第 1–4 节（`design/art/art-bible.md`）
- `docs/architecture/architecture.md`、至少 3 份覆盖基础层系统的 ADR、一份 `/architecture-review` 报告和 `docs/architecture/requirements-traceability.md`
- 引擎测试根目录中的测试框架、`.github/workflows/tests.yml` 和一个示例测试（`/test-setup`）
- `design/accessibility-requirements.md` 和 `design/ux/interaction-patterns.md`（`/ux-design accessibility`、`/ux-design patterns`）

这是 `full` 的清单。`standard` 和 `minimal` 会去掉一些项目；门禁自己的文件 `.claude/skills/gate-check/references/gate-pre-production.md` 包含完整清单以及每个层级去掉的内容。

---

## 阶段 4：预制作

### 本阶段会发生什么

你为关键屏幕创建 UX 规格，为有风险的机制制作原型，将设计文档转化为可实现的故事，规划你的第一个冲刺，并构建一个证明核心循环有趣的垂直切片。

### 阶段 4 流水线

```
/ux-design  -->  /vertical-slice  -->  /create-epics  -->  /create-stories  -->  /sprint-plan
    |                   |                   |                   |                       |
    v                   v                   v                   v                       v
  UX specs       Production-quality   Epic files in       Story files in          First sprint with
  design/ux/     end-to-end build     production/         production/             prioritized stories
                 in prototypes/       epics/*/EPIC.md     epics/*/story-*.md      production/sprints/
                 PROCEED/PIVOT/KILL   (one per module)    (one per behaviour)     sprint-*.md
    |                                                          |
    v                                                          v
 /ux-review                                             /story-readiness
 (validates specs                                       (validates each story
  before epics)                                          before pickup)
                                                               |
                                                               v
                                                           /dev-story
                                                         (implements the story,
                                                          routes to right agent)
```

### 第 4.1 步：关键屏幕的 UX 规格

在编写 epic 之前，先创建 UX 规格，以便故事作者知道存在哪些屏幕以及它们必须支持哪些玩家交互。

**UX 规格：**

```
/ux-design main-menu
/ux-design core-gameplay-hud
```

三种模式：屏幕/流程、HUD 和交互模式。输出到 `design/ux/`。每个规格包括：玩家需求、布局区域、状态、交互映射、数据需求、触发的事件、无障碍、本地化。

读取你的 `accessibility-requirements.md`（在阶段 3 编写）和来自 `project.yaml` 的输入方式配置（`platform.*` 块，回退到 `technical-preferences.md`）来驱动无障碍和输入覆盖检查——无需为每个屏幕重新指定它们。

> **提示：** `/design-system` 会为每个有 UI 需求的系统发出一个 📌 UX 标记。使用这些标记作为需要规格的屏幕的检查清单。

**交互模式库：**

```
/ux-design patterns
```

在阶段 3 启动（预制作门禁会检查它）；在这里随着关键屏幕添加模式而扩展它。`design/ux/interaction-patterns.md` 包含 16 个标准控件以及游戏特定的模式（物品栏槽位、技能图标、HUD 条、对话框等），并带有动画和声音标准。

**UX 审查：**

```
/ux-review all
```

验证 UX 规格与 GDD 的对齐以及无障碍层级合规性。产生 APPROVED / NEEDS REVISION / MAJOR REVISION NEEDED 判定。

### 第 4.2 步：构建垂直切片

垂直切片是制作质量的证明，证明你可以在承诺进入完整制作之前端到端地构建完整的游戏循环。

```
/vertical-slice
```

**它证明什么：** 一个玩家从零开始，能否在几分钟内、无需开发者指导地体验核心幻想？

**它构建什么：** 一个接近制作质量的可玩构建，覆盖至少一个完整的 [开始 → 挑战 → 解决] 循环。使用真实的架构层、真实的命名约定、没有硬编码值——但不是最终的美术或音频。与引擎概念原型不同，它不会被丢弃；它展示了制作流水线的可行性。

**关于概念原型的说明：** 如果你在阶段 1（概念）运行了 `/prototype` 且其判定为 PROCEED，你已经玩过核心想法并判断它值得构建。垂直切片现在验证你能正确地构建它。它们回答的是不同的问题。如果你跳过了概念原型，现在是在投入完整切片之前先运行一个的合理时机。

**判定：** 垂直切片产生 PROCEED / PIVOT / KILL 判定，或者在还没有人完整玩过时产生 NOT ASSESSED。
- **PROCEED** → 进入第 4.3 步（epic 和故事）
- **PIVOT** → 用 `/design-system [mechanic]` 修订受影响的 GDD，然后重新运行 `/vertical-slice`
- **KILL** → 带着你学到的东西回到 `/brainstorm`

### 第 4.3 步：从设计产物创建 Epic 和故事

```
/create-epics layer: foundation
/create-stories [epic-slug]   # repeat for each epic
/create-epics layer: core
/create-stories [epic-slug]   # repeat for each core epic
```

`/create-epics` 读取你的 GDD、ADR 和架构来定义 epic 范围——每个架构模块一个 epic。然后 `/create-stories` 将每个 epic 分解为 `production/epics/[slug]/` 中可实现的故事文件。每个故事嵌入：
- GDD 需求引用（TR-ID，而不是引用文本——保持新鲜）
- ADR 引用（仅来自 Accepted ADR；Proposed ADR 会导致 `Status: Blocked`）
- 控制清单版本日期（用于过时检测）
- 引擎特定的实现说明
- 来自 GDD 的验收标准

一旦故事存在，运行 `/dev-story [story-path]` 来实现一个——它会自动路由到正确的程序员 agent。

### 第 4.4 步：在领取前验证故事

```
/story-readiness production/epics/combat/story-combat-damage-calc.md
```

检查：设计完整性、架构覆盖、范围清晰度、完成定义。判定：READY / NEEDS WORK / BLOCKED / NOT ASSESSED。

### 第 4.5 步：工作量估算

```
/estimate production/epics/combat/story-combat-damage-calc.md
```

提供带风险评估的工作量估算。

### 第 4.6 步：规划你的第一个冲刺

```
/sprint-plan new
```

**会发生什么：** `producer` agent 协作进行冲刺规划：
- 询问冲刺目标和可用时间
- 将目标分解为 Must Have / Should Have / Nice to Have 任务
- 识别风险和阻塞项
- 创建 `production/sprints/sprint-001.md`
- 填充 `production/sprint-status.yaml`（机器可读的故事跟踪）

### 第 4.7 步：垂直切片（推荐）

在进入制作之前，构建并试玩一个垂直切片：

- 一个完整的端到端核心循环，从头到尾可玩
- 有代表性的质量（不是所有东西都是占位符）
- 在至少 1 次有记录的会话中无引导地游玩（推荐 3 次以上）
- 编写试玩报告（`/playtest-report`）

`/gate-check production` 将其视为推荐而非阻塞：跳过的切片是 CONCERNS，没有人玩过的切片是 NOT ASSESSED，构建了但损坏或不有趣的切片是 FAIL。在 `workflow: minimal` 下，切片项目会被去掉：门禁改为询问当前构建的核心循环是否有趣且能端到端运行。

### 阶段 4 门禁

```
/gate-check production
```

**通过要求：**

- `production/sprints/` 中的第一个冲刺计划，以及 `production/epics/` 下的基础层和核心层 epic 及其故事
- 完整的美术圣经（全部 9 节），并记录其 AD-ART-BIBLE 签署
- 每个 MVP GDD 完整、主架构文档、基础层和核心层 ADR 为 `Accepted`，以及控制清单
- 关键屏幕（主菜单、HUD、暂停菜单）的 UX 规格通过了 `/ux-review`
- 推荐而非阻塞：构建了垂直切片并在至少一次有记录的会话中游玩过。跳过 → CONCERNS；构建了但损坏或不有趣 → FAIL；构建了但尚未游玩 → NOT ASSESSED

这是 `full` 的清单。`standard` 和 `minimal` 会去掉一些项目；门禁自己的文件 `.claude/skills/gate-check/references/gate-production.md` 包含完整清单以及每个层级去掉的内容。

---

## 阶段 5：制作

### 本阶段会发生什么

这是核心制作循环。你以冲刺为单位工作（通常 1-2 周），逐个故事实现功能、跟踪进度，并通过结构化的完成审查关闭故事。此阶段重复进行，直到你的游戏内容完整。

### 阶段 5 流水线（每个冲刺）

```
/sprint-plan new  -->  /story-readiness  -->  implement  -->  /story-done
       |                     |                    |                |
       v                     v                    v                v
  Sprint created       Story validated      Code written     8-phase review:
  sprint-status.yaml   READY verdict        Tests pass       verify criteria,
  populated                                                  check deviations,
                                                             update story status
       |
       |  (repeat per story until sprint complete)
       v
  /sprint-status  (quick 30-line snapshot anytime)
  /scope-check    (if scope is growing)
  /retrospective  (at sprint end)
```

### 第 5.1 步：故事生命周期

制作阶段以**故事生命周期**为中心：

```
/story-readiness  -->  implement  -->  /story-done  -->  next story
```

**1. 故事就绪：** 在领取故事之前，验证它：

```
/story-readiness production/epics/combat/story-combat-damage-calc.md
```

这会检查设计完整性、架构覆盖、ADR 状态（如果 ADR 仍为 Proposed 则阻塞）、控制清单版本（如果过时则警告）和范围清晰度。判定：READY / NEEDS WORK / BLOCKED / NOT ASSESSED。

**2. 实现：** 与合适的 agent 合作：

- `gameplay-programmer` 用于 gameplay 系统
- `engine-programmer` 用于核心引擎工作
- `ai-programmer` 用于 AI 行为
- `network-programmer` 用于多人游戏
- `ui-programmer` 用于 UI 代码
- `tools-programmer` 用于开发工具

所有 agent 都遵循协作协议：它们阅读设计文档、提出澄清问题、呈现架构选项、获得你的批准，然后实现。

**3. 故事完成：** 当一个故事完成时：

```
/story-done production/epics/combat/story-combat-damage-calc.md
```

这会运行一个 8 阶段的完成审查：
1. 找到并阅读故事文件
2. 加载引用的 GDD、ADR 和控制清单
3. 验证验收标准（可自动检查、手动、延迟）
4. 检查 GDD/ADR 偏差（BLOCKING / ADVISORY / OUT OF SCOPE）
5. 提示进行代码审查
6. 生成完成报告（COMPLETE / COMPLETE WITH NOTES / BLOCKED）
7. 更新故事 `Status: Complete` 并附上完成说明
8. 呈现下一个就绪的故事

审查期间发现的技术债务会记录到 `docs/tech-debt-register.md`。

### 第 5.2 步：冲刺跟踪

随时检查进度：

```
/sprint-status
```

从 `production/sprint-status.yaml` 读取的快速 30 行快照。

如果范围在增长：

```
/scope-check production/sprints/sprint-003.md
```

这将当前范围与原始计划进行比较，标记范围增加，并建议削减。

### 第 5.3 步：内容跟踪

```
/content-audit
```

将 GDD 指定的内容与已实现的内容进行比较。及早发现内容缺口。

### 第 5.4 步：设计变更传播

当故事创建后 GDD 发生变化时：

```
/propagate-design-change design/gdd/combat-system.md
```

对 GDD 进行 git diff，找到受影响的 ADR，生成影响报告，并引导你完成 Superseded/更新/保留决策。

### 第 5.5 步：多系统功能（团队编排）

对于跨多个领域的功能，使用团队 skill：

```
/team-combat "healing ability with HoT and cleanse"
/team-narrative "Act 2 story content"
/team-ui "inventory screen redesign"
/team-level "forest dungeon level"
/team-audio "combat audio pass"
```

每个团队 skill 协调一个 6 阶段的协作工作流：
1. **设计**——game-designer 提问、呈现选项
2. **架构**——lead-programmer 提出代码结构
3. **并行实现**——专家同时工作
4. **集成**——gameplay-programmer 将所有内容连接起来
5. **验证**——qa-tester 根据验收标准运行
6. **报告**——协调者总结状态

编排是自动化的，但**决策点仍由你掌握**。

### 第 5.6 步：冲刺审查和下一个冲刺

在冲刺结束时：

```
/retrospective
```

分析计划与完成情况、速度、阻塞项和可操作的改进。

然后规划下一个冲刺：

```
/sprint-plan new
```

### 第 5.7 步：里程碑审查

在里程碑检查点：

```
/milestone-review "alpha"
```

产生功能完整性、质量指标、风险评估和 go/no-go 建议。

### 阶段 5 门禁

```
/gate-check polish
```

**通过要求：**

- 每个核心 GDD 机制已实现，且主游戏路径可端到端游玩
- 引擎测试根目录中的测试覆盖逻辑和集成故事，并通过
- `production/qa/` 中的冒烟检查报告为 PASS 或 PASS WITH WARNINGS
- 一次 `/team-qa` 签署（APPROVED 或 APPROVED WITH CONDITIONS）
- 至少 3 次有记录的试玩会话（新玩家、中期游戏、难度曲线），且趣味假设得到验证或修订
- 没有未解决的 S1 严重 bug，且性能在预算内

这是 `full` 的清单。`standard` 和 `minimal` 会去掉一些项目；门禁自己的文件 `.claude/skills/gate-check/references/gate-polish.md` 包含完整清单以及每个层级去掉的内容。

---

## 阶段 6：打磨

### 本阶段会发生什么

你的游戏功能完整。现在你要让它变好。此阶段专注于性能、平衡、无障碍、音频、视觉打磨和试玩。

### 阶段 6 流水线

```
/perf-profile  -->  /balance-check  -->  /asset-audit  -->  /playtest-report (x3)
       |                  |                    |                    |
       v                  v                    v                    v
  Profile CPU/GPU    Analyze formulas     Verify naming,      Cover: new player,
  memory, optimize   and data for         formats, sizes      mid-game, difficulty
  bottlenecks        broken progressions                      curve

  /tech-debt  -->  /team-polish
       |                |
       v                v
  Track and        Coordinated pass:
  prioritize       performance + art +
  debt items       audio + UX + QA

  /security-audit  -->  /localize qa  -->  /release-checklist  -->  /write-changelog
                        (per language)                           + /patch-notes
  Release readiness: the Polish -> Release gate checks all four.
```

### 第 6.1 步：性能分析

```
/perf-profile
```

引导你进行结构化的性能分析：
- 建立目标（FPS、内存、平台）
- 按影响排序识别瓶颈
- 生成可操作的优化任务，包含代码位置和预期收益

### 第 6.2 步：平衡分析

```
/balance-check assets/data/combat_damage.json
```

分析平衡数据中的统计异常值、损坏的进度曲线、退化策略和经济失衡。

### 第 6.3 步：资产审计

```
/asset-audit
```

验证所有资产的命名约定、文件格式标准和大小预算。

### 第 6.4 步：试玩（必需：3 次会话）

```
/playtest-report
```

生成结构化的试玩报告。需要三次会话，涵盖：
- 新玩家体验
- 中期游戏系统
- 难度曲线

### 第 6.5 步：技术债务评估

```
/tech-debt
```

扫描 TODO/FIXME/HACK 注释、代码重复、过于复杂的函数、缺失的测试和过时的依赖。每个项目都会被分类和排序。

### 第 6.6 步：协调打磨

```
/team-polish "combat system"
```

并行协调 4 位专家：
1. 性能优化（performance-analyst 列出优化项；活跃集合中的程序员实现它们——在 `team.size: individual` 下，没有活跃的程序员，列表会交给 `/dev-story`）
2. 视觉打磨（technical-artist）
3. 音频打磨（sound-designer）
4. 手感/爽感（gameplay-programmer + technical-artist）

你设定优先级；团队在每一步都获得你的批准后执行。

### 第 6.7 步：本地化和无障碍

```
/localize scan
```

扫描硬编码字符串、破坏翻译的拼接、未考虑扩展的文本以及缺失的语言文件。

无障碍根据阶段 3 的无障碍需求文档中承诺的层级进行审计。

### 第 6.8 步：安全审计

```
/security-audit
```

在 `standard` 和 `full` 下是发布门禁所必需的：最新的报告必须没有未解决的 CRITICAL 或 HIGH 发现。推荐为 NOT ASSESSED 的报告会使门禁的安全项为 NOT ASSESSED。

### 第 6.9 步：本地化 QA

```
/localize qa
```

为你发布的每种语言运行它。在 `full` 下，发布门禁需要每种语言都 PASS（或 PASS WITH CONDITIONS）；没有人检查过的语言是 NOT ASSESSED。

### 第 6.10 步：发布检查清单

```
/release-checklist all
```

参数是平台范围（`pc`、`console`、`mobile` 或 `all`），而不是版本。

生成一份全面的发布前检查清单，涵盖：
- 构建验证（所有平台编译并运行）
- 认证要求（平台特定）
- 商店元数据（描述、截图、预告片）
- 法律合规（EULA、隐私政策、评级）
- 存档兼容性
- 分析验证

### 第 6.11 步：变更日志和补丁说明

```
/patch-notes v1.0.0
```

从 git 历史和冲刺数据生成玩家友好的补丁说明。将开发者语言翻译成玩家语言。

```
/write-changelog v1.0.0
```

生成内部变更日志（更技术性，面向团队）。

发布门禁需要变更日志或补丁说明已起草，所以现在就写；`/team-release` 在发布为 GO 后发布它们。

### 阶段 6 门禁

```
/gate-check release
```

**通过要求：**

- 每个里程碑功能已实现且内容完整
- 一份 QA 测试计划和一次 QA 签署，以及每个 Must Have 故事的测试证据（UI：保留的截图；视觉/手感：截图加负责人签署）
- 发布候选版本的冒烟检查 PASS，且测试套件通过
- 运行了 `/balance-check`，完成了发布检查清单，且变更日志或补丁说明已起草
- 没有未解决的 S1–S3 bug，最新的 `/security-audit` 没有未解决的 CRITICAL 或 HIGH 发现，且你发布的每种语言都有 `/localize qa` 通过

这是 `full` 的清单。`standard` 和 `minimal` 会去掉一些项目；门禁自己的文件 `.claude/skills/gate-check/references/gate-release.md` 包含完整清单以及每个层级去掉的内容。

---

## 阶段 7：发布

### 本阶段会发生什么

你的游戏已打磨、测试并准备就绪。现在你发布它。

### 阶段 7 流水线

```
/launch-checklist  -->  /team-release
        |                      |
        v                      v
  Full cross-department    Coordinate:
  validation (Go/No-Go     build, QA sign-off,
  per department)          deployment, launch

  The release checklist, security audit and patch notes are done in Polish,
  before /gate-check release.   Also: /hotfix, /day-one-patch
```

### 第 7.1 步：发布就绪（完整验证）

```
/launch-checklist
```

完整的跨部门验证：

| 部门 | 检查内容 |
|-----------|---------------|
| **工程** | 构建稳定性、崩溃率、内存泄漏、加载时间 |
| **设计** | 功能完整性、教程流程、难度曲线 |
| **美术** | 资产质量、缺失的纹理、LOD 级别 |
| **音频** | 缺失的声音、混音级别、空间音频 |
| **QA** | 按严重程度划分的未解决 bug 数量、回归套件通过率 |
| **叙事** | 对话完整性、传说一致性、拼写错误 |
| **本地化** | 所有字符串已翻译、无截断、语言测试 |
| **无障碍** | 合规检查清单、辅助功能测试 |
| **商店** | 元数据完整、截图已批准、定价已设定 |
| **营销** | 新闻资料包就绪、发布预告片、社交媒体已排期 |
| **社区** | 补丁说明草稿、FAQ 已准备、支持渠道就绪 |
| **基础设施** | 服务器已扩展、CDN 已配置、监控已启用 |
| **法律** | EULA 已定稿、隐私政策、COPPA/GDPR 合规 |

任何文件都无法确定的事项——EULA、定价、值班表——会在每个章节询问一次：是、否、尚未或 N/A。“否”或“尚未”是失败项。总体状态为 READY、CONDITIONAL（仅剩有变通方案或已接受风险的项目）、NOT ASSESSED（某些事项仍未确认）或 NOT READY（某个阻塞项失败）。

### 第 7.2 步：协调发布

```
/team-release
```

通过以下步骤协调 release-manager、QA 和 DevOps：
1. 发布前验证
2. 构建管理
3. 最终 QA 签署
4. 部署准备
5. Go/No-Go 决策

### 第 7.3 步：发布

当你推送到 `main` 或 `release/*` 分支时，`validate-push` hook 会警告你。这是有意为之——发布推送应该是深思熟虑的：

```bash
git tag v1.0.0
git push origin main --tags
```

### 第 7.4 步：发布后

**热修复工作流**用于关键的生产 bug：

```
/hotfix "Players losing save data when inventory exceeds 99 items"
```

绕过正常的冲刺流程，并带有完整的审计跟踪：
1. 创建一个热修复分支
2. 实现修复
3. 确保修复被回移植到 `main`（主干）
4. 记录事件

**复盘**在发布稳定后：

```
Ask Claude to create a post-mortem using the template at
.claude/docs/templates/post-mortem.md
```

---

## 横切关注点

这些主题适用于所有阶段。

### 总监审查模式

总监门禁是在关键工作流步骤审查你工作的专家 agent。**默认情况下没有运行任何门禁。** `modes.review_mode` 跟随 `modes.rigor`，而默认的 rigor `rigor: minimal` 给出 `solo`。

| 模式 | 运行什么 | 默认在 | 最适合 |
|------|-----------|-------------------|----------|
| `full` | 每一步都运行所有总监门禁 | `rigor: full` | 工作室规模的项目、学习系统 |
| `lean` | 仅在阶段转换时运行总监（`/gate-check`） | `rigor: standard` | 有经验的开发者 |
| `solo` | 无总监审查 | `rigor: minimal` | 个人项目、game jam、原型 |

**更改它**使用 `/project-settings modes.review_mode=lean`（写入 `project.yaml`；显式值优先于 rigor），或 `/project-settings --local modes.review_mode=full` 仅用于你的机器。`/start` 不会设置它。

**为单次运行覆盖**而不更改你的设置：

```
/brainstorm space horror --review full
/architecture-decision --review solo
```

`--review` 标志适用于所有使用门禁的 skill。以下第一个被设置的生效：该标志、`project.local.yaml`、`project.yaml`、旧版的 `production/review-mode.txt`，然后是 rigor 默认值。旧版本遗留的 `review-mode.txt` 仍会覆盖 rigor——如果模式让你感到意外，请删除它。

完整的门禁定义和检查模式：`.claude/docs/director-gates.md`

---

### 协作协议

这个系统是**用户驱动的协作式**，而不是自主式的。

**模式：** 问题 > 选项 > 决策 > 草稿 > 批准

每次 agent 交互都遵循这个模式：
1. Agent 提出澄清问题
2. Agent 呈现 2-4 个选项，附带权衡和理由
3. 你做出决定
4. Agent 根据你的决定起草
5. 你审查并完善
6. Agent 在写入前询问“我可以将其写入 [filepath] 吗？”

完整协议及示例见 `docs/COLLABORATIVE-DESIGN-PRINCIPLE.md`。

### AskUserQuestion 工具

Agent 使用 `AskUserQuestion` 工具进行结构化的选项呈现。模式是先解释后捕获：先在对话文本中进行完整分析，然后为决策提供一个干净的 UI 选择器。用于设计选择、架构决策和战略问题。不要用于开放式发现性问题或简单的 yes/no 确认。

### Agent 协调（3 层层级）

```
Tier 1 (Directors):    creative-director, technical-director, producer
                                          |
Tier 2 (Leads):        game-designer, lead-programmer, art-director,
                       audio-director, narrative-director, qa-lead,
                       release-manager, localization-lead
                                          |
Tier 3 (Specialists):  gameplay-programmer, engine-programmer,
                       ai-programmer, network-programmer, ui-programmer,
                       tools-programmer, systems-designer, level-designer,
                       economy-designer, world-builder, writer,
                       technical-artist, sound-designer, ux-designer,
                       qa-tester, performance-analyst, devops-engineer,
                       analytics-engineer, accessibility-specialist,
                       live-ops-designer, prototyper, security-engineer,
                       community-manager, godot-specialist,
                       godot-gdscript-specialist, godot-shader-specialist,
                       godot-csharp-specialist, godot-gdextension-specialist,
                       unity-specialist, unity-dots-specialist,
                       unity-shader-specialist, unity-addressables-specialist,
                       unity-ui-specialist, unreal-specialist,
                       ue-blueprint-specialist, ue-gas-specialist,
                       ue-replication-specialist, ue-umg-specialist
```

**协调规则：**
- 垂直委托：总监 > 负责人 > 专家。对于复杂决策，绝不跳过层级。
- 水平咨询：同一层级的 agent 可以互相咨询，但不得在其领域之外做出有约束力的决策。
- 冲突解决：设计冲突交给 `creative-director`。技术冲突交给 `technical-director`。范围冲突交给 `producer`。
- 不得单方面进行跨领域更改。

### 自动化 Hook（安全网）

系统有 15 个自动运行的 hook：

| Hook | 触发条件 | 作用 |
|------|---------|-------------|
| `session-start.sh` | 会话开始 | 显示分支、最近的提交、检测 active.md 以进行恢复 |
| `detect-gaps.sh` | 会话开始 | 检测新项目（无引擎、无概念）并建议 `/start` |
| `pre-compact.sh` | 压缩之前 | 记录压缩（其输出不会到达 Claude） |
| `notify.sh` | 权限提示，或空闲约一分钟 | 通过 PowerShell 显示 Windows 通知 |
| `validate-commit.sh` | 提交之前 | 检查设计文档章节、有效 JSON、硬编码值、TODO 格式 |
| `validate-push.sh` | 推送、打标签、合并或部署之前 | 对推送到 main、master 或 release/*，以及 `git tag`、`git merge`、`gh release`、`butler push` 和 `steamcmd +run_app_build` 发出警告 |
| `validate-read.sh` | 读取文件之前 | 拒绝整文件读取超过 40 KB 的设计文档，并以其标题作为回答 |
| `validate-write.sh` | 写入文件之前 | 当写入会破坏 skill 声明的规则时发出警告（从不阻塞） |
| `validate-registry.sh` | 写入实体或 TR-ID 注册表之前 | 当条目会被删除或重新编号，或状态不在标题的列表中时发出警告 |
| `validate-assets.sh` | 写入文件之后 | 检查数据文件 JSON，以及 Godot 的 `assets/` 中的资产命名 |
| `validate-skill-change.sh` | 写入 skill 文件 | 建议在 `.claude/skills/` 更改后运行 `/skill-test` |
| `log-agent.sh` | Agent 开始 | 记录 agent 调用以用于审计跟踪 |
| `log-agent-stop.sh` | Agent 停止 | 完成 agent 审计跟踪（开始 + 停止） |
| `validate-agent-artifact.sh` | Agent 停止 | 当子 agent 停止时未写入其简报指定的文件时发出警告 |
| `session-stop.sh` | **每次响应结束** | 在后台进行会话日志记录和子 agent 生成计数。尽管名字如此，它每次响应触发一次，而不是每次会话一次。 |

### 上下文韧性

**会话状态文件：** `production/session-state/active.md` 是一个活的检查点。在每个重要里程碑之后更新它。在任何中断（压缩、崩溃、`/clear`）之后，首先读取此文件。

**增量写入：** 创建多章节文档时，在每个章节批准后立即将其写入文件。这意味着已完成的章节能在崩溃和上下文压缩中存活。关于已写入章节的先前讨论可以安全地压缩。

**自动恢复：** `session-start.sh` hook 会自动检测并预览 `active.md`，并在每次压缩后再次运行，因此当对话被总结时检查点会回来。

**冲刺状态跟踪：** `production/sprint-status.yaml` 是机器可读的故事跟踪器。由 `/sprint-plan`（初始化）和 `/story-done`（状态更新）写入。由 `/sprint-status`、`/next-step` 和 `/story-done`（下一个故事）读取。消除了脆弱的 markdown 扫描。

### 棕地采用

对于已有一些产物的现有项目：

```
/adopt
```

或针对性：

```
/adopt gdds
/adopt adrs
/adopt stories
/adopt infra
```

这会审计现有产物的**格式**（而非存在性），将缺口分类为 BLOCKING/HIGH/MEDIUM/LOW，构建有序的迁移计划，并写入 `docs/adoption-plan-[date].md`。核心原则：迁移而非替换——它从不重新生成现有工作，只填补缺口。

单个 skill 也支持改造模式：

```
/design-system retrofit design/gdd/combat-system.md
/architecture-decision retrofit docs/architecture/adr-005.md
```

这些检测哪些章节存在与缺失，并只填补缺口。

### 门禁系统

阶段门禁是正式的检查点。运行 `/gate-check` 并指定你正在进入的阶段：

```
/gate-check systems-design       # Concept -> Systems Design
/gate-check technical-setup      # Systems Design -> Technical Setup
/gate-check pre-production       # Technical Setup -> Pre-Production
/gate-check production           # Pre-Production -> Production
/gate-check polish               # Production -> Polish
/gate-check release              # Polish -> Release
```

**判定：**
- **PASS**——所有要求满足，进入下一阶段
- **CONCERNS**——发现风险；只有在你明确接受它们时阶段才会推进，且接受的风险会被记录
- **NOT ASSESSED**——某个必需项无法检查；报告会指出它，因此提供它并重新运行
- **FAIL**——要求未满足，以具体的补救措施阻止推进

当门禁通过——或你接受 CONCERNS 判定的风险——`project.yaml` 中的 `project.stage` 会被更新（仅在那时；FAIL 永远不会推进它）——并镜像到 `production/stage.txt`。在 `standard` 和 `full` 下，阶段驱动状态行和 `/next-step`；在 `minimal` 下，它们改为遵循简报和故事。

### 反向文档

对于存在但没有设计文档的代码（棕地采用后很常见）：

```
/reverse-document design src/gameplay/combat/
```

读取现有代码并从中生成 GDD 格式的设计文档。

---

## 附录 A：Agent 快速参考

### “我需要做 X——该用哪个 agent？”

| 我需要…… | Agent | 层级 |
|-------------|-------|------|
| 想出一个游戏点子 | `/brainstorm` skill | -- |
| 设计一个游戏机制 | `game-designer` | 2 |
| 设计具体的公式/数值 | `systems-designer` | 3 |
| 设计一个游戏关卡 | `level-designer` | 3 |
| 设计掉落表 / 经济 | `economy-designer` | 3 |
| 构建世界传说 | `world-builder` | 3 |
| 编写对话 | `writer` | 3 |
| 规划故事 | `narrative-director` | 2 |
| 规划冲刺 | `producer` | 1 |
| 做出创意决策 | `creative-director` | 1 |
| 做出技术决策 | `technical-director` | 1 |
| 实现 gameplay 代码 | `gameplay-programmer` | 3 |
| 实现核心引擎系统 | `engine-programmer` | 3 |
| 实现 AI 行为 | `ai-programmer` | 3 |
| 实现多人游戏 | `network-programmer` | 3 |
| 实现 UI | `ui-programmer` | 3 |
| 构建开发工具 | `tools-programmer` | 3 |
| 审查代码架构 | `lead-programmer` | 2 |
| 创建着色器 / VFX | `technical-artist` | 3 |
| 定义视觉风格 | `art-director` | 2 |
| 定义音频风格 | `audio-director` | 2 |
| 设计音效 | `sound-designer` | 3 |
| 设计 UX 流程 | `ux-designer` | 3 |
| 编写测试用例 | `qa-tester` | 3 |
| 规划测试策略 | `qa-lead` | 2 |
| 分析性能 | `performance-analyst` | 3 |
| 设置 CI/CD | `devops-engineer` | 3 |
| 设计分析 | `analytics-engineer` | 3 |
| 检查无障碍 | `accessibility-specialist` | 3 |
| 规划实时运营 | `live-ops-designer` | 3 |
| 管理发布 | `release-manager` | 2 |
| 管理本地化 | `localization-lead` | 2 |
| 快速制作原型 | `prototyper` | 3 |
| 审计安全 | `security-engineer` | 3 |
| 与玩家沟通 | `community-manager` | 3 |
| Godot 特定帮助 | `godot-specialist` | 3 |
| GDScript 特定帮助 | `godot-gdscript-specialist` | 3 |
| Godot 着色器帮助 | `godot-shader-specialist` | 3 |
| GDExtension 模块 | `godot-gdextension-specialist` | 3 |
| Unity 特定帮助 | `unity-specialist` | 3 |
| Unity DOTS/ECS | `unity-dots-specialist` | 3 |
| Unity 着色器/VFX | `unity-shader-specialist` | 3 |
| Unity Addressables | `unity-addressables-specialist` | 3 |
| Unity UI Toolkit | `unity-ui-specialist` | 3 |
| Unreal 特定帮助 | `unreal-specialist` | 3 |
| Unreal GAS | `ue-gas-specialist` | 3 |
| Unreal Blueprints | `ue-blueprint-specialist` | 3 |
| Unreal 复制 | `ue-replication-specialist` | 3 |
| Unreal UMG/CommonUI | `ue-umg-specialist` | 3 |

### Agent 层级

```
                    creative-director / technical-director / producer
                                         |
          ---------------------------------------------------------------
          |            |           |           |          |        |       |
    game-designer  lead-prog  art-dir  audio-dir  narr-dir  qa-lead  release-mgr
          |            |           |           |          |        |        |
     specialists  programmers  tech-art  snd-design  writer   qa-tester  devops
     (systems,    (gameplay,             (sound)     (world-  (perf,     (analytics,
      economy,     engine,                           builder)  access.)   security)
      level)       ai, net,
                   ui, tools)
```

**升级规则：** 如果两个 agent 意见不一致，向上走。设计冲突交给 `creative-director`。技术冲突交给 `technical-director`。范围冲突交给 `producer`。

---

## 附录 B：斜杠命令快速参考

### 按类别划分的全部 75 个命令

#### 入门和导航（7）

| 命令 | 用途 | 阶段 |
|---------|---------|-------|
| `/start` | 引导式入门，路由到正确的工作流 | 任意（首次会话） |
| `/next-step` | 上下文感知的“我下一步做什么？” | 任意 |
| `/project-stage-detect` | 完整项目审计以确定当前阶段 | 任意 |
| `/setup-engine` | 配置引擎、固定版本、设置偏好 | 1 |
| `/adopt` | 棕地审计和迁移计划 | 任意（现有项目） |
| `/project-settings` | 查看或更改项目配置（rigor、审查模式……） | 任意 |
| `/skill-improve` | 通过测试-修复-重测循环改进 skill | 任意 |

#### 游戏设计（6）

| 命令 | 用途 | 阶段 |
|---------|---------|-------|
| `/brainstorm` | 带 MDA 分析的协作式构思 | 1 |
| `/map-systems` | 将概念分解为系统索引 | 1-2 |
| `/design-system` | 引导式逐节 GDD 编写 | 2 |
| `/quick-design` | 小改动的轻量级规格 | 2+ |
| `/review-all-gdds` | 跨 GDD 一致性和设计理论审查 | 2 |
| `/propagate-design-change` | 找到受 GDD 更改影响的 ADR/故事 | 5 |

#### UX 和界面（2）

| 命令 | 用途 | 阶段 |
|---------|---------|-------|
| `/ux-design` | 编写 UX 规格（屏幕/流程、HUD、模式） | 3-4 |
| `/ux-review` | 验证 UX 规格的无障碍和 GDD 对齐 | 4 |

#### 架构（4）

| 命令 | 用途 | 阶段 |
|---------|---------|-------|
| `/create-architecture` | 主架构文档 | 3 |
| `/architecture-decision` | 创建或改造 ADR | 3 |
| `/architecture-review` | 验证所有 ADR、依赖排序 | 3 |
| `/create-control-manifest` | 从 Accepted ADR 生成扁平的程序员规则 | 3 |

#### 故事和冲刺（8）

| 命令 | 用途 | 阶段 |
|---------|---------|-------|
| `/create-epics` | 将 GDD + ADR 转化为 epic（每个模块一个） | 4 |
| `/create-stories` | 将单个 epic 分解为故事文件 | 4 |
| `/dev-story` | 实现一个故事——路由到正确的程序员 agent | 5 |
| `/sprint-plan` | 创建或管理冲刺计划 | 4-5 |
| `/sprint-status` | 快速 30 行冲刺快照 | 5 |
| `/story-readiness` | 验证故事是否已准备好实现 | 4-5 |
| `/story-done` | 8 阶段故事完成审查 | 5 |
| `/estimate` | 带风险评估的工作量估算 | 4-5 |

#### 审查和分析（13）

| 命令 | 用途 | 阶段 |
|---------|---------|-------|
| `/design-review` | 根据 8 节标准验证 GDD | 1-2 |
| `/code-review` | 架构代码审查 | 5+ |
| `/balance-check` | 游戏平衡公式分析 | 5-6 |
| `/asset-audit` | 资产命名、格式、大小验证 | 6 |
| `/asset-spec` | 每个资产的视觉规格和 AI 生成提示 | 5-6 |
| `/content-audit` | GDD 指定内容与已实现内容的对比 | 5 |
| `/consistency-check` | 跨 GDD 实体和公式不一致扫描 | 2+ |
| `/scope-check` | 范围蔓延检测 | 5 |
| `/perf-profile` | 性能分析工作流 | 6 |
| `/tech-debt` | 技术债务扫描和排序 | 6 |
| `/gate-check` | 正式阶段门禁，带 PASS/CONCERNS/NOT ASSESSED/FAIL | 所有转换 |
| `/reverse-document` | 从现有代码生成设计文档 | 任意 |
| `/security-audit` | 安全漏洞审计（存档、网络、输入） | 6 |

#### QA 和测试（9）

| 命令 | 用途 | 阶段 |
|---------|---------|-------|
| `/qa-plan` | 为冲刺或功能生成 QA 测试计划 | 5 |
| `/smoke-check` | QA 交接前的关键路径冒烟测试门禁 | 5-6 |
| `/soak-test` | 长时间游玩会话的浸泡测试协议 | 6 |
| `/regression-suite` | 映射测试覆盖，识别缺少回归测试的已修复 bug | 5-6 |
| `/test-setup` | 搭建测试框架和 CI/CD 流水线 | 3 |
| `/test-helpers` | 生成引擎特定的测试辅助库 | 3-5 |
| `/test-evidence-review` | 测试文件和手动证据的质量审查 | 5 |
| `/test-flakiness` | 从 CI 日志检测非确定性测试 | 5-6 |
| `/skill-test` | 验证 skill 文件的结构和行为正确性 | 任意 |

#### 制作管理（7）

| 命令 | 用途 | 阶段 |
|---------|---------|-------|
| `/milestone-review` | 里程碑进度和 go/no-go | 5 |
| `/retrospective` | 冲刺回顾分析 | 5 |
| `/bug-report` | 创建结构化 bug 报告 | 5+ |
| `/bug-triage` | 重新评估未解决 bug 的优先级、严重程度和负责人 | 5+ |
| `/playtest-report` | 结构化试玩会话报告 | 4-6 |
| `/cut` | 为完成游戏而做的削减和打磨清单；为出售游戏而设的冻结日期 | 5-6 |
| `/onboard` | 引导新团队成员入门 | 任意 |

#### 发布（6）

| 命令 | 用途 | 阶段 |
|---------|---------|-------|
| `/release-checklist` | 发布前验证 | 6 |
| `/launch-checklist` | 完整的跨部门发布就绪 | 7 |
| `/write-changelog` | 自动生成内部变更日志 | 6 |
| `/patch-notes` | 面向玩家的补丁说明 | 6 |
| `/hotfix` | 紧急修复工作流 | 7+ |
| `/day-one-patch` | 针对金盘后发现的问题的范围限定补丁 | 7+ |

#### 创意（4）

| 命令 | 用途 | 阶段 |
|---------|---------|-------|
| `/prototype` | 一款可玩的浏览器游戏，或一个一次性的引擎原型 | 1 |
| `/art-bible` | 引导式美术圣经编写——视觉标识规格 | 1-4 |
| `/vertical-slice` | 制作前的制作质量端到端构建 | 4 |
| `/localize` | 字符串提取和验证 | 6-7 |

#### 团队编排（9）

| 命令 | 用途 | 阶段 |
|---------|---------|-------|
| `/team-combat` | 战斗功能：从设计到实现 | 5 |
| `/team-narrative` | 叙事内容：从结构到对话 | 5 |
| `/team-ui` | UI 功能：从 UX 规格到打磨后的实现 | 5 |
| `/team-level` | 关卡：从布局到布置好的遭遇 | 5 |
| `/team-audio` | 音频：从方向到已实现的事件 | 5-6 |
| `/team-polish` | 协调打磨：性能 + 美术 + 音频 + QA | 6 |
| `/team-release` | 发布协调：构建 + QA + 部署 | 7 |
| `/team-live-ops` | 实时运营规划：季节性活动、战斗通行证、留存 | 7+ |
| `/team-qa` | 完整 QA 周期：策略、执行、覆盖、签署 | 6-7 |

---

## 附录 C：常见工作流

### 工作流 1：“我刚开始，还没有游戏想法”

```
1. /start (routes you based on where you are)
2. /brainstorm (collaborative ideation, pick a concept)
3. /setup-engine (pin engine and version)
4. /design-review on concept doc (optional, recommended)
5. /map-systems (decompose concept into systems with deps and priorities)
6. /gate-check systems-design (verify you're ready for Systems Design)
7. /design-system per system (guided GDD authoring)
```

### 工作流 2：“我有设计，想开始写代码”

```
1. /design-review on each GDD (make sure they're solid)
2. /review-all-gdds (cross-GDD consistency)
3. /gate-check technical-setup
4. /create-architecture + /architecture-decision (per major decision)
5. /architecture-review
6. /create-control-manifest
7. /art-bible (sections 1–4 now) + /test-setup + /ux-design accessibility + /ux-design patterns
8. /gate-check pre-production
9. /ux-design per key screen + /ux-review
10. /vertical-slice (recommended before committing to epics)
11. /create-epics layer: foundation + /create-stories [slug] (define epics, break into stories)
12. /sprint-plan new
13. /gate-check production
14. /story-readiness -> implement -> /story-done (story lifecycle)
```

### 工作流 3：“我需要在制作中期添加一个复杂功能”

```
1. /design-system or /quick-design (depending on scope)
2. /design-review to validate
3. /propagate-design-change if modifying existing GDDs
4. /estimate for effort and risk
5. /team-combat, /team-narrative, /team-ui, etc. (appropriate team skill)
6. /story-done when complete
7. /balance-check if it affects game balance
```

### 工作流 4：“制作中出了故障”

```
1. /hotfix "description of the issue"
2. Fix is implemented on hotfix branch
3. /code-review the fix
4. Run tests
5. /release-checklist for hotfix build
6. Deploy and backport
```

### 工作流 5：“我有一个现有项目，想使用这个系统”

```
1. /start (choose Path D -- existing work)
2. /project-stage-detect (determines current phase)
3. /adopt (audits existing artifacts, builds migration plan)
4. /design-system retrofit [path] (fill GDD gaps)
5. /architecture-decision retrofit [path] (fill ADR gaps)
6. /gate-check at appropriate transition
```

### 工作流 6：“开始一个新冲刺”

```
1. /retrospective (review last sprint)
2. /sprint-plan new (create next sprint)
3. /scope-check (ensure scope is manageable)
4. /story-readiness per story before pickup
5. Implement stories
6. /story-done per completed story
7. /sprint-status for quick progress checks
```

### 工作流 7：“发布游戏”

```
1. /tech-debt (decide what's acceptable at launch)
2. /security-audit (the release gate reads the newest report)
3. /localize qa for every language you ship
4. /release-checklist all
5. /write-changelog and /patch-notes (drafts; /team-release finalizes them)
6. /gate-check release (verify Polish is complete and the game is ready to release)
7. /launch-checklist (full cross-department validation)
8. /team-release (coordinate the release)
9. Ship!
10. /hotfix if anything breaks post-launch
11. Post-mortem after launch stabilizes
```

### 工作流 8：“我迷失了 / 不知道下一步做什么”

```
1. /next-step (reads your phase, checks artifacts, tells you what's next)
2. If /next-step doesn't help: /project-stage-detect (full audit)
3. If stage seems wrong: /gate-check at the transition you think you're at
```

---

## 充分利用系统的提示

1. **始终先设计，再实现。** Agent 系统围绕一个假设构建：在编写代码之前存在设计文档。Agent 会不断引用 GDD。

2. **对横切功能使用团队 skill。** 不要试图自己手动协调 4 个 agent——让 `/team-combat`、`/team-narrative` 等处理编排。

3. **信任规则系统。** 当规则在你的代码中标记了某些东西时，修复它。规则编码了来之不易的游戏开发智慧（数据驱动的值、delta time、无障碍等）。

4. **主动压缩。** 在上下文使用率约 65-70% 时，压缩或 `/clear`。你在 `active.md` 中的检查点会存活，`session-start.sh` 之后会再次显示它。不要等到达到极限。

5. **使用正确层级的 agent。** 不要让 `creative-director` 编写着色器。不要让 `qa-tester` 做设计决策。层级的存在是有原因的。

6. **不确定时运行 /next-step。** 它读取你实际的项目状态，并告诉你最重要的下一步。

7. **在将设计交给程序员之前运行 `/design-review`。** 这会及早发现不完整的规格，节省返工。

8. **在每个主要功能之后运行 `/code-review`。** 在架构问题传播之前发现它们。

9. **先为有风险的机制制作原型。** 对一个不工作的机制，一天的原型制作可以节省一周的制作时间。

10. **保持冲刺计划诚实。** 定期使用 `/scope-check`。范围蔓延是独立游戏的头号杀手。

11. **用 ADR 记录决策。** 未来的你会感谢现在的你记录了*为什么*东西要那样构建。

12. **虔诚地使用故事生命周期。** 领取前 `/story-readiness`，完成后 `/story-done`。这会及早发现偏差并保持流水线诚实。

13. **尽早且频繁地写入文件。** 增量章节写入意味着你的设计决策能在崩溃和压缩中存活。文件是记忆，而不是对话。
