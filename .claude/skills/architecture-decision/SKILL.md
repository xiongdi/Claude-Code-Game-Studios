---
name: architecture-decision
description: "Create an ADR documenting a technical decision: context, alternatives considered, consequences."
argument-hint: "[title | retrofit <path> | accept <ADR-id>] [--review full|lean|solo]"
user-invocable: true
allowed-tools: Read, Glob, Grep, Write, Edit, Agent, AskUserQuestion, Bash(wc -c *), Bash(bash "*/.claude/skills/architecture-decision/../../hooks/yaml-helper.sh" resolve_config *), Bash(bash .claude/scripts/registry.sh *)
model: sonnet
---

!`bash "${CLAUDE_SKILL_DIR}/../../hooks/yaml-helper.sh" resolve_config --keys review_mode,automation,workflow,docs.density,team.size`

以上为解析结果——直接使用；`--review` 会覆盖 `review_mode`。若无输出块 →
使用 `.claude/docs/config-resolution.md` 中的默认值。

# 架构决策

当此技能被调用时：

## 0. 解析参数——检测 Retrofit / 验收模式

完整的检查模式见 `.claude/docs/director-gates.md`。各个门控的定义位于 `.claude/docs/director-gates/[gate-id].md`——由被派生的 agent 读取它自己的门控文件；不要在父会话中读取。

每次 `AskUserQuestion` 调用都遵循 `.claude/docs/automation-modes.md`
（collaborative 始终询问 · guided 仅重大事项询问 · autonomous 记录并继续；
`automation_always_ask` 类别始终提示）。

**`team.size`**：由哪些 agent 来验证此 ADR（与 review_mode/workflow 正交）。
- **`individual`**（默认）：`technical-director`（TD-ADR）+ 引擎专家。
- **`small`** 和 **`studio`**：同样是这两个。此技能在任何规模下都不会派生引擎
  子专家，也不会派生对抗性审查者。

**`docs.density`**——它控制 ADR 正文各节的*深度*，而不是骨架输出哪些节（那是固定的）。`modes.rigor` 会随 `workflow` 一起设定它；若要单独调整 ADR 的详略程度，请显式设置 `docs.density`：
`terse`（默认，经由 `rigor: minimal`）= 决策 + 备选方案以要点列出，每条一行理由；
`balanced` = 每节一段，附简要理由（`rigor: standard`）；`thorough` =
完整正文，在 Decision、Alternatives 和 Consequences 中给出权衡与详细论证。将其应用于正文各节；Engine Compatibility、ADR Dependencies 和 GDD Requirements 表格属于结构性内容，在任何密度下都保持完整。

**`workflow`**（见 `.claude/docs/workflow-modes.md`）：
- `full`——必需 ADR 清单上的所有 ADR 都必须完成。
- `standard`——仅关键 ADR（Foundation 层系统）。
- `minimal`——非必需。仍可自愿运行。

**如果参数以 `retrofit` 开头并后跟文件路径**

**立即读取 `references/0-retrofit.md` 并遵循它**——此阶段的步骤在该文件中，不在此处。如果对话在此阶段被压缩或恢复，请再次读取它。

**如果参数以 `accept` 开头并后跟 ADR id**

**立即读取 `references/0-accept.md` 并遵循它**——此阶段的步骤在该文件中，不在此处。如果对话在此阶段被压缩或恢复，请再次读取它。

如果不在 retrofit 或验收模式，则继续执行下面的步骤 1（常规 ADR 编写）。

**无参数保护**：如果未提供参数（标题为空），请在运行 Phase 0 之前询问：

> "你要记录的是什么技术决策？请提供一个简短的标题
> （例如 `event-system-architecture`、`physics-engine-choice`）。"

使用用户的回答作为标题，然后继续执行步骤 1。

---

## 1. 加载引擎上下文（始终最先执行）

**立即读取 `references/1-engine-context.md` 并遵循它**——此阶段的步骤在该文件中，不在此处。如果对话在此阶段被压缩或恢复，请再次读取它。

## 2. 确定下一个 ADR 编号

扫描 `docs/architecture/` 中现有的 ADR，找出下一个编号。

---

## 3. 收集上下文

**立即读取 `references/3-gather-context.md` 并遵循它**——此阶段的步骤在该文件中，不在此处。如果对话在此阶段被压缩或恢复，请再次读取它。

## 4. 协作式引导决策

**立即读取 `references/4-decide.md` 并遵循它**——此阶段的步骤在该文件中，不在此处。如果对话在此阶段被压缩或恢复，请再次读取它。

## 5. 生成 ADR

**立即读取 `references/5-generate.md` 并遵循它**——此阶段的步骤在该文件中，不在此处。如果对话在此阶段被压缩或恢复，请再次读取它。

## 6. 收尾与后续步骤

在 ADR 写入（并可选地更新注册表）之后，用 `AskUserQuestion` 收尾。

在生成控件之前：
1. 读取 `docs/architecture/architecture.md` 的 `## Required ADRs` 一节（按节读取），并列出 `docs/architecture/adr-*.md`：没有对应文件的必需 ADR 仍属未编写。如果没有 `architecture.md`，则查找 technical-preferences.md 或 systems-index.md 中被标记为前提条件的 ADR
2. 检查所有前置 ADR 现在是否都已编写。如果是，则加入一个"开始编写 GDD"选项。
3. 将所有剩余的优先 ADR 列为单独选项——而不只是接下来的一两个。

控件格式：
```
ADR-[NNNN] written and registry updated. What would you like to do next?
[1] Write [next-priority-adr-name] — [brief description from prerequisites list]
[2] Write [another-priority-adr] — [brief description]  (include ALL remaining ones)
[N] Start writing GDDs — run `/design-system [first-undesigned-system]` (only show if all prerequisite ADRs are written)
[N+1] Stop here for this session
```

如果没有剩余的优先 ADR，也没有未设计的 GDD 系统，则只提供"在此停止"，并建议在新会话中运行 `/architecture-review`。

**务必在收尾输出中包含以下固定提示（不要省略）：**

> 要对照你的 GDD 验证 ADR 覆盖情况，请打开一个**全新的 Claude Code 会话**
> 并运行 `/architecture-review`。
>
> **切勿在与 `/architecture-decision` 相同的会话中运行 `/architecture-review`。**
> 审查 agent 必须独立于编写上下文，才能给出无偏见的
> 评估。在此处运行会使审查失效。

**不要在此处解除故事的阻塞。** 此 ADR 处于 `Proposed` 状态——步骤 5 保证了这一点，而一个*等待此决策*而被阻塞的故事仍然在等待它。在编写时解除阻塞，会在守卫真正变得相关的时刻将其破坏：流水线看起来在流动，实际却建立在无人接受的决策之上。

相反，请告诉用户现在有什么在等待验收：

> "ADR-NNNN 已编写，状态为 `Proposed`。有 [N] 个故事仍处于 `Blocked`，等待它。
> 当决策确定后，运行 `/architecture-decision accept ADR-NNNN`——
> 正是这一步将它们转为 `Ready`。"

按路径列出被阻塞的故事，让保持 Proposed 状态的代价清晰可见。
（验收的后果在许多技能中被强制执行，而权威记录却只在少数几个技能中，因此两者之间的路径必须保持明确。）
