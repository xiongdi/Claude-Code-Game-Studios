---
name: adopt
description: "Brownfield audit — do existing artifacts actually work? Numbered migration plan. Unlike /project-stage-detect, checks compliance not existence."
argument-hint: "[focus: full | gdds | adrs | stories | infra]"
user-invocable: true
allowed-tools: Read, Glob, Grep, Write, AskUserQuestion, Bash(bash "*/.claude/skills/adopt/../../hooks/yaml-helper.sh" resolve_config *), Bash(bash .claude/scripts/gdd-structure-check.sh *), Bash(bash .claude/scripts/migrate-v1-config.sh --dry-run*)
model: sonnet
---

!`bash "${CLAUDE_SKILL_DIR}/../../hooks/yaml-helper.sh" resolve_config --keys review_mode,automation,automation_always_ask,workflow`

以上为解析结果——请按原样使用。`/adopt` 在报告和写入迁移状态时，还会直接检查 `project.yaml` 和旧版配置文件；这种原始检查是有意为之的，与上面解析出的值相互独立。

# Adopt — 棕地模板采用

此技能会审计现有项目的产物是否符合模板技能流水线的**格式合规性**，然后生成一份按优先级排序的迁移计划。

**这不是 `/project-stage-detect`。**
`/project-stage-detect` 回答的是：*存在什么？*
`/adopt` 回答的是：*现有的东西能否真正与模板的技能配合工作？*

一个项目可以拥有 GDD、ADR 和故事——但如果这些产物的内部格式不正确，所有对格式敏感的技能仍会静默失败或产生错误结果。

**输出：** `docs/adoption-plan-[date].md` —— 一份持久、可核查的迁移计划。

**参数模式：**

**审计模式：** `$ARGUMENTS`（留空 = `full`）

- **无参数 / `full`**：完整审计——所有产物类型
- **`gdds`**：仅 GDD 格式合规性
- **`adrs`**：仅 ADR 格式合规性
- **`stories`**：仅故事格式合规性
- **`infra`**：仅基础设施产物缺口（registry、manifest、sprint-status、stage.txt）

---

**自动化模式**：解析 `modes.automation`（`project.local.yaml` → `project.yaml` → 默认 `collaborative`）。每次 `AskUserQuestion` 调用都遵循 `.claude/docs/automation-modes.md`（collaborative 始终询问 · guided 仅重大事项询问 · autonomous 记录并继续；`automation_always_ask` 类别始终提示）。

**`workflow`**（依据 `.claude/docs/workflow-modes.md`）。它限定第 2 阶段审计和第 3 阶段严重程度：`full` 以完整结构审计所有文档类型；`standard` 仅审计必需的文档/章节（可选章节仅供参考，不算缺口）；`minimal` 是对 `design/game-brief.md` 的格式检查——不要求 GDD/ADR/UX。详见第 2 阶段。

## 第 1 阶段：检测项目状态

**立即阅读 `references/1-detect.md` 并遵循其中的步骤**——本阶段的步骤在该文件中，而不在此处。如果对话在本阶段被压缩或恢复，请重新阅读该文件。

## 第 2 阶段：格式审计

**立即阅读 `references/2-format-audit.md` 并遵循其中的步骤**——本阶段的步骤在该文件中，而不在此处。如果对话在本阶段被压缩或恢复，请重新阅读该文件。

## 第 3 阶段：对缺口进行分类和排序

**立即阅读 `references/3-classify.md` 并遵循其中的步骤**——本阶段的步骤在该文件中，而不在此处。如果对话在本阶段被压缩或恢复，请重新阅读该文件。

## 第 4 阶段：构建迁移计划

**立即阅读 `references/4-migration-plan.md` 并遵循其中的步骤**——本阶段的步骤在该文件中，而不在此处。如果对话在本阶段被压缩或恢复，请重新阅读该文件。

## 第 5 阶段：展示摘要并询问是否写入

**立即阅读 `references/5-summary.md` 并遵循其中的步骤**——本阶段的步骤在该文件中，而不在此处。如果对话在本阶段被压缩或恢复，请重新阅读该文件。

## 第 6 阶段：写入采用计划

**立即阅读 `references/6-write.md` 并遵循其中的步骤**——本阶段的步骤在该文件中，而不在此处。如果对话在本阶段被压缩或恢复，请重新阅读该文件。

## 第 7 阶段：提供首个行动

**立即阅读 `references/7-first-action.md` 并遵循其中的步骤**——本阶段的步骤在该文件中，而不在此处。如果对话在本阶段被压缩或恢复，请重新阅读该文件。

## 协作协议

**适用于 `collaborative` 模式（默认）。** 对于 `guided` 和 `autonomous` 模式，请参阅 `.claude/docs/automation-modes.md`——以下规则描述的是 collaborative 模式的要求，而非普遍行为。

1. **静默阅读**——在展示任何内容之前完成完整审计
2. **先展示摘要**——让用户在询问是否写入之前先看到范围
3. **写入前先询问**——在创建采用计划文件之前始终确认
4. **提供建议，而非强制**——该计划仅供参考；由用户决定修复什么以及何时修复
5. **一次一个行动**——在交付计划后，提供一个具体的下一步，而不是同时列出六件要做的事
6. **绝不重新生成现有产物**——只填补现有内容中的缺口；不要重写已有内容的 GDD、ADR 或故事
