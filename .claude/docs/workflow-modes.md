# 工作流模式 — 共享技能模式

本文档定义了 `modes.workflow` 和 `workflow_overrides` —— 即在代码可以开始之前，**必须**有多少设计文档 —— 适用于所有编写、审查、把关或依据项目产物进行规划的技能。各技能引用本文档，而不是将层级表内联嵌入。

**配套规范**：`.claude/docs/effects-map.md` 中的 `modes.workflow` 和 `workflow_overrides` 章节是行为的权威来源。本文档是实现模式。

> **不要在技能运行期间读取 `effects-map.md`。** 它的体积是 CLAUDE.md 每次会话加载的全部内容之和的许多倍 —— 而且它是用于*编写和修改规范*的参考，不是运行时输入。
> **本文档对于解析层级并应用它是自足的**：解析链、三个层级、必需章节以及覆盖规则都在这里。如果你确实遇到了本文档未涵盖的情况，只读取 `effects-map.md` 中与所涉旋钮相关的那一节 —— 绝不要读取整个文件。

**相关共享文档**：`.claude/docs/automation-modes.md`（技能如何提示）、`.claude/docs/director-gates.md`（生成哪些审查者）。`workflow` 与两者正交 —— 它控制*必须存在哪些产物*，而不是*技能如何提示*或*由谁审查*。

---

## 如何使用本文档

编写、审查或把关设计产物的技能会在启动时解析生效的工作流层级，然后应用该层级对应的必需章节 / 必需产物集合。

**解析（按技能）：**

```
Resolve the workflow tier (store the result; see scope note below):
1. If the resolution is for a named system AND
   `workflow_overrides.system_overrides.<system>` is set → use that tier
2. Else read `modes.workflow` from `project.yaml` → use that value
3. Else → use the tier implied by `modes.rigor`
   (`minimal`→`minimal`, `standard`→`standard`, `full`→`full`;
    `rigor` itself defaults to `minimal`)
```

`modes.workflow` **没有终端默认值** —— 第 3 步是 `rigor` 的展开，而不是硬编码的 `standard`。对于未配置的项目，解析出的值相同，因此没有任何可观察到的变化；但一个将 `standard` 硬编码为回退值的技能会完全忽略 `rigor: minimal` 和 `rigor: full`。

### `<system>` 是什么 —— 处处采用同一种推导方式

**`<system>` 是 GDD 文件名的主干**：`design/gdd/forge-heat-system.md` → `forge-heat-system`。这就是要写入 `workflow_overrides.system_overrides` 下的键，每个技能都必须以相同方式推导它。

`TR-[system]-NNN` ID 中的 `[system]` 段是**别名，不是键**。当 GDD 主干没有匹配结果时，可以将其作为回退匹配接受，但绝不要优先于主干而从它推导键。

> **为什么在这里说明而不是在每个技能中说明。** 读取*“其 `TR-[system]-NNN` ID 的 `[system]` 段（否则为其 `design/gdd/` 路径）”* —— TR-ID **优先** —— 是错误的顺序。一个 GDD 为 `forge-heat-system.md`、需求为 `TR-forge-001` 的系统，就会**根据是否存在注册表条目而拥有两个不同的覆盖键**，而针对缺失 GDD 章节的文档化补救措施 —— “设置 `workflow_overrides.system_overrides.forge-heat-system: full`” —— 会在 `forge` 下查找，什么也找不到，然后**静默地**继续使用项目层级。逃生舱口会存在却无法触及。

**一个不匹配任何系统的键是错误，而不是空操作。** 如果 `workflow_overrides.system_overrides` 包含一个在 `design/gdd/` 中解析不到任何 GDD 主干的键，就要说明这一点 —— 指出未匹配的键以及可用的主干。静默忽略它会让一个不起作用的覆盖无人察觉。

> **在预期 GDD 已经存在的地方检查 —— 而不是由编写它们的技能检查。** `/gate-check` 是唯一的实现位置（见 `.claude/skills/gate-check/SKILL.md` §“Per-system overrides”），它在阶段边界运行，到那时范围内每个 GDD 都应该已在磁盘上。在那里出现未匹配的键确实可疑。
>
> `/design-system` **创建** `design/gdd/<system>.md`，因此在其首次运行之前，覆盖键*按定义*不匹配任何主干 —— 这是正常情况，不是错误。它不得将该键报告为孤立键，也不得拒绝应用它所指定的层级。对于任何在 GDD 存在之前运行的其他编写技能同样如此。在那里应用此规则，会恰好在其本意要保护的配置上触发。

---

第 1 步（按系统覆盖）适用于作用于具名系统的技能：
- **单系统，每次运行解析一次**：`design-system`、`design-review`、`dev-story`、`story-done`、`create-stories`（每次调用一个故事/史诗）。
- **多系统，每个条目解析一次**：`story-readiness`（在 `all`/`sprint` 范围内按故事）、`qa-plan` 和 `regression-suite` 审计（按 GDD/系统）。这些**不会**为整个运行冻结单一层级 —— 一次运行中的不同系统可能解析为不同层级。

在项目范围内运行的技能（`gate-check`、`create-epics`）使用项目级的 `workflow`，并在层级表指明时考虑按系统覆盖。

> **“关键 ADR”（用于层级表）：** 治理**基础层**系统（场景管理、事件架构、存档/读档等 —— 其他一切决策都依赖的系统）的 ADR。在 `standard` 下，只有关键 ADR 是必需/阻塞的；非关键 ADR 是建议性的。当不确定某个 ADR 属于哪一层时，将其视为关键（向要求它存在的方向安全失败）。

`modes.workflow` 通过 **`resolve_config --keys workflow`**（或 `resolve_setting modes.workflow`）读取，它会应用整条链，包括 `rigor` 展开。**不要**使用 `get_effective_yaml_key modes.workflow`：它只读取两个 YAML 文件，因此在设置了 `modes.rigor` 而未设置 `modes.workflow` 的项目上，它会返回**空值**，而生效层级是 rigor 所隐含的任何值。（`project.local.yaml` 不允许覆盖 workflow —— 根据白名单它被锁定为 `project.yaml` —— 因此唯一的来源是 `project.yaml` 和该展开。）按系统覆盖通过 `get_yaml_key project.yaml workflow_overrides.system_overrides.<system>` 读取。

---

## 三个层级

| 层级 | 令牌/时间成本 | 代码前必需 | 最适合 |
|------|----------------|---------------------|----------|
| `full` | 高 | 每个系统全部 8 个 GDD 章节、完整架构、所有 ADR、美术圣经、每个屏幕的 UX 规范 | 团队、商业作品、学习完整流程 |
| `standard` | 均衡 | 每个系统 5 个 GDD 章节、一份架构文档、关键 ADR、游戏概念、系统索引 | 已超出简报范围的项目 —— 多个相互作用的系统，或由他人实现的设计 |
| `minimal` | 低 | 一页的 `design/game-brief.md`；故事之前先有引擎（其构建顺序字段就是计划 —— 无需单独的冲刺计划） | **默认。** Game Jam 项目、小范围、设计已在脑中 |

**默认**：`minimal`（`.claude/hooks/yaml-helper.sh` 中 `_yaml_helper_defaults` 上方的理由块载有推理和排序约束）。**设置方式**：`/start`（通过 `modes.rigor`）、`/project-settings`。**锁定为 `project.yaml`**（不可在本地覆盖 —— 分歧会改变磁盘上必须存在哪些产物）。

> **宽松，而非限制。** `workflow` 控制什么是**必需**的，而不是什么是**允许**的。任何技能都可以在任何层级运行。该设置改变的是 `gate-check` 强制执行的内容以及完整性检查验证的内容 —— 绝不是用户可以调用什么。

> **`minimal` 底线。** 即使在 minimal 下，代码开始前也必须有一份填写好的 **`design/game-brief.md`**，并且第一个故事之前必须有引擎 —— 简报的构建顺序字段就是计划，因此没有单独的 `sprint-plan` 步骤。其他一切都可以跳过。`/prototype` 构建的可玩浏览器游戏不需要引擎：它先写简报，而扩展游戏时会将引擎设为 Web。

> **“游戏简报”在 `minimal` 下是真实产物：`design/game-brief.md`。** 当生效层级为 `minimal` 时，`/brainstorm` 会从一页模板（`.claude/docs/templates/game-brief.md`）写入它，以替代它在 `standard`/`full` 下写入的完整长度 `design/gdd/game-concept.md`。`/prototype` 构建的浏览器游戏在任何层级都会写入它。两者是不同层级的不同文件：任何针对 `minimal` 设计产物的检查、把关或 glob 都必须指向 **`design/game-brief.md`**；`game-concept.md` 仍然是 `standard`/`full` 的概念文档。

---

## 各层级的 GDD 必需章节

8 个 GDD 章节：Overview、Player Fantasy、Detailed Rules、Formulas、Edge Cases、Dependencies、Tuning Knobs、Acceptance Criteria。

> **章节名称别名。** “Detailed Rules”是设计标准中的规范名称，但 GDD 模板（`.claude/docs/templates/game-design-document.md`）和 `/design-system` 在标题 `## Detailed Design` 下编写此章节（带有 Core Rules / States / Interactions 子标题）。这两个名称指代**同一个必需章节** —— 任何检测或验证章节存在性的技能（`design-review`、`gate-check`、`adopt`、`project-stage-detect`）都必须接受任一标题。当存在 `## Detailed Design` 时，不要将“Detailed Rules”视为缺失。

| 层级 | 必需的 GDD 章节 |
|------|----------------------|
| `full` | 全部 8 个 |
| `standard` | **5 个必需**：Overview、Detailed Rules、Edge Cases、Dependencies、Acceptance Criteria。**条件性**：Formulas —— 当系统**定义数值规则**（速率、曲线、阈值、成本、伤害、掉落权重 —— 任何平衡调整会调校的内容）时必需；仅当它不定义任何数值规则时可选。`Category` 列是提示，不是判断标准。**跳过**：Player Fantasy、Tuning Knobs。 |
| `minimal` | 无 —— `design/game-brief.md` 取代 GDD。仍可自愿编写 GDD。 |

> **Edge Cases 在 `standard` 下是必需的**（它从可选提升而来 —— 跳过它会在实现期间产生“如果 X 为 null 会怎样？”的债务）。

> **美术圣经在 `standard` 下是条件性的** —— 仅当项目中存在视觉资产故事时才必需。以代码为重点的项目跳过它。在 `full` 下，全部 9 个美术圣经章节都是必需的。（`workflow_overrides.art_bible_strict: true` 会强制要求全部 9 个，无论层级如何。）

---

## `workflow_overrides`

此键包含两种具有**不同方向规则**的机制。请阅读你正在使用的那一种 —— 混淆它们是已知且容易犯的错误。

```yaml
workflow_overrides:
  # --- the three boolean FLAGS: additive, stricter-only ---
  edge_cases: false          # force Edge Cases required (no-op at standard/full; relevant at minimal)
  tuning_knobs: false        # force Tuning Knobs required (relevant at standard, no-op at full)
  art_bible_strict: false    # force all 9 art bible sections regardless of asset stories

  # --- system_overrides: replaces a tier, BOTH directions ---
  system_overrides: {}       # per-system tier overrides (see below)
```

**三个布尔标志是在所选 `workflow` 层级之上的附加项 —— 它们使要求更严格，绝不会更宽松。** 每一个都只会强制*开启*某项要求；设置标志不能选择退出层级所施加的要求。`edge_cases`、`tuning_knobs` 或 `art_bible_strict` 没有任何取值会移除任何内容。

**`system_overrides` 不是标志，也不是附加项。** 它为某个具名系统*替换*生效层级，**两个方向**皆可 —— 见下一节。放宽型覆盖确实会放宽：在一个 `full` 项目上，`system_overrides.inventory: minimal` 会将该系统的必需章节降为零。这是有意设计（正是它使“严肃项目中的一个琐碎系统”得以表达），但这意味着覆盖**不是**安全的空操作 —— 不要以为仅更严格规则会保护你而留下一个覆盖。

### 按系统覆盖

```yaml
workflow_overrides:
  system_overrides:
    combat: full              # combat GDD requires all 8 sections regardless of project workflow
    inventory: minimal        # inventory needs no GDD — the game brief covers it (minimal = no required sections)
```

`system_overrides` 是 `system_name: workflow_level` 的映射。具名系统使用覆盖层级；所有其他系统使用项目级的 `workflow`。作用于具名系统的技能通过上述解析链的第 1 步解析其生效层级。

---

## 生效层级解析示例

项目具有 `modes.workflow: standard`、`workflow_overrides.system_overrides.combat: full`。

- `/design-system combat` → 生效层级 **full** → 要求全部 8 个章节
- `/design-system inventory` → 无覆盖 → 生效层级 **standard** → 5 个章节 + 条件性 Formulas
- `/gate-check`（Systems Design → Technical Setup）→ 在通过之前，要求 combat GDD 具备 8 个章节，并且其他每个 MVP GDD 具备 5 个章节

---

## 各技能行为（工作摘要 —— 运行时足够）

**编写** —— 根据生效层级分支以确定必需章节（对于 `brainstorm`，还根据产出哪种设计产物分支 —— `minimal` 下为 `design/game-brief.md`，`standard`/`full` 下为 `design/gdd/game-concept.md`）：
`brainstorm`、`design-system`、`art-bible`、`create-architecture`、`ux-design`、`map-systems`、`architecture-decision`。

**审查/验证** —— 依据生效层级进行验证；缺失*必需*章节会阻塞，缺失*可选*章节会警告：
`design-review`、`review-all-gdds`、`architecture-review`、`consistency-check`、`content-audit`。

**把关强制执行** —— `gate-check` 按阶段、按层级使用不同的产物清单（可见性影响最大）。每个把关自身的清单和层级缩减位于 `.claude/skills/gate-check/references/gate-<phase>.md`，而 `/gate-check` 只加载它正在运行的那一个把关 —— 那才是应该查看的地方，而不是 `effects-map.md`。

**规划/实现** —— 调整产物前提条件：
`create-epics`、`create-stories`、`dev-story`、`story-readiness`、`story-done`、`qa-plan`、`regression-suite`。

**支持** —— 调整“缺少什么”的预期，使可选文档不会被标记为缺口：`project-stage-detect`、`adopt`、`reverse-document`、`propagate-design-change`、`next-step`。

---

## 项目中途更改工作流

当通过 `/project-settings` 更改 `workflow` 时，发出信息性提示：

> “工作流已从 [old] 更改为 [new]。运行 `/content-audit` 查看现在哪些是必需的或多余的。不会自动迁移 —— 现有文件保持原位。”

不会自动删除、自动生成或阻塞任何文档。该设置只影响*新的*后续强制执行。

---

## 配套设置

这些是与 `workflow` 组合使用的独立设置。以下摘要就是技能在运行时所需的内容；`effects-map.md` 载有供规范作者使用的详尽按技能表格，不值得为了应用某个旋钮而加载。

> **以下四项均由 `modes.rigor` 前置**（`docs.density`、`modes.story_granularity`、`qa.level`、`team.size` —— 连同 `workflow` 本身和 `modes.review_mode`，共六个前置旋钮）。`/start` 中的一个问题会设置它们全部；显式设置任何一项只会覆盖那一项，并让其同级项保持在 rigor 层级上。`team.size` 和 `modes.review_mode` 是另外两个仍可从 `project.local.yaml` 覆盖的项（它们是个人体验旋钮，不是磁盘上的产物）。

- **`docs.density`**（`terse` | `balanced` | `thorough`）—— `workflow` 控制*存在哪些章节*；`density` 控制*每个章节深入多少*。`rigor` 将两者一起设置；单独覆盖 `docs.density` 可得到 `full` + `terse` = “全部 8 个章节，每个都紧凑”。
- **`modes.story_granularity`**（`coarse` | `balanced` | `fine`）—— 每个故事有多大，以及每个史诗/冲刺有多少个。
- **`qa.level`**（`minimal` | `standard` | `full`）—— 将故事标记为 Done 需要什么测试证据。与 `testing.strict` 组合：`qa.level` = 是否要求证据；`testing.strict` = 失败是否阻塞。
- **`team.size`**（`individual` | `small` | `studio`）—— 默认哪些代理处于活动状态。与 workflow 是不同的轴：workflow 控制*需要哪些文档*，team.size 控制*存在哪些代理来制作它们*。
