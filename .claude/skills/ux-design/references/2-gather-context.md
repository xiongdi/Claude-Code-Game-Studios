# /ux-design — 第 2 节与第 2b 节：收集上下文与改造模式检测

> 属于 `/ux-design` 的一部分。`SKILL.md` 规定了何时阅读本文件；它所解析的设置
> 以及其后续标题下的规则在此仍然适用。

## 2. 收集上下文（阅读阶段）

**本文件内容：**

- 2a：必读内容
- 2b：玩家旅程
- 2c：GDD 的 UI 需求
- 2d：现有 UX 规格
- 2e：交互模式库
- 2f：美术圣经
- 2g：无障碍需求
- 2h：输入方式（来自项目配置）
- 2i：呈现上下文摘要

在向用户提出任何问题**之前**，先阅读所有相关上下文。本技能的价值在于
带着充分的信息而来。按章节阅读每份 GDD 和美术圣经：使用 Grep 工具（模式 `^#`，内容模式）
找到所需的标题，然后用 offset 和 limit 读取这些范围。

### 2a：必读内容

- **游戏概念**：阅读 `design/gdd/game-concept.md` —— 或 `design/game-brief.md`，
  即在 `rigor: minimal` 下替代它的一页式简报 —— 如果两者都不存在，则警告：
  > "未找到游戏概念。请先运行 `/brainstorm` 以在开始设计 UX 之前确立游戏的
  > 基础。"
  > 如果用户要求，仍可继续。

### 2b：玩家旅程

如果 `design/player-journey.md` 存在，则阅读它。对每个相关章节，提取：
- 此界面出现在哪个（些）旅程阶段？
- 玩家到达此界面时的情绪状态是什么？
- 此界面在旅程中服务于什么玩家需求？
- 此界面呈现了哪些关键时刻（来自旅程地图）？

如果玩家旅程文件不存在，记录该缺口并继续：
> "在 `design/player-journey.md` 未找到玩家旅程地图。在没有它的情况下设计
> 意味着我们将对玩家上下文做出假设。考虑在本规格起草后进行一次玩家
> 旅程会话。"

同时向 UX 规格的 Open Questions 部分添加：
> "玩家旅程地图尚未创建。请根据 `.claude/docs/templates/player-journey.md` 的模板撰写它，以确立此界面的玩家上下文。"

> **不要告诉用户去“运行 `/ux-design` 第 2b 阶段”来创建它。** 第 2b 阶段
> 就是这一步 —— 即*读取*该文件的那一步。这种补救是循环的：它
> 把用户送回刚刚报告了缺口的检查。没有任何技能
> 会写入 `design/player-journey.md`；它是根据其模板手工撰写的。

### 2c：GDD 的 UI 需求

对 `design/gdd/*.md` 执行 Glob，并 grep `UI Requirements` 章节。阅读任何其
UI Requirements 章节按名称或类别引用了此界面的 GDD。

这些 GDD 的 UI Requirements 是本规格的**需求输入**。将它们收集为
规格必须满足的约束列表。

如果设计 HUD，你需要**每个**系统的 UI Requirements —— HUD
会聚合它们。用一次扫描收集它们，而不是逐个打开每份 GDD：

```
Grep pattern="^#+ .*UI Requirements" glob="design/gdd/*.md" output_mode="content" -A 20
```

先确定分母（对 `design/gdd/*.md` 执行 glob，计数 **N**），然后对照它检查
匹配数量。只统计系统 GDD：`game-concept.md`、
`systems-index.md`、`game-pillars.md`、`gameplay-tags.md`、`entity-registry.md`、
`fixture-swap-ledger.md`、`sound-bible.md` 以及任何 `gdd-cross-review-*.md` 也位于
那里，但它们不是系统，也没有可聚合的 UI。
**一份没有 UI Requirements 章节的 GDD 并不等于一份
没有 UI 需求的 GDD** —— 它可能早于该章节出现。列出未匹配的那些，并
与用户确认它们确实是无界面的，然后再将它们从 HUD 的需求集中排除；
一个静默省略某个系统读数的 HUD 正是这种聚合要防止的失败。

### 2d：现有 UX 规格

对 `design/ux/*.md` 执行 Glob，并记录哪些界面已有规格。对于将
链接到当前界面或从当前界面链接的界面，阅读它们的导航/流程章节，以
找出本规格必须匹配的入口和出口点。

### 2e：交互模式库

如果 `design/ux/interaction-patterns.md` 存在，阅读模式目录索引
（模式名称及其一行描述的列表）。不要阅读完整的模式细节 —— 只读目录。
这会告诉你哪些模式已经存在，以便你可以引用它们而不是重新发明它们。

### 2f：美术圣经

检查 `design/art/art-bible.md`。如果找到，阅读视觉方向
章节。UX 布局必须与已经做出的美学承诺保持一致。

### 2g：无障碍需求

检查 `design/accessibility-requirements.md`。如果找到，阅读它。规格
必须满足其中承诺的无障碍等级。

### 2h：输入方式（来自项目配置）

从 `project.yaml` 读取 `platform` 块；如果 `project.yaml` 没有
`platform` 块，则回退到 `.claude/docs/technical-preferences.md` 的
`## Input & Platform` 章节。存储这些值以供整个技能使用 ——
它们驱动交互映射并为无障碍需求提供依据：

- **主要输入** — `platform.primary_input` — 本游戏的主导输入
- **手柄支持** — `platform.gamepad_support` — Full / Partial / None
- **触摸支持** — `platform.touch_support` — Full / Partial / None
- **目标平台** — `platform.targets` — 用于安全区域和宽高比决策
- **输入方式** — 受支持方式的集合。从
  `project.yaml` 读取时，推导它：如果 `targets` 中包含 `PC` 或 `Web`，则为键盘/鼠标；
  如果手柄支持为 Full/Partial，则为手柄；如果触摸支持为
  Full/Partial，则为触摸；再加上主要输入。回退到
  `technical-preferences.md` 时，使用其显式的 Input Methods 字段。

如果两个来源都未配置，询问一次：
> "输入方式尚未配置。本游戏的目标是什么？"
> 选项："仅键盘/鼠标"、"仅手柄"、"两者（PC + 主机）"、"触摸（移动端）"、"以上全部"
>
> （运行 `/setup-engine` 以永久保存此设置，这样就不会再被询问。）

在本次会话的其余部分存储该答案。**不要**按章节
或按界面再次询问。

### 2i：呈现上下文摘要

在进行任何设计工作之前，向用户呈现一份简要摘要：

> **正在设计：[界面/流程名称]**
> - 模式：[UX 规格 / HUD 设计 / 模式库]
> - 旅程阶段：[来自 player-journey.md，或“未知 —— 无旅程地图”]
> - 为本规格提供输入的 GDD 需求：[数量与名称，或“未找到”]
> - 已有规格的相关界面：[列表，或“尚无”]
> - 可用的已知模式：[数量，或“尚无模式库”]
> - 无障碍等级：[来自需求文档，或“尚未定义”]
> - 输入方式：[从 `project.yaml` 的 platform 块推导，或“已在上面询问”]

然后询问："在我们开始之前，还有什么需要我阅读的吗，还是我们继续？"

---

## 2b. 改造模式检测

在创建骨架之前，检查目标输出文件是否已经存在。

对第 1 阶段解析出的输出路径执行 Glob —— `design/ux/[filename].md`，或在
`accessibility` 模式下为 `design/accessibility-requirements.md`。

**如果文件存在 —— 改造模式：**
- 完整阅读该文件
- 对每个预期章节，检查正文是否有真实内容（多于一个 `[To be designed]` 占位符）还是为空/占位符
- 向用户呈现章节状态摘要：

> "在 `design/ux/[filename].md` 找到现有 UX 规格。以下是已完成的内容：
>
> | 章节 | 状态 |
> |---------|--------|
> | 目的与玩家需求 | [Complete / Empty / Placeholder] |
> | 到达时的玩家上下文 | ... |
> | 导航位置 | ... |
> | 入口与出口点 | ... |
> | 布局规格 | ... |
> | 状态与变体 | ... |
> | 交互映射 | ... |
> | 数据需求 | ... |
> | 触发的事件 | ... |
> | 过渡与动画 | ... |
> | 输入方式完整性检查清单 | ... |
> | 无障碍 | ... |
> | 本地化考量 | ... |
> | 验收标准 | ... |
> | 待解决问题 | ... |
>
> （各行是当前模式下骨架自身的 `##` 标题 —— 上面的列表是
> UX 规格模式；HUD 和无障碍模式列出其骨架的标题。）
>
> 我将只处理 [N] 个未完成的章节 —— 现有内容不会被覆盖。"

- 跳过第 3 节（骨架创建）—— 文件已经存在
- 在第 4 阶段（章节撰写）中，只处理状态为 Empty 或 Placeholder 的章节
- 使用 `Edit` 就地填充占位符，而不是创建新的骨架

**如果文件不存在 —— 全新撰写模式：**
照常进入第 3 阶段（创建文件骨架）。

---
