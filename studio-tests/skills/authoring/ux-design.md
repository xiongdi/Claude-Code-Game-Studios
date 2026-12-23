# 技能测试规范：/ux-design

## 技能摘要

`/ux-design` 逐节编写 UX 文档。参数决定模式和输出文件：`hud` → `design/ux/hud.md`；`patterns` → `design/ux/interaction-patterns.md`；`accessibility` → `design/accessibility-requirements.md`（唯一写入 `design/ux/` 之外的模式）；任何其他值 → 位于 `design/ux/[kebab-name].md` 的屏幕/流程规范。无参数时，它会询问“我们今天要设计什么？”而不是失败。

阶段 2 在询问任何问题之前先读取上下文：游戏概念（或游戏简报）、玩家旅程、GDD UI Requirements、现有 UX 规范、模式库目录、美术圣经、无障碍需求，以及来自 `project.yaml` `platform` 块的输入方式。如果输出文件已存在，技能进入改造模式，只填充 Empty 或 Placeholder 章节。否则它会询问“我可以创建位于 [path] 的骨架文件吗？”并写入该模式的骨架。

随后每个章节依次执行 上下文 → 问题 → 选项 → 决策 → 草稿 → 批准 → 写入：“这是否正确捕捉了 [section name]？”，然后“我可以将 [section name] 章节写入 `[filepath]` 吗？”，然后用 Edit 替换占位符。在各模式的指导文件中，只加载当前模式的指导文件，模板指南则一次读取一个章节。经过交叉引用检查后，交接说明指出该规范必须通过 `/ux-review`，并以结论 `COMPLETE` 结束。没有总监关卡。

---

## 静态断言（结构性）

由 `/skill-test spec` 对照 SKILL.md 检查——无需夹具。

- [ ] 具有必需的 frontmatter 字段：`name`、`description`、`argument-hint`、`user-invocable`、`allowed-tools`
- [ ] 具有 ≥2 个阶段标题
- [ ] 包含结论关键词：`COMPLETE`
- [ ] 每个章节都包含“May I write”措辞，骨架则包含“May I create”
- [ ] 具有下一步交接（`/ux-review` 用于验证完成的规范）
- [ ] 记录了四种模式及其输出路径，包括 `accessibility` 的 `design/accessibility-requirements.md`

---

## 总监关卡检查

无。`/ux-design` 只解析 `automation`、`workflow` 和 `docs.density`（不解析 `review_mode`），且不生成任何总监关卡。`/ux-review` 是单独的验证步骤。专家（`art-director`、`ui-programmer`、`game-designer`、`narrative-director`）可针对子主题被咨询；其输出会呈现给用户，且本次会话负责所有文件写入。

---

## 夹具默认值

除非其自身夹具另有说明，每个用例的 `project.yaml` 都设置 `modes.rigor: minimal` 和 `modes.automation: collaborative`，且没有 `project.local.yaml`。规则：`studio-tests/CLAUDE.md` § 夹具默认值。

---

## 测试用例

### 用例 1：正常路径——新建 HUD 设计

**夹具：**
- 没有 `design/ux/hud.md`
- `design/gdd/combat.md` 和 `design/gdd/stamina.md` 有 `## UI Requirements` 章节；`design/gdd/save-system.md` 没有
- `project.yaml` 有一个 `platform` 块（`targets: [PC]`、`gamepad_support: Full`）
- `design/gdd/game-concept.md` 和 `design/player-journey.md` 存在

**输入：** `/ux-design hud`

**预期行为：**
1. 模式为 HUD 设计；输出文件为 `design/ux/hud.md`
2. 通过一次对 `design/gdd/*.md` 的 Grep 收集 UI Requirements；技能统计三个系统 GDD——`game-concept.md` 位于 `design/gdd/` 但不是系统 GDD——将 `save-system.md` 列为未匹配，并与用户确认它是无头系统后再排除
3. 输入方式从 `platform` 块推导（键盘/鼠标和手柄）——不会询问用户
4. 显示上下文摘要，然后询问“开始之前还有什么需要我阅读的，还是我们可以继续？”
5. 没有现有文件，因此询问：“我可以创建位于 `design/ux/hud.md` 的骨架文件吗？”——同意后，写入 HUD 骨架并更新 `production/session-state/active.md`。骨架包含 `/ux-review` 的 HUD 检查清单所要求的每个章节，因此完成的规范可以通过该审查
6. 阶段 4 读取 `.claude/skills/ux-design/references/sections-hud.md`，绝不读取另外两个按模式划分的文件（`sections-ux-spec.md`、`sections-patterns.md`）；如果某个章节需要深入，HUD 设计指南一次只读取一个章节，绝不整篇读取
7. 每个章节：草稿 → “这是否正确捕捉了 [section name]？” → “我可以将 [section name] 章节写入 `design/ux/hud.md` 吗？” → 用 Edit 替换该章节的占位符
8. 阶段 5 呈现交叉引用检查结果
9. 阶段 6 说明该规范应在实现前用 `/ux-review` 验证，然后提供四个选项（立即运行 `/ux-review` / 设计另一个屏幕 / 更新模式库 / 停止）；结论 `COMPLETE`

**断言：**
- [ ] 没有 UI Requirements 章节的 GDD 会被列出并与用户确认，而不是被静默排除
- [ ] `game-concept.md` 不被计为系统 GDD，因此不会被列为未匹配
- [ ] 输入方式来自 `project.yaml` 的 `platform` 块，无需询问用户
- [ ] 只有在“我可以创建位于 `design/ux/hud.md` 的骨架文件吗？”获得批准后才写入骨架
- [ ] HUD 骨架包含 `/ux-review` 阶段 3B 检查的章节：HUD Philosophy、Information Architecture、Layout Zones、HUD element specifications、HUD States by Gameplay Context、Information Hierarchy、Visual Budget、Feedback & Notification Systems、Platform Adaptation、Tuning Knobs、Acceptance Criteria
- [ ] 三个按模式划分的指导文件中只加载 `sections-hud.md`，且任何指南都不整篇读取
- [ ] 每个章节先获得批准，然后在写入前单独询问“我可以将 [section name] 章节……？”
- [ ] 交接说明指出实现前必须运行 `/ux-review`，且结论为 `COMPLETE`

---

### 用例 2：现有文档——仅改造不完整章节

**夹具：**
- 场景 (a)：`design/ux/main-menu.md` 存在，基于 UX 规范骨架构建；Purpose & Player Need、Player Context on Arrival、Navigation Position and Entry & Exit Points 有真实内容；其他所有章节都是 `[To be designed]`
- 场景 (b)：`design/accessibility-requirements.md` 存在，基于无障碍骨架构建；Accessibility Tier Definition 承诺 Standard 层级；其他所有章节都是 `[To be designed]`

**输入：** (a) `/ux-design main-menu` (b) `/ux-design accessibility`

**预期行为：**
1. 在任何骨架步骤之前，技能对输出路径执行 Glob——在 (b) 中是 `design/accessibility-requirements.md`，而不是 `design/ux/` 下的路径——并找到该文件
2. 它读取文件，将每个章节分类为 Complete / Empty / Placeholder，并显示状态表，最后说“我将只处理 [N] 个不完整章节——现有内容不会被覆盖。”
3. 跳过骨架创建
4. 阶段 4 只编写 Empty/Placeholder 章节，在每个章节的“May I write”批准后用 Edit 就地填充占位符
5. (a) 四个完整章节不被更改；(b) 已承诺的层级不被更改

**断言：**
- [ ] 检测到现有文件，且不写入骨架
- [ ] 在编写之前显示状态表和“仅处理不完整章节”的消息
- [ ] 只编写 Empty 或 Placeholder 章节；完整章节不被覆盖
- [ ] 每个填充的章节在其自身的“May I write”批准后用 Edit 写入
- [ ] (a) 状态表行使用 UX 规范骨架的章节名称（例如 `Purpose & Player Need`、`Layout Specification`、`States & Variants`、`Input Method Completeness Checklist`）
- [ ] (b) 状态表行使用无障碍骨架的章节名称（例如 `Accessibility Tier Definition`、`Visual Accessibility`、`Motor Accessibility`），且文件保持在 `design/accessibility-requirements.md`

---

### 用例 3：缺少上下文——没有游戏概念也没有玩家旅程

**夹具：**
- 没有 `design/gdd/game-concept.md`，也没有 `design/game-brief.md`
- 没有 `design/player-journey.md`
- 没有 `design/ux/inventory.md`

**输入：** `/ux-design inventory`

**预期行为：**
1. 技能警告：“未找到游戏概念。请先运行 `/brainstorm` 建立游戏基础，然后再设计 UX。”并且仅在用户要求时继续
2. 它指出缺少旅程：“未在 `design/player-journey.md` 找到玩家旅程图。在没有它的情况下设计意味着我们将对玩家上下文做出假设……”
3. 上下文摘要显示“旅程阶段：未知——没有旅程图”
4. 规范的 Open Questions 章节记录：“玩家旅程图尚未创建。请从 `.claude/docs/templates/player-journey.md` 的模板编写它……”
5. 技能绝不告诉用户运行 `/ux-design` 阶段 2b 来创建旅程图

**断言：**
- [ ] 缺少概念会产生 `/brainstorm` 警告，且技能仅在用户同意后继续
- [ ] 缺少玩家旅程会在对话中指出，并在 Open Questions 中记录模板路径
- [ ] 补救措施指向模板，绝不指回 `/ux-design`
- [ ] 上下文摘要将旅程阶段标记为未知

---

### 用例 4：未提供参数——询问而不是失败

**夹具：**
- 无参数
- `design/ux/main-menu.md` 和 `design/accessibility-requirements.md` 都不存在，因此两个场景都编写新文件
- 场景 (a)：用户输入“Main Menu”
- 场景 (b)：用户选择“项目范围的无障碍需求”

**输入：** `/ux-design`

**预期行为：**
1. 技能不会失败；它询问“我们今天要设计什么？”并提供：“一个具体的屏幕或流程（我来命名）”、“游戏 HUD”、“交互模式库”、“项目范围的无障碍需求”、“我不确定——帮我弄清楚”
2. (a) 名称被规范化为 kebab-case；输出文件为 `design/ux/main-menu.md`
3. (b) 输出文件为 `design/accessibility-requirements.md`，且骨架询问指明该路径，而不是 `design/ux/` 下的路径
4. (b) 首先编写 Accessibility Tier Definition 章节
5. 在骨架批准之前不创建任何文件

**断言：**
- [ ] 没有用法错误；询问“我们今天要设计什么？”并提供五个选项
- [ ] (a) 输入的屏幕名称变为 `design/ux/` 下的 kebab-case 文件名
- [ ] (b) 无障碍模式写入 `design/accessibility-requirements.md`
- [ ] (b) 层级定义先于其他无障碍章节编写
- [ ] 在骨架批准之前不写入任何文件

---

### 用例 5：无总监关卡——`/ux-review` 是单独的审查

**夹具：**
- `project.yaml` 有 `modes.review_mode: full` 和一个 `platform` 块（`targets: [PC, Console]`、`gamepad_support: Full`）
- 没有 `design/ux/settings-menu.md`

**输入：** `/ux-design settings-menu`

**预期行为：**
1. 技能照常编写屏幕规范；不解析审查模式，也不基于它分支
2. UX 规范骨架的头部带有 `> **Platform Target**:`，由阶段 2h 填充——PC 和 Console、键盘/鼠标和手柄——这是 `/ux-review` 检查的行
3. 不生成任何总监关卡代理，也不出现关卡 ID 或跳过说明
4. 如果咨询了专家（例如 `ui-programmer` 关于可行性），其输出会展示给用户，且由本次会话——而非代理——写入文件
5. 运行以 `/ux-review` 声明和结论 `COMPLETE` 结束

**断言：**
- [ ] 骨架头部的 Platform Target 行指明来自 `platform` 块的目标和输入方式
- [ ] 不调用任何总监关卡，也不出现关卡跳过消息
- [ ] `modes.review_mode: full` 不改变技能行为
- [ ] 专家输出呈现给用户；代理绝不写入文件
- [ ] 结论为 `COMPLETE`，并指明 `/ux-review` 为验证步骤

---

### 用例 6：交接——指明 Production 关卡以及审查要求所依赖的内容

**夹具：**
- `modes.rigor: standard`（固定：交接说明按工作流层级说明 Production 关卡如何对待 `/ux-review`，而 `standard` 是推荐该审查的层级）
- 一个屏幕规范 `design/ux/settings-menu.md`，其所有章节均已批准并写入；交叉引用检查已运行
- 变体：用户选择“先设计另一个屏幕，然后一起审查所有规范”

**输入：** `/ux-design settings-menu`（继续到交接）

**预期行为：**
1. 阶段 6 更新 `production/session-state/active.md`
2. 在提供选项之前，它说明：“此规范应在进入实现流水线之前用 `/ux-review` 验证。Production 关卡（`/gate-check production`）要求所有关键屏幕规范在 `workflow: full` 时已通过 `/ux-review`（在 `standard` 时推荐）。”
3. 然后它询问“现在运行 `/ux-review [filename]`，还是先做其他事情？”并提供四个选项（立即运行 / 设计另一个屏幕 / 更新模式库 / 停止）
4. 变体：它补充“提醒：在运行 `/gate-check production` 之前，对所有已完成的规范运行 `/ux-review`。”
5. 结尾的下一步包括在所有关键屏幕都有已批准的 UX 规范后运行 `/gate-check production`
6. 结论：`COMPLETE`

**断言：**
- [ ] 交接指明 `/gate-check production` 是依赖 `/ux-review` 的关卡，而不仅仅是 `/ux-review` 本身
- [ ] 它说明该要求在 `workflow: full` 时适用，在 `standard` 时仅为推荐，因此不会告诉 `standard` 项目该审查是强制性的
- [ ] 该声明出现在选项问题之前
- [ ] 变体——选择“先设计另一个屏幕”会添加指明 `/gate-check production` 的提醒
- [ ] 下一步在屏幕规范获批后列出 `/gate-check production`
- [ ] 结论为 `COMPLETE`

---

## 协议合规性

- [ ] 一旦模式已知——无参数时，模式问题最先出现（用例 4）——在询问用户任何其他问题之前先读取上下文
- [ ] 在创建骨架之前检查是否存在输出文件；改造只填充 Empty 或 Placeholder 章节
- [ ] 只有在“我可以创建位于 [path] 的骨架文件吗？”之后才创建骨架
- [ ] 章节一次起草一个；每个章节先获得批准，然后在写入前询问“我可以将 [section name] 章节写入 `[filepath]` 吗？”
- [ ] 加载当前模式的按模式指导文件，绝不加载另外两个；模板指南一次读取一个章节，绝不整篇读取
- [ ] 以 `/ux-review` 交接和结论 `COMPLETE` 结束

---

## 覆盖说明

- 模式库模式（`patterns`）未进行夹具测试。
- 当 `project.yaml` 和 `technical-preferences.md` 都未配置平台时的输入方式问题未测试。
- 阶段 5 针对模式库中尚不存在的模式的提示未单独测试。
- `guided` 和 `autonomous` 自动化模式、`docs.density` 深度，以及会话中断后的恢复未测试。
