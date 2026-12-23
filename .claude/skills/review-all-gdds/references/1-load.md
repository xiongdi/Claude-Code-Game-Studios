# /review-all-gdds — 阶段 1：加载全部内容

> `/review-all-gdds` 的一部分。`SKILL.md` 说明了何时读取本文件；它所解析的设置以及其后续标题下的规则在此仍然适用。

## 阶段 1：加载全部内容

**本文件内容：**

- 阶段 1a — L0：摘要扫描（快速、低 token）
- 阶段 1b — 注册表预加载（快速基线）
- 阶段 1c — L1/L2：章节加载

### 阶段 1a — L0：摘要扫描（快速、低 token）

在读取任何完整文档之前，使用 Grep 从所有 GDD 文件中提取 `## Summary` 章节：

```
Grep pattern="## Summary" glob="design/gdd/*.md" output_mode="content" -A 5
```

**缺少 Summary 时按失败开放处理。** 确定分母：对 `design/gdd/*.md` 执行 glob 并计数为 **N**。扫描匹配数少于 N 意味着这些 GDD 早于 `## Summary` 出现——绝不要把缺失的 Summary 视为某个系统不在范围内。零匹配扫描意味着“尚无 GDD 带有 Summary”，而不是“没有可审查的内容”。本次审查是整体性的，无论如何都会加载其范围内的 GDD（见阶段 1c）；摘要扫描只用于构建清单并缩小 `since-last-review` 的范围，它绝不会缩小审查集合。

向用户显示清单：
```
Found [N] GDDs. Summaries:
  • combat.md — [summary text]
  • inventory.md — [summary text]
  ...
```

对于 `since-last-review` 模式，以确定性的方式计算范围，而不是通过推理 git 历史：

```
Bash: bash .claude/scripts/review-scope.sh
```

它会打印 `PRIOR_REVIEW:`、一个 `CHANGED:` 列表，以及一个 `DEPS ...:` 列表，列出每个已更改 GDD 所声明的依赖。将这些列表作为范围——依赖行已经是“关键依赖”的展开，因此无需第二轮处理。如果 `PRIOR_REVIEW: NONE`，则需要进行完整审查；回退到 `full` 模式。

在进行任何完整读取之前，根据摘要向用户展示哪些 GDD 在范围内。仅对 `CHANGED` 集合以及 `DEPS` 行中列出的 GDD 继续执行 L1。

### 阶段 1b — 注册表预加载（快速基线）

在完整读取任何 GDD 之前，检查实体注册表：

```
Read path="design/registry/entities.yaml"
```

如果注册表存在且有条目，将其用作**预构建的冲突基线**：已知实体、物品、公式和常量及其权威值和来源 GDD。在阶段 2 中，先在 GDD 中 grep 已注册的名称——这比在不知道要找什么之前就完整读取所有 GDD 更快。

如果注册表为空或不存在：不使用它继续。在报告中注明：
“实体注册表为空——一致性检查仅依赖完整的 GDD 读取。本次审查后运行 `/consistency-check` 以填充注册表。”

### 阶段 1c — L1/L2：章节加载

完整读取（文件小，且每一部分都会被用到）：

1. `design/gdd/game-concept.md` — 游戏愿景、核心循环、MVP 定义（或
   `design/game-brief.md`，即在 `rigor: minimal` 下替代它的一页式简报——
   推介、核心循环、功能列表）
2. `design/gdd/game-pillars.md`（如果存在）— 设计支柱与反支柱
3. `design/gdd/systems-index.md` — 权威系统列表、层级、依赖关系、状态

按章节读取每个文档：使用 Grep 工具查找标题（模式 `^#`，content 模式），并用 offset 和 limit 读取这些范围。完整读取的文档也以同样的方式按范围读取，因为对超过 40 KB 的文件进行整文件 Read 会被拒绝。

然后，对于**每个范围内的系统 GDD**，加载本次审查实际使用的章节——**而不是整个文件**：

```
Grep pattern="^## (Dependencies|Detailed Rules|Detailed Design|Formulas|Tuning Knobs|Acceptance Criteria|Player Fantasy)" glob="design/gdd/*.md" output_mode="content" -A 40
```

该列表并非猜测——它正是下方并行执行契约已经枚举的并集：阶段 2 需要 Dependencies、Detailed Design/Rules、Formulas、Tuning Knobs 和 Acceptance Criteria；阶段 3 需要 Player Fantasy 以及进度/奖励结构。Overview 是叙述性内容，已被本技能在阶段 1a 中扫描过的 Summary 重述，而 Edge Cases 在此不供给任何检查清单项（`/design-review` 负责每个 GDD 的完整性）。加载它们会把内容放入三个上下文窗口——本窗口和两个子代理的窗口——而没有任何检查清单项会读取这些内容。

接受 `## Detailed Rules` **或** `## Detailed Design`；设计标准与 GDD 模板在名称上不一致，但它们指的是同一章节。

**升级为完整读取某个 GDD** 的情形：当扫描到的章节交叉引用了其自身之外的材料时，或当某个 GDD 匹配到**零个**章节时——该 GDD 早于模板，零匹配意味着“非结构化”，而不是“空”。绝不要让零匹配静默丢弃某个系统：扫描缩小的是*读取*范围，它绝不会缩小*审查集合*。

报告：“已加载 [N] 个系统 GDD，覆盖 [M] 个系统。支柱：[列表]。反支柱：[列表]。”

如果系统 GDD 少于 2 个（统计存在的文件数；空文件在阶段 5 的 NOT ASSESSED 下处理，而非此处），则停止：
> “跨 GDD 审查至少需要 2 个系统 GDD。请先编写更多 GDD，
> 然后重新运行 `/review-all-gdds`。”

---
