---
name: ux-design
description: "Section-by-section UX spec authoring for a screen, flow or HUD. Reads the player journey to provide context; also project-wide accessibility."
argument-hint: "[screen/flow name] or 'hud' or 'patterns' or 'accessibility'"
user-invocable: true
allowed-tools: Read, Glob, Grep, Write, Edit, AskUserQuestion, Agent, Bash(bash "*/.claude/skills/ux-design/../../hooks/yaml-helper.sh" resolve_config *)
model: sonnet
---

!`bash "${CLAUDE_SKILL_DIR}/../../hooks/yaml-helper.sh" resolve_config --keys automation,workflow,docs.density`

已在上方解析——按原样使用。若无此块 → 使用
`.claude/docs/config-resolution.md` 中的默认值。

# UX 设计

当此技能被调用时：

每次 `AskUserQuestion` 调用都遵循 `.claude/docs/automation-modes.md`
（协作模式始终询问 · 引导模式仅询问重大事项 · 自主模式记录并继续；
`automation_always_ask` 类别始终提示）。

**编写指引**：下方的骨架是自包含的——可直接依据它们编写。当某个章节需要更深入的内容（完整示例、模式目录、
无障碍标准）时，对应的指南中会有：

| 产出 | 指南 |
|---|---|
| UX 规格 | `.claude/docs/templates/guidance/ux-spec-guide.md` |
| HUD 设计 | `.claude/docs/templates/guidance/hud-design-guide.md` |
| 交互模式 | `.claude/docs/templates/guidance/interaction-pattern-library-guide.md`（路由至三个主题文件） |
| 无障碍需求 | `.claude/docs/templates/guidance/accessibility-requirements-guide.md` |

**按章节加载指南，切勿整篇加载**——每份指南都按章节组织，模板中的指引会指明需要阅读的确切章节。

**`workflow`**（参见 `.claude/docs/workflow-modes.md`）：
- `full` — 每个屏幕都需要一份 UX 规格。
- `standard` — 仅核心屏幕（主菜单、HUD、主要游戏循环）。
- `minimal` — 不要求。仍可自愿运行。

**`docs.density`**——它控制每个章节的*深度*，而 `workflow`
控制哪些屏幕需要编写规格。`modes.rigor` 会同时设置两者；若要单独调整深度，请显式设置
`docs.density`：`terse`（默认，通过 `rigor: minimal`）= 线框图描述 +
交互要点；`balanced` = 线框图 + 流程的段落描述
（`rigor: standard`）；`thorough` = 完整散文，包括用户研究摘要和
备选流程考量。将其应用于你编写的每一个章节。

## 1. 解析参数并确定模式

根据参数存在四种编写模式：

| 参数 | 模式 | 输出文件 |
|----------|------|-------------|
| `hud` | HUD 设计 | `design/ux/hud.md` |
| `patterns` | 交互模式库 | `design/ux/interaction-patterns.md` |
| `accessibility` | 项目级无障碍需求 | `design/accessibility-requirements.md` |
| 任何其他值（例如 `main-menu`、`inventory`） | 某个屏幕或流程的 UX 规格 | `design/ux/[argument].md` |
| 无参数 | 询问用户 | （见下文） |

> **`accessibility` 是唯一会写入 `design/ux/` 之外的模式。** 它的
> 输出是一份项目级标准，供各屏幕规格查阅，而不是针对
> 单个屏幕的规格——`.claude/docs/workflow-catalog.yaml`、预制作与
> 打磨关卡，以及 `/architecture-review` 都会在该确切路径检查
> `design/accessibility-requirements.md`。不要把它"整理"到
> `design/ux/` 下：上述每一项检查都将无法匹配，并且
> 技术设置 → 预制作关卡将变得无法通过。

**如果未提供参数**，不要失败——而是询问。使用 `AskUserQuestion`：
- "我们今天要设计什么？"
  - 选项："某个具体的屏幕或流程（我来命名）"、"游戏 HUD"、"交互模式库"、"项目级无障碍需求"、"我不确定——帮我理清"

如果用户选择"我来命名"或输入了屏幕名称，将其规范化为 kebab-case
作为文件名（例如，"Main Menu" 变为 `main-menu`）。

---

## 2. 收集上下文（阅读阶段）

**现在阅读 `references/2-gather-context.md` 并遵循它**——本阶段的步骤在该文件中，不在此处。如果对话在此阶段被压缩或恢复，请重新阅读它。

## 3. 创建文件骨架

**现在阅读 `references/3-file-skeleton.md` 并遵循它**——本阶段的步骤在该文件中，不在此处。如果对话在此阶段被压缩或恢复，请重新阅读它。

## 4. 逐章节编写

**现在阅读 `references/4-authoring.md` 并遵循它**——本阶段的步骤在该文件中，不在此处。如果对话在此阶段被压缩或恢复，请重新阅读它。

### 章节指引——仅阅读当前模式对应的那一个文件

各模式的逐章节编写指引位于各自独立的文件中。**当你进入
第 4 阶段时，只阅读与第 1 节所解析模式相匹配的文件；切勿加载
另外两个。**

| 模式 | 指引文件 |
|------|---------------|
| UX 规格（屏幕或流程） | `references/sections-ux-spec.md` |
| HUD 设计 | `references/sections-hud.md` |
| 交互模式库 | `references/sections-patterns.md` |
| 无障碍需求 | `.claude/docs/templates/guidance/accessibility-requirements-guide.md` |

> 无障碍指引位于 `templates/guidance/` 而非本技能的 `references/`，
> 是因为它所记录的模板
> （`.claude/docs/templates/accessibility-requirements.md`）也被
> `/ux-review` 和关卡文件使用。同样的规则适用：只加载
> 涵盖你正在编写章节的部分，切勿加载整个文件。

将 `docs.density`（第 1 节）应用于该文件要求你编写的任何内容——它
控制每个章节的深度，而不是存在哪些章节。

## 5. 交叉引用检查

**现在阅读 `references/5-crossref-handoff.md` 并遵循它**——本阶段的步骤在该文件中，不在此处。如果对话在此阶段被压缩或恢复，请重新阅读它。

## 7. 恢复与继续

如果会话被中断（压缩、崩溃、新会话）：

1. 阅读 `production/session-state/active.md`——它记录了当前屏幕
   以及哪些章节已完成。
2. 阅读 `design/ux/[filename].md`——有实际内容的章节已完成；
   仍为 `[To be designed]` 的章节仍需处理。
3. 从下一个未完成的章节继续——无需重新讨论已完成的章节。

这就是增量写入之所以重要的原因：每个已批准的章节都能在任何
中断中幸存。

---

## 8. 专家代理路由

此技能使用 `ux-designer` 作为主要代理（在 frontmatter 中设置）。对于
特定的子主题，可能需要额外的上下文或协调：

| 主题 | 协调对象 |
|-------|----------------|
| 视觉美学、色彩、布局感觉 | `art-director`——UX 规格定义区域；美术定义它们的外观 |
| 实现可行性（引擎约束） | `ui-programmer`——在最终确定组件清单之前 |
| 玩法数据需求 | `game-designer`——当数据归属不明确时 |
| UI 中可见的叙事/背景设定 | `narrative-director`——用于风味文本、物品名称、背景设定面板 |
| 无障碍等级决策 | 由本次会话记录（`/ux-design accessibility`；用户选择等级），对照 `accessibility-specialist` 定义并审计的标准——当某项需求的标准不明确时咨询它 |

通过 `Agent` 工具委派给另一个代理时：
- 提供：屏幕名称、游戏概念摘要、需要专家输入的具体问题
- 代理将分析返回给本次会话
- 本次会话向用户呈现代理的输出
- 用户做决定；本次会话写入文件
- 代理不直接写入文件——本次会话拥有所有文件写入权

---

## 协作协议

**在 `collaborative` 模式（默认）下。** 对于 `guided` 和 `autonomous` 模式，
参见 `.claude/docs/automation-modes.md` 中的各模式规则——以下步骤
描述的是协作模式的要求，而非普遍适用的规则。

此技能在每一步都遵循协作设计原则：

1. **提问 -> 选项 -> 决策 -> 草稿 -> 批准**，适用于每个章节
2. 在每个决策点使用 **AskUserQuestion**（解释 -> 捕获模式）：
   - 第 2 阶段："准备好开始了，还是需要更多上下文？"
   - 第 3 阶段："我可以创建骨架吗？"
   - 第 4 阶段（每个章节）：设计问题、方案选项、草稿批准
   - 第 5 阶段："运行交叉引用检查吗？接下来做什么？"
3. 在创建骨架之前以及每次写入章节之前询问 **"我可以写入 [filepath] 吗？"**
4. **增量写入**：每个章节在批准后立即写入文件
5. **会话状态更新**：每次写入章节后

**美学尊重**：当布局或视觉选择取决于个人品味时，
呈现选项并询问。不要因为某个布局是"标准"的就选择它——始终
确认。用户是创意总监。

**冲突呈现**：当 GDD 需求与可用的屏幕空间冲突时，
呈现该冲突并提供解决方案选项。绝不静默丢弃
某项需求。绝不静默扩展布局而不加以提示。

**绝不**自动生成完整规格并作为既成事实呈现。
**绝不**在未经用户批准的情况下写入章节。
**绝不**在未提示冲突的情况下与已批准的现有 UX 规格相矛盾。
**始终**展示决策的来源（GDD 需求、玩家旅程、用户选择）。

结论：**COMPLETE**——UX 规格已逐章节编写并批准。

---

## 推荐的后续步骤

- 运行 `/ux-review [filename]` 以在进入实现流水线之前验证此规格
- 运行 `/ux-design [next-screen]` 以继续设计剩余的屏幕或流程
- 一旦所有关键屏幕都有已批准的 UX 规格，运行 `/gate-check production`
