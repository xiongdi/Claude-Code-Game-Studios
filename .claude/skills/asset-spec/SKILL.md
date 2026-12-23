---
name: asset-spec
description: "Per-asset visual specs plus AI generation prompts from GDDs and character profiles. After the art bible."
argument-hint: "[system:<name> | level:<name> | character:<name>] [--review full|lean|solo]"
user-invocable: true
allowed-tools: Read, Glob, Grep, Write, Edit, Agent, AskUserQuestion, Bash(bash "*/.claude/skills/asset-spec/../../hooks/yaml-helper.sh" resolve_config *)
model: sonnet
---

!`bash "${CLAUDE_SKILL_DIR}/../../hooks/yaml-helper.sh" resolve_config --keys review_mode,automation`

# 资产规格



如果未提供参数，请检查 `design/assets/entity-inventory.md` 是否存在：
- 如果存在：读取它，找到第一个状态为 "Needed" 但尚无规格文件的实体或界面，并使用 `AskUserQuestion`：
  - 提示："下一个尚未编写规格的项目是 **[name]**。要为其生成规格吗？"
  - 选项：`[A] 是 — 为 [name] 编写规格` / `[B] 选择其他项目` / `[C] 到此为止`
- 如果没有实体清单：检查 `design/assets/asset-manifest.md`。如果清单存在，则执行与上述相同的流程，但从清单中读取。
- 如果两者都不存在：**启动实体与界面清单流程**（见下方 Phase 0b），而不是直接失败。

---

每次 `AskUserQuestion` 调用都遵循 `.claude/docs/automation-modes.md`
（协作模式始终询问 · 引导模式仅重大事项询问 · 自主模式记录并继续；
`automation_always_ask` 类别始终提示）。**注意**：实际调用外部图像
生成器（调用图像 API）无论 `modes.automation` 如何设置都始终会提示——
这是一项不可逆的外部操作，会被无条件保护，
与 `external_calls` 是否列在 `automation_always_ask` 中无关。
（目前此技能只输出生成提示词
*文本*；如果将来接入实时生成，该保护机制即适用。）

## Phase 0b：实体与界面清单（在无参数且无现有清单时运行）

此流程生成 `design/assets/entity-inventory.md`——游戏在视觉上所需的一切的
总清单。在资产规格工作开始前运行一次。

### 步骤 1 — 从文档中收集
并行读取所有可用的源材料，每份文档按章节读取：使用 Grep 工具（模式 `^#`，内容模式）
找到所需标题，然后用 offset 和 limit 读取这些范围。
- `design/gdd/systems-index.md` — 提取其中列出的每个系统
- GDD 资产内容 — **不要**完整读取每份 GDD。所需的两节是
  标准标题，而具名实体位于注册表中：
  ```
  Grep pattern="## (Visual/Audio Requirements|UI Requirements)" glob="design/gdd/*.md" output_mode="content" -A 25
  ```
  对于具名实体（角色、敌人、建筑、物品），如果 `design/registry/entities.yaml`
  （`entities`/`items`）存在且有条目，则读取它；否则在 GDD 中 grep 具名内容。
  仅当某份 GDD 的 Visual/Audio 章节缺失或写着 `[To be designed]` 时才完整读取它
  （Phase 1 已处理该情况）。VFX 事件会出现在 Visual/Audio 的 grep 上下文中。
- `design/art/art-bible.md` — 提取：任何具名的视觉类别、资产类型预期
- `design/narrative/` — 扫描是否存在任何角色或世界实体文档（可选——非必需）

### 步骤 2 — 构建拟议清单
将找到的所有内容整理到以下类别中：

```
Characters / Protagonists
Enemies / Creatures
Buildings / Structures
Environment / Terrain
Items / Props
VFX / Particles
UI Screens (list each screen by name)
HUD Elements
Audio (SFX, music — descriptions only, no generation prompts)
Other
```

对于每个项目，注明它是在哪份源文档中找到的。

### 步骤 3 — 呈现并协作
在对话中向用户呈现完整的拟议清单。然后使用 `AskUserQuestion`：
- 提示："我在你的 GDD 和美术圣经中找到了 **[N] 个视觉实体和 [N] 个 UI 界面**。请审阅列表——缺少什么，哪些不需要？"
- 选项：
  - `[A] 看起来不错 — 保存此清单`
  - `[B] 添加我将描述的项目`
  - `[C] 移除不适用的项目`
  - `[D] 同时添加和移除 — 让我编辑`

如果选择 [B] 或 [D]：请用户描述额外项目。接受简短描述（"一座中世纪城堡，用作关卡背景"）或详细描述——两者都可以。与用户协作处理，直到用户满意。

如果选择 [C] 或 [D]：询问要移除哪些项目以及原因。将它们从列表中移除。

### 步骤 4 — 写入清单
用户批准后，询问："我可以将实体清单写入 `design/assets/entity-inventory.md` 吗？"

写入文件：

```markdown
# Visual Entity & Screen Inventory

> Generated: [date]
> Sources: [list of source docs read]

## Entities

| # | Name | Type | Description | Source | Status |
|---|------|------|-------------|--------|--------|
| 1 | [name] | Character / Enemy / Building / Environment / Item / Other | [brief description] | [source doc] | Needed |

## UI Screens

| # | Screen Name | Description | Source | Status |
|---|-------------|-------------|--------|--------|
| 1 | Main Menu | [description] | [source] | Needed |

## HUD Elements

| # | Element | Description | Source | Status |
|---|---------|-------------|--------|--------|

## Audio

| # | Name | Type (SFX / Music / Ambient) | Description | Source | Status |
|---|------|------------------------------|-------------|--------|--------|
```

写入后，告诉用户：
> "实体清单已保存。后续步骤：
> - 为清单中的每个 UI 界面运行 `/ux-design [screen name]`
> - 为每个视觉实体运行 `/asset-spec system:[name]`、`level:[name]` 或 `character:[name]`
>   ——根据实体所属类型选择三者之一
> - 或者再次运行 `/asset-spec`，逐项处理清单"

---

## Phase 0：解析参数

提取：
- **目标类型**：`system`、`level` 或 `character`
- **目标名称**：冒号后的名称（规范化为 kebab-case）
- **审阅模式**：`--review [full|lean|solo]`（如果存在）

有效模式是在本技能顶部通过 `resolve_config --keys review_mode` 已解析出的模式，
它应用了完整链条；未设置任何值时遵循 `modes.rigor`——`minimal` 时为 `solo`（默认），
`standard` 时为 `lean`，`full` 时为 `full`。`--review` 参数仅覆盖本次运行。

**模式行为：**
- `full`：并行启动 `art-director` 和 `technical-artist`
- `lean`：仅启动 `art-director`——更快，跳过技术约束环节
- `solo`：不启动任何 agent——主会话仅依据美术圣经规则编写规格。适用于简单的资产类别，或速度比深度更重要时。

---

## Phase 1：收集上下文

在向用户询问任何问题**之前**读取所有源材料。按章节读取美术圣经和
GDD：使用 Grep 工具（模式 `^#`，内容模式）找到所需标题，然后用 offset 和 limit 读取这些范围。

### 必需读取：
- **美术圣经**：读取 `design/art/art-bible.md`——如果缺失则失败：
  > "未找到美术圣经。请先运行 `/art-bible`——资产规格锚定于美术圣经的视觉规则和资产标准。"

  **例外——最小路径。** 如果没有美术圣经但
  `design/game-brief.md` 存在（在 `rigor: minimal` 下不要求美术圣经），
  不要失败：将规格锚定于简报的 **Label** 行（旧版简报中为 **Art & audio
  direction**），
  并在输出顶部说明——"锚定于简报的一行美术方向；没有美术圣经，因此下方的颜色、形状和资产标准规则是提案，而非约束。" 可选地提供一次 `/art-bible`。
  书面规格遵循相同的锚定：其头部写为
  `> **Art direction**: design/game-brief.md (Label) — no art bible`
  以替代 `> **Art Bible**:` 行，每个资产带有
  `**Brief anchor:** [应用的简报行]` 以替代 **Art Bible
  Anchors** 块，且没有任何规格引用美术圣经章节或 §8 层级。
  提取：视觉标识声明、色彩系统（语义颜色）、形状语言、资产标准（美术圣经第 8 节——尺寸、格式、多边形预算、纹理分辨率层级）。

- **项目配置**：从 `project.yaml` 读取 `performance.*` 和 `naming.*`；对于任何缺失或为空的键（包括 `project.yaml` 没有 `performance` 或 `naming` 块的情况），回退到 `.claude/docs/technical-preferences.md`。提取性能预算和命名约定。

### 源文档读取（按目标类型）：
- **system**：读取 `design/gdd/[target-name].md`。提取 **Visual/Audio Requirements** 章节。如果它不存在或写着 `[To be designed]`：
  > "`design/gdd/[target-name].md` 的 Visual/Audio 章节为空。要么运行 `/design-system [target-name]` 完成 GDD，要么手动描述视觉需求。"
  使用 `AskUserQuestion`：`[A] 手动描述需求` / `[B] 停止——先完成 GDD`
- **level**：读取 `design/levels/[target-name].md`。提取美术需求、资产列表、VFX 需求，以及美术总监在步骤 4 中的制作概念规格。
- **character** 或 **entity**：读取 `design/narrative/characters/[target-name].md`，或在 `design/narrative/` 和 `design/assets/entity-inventory.md` 中搜索匹配条目。提取视觉描述、角色定位以及任何指定的显著特征。
  - **如果不存在源文档**：不要失败。改用 `AskUserQuestion`：
    - 提示："未找到 **[name]** 的档案。请简要描述它——一两句话即可。"
    - 选项：`[A] 现在描述` / `[B] 跳过此实体` / `[C] 到此为止`
    - 如果选择 [A]：用户的描述即成为源。简短的回答产生简洁的规格；详细的回答产生详细的规格。接受用户提供的任何详细程度并据此工作。

### 可选读取：
- **此目标的现有规格**：如果 `design/assets/specs/[target-name]-assets.md` 存在，则读取它——这是一次重新运行，Phase 2 仅提出自那以后新增或变更的内容（Phase 5 会就地更新该文件）。
- **现有清单**：如果 `design/assets/asset-manifest.md` 存在，则读取它——提取此目标已编写规格的资产以避免重复。
- **相关规格**：Glob `design/assets/specs/*.md`——扫描可能共享的资产（例如，为某个系统编写规格的通用 UI 元素可能也适用于此处）。

### 呈现上下文摘要：
> **资产规格：[目标类型] — [目标名称]**
> - 源文档：[路径] — 识别出 [N] 种资产类型
> - 美术圣经：已找到 — 资产标准位于第 8 节
> - 此目标的现有规格：[N 个已编写规格 / 无]
> - 在其他规格中找到的共享资产：[列表或 "无"]

---

## Phase 2：资产识别

从源文档中提取提到的每一种资产类型——显式的和隐含的。

**对于系统**：查找 VFX 事件、精灵引用、UI 元素、音频触发器、粒子效果、图标需求，以及任何"视觉反馈"相关表述。

**对于关卡**：查找独特的环境道具、氛围 VFX、光照设置、环境音频、天空盒/背景，以及任何区域特定的材质。

**对于角色**：查找精灵表（待机、行走、攻击、死亡）、肖像/头像、附着于能力的 VFX、UI 表现（图标、血条皮肤）。

将资产分组到以下类别：
- **Sprite / 2D Art** — 角色精灵、UI 图标、图块表
- **VFX / Particles** — 命中效果、环境粒子、屏幕效果
- **Environment** — 道具、图块、背景、天空盒
- **UI** — HUD 元素、菜单美术、字体（如果是自定义的）
- **Audio** — SFX、音乐曲目、环境循环 *(注意：音频规格仅为描述——不含生成提示词)*
- **3D Assets** — 网格、材质（如果引擎适用）

向用户呈现完整的已识别列表。使用 `AskUserQuestion`：
- 提示："我为 **[target]** 在 [N] 个类别中识别出 [N] 个资产。请在编写规格前审阅："
- 先在对话文本中显示分组列表
- 选项：`[A] 继续 — 为所有这些编写规格` / `[B] 移除一些资产` / `[C] 添加我遗漏的资产` / `[D] 调整类别`

在用户确认资产列表之前，不要进入 Phase 3。

---

## Phase 3：规格生成

根据审阅模式启动专家 agent。**同时发出所有 `Agent` 调用——不要等一个完成再开始下一个。**

### Full 模式 — 并行启动：

**`art-director`** 通过 `Agent`：
- 提供：Phase 2 的完整资产列表、美术圣经的视觉标识声明、色彩系统、形状语言、源文档的视觉需求，以及美术圣经第 9 节中提到的任何参考游戏/美术
- 要求："对于此列表中的每个资产，产出：(1) 一段 2–3 句的视觉描述，锚定于美术圣经的形状语言和色彩系统——具体到两位不同的美术师能产出一致的结果；(2) 可直接用于 AI 图像工具的生成提示词（Midjourney/Stable Diffusion 风格——包含风格关键词、构图、调色板锚点、负面提示词）；(3) 哪些美术圣经规则直接约束此资产（按章节引用）。对于音频资产，描述其声音特征而非生成提示词。"

**`technical-artist`** 通过 `Agent`：
- 提供：完整资产列表、美术圣经资产标准（第 8 节）、性能预算（`project.yaml` 中的 `performance.*`，否则 `technical-preferences.md`）、引擎名称和版本
- 要求："对于此列表中的每个资产，指定：(1) 精确尺寸或多边形数量（匹配美术圣经资产标准层级——不要发明新尺寸）；(2) 文件格式和导出设置；(3) 命名约定（`project.yaml` 中的 `naming.*`，否则 `technical-preferences.md`）；(4) 此资产类型必须遵守的任何引擎特定约束；(5) LOD 要求（如适用）。标记任何美术圣经首选标准与引擎约束冲突的资产类型。"

### Lean 模式 — 仅启动 art-director（跳过 technical-artist）。

### Solo 模式 — 两者都跳过。仅依据美术圣经规则推导规格，并注明技术约束未经校验。

**在规格之前，在输出中按名称宣布每个被跳过的 agent**：
"technical-artist 已跳过 — Lean 模式：技术约束未经校验。" /
"art-director 和 technical-artist 已跳过 — Solo 模式：规格在本会话中推导；
技术约束未经校验。" 未经 agent 起草的规格不得读起来像经过 agent 审阅的规格。

**在 Phase 4 之前收集两个响应。** 如果 art-director 和 technical-artist 之间存在任何冲突（例如，art-director 指定 4K 纹理，但 technical-artist 指出引擎预算要求 512px），明确呈现——不要静默解决。

---

## Phase 4：汇编与审阅

将 agent 输出合并为每个资产的规格草稿。使用以下格式在对话文本中呈现所有规格：

```
## ASSET-[NNN] — [Asset Name]

| Field | Value |
|-------|-------|
| Category | [Sprite / VFX / Environment / UI / Audio / 3D] |
| Dimensions | [e.g. 256×256px, 4-frame sprite sheet] |
| Format | [PNG / SVG / WAV / etc.] |
| Naming | [e.g. vfx_frost_hit_01.png] |
| Polycount | [if 3D — e.g. <800 tris] |
| Texture Res | [e.g. 512px — matches Art Bible §8 Tier 2] |

**Visual Description:**
[2–3 sentences. Specific enough for two artists to produce consistent results.]

**Art Bible Anchors:**
- §3 Shape Language: [relevant rule applied]
- §4 Color System: [color role — e.g. "uses Threat Blue per semantic color rules"]

**Generation Prompt:**
[Ready-to-use prompt. Include: style keywords, composition notes, color palette anchors, lighting direction, negative prompts.]

**Status:** Needed
```

呈现所有规格后，使用 `AskUserQuestion`：
- 提示："**[target]** 的资产规格——[N] 个资产。审阅完成了吗？"
- 选项：`[A] 全部批准 — 写入文件` / `[B] 修订某个特定资产` / `[C] 以不同方向重新生成`

如果选择 [B]：询问哪个资产以及要更改什么。就地修订并重新呈现。对于小的文本修订不要重新启动 agent——仅当视觉方向本身需要改变时才重新启动。

如果选择 [C]：询问要更改什么方向。用更新后的简报重新启动相关 agent。

---

## Phase 5：写入规格文件

批准后，询问："我可以将规格写入 `design/assets/specs/[target-name]-assets.md` 吗？"

**如果该文件已存在**（对同一目标的重新运行），就地更新它——绝不要整体覆盖。保留其现有的 `ASSET-NNN` 块和
ID，仅应用用户批准的更改，并用下一个项目范围的 ID 追加新资产。展示更改内容，然后询问"我可以更新
`design/assets/specs/[target-name]-assets.md` 吗？"而不是"我可以写入吗"。

使用以下内容写入文件：

```markdown
# Asset Specs — [Target Type]: [Target Name]

> **Source**: [path to source GDD/level/character doc]
> **Art Bible**: design/art/art-bible.md
> **Generated**: [date]
> **Status**: [N] assets specced / [N] approved / [N] in production / [N] done

[all asset specs in ASSET-NNN format]
```

然后更新 `design/assets/asset-manifest.md`。如果它不存在，则创建它：

```markdown
# Asset Manifest

> Last updated: [date]

## Progress Summary

| Total | Needed | In Progress | Done | Approved |
|-------|--------|-------------|------|----------|
| [N] | [N] | [N] | [N] | [N] |

## Assets by Context

### [Target Type]: [Target Name]
| Asset ID | Name | Category | Status | Spec File |
|----------|------|----------|--------|-----------|
| ASSET-001 | [name] | [category] | Needed | design/assets/specs/[target]-assets.md |
```

如果清单已存在，追加新的上下文块——对同一目标的重新运行时，将新行添加到其现有块中，而不是追加第二个块——并更新 Progress Summary 计数。

询问："我可以更新 `design/assets/asset-manifest.md` 吗？"

---

## Phase 6：收尾

使用 `AskUserQuestion`：
- 提示："**[target]** 的资产规格已完成。接下来做什么？"
- 选项：
  - `[A] 为另一个系统编写规格 — /asset-spec system:[next-system]`
  - `[B] 为关卡编写规格 — /asset-spec level:[level-name]`
  - `[C] 为角色编写规格 — /asset-spec character:[character-name]`
  - `[D] 运行 /asset-audit — 对照规格校验已交付资产`
  - `[E] 到此为止`

---

## 资产 ID 分配

资产 ID 在整个项目中按顺序分配——而非按上下文。在分配 ID 之前读取清单以找到当前最大编号：

```
Grep pattern="ASSET-" path="design/assets/asset-manifest.md"
```

新资产从 `ASSET-[highest + 1]` 开始。这确保 ID 在整个项目中稳定且唯一。

如果尚无清单，则从 `ASSET-001` 开始。

---

## 共享资产协议

在为资产编写规格之前，检查其他上下文的规格中是否已存在等效资产：

- 通用 UI 元素（血条、分数显示）通常跨系统共享
- 通用环境道具可能出现在多个关卡中
- 角色 VFX（命中火花、死亡效果）可能复用基础规格并带有颜色变体

如果找到匹配：引用现有的 ASSET-ID 而不是创建重复项。在清单的 referenced-by 列中注明共享用法。

> "ASSET-012（Generic Hit Spark）已为 Combat 系统编写规格。复用于 Tower Defense——将 tower-defense 添加到 referenced-by。"

---

## 错误恢复协议

如果任何启动的 agent 返回 BLOCKED 或无法完成：

1. 立即呈现："[AgentName]：BLOCKED — [原因]"
2. 在 `lean` 模式下或 `technical-artist` 阻塞时：仅使用 art-director 的输出继续——注明技术约束未经校验
3. 在 `solo` 模式下或 `art-director` 阻塞时：依据美术圣经规则推导描述——标记为"未咨询美术总监——生产前请对照美术圣经校验"
4. 始终产出部分规格——绝不要因为一个 agent 阻塞而丢弃工作

---

## 协作协议

**适用于 `collaborative` 模式（默认）。** 对于 `guided` 和
`autonomous` 模式，参见 `.claude/docs/automation-modes.md`——以下规则
描述的是协作模式的要求，而非通用行为。

每个阶段都遵循：**识别 → 确认 → 生成 → 审阅 → 批准 → 写入**

- 未经用户确认资产列表，绝不为资产编写规格
- 始终将规格锚定于美术圣经——与美术圣经矛盾的规格是错误的
- 呈现所有 agent 分歧——不要静默选择其一
- 仅在明确批准后才写入规格文件
- 写入规格后立即更新清单

---

## 推荐的后续步骤

- 运行 `/asset-spec [next-context]` 继续为其余系统、关卡或角色编写规格
- 运行 `/asset-audit` 对照已编写的规格校验已交付资产，并识别缺口或不匹配
