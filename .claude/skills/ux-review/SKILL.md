---
name: ux-review
description: "Validate a UX spec, HUD design or pattern library — accessibility, GDD alignment, readiness. APPROVED / NOT ASSESSED / NEEDS REVISION / MAJOR REVISION NEEDED."
argument-hint: "[file-path or 'all' or 'hud' or 'patterns']"
user-invocable: true
allowed-tools: Read, Glob, Grep, Bash(bash "*/.claude/skills/ux-review/../../hooks/yaml-helper.sh" resolve_config *)
model: sonnet
---

!`bash "${CLAUDE_SKILL_DIR}/../../hooks/yaml-helper.sh" resolve_config --keys workflow`

以上为解析结果——按原样使用。若无配置块 → 使用
`.claude/docs/config-resolution.md` 中的默认值。

# UX 审查

## 概述

在 UX 设计文档进入实现流水线之前对其进行验证。
在 `/team-ui` 流水线中充当 UX 设计与视觉设计/实现之间的质量关卡。

**运行此技能的时机：**
- 使用 `/ux-design` 完成 UX 规格说明之后
- 移交给 `ui-programmer` 或 `art-director` 之前
- 预制作到制作关卡检查之前（该检查要求关键界面拥有已审查的 UX 规格说明）
- 对 UX 规格说明进行重大修订之后

**判定级别：**
- **APPROVED** — 规格说明完整、一致且已具备实现条件
- **NOT ASSESSED** — 一个或多个审查维度没有可对照检查的标准，或规格说明无法读取；需指明是哪些
- **NEEDS REVISION** — 发现具体缺口；移交前需修复，但不需要全面重新设计
- **MAJOR REVISION NEEDED** — 在范围、玩家需求或完整性方面存在根本性问题；需要大量返工

**`NOT ASSESSED` 的排序高于 APPROVED，低于两个修订判定。** 无法评估某个维度的审查
并未证明该规格说明已具备实现条件；但有人发现的缺口比无人能查找的缺口更具可操作性，
因此它不能取代后者。当规格说明文件无法读取、某个检查清单维度没有可对照的事实来源，
或无障碍等级尚未确定（见下文）时，应输出此判定。

---

## 阶段 1：解析参数

- **具体文件路径**（例如 `/ux-review design/ux/inventory.md`）：验证该单个文档
- **`all`**：查找 `design/ux/` 中的所有文件并逐一验证
- **`hud`**：专门验证 `design/ux/hud.md`
- **`patterns`**：专门验证 `design/ux/interaction-patterns.md`
- **无参数**：询问用户要验证哪份规格说明

对于 `all`，先输出汇总表（文件 | 判定 | 主要问题），然后输出每个文件的完整详情。

**文件使用哪份检查清单**（单个文件路径，或 `all` 下的每个文件）：依据其
`> **Template**:` 标题行（由 `/ux-design` 写入）——`UX Spec` → 阶段 3A，
`HUD Design` → 3B，`Interaction Pattern Library` → 3C。没有该行的文件按文件名分类——
`hud.md` → 3B，`interaction-patterns.md` → 3C，其他 → 3A——报告中需说明假定了哪份
检查清单以及原因。

---

## 阶段 2：加载交叉引用上下文

在验证任何规格说明之前，加载：

1. **输入与平台配置**：从 `project.yaml` 读取 `platform` 块
   （`platform.targets`、`platform.primary_input`、`platform.gamepad_support`、
   `platform.touch_support`）；如果 `project.yaml` 没有 `platform` 块，则回退到
   `.claude/docs/technical-preferences.md` 的 `## Input & Platform` 部分。对于受支持的
   输入方式集合：从 `project.yaml` 读取时，按如下推导——若 `targets` 中包含 `PC` 或
   `Web`，则为键盘/鼠标；若 `gamepad_support` 为 Full 或 Partial，则为手柄；若
   `touch_support` 为 Full 或 Partial，则为触摸；再加上 `primary_input`。
   回退到 `technical-preferences.md` 时，改用其显式的 Input Methods 字段。这是阶段 3A
   中输入方式覆盖检查的权威来源——而非规格说明自身的头部。如果两个来源都未配置，
   则回退到规格说明头部。
2. `design/accessibility-requirements.md` 中已确定的无障碍等级（如果存在）
3. `design/ux/interaction-patterns.md` 中的交互模式库（如果存在）
4. 规格说明头部引用的 GDD（读取其 UI Requirements 部分：使用 Grep 工具查找标题
   （模式 `^#`，内容模式），然后用 offset 和 limit 读取这些范围）
5. `design/player-journey.md` 中的玩家旅程图（如果存在），用于上下文到达验证

---

## 阶段 3A：UX 规格说明验证检查清单

对基于 `ux-spec.md` 的文档运行所有检查。

### 完整性（必需章节）

- [ ] 文档头部存在，包含 Status、Author、Platform Target
- [ ] 目的与玩家需求——具有玩家视角的需求陈述（而非开发者视角）
- [ ] 到达时的玩家上下文——描述玩家的状态和先前活动
- [ ] 导航位置——显示界面在层级结构中的位置
- [ ] 进入与退出点——记录所有进入来源和退出目的地
- [ ] 布局规格——定义区域，存在组件清单表
- [ ] 状态与变体——至少记录：加载、空/有数据、错误状态
- [ ] 交互映射——覆盖所有目标输入方式（检查头部中的平台目标）
- [ ] 数据需求——每个显示的数据元素都有来源系统和负责人
- [ ] 触发的事件——每个玩家操作都有对应事件或空值说明
- [ ] 过渡与动画——至少指定进入/退出过渡
- [ ] 输入方式完整性检查清单——Platform Target 行中每种输入方式都有一个块；
  任何未勾选项都列在 Open Questions 下
- [ ] 无障碍需求——存在界面级需求
- [ ] 本地化考量——文本元素的最大字符数
- [ ] 验收标准——至少 5 条具体可测试的标准

### 质量检查

**玩家需求清晰度**
- [ ] 目的从玩家视角撰写，而非系统/开发者视角
- [ ] 到达时的玩家目标明确无歧义（"玩家到达时想要 ___"）
- [ ] 到达时的玩家上下文具体（不只是"他们打开了物品栏"）

**状态完整性**
- [ ] 记录了错误状态（不只是正常路径）
- [ ] 记录了空状态（无数据场景）
- [ ] 如果界面异步获取数据，则记录了加载状态
- [ ] 任何带计时器或自动关闭的状态都记录了持续时间

**输入方式覆盖**
- [ ] 如果平台包含 PC：完整指定了仅键盘导航
- [ ] 如果平台包含主机/手柄：记录了方向键导航和面键映射
- [ ] 没有任何交互需要手柄上的鼠标式精度
- [ ] 定义了焦点顺序（键盘的 Tab 顺序，手柄的方向键顺序）

**数据架构**
- [ ] 没有任何数据元素将 "UI" 列为负责人（UI 不得拥有游戏状态）
- [ ] 所有实时数据都指定了更新频率（不只是"实时"——什么触发更新？）
- [ ] 所有数据元素都指定了空值处理（数据不可用时显示什么？）

**无障碍**
- [ ] 达到或超过 `accessibility-requirements.md` 中的无障碍等级
- [ ] 如果为 Basic 等级：没有仅靠颜色区分的信息指示器
- [ ] 如果为 Standard 等级及以上：记录了焦点顺序，指定了文本对比度
- [ ] 如果为 Comprehensive 等级及以上：关键状态变化有屏幕阅读器播报
- [ ] 色盲检查：任何颜色编码元素都有非颜色替代方案

**GDD 对齐**
- [ ] 头部引用的每个 GDD UI Requirement 都在本规格说明中得到处理
- [ ] 没有任何 UI 元素在没有对应 GDD 需求的情况下显示或修改游戏状态
- [ ] 本规格说明没有遗漏任何 GDD UI Requirement（交叉核对引用的 GDD 章节）

**模式库一致性**
- [ ] 所有交互组件都引用了模式库（或注明它们是新模式）
- [ ] 如果模式库中已存在某模式行为，则不再从头重新指定
- [ ] 本规格说明中发明的任何新模式都被标记为需添加到模式库

**本地化**
- [ ] 所有文本密集元素都有字符限制警告
- [ ] 任何对布局关键的文本都被标记为需容纳 40% 的扩展

**验收标准质量**
- [ ] 标准足够具体，未看过设计文档的 QA 测试员也能理解
- [ ] 存在性能标准（界面在 Xms 内打开）
- [ ] 存在分辨率标准
- [ ] 没有标准需要阅读另一份文档才能评估

---

## 阶段 3B：HUD 验证检查清单

对基于 `hud-design.md` 的文档运行所有检查。

### 完整性

- [ ] 定义了 HUD 理念
- [ ] 信息架构表覆盖 GDD 中所有带 UI Requirements 的系统
- [ ] 定义了布局区域，并给出所有目标平台的安全区边距
- [ ] 每个 HUD 元素都有完整规格（区域、可见性触发条件、数据来源、优先级）
- [ ] 按游戏情境划分的 HUD 状态至少覆盖：探索、战斗、对话/过场、暂停
- [ ] 信息层级为每个 HUD 元素给出优先级层级（MUST KEEP / SHOULD KEEP / CAN HIDE /
  ALWAYS HIDE）
- [ ] 定义了视觉预算（最大同时元素数、最大屏幕占比 %）
- [ ] 平台适配覆盖所有目标平台
- [ ] 为玩家可调元素提供了调优旋钮
- [ ] 验收标准——至少 5 条具体可测试的标准

### 质量检查

- [ ] 没有任何 HUD 元素在没有隐藏可见性规则的情况下覆盖中央游玩区域
- [ ] 任何 GDD 中存在的信息项要么在 HUD 中，要么明确归类为"隐藏/按需"
- [ ] 所有颜色编码的 HUD 元素都有色盲变体
- [ ] 反馈与通知部分中的 HUD 元素定义了队列/优先级行为
- [ ] 视觉预算合规：同时元素总数在预算之内

### GDD 对齐

- [ ] `design/gdd/systems-index.md` 中所有 UI 类别的系统都在 HUD 中有体现（或有合理
  的缺席理由）

---

## 阶段 3C：模式库验证检查清单

- [ ] 模式目录索引是最新的（与文档中的实际模式一致）
- [ ] 所有标准控件模式都已指定：按钮变体、开关、滑块、下拉菜单、列表、网格、模态框、
  对话框、轻提示、工具提示、进度条、输入框、标签栏、滚动
- [ ] 当前 UX 规格说明所需的所有游戏专属模式都已存在
- [ ] 每个模式都有：何时使用、何时不使用、完整状态规格、无障碍规格、实现说明
- [ ] 存在动画标准表
- [ ] 存在声音标准表
- [ ] 模式之间没有冲突行为（例如，"返回"行为在所有导航模式中保持一致）

---

## 阶段 4：输出判定

```markdown
## UX Review: [Document Name]
**Date**: [date]
**Reviewer**: ux-review skill
**Document**: [file path]
**Checklist**: [3A / 3B / 3C — from its Template line, or assumed from the file name]
**Platform Target**: [from header]
**Accessibility Tier**: [from header or accessibility-requirements.md]

### Completeness: [X/Y sections present]
- [x] Purpose & Player Need
- [ ] States & Variants — MISSING: error state not documented

### Quality Issues: [N found]
1. **[Issue title]** [BLOCKING / ADVISORY]
   - What's wrong: [specific description]
   - Where: [section name]
   - Fix: [specific action to take]

### GDD Alignment: [ALIGNED / GAPS FOUND]
- GDD [name] UI Requirements — [X/Y requirements covered]
- Missing: [list any uncovered GDD requirements]

### Accessibility: [COMPLIANT / GAPS / NON-COMPLIANT / NOT ASSESSED]
- Target tier: [tier]
- [list specific accessibility findings]

> **If `design/accessibility-requirements.md` is absent there is no committed
> tier, so this dimension has no criterion.** Report
> `Accessibility: NOT ASSESSED — no committed tier (design/accessibility-requirements.md absent)`
> and do NOT report it as COMPLIANT — a gate compared against an absent standard
> passes the way an assertion that can never fail passes. The same rule lives in
> `/team-ui` Phase 4 and is mirrored here so the two cannot drift. If the spec's own
> header states a tier, carry it forward as an **assumption** and say plainly that
> it was assumed rather than committed. Recommend `/ux-design accessibility` to
> establish the tier.

### Pattern Library: [CONSISTENT / INCONSISTENCIES FOUND / N/A]
- [findings]

> **For a HUD design there is no Pattern Library checklist to run it against (Phase 3B has none), so Pattern Library is N/A, excluded from the dimension count.**
> Report `Pattern Library: N/A — no pattern library checklist for this document
> type`.
>
> For a UX spec, this dimension does have a checklist — it is checked against
> `design/ux/interaction-patterns.md`. If that file is absent: N/A only where
> the workflow tier does not require the library (`minimal`) — report
> `Pattern Library: N/A — interaction pattern library not required at this
> tier`. At any tier that requires or recommends it (`standard`, `full`), report
> `Pattern Library: NOT ASSESSED — design/ux/interaction-patterns.md not found`
> instead: the library is missing, not out of scope, and NOT ASSESSED counts it
> against the verdict as the unresolved item it is.

### Verdict: APPROVED / NOT ASSESSED / NEEDS REVISION / MAJOR REVISION NEEDED
**Blocking issues**: [N] — must be resolved before implementation
**Advisory issues**: [N] — recommended but not blocking
**Dimensions not assessed**: [N] — [name each, and what would make it checkable]

[For APPROVED]: This spec is ready for handoff to `/team-ui` Phase 2
(Visual Design).

[For NOT ASSESSED]: [N] of the four review dimensions could not be evaluated:
[name them]. The spec may well be sound — this review cannot say either way for
those dimensions. [For each: the one input that would make it checkable.]
Handoff to `/team-ui` is not recommended on this result.

[For NEEDS REVISION]: Address the [N] blocking issues above, then re-run
`/ux-review`.

[For MAJOR REVISION NEEDED]: The spec has fundamental gaps in [areas].
Recommend returning to `/ux-design` to rework [sections].
```

---

## 阶段 5：协作协议

此技能为只读——它从不编辑或写入文件。它只报告发现的问题。

交付判定后：
- 对于 **APPROVED**：建议运行 `/team-ui` 开始实现协调
- 对于 **NOT ASSESSED**：指明每个维度缺失的输入，并主动提出帮助产出它
  （未确定的等级用 `/ux-design accessibility`，缺失的 UI 需求用 GDD 路径）。
  不要针对相同的缺失输入重新运行审查并报告不同的判定——只有新的输入才能改变此判定
- 对于 **NEEDS REVISION**：主动提出帮助修复具体缺口（"需要我帮你起草缺失的错误状态吗？"）
  ——但不要自动修复；等待用户指示
- 对于 **MAJOR REVISION NEEDED**：建议返回 `/ux-design` 并给出需要返工的具体章节

绝不要阻止用户继续推进——判定仅供参考。记录风险、呈现发现，让用户决定是否
尽管有顾虑仍继续推进。选择在 NEEDS REVISION 规格说明上继续推进的用户需承担
已记录的风险。
