---
name: tech-debt
description: "Track, categorize and prioritize technical debt across the codebase — scans for debt indicators, maintains a register."
argument-hint: "[scan|add|prioritize|report]"
user-invocable: true
allowed-tools: Read, Glob, Grep, Write, Edit, AskUserQuestion, Bash(bash "*/.claude/skills/tech-debt/../../hooks/yaml-helper.sh" resolve_config *)
model: sonnet
---

!`bash "${CLAUDE_SKILL_DIR}/../../hooks/yaml-helper.sh" resolve_config --keys automation,workflow`

# 技术债务



每次 `AskUserQuestion` 调用都遵循 `.claude/docs/automation-modes.md`
（协作模式始终询问 · 引导模式仅询问重大事项 · 自主模式记录并继续；
`automation_always_ask` 类别始终提示）。

## 阶段 1：解析子命令

根据参数确定模式：

- `scan` — 扫描代码库中的技术债务指标
- `add` — 手动添加一条新的技术债务条目
- `prioritize` — 重新对现有债务登记表进行优先级排序
- `report` — 生成当前债务状态的汇总报告

如果未提供子命令，则输出用法并停止。结论：**FAIL** — 缺少必需的子命令。

---

## 阶段 2A：扫描模式

在**代码根目录**（按 `.claude/docs/code-root-resolution.md` 解析：
根据引擎选择 `src/`、`Assets/` 或 `Source/`）中搜索债务指标：

- `TODO` 注释（计数并分类）
- `FIXME` 注释（这些是伪装成债务的缺陷）
- `HACK` 注释（需要正规解决方案的变通做法）
- `@deprecated` 标记
- 重复的代码块（多个文件中存在相似模式）
- 超过 500 行的文件（潜在上帝对象）
- 超过 50 行的函数（潜在复杂度）

对每个发现进行分类：

- **架构债务**：错误的抽象、缺失的模式、耦合问题
- **代码质量债务**：重复、复杂度、命名、缺失类型
- **测试债务**：缺失测试、不稳定测试、未测试的边界情况
- **文档债务**：缺失文档、过时文档、未文档化的 API
- **依赖债务**：过时的包、已弃用的 API、版本冲突
- **性能债务**：已知的慢路径、未优化的查询、内存问题

**在呈现任何内容之前，先确认确实有可扫描的内容。**
统计扫描实际覆盖的源文件数量。如果代码根目录无法解析，则报告
`NOT ASSESSED — code root unresolved` 并按下方所述停止。如果该计数为
**零**——代码根目录不存在，或不包含任何源文件——则报告：

> **NOT ASSESSED — 没有可扫描的源文件。** 代码根目录不包含任何代码，因此
> “未发现债务指标”只是对空搜索的陈述，而不是对代码库的陈述。请在实现
> 开始后再运行此命令。

并停止。不要写入登记表，也不要输出 COMPLETE 结论。

这一区分正是扫描的全部意义所在：**在 400 个文件中零发现意味着代码库干净；
在零个文件中零发现则完全没有信息。** 将两者都渲染为
“COMPLETE — 扫描发现已写入登记表”会让人误以为是前者。报告发现时始终
说明分母，包括分母很大且计数确实为零的情况。

向用户呈现发现结果。

询问：“我可以将这些发现写入 `docs/tech-debt-register.md` 吗？”

如果同意，则更新登记表，绝不覆盖它。**追加前先匹配：** 如果某个发现与现有
`Open` 条目具有相同的文件和相同的债务类型，则更新该条目，而不是添加重复项。
如果现有 `Open` 条目的模式已不再出现在其文件中，则提议将其标记为
`Resolved [date]`——列出这些条目，并将它们包含在同一审批中。结论：**COMPLETE** — 扫描发现已写入登记表。

如果不同意，则在此停止。结论：**BLOCKED** — 用户拒绝写入。

---

## 阶段 2B：添加模式

向用户询问描述和受影响的文件（纯文本提示）。

**作为子代理运行？** `lead-programmer` 预加载了此技能，而子代理没有
`AskUserQuestion`。在一次回复中返回下面的三个问题（类别、工作量、
影响），每个问题都附上其选项的简短列表，然后停止：调用你的人会去询问
用户。在答案返回之前，不会向登记表写入任何内容。

然后使用 `AskUserQuestion` 收集**类别**：
- 提示：“这项技术债务属于哪个类别？”
- 选项：
  - `[A] 架构债务 — 错误的抽象、缺失的模式、耦合问题`
  - `[B] 代码质量债务 — 重复、复杂度、命名、缺失类型`
  - `[C] 测试债务 — 缺失测试、不稳定测试、未测试的边界情况`
  - `[D] 文档债务 — 缺失/过时文档、未文档化的 API`
  - `[E] 依赖债务 — 过时的包、已弃用的 API、版本冲突`
  - `[F] 性能债务 — 已知的慢路径、内存问题、未优化的查询`

然后使用 `AskUserQuestion` 收集**预计修复工作量**：
- 提示：“修复此项的预计工作量是多少？”
- 选项：
  - `[A] S — 小（1 天以内）`
  - `[B] M — 中（1–3 天）`
  - `[C] L — 大（3–7 天）`
  - `[D] XL — 特大（超过 1 周）`

然后使用 `AskUserQuestion` 收集**若不修复的影响**——即登记表的 Impact 列，
`/tech-debt prioritize` 会对其进行评分：
- 提示：“如果永远不修复，代价是什么？”
- 选项：`[A] Low` / `[B] Med` / `[C] High` / `[D] Critical`

向用户呈现完整的新条目。

**追加前先匹配：** 如果现有 `Open` 条目已经具有相同的文件和相同的类别，
则向用户展示该条目，并询问是否更新该条目而不是添加重复项。

询问：“我可以将此条目追加到 `docs/tech-debt-register.md` 吗？”（或在匹配时，
“我可以改为更新现有条目吗？”）

如果同意，则追加该条目（或更新匹配的条目）。结论：**COMPLETE** — 条目已添加到登记表。

如果不同意，则在此停止。结论：**BLOCKED** — 用户拒绝写入。

---

## 阶段 2C：优先级排序模式

读取位于 `docs/tech-debt-register.md` 的债务登记表。如果它不存在：
结论：**NOT ASSESSED** — `docs/tech-debt-register.md` 处没有登记表；请先运行
`/tech-debt scan`。停止。

根据每个条目自身的列进行评分：`impact ÷ effort`，其中 Impact 的 `Low` 为 1、
`Med` 为 2、`High` 为 3、`Critical` 为 4，Effort 的 `S` 为 1、`M` 为 2、`L` 为 3、
`XL` 为 4，四舍五入到一位小数并写入 Priority。分数高者优先；分数相同时，
`Added` 日期较早者优先。Impact 或 Effort 为 `—` 的条目不计分：将其列在已计分
条目之后，标注为“未计分 — [列] 未评估”，而不是猜测一个分数。

按优先级分数重新排序登记表，并推荐哪些条目应纳入下一个冲刺（在
`workflow: minimal` 下没有冲刺，则推荐接下来构建哪些）。

向用户呈现重新排序后的登记表。

询问：“我可以将重新排序后的登记表写回 `docs/tech-debt-register.md` 吗？”

如果同意，则写入更新后的文件。结论：**COMPLETE** — 登记表已重新排序并保存。

如果不同意，则在此停止。结论：**BLOCKED** — 用户拒绝写入。

---

## 阶段 2D：报告模式

读取债务登记表。如果它不存在：结论：**NOT ASSESSED** — 没有可报告的
登记表；请先运行 `/tech-debt scan`。停止。

生成汇总统计：

- 按类别统计的未解决条目，以及它们的预计修复总工作量
- 当前冲刺期间新增和已解决的条目，依据每个条目的 `Added` 日期及其
  `Resolved [date]` 状态
- 趋势方向（增长 / 稳定 / 减少）——该时间窗口内的新增与已解决对比

标记任何在登记表中存在超过 3 个冲刺的条目。

向用户输出报告。此模式为只读——不写入任何文件。结论：**COMPLETE** — 债务报告已生成。

---

## 阶段 3：后续步骤

- 运行 `/sprint-plan` 将高优先级债务条目安排到下一个冲刺中（在 `workflow: minimal` 下没有冲刺，则改为将它们添加到简报的构建顺序中）。
- 在每个冲刺开始时运行 `/tech-debt report`，以跟踪债务随时间的变化趋势。

### 债务登记表格式

```markdown
## Technical Debt Register
Last updated: [Date]
Total items: [N] | Estimated total effort: [T-shirt sizes summed]

| ID | Category | Description | Files | Effort | Impact | Priority | Status | Added | Sprint |
|----|----------|-------------|-------|--------|--------|----------|--------|-------|--------|
| TD-001 | [Cat] | [Description] | [files] | [S/M/L/XL] | [Low/Med/High/Critical] | [Score] | [Open / Resolved YYYY-MM-DD / Accepted — reason] | [YYYY-MM-DD] | [Sprint to fix or "Backlog"] |
```

每个添加行的技能——本技能，以及 `/story-done` 在将偏差记录为债务时——
都按此顺序写入全部十列，而创建文件的技能则先写入上面的表头和表头行：

- **ID** — `TD-` 加三位数字，比登记表中已有的最高 ID 大一位（新登记表中为
  `TD-001`）。ID 永不复用。
- **Category** — 扫描模式下的六个类别之一，书写时不带“Debt”：`Architecture`、
  `Code Quality`、`Test`、`Documentation`、`Dependency`、`Performance`——
  与 `/story-done` 写入的拼写一致，以便报告模式统一分组。
- **Description** — 债务是什么以及为何承担它。
- **Files** — 受影响的路径，以逗号分隔；当债务没有单一文件时为 `—`。
- **Effort** — `S`、`M`、`L` 或 `XL`，与添加模式一致；尚未估算时为 `—`。
- **Impact** — `Low`、`Med`、`High` 或 `Critical`：若不修复的代价；尚未评估时
  为 `—`。
- **Priority** — `/tech-debt prioritize` 写入的分数；在其运行之前为 `—`。
- **Status** — 添加时为 `Open`。`Resolved YYYY-MM-DD` 记录债务被修复的日期；
  `Accepted — reason` 记录有意保留它的决定。
- **Added** — 写入该行的日期，`YYYY-MM-DD`。报告模式根据此日期和 `Resolved`
  日期统计新增和已解决的条目。
- **Sprint** — 计划修复它的冲刺，或 `Backlog`。

### 规则
- 技术债务本身并非坏事——它是一种工具。登记表记录的是有意识的决策。
- 每条债务条目都必须解释为何接受它（截止日期、原型、信息缺失）
- “扫描”应至少每个冲刺运行一次，以捕获新的债务
- 超过 3 个冲刺未采取行动的条目，要么修复，要么以有记录的理由有意识地接受
