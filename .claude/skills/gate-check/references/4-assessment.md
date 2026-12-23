# /gate-check — 第 4 节与第 4b 节：评估与总监小组

> `/gate-check` 的一部分。`SKILL.md` 说明了何时读取本文件；它所解析的设置以及其后续标题下的规则在此仍然适用。

## 4. 协作式评估

**本文件内容：**

- 4. 协作式评估：无法验证的项目永远不会是 PASS
- 4b. 总监小组评估：`review_mode` 决定是否启动总监，`workflow` 决定小组规模
- 关卡 ID
- 指出遗漏项，并将小组结果应用于裁决

对于无法自动验证的项目，**询问用户**：

- “我无法自动验证核心循环是否好玩。它是否经过试玩测试？”
- “未找到试玩测试报告。是否进行过非正式测试？”
- “性能分析数据不可用。您是否希望运行 `/perf-profile`？”

**绝不要对无法验证的项目假定为 PASS。** 将其标记为 MANUAL CHECK NEEDED。
回答可以解决该项目：“否”或“尚未”是一个已检查的失败项目
（CONCERNS 或 FAIL，并指出可解决它的技能——对于未经评审的概念或 GDD，使用 `/design-review [doc]`）——但 Production 关卡中的可玩性问题除外
（人类已经玩过 Vertical Slice；在 `minimal` 下，核心循环在当前构建版本上是有趣的），此时“尚未”意味着没有人玩过：NOT ASSESSED
（`gate-production.md`）。只有未回答的项目或“我不知道”才保持为
MANUAL CHECK NEEDED，第 5 节会将其转为 NOT ASSESSED。

这适用于关于项目状态的问题。拒绝提供生成缺失数据的提议（例如 `/perf-profile`）会使该项目保持为 NOT ASSESSED；在
`performance.enforce: off` 时，它不会进入裁决。

---

## 4b. 总监小组评估

小组由**两个相互独立的轴**决定，二者都在第 1 阶段解析：`review_mode`
决定小组*是否*运行，`workflow` 决定其*规模*。

**轴 1 — `review_mode` 决定是否启动任何总监：**
- `solo` → 完全跳过小组。在输出中注明：“Director Panel skipped — Solo mode. Gate verdict based on artifact and quality checks only.” 继续进入第 5 阶段。
- `lean` → 运行小组（阶段关卡在 lean 模式下始终运行——这正是它们的目的）。
- `full` → 运行小组。

**轴 2 — `workflow` 决定小组规模。** `creative-director`、
`technical-director` 和 `producer` 属于 Opus 层级，而 `art-director` 运行在
会话所用的模型上，因此小组规模根据项目而定，而非固定为四人。关卡在每个层级都会运行；只有其广度随层级变化：

| `workflow` | 小组 | 总监 |
|---|---|---|
| `minimal` | 1 | `producer` |
| `standard` | 2 | `technical-director`, `producer` |
| `full` | 4 | `creative-director`, `technical-director`, `producer`, `art-director` |

`producer` 出现在每个小组中——范围与进度就绪度是任何层级都不会省略的判断。
`technical-director` 在 `standard` 时加入，因为这是第一个要求架构产物的层级。
`creative-director` 和 `art-director` 在 `full` 时加入，这是唯一要求完整美术圣经和
UX 规范集供其评估的层级。

> **规模不等同于严格程度。** 更窄的小组不会放宽裁决：`.claude/docs/director-gates.md` 中的升级规则保持不变——
> *实际运行者*返回的最严格裁决仍然胜出。不要从从未被咨询的视角推断出 PASS。

在生成最终裁决之前，按照 `.claude/docs/director-gates.md` 中的并行关卡协议，通过 `Agent` 将已解析层级的各位总监作为**并行子代理**启动。同时发出所有 `Agent` 调用——不要在启动下一个之前等待前一个完成。

**关卡 ID：**

1. **`creative-director`** — 关卡 **CD-PHASE-GATE**（`.claude/docs/director-gates/cd-phase-gate.md`）
2. **`technical-director`** — 关卡 **TD-PHASE-GATE**（`.claude/docs/director-gates/td-phase-gate.md`）
3. **`producer`** — 关卡 **PR-PHASE-GATE**（`.claude/docs/director-gates/pr-phase-gate.md`）
4. **`art-director`** — 关卡 **AD-PHASE-GATE**（`.claude/docs/director-gates/ad-phase-gate.md`）

向每位总监传递目标阶段名称、已解析的 `workflow` 层级、目标关卡在已解析层级下的必需和推荐产物（即已加载关卡文件在其层级缩减和 `qa.level` 放宽之后的检查清单——即本关卡所要求的，而非后续关卡所要求的）、现有产物列表，以及其关卡自身的上下文——在此列出，以便本会话无需读取关卡文件：
- **CD-PHASE-GATE**：游戏支柱与核心幻想（来自
  `design/gdd/game-concept.md`，否则来自 `design/game-brief.md`）。
- **TD-PHASE-GATE**：架构文档路径、引擎参考路径
  （`docs/engine-reference/<engine>/VERSION.md`）以及 ADR 列表。
- **PR-PHASE-GATE**：现有的冲刺与里程碑产物、上文解析的 `team.size`（若存在计划，则附当前冲刺计划的容量），以及 `production/epics/` 下状态为 `Blocked` 的故事数量。在
  `workflow: minimal` 时，将 `design/game-brief.md` 中的 Build order 作为计划传递——该
  层级没有冲刺计划。
- **AD-PHASE-GATE**：现有的美术与视觉产物、Visual Identity
  Anchor（来自 `design/gdd/game-concept.md`，否则来自
  `design/game-brief.md` 的 Label 行，旧版简报中为“Art & audio direction”），以及美术圣经路径。

告知每位总监按章节读取任何 GDD、ADR 或美术圣经：使用 Grep 工具查找标题（模式 `^#`，内容模式），并使用 offset 和 limit 读取这些范围。

将每个上下文项作为以下三种情况之一传递，以免任何总监需要猜测：
- **Present** — 其路径或值（`0` 个被阻塞的故事也是一个值）。
- **“none”** — 目标关卡（或更早的关卡）在此层级要求或推荐它，但它不存在（在
  `/gate-check pre-production` 时没有架构文档）。对总监而言，这是关于项目需要判断的事实，而非缺失的输入。
- **“not expected before [phase]”** — 目标关卡尚未要求它；指出其关卡首次要求它的阶段（架构文档和 ADR 在 Pre-Production 之前，冲刺计划在 Production 之前）。此层级从不要求的项为“not required at `workflow: [tier]`”（在
  `minimal` 下的任何冲刺计划）。这两种情况都绝不作为“none”传递，也都不是发现项——总监判断的是即将进入的阶段是否就绪，而非后续阶段。

**在输出中指出遗漏项。** 在 Director Panel 摘要下方，当小组运行规模小于四人时，说明哪些视角未运行以及如何获得它们——例如“Panel: 2 of 4 (`workflow: standard`). Creative and Art perspectives
not consulted. Raise `modes.rigor` to `full` (or set `modes.workflow: full`) for
the complete panel.” 指出配置块中显示为 `workflow` 来源的设置：当 `modes.workflow` 被单独设置时，提高 `modes.rigor` 不会改变它。绝不要为此指向 `--review full`——`--review` 决定小组是否运行，而非其规模。一个悄无声息地变窄的小组，读起来像是从未查看过的评审者给出的一份健康证明。

**收集所有实际运行的总监的回复，然后呈现 Director Panel 摘要**（每个实际运行的总监一行；指出 `workflow` 省略的那些）：

```
## Director Panel Assessment

Creative Director:  [READY / CONCERNS / NOT READY / NOT ASSESSED]
  [feedback]

Technical Director: [READY / CONCERNS / NOT READY / NOT ASSESSED]
  [feedback]

Producer:           [READY / CONCERNS / NOT READY / NOT ASSESSED]
  [feedback]

Art Director:       [READY / CONCERNS / NOT READY / NOT ASSESSED]
  [feedback]
```

**应用于裁决：**
- 任何总监返回 NOT READY → 裁决至少为 FAIL（没有任何覆盖能将 FAIL 变为阶段变更——见第 6 节）
- 任何总监返回 CONCERNS → 裁决至少为 CONCERNS
- 任何总监返回 NOT ASSESSED（且无人返回 NOT READY 或 CONCERNS）→ 裁决至多为 NOT ASSESSED；指出该总监所说的缺失输入——它绝不计为 READY
- 所有实际运行的总监都返回 READY → 有资格获得 PASS（仍受第 3 节的产物与质量检查约束）

---
