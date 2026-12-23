# 自动化模式 — 共享技能模式

本文档为每个使用 `AskUserQuestion` 或写入文件的技能定义了标准的 `modes.automation` 模式。技能引用本文档，而不是将完整的模式处理规则内联嵌入——从而在模式需要更新时消除偏差。

**范围**：涵盖创作、评审、团队编排、实现和工具类别的 69 个技能。任何通过 `AskUserQuestion` 把关决策或写入文件的技能都应遵循此模式。

**配套规范**：`.claude/docs/effects-map.md` 中的 `modes.automation` 章节是行为的权威来源。本文档是实现模式。

> **在技能运行期间不要读取 `effects-map.md`** —— 它是一个非常大的文件，是编写规范时的参考而非运行时输入，并且**本文档对于决定询问什么以及继续执行什么是自足的**。如果确实有本文档未涵盖的情况，只读取其 `modes.automation` 章节，绝不要读取整个文件。

---

## 如何使用本文档

在任何技能中，在启动时添加一个解析步骤，并在每个把关点引用下面这个感知模式的 AskUserQuestion 模式。

**启动前奏**（添加在 Phase 0 / Phase 1 附近）：

```
Resolve automation mode (once, store for the run):
1. Read `modes.automation` from `project.local.yaml` (if present) → use that
2. Else read `modes.automation` from `project.yaml` → use that value
3. Else → default to `collaborative`

Pattern reference: `.claude/docs/automation-modes.md`.
```

此解析通过 `get_effective_yaml_key modes.automation` 自动完成——该辅助函数会将 project.local.yaml 深度合并到 project.yaml 之上。

**在每个 AskUserQuestion 位置**，遵循下文 §通用规则 中的模式表。技能作者根据 §重大 vs 次要 中的分类矩阵，将每个决策标记为**重大**或**次要**，以便模式能够应用正确的规则。

---

## 三种模式

| 模式 | 速度 | 控制 | 变化内容 |
|------|-------|---------|--------------|
| `collaborative` | 最慢 | 完全——每个决策都由用户决定 | 默认。严格遵循 Q→O→D→Draft→Approval。 |
| `guided` | 平衡 | 高——重大决策由用户决定，次要决策自动继续 | AI 陈述推荐并继续处理次要决策。AskUserQuestion 仅保留给重大决策。 |
| `autonomous` | 最快 | 低——AI 决定、记录并继续 | 不调用 AskUserQuestion（`automation_always_ask` 类别除外）。所有决策均记录。 |

**默认**：`collaborative`。新项目从此开始。

**设置方式**：`/start`、`/project-settings`。

---

## 各模式的通用规则

### Collaborative（当前 v1.0 行为——无变化）

- 每个多选项决策都调用 `AskUserQuestion`
- 每个设计选择都提供 2–4 个选项及优缺点
- 每次写入文件前展示完整草稿并获得批准
- 每次写入前询问“我可以将其写入 [filepath] 吗？”
- 多章节创作技能中逐章节批准
- 多文件更改需要明确批准

### Guided

- 仅对**重大决策**调用 `AskUserQuestion`（见下方分类）
- 次要决策：AI 内联陈述推荐并继续——例如
  > *“这里采用静态工具模式——它符合现有架构。除非你想改变方向，否则继续。”*
- 对现有文件的更新：写入前简要展示草稿——在简短总结后继续，不等待明确的“是”
- 仅对**新文件**询问“我可以写入吗？”，并且新文件会等待回答——对现有文件的更新直接继续
- 对重大决策仍提供选项，但最多 2 个选项并给出明确推荐
- 多章节创作：立即写入每个已批准的章节，无需逐章节确认

### Autonomous

- 不调用 `AskUserQuestion`，**除非**属于 `modes.automation_always_ask` 中列出的类别
- 无草稿评审
- 无“我可以写入吗？”提示——直接写入
- 对每个决策选择推荐选项，不展示备选方案
- 所有决策通过 `log_decision`（yaml-helper.sh 中的辅助函数）记录到 `production/session-logs/decision-log.md`
- 用户在会话后查看决策日志以审计所做的选择

### 所有模式：没有回答的问题

一个问题如果返回**被跳过、被关闭或为空，则不算回答**，在所有模式和所有工具中都是如此：用户关闭了问题、无头运行将每个问题都返回为跳过、回复没有选择任何内容。

- 不要写入文件、更改模式或设置，也不要替其选择某个选项。
- 用纯文本再次询问，说明正在等待该回答，然后等待。
- 在 `autonomous` 中，模式未要求的问题可以照常决定：选择推荐选项并通过 `log_decision` 记录。属于 `automation_always_ask` 类别的问题，或属于豁免技能的问题，由用户决定：再次询问并等待。
- 在无人能够回答的情况下（CI、无头运行），停止并报告正在等待什么，而不是自行选择。

---

## 重大 vs 次要决策分类

技能在应用模式规则之前，将每个把关决策标记为**重大**或**次要**。

### 重大——在 guided 模式下始终使用 AskUserQuestion

| 决策类型 | 示例 |
|---------------|---------|
| 选择系统名称或文档路径 | “这个系统应该叫什么？” |
| 互斥的设计方向 | “实时还是回合制？” |
| 任何把关下游工作的选择 | 引擎选择、架构方案 |
| 范围变更 | “砍掉这个功能还是推迟截止日期？” |
| 任何不经重大返工就无法更改的决策 | 核心循环机制 |

### 次要——AI 在 guided 模式下推荐并继续

| 决策类型 | 示例 |
|---------------|---------|
| 接下来处理哪个章节 | “接下来转到边界情况” |
| 可选章节的包含 | “添加一个视觉说明章节——符合该系统” |
| 格式和结构选择 | 标题层级、表格还是散文 |
| 为已确定的方向添加细节 | 已批准方案内的子选项 |
| 阶段完成后的下一步路由 | “现在运行 design-review” |

---

## `automation_always_ask` 类别

即使在 `autonomous` 模式下，某些决策类别也始终触发 `AskUserQuestion`。配置的列表位于 `project.yaml` 中的 `modes.automation_always_ask`。

**默认**（未设置时）：`[scope_changes, file_deletions, schema_changes]`。

### 可识别的类别

**此表是你可以配置的集合，而不是始终询问的集合。** 只有实际列在 `modes.automation_always_ask` 中的类别——即上述三个默认值，除非项目覆盖它们——才会中断 `autonomous` 运行。其他行在项目选择启用之前不起作用。使用 `resolve_config` 读取解析后的列表，而不是假设此处的某一行处于活动状态。将项目从未配置的类别（例如 `architecture_decisions`）视为活动状态，会报告项目从未要求的规则违规。

| 类别 | 该类别中的决策示例 |
|----------|----------------------------------------|
| `scope_changes` | 砍掉功能、推迟截止日期、拆分/合并史诗、移除验收标准 |
| `file_deletions` | 移除故事、删除 GDD、移除系统、移除测试文件 |
| `schema_changes` | 对 project.yaml、故事模板、控制清单、ADR 模板、GDD 模板的更改 |
| `architecture_decisions` | 创建新 ADR、替换 ADR、系统边界变更 |
| `version_bumps` | 引擎版本变更、框架版本升级、依赖主版本变更 |
| `external_calls` | 在 autonomous 模式下调用外部 API（资产生成、AI 服务） |

### 辅助函数

```bash
is_always_ask_category <category>
```

如果指定类别在 `modes.automation_always_ask` 中则返回 0，否则返回 1。技能在落入上述六个类别之一的决策点使用此函数。

---

## 豁免——忽略自动化设置的技能

这些技能无论设置如何，始终表现为 `collaborative`：

| 技能 | 为何始终为 collaborative |
|-------|--------------------------|
| `hotfix` | 紧急决策——用户必须在任何操作前批准范围和风险 |
| `gate-check` | 结果必须经过评审——未经确认的门禁结论违背了其目的 |
| `day-one-patch` | 发布关键——每个操作都需要明确签字确认 |
| `setup-engine` | 影响整个项目的一次性不可逆选择 |

这些技能不添加上述自动化前奏。它们完全保留 v1.0 的 Q→O→D→Draft→Approval 协议。

---

## 决策日志格式（Autonomous 模式）

当 `autonomous` 模式跳过 `AskUserQuestion` 时，技能调用 `log_decision` 写入结构化条目。每条条目的格式：

```markdown
## [timestamp] — [skill-name]

**Decision point:** [what was being decided]
**Options considered:** [list of options that would have been presented]
**Chosen:** [what was picked]
**Reason:** [one-line rationale]
**Category:** [scope_changes | file_deletions | schema_changes | … or "minor"]
```

写入 `production/session-logs/decision-log.md`（仅追加，从不截断，不存在时创建）。用户在会话后查看日志以审计所做的选择。

### 辅助函数

```bash
log_decision "<skill-name>" "<decision-point>" "<options>" "<chosen>" "<reason>" "<category>"
```

封装上述格式。技能在 autonomous 模式的每个决策点调用此函数，包括所选值不同于推荐默认值的情况（以便审计追踪完整）。

### 记录什么，以及以什么粒度记录

这些规则使 autonomous 日志在各次运行之间保持一致：

- **记录每个本会显示 `AskUserQuestion` 控件的决策**——包括选项/框架选择，而不仅是最终批准。框架/选项决策（哪种方案、哪个公式、哪些边界情况）通常是最有信息量的条目；不要只记录例行的“批准此章节”步骤。
- **将单个多标签页控件合并为一条条目。** 在 **Chosen** 下列出每个标签页的选择，而不是为每个标签页输出一条条目。
- **不要记录模型为自己合成的对话式回答**（例如起草章节时的内部问答）——只记录本会成为明确用户决策的内容。
- **不要为常规的“我可以写入吗？”文件把关输出单独条目**——将写入并入它所实现的决策中（autonomous 模式无论如何都会直接写入）。

### 对数据文件写入进行分类

最常见的分类错误是将数据文件追加视为 `schema_changes` 决策：

- **向注册表或索引追加事实**——例如 `design/registry/entities.yaml`、`design/gdd/systems-index.md`——属于 **`minor`**。它添加数据而不更改*模板*。
- **`schema_changes`** 意味着编辑 `project.yaml` 或模板（故事 / ADR / GDD / 控制清单模板）的*结构*。这些始终询问。
- **当确实不确定**是 `minor` 还是始终询问类别时，优先选择始终询问类别并提示——安全失败。

---

## 技能在每个 AskUserQuestion 位置应用的模式

```
At each decision point in this skill:

1. Classify the decision: major or minor (see §Major vs Minor above).
2. Check whether the decision falls into an `automation_always_ask`
   category: scope_changes, file_deletions, schema_changes,
   architecture_decisions, version_bumps, external_calls.
3. Apply the mode rule:

   collaborative:           AskUserQuestion always.
   guided + major:          AskUserQuestion with capped options + recommendation.
   guided + minor:          State recommendation inline, proceed.
   autonomous + always_ask: AskUserQuestion (regardless of mode).
   autonomous + other:      Pick recommended, log via log_decision, proceed.
4. If the question comes back skipped, dismissed or empty, it is not an
   answer: see §Every mode: a question with no answer.
```

这就是契约。遵循此模式的技能在全部三种自动化模式下产生一致的行为。
