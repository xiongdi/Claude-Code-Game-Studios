---
name: create-architecture
description: "Author the architecture blueprint before code is written. Validates decisions against the pinned engine, flags knowledge gaps."
argument-hint: "[focus-area: full | layers | data-flow | api-boundaries | adr-audit] [--review full|lean|solo]"
user-invocable: true
allowed-tools: Read, Glob, Grep, Write, Edit, AskUserQuestion, Agent, Bash(bash "*/.claude/skills/create-architecture/../../hooks/yaml-helper.sh" resolve_config *), Bash(bash .claude/scripts/registry.sh *)
model: sonnet
---

!`bash "${CLAUDE_SKILL_DIR}/../../hooks/yaml-helper.sh" resolve_config --keys review_mode,automation,workflow,docs.density`

以上已解析——按原样使用；`--review` 会覆盖 `review_mode`。若无输出块 →
使用 `.claude/docs/config-resolution.md` 中的默认值。

# 创建架构

此技能生成 `docs/architecture/architecture.md`——即主架构文档，它将所有已批准的 GDD 转化为具体的技术蓝图。它位于设计与实现之间，必须在冲刺规划开始之前存在。

**与 `/architecture-decision` 不同**：ADR 记录单个点决策。此技能创建为 ADR 提供上下文的整体系统蓝图。

完整的检查模式见 `.claude/docs/director-gates.md`。各个门禁定义位于 `.claude/docs/director-gates/[gate-id].md`——被生成的代理会读取自己的门禁文件；不要在父会话中读取它。

每次 `AskUserQuestion` 调用都遵循 `.claude/docs/automation-modes.md`
（协作模式始终询问 · 引导模式仅询问重大事项 · 自主模式记录并继续；
`automation_always_ask` 类别始终提示）。

**`docs.density`**——它控制每个小节的*深度*，而 `workflow` 控制哪些小节存在。`modes.rigor` 会同时设置两者；若要单独调整深度，请显式设置 `docs.density`：`terse`（默认，通过 `rigor: minimal`）= 分层图 + 决策要点，不写长篇论述；`balanced` = 图表 + 对分层选择的段落说明（`rigor: standard`）；`thorough` = 完整散文，包含每层的理由、权衡和考虑过的替代方案。对你撰写的每个小节都应用它。

**`workflow`**（见 `.claude/docs/workflow-modes.md`）：
- `full`——完整架构：所有分层、模块归属、数据流、API 边界、完整 ADR 审计。
- `standard`——简化版：仅系统分层图 + 关键 ADR 列表。
- `minimal`——非必需。仍可自愿运行。

**参数模式：**
- **无参数 / `full`**：完整引导式走查——从头到尾涵盖所有小节
- **`layers`**：仅关注系统分层图
- **`data-flow`**：仅关注模块之间的数据流
- **`api-boundaries`**：仅关注 API 边界定义
- **`adr-audit`**：仅审计现有 ADR 的引擎兼容性缺口

---

## 阶段 0：加载所有上下文

**现在读取 `references/0-load-context.md` 并遵循它**——此阶段的步骤在该文件中，不在此处。如果对话在此阶段被压缩或恢复，请再次读取它。

## 阶段 1：系统分层映射

**现在读取 `references/1-layers.md` 并遵循它**——此阶段的步骤在该文件中，不在此处。如果对话在此阶段被压缩或恢复，请再次读取它。

## 阶段 2：模块归属图

**现在读取 `references/2-module-ownership.md` 并遵循它**——此阶段的步骤在该文件中，不在此处。如果对话在此阶段被压缩或恢复，请再次读取它。

## 阶段 3：数据流

**现在读取 `references/3-data-flow.md` 并遵循它**——此阶段的步骤在该文件中，不在此处。如果对话在此阶段被压缩或恢复，请再次读取它。

## 阶段 4：API 边界

**现在读取 `references/4-api-boundaries.md` 并遵循它**——此阶段的步骤在该文件中，不在此处。如果对话在此阶段被压缩或恢复，请再次读取它。

## 阶段 5：ADR 审计 + 可追溯性检查

**现在读取 `references/5-adr-audit.md` 并遵循它**——此阶段的步骤在该文件中，不在此处。如果对话在此阶段被压缩或恢复，请再次读取它。

## 阶段 6：缺失 ADR 列表

**现在读取 `references/6-missing-adrs.md` 并遵循它**——此阶段的步骤在该文件中，不在此处。如果对话在此阶段被压缩或恢复，请再次读取它。

## 阶段 7：编写主架构文档

**现在读取 `references/7-write.md` 并遵循它**——此阶段的步骤在该文件中，不在此处。如果对话在此阶段被压缩或恢复，请再次读取它。

## 阶段 8：交接

**现在读取 `references/8-handoff.md` 并遵循它**——此阶段的步骤在该文件中，不在此处。如果对话在此阶段被压缩或恢复，请再次读取它。

## 协作协议

**适用于 `collaborative` 模式（默认）。** 对于 `guided` 和
`autonomous` 模式，见 `.claude/docs/automation-modes.md`——以下规则描述的是协作模式的要求，而非通用行为。

此技能在每个阶段都遵循协作设计原则：

1. **静默加载上下文**——不要叙述文件读取过程
2. **呈现发现**——展示知识缺口清单和分层提案
3. **先询问再决定**——为每个架构选择呈现选项
4. **先起草再批准**——在请求写入之前，先内联展示内容。
   绝不要对用户尚未看过的小节请求批准。
5. **使用 `AskUserQuestion` 进行写入批准**——纯文本的“可以吗？”是不够的。
   使用带标签选项 [A]/[B]/[C] 的结构化工具（立即写入 /
   先展示完整草稿 / 暂不）。对于多文件变更集，列出每个文件
   及其变更内容，然后一次性分组询问——而不是对每个文件分别进行纯文本询问。
6. **每个小节都批准后，一次性写入**——文档在阶段 7 一次性写入；
   阶段 7b 的步骤 4 仅在其自身询问之后更新其文档状态。随着推进，将每个已批准小节的决策记录到
   `production/session-state/active.md` 中，这样即使崩溃也不会丢失任何决策。
   阶段 7b 强制要求的修订也以相同方式写入——在其重新起草的小节获得批准后一次性写入——而更新（阶段 0e）只写入它选中的小节。

绝不在没有用户输入的情况下做出有约束力的架构决策。如果用户
不确定，在请他们决定之前，先呈现 2-4 个选项及其优缺点。

---

## 推荐的后续步骤

- 对阶段 6 中列出的每个必需 ADR 运行 `/architecture-decision [title]`——先处理基础层 ADR
- 运行 `/architecture-review`——从刚编写的 ADR 引导生成需求可追溯性矩阵和 TR 注册表，并为每个临时 TR-ID 分配其永久 ID。在预生产门禁之前必需。
- 运行 `/test-setup` 以搭建 `tests/unit/`、`tests/integration/`、CI 工作流和一个示例测试（门禁检查必需）
- 运行 `/ux-design` 以初始化 `design/ux/interaction-patterns.md` 和 `design/accessibility-requirements.md`（门禁检查必需）
- 在编写完必需的 ADR 后运行 `/create-control-manifest`，以生成分层规则清单
- 当所有必需的 ADR、`/test-setup` 和 `/ux-design` 都完成后，运行 `/gate-check pre-production`
