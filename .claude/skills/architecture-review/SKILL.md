---
name: architecture-review
description: "Traceability matrix mapping GDD requirements to ADRs. Finds gaps, cross-ADR conflicts, engine compatibility. PASS/CONCERNS/NOT ASSESSED/FAIL."
argument-hint: "[focus: full | coverage | consistency | engine | rtm | single-gdd path/to/gdd.md]"
user-invocable: true
allowed-tools: Read, Glob, Grep, Write, Edit, AskUserQuestion, Bash(bash "*/.claude/skills/architecture-review/../../hooks/yaml-helper.sh" resolve_config *), Bash(bash .claude/scripts/review-receipts.sh check *), Bash(bash .claude/scripts/review-receipts.sh hash *), Bash(bash .claude/scripts/adr-dep-graph.sh*), Bash(bash .claude/scripts/registry.sh validate*)
model: opus
---

!`bash "${CLAUDE_SKILL_DIR}/../../hooks/yaml-helper.sh" resolve_config --keys automation,workflow`

# 架构评审

架构评审用于验证完整的架构决策集合是否覆盖了所有游戏设计需求、内部是否一致，以及是否正确针对项目锁定的引擎版本。它是技术设置与预制作阶段之间的质量关卡。

**此技能不启动任何代理。** 第 5 阶段的引擎专家视角在此处运行，来自 `references/lens-engine.md`。

**参数模式：**
- **无参数 / `full`**：完整评审——所有阶段
- **`coverage`**：仅可追溯性——哪些 GDD 需求没有对应的 ADR
- **`consistency`**：仅跨 ADR 冲突检测
- **`engine`**：仅引擎兼容性审计
- **`single-gdd [path]`**：评审单个特定 GDD 的架构覆盖情况
- **`rtm`**：需求可追溯性矩阵——扩展标准矩阵以包含故事文件路径和测试文件路径；输出 `docs/architecture/requirements-traceability.md`，包含完整的 GDD 需求 → ADR → 故事 → 测试链路。在制作阶段当故事和测试已存在时使用。

---

每次 `AskUserQuestion` 调用都遵循 `.claude/docs/automation-modes.md`（协作模式始终询问 · 引导模式仅重大事项询问 · 自主模式记录并继续；`automation_always_ask` 类别始终提示）。

**`workflow`**（参见 `.claude/docs/workflow-modes.md`）：
- `full` — 覆盖所有 GDD 和所有 ADR 的完整可追溯性矩阵。
- `standard` — 缩减范围：仅架构文档 + 关键 ADR。
- `minimal` — 不适用（不需要架构文档）。

## 第 1 阶段：加载所有内容

**现在阅读 `references/1-load.md` 并遵循它**——本阶段的步骤在该文件中，不在此处。如果对话在本阶段期间被压缩或恢复，请重新阅读。

## 第 2 阶段：从每个 GDD 中提取技术需求

**现在阅读 `references/2-extract-requirements.md` 并遵循它**——本阶段的步骤在该文件中，不在此处。如果对话在本阶段期间被压缩或恢复，请重新阅读。

## 第 3 阶段：构建可追溯性矩阵

**现在阅读 `references/3-traceability.md` 并遵循它**——本阶段的步骤在该文件中，不在此处。如果对话在本阶段期间被压缩或恢复，请重新阅读。

## 第 4 阶段：跨 ADR 冲突检测

**现在阅读 `references/4-conflicts.md` 并遵循它**——本阶段的步骤在该文件中，不在此处。如果对话在本阶段期间被压缩或恢复，请重新阅读。

## 第 5 阶段：引擎兼容性交叉检查

**现在阅读 `references/5-engine.md` 并遵循它**——本阶段的步骤在该文件中，不在此处。如果对话在本阶段期间被压缩或恢复，请重新阅读。

## 第 6 阶段：架构文档覆盖情况

**现在阅读 `references/6-document-coverage.md` 并遵循它**——本阶段的步骤在该文件中，不在此处。如果对话在本阶段期间被压缩或恢复，请重新阅读。

## 第 7 阶段：输出评审报告

**现在阅读 `references/7-report.md` 并遵循它**——本阶段的步骤在该文件中，不在此处。如果对话在本阶段期间被压缩或恢复，请重新阅读。

## 第 8 阶段：写入并更新可追溯性索引

**现在阅读 `references/8-write.md` 并遵循它**——本阶段的步骤在该文件中，不在此处。如果对话在本阶段期间被压缩或恢复，请重新阅读。

## 第 9 阶段：交接

**现在阅读 `references/9-handoff.md` 并遵循它**——本阶段的步骤在该文件中，不在此处。如果对话在本阶段期间被压缩或恢复，请重新阅读。

## 错误恢复协议

**首先，验证产物。** 当某个阶段指定了它要写入的文件时，在将该阶段视为完成之前检查该路径是否存在——**一个指定的产物如果不在磁盘上，就是失败的阶段，无论回复读起来多么流畅。**

如果某个阶段被阻塞或无法完成：**立即将其暴露出来，不要越过它所阻塞的依赖继续推进，并且始终生成部分报告**（此处的重试范围 = 更少的 GDD / 单个系统）。完整流程：`.claude/docs/error-recovery-protocol.md`。

---

## 协作协议

**适用于 `collaborative` 模式（默认）。** 对于 `guided` 和 `autonomous` 模式，参见 `.claude/docs/automation-modes.md`——以下规则描述的是协作模式的要求，而非通用行为。

1. **静默阅读**——不要叙述每一次文件读取
2. **展示矩阵**——在任何写入批准之前展示完整的可追溯性矩阵；让用户看到当前状态
3. **不要猜测**——如果某个需求存在歧义，询问："[X] 是技术需求还是设计偏好？"
4. **先草稿后批准**——在请求批准之前，始终在对话中内联展示将要写入的内容（报告、更新后的 ADR 章节、systems-index 行）。绝不要请求写入用户尚未看到的内容。
5. **使用 `AskUserQuestion` 进行写入批准**——纯文本的"可以吗？"是不够的。使用带有标记选项 [A]/[B]/[C] 的结构化工具，以便用户可以在"立即写入"、"先展示完整草稿"和"暂不"之间选择。多文件变更集必须列出每个文件及其变更内容，然后用分组选项询问一次——而不是对每个文件分别提出纯文本问题。
6. **非阻塞**——结论是建议性的；即使用户面对 CONCERNS 甚至 FAIL 发现，也由用户决定是否继续
