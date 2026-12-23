---
name: project-stage-detect
description: "Analyze project state, detect stage, identify gaps, recommend next steps. 'Where are we in development?'"
argument-hint: "[optional: role filter like 'programmer' or 'designer']"
user-invocable: true
allowed-tools: Read, Glob, Grep, Write, Bash(bash "*/.claude/skills/project-stage-detect/../../hooks/yaml-helper.sh" resolve_config *), Bash(bash .claude/scripts/artifact-check.sh), Bash(bash ".claude/scripts/artifact-check.sh"), Bash(bash ./.claude/scripts/artifact-check.sh), Bash(bash .claude/scripts/artifact-check.sh *), Bash(bash ".claude/scripts/artifact-check.sh" *), Bash(bash ./.claude/scripts/artifact-check.sh *)
model: haiku
# Read-only diagnostic skill — no specialist agent delegation needed
---

# 项目阶段检测

此技能会扫描你的项目，以确定其当前的开发阶段、产物的完整程度，以及需要关注的缺口。它在以下情况下特别有用：
- 从现有项目开始
- 熟悉一个代码库
- 在里程碑之前检查缺少什么
- 理解“我们现在进展到哪了？”

---

## 工作流程

!`bash "${CLAUDE_SKILL_DIR}/../../hooks/yaml-helper.sh" resolve_config --keys workflow,automation`

**自动化模式**：解析 `modes.automation`（`project.local.yaml` →
`project.yaml` → 默认 `collaborative`）。每次 `AskUserQuestion` 调用和
每次文件写入都遵循 `.claude/docs/automation-modes.md`
（collaborative 总是询问 · guided 仅重大事项询问 · autonomous 记录并继续；
`automation_always_ask` 类别总是提示）。

已在上面解析——按原样使用。若无对应块 → 使用
`.claude/docs/config-resolution.md` 中的默认值。

> **解析层级——不要假设。** 层级决定了什么才算缺口：
> 在 `full` 下，每一份缺失的文档都算；在 `minimal` 下，它们都不算，
> 因为一份简报加一个引擎就是正常状态，而代码才是预期的下一步。猜高了会告诉一个
> 小型项目它缺少 GDD、美术圣经和 ADR——这正是 `modes.rigor` 旨在防止的
> “流程与我的项目不匹配”的体验。

**`workflow`**（依据 `.claude/docs/workflow-modes.md`）。该层级决定哪些缺失的文档
算作缺口（第 3 步）——在 `full` 以下，可选文档不会被标记。

### 1. 扫描关键目录

**从确定性检查开始——它一次调用就能回答每个已编目产物“是否存在”：**

```
Bash: bash .claude/scripts/artifact-check.sh
```

完全按所写方式运行——从项目根目录、使用相对路径、不带参数、不 `cd`、不 `2>&1`。此技能的权限授予与该形式匹配；
任何其他形式都会要求用户批准。

不带 `--phase` 时它会报告每个阶段，因此一次调用即可覆盖整个项目：对每个步骤，报告 `PRESENT` / `ABSENT` / `SHORT`（带 `count=` 和 `min=`）/
`PATTERN_MISS` / `NO_CHECK`。用它代替下面逐个手动 glob 每个产物，并把它的 `NO_CHECK` 总数视为存在性检查所能告诉你的诚实上限。

它只报告观察结果——此技能仍决定这些观察结果意味着什么阶段，而层级仍决定哪些缺失才算缺口
（见下面的工作流层级说明）。

然后分析脚本无法分析的内容：内容质量、它未跟踪的计数，以及需要判断的地方。

**设计文档**（`design/`）：
- 统计 `design/gdd/*.md` 中的 GDD 文件数量
- 检查是否存在 game-concept.md（或在 `minimal` 下的 `design/game-brief.md`）、game-pillars.md、systems-index.md
- 如果 systems-index.md 存在，统计系统总数与已设计系统数
- 分析完整程度（概述、详细设计、边界情况等）。按章节阅读 GDD：
  用 Grep 工具找到所需标题（模式 `^#`，内容模式），再用 offset 和 limit 读取这些范围。
- 统计 `design/narrative/` 中的叙事文档数量
- 统计 `design/levels/` 中的关卡设计数量

**源代码**（代码根目录——Godot 和 Web 为 `src/`，Unity 为 `Assets/`，Unreal 为 `Source/`；按 `.claude/docs/code-root-resolution.md` 解析）：
- 统计源文件数量（与语言无关）
- 识别主要系统（包含 5 个以上文件的目录）
- 检查是否存在 core/、gameplay/、ai/、networking/、ui/ 目录
- 估算代码行数（粗略规模）
- 代码根目录未解析意味着以上检查都没有运行：报告
  `NOT ASSESSED — code root unresolved`，绝不要报告零个源文件——零个文件
  会被读作全新项目，而没有这个计数就无法判定阶段表中的源文件行

**制作产物**（`production/`）：
- 检查是否存在活跃的冲刺计划。在 `workflow: minimal` 下没有冲刺：
  改为通过简报的构建顺序读取故事文件的进度，并且
  绝不要把缺失的冲刺计划、里程碑或路线图报告为缺口
- 查找里程碑定义
- 查找路线图文档

**原型**（`prototypes/`）：
- 统计原型目录数量
- 检查是否存在 README（已记录 vs 未记录）
- 评估原型是已归档还是活跃

**架构文档**（`docs/architecture/`）：
- 统计 ADR（架构决策记录）数量
- 检查是否存在概览/索引文档

**测试**（`tests/`）：
- 统计测试文件数量
- 估算测试覆盖率（粗略启发式）

### 2. 判定项目阶段

根据扫描到的产物确定阶段。先检查 `project.yaml` 中的 `project.stage`（如果存在）；否则检查 `production/stage.txt`（旧版回退）——两者都是来自 `/gate-check` 的显式覆盖。否则，使用以下启发式规则自动检测（从最先进的阶段往回检查）：

> **即使已配置阶段，也始终运行启发式规则——然后进行比较。**
> 配置值对阶段*是什么*具有权威性；它并不是
> 产物支持该阶段的证据。两者都要报告，当它们不一致时明确说明：
>
> > “配置阶段：**Release**。观察到的产物表明
> > **Pre-Production**（2 个源文件、0 个 ADR、无架构文档、无史诗）。
> > 两者不一致——配置阶段可能已过时，或者工作存在于
> > 此仓库之外。”
>
> 读取配置并把它报告回来并不是检测。此技能自己的描述承诺
> “分析项目状态、检测阶段”，而一个无法反驳其输入的阶段检测器是它绝不能成为的东西——
> 它会为一个产物与其自身 Pre-Production 行相符（低三个阶段）的项目报告 `Release`，并且什么也不说。
>
> **不一致会使阶段置信度变为 CONCERNS**（第 4 步）——按定义就是模糊信号——
> 无论产物多么完整。一个例外：在 `workflow: minimal` 下没有任何东西运行 `/gate-check`，因此配置阶段保持在
> `/start` 设置的位置。在那里，报告观察到的阶段，并说明配置阶段在此层级不会推进；这种滞后是预期的，不是不一致。

| 阶段 | 指标 |
|-------|-----------|
| **Concept** | 无游戏概念文档，处于头脑风暴阶段 |
| **Systems Design** | 游戏概念存在，系统索引缺失或不完整 |
| **Technical Setup** | 系统索引存在，引擎未配置 |
| **Pre-Production** | 引擎已配置，代码根目录有 <10 个源文件 |
| **Production** | 代码根目录有 10+ 个源文件，活跃开发中 |
| **Polish** | 仅显式设置（由 `/gate-check` 的 Production → Polish 关卡设置） |
| **Release** | 仅显式设置（由 `/gate-check` 的 Polish → Release 关卡设置） |

### 3. 协作式缺口识别

**按解析出的工作流层级呈现缺口：**
- **`full`** —— 把每种缺失的文档类型（GDD、美术圣经、UX 规范、ADR）都标记为缺口。
- **`standard`** —— 只标记必需文档：已构建系统缺失的 GDD 和
  缺失的关键（Foundation 层）ADR。除非存在视觉资产故事，否则不要标记缺失的美术圣经，也不要标记非核心 UX 规范。
- **`minimal`** —— 存在 `design/game-brief.md` + 引擎就是正常状态。不要把
  缺失的 GDD、美术圣经、UX 规范、ADR、史诗或冲刺计划标记为缺口：简报的构建
  顺序就是计划，预期的下一步是代码。

缺失文件清单无法说明意图，因此提出澄清问题（仅针对上述层级说要呈现的缺口）：

- “我看到战斗代码（`<code root>/gameplay/combat/`）但没有 `design/gdd/combat-system.md`。这是先做原型，还是我们应该反向编写文档？”
- “你有 15 个 ADR 但没有架构概览。我应该创建一个来帮助新贡献者吗？”
- （仅 `standard`/`full`）“我看到 `<code root>/` 下有 [N] 个系统，但 `docs/architecture/` 中没有 ADR。这些决策是否记录在别处，还是我们应该用 `/architecture-decision` 编写关键的那些？”
- （仅 `standard`/`full`）“`production/` 中没有冲刺计划。你是在别处（Jira、Trello 等）跟踪工作吗？”
- “我找到了游戏概念但没有系统索引。你是否已经把概念分解为各个系统，还是我们应该运行 `/map-systems`？”
- “原型目录有 3 个项目但没有 README。这些是实验，还是需要文档？”

### 4. 生成阶段报告

使用模板：`.claude/docs/templates/project-stage-report.md`

**报告结构**：
```markdown
# Project Stage Analysis

**Date**: [date]
**Stage**: [Concept/Systems Design/Technical Setup/Pre-Production/Production/Polish/Release]
**Stage Confidence**: [PASS — clearly detected / CONCERNS — ambiguous signals / NOT ASSESSED — a check the stage depends on did not run / FAIL — critical gaps block progress]

## Completeness Overview
- Design: [X%] ([N] docs, [gaps])
- Code: [X%] ([N] files, [systems])
- Architecture: [X%] ([N] ADRs, [gaps])
- Production: [X%] ([status] — at `minimal`: stories complete in the brief's build order, never "no sprint plan")
- Tests: [X%] ([coverage estimate])

## Gaps Identified
1. [Gap description + clarifying question]
2. [Gap description + clarifying question]

## Recommended Next Steps
[Priority-ordered list based on stage and role]
```

**阶段置信度——先匹配者优先：** 如果关键缺口阻碍进展，则为 **FAIL**；否则，如果收集到的信号模糊——
它们符合多个阶段，或者配置阶段与观察阶段不一致
（第 2 步），则为 **CONCERNS**；否则，如果阶段所依赖的某项检查没有运行，则为 **NOT ASSESSED**——
指出它（未解析的代码根目录，包括两个候选根目录，会使源文件计数以及阶段表的 Production 行无法判定）；否则为
**PASS**。NOT ASSESSED 优先于 PASS——一个没人能检查的阶段不是
清晰检测到的阶段——并且排在 CONCERNS 和 FAIL 之下，因此已知问题绝不会被它掩盖。

### 5. 按角色筛选的建议（可选）

如果用户提供了角色参数（例如 `/project-stage-detect programmer`）：

**Programmer**：
- 关注架构文档、测试覆盖率、缺失的 ADR
- 代码与文档之间的缺口

**Designer**：
- 关注 GDD 完整程度、缺失的设计章节
- 原型文档

**Producer**：
- 关注冲刺计划、里程碑跟踪、路线图
- 跨团队协调文档

**General**（无角色）：
- 所有缺口的整体视图
- 跨领域的最高优先级事项

### 6. 写入前请求批准

**协作协议**：
```
I've analyzed your project. Here's what I found:

[Show summary]

Gaps identified:
1. [Gap 1 + question]
2. [Gap 2 + question]

Recommended next steps:
- [Priority 1]
- [Priority 2]
- [Priority 3]

May I write the full stage analysis to production/project-stage-report.md?
```

在创建文件之前等待用户批准。

---

## 使用示例

```bash
# General project analysis
/project-stage-detect

# Programmer-focused analysis
/project-stage-detect programmer

# Designer-focused analysis
/project-stage-detect designer
```

---

## 后续操作

生成报告后，建议相关的下一步——**仅针对解析出的工作流层级所呈现的缺口**
（第 3 步）。在 `standard`/`minimal` 下，不要建议编写可选文档（例如在 `minimal` 下不要为缺失的 GDD 建议 `/reverse-document`，因为代码才是预期的下一步）：

- **在 `minimal` 下没有 `design/game-brief.md`？** → 当代码根目录已经包含游戏（10 个或更多源文件）时，使用 `/reverse-document design <code root>`：
  它会根据已构建的内容编写简报。如果代码很少或没有代码，使用 `/brainstorm`。
- **概念存在但没有系统索引？** → 使用 `/map-systems` 分解为系统
- **缺少设计文档？** → `/reverse-document design <code root>/[system]`
- **缺少架构文档？** → `/architecture-decision` 或 `/reverse-document architecture`
- **原型需要文档？** → `/reverse-document concept prototypes/[name]`
- **没有冲刺计划？** → `/sprint-plan`（在 `rigor: minimal` 下不适用，因为简报的构建顺序就是计划）
- **接近里程碑？** → `/milestone-review`

---

## 协作协议

此技能遵循协作设计原则：

1. **先提问**：询问缺口，不要假设
2. **呈现选项**：“我应该创建 X，还是它在别处跟踪？”
3. **用户决定**：等待指示
4. **展示草稿**：显示报告摘要
5. **获得批准**：“我可以写入 production/project-stage-report.md 吗？”

**绝不**静默写入文件。**始终**展示发现并在创建产物前询问。
