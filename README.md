<p align="center">
  <h1 align="center">Claude Code Game Studios</h1>
  <p align="center">
    描述一款游戏。Claude Code 会问几个问题，写一份单页简报，
    并据此构建一款可玩的浏览器游戏。
    <br />
    然后你一步步地修改它、扩展它并完成它。
  </p>
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue.svg" alt="MIT License"></a>
  <a href="https://code.claude.com/docs"><img src="https://img.shields.io/badge/built%20for-Claude%20Code-f5f5f5?logo=anthropic" alt="Built for Claude Code"></a>
  <a href="https://www.buymeacoffee.com/donchitos3"><img src="https://img.shields.io/badge/Buy%20Me%20a%20Coffee-Support%20this%20project-FFDD00?logo=buymeacoffee&logoColor=black" alt="Buy Me a Coffee"></a>
  <a href="https://github.com/sponsors/Donchitos"><img src="https://img.shields.io/badge/GitHub%20Sponsors-Support%20this%20project-ea4aaa?logo=githubsponsors&logoColor=white" alt="GitHub Sponsors"></a>
</p>

---

## 给我做一款游戏

在此仓库的副本中打开 Claude Code，说出你想要什么：

```
/prototype a fishing game where the rare fish only bite at dusk
```

1. **几个问题。** 一轮提问，根据类型挑选：塑造游戏的选择、它应有的手感、它的外观、它的难度、目标。每个问题都有常规答案，所以“你来定”也行。模糊的想法（“一款赛车游戏”）会先得到两到三个一句话的提案供你选择。
2. **一份单页简报。** `design/game-brief.md`：保留你输入的原文、外观、第一分钟、挑战、功能以及留待以后的内容。你读一遍，然后说“构建它”，或者先改点什么。
3. **首次构建。** `prototypes/<name>/` 中的一款浏览器游戏，双击即可打开：所有图形都是绘制出来的，没有 emoji 美术，没有抄袭其他游戏，而且不会简单到无聊。你的会话会按自身的努力程度来构建它（“以中等程度构建”更便宜也更单薄）。
4. **交付前已检查。** 在无头浏览器中模拟几次按键，证明它能无错误地打开并响应；文字过小、重叠或超出屏幕以及画面卡死的问题会在一轮内修复；简报中的每一行都会根据截图和代码标记为已构建、缺失或损坏，无法检查时则标记为未评估。你的游玩才是真正的测试：交接卡片会说明哪些通过了、哪些仍然损坏、哪些是猜测的，并以“尚未由真人游玩”结尾。

然后它就归你玩了。之后：

- **通过提问来修改。** 每次修改都会对照你要求保留和避免的内容进行检查，你接受的每次修改都是一个可以回退的检查点。要求调优时，它会获得一个调整面板，每个数值都有一个滑块。
- **分享它。** 一份不含面板和工作文件的干净副本，可直接用于 itch.io 或链接分享。
- **扩展它。** 当你喜欢它时，它会变成一个真正的 Web 项目（Vite 和 TypeScript，数值放在数据文件中，有测试和构建），你每次坐下来添加一个功能：说出下一个功能，它就会被构建、检查并提交。每个功能之后都会重放同一次带种子的运行，并把任何变化展示给你。故事（`/create-stories`、`/dev-story`、`/story-done`）仅在你要求时才使用。
- **完成它。** `/cut` 会提出要砍掉的内容和一份打磨清单，以及游戏要发售时的日期。

已经有浏览器游戏了？`/prototype --from <path>` 会按原样引入一份副本，这样它就能以同样的方式被修改和扩展。

## 已被证明能做到的事

- **首次构建。** 在针对三个游戏创意的盲测对比中，由其问题生成的简报三次都被选中，胜过手写的简报。由两种简报构建的全部六款游戏都是测试者表示愿意继续构建的，所以就游戏本身而言，两种简报打成了平手。
- **扩展。** 一款游戏从首次构建开始，经过六个故事，成长为测试者愿意继续构建的游戏。这只是一款游戏，还不足以构成规律。
- **尚未证明：** 引擎路线（Godot、Unity、Unreal）以及用设计文档深化某个系统。两者都已构建并通过框架自身的检查，但都还没有像上面两项那样的测试。

这些游戏本身是刻意**不**随仓库发布的：这是一个供你克隆以开始自己项目的模板，别人的游戏放在你的仓库里是杂物，而不是证据。

---

## 目录

- [入门](#getting-started)
- [引擎](#engines)
- [配置](#configuration)
- [升级](#upgrading)
- [项目结构](#project-structure)
- [钩子、权限与规则](#hooks-permissions-and-rules)
- [工作室模式](#studio-mode)
- [设计理念](#design-philosophy)
- [自定义](#customization)
- [平台支持](#platform-support)
- [社区](#community)
- [支持本项目](#supporting-this-project)
- [许可证](#license)

---

## 入门

### 前置条件

- [Git](https://git-scm.com/)
- [Claude Code](https://code.claude.com/docs/en/setup) — 推荐使用原生安装程序（`npm install -g @anthropic-ai/claude-code` 也可以，需要 Node.js 22+）
- [Python 3](https://www.python.org/) — 每个技能和钩子都会读取 `project.yaml`；没有它，每项设置都会静默回退到默认值
- Bash — 运行所有钩子；macOS 和 Linux 内置，Windows 上随 [Git for Windows](https://git-scm.com/downloads/win) 提供。Windows 上没有它时，钩子会自行跳过，会话启动时会提示其检查已关闭
- **Chrome、Edge 或 Chromium** — `/prototype` 会在其中游玩并截图每款游戏；没有它，这些检查会说明未评估
- **推荐**：[Node.js](https://nodejs.org/)（用于把游戏扩展为 Web 项目、3D 游戏的 three.js，以及 Web 引擎的构建和测试）和 [jq](https://jqlang.github.io/jq/)（用于钩子校验）

缺少可选工具时钩子会优雅地失败——你只是失去校验——但有一个刻意的例外：当没有 Python 来校验时，暂存了数据 JSON 的提交会被阻止。

### 设置

1. **克隆或用作模板**：
   ```bash
   git clone https://github.com/Donchitos/Claude-Code-Game-Studios.git my-game
   cd my-game
   ```

2. **在项目根文件夹中打开 Claude Code**（即包含 `CLAUDE.md` 和 `project.yaml` 的那个文件夹）并启动会话：
   ```bash
   claude
   ```
   在 `src/` 这样的子文件夹中启动会跳过项目的钩子、拒绝规则和先询问权限模式。

3. **输入 `/prototype` 和你的想法**，或者**运行 `/start`**，它会询问你处于什么状态（给我做一款游戏、有想法或还没有、设计清晰、已有作品）并引导你进入正确的工作流程。不做任何假设。

   其他入口：
   - `/next-step` — 无论你在哪里，都会指出下一步
   - `/brainstorm` — 从零开始探索游戏创意
   - `/setup-engine godot 4.7` — 如果你已经知道自己想要某个引擎，就配置它
   - `/project-stage-detect` — 分析现有项目

## 引擎

| 引擎 | `engine.name` | 代码根目录 | 说明 |
|--------|---------------|-----------|-------|
| **Web** | `Web` | `src/` | 新项目的默认选项。一次性原型完全不需要引擎；扩展后的游戏是一个 Web 项目。`/setup-engine web` 提供一个起步方案：无额外依赖、three.js、Phaser 或 PixiJS |
| **Godot 4** | `Godot` | `src/` | GDScript、C# 或 GDExtension |
| **Unity** | `Unity` | `Assets/` | Unity 只编译 `Assets/` 和 `Packages/` |
| **Unreal Engine 5** | `Unreal` | `Source/<Module>/` | C++ 和蓝图 |

`/setup-engine` 会固定引擎版本并写入其参考文档（`docs/engine-reference/<engine>/`）。未设置引擎时，`/prototype` 会先在浏览器中构建；你在玩过游戏之后再选择引擎。每个引擎的文件夹和默认命令都来自一张表，`.claude/engines/engines.tsv`。如果你的代码或测试位于别处，请在 `project.yaml` 中设置 `engine.code_root` 或 `engine.test_root`。

## 配置

仓库根目录的 `project.yaml` 是工作室在你的项目上如何行为的唯一事实来源——引擎、命名约定，以及一个控制每个技能强制执行多少流程的 `modes` 块。`/start` 会为你写入它；你很少需要手动编辑。

最重要的问题是 **`modes.rigor`** —— `minimal`、`standard` 或 `full`。它是六个独立旋钮之上的单一入口（`workflow` —— 需要哪些 GDD 章节、`docs.density`、`qa.level`、`story_granularity`、`review_mode` —— 有多少总监代理审查你的工作，以及 `team.size`），所以 `/start` 只问一次而不是六次：

- **`minimal`**（默认）—— 轻量路径。不需要 GDD，文档简洁，QA 证据最少，单人审查。`/prototype`（问题、简报、首次构建）→ 游玩并修改 → 在 PROCEED 时扩展 → 每次坐下来一个功能：说出它，它就会被构建、检查并提交。故事（`/create-stories` → `/dev-story` ↔ `/story-done`）仅在你要求时使用。
- **`standard`** —— 5 个必需的 GDD 章节，均衡的文档深度，标准 QA 证据，精简审查。
- **`full`** —— 全部 8 个 GDD 章节，详尽的文档，每种故事类型都有完整 QA 证据，完整的总监审查。

`minimal` 是默认值，因为更重的层级要花更多成本才能得到可运行的代码，却不会产生更好的结果，而且当新人接手项目时也毫无回报。当你的项目成长时，用一次 `/project-settings` 调用提高它——`/next-step` 和 `/gate-check` 在看到迹象时会建议你这么做。

两个逃生口让单一设置不至于成为钝器。**`system_overrides`** 让单个系统比项目其余部分保持更高的标准——你的战斗系统得到完整待遇，而其他一切保持轻量。**`testing.strict`** 按测试类型（逻辑、集成、视觉、UI、配置）设置缺失证据是阻止故事还是仅发出警告。

如果你想要混合搭配，六个底层旋钮中的任何一个仍然可以单独设置（例如 `workflow: full` 搭配 `docs.density: terse` —— 全面但紧凑）。其中两个——`review_mode`（`full` / `lean` / `solo`）和 `team.size`——也是**个人**设置：rigor 设置团队范围的默认值，但你可以在被 gitignore 的 `project.local.yaml` 中按开发者覆盖它们，而不触碰共享配置。`modes.automation`（AI 在行动前多久暂停询问一次）位于 rigor 之外，同样可以个人覆盖。`project.goal`（一个 game jam 游戏、一个爱好、一款要卖的游戏等等）是你想从游戏中得到什么；`/start` 会猜测它，`/cut` 会读取它。

用 `/project-settings` 技能查看或更改任何设置：

```
/project-settings                              # view effective config
/project-settings modes.review_mode            # view one setting
/project-settings modes.rigor=full             # write to project.yaml (team-wide)
/project-settings --local modes.review_mode=solo   # write to project.local.yaml (just you)
```

完整模式与每项设置的行为：`.claude/docs/effects-map.md`。

## 升级

已经在使用此模板的旧版本？请参阅 [UPGRADING.md](UPGRADING.md)，了解分步迁移说明、各版本之间变化的分解，以及哪些文件可以安全覆盖、哪些需要手动合并。

## 项目结构

```
CLAUDE.md                           # Master configuration
project.yaml                        # Project settings: engine, modes, goal
.claude/
  settings.json                     # Hooks, permissions, safety rules
  agents/                           # 49 agent definitions (markdown + YAML frontmatter)
  skills/                           # 75 skills, plus three old names (a subdirectory each)
  hooks/                            # 18 scripts (bash) — 15 event hooks, two helpers they
                                    #   source (yaml-helper.sh, update-check.sh), and one
                                    #   opt-in diagnostic you wire yourself
  scripts/                          # Helper scripts the skills and hooks run; each .sh has --help
  rules/                            # 14 path-scoped coding standards
  genres/                           # Genre sheets and look guidance /prototype asks and
                                    #   builds from
  engines/                          # The engine table (engines.tsv) and the web starter
  statusline.sh                     # Status line script (context%, model, stage, epic breadcrumb)
  docs/
    workflow-catalog.yaml           # 7-phase pipeline definition (read by /next-step)
    templates/                      # 62 document templates (+ per-section guidance)
prototypes/                         # One-shots, one folder each (isolated from src/)
references/                         # Optional: images and sounds you like, for /prototype
src/                                # Game source code (Godot, Web). The code root is
                                    #   ENGINE-SPECIFIC: Unity compiles only
                                    #   Assets/, Unreal builds from Source/<Module>/
assets/                             # Art, audio, VFX, shaders, data files
design/                             # The game brief, GDDs, narrative docs, level designs
docs/                               # Technical documentation, ADRs, engine references
tests/                              # Test suites (unit, integration, performance, playtest)
tools/                              # Build and pipeline tools
production/                         # Sprint plans, milestones, release tracking
studio-tests/                       # QA for the skills and agents themselves — see below
```

### 测试你的自定义内容

Claude Code Game Studios 是一个供你编辑的模板。`studio-tests/` 是你检查编辑过或新写的技能是否仍然可靠的方式——包含全部 75 个技能和 49 个代理的目录、按类别的质量评分标准、行为规范，以及编写你自己规范的模板。

```
/skill-test static [name]     # structural linter — 7 compliance checks
/skill-test category [name]   # category-specific quality rubric
/skill-test spec [name]       # behavioral spec assertions
/skill-test audit             # coverage report across skills and agents
/skill-improve [name]         # test-fix-retest loop; keeps or reverts on score change
```

它测试的是*框架*，绝不是你的游戏——游戏测试位于 `tests/`。

## 钩子、权限与规则

**钩子**在每个会话中自动运行：

| 钩子 | 触发条件 | 作用 |
|------|---------|--------------|
| `validate-commit.sh` | PreToolUse (Bash, PowerShell) | 检查硬编码值、TODO 格式、JSON 有效性、设计文档章节——如果命令不是 `git commit` 则提前退出 |
| `validate-push.sh` | PreToolUse (Bash, PowerShell) | 对推送到受保护分支，以及 `git tag`、`git merge`、`gh release`、`butler push` 和 `steamcmd +run_app_build` 发出警告——对其他任何命令提前退出 |
| `validate-read.sh` | PreToolUse (Read) | 拒绝整文件读取超过 40 KB 的设计文档，并以其标题作答，以便重试时只读取一个章节（`features.read_guard`） |
| `validate-write.sh` | PreToolUse (Write/Edit) | 当写入会破坏技能声明的规则时发出警告，从不阻止：技能永不覆盖的文件、配置守卫、原型边界、本地化冻结 |
| `validate-registry.sh` | PreToolUse (Write/Edit) | 当对实体或 TR-ID 注册表的写入会删除或重新编号条目，或设置其表头未列出的状态时发出警告 |
| `validate-assets.sh` | PostToolUse (Write/Edit) | 检查 `assets/`、`Assets/` 或 `Content/` 下的数据文件 JSON，以及仅 Godot 的 `assets/` 中的资源命名——如果文件不在其中任何一个下则提前退出 |
| `session-start.sh` | 会话打开 | 显示当前分支和最近的提交以便定位 |
| `detect-gaps.sh` | 会话打开 | 检测全新项目（建议 `/start`）以及代码或原型存在时缺失的设计文档 |
| `pre-compact.sh` | 压缩前 | 记录压缩（其输出不会到达 Claude——之后由 `session-start.sh` 恢复上下文） |
| `notify.sh` | 权限提示，或空闲约一分钟 | 通过 PowerShell 显示 Windows 弹出通知 |
| `session-stop.sh` | 每次响应结束，在后台 | 将 `active.md` 归档到会话日志并记录 git 活动 |
| `log-agent.sh` | 代理被生成 | 审计追踪开始——记录子代理调用 |
| `log-agent-stop.sh` | 代理停止 | 审计追踪结束——完成子代理记录 |
| `validate-agent-artifact.sh` | 代理停止 | 当子代理停止时未写入其简报指定的文件时发出警告 |
| `validate-skill-change.sh` | PostToolUse (Write/Edit) | 在任何 `.claude/skills/` 更改后建议运行 `/skill-test` |

> **注意**：`validate-commit.sh`、`validate-push.sh`、`validate-read.sh`、`validate-write.sh`、`validate-registry.sh`、`validate-assets.sh` 和 `validate-skill-change.sh` 会在每次 Bash、PowerShell、Read、Write 或 Edit 工具调用时触发，并在命令或文件路径不相关时立即退出（退出码 0）。这是正常的钩子行为——不是性能问题。

`settings.json` 中的**权限规则**会自动允许测试运行和框架的只读辅助脚本，并在 Bash 和 PowerShell 工具中阻止危险操作（强制推送、`rm -rf`、读取 `.env` 文件）。`git status`、`git log` 和 `ls` 等只读命令不需要规则：Claude Code 会直接运行它们而不询问。`git` 规则在 `git` 之后的任何位置匹配，因此一条 git 命令只要其文本中提到了 `push` 且后面跟着 ` +` 或 ` -f`、`clean` 后面跟着 ` -f`，或 `reset` 后面跟着 `--hard`——包括像 `git commit -m "push + pull"` 这样的提交信息——也会被拒绝：请改写信息。

### 按路径生效的规则

编码标准会根据文件位置自动强制执行。下面的路径是 Godot 的。每条规则也匹配 Unity 和 Unreal 的布局：代码规则匹配 `Assets/**/Gameplay/` 下的 C# 和 `Source/**/Gameplay/` 下的 C++（以及 `Core`、`AI`、`Networking`、`UI`），数据匹配 `Assets/**/Data/` 和 `Content/**/Data/` 下的 JSON，着色器按文件类型匹配，测试匹配 `Assets/Tests/` 下的 C# 和 `Source/**/Tests/` 下的 C++。

| 路径 | 强制执行 |
|------|----------|
| `src/gameplay/**` | 数据驱动的数值、delta time 的使用、不引用 UI |
| `src/core/**` | 热路径零分配、线程安全、API 稳定性 |
| `src/ai/**` | 性能预算、可调试性、数据驱动参数 |
| `src/networking/**` | 服务器权威、带版本的消息、安全性 |
| `src/ui/**` | 不拥有游戏状态、可本地化、无障碍 |
| `design/gdd/**` | 按 `modes.workflow` 要求的章节、公式格式、边界情况 |
| `design/narrative/**` | 设定一致性、角色口吻、正典等级 |
| `assets/data/**/*.json` | JSON 有效性、命名约定、模式规则 |
| `assets/shaders/**` | 命名约定、性能目标、跨平台规则 |
| `**/*.tscn`, `**/*.tres` | 尽可能在编辑器中更改场景和资源文件；安全的手动编辑规则 |
| `tests/**` | 测试命名、覆盖率要求、夹具模式 |
| `prototypes/**` | 一次性原型的调优数值放在 `config.js` 中并使用带种子的随机性；对引擎原型和纸面原型放宽标准 |

## 工作室模式

以上一切都是轻量路径：一份简报、一款你玩的游戏、扩展时每次坐下来一个功能。对于团队、长期项目，或想要文书工作的人，同一个项目也有**工作室模式**：49 个专业代理组成的工作室层级、每个系统一份设计文档、架构决策、史诗和冲刺、阶段门禁，以及协调多个代理处理单个功能的 `team-*` 流水线。当扩展后的游戏变得很大时（大约九个故事或功能），`/next-step` 会建议一次。

### 包含的内容

| 类别 | 数量 | 描述 |
|----------|-------|-------------|
| **代理** | 49 | 覆盖设计、编程、美术、音频、叙事、QA 和制作的专业子代理 |
| **技能** | 75 | 每个工作流程阶段的斜杠命令（`/prototype`、`/start`、`/design-system`、`/create-epics`、`/create-stories`、`/dev-story`、`/story-done` 等） |
| **钩子** | 15 | 对提交、推送、资源更改、设计文档读取、写入和注册表、会话生命周期、代理审计追踪和缺口检测的自动校验 |
| **规则** | 14 | 编辑玩法、引擎、AI、UI、网络代码、场景和资源文件等时强制执行的按路径生效的编码标准 |
| **模板** | 62 | 用于 GDD、UX 规范、ADR、冲刺计划、HUD 设计、无障碍等的文档模板 |

### 工作室层级

代理分为三个层级，与真实工作室的运作方式一致：

```
Tier 1 — Directors
  creative-director    technical-director    producer

Tier 2 — Department Leads
  game-designer        lead-programmer       art-director
  audio-director       narrative-director    qa-lead
  release-manager      localization-lead

Tier 3 — Specialists
  gameplay-programmer  engine-programmer     ai-programmer
  network-programmer   tools-programmer      ui-programmer
  systems-designer     level-designer        economy-designer
  technical-artist     sound-designer        writer
  world-builder        ux-designer           prototyper
  performance-analyst  devops-engineer       analytics-engineer
  security-engineer    qa-tester             accessibility-specialist
  live-ops-designer    community-manager
```

每个代理都在其 frontmatter 中声明一个模型：三位总监要求 Opus，`lead-programmer` 和十五位专家指定 Sonnet，其余三十位**继承你会话的模型**。请把层级视为角色的资历，而不是计费方案——工作室的大部分都运行在你已经在使用的模型上。

### 引擎专家

模板包含针对三大引擎的代理集。使用与你项目匹配的那一套（Web 项目使用通用程序员）：

| 引擎 | 主导代理 | 子专家 |
|--------|-----------|-----------------|
| **Godot 4** | `godot-specialist` | GDScript、着色器、GDExtension |
| **Unity** | `unity-specialist` | DOTS/ECS、着色器/VFX、Addressables、UI Toolkit |
| **Unreal Engine 5** | `unreal-specialist` | GAS、蓝图、复制、UMG/CommonUI |

### 斜杠命令

在 Claude Code 中输入 `/` 即可访问全部 75 个技能（外加三个指向其新名称的旧名称）：

**制作游戏**
`/prototype` `/cut`

**入门与导航**
`/start` `/next-step` `/project-stage-detect` `/setup-engine` `/adopt` `/project-settings`

**游戏设计**
`/brainstorm` `/map-systems` `/design-system` `/quick-design` `/review-all-gdds` `/propagate-design-change`

**美术与资源**
`/art-bible` `/asset-spec` `/asset-audit`

**UX 与界面设计**
`/ux-design` `/ux-review`

**架构**
`/create-architecture` `/architecture-decision` `/architecture-review` `/create-control-manifest`

**故事与冲刺**
`/create-epics` `/create-stories` `/dev-story` `/sprint-plan` `/sprint-status` `/story-readiness` `/story-done` `/estimate`

**审查与分析**
`/design-review` `/code-review` `/balance-check` `/content-audit` `/scope-check` `/perf-profile` `/tech-debt` `/gate-check` `/consistency-check` `/security-audit`

**QA 与测试**
`/qa-plan` `/smoke-check` `/soak-test` `/regression-suite` `/test-setup` `/test-helpers` `/test-evidence-review` `/test-flakiness` `/skill-test` `/skill-improve`

**制作**
`/milestone-review` `/retrospective` `/bug-report` `/bug-triage` `/reverse-document` `/playtest-report`

**发布**
`/release-checklist` `/launch-checklist` `/write-changelog` `/patch-notes` `/hotfix` `/day-one-patch`

**创意与内容**
`/vertical-slice` `/onboard` `/localize`

**团队编排**（协调多个代理处理单个功能）
`/team-combat` `/team-narrative` `/team-ui` `/team-release` `/team-polish` `/team-audio` `/team-level` `/team-live-ops` `/team-qa`

### 工作室模式产出的是游戏，还是文档？

这是个合理的问题，而答案是一次测量。用同一份简报在不同的 `modes.rigor` 级别下构建游戏，并统计每个级别在**第一行游戏代码之前**写出的文档数量。最轻的和最重的：

| `modes.rigor` | 第一行游戏代码之前的文档 | 时间 |
|---|---:|---:|
| `minimal` | **1**（单页简报） | 0 分钟 |
| `standard` | 30 | 58 分钟 |

它们都产出了可运行、经过测试的游戏。随后两位盲审者和一次真人试玩把 `standard` 构建排在**最后**——多出的 29 份文档换来的是可追溯性，而不是更好的游戏。这就是轻量路径成为默认值的原因。

### 它会运行游戏并查看它

通过的测试并不能说明菜单被画到了屏幕外，所以任何改变玩家所见内容的故事，在游戏被启动、观察并保留截图到 `production/qa/evidence/` 之前都不会关闭。解析检查不等于运行。这在每个 rigor 级别都成立，包括 `minimal`——在那里自动化测试被豁免，但外观不是。

### 代理协调

代理遵循结构化的委派模型：

1. **纵向委派** — 总监委派给负责人，负责人委派给专家
2. **横向咨询** — 同层代理可以互相咨询，但不能做出有约束力的跨领域决策
3. **冲突解决** — 分歧向上升级到共同的父级（设计方面是 `creative-director`，技术方面是 `technical-director`）
4. **变更传播** — 跨部门变更由 `producer` 协调
5. **领域边界** — 未经明确委派，代理不会修改其领域之外的文件

### 协作，而非自主

这**不是**自动驾驶系统。每个代理都遵循严格的协作协议：

1. **询问** — 代理在提出解决方案之前先提问
2. **呈现选项** — 代理展示 2-4 个选项及其优缺点
3. **你来决定** — 始终由用户做决定
4. **草稿** — 代理在定稿前展示工作成果
5. **批准** — 没有你的签字，什么都不会写入

你始终掌控局面。代理提供结构和专业知识，而不是自主权。

这就是在项目根目录启动的终端会话的默认行为。`guided` 和 `autonomous` 自动化设置，以及 Claude Code 自身的自动模式，会用一些提示换取速度；关于进入自动模式的途径，请参阅 [setup-requirements.md](.claude/docs/setup-requirements.md)。

## 设计理念

此模板立足于专业的游戏开发实践：

- **可玩优先** — 先有一款你能玩的游戏，再谈关于它的文档
- **MDA 框架** — 用于游戏设计的机制、动态、美学分析
- **自我决定理论** — 用于玩家动机的自主、胜任、归属
- **心流状态设计** — 用于玩家投入的挑战-技能平衡
- **Bartle 玩家类型** — 受众定位与验证
- **验证驱动开发** — 先测试，再实现

## 自定义

这是一个**模板**，而不是锁定的框架。一切都可以自定义：

- **添加/删除代理** — 删除你不需要的代理文件，为你的领域添加新的
- **编辑代理提示词** — 调整代理行为，添加项目特定的知识
- **修改技能** — 调整工作流程以匹配你团队的流程
- **添加规则** — 为你的项目目录结构创建新的按路径生效的规则
- **调整钩子** — 调整校验严格程度，添加新的检查
- **选择你的引擎** — Web、Godot、Unity 或 Unreal（见[引擎](#engines)）；使用匹配的代理集，或者不用
- **调整流程权重** — `project.yaml` 中的 `modes.rigor` 及其底层旋钮（见[配置](#configuration)）。在任何运行审查门禁的技能上用 `--review solo` 按次覆盖。

## 平台支持

主要在 **Windows 10** 上使用 Git Bash 开发。钩子和脚本也在 **macOS** 上测试过——其自带的 bash 3.2 和 BSD 工具，有和没有 `jq` 都测过——以及在 **Linux** 上。所有钩子都使用 POSIX 兼容的模式（`grep -E`，而不是 `grep -P`），并为缺失的工具提供回退。`notify.sh` 钩子使用 PowerShell 显示 Windows 弹出通知，在其他平台上为空操作——macOS/Linux 上的桌面通知尚未接入。任何平台特定的故障请提交 issue。

## 社区

- **讨论** — [GitHub Discussions](https://github.com/Donchitos/Claude-Code-Game-Studios/discussions)，用于提问、分享想法和展示你构建的作品
- **问题** — [Bug 报告和功能请求](https://github.com/Donchitos/Claude-Code-Game-Studios/issues)

---

## 支持本项目

Claude Code Game Studios 是免费且开源的。如果它为你节省了时间或帮助你发布了游戏，请考虑支持持续开发：

<p>
  <a href="https://www.buymeacoffee.com/donchitos3"><img src="https://img.shields.io/badge/Buy%20Me%20a%20Coffee-FFDD00?style=for-the-badge&logo=buy-me-a-coffee&logoColor=black" alt="Buy Me a Coffee"></a>
  &nbsp;
  <a href="https://github.com/sponsors/Donchitos"><img src="https://img.shields.io/badge/GitHub%20Sponsors-ea4aaa?style=for-the-badge&logo=githubsponsors&logoColor=white" alt="GitHub Sponsors"></a>
</p>

- **[Buy Me a Coffee](https://www.buymeacoffee.com/donchitos3)** — 一次性支持
- **[GitHub Sponsors](https://github.com/sponsors/Donchitos)** — 通过 GitHub 的定期支持

赞助有助于资助维护技能、添加新代理、跟进 Claude Code 和引擎 API 变化以及回应社区问题所花费的时间。

---

*为 Claude Code 构建。持续维护与扩展——欢迎通过 [GitHub Discussions](https://github.com/Donchitos/Claude-Code-Game-Studios/discussions) 贡献。*

## 许可证

MIT 许可证。详情见 [LICENSE](LICENSE)。
