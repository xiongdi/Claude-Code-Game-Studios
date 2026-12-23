---
name: qa-plan
description: "QA test plan for a sprint — classifies stories by Logic/Integration/Visual/UI, covers automated tests, manual cases, smoke scope."
argument-hint: "[sprint | feature: system-name | story: path]"
user-invocable: true
allowed-tools: Read, Glob, Grep, Write, Edit, AskUserQuestion, Bash(bash "*/.claude/skills/qa-plan/../../hooks/yaml-helper.sh" resolve_config *)
model: sonnet
---

!`bash "${CLAUDE_SKILL_DIR}/../../hooks/yaml-helper.sh" resolve_config --keys automation,workflow,qa.level,system_overrides`

以上为解析结果——按原样使用。若无输出块 → 使用
`.claude/docs/config-resolution.md` 中的默认值。


# QA 计划

本技能为冲刺、功能或单个故事生成结构化的 QA 计划。它读取所有范围内的故事文件及其引用的 GDD，按测试类型对每个故事进行分类，并生成一份计划，明确告诉开发者哪些需要自动化、哪些需要手动验证、冒烟测试范围是什么，以及何时需要引入试玩测试者。

在冲刺开始前运行本技能，以便团队提前了解需要哪些测试工作。在实现之后才写的测试计划是事后复盘，而不是计划。

**输出：** `production/qa/qa-plan-[sprint-slug]-[date].md`

---

每次 `AskUserQuestion` 调用都遵循 `.claude/docs/automation-modes.md`
（协作模式始终询问 · 引导模式仅重大事项询问 · 自主模式记录并继续；
`automation_always_ask` 类别始终提示）。

**工作流层级**：在读取每个 GDD 时按其所属系统解析（依据
`.claude/docs/workflow-modes.md`）：若该块列出了
`workflow_overrides.system_overrides.<system>`，则使用它，否则使用项目值。它决定了测试计划从多少个 GDD 章节中提取内容——见阶段 2。

**`qa.level`**：在 `minimal` 下，只生成最小冒烟计划——去掉需要自动化测试的行和测试文件 DoD；在 `standard` 下，按故事类型生成完整计划；在 `full` 下，还要添加按系统的覆盖率目标。它与 `workflow`（决定提取多少个 GDD 章节）是相互独立的维度。任何级别都不会去掉 Visual/Feel 和 UI 截图行——在 `minimal` 下测试可以豁免，但外观不能豁免（`.claude/docs/coding-standards.md`）。

## 阶段 1：解析范围

**参数：** `$ARGUMENTS`（为空 = 通过 AskUserQuestion 询问用户）

根据参数确定范围：

- **`sprint`** —— 读取 `production/sprints/` 中最近的文件，提取其中引用的每个故事文件路径。如果 `production/sprint-status.yaml` 存在，则将其作为主要故事列表，并回退到冲刺计划获取故事元数据。
- **`feature: [system-name]`** —— glob `production/epics/*/story-*.md`，筛选出文件路径或标题包含该系统名称的故事。同时检查该系统目录下的史诗索引文件（`EPIC.md`）。
- **`story: [path]`** —— 验证该路径存在并加载该单个文件。
- **无参数** —— 使用 `AskUserQuestion`：
  - "本次 QA 计划的范围是什么？"
  - 选项："当前冲刺"、"特定功能（输入系统名称）"、
    "特定故事（输入路径）"、"完整史诗"

解析范围后，报告："正在为 [scope] 中的 [N] 个故事构建 QA 计划。"

如果引用了某个故事文件路径但文件不存在，将其标记为 MISSING 并继续处理其余故事。不要因为一个缺失文件而使整个计划失败。

> **如果解析出的范围包含零个故事，停止——不要构建计划。**
> 报告 `NOT ASSESSED — no stories in scope`，说明搜索了哪个范围以及哪个路径为空，并给出指引：
> - `production/sprints/` 中没有文件 → "未找到冲刺计划。运行 `/sprint-plan new`。"
>   在 `workflow: minimal` 下按设计没有冲刺——改为指引到
>   `/qa-plan feature: [epic-slug]` 或 `/qa-plan story: [path]`。
> - 冲刺计划存在但未引用任何故事 → "冲刺计划 `[path]` 未列出任何故事。运行 `/create-stories [epic-slug]`。"
> - `feature:`/`story:` 范围未匹配到任何内容 → 指出返回为空的 glob。
>
> **N=0 守卫是强制性的。** 没有它，空范围会报告 "正在为 0 个故事构建 QA
> 计划" 并继续进入阶段 4，生成一个表格为空的计划文档——而**零个故事的 QA 计划看起来与已完成的
> QA 计划完全一样。** 本技能是移交手动 QA 的关卡，因此这里的假通过会基于一份什么都没测试的计划把构建送去 QA。
>
> 本块顶部的规则仍然成立：多个文件中缺失一个文件是 MISSING 并继续。这里讨论的是另一种情况，即根本没有"多个"。

---

## 阶段 2：加载输入

先确定分母——glob 范围内的故事文件并计数 **N**——然后用**针对性的章节 grep，而不是完整读取每个故事**来收集以下字段。QA 计划需要每个故事的类型和验收标准；它不需要实现说明、范围外边界或 ADR 理由，而为了两个章节完整读取 N 个故事正是本阶段成本所在：

```
Grep pattern="^## Acceptance Criteria" glob="production/epics/**/story-*.md" output_mode="content" -A 15
Grep pattern="^> \*\*(Type|Status|Estimate)\*\*" glob="production/epics/**/story-*.md" output_mode="content"
Grep pattern="^## (Context|Dependencies)" glob="production/epics/**/story-*.md" output_mode="content" -A 8
```

（在 `sprint` 模式下，将 glob 限定为冲刺计划中的故事路径。）从中获取：

- **故事标题**和故事 ID —— 来自文件名和路径；完全无需读取
- **Story Type** 字段 —— 来自头部 grep（例如 `Type: Logic`）
- **验收标准** —— 完整的编号/项目符号列表，来自第一个 grep
- **GDD / ADR 引用**和**依赖** —— 来自 `## Context` grep
- **估算** —— 来自头部 grep（若存在）
- **实现文件**和**引擎说明** —— 仅对测试计划确实依赖它们的故事才需要；完整读取这些单个故事

**绝不要把缺失的章节当作缺失的故事。** 如果某个故事没有匹配到 `## Acceptance Criteria`，完整读取该故事并说明——一个没有可测试标准的故事本身就是一项 QA 发现，而不是要跳过的故事。

读取故事后，一次性加载支持性上下文（不是每个故事都加载）：

- `design/gdd/systems-index.md` —— 了解系统优先级以及哪些 GDD 已批准
- 对于所有故事中引用的每个唯一 GDD：按该系统的工作流层级（上文已解析）提取测试材料——在 `full` 下，提取全部 8 个章节；在 `standard` 下，提取所需章节中与测试相关的子集（**Acceptance Criteria** 和 **Edge Cases** 始终提取，另外对任何定义数值规则的系统提取 **Formulas**）；在 `minimal` 下，**仅提取 Acceptance Criteria**。不要加载完整的 GDD 文本。用 Grep 工具查找章节标题（pattern `^#`，content 模式），并用 offset 和 limit 读取这些范围。这些章节包含可测试的需求、需要验证的数学计算，以及测试必须覆盖的边界条件。如果缺少 Edge Cases 章节（或在 minimal 下不预期存在），按 GDD 注明："未找到 Edge Cases 章节——边界情况覆盖将仅从验收标准推断。"
- `docs/architecture/control-manifest.md` —— 扫描自动化测试应防范的禁止模式（如果文件存在）

如果故事中未引用任何 GDD，将其记为缺口但不要阻塞计划。该故事将仅使用验收标准进行分类。

---

## 阶段 3：对每个故事分类

为每个故事指定一个 Story Type：

- **如果故事头部已有 `Type:` 字段**：按原样接受。不要重新分类或对照下表验证——Type 由 lead-programmer 在创建故事时设定，具有权威性。按原样记录。
- **如果缺少 `Type:` 字段**：使用下表从验收标准推断类型，并在报告中注明该类型是推断的（而非声明的）。将此标记为缺口——故事应在实现开始前明确声明其 Type。

| Story Type | 分类指标 |
|---|---|
| **Logic** | 验收标准涉及计算、公式、数值阈值、状态转换、AI 决策、数据验证、增益/减益叠加、经济交易，或任何可测试的计算 |
| **Integration** | 标准涉及两个或多个系统交互、信号或事件跨系统边界传播、存档/读档往返、网络同步或持久化 |
| **Visual/Feel** | 标准涉及动画行为、VFX、着色器输出、"感觉响应灵敏"、感知时序、屏幕震动、粒子效果、音频同步或视觉反馈质量 |
| **UI** | 标准涉及菜单、HUD 元素、按钮、界面、对话框、物品栏面板、工具提示，或任何面向玩家的界面元素 |
| **Config/Data** | 变更仅限于平衡调优值、数据文件或配置——不涉及新的代码逻辑 |

**混合故事**（例如同时添加公式和 UI 显示的故事）：
根据哪些验收标准承载最高的实现风险来指定主要类型，并注明次要类型。Logic+Integration 或 Visual+UI 组合最为常见。

对所有故事分类后，在进入阶段 4 之前，在对话中生成分类汇总表。这使用户能够了解测试将如何分配。

---

## 阶段 4：生成测试计划

组装完整的 QA 计划文档。使用以下结构：

````markdown
# QA 计划：[Sprint/Feature Name]
**日期**：[date]
**生成者**：/qa-plan
**范围**：[N stories across [N systems]]
**引擎**：[engine name — `engine.name` from project.yaml if present and non-empty, else the Engine field from .claude/docs/technical-preferences.md, else "Not configured"]
**冲刺文件**：[path to sprint plan if applicable]

---

## 测试汇总

| 故事 | 类型 | 需要自动化测试 | 需要手动验证 |
|-------|------|------------------------|------------------------------|
| [story title] | Logic | 单元测试 — `tests/unit/[system]/` | 无 |
| [story title] | Integration | 集成测试 — `tests/integration/[system]/` | 冒烟检查 |
| [story title] | Visual/Feel | 无（不可自动化） | 截图 + 负责人签字 |
| [story title] | UI | 无（由其截图验证） | 保留每个涉及界面的截图 |
| [story title] | Config/Data | 数据验证测试 | 游戏内数值抽查 |

---

## 需要的自动化测试

*（在 `qa.level: minimal` 下，省略整个章节并将测试汇总的
"需要自动化测试"列留空——那里不要求自动化测试；仅列出手动/冒烟验证。）*

### [Story Title] — [Type]
**测试文件路径**：`tests/[unit|integration]/[system]/[story-slug]_test.[ext]`
**测试内容**：
- [来自 GDD Formulas 章节的具体公式或规则]
- [每个命名的状态转换或决策分支]
- [每个应该或不应该发生的副作用]

**需要覆盖的边界情况**：
- 零/最小输入值（例如 0 伤害、空物品栏）
- 最大/边界输入值（例如最高等级、属性上限）
- 无效或空输入（例如缺少目标、已死亡实体）
- [GDD Edge Cases 章节中明确指出的任何边界情况]

**预计测试数量**：约 [N] 个单元测试

[如果该故事未找到 GDD 公式引用，注明：]
*在引用的 GDD 中未找到公式——测试用例必须直接从验收标准推导。编写测试前请检查 GDD Formulas 章节。*

---

## 手动 QA 检查清单

### [Story Title] — [Type]
**验证方式**：[截图 + 设计师签字 | 试玩会话 |
手动逐步检查 | 与参考录像对比]
**谁必须签字**：[designer / lead-programmer / qa-lead / art-director]
**需要采集的证据**：[X 的截图 | Y 的视频片段 | 书面试玩
笔记 | 并排对比]

检查清单：
- [ ] [具体的可观察条件——具体且可证伪]
- [ ] [另一个条件]
- [ ] [将每条验收标准转化为手动检查项]

*如果任何标准使用主观语言（"感觉"、"看起来"、"似乎"），必须
补充具体的基准或试玩协议说明。*

---

## 冒烟测试范围

本次冲刺在任何 QA 移交之前需要验证的关键路径：

1. 游戏启动到主菜单且不崩溃
2. 可以开始新游戏 / 新会话
3. [本次冲刺引入或更改的主要机制]
4. [因本次冲刺的更改而有回归风险的任何系统]
5. 存档 / 读档循环完成且无数据丢失（如果存在存档系统）
6. 在目标硬件上性能在预算内（无新的帧尖峰）

*冒烟测试由开发者通过 `/smoke-check` 验证。运行该技能时请参考此
列表。*

---

## 试玩要求

| 故事 | 试玩目标 | 最少会话数 | 目标玩家类型 |
|-------|--------------|--------------|-------------------|
| [story] | [会话必须回答什么问题？] | [N] | [新玩家 / 有经验玩家] |

**签字要求**：试玩笔记必须使用 `/playtest-report` 写入
`production/qa/playtests/`（注明故事名称），并由
[designer / qa-lead] 审核，之后故事才能标记为 COMPLETE。

如果没有故事需要试玩验证：*本次冲刺不需要试玩会话。*

---

## 完成定义——本次冲刺

当以下所有条件均为真时，故事才算 DONE（在 `qa.level: minimal` 下，去掉
下面的测试文件和冒烟行——那里测试豁免；截图和签字行在每个级别都保留，因为外观不能豁免）：

- [ ] 所有验收标准已验证——通过自动化测试结果或记录在案的手动
      证据（截图、视频或带签字的试玩笔记）
- [ ] 所有 Logic 和 Integration 故事的测试文件存在于指定路径 *(qa.level standard/full)*
- [ ] 所有 Visual/Feel 和 UI 故事在 `production/qa/evidence/` 中保留每个涉及界面的截图 *(every qa.level)*
- [ ] 所有 Visual/Feel 故事在 `production/qa/evidence/[story-slug]-evidence.md` 有已签字的证据文档 *(every qa.level)*
- [ ] 冒烟检查通过（在 QA 移交前运行 `/smoke-check sprint`） *(qa.level standard/full)*
- [ ] 未引入回归
- [ ] 代码已审查（通过 `/code-review` 或记录在案的同行评审）
- [ ] 故事文件更新为 `Status: Complete`（通过 `/story-done`）
````

生成内容时，使用阶段 2 中提取的实际故事标题、GDD 公式文本和验收标准。不要使用占位文本——每个测试条目都应反映这些特定故事的真实需求。

---

## 阶段 5：写入输出

在对话中显示完整计划（如果计划非常长则显示摘要），然后使用 `AskUserQuestion` 一起提出两个问题：

```
question: "Ready to write the QA plan. Choose output options:"
multiSelect: true
options:
  - "Write QA plan to production/qa/qa-plan-[sprint-slug]-[date].md"
  - "Also back-fill test case specs into each story file's ## QA Test Cases section (Recommended — enables /dev-story and /code-review traceability)"
```

如果选择了"写入 QA 计划"：按生成的原样写入计划文件——不要截断。

如果选择了"同时回填故事文件"：对于范围内的每个 Logic 和 Integration 故事，编辑其路径下的故事文件。找到 `## QA Test Cases` 章节，并用阶段 4 中为该故事生成的测试用例规格替换其内容。如果故事没有 `## QA Test Cases` 章节，则在 `## Test Evidence` 之前追加。对于 Visual/Feel 和 UI 故事，写入手动验证步骤而不是测试规格。

写入后：

"QA 计划已写入 `production/qa/qa-plan-[sprint-slug]-[date].md`。

后续步骤：
- 在冲刺实现开始前与团队分享此计划
- 所有冲刺故事实现完成后，运行 `/smoke-check sprint` 作为 QA 移交关卡——现在不要运行，仅在实现完成后
- 对于 Logic/Integration 故事，在标记故事完成前在列出的路径创建测试文件
  ——`/story-done` 会检查它们"

静默追加到 `production/session-state/active.md`（如果文件不存在则创建）：

```
<!-- QA-PLAN: [date] | System: [system/sprint identifier] | Plan written: production/qa/qa-plan-[identifier]-[date].md -->
```

以结论收尾：**COMPLETE** —— QA 计划已写入（或 **COMPLETE** —— QA 计划
已显示但未写入，如果写入被拒绝）。唯一其他结果是阶段 1 中的
`NOT ASSESSED — no stories in scope` 路径。

---

## 协作协议

**适用于 `collaborative` 模式（默认）。** 对于 `guided` 和
`autonomous` 模式，见 `.claude/docs/automation-modes.md`——以下规则描述的是协作模式的要求，而非通用行为。

- **未经询问绝不写入计划**——阶段 5 需要明确批准。
- **保守分类**：当故事在 Logic 和 Integration 之间模糊时，将其分类为 Integration——它同时需要单元测试和集成测试。
- **不要编造测试用例**超出验收标准和 GDD 公式所支持的范围。如果 GDD 中缺少公式，标记它而不是猜测。
- **试玩要求是建议性的**：对于边界性的 Visual/Feel 故事，由用户决定是否值得试玩。标记该情况；不要强制要求。
- 当未提供参数时，使用 `AskUserQuestion` 进行范围选择。
  保持所有其他阶段非交互——呈现发现，然后询问一次以批准写入。
