---
name: art-bible
description: "Author the Art Bible — visual identity gating asset production. Run before /map-systems."
argument-hint: "[--review full|lean|solo]"
user-invocable: true
allowed-tools: Read, Glob, Grep, Write, Edit, Agent, AskUserQuestion, Bash(bash "*/.claude/skills/art-bible/../../hooks/yaml-helper.sh" resolve_config *)
model: sonnet
---

!`bash "${CLAUDE_SKILL_DIR}/../../hooks/yaml-helper.sh" resolve_config --keys review_mode,automation,workflow,docs.density`

已在上方解析——按原样使用；`--review` 会覆盖 `review_mode`。若无此块 →
使用 `.claude/docs/config-resolution.md` 中的默认值。

# 美术圣经


## 阶段 0：解析参数与上下文检查


标准规则见 `.claude/docs/director-gates.md`。本技能自行运行其唯一的门禁 AD-ART-BIBLE（阶段 5），并读取 `.claude/docs/director-gates/ad-art-bible.md` 作为检查清单。

**谁起草什么。** 仅第 1–4 节和第 9 节会派生 `art-director`：这些草稿由该智能体产出比由本对话产出得分更高。其他任何内容都不派生——第 5–8 节不派生，AD-ART-BIBLE 签核也不派生，即使对方要求"美术总监的"评审：那些检查在视角文件和门禁文件中，由你在此处应用。

**第 5–8 节由你亲自通过各自的视角起草。** 美术总监、UX 和技术美术专家带来的内容在 `references/` 中：在起草这些章节中的第一节之前阅读 `references/lens-art-director.md`，仅在起草第 7 节时阅读 `lens-ux-designer.md`，仅在起草第 8 节时阅读 `lens-technical-artist.md`。每个文件只读一次；它会在本次运行的剩余过程中保留在上下文中。在第 7 节和第 8 节之外，不要加载 `references/lens-ux-designer.md` 或 `references/lens-technical-artist.md`。


每次 `AskUserQuestion` 调用都遵循 `.claude/docs/automation-modes.md`（协作模式始终询问 · 引导模式仅询问主要问题 · 自主模式记录并继续；`automation_always_ask` 类别始终提示）。

**`docs.density`** —— 它控制每节的*深度*，而 `workflow` 控制存在哪些章节。`modes.rigor` 同时设置两者；单独设置 `docs.density` 可只改变深度：`terse`（默认，通过 `rigor: minimal`）= 每节为约束 + 引用的项目符号列表；`balanced` = 用段落解释每个视觉选择（`rigor: standard`）；`thorough` = 完整散文，包括风格探索、引用以及每个选择的理由。将其应用于你撰写的每一节。

**`workflow`**（见 `.claude/docs/workflow-modes.md`）：
- `full` —— 全部 9 个美术圣经章节均为必需。
- `standard` —— 仅当项目中存在视觉资产故事时才必需；必需时第 1–4 节为最低要求。`workflow_overrides.art_bible_strict: true` 会强制要求全部 9 节，无论层级如何。
- `minimal` —— 非必需。仍可自愿运行。

读取 `design/gdd/game-concept.md` —— 或 `design/game-brief.md`，即在 `rigor: minimal` 下替代它的一页简报。按节读取：用 Grep 工具（模式 `^#`，内容模式）找到所需标题，再用 offset 和 limit 读取这些范围。若两者都不存在，则以如下内容失败：
> "未找到游戏概念。请先运行 `/brainstorm` —— 美术圣经在游戏概念获批之后撰写。"

从 game-concept.md 中提取（若为一页简报：工作标题、推介语、"面向谁 / 他们感受什么"一行和 Label 行，旧版简报中的"美术与音频方向"——它没有支柱、视觉身份锚点或平台）：
- 游戏标题（工作标题）
- 核心幻想与电梯推介
- 游戏支柱（全部）
- **视觉身份锚点**章节（若存在，来自 brainstorm 阶段 4 的美术总监输出）
- 目标平台（若有注明）

**改造模式检测**：Glob `design/art/art-bible.md`。若文件存在，**不读取文档**即构建状态表——你即将只撰写*不完整*的章节，因此加载已完成的章节等于加载你根本不会碰的内容：

```
Grep pattern="^## " path="design/art/art-bible.md" output_mode="content" -n
Grep pattern="\[To be designed\]|\[TBD\]|\[To be written\]|^_?TODO" path="design/art/art-bible.md" output_mode="content" -n
```

- 第一个 grep 给出章节标题及其行号——相邻标题之间的间隔即该节的大小。
- 第二个给出占位标记及其所在位置。
- 若某节到下一个标题之间有实质内容且内部无占位标记，则为**已完成**；若其范围内有标记，则为**占位**；若相邻标题紧挨，则为**空**。
- 若两个 grep 对某节留下真正的歧义，用 `Read(offset, limit)` 读取*该节*的行范围——绝不读取整个文件。
- 构建章节状态表：

```
Section | Status
--------|--------
1. Visual Identity Statement | [Complete / Empty / Placeholder]
2. Mood & Atmosphere | ...
3. Shape Language | ...
4. Color System | ...
5. Character Design Direction | ...
6. Environment Design Language | ...
7. UI/HUD Visual Direction | ...
8. Asset Standards | ...
9. Reference Direction | ...
```

- 向用户展示此表：
  > "在 `design/art/art-bible.md` 找到现有美术圣经。[N] 节已完成，[M] 节需要内容。我将只处理不完整的章节——现有内容不会被改动。"
- 只处理状态为 Empty 或 Placeholder 的章节。不要重新撰写已完成的章节。

若文件不存在，则为全新撰写会话。第一个获批的章节会从 `.claude/docs/templates/art-bible.md` 创建文件，其九个 `## N. Name` 标题正是改造模式读取的标题——先询问："我可以从美术圣经模板创建 `design/art/art-bible.md` 吗？"随后每个获批章节用 `Edit` 替换其自身的 `[To be designed]` 行；保持标题与模板一致。

**章节的批准即其写入许可。** 每节都通过一次 `AskUserQuestion` 获批，其批准选项为 `[A] Lock this in and write it to design/art/art-bible.md`（第 1 节的完整选项列表见下文）。选择它即表示批准写入该节；无论全新还是改造，没有它就不写入任何章节。

提取性能预算和引擎以用于资产标准约束：从 `project.yaml` 读取 `performance.*` 和 `engine.name`；对于任何缺失或为空的键（包括 `project.yaml` 没有 `performance` 或 `engine` 块的情况），回退到 `.claude/docs/technical-preferences.md`。

---

## 阶段 1：框架设定

在撰写任何内容之前，展示会话上下文并询问两个问题：

使用 `AskUserQuestion`，包含两个标签页：
- 标签页 **"Scope"** —— "今天需要撰写哪些章节？"
  选项：`Full bible — all 9 sections` / `Visual identity core (sections 1–4 only)` / `Asset standards only (section 8)` / `Resume — fill in missing sections`

  **将解析出的 `workflow` 层级实际要求的选项标记为 (Recommended)，并说明原因**——层级已经决定了这一点，用户不应为了回答而必须了解层级表：
  - `full` → **Full bible** —— 此层级要求全部 9 节。
  - `standard` → **Visual identity core (sections 1–4 only)** —— 这是美术圣经被要求时的文档化最低要求。说明："`standard` 要求的是第 1–4 节；如果你需要，第 5–9 节也可用。"
  - `minimal` → 不要求美术圣经。在询问前说明这一点，并将第 1–4 节作为"需要时有用"的选项提供，而不是默认 9 节。
  - `workflow_overrides.art_bible_strict: true` → 无论层级如何均为 **Full bible**。

  这是本技能中最大的成本杠杆：在层级只要求 4 节时撰写 9 节，会使运行时间增加一倍以上，而产出的工件下游没有任何东西会检查。
- 标签页 **"References"** —— "你是否有定义视觉方向的参考游戏、电影或美术作品？"
  （自由文本——让用户输入具体标题。此处不要预设选项。）

若 game-concept.md 有视觉身份锚点章节，注明：
> "从 brainstorm 找到视觉身份锚点：'[锚点名称] — [一行规则]'。我将以此作为美术圣经的基础。"

**只撰写所选范围内的章节。** 阶段 2–4 只运行其中的章节——对于 `Resume`，即改造表中 Empty 和 Placeholder 的行——并跳过其他所有章节，以及任何没有剩余章节的阶段。阶段 6 会列出本次运行未撰写的每一节及原因。

---

## 阶段 2：视觉身份基础（第 1–4 节）

这四节定义核心视觉语言。**所有其他章节都从它们衍生。** 撰写每一节并在进入下一节之前写入文件。

> **本阶段的派生策略。** 第 1 节单独派生——它是基础性的，用户需要在其他任何内容建立其上之前，在锚点方向之间做出选择。随后第 2–4 节在**一次** `art-director` 调用中派生，而非三次：它们是同一个智能体接收相同的输入（视觉身份陈述 + 支柱），而氛围、形状和色彩相互依存——美术总监会一起定义它们，而非孤立地定义。分开调用会让智能体在不知道它刚刚写下的形状语言的情况下推理色彩。
>
> **这并非减少专家参与**——每一节仍由专家撰写，这正是 `.claude/docs/effects-map.md` 关于美术圣经派生是强制性的要点。这只是对同样三节用一次调用代替三次。逐节用户批准和立即写入文件保持不变。

### 第 1 节：视觉身份陈述

**目标**：一行视觉规则加上 2–3 条支持性原则，用于解决视觉歧义。

若 game-concept.md 中存在视觉锚点：展示它并询问：
- "直接基于此锚点构建？"
- "在扩展前修订它？"
- "以新选项重新开始？"

**智能体派生（强制）**：通过 `Agent` 派生 `art-director`：
- 提供：游戏概念（电梯推介、核心幻想）、完整支柱集、目标平台、阶段 1 框架中的任何参考游戏/美术、视觉锚点（若存在）
- 要求："为此游戏起草一份视觉身份陈述。提供：(1) 一行视觉规则，可解决任何视觉决策歧义；(2) 2–3 条支持性视觉原则，每条附一句设计测试（'当 X 有歧义时，此原则说选择 Y'）。将所有原则直接锚定在所述支柱上——每条原则必须服务于特定支柱。（对于没有支柱的一页简报，将其锚定在推介语和'他们感受什么'一行上。）"

向用户展示美术总监的草稿。使用 `AskUserQuestion`：
- 选项：`[A] Lock this in and write it to design/art/art-bible.md` / `[B] Revise the one-liner` / `[C] Revise a supporting principle` / `[D] Describe my own direction`

立即将获批章节写入文件。

### 第 2 节：氛围与气氛

**目标**：按游戏状态划分的情绪目标——具体到灯光美术师可以据此工作。

对每个主要游戏状态（例如探索、战斗、胜利、失败、菜单——根据本游戏的状态调整），定义：
- 主要情绪/氛围目标
- 灯光特征（时间、色温、对比度水平）
- 氛围描述词（3–5 个形容词）
- 能量水平（狂乱 / 沉稳 / 沉思 / 等）

**第 2–4 节的智能体派生——一次调用，在此处发出。** 通过 `Agent` 派生 `art-director`，提供已锁定的视觉身份陈述和支柱集，并在单一简报中要求全部三节：

1. **氛围与气氛** —— "为此游戏的每个主要游戏状态定义氛围和气氛目标。要具体——'黑暗而险恶'不够。指明确切的情绪目标、灯光特征（暖/冷、高/低对比度、时间方向），以及至少一个承载氛围的视觉元素。每个游戏状态必须在视觉上与其他状态明显不同。"
2. **形状语言** —— "为此游戏定义形状语言。将每条形状原则与视觉身份陈述和特定游戏支柱联系起来。解释这些形状选择在情感上向玩家传达了什么。"
3. **色彩系统** —— "为此游戏设计色彩系统。每个语义色彩分配都必须解释——为什么这种颜色在这个世界中意味着危险/安全/奖励？找出哪些颜色对可能对色盲玩家失效，并指定需要哪些备用线索。"

要求三者**相互一致**——调色板必须服务于氛围目标和形状层级——并以三个分别标注的块返回，以便各自单独批准和写入。

然后向用户展示**第 2 节**，批准它，并在进入第 3 节之前立即写入文件。不要一次展示全部三节：批处理在派生中，不在评审中。

### 第 3 节：形状语言

**目标**：使本游戏世界在视觉上连贯且可区分的几何词汇。

涵盖：
- 角色剪影哲学（在缩略图尺寸下可读性如何？每个原型的区分特征？）
- 环境几何（棱角/曲线/有机/几何——哪种占主导，为什么？）
- UI 形状语法（UI 是否呼应世界美学，还是独立的 HUD 语言？）
- 主角形状 vs. 辅助形状（什么吸引视线，什么后退？）

**草稿来源**：在第 2 节下发出的第 2–4 节派生——使用其返回的形状语言块。不要再次派生。

立即将获批章节写入文件。

### 第 4 节：色彩系统

**目标**：完整、可制作的调色板系统，同时服务于美学和传达需求。

涵盖：
- 主调色板（5–7 种颜色及其角色——不只是十六进制代码，而是每种颜色在这个世界中的含义）
- 语义色彩用法（红色传达什么？金色？蓝色？白色？建立色彩词汇）
- 按生物群系或按区域的色温规则（若游戏有不同区域）
- UI 调色板（可能与世界调色板不同——明确界定分歧）
- 色盲安全：哪些语义颜色需要形状/图标/声音备用

**草稿来源**：在第 2 节下发出的第 2–4 节派生——使用其返回的色彩系统块。不要再次派生。

立即将获批章节写入文件。

---

## 阶段 3：制作指南（第 5–8 节）

这些章节将视觉身份转化为具体的制作规则。它们应具体到外包团队无需额外简报即可遵循。

### 第 5 节：角色设计方向

**第 5–6 节——一份草稿，在此处制作。** 两节都建立在相同输入（第 1–4 节）之上，因此现在在视角下起草两者：

1. **角色设计方向** —— 涵盖：玩家角色的视觉原型（若有）、每种角色类型的区分特征规则（玩家如何一眼区分敌人/NPC/盟友？）、表情/姿态风格目标（僵硬/富有表现力/写实/夸张），以及 LOD 哲学（在游戏摄像机距离下保留多少细节？）。
2. **环境设计语言** —— 涵盖：建筑风格及其与世界文化/历史的关系、纹理哲学（手绘 vs. PBR vs. 风格化——为什么为本游戏做此选择？）、道具密度规则（稀疏/密集——每种区域类型的驱动因素是什么？），以及环境叙事指南（哪些视觉细节应在无文字的情况下讲述故事？）。

要求角色和环境**彼此可辨识**——角色剪影必须在同一草稿定义的环境纹理密度下可读。保留两个分别标注的块。

先展示**第 5 节**，批准，写入文件，然后第 6 节。

### 第 6 节：环境设计语言

**草稿来源**：在第 5 节下制作的第 5–6 节草稿——使用其环境块。不要从头重新起草。

将获批章节写入文件。

### 第 7 节：UI/HUD 视觉方向

**两个视图，分别撰写。** 首先在美术视角下起草**美术视图**：叙事性 vs. 屏幕空间 HUD、字体方向（字体个性、字重、大小层级）、图标风格（扁平/描边/插画/照片级写实）、UI 元素的动画感觉。然后阅读 `references/lens-ux-designer.md` 并撰写**UX 视图**作为独立块：视觉方向是否支持本游戏所需的交互模式？标记美术方向与可读性/无障碍需求之间的任何冲突。

展示两个块。若它们冲突（例如美术视图想要精致的叙事性 UI，但 UX 视图发现它会降低战斗可读性），明确呈现冲突及双方立场。不要静默解决——使用 `AskUserQuestion` 让用户决定。

将获批章节写入文件。

### 第 8 节：资产标准

**两个视图，分别撰写。** 首先在美术视角下起草**美术视图**：文件格式偏好、命名约定方向、纹理分辨率层级、LOD 级别预期、导出设置哲学。然后阅读 `references/lens-technical-artist.md` 并撰写**技术视图**作为独立块：引擎特定的硬约束——每个资产类别的多边形数量预算、纹理内存限制、材质槽数量、导入器约束，以及性能预算中的任何内容（`project.yaml` 中的 `performance.*`，回退到 `.claude/docs/technical-preferences.md`）。

若任何美术偏好与技术约束冲突（例如美术总监想要 4K 纹理，但性能预算要求移动端使用 2K），明确呈现冲突及双方立场——理想标准和受限标准，以及权衡。不要静默解决——使用 `AskUserQuestion` 让用户选择（选项：理想标准、受限标准，或记录两者并允许逐资产判断）。资产标准中的歧义正是制作成本的来源。

将获批章节写入文件。

---

## 阶段 4：参考方向（第 9 节）

**目标**：精选的参考集，明确说明从每个来源取什么、避免什么。

**智能体派生**：通过 `Agent` 派生 `art-director`，提供已完成的第 1–8 节。要求："为此游戏汇编参考方向。提供 3–5 个参考来源（游戏、电影、艺术风格或特定艺术家）。对每个来源：命名它，明确指定从中汲取的具体视觉元素（不是'整体美学'——而是具体技术、色彩选择或构图规则），并明确指定要避免或偏离的内容（以防止'试图复制 X'的解读）。参考应是叠加的——不应有两个参考指向完全相同的方向。"

将获批章节写入文件。

---

## 阶段 5：美术总监签核

**评审模式检查**——在运行 AD-ART-BIBLE 之前应用：
- `solo` → 跳过。注明："AD-ART-BIBLE 已跳过——Solo 模式。"然后记录跳过（见下文）并继续到阶段 6。
- `lean` → 跳过（不是 PHASE-GATE）。注明："AD-ART-BIBLE 已跳过——Lean 模式。"然后记录跳过（见下文）并继续到阶段 6。
- `full` → 按下文运行。

在任一跳过情况下，询问"我可以将跳过的签核记录在 `design/art/art-bible.md` 的头部吗？"，若同意，将头部的
`> **Art Director Sign-Off (AD-ART-BIBLE)**: [Not yet reviewed]` 替换为
`> **Art Director Sign-Off (AD-ART-BIBLE)**: SKIPPED [date] — [solo|lean] mode`
——门禁接受任一形式作为已记录的签核。

所有章节完成后（或阶段 1 的范围集完成后），由你亲自在本对话中运行门禁 **AD-ART-BIBLE**——不要为此派生 `art-director` 或任何智能体；门禁文件中关于派生智能体读取它的说明，以及 director-gates.md 中的派生步骤，在本技能中不适用：读取 `.claude/docs/director-gates/ad-art-bible.md`，并将其 Prompt 作为检查清单应用于磁盘上已写好的美术圣经（按节重新读取；不要凭对草稿的记忆判断），签核规则见 `references/lens-art-director.md`。为每个发现指明其所属章节。最努力寻找缺失的内容（UI 调色板、备用线索、预算），而不仅是已有的内容。

其输入：美术圣经路径（`design/art/art-bible.md`）；游戏支柱和核心幻想；平台和性能约束（`project.yaml` 中的 `platform.*` 和 `performance.*`，回退到 `.claude/docs/technical-preferences.md`）；以及视觉身份锚点。当阶段 0 读取的是一页简报时，使用其推介语和"他们感受什么"一行作为支柱和幻想，使用其 Label 行（旧版简报中的"美术与音频方向"）作为锚点。
先单独一行打印裁决令牌（`AD-ART-BIBLE: APPROVE`），然后打印发现。

按 `director-gates.md` 中的标准规则处理裁决。
在 `Revise flagged items` 时，或为解决 REJECT，按最初起草的方式重新起草每个被标记的章节——第 1–4 节和第 9 节用 `art-director`；第 5–8 节用其视角，第 7 节另加 UX 视角，第 8 节另加技术美术视角，两个视图再次展示——然后像任何其他章节一样展示、批准并写入，之后才记录 `REVISED [date]`。
`NOT ASSESSED` 回答绝不是批准：指明缺失的输入，然后提供它并重新运行门禁，或记录 `NOT ASSESSED`。
在美术圣经的状态头部记录裁决：
`> **Art Director Sign-Off (AD-ART-BIBLE)**: APPROVED [date] / CONCERNS (accepted) [date] / REVISED [date] / NOT ASSESSED [date] — [missing input]`

---

## 阶段 6：收尾

首先，列出本次运行未撰写的九个章节中的每一节及原因——在所选范围之外，或已完成——例如 *"本次运行未撰写：第 5–9 节（在所选范围之外；`standard` 要求 1–4）。"* 在第 4 节后停止的运行绝不能读起来像一份完成的美术圣经。

在展示下一步之前，检查项目状态：
- `design/gdd/systems-index.md` 是否存在？→ map-systems 已完成，跳过该选项
- 是否已配置引擎——`project.yaml` 中存在 `engine.name`，或 `.claude/docs/technical-preferences.md` 中有已配置的 Engine 字段（不是 `[TO BE CONFIGURED]`）？→ setup-engine 已完成，跳过该选项
- `design/gdd/` 是否包含任何 `*.md` 文件？→ design-system 已运行，跳过该选项
- `design/gdd/gdd-cross-review-*.md` 是否存在？→ review-all-gdds 已完成
- GDD 是否存在（见上文检查）？→ 包含 /consistency-check 选项

使用 `AskUserQuestion` 选择下一步。仅包含基于上述状态检查真正属于下一步的选项：

在 `workflow: minimal` 下，选项池为 `/create-stories`（尚无故事）或 `/dev-story [next story]`，加上 Stop here——下面的 GDD/架构选项池仅适用于 `standard`/`full`。

**选项池——仅在尚未完成时包含：**
- `[_] Run /map-systems — decompose the concept into systems before writing GDDs`（若 systems-index.md 存在则跳过）
- `[_] Run /setup-engine — configure the engine (asset standards may need revisiting after engine is set)`（若引擎已配置则跳过）
- `[_] Run /design-system — start the first GDD`（若任何 GDD 存在则跳过）
- `[_] Run /review-all-gdds — cross-GDD consistency check (required before Technical Setup gate)`（若 gdd-cross-review-*.md 存在则跳过）
- `[_] Run /asset-spec — generate per-asset visual specs and AI generation prompts from approved GDDs`（若 GDD 存在则包含）
- `[_] Run /consistency-check — scan existing GDDs against the art bible for visual direction conflicts`（若 GDD 存在则包含）
- `[_] Run /create-architecture — author the master architecture document (next Technical Setup step)`
- `[_] Stop here`

仅对实际包含的选项分配字母 A、B、C……。将最合乎逻辑的推进流程选项标记为 `(recommended)`。

> **始终包含**（仅 `standard`/`full`）`/create-architecture` 和 Stop here 作为选项——美术圣经完成后，这些始终是有效的下一步。

---

## 协作协议

**适用于 `collaborative` 模式（默认）。** 对于 `guided` 和 `autonomous` 模式，见 `.claude/docs/automation-modes.md`——以下规则描述协作模式的要求，而非普遍行为。

每一节都遵循：**问题 → 选项 → 决定 → 草稿（第 1–4 节和第 9 节用 `art-director`；第 5–8 节用其视角）→ 批准 → 写入文件**

- 绝不单凭品味起草章节——第 1–4 节和第 9 节来自 `art-director`；第 5–8 节在 `references/` 中的视角下起草，并在展示前通过这些检查。一份草稿可覆盖多个章节（2–4 共享一次调用；5–6 一起起草）。
- 每节获批后立即写入文件——不要批处理**写入或批准**。批处理仅适用于起草；用户仍逐节查看、批准并提交。
- 向用户呈现视图之间的每个冲突——第 7 节的美术 vs UX、第 8 节的美术 vs 技术限制——绝不静默解决
- 美术圣经是一份约束文档：它以限制未来决策来换取视觉连贯性。每一节都应让人感觉它在有效地缩小解空间。

---

## 推荐的下一步

美术圣经获批后：
- 运行 `/map-systems`，在撰写 GDD 之前将概念分解为游戏系统
- 若引擎尚未配置，运行 `/setup-engine`（引擎选择后资产标准可能需要重新审视）
- 运行 `/design-system [first-system]` 开始撰写逐系统 GDD
- GDD 存在后运行 `/consistency-check`，对照美术圣经的视觉规则验证它们
- 运行 `/create-architecture` 生成主架构文档
