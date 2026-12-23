# /architecture-review — 阶段 1：加载全部内容

> 属于 `/architecture-review` 的一部分。`SKILL.md` 说明了何时读取本文件；它解析出的设置以及其后续标题下的规则在此仍然适用。

## 阶段 1：加载全部内容

**本文件包含：**

- 阶段 1a — L0：摘要扫描（快速、低 token 消耗）
- 阶段 1b — L1/L2：定向章节加载
- 设计文档
- 架构文档
- 引擎参考
- 项目标准

### 阶段 1a — L0：摘要扫描（快速、低 token 消耗）

**任何扫描之前先做新鲜度检查。** 只有当先前报告所依赖的一切都未发生变化时，该报告才能代替本次运行：这些文档、引擎参考、项目配置、本技能，以及生成该报告的评审类型。

在 `rtm` 模式下，跳过该检查并说明原因——*“新鲜度检查：未运行——rtm 会重新构建矩阵，因为故事和测试会在任何评审输入都不变的情况下发生变化。”*

否则，定位最新的先前报告——Glob `docs/architecture/architecture-review-*.md` 并取最新的一份——然后检查**评审输入**：以下各阶段会读取的、可能改变某项发现或结论的每一个文件。`[engine]` 是 `project.yaml` 中 `engine.name` 的小写形式，即阶段 5 使用的值；若未配置引擎，则省略两条引擎参考路径。

```
Bash: bash .claude/scripts/review-receipts.sh check "[latest-report]" docs/architecture/adr-*.md design/gdd/*.md docs/architecture/tr-registry.yaml docs/architecture/architecture.md docs/engine-reference/[engine]/*.md docs/engine-reference/[engine]/modules/*.md project.yaml .claude/docs/technical-preferences.md docs/consistency-failures.md .claude/skills/architecture-review/SKILL.md .claude/skills/architecture-review/references/*.md
```

阶段 8 会把同一份列表写入本次运行的报告；请保持两者一致，并将任何阶段开始读取的文件同时加入两者。该检查还会比较先前报告所标记的每一个文件（无论此处是否列出），并对已不存在的文件打印 `GONE:`。

然后读取先前报告的 `Mode:` 和 `Workflow:` 行。只有当其 Mode 等于本次运行的 mode（对于 `single-gdd`，为同一路径）或为 `full`，且其 Workflow 等于本次运行解析出的 `workflow` 或 `full` 时，它才**覆盖**本次运行。没有这些行的报告是在这些行出现之前写成的，不覆盖任何内容。

- **任何 `UNRESOLVED`**——**首先**检查此项；它会使下面所有选项失效。某个 glob 没有匹配到任何文件，因此整个文档类别从未被检查，比较覆盖的范围比看起来要小。说明是哪个模式返回了未解析结果，并且既不要依赖先前报告，也不要据此限定重跑范围：一个为空、被重命名或拼写错误的 ADR 或 GDD 目录本身就是关于项目的一项发现。按请求运行评审；对于缺失的类别，其结论为 NOT ASSESSED（阶段 7），绝不要在没有报告的情况下停止。当存在 `UNRESOLVED` 行时，绝不要把一组 `UNCHANGED` 行解读为“一切均为最新”——被比较的集合并不是所请求的集合。
- **先前报告不覆盖本次运行**——无论其他行说什么，**其次**检查此项。说明原因：*“上一份报告是 [mode] 评审，工作流层级为 [tier]；它不覆盖本次运行。”* 按请求运行评审。绝不要提议依赖它，也不要据此限定重跑范围。
- **全部为 `UNCHANGED`**——本次评审读取的内容自该报告以来均未变化；重新运行会复现该报告。展示先前报告的日期、模式和结论，并通过 `AskUserQuestion` 提供选项：`[A] 依赖先前报告（推荐）` / `[B] 无论如何都重新运行完整评审`——`guided` 会采用 [A] 并加以说明；`autonomous` 会通过 `log_decision` 记录并依赖先前报告。
- **只有 GDD 或 ADR 为 `CHANGED`/`NEW`**——列出它们，然后限定范围而不是重跑全部内容：对于仅发生变化的系统，推荐 `/architecture-review single-gdd [path]`。完整重跑仍可按请求提供，而 `NEW` 的 ADR 值得一次完整重跑。
- **其他任何内容为 `CHANGED`、`NEW` 或 `GONE`**——被删除的 GDD 或 ADR、TR 注册表、`architecture.md`、引擎参考、`project.yaml`、`technical-preferences.md`、`consistency-failures.md`，或本技能自身的文件。这些会影响每一个阶段，因此建议按请求重新运行评审，绝不要限定为 `single-gdd` 范围，并逐一列出每个输入及其影响——例如 *“引擎参考在上一份报告之后发生了变化：`/gate-check` 读取的废弃 API 审计是基于旧版本完成的。”*
- **`RECEIPT: NONE`**——没有先前报告，或报告写于收据机制出现之前。继续执行完整评审；本次运行的报告将带有首批标记。

在读取任何完整文档之前，使用 Grep 从所有 GDD 和 ADR 中提取 `## Summary` 章节：

```
Grep pattern="## Summary" glob="design/gdd/*.md" output_mode="content" -A 4
Grep pattern="## Summary" glob="docs/architecture/adr-*.md" output_mode="content" -A 3
```

**在缺少 Summary 时按失败开放处理。** 先确定分母：glob `design/gdd/*.md` 并计数为 **N**。扫描匹配数少于 N 意味着这些 GDD 早于 `## Summary`（`/design-system` 会生成它，但较旧的 GDD 没有）——绝不要把缺失的 Summary 视为系统不在范围内。零匹配的扫描意味着“尚无 GDD 带有 Summary”，而不是“没有可评审的内容”：对未匹配的集合进行完整读取。

对于 `single-gdd [path]` 模式：使用目标 GDD 的摘要来确定哪些 ADR 引用了同一系统（在 ADR 中 Grep 系统名称），然后按阶段 1b 仅加载这些 ADR 的章节。完全跳过无关的 GDD。

对于 `engine` 模式：仅加载 ADR 章节——引擎检查不需要 GDD。在实践中，这仅是 `## Engine Compatibility` 扫描。

对于 `coverage` 或 `full` 模式：对完整的范围内集合继续执行阶段 1b。**这是章节加载，不是整文件加载**——原因见下文，以及仍然值得升级为整文档读取的少数窄情形。

### 阶段 1b — L1/L2：定向章节加载

加载后续阶段实际使用的章节——**而不是整个文件**。本技能会读取项目中最大的两个文档集合（每一个 GDD *和* 每一个 ADR）；在现实规模下，完整加载两者会在阶段 2 开始前耗尽上下文窗口，而且其中大部分内容是本技能从不使用的叙述性文字。

**先确定分母。** Glob `design/gdd/*.md` 并计数为 **N_gdd**；glob `docs/architecture/adr-*.md` 并计数为 **N_adr**。报告两者。章节扫描匹配数少于分母意味着这些文档缺少该章节——**绝不要把缺失的章节视为缺失的文档。** 扫描缩小的是*读取*集合；它绝不会缩小*范围内*集合。

### 设计文档

阶段 2 提取*技术需求*——数据结构、性能约束、引擎能力、跨系统通信、持久化、线程、平台需求。这些内容位于一组已知章节中；Overview 和 Player Fantasy 属于叙述性内容，不提供任何需求。

```
Grep pattern="^## (Detailed Rules|Detailed Design|Formulas|Dependencies|Tuning Knobs|Acceptance Criteria)" glob="design/gdd/*.md" output_mode="content" -A 40
```

接受 `## Detailed Rules` **或** `## Detailed Design`——设计标准与 GDD 模板在名称上不一致，但它们指代同一个必需章节。仅当被扫描的章节交叉引用了其自身之外的材料，或某个 GDD 匹配到零个章节时（它早于模板——完整读取它并说明这一点），才完整读取单个 GDD。

- `design/gdd/systems-index.md`——系统的权威列表；完整读取（文件小，且它是索引）

### 架构文档

阶段 3–5 需要可追溯性表、决策本身、引擎声明和依赖边——而不是 Context、Consequences、Alternatives、Migration Plan 或 Validation Criteria，这些解释的是决策*为何*做出。

```
Grep pattern="^## (Status|Decision|GDD Requirements Addressed|Engine Compatibility|ADR Dependencies|Performance Implications)" glob="docs/architecture/adr-*.md" output_mode="content" -A 30
```

对照 **N_adr** 进行解读，并区分两种零匹配情形——它们不是同一项发现：

| 结果 | 含义 | 操作 |
|---|---|---|
| N_adr 个匹配 | 正常。 | 基于扫描到的章节继续。 |
| 部分 ADR 匹配，部分不匹配 | 这些 ADR 缺少章节。 | 在阶段 7 报告中将其逐一记录为**结构性缺口**——缺失 `## GDD Requirements Addressed` 本身就是一项可追溯性发现。 |
| **0 个匹配，N_adr > 0** | **格式错误的 ADR**，而非“没有架构”。 | “[N_adr] 个 ADR 已找到，但没有任何一个带有可扫描的章节——对每个文件运行 `/architecture-decision retrofit [file]`。”**不要**报告零覆盖；那会被解读为设计失败，而实际上是格式失败。 |

仅当判断冲突需要其推理过程（阶段 4）时，才升级为完整读取某一个 ADR——这是逐个 ADR 的决定，而不是一概加载。

- `docs/architecture/architecture.md`（如果存在）

### 引擎参考
- `docs/engine-reference/[engine]/VERSION.md`
- `docs/engine-reference/[engine]/breaking-changes.md`
- `docs/engine-reference/[engine]/deprecated-apis.md`
- **仅加载范围内 ADR 实际提及的模块文档**——取每个 ADR 的 `References Consulted` 和 `Post-Cutoff APIs Used` 字段的并集（已由上面的 `## Engine Compatibility` 扫描捕获），并读取这些文件。读取整个 `modules/` 目录会加载项目可能根本不使用的引擎子系统。如果没有任何 ADR 提及任何模块，则不读取任何模块并注明：阶段 5 无法交叉核对从未提出的引擎声明。

### 项目标准
- `project.yaml`——`naming.*` 和 `performance.*`；当这些键缺失时，另从 `.claude/docs/technical-preferences.md` 获取，并获取禁用模式 / 允许的库

报告计数：“已加载 [N] 个 GDD、[M] 个 ADR，引擎：[name + version]。”

**同时读取 `docs/consistency-failures.md`**（如果存在）。提取 Domain 与正在评审的系统相匹配的条目（Architecture、Engine，或任何正在覆盖的 GDD 领域）。在阶段 4 冲突检测输出的顶部，将反复出现的模式作为“已知易冲突区域”说明呈现。

---
