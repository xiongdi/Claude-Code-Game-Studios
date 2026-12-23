---
name: design-system
description: "Section-by-section GDD authoring for one system — walks through each required section, cross-references dependencies."
argument-hint: "<system-name> [--review full|lean|solo]"
user-invocable: true
allowed-tools: Read, Glob, Grep, Write, Edit, AskUserQuestion, TaskCreate, TaskGet, TaskList, TaskUpdate, Bash(bash "*/.claude/skills/design-system/../../hooks/yaml-helper.sh" resolve_config *), Bash(bash .claude/scripts/registry.sh *)
model: sonnet
---

!`bash "${CLAUDE_SKILL_DIR}/../../hooks/yaml-helper.sh" resolve_config --keys review_mode,automation,workflow,docs.density,system_overrides`

已在上面解析完成——直接使用；`--review` 会覆盖 `review_mode`。若无此块 →
使用 `.claude/docs/config-resolution.md` 中的默认值。

# 设计系统

**此技能不会派生任何 agent**——无论是为某个章节，还是为
CD-GDD-ALIGN 签核，即使对方要求某位专家或"创意总监"的视角也是如此：
每位专家检查了什么，都记录在 `references/` 下的 lens 文件中，由你在此处应用。
（agent 文件是为其他技能准备的。）

当此技能被调用时：

## 1. 解析参数并校验

**现在读取 `references/1-parse-arguments.md` 并遵循它**——本阶段的步骤在该文件中，而不在此处。如果对话在本阶段被压缩或恢复，请重新读取它。

## 2. 收集上下文（读取阶段）

**现在读取 `references/2-gather-context.md` 并遵循它**——本阶段的步骤在该文件中，而不在此处。如果对话在本阶段被压缩或恢复，请重新读取它。

## 3. 创建文件骨架

**现在读取 `references/3-file-skeleton.md` 并遵循它**——本阶段的步骤在该文件中，而不在此处。如果对话在本阶段被压缩或恢复，请重新读取它。

## 4. 逐章节设计

**现在读取 `references/4-section-design.md` 并遵循它**——本阶段的步骤在该文件中，而不在此处。如果对话在本阶段被压缩或恢复，请重新读取它。

## 5. 设计后校验

**现在读取 `references/5-post-design.md` 并遵循它**——本阶段的步骤在该文件中，而不在此处。如果对话在本阶段被压缩或恢复，请重新读取它。

## 6. 专家路由

章节步骤会通过专家的视角来审视工作
（`references/lens-creative-director.md`、`references/lens-systems-designer.md`、
`references/lens-qa-lead.md` 和 `references/lens-specialists.md`，各自在其步骤要求时读取）；
此表决定某个系统的 Section C 使用哪些角色的视角。
你负责运行流程并亲自应用每个视角。

**此处的行有意比九个 `Category` 值更细粒度**——战斗的合适专家
并不是寻路的合适专家，而两者都属于 `Gameplay`。分两步解析：先从
`systems-index.md` 中取得该系统的 `Category`，再在其中挑选与系统实际
功能相符的行。每个类别至少有一行，因此不会有任何遗漏。

| `Category` | 从以下行中选择 |
|---|---|
| `Gameplay` | 战斗/伤害/生命值 · AI/寻路/行为 · 动画/角色移动 · 角色系统 · 相机/输入/控制 |
| `Core` | 基础/基础设施 · 相机/输入/控制 |
| `Persistence` | 基础/基础设施 |
| `Economy` | 经济/掉落/制作 |
| `Progression` | 成长/经验/技能 |
| `UI` | UI 系统 · 视觉效果（当该系统是与 HUD 相邻的 VFX 时） |
| `Audio` | 音频系统 |
| `Narrative` | 对话/任务/设定 |
| `Meta` | 基础/基础设施（分析、教程管线） · UI 系统（无障碍选项界面） |

如果两行都符合，则使用它们 Primary 角色的并集，并说明原因。

| 系统类型 | Primary 角色 | Supporting 角色 |
|----------------|---------------|---------------------|
| **基础/基础设施**（事件总线、存档/读档、场景管理、服务定位器） | `systems-designer` | `gameplay-programmer`（可行性）、`engine-programmer`（引擎集成） |
| 战斗、伤害、生命值 | `game-designer` | `systems-designer`（公式）、`ai-programmer`（敌人 AI）、`art-director`（命中反馈视觉方向、VFX 意图） |
| 经济、掉落、制作 | `economy-designer` | `systems-designer`（曲线）、`game-designer`（循环） |
| 成长、经验、技能 | `game-designer` | `systems-designer`（曲线）、`economy-designer`（消耗） |
| 对话、任务、设定 | `game-designer` | `narrative-director`（故事）、`writer`（内容）、`art-director`（角色视觉档案、过场基调） |
| UI 系统（HUD、菜单） | `game-designer` | `ux-designer`（流程）、`ui-programmer`（可行性）、`art-director`（视觉风格方向）、`technical-artist`（渲染/着色器约束） |
| 音频系统 | `game-designer` | `audio-director`（方向）、`sound-designer`（规格） |
| AI、寻路、行为 | `game-designer` | `ai-programmer`（实现）、`systems-designer`（评分） |
| 关卡/世界系统 | `game-designer` | `level-designer`（空间）、`world-builder`（设定） |
| 相机、输入、控制 | `game-designer` | `ux-designer`（手感）、`gameplay-programmer`（可行性） |
| 动画、角色移动 | `game-designer` | `art-director`（动画风格、姿态语言）、`technical-artist`（绑定/混合约束）、`gameplay-programmer`（手感） |
| 视觉效果、粒子、着色器 | `game-designer` | `art-director`（VFX 视觉方向）、`technical-artist`（性能预算、着色器复杂度）、`systems-designer`（触发/状态集成） |
| 角色系统（属性、原型） | `game-designer` | `art-director`（角色视觉原型）、`narrative-director`（角色弧线对齐）、`systems-designer`（属性公式） |

**应用视角时**：
- 以该角色的身份审视系统名称、概念摘要、依赖 GDD 摘录以及当前章节，
  并将其观点写成一个以角色命名的独立区块
- 通过 `AskUserQuestion` 向用户呈现这些观点以及它们之间的任何冲突
- 由用户决定；由你写入文件

---

## 7. 恢复与续做

如果会话被中断（压缩、崩溃、新会话）：

1. 读取 `production/session-state/active.md`——它记录了当前系统以及
   哪些章节已完成
2. 读取 `design/gdd/[system-name].md`——有实际内容的章节即已完成；
   仍为 `[To be designed]` 的章节还需要处理。按章节读取：用 Grep 工具
   查找标题（模式 `^#`，内容模式），再用 offset 和 limit 读取这些范围。
3. 从下一个未完成的章节继续——无需重新讨论已完成的章节

这正是增量写入重要的原因：每个已批准的章节都能在任何中断中保留下来。

---

## 协作协议

**在 `collaborative` 模式（默认）下。** 对于 `guided` 和 `autonomous`
模式，请参阅 `.claude/docs/automation-modes.md` 中的各模式规则——
下面的"绝不"条目描述的是协作模式的要求，而非普遍适用的规则。

此技能在每一步都遵循协作设计原则：

1. 每个章节都遵循 **提问 -> 选项 -> 决策 -> 草稿 -> 批准**
2. 在每个决策点使用 **AskUserQuestion**（解释 -> 捕获模式）：
   - 阶段 2："准备好开始了吗，还是需要更多上下文？"
   - 阶段 3："我可以创建骨架吗？"
   - 阶段 4（每个章节）：设计问题、方案选项、草稿批准
   - 阶段 5："我可以更新实体注册表吗？我可以更新系统
     索引吗？接下来做什么？"——**而不是**"运行设计评审吗？"：§5c 禁止内联提供
     `/design-review`，因为评审 agent 不得继承本会话的设计历史。阶段 5c 呈现交接；它从不询问。
3. 在创建骨架之前以及每次写入章节之前，询问 **"我可以写入 [filepath] 吗？"**
4. **增量写入**：每个章节在批准后立即写入文件
5. **会话状态更新**：每次写入章节后
6. **交叉引用**：每个章节都检查现有 GDD 是否存在冲突
7. **专家路由**：复杂章节会获得专家 agent 的意见，并呈现给
   用户决策——绝不静默写入

**绝不**自动生成完整 GDD 并把它当作既成事实呈现。
**绝不**在未经用户批准的情况下写入章节。
**绝不**在不标记冲突的情况下与已批准的现有 GDD 相矛盾。
**始终**说明决策的来源（依赖 GDD、支柱、用户选择）。

## 上下文窗口感知

这是一个长时间运行的技能。每写完一个章节后，检查状态栏
是否显示上下文达到或超过 70%。如果是，请在回复中追加此提示：

> **上下文即将达到上限（≥70%）。** 你的进度已保存——所有已批准的
> 章节都已写入 `design/gdd/[system-name].md`。准备好继续时，
> 打开一个新的 Claude Code 会话并运行 `/design-system [system-name]`——它会
> 检测哪些章节已完成，并从下一个章节继续。

---

## 建议的后续步骤

- 在**新会话**中运行 `/design-review design/gdd/[system-name].md`，独立校验已完成的 GDD
- 运行 `/consistency-check`，验证此 GDD 的数值与其他 GDD 不冲突
- 运行 `/map-systems next`，转向下一个最高优先级的未设计系统
- 当所有 MVP GDD 都已编写并评审完毕后，运行 `/gate-check technical-setup`
