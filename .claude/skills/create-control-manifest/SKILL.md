---
name: create-control-manifest
description: "Builds a short list of must-do and never-do coding rules per system from accepted ADRs. Use when the user wants programmer rules or a cheat sheet from the ADRs, or needs it regenerated after ADR changes."
argument-hint: "[update — regenerate from current ADRs] [--review full|lean|solo]"
user-invocable: true
allowed-tools: Read, Glob, Grep, Write, Agent, AskUserQuestion, Bash(bash "*/.claude/skills/create-control-manifest/../../hooks/yaml-helper.sh" resolve_config *), Bash(bash .claude/scripts/adr-status.sh*), Bash(bash .claude/scripts/md-section.sh *)
model: sonnet
---

!`bash "${CLAUDE_SKILL_DIR}/../../hooks/yaml-helper.sh" resolve_config --keys review_mode,review_gate,automation`

以上为解析结果——直接使用；`--review` 会在本次运行中覆盖 `review_mode`。若无
配置块 → 使用 `.claude/docs/config-resolution.md` 中的默认值。

使用提问工具提问。若没有提问工具，则列出带编号的选项并结束本轮以等待回答。被跳过或
被关闭的问题不算回答：请用纯文本再次提问。

# 创建控制清单

控制清单是一份面向程序员的扁平化规则表：按架构层列出该做什么、绝不该做什么，内容取自
已接受的 ADR、项目的技术偏好以及引擎参考文档。ADR 说明*为什么*；清单说明*做什么*。

**写入：** `docs/architecture/control-manifest.md`，在用户同意之后。
**时机：** 在 `/architecture-review` 通过且 ADR 已接受之后。每当有 ADR 被接受或修订时
再次运行。

提问遵循 `.claude/docs/automation-modes.md`（collaborative 总是提问，guided 在重大
选择时提问，autonomous 记录后继续；`automation_always_ask` 类别总是提问）。

## 阶段 1：加载输入

### ADR

`bash .claude/scripts/adr-status.sh` 一次性读取所有 `docs/architecture/adr-*.md`：先给出
计数（先是 `adrs`，然后是 `accepted`、`proposed`、`deprecated`、`superseded`、
`unfilled`、`other`、`no_status`），然后每个 ADR 一行，包含其状态和层。先确定分母：
在阅读任何 ADR 之前，根据计数做出判断：

| 计数 | 含义 | 操作 |
|---|---|---|
| `adrs 0` | 没有 ADR。 | “未找到 ADR——在构建控制清单之前先运行 `/architecture-decision`。”停止。 |
| `accepted` ≥ 1 | 正常。 | Accepted 行构成集合 **A**。在阶段 4 预览中列出其他每个 ADR 及其状态：用户是在知晓清单排除了什么的情况下批准清单的。 |
| `accepted 0`，部分有状态 | 没有已接受的 ADR。 | “找到 [N] 个 ADR，但没有一个被接受。基于 Proposed ADR 构建的清单会固化可能仍会变化的决策。”询问是继续使用 Proposed 的 ADR 还是停止。**绝不要静默写入空清单。** |
| 每个 ADR 都是 `no_status` | **格式错误的 ADR，而不是空的 Accepted 集合。** | “找到 [N] 个 ADR，但都没有 `## Status` 小节，因此无法判断是否已接受。对每个文件运行 `/architecture-decision retrofit [file]`。”停止。绝不要把它们当作 Accepted。 |

上述每个停止点都以 `Verdict: BLOCKED — [原因]` 结束。记录每条规则来源 ADR 的编号和
标题。

### 项目配置

- 来自 `project.yaml` 的 `naming.*` 和 `performance.*`；对于任何缺失或为空的键，使用
  `.claude/docs/technical-preferences.md`。
- 来自 `.claude/docs/technical-preferences.md` 的已批准库和禁止模式（尚未迁移到
  `project.yaml`）。

### 引擎参考

- `docs/engine-reference/[engine]/VERSION.md`，用于获取引擎和版本。
- `docs/engine-reference/[engine]/deprecated-apis.md`：这些将成为禁止的 API。
- `docs/engine-reference/[engine]/current-best-practices.md`，若存在。

### 已存在的内容

`docs/architecture/control-manifest.md` 存在：本次运行会重新生成它；在阶段 5 写入之前
先读取它，写入会替换它。`production/epics/*/EPIC.md` 存在：已有 epic。阶段 6 根据这两者
选择下一步。

报告：“已加载 [N] 个 ADR 中的 [A] 个 Accepted ADR，引擎：[名称 + 版本]。”

## 阶段 2：从每个 ADR 中提取规则

对于 **A** 中的每个 ADR，只读取四个小节，绝不读取整个文件：

```
bash .claude/scripts/md-section.sh extract docs/architecture/[adr-file].md "Decision"
```

对 `Alternatives Considered`、`Performance Implications` 和 `Engine Compatibility` 同样
处理。Context、Consequences、Migration Plan 和 Validation Criteria 说明决策为何做出；
清单记录该做什么。某个 ADR 缺少某个小节：为该 ADR 记录这一点并继续。**A 中每个** ADR
都缺少某个小节：报告“没有 Accepted ADR 包含 `[section]` 小节——清单的 [category] 规则
将为空。请确认这是否符合预期。”只有当某个小节指向自身之外（“受 Context 中的约束限制”）
时才读取这四个小节之外的内容，并且只读取那一个小节。

从每个 ADR 中提取：

- **必需模式**（Decision）：每个“must”、“should”、“required to”、“always”，以及它
  强制要求的每个模式或方法，包括其中的任何 `### Implementation Guidelines`。绝不要只
  查找该子标题：许多 ADR 直接在 Decision 下陈述其强制要求，仅扫描该子标题会得到空小节。
- **禁止的方法**（Alternatives Considered）：每个被拒绝的备选方案，以拒绝原因作为规则
  （“绝不要使用 X，因为 Y”），以及任何被点名的反模式。
- **性能护栏**（Performance Implications）：预算（“此系统每帧最多 N 毫秒”）和内存限制。
- **引擎 API 约束**（Engine Compatibility）：需要验证的 cutoff 之后的 API、与模型可能
  假设不同的行为、在固定版本中发生变化的字段或方法。

**层。** 每条规则归入它所管辖系统所属的层，即 ADR 的 `layer` 列（若有）：

- **Foundation：** 场景管理、事件架构、存档/读档、引擎启动
- **Core：** 核心游戏循环、主要玩家系统、物理与碰撞
- **Feature：** 次要系统和机制、AI
- **Presentation：** 渲染、音频、UI、VFX、着色器

跨层的 ADR 将其规则放入每一层。

## 阶段 3：添加全局规则

适用于所有层的规则，每条都带有来源（`project.yaml` 键、`technical-preferences.md` 或
引擎参考文件），与层规则一样：

- **命名**来自 `naming.*`：类、变量、信号和事件、文件、常量。
- **性能预算**来自 `performance.*`：目标帧率、帧预算、绘制调用、内存上限。
- **禁止的 API**来自 `deprecated-apis.md`，**仅限适用于本项目所构建内容的那些。** 绝不
  整表复制：其中 `GodotPhysics3D → Jolt Physics 3D` 一行仅适用于 3D，而 2D 项目不使用
  该引擎。当你无法判断某个条目是否适用（2D 还是 3D、项目可能不包含的模块）时，限定该
  规则的范围（“使用 3D 物理时：……”）或将其排除并列为未解决项。`/create-stories` 会
  读取此文件，而不适用的规则就是没人会读的规则。
- **必需模式**来自 `current-best-practices.md`，若存在。
- **禁止模式**来自 `technical-preferences.md`，按原文复制。

## 阶段 4：展示摘要，然后进行评审

```
## Control Manifest Preview
Engine: [name + version]
ADRs covered: [ADR numbers]
ADRs left out: [ADR-NNNN ([status]), … — every ADR not in A, or "None"]
Rules extracted:
  - Foundation layer: [N] required, [M] forbidden, [P] guardrails
  - Core layer: [N] required, [M] forbidden, [P] guardrails
  - Feature layer: …
  - Presentation layer: …
  - Global: [N] naming conventions, [M] forbidden APIs, [P] approved libraries
Unresolved: [engine entries left out because whether they apply is unclear, or "None"]
```

询问：“这份规则摘要看起来完整吗？”选项：是——评审并写入 / 添加规则——我还有更多要
加入 / 移除规则——有些应该去掉 / 停止——我需要先审阅 ADR。

**技术评审。** 读取上方的 `review_gate` 行。`skill-gates=skip`（solo 或 lean）：不使用
agent；注明 `TD-MANIFEST skipped — [Solo | Lean] mode`。`skill-gates=run`：将评审交给
`technical-director` agent，门禁为 **TD-MANIFEST**（`.claude/docs/director-gates/td-manifest.md`；
该 agent 会自行读取）。简报：

- **目标：** 在写入之前检查提取出的规则。
- **提供给它：** 上述预览及完整规则列表、涵盖的 ADR、引擎版本，以及取自技术偏好或引擎
  参考的规则。
- **检查：** 每个强制性的 ADR 模式都被捕获且表述准确；禁止的方法完整且归属正确；没有
  规则缺少来源 ADR 或偏好文档；护栏与 ADR 的约束一致。
- **返回：** APPROVE、CONCERNS、REJECT，或 NOT ASSESSED 并指出缺失的输入。
- **边界：** 它不写入任何文件。

根据裁决采取行动：

- **APPROVE：** 进入阶段 5。
- **CONCERNS：** 询问：“技术总监提出了疑虑。你希望如何继续？”选项：修订被标记的规则 /
  接受并继续 / 进一步讨论。
- **REJECT：** 不写入任何内容；修复被标记的规则并再次展示摘要。
- **NOT ASSESSED：** 这不是批准（`.claude/docs/director-gates.md`）。指出缺失了什么，
  然后补齐并再次运行评审；或者，当用户选择在没有它的情况下继续时，进入阶段 5 并在回复
  和最终裁决行中注明 `TD-MANIFEST: NOT ASSESSED — [input]`。

## 阶段 5：写入控制清单

询问：“我可以将控制清单写入 `docs/architecture/control-manifest.md` 吗？”选项：是，
写入 / 先给我看完整草稿，然后再问一次 / 还不行——我还想再改。仅在明确同意时写入。

```markdown
# Control Manifest

> **Engine**: [name + version]
> **Last Updated**: [date]
> **Manifest Version**: [date]
> **ADRs Covered**: [ADR-NNNN, ADR-MMMM, ...]
> **Status**: Active — regenerate with `/create-control-manifest update` when ADRs change

`Manifest Version` 是生成本清单的日期。故事在编写时会嵌入该版本，`/story-readiness` 会将
故事的版本与此版本比较，以找出依据旧规则编写的故事。它始终等于 `Last Updated`：同一
日期，面向不同的读者。

本清单是取自 Accepted ADR、技术偏好和引擎参考文档的程序员速查表。要了解规则背后的原因，
请阅读其 ADR。

---

## Foundation Layer Rules

*Applies to: scene management, event architecture, save/load, engine start-up*

### Required Patterns
- **[rule]** — source: [ADR-NNNN]

### Forbidden Approaches
- **Never [anti-pattern]** — [brief reason] — source: [ADR-NNNN]

### Performance Guardrails
- **[system]**: max [N]ms/frame — source: [ADR-NNNN]

---

## Core Layer Rules

*Applies to: core gameplay loop, main player systems, physics, collision*

### Required Patterns
...

### Forbidden Approaches
...

### Performance Guardrails
...

---

## Feature Layer Rules

*Applies to: secondary mechanics, AI systems, secondary features*

### Required Patterns
...

### Forbidden Approaches
...

---

## Presentation Layer Rules

*Applies to: rendering, audio, UI, VFX, shaders, animations*

### Required Patterns
...

### Forbidden Approaches
...

---

## Global Rules (All Layers)

### Naming Conventions
| Element | Convention | Example | Source |
|---------|-----------|---------|--------|
| Classes | [convention] | [example] | [`naming.classes` in project.yaml, or technical-preferences.md] |
| Variables | [convention] | [example] | [`naming.variables` in project.yaml, or technical-preferences.md] |
| Signals/Events | [convention] | [example] | [`naming.signals` in project.yaml, or technical-preferences.md] |
| Files | [convention] | [example] | [`naming.files` in project.yaml, or technical-preferences.md] |
| Constants | [convention] | [example] | [`naming.constants` in project.yaml, or technical-preferences.md] |

### Performance Budgets
| Target | Value | Source |
|--------|-------|--------|
| Framerate | [value] | [`performance.target_framerate` in project.yaml, or technical-preferences.md] |
| Frame budget | [value] | [`performance.frame_budget_ms` in project.yaml, or technical-preferences.md] |
| Draw calls | [value] | [`performance.draw_call_limit` in project.yaml, or technical-preferences.md] |
| Memory ceiling | [value] | [`performance.memory_ceiling_mb` in project.yaml, or technical-preferences.md] |

### Approved Libraries / Addons
- [library] — approved for [purpose] — source: technical-preferences.md

### Forbidden APIs ([engine version])
These APIs are deprecated or unverified for [engine + version]:
- `[api name]` — deprecated since [version] / unverified post-cutoff
- Source: `docs/engine-reference/[engine]/deprecated-apis.md`

### Cross-Cutting Constraints
- [constraint that applies in every layer] — source: [ADR-NNNN, preference key or engine-reference file]
```

## 阶段 6：后续步骤

- 尚无 epic：“运行 `/create-epics layer: foundation`，然后运行 `/create-stories
  [epic-slug]`：故事会嵌入本清单的规则和版本。”
- 一次重新生成：“已更新。请告知团队发生变化的规则，尤其是任何新增的 Forbidden 条目。”

每条规则都可追溯到 ADR、技术偏好或引擎参考文档；没有一条是凭空编造的，也没有一条被改写
到改变其含义。写入后以 `Verdict: COMPLETE — control manifest written` 结束，若用户拒绝
写入则以 `Verdict: BLOCKED — user declined the write` 结束。
