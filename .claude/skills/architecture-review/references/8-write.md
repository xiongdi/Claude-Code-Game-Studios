# /architecture-review — 阶段 8：编写并更新可追溯性索引

> 属于 `/architecture-review` 的一部分。`SKILL.md` 说明了何时阅读本文件；它所解析的设置以及其后续标题下的规则在此同样适用。

## 阶段 8：编写并更新可追溯性索引

**本文件内容：**

- 回执最后采集
- RTM 输出（仅 rtm 模式）
- TR 注册表更新
- 反思日志更新
- 会话状态更新

使用 `AskUserQuestion` 请求写入批准：
- “评审完成。您希望写入哪些内容？”
  - [A] 写入全部三个文件 — 评审报告（`docs/architecture/architecture-review-[date].md`）、可追溯性索引（`docs/architecture/requirements-traceability.md`）、TR 注册表（`docs/architecture/tr-registry.yaml`）
  - [B] 仅写入评审报告 — `docs/architecture/architecture-review-[date].md`
  - [C] 暂时不写入任何内容 — 我需要先查看发现的问题

**一次 `single-gdd` 运行只考察一个系统**，因此在该模式下，[A] 会写入评审报告，以及另外两个文件中仅属于该系统的部分。请在选项中明确说明：“……更新 [system] 在可追溯性索引中的行及其 TR 注册表条目”。在 `requirements-traceability.md` 中，替换该系统的矩阵行并重新计算 Coverage Summary，同时保持其他系统的行不变。当索引尚不存在时，只写入报告和注册表，并说明完整评审会创建该索引。在 TR 注册表中，仅追加、更新和弃用该系统的条目：其他系统的 GDD 未被读取，因此绝不会提议弃用其条目。

当阶段 4 发现 🔴 冲突且 `docs/consistency-failures.md` 存在时，也要在选项 [A] 中指明该文件——“……并向 `docs/consistency-failures.md` 追加 [N] 条冲突条目”。只有 [A] 会向该文件追加（见反思日志更新）；[B] 只写入报告，不写其他内容。

### 回执最后采集

在 TR 注册表更新和 `consistency-failures.md` 条目写入之后，再编写评审报告，并在此时采集其回执行——绝不要使用阶段 7 草稿中的回执。这两个文件都是评审输入：在本次运行编辑它们之前采集的回执记录的是旧内容，而下一次运行会把本次运行自己的编辑读取为 `CHANGED`。

```
Bash: bash .claude/scripts/review-receipts.sh hash docs/architecture/adr-*.md design/gdd/*.md docs/architecture/tr-registry.yaml docs/architecture/architecture.md docs/engine-reference/[engine]/*.md docs/engine-reference/[engine]/modules/*.md project.yaml .claude/docs/technical-preferences.md docs/consistency-failures.md .claude/skills/architecture-review/SKILL.md .claude/skills/architecture-review/references/*.md
```

这与阶段 1a 检查所用的列表相同，`[engine]` 的填写方式也相同。不存在的可选输入会打印 `not stamped, no such file` 并被略去；这是预期行为。将回执行粘贴到报告标题下方，即阶段 7 模板所示的位置。

### RTM 输出（仅 rtm 模式）

对于 `rtm` 模式，使用 `AskUserQuestion`：
- “我可以写入完整的需求可追溯性矩阵吗？”
  - [A] 是 — 写入 `docs/architecture/requirements-traceability.md`
  - [B] 暂时不要 — 先向我展示完整的 RTM 数据，然后再询问

RTM 文件格式：

```markdown
# Requirements Traceability Matrix (RTM)

> Last Updated: [date]
> Mode: /architecture-review rtm
> Coverage: [N]% full chain complete (GDD → ADR → Story → Test)

## How to read this matrix

| Column | Meaning |
|--------|---------|
| TR-ID | Stable requirement ID from tr-registry.yaml |
| GDD | Source design document |
| ADR | Architectural decision governing implementation |
| Story | Story file that implements this requirement |
| Test File | Automated test file path |
| Test Status | COVERED / MISSING / NONE / NO STORY |

## Full Traceability Matrix

| TR-ID | GDD | Requirement | ADR | Story | Test File | Status |
|-------|-----|-------------|-----|-------|-----------|--------|
[Full matrix rows from Phase 3b]

## Coverage Summary

| Status | Count | % |
|--------|-------|---|
| COVERED — full chain complete | [N] | [%] |
| MISSING test — story exists, no test | [N] | [%] |
| NO STORY — ADR exists, not yet implemented | [N] | [%] |
| NO ADR — architectural gap | [N] | [%] |
| **Total requirements** | **[N]** | **100%** |

## Uncovered Requirements (Priority Fix List)

Requirements where the full chain is broken, prioritised by layer:

### Foundation layer gaps
[list with suggested action per gap]

### Core layer gaps
[list]

### Feature / Presentation layer gaps
[list — lower priority]

## History

| Date | Full Chain % | Notes |
|------|-------------|-------|
| [date] | [%] | Initial RTM |
```

### TR 注册表更新

还要询问：“我可以使用本次评审中的新需求 ID 更新 `docs/architecture/tr-registry.yaml` 吗？”

如果同意，请先再次读取当前的 `docs/architecture/tr-registry.yaml`：评审在开始时读取过它，而此后可能有其他技能或会话修改过它。基于这次重新读取的内容构建更新，绝不要基于早先的副本，并保留其中已有的每一条条目。然后：
- **追加**本次评审之前注册表中没有的任何新 TR-ID
- **更新**任何 GDD 措辞发生变化的条目的 `requirement` 文本和 `revised` 日期（ID 保持不变）
- **标记** `status: deprecated` 用于任何 GDD 需求已不存在的注册表条目（标记弃用前需与用户确认；在 `single-gdd` 模式下，仅限被评审系统的条目）
- **标记** `status: "superseded-by: TR-[system]-NNN"` 用于需求被拆分或替换的条目，并指明新的 TR-ID。保留引号：不加引号时，第二个冒号会使文件成为无效 YAML
- **绝不**重新编号或删除现有条目
- 更新顶部的 `last_updated` 和 `version` 字段

写入后，运行 `bash .claude/scripts/registry.sh validate`，并在继续之前修复关于本次写入新增或修改的条目的每一行（DUPLICATE、STATUS 或 LAYOUT 行，或针对其指定路径的 PATH_MISSING 行）；对于涉及其他条目的行，请向用户指出，而不要未经请求就修复。如果脚本缺失或没有任何输出，请说明注册表检查未运行，然后对照文件头部的规则重新读取您写入的条目。

这确保所有未来的故事文件都能引用稳定的 TR-ID，这些 ID 会在之后的每一次架构评审中持续存在。

### 反思日志更新

当用户选择了阶段 8 的 [A]——即指明该文件的选项——时，在编写评审报告之前（其回执最后采集），将阶段 4 发现的任何 🔴 CONFLICT 条目追加到 `docs/consistency-failures.md`（如果该文件存在）：

```markdown
### [YYYY-MM-DD] — /architecture-review — 🔴 CONFLICT
**Domain**: Architecture / [specific domain e.g. State Ownership, Performance]
**Documents involved**: [ADR-NNNN] vs [ADR-MMMM]
**What happened**: [specific conflict — what each ADR claims]
**Resolution**: [how it was or should be resolved]
**Pattern**: [generalised lesson for future ADR authors in this domain]
```

只追加 CONFLICT 条目——不要记录 GAP 条目（在架构完成之前，缺少 ADR 是预期情况）。如果文件不存在，不要创建它——仅在文件已存在时追加。

### 会话状态更新

写入所有已批准的文件后，静默追加到 `production/session-state/active.md`：

    ## Session Extract — /architecture-review [date]
    - Verdict: [PASS / NOT ASSESSED / CONCERNS / FAIL]
    - Requirements: [N] total — [X] covered, [Y] partial, [Z] gaps
    - New TR-IDs registered: [N, or "None"]
    - GDD revision flags: [comma-separated GDD names, or "None"]
    - Top ADR gaps: [top 3 gap titles from the report, or "None"]
    - Report: docs/architecture/architecture-review-[date].md

如果 `active.md` 不存在，则以该块作为初始内容创建它。在对话中确认：“会话状态已更新。”

可追溯性索引——写入 `docs/architecture/requirements-traceability.md`，即 `/propagate-design-change` 和 Pre-Production 关卡所读取的路径；`rtm` 模式稍后会以故事和测试列扩展同一文件——使用以下格式：

```markdown
# Architecture Traceability Index
Last Updated: [date]
Engine: [name + version]

## Coverage Summary
- Total requirements: [N]
- Covered: [X] ([%])
- Partial: [Y]
- Gaps: [Z]

## Full Matrix
[Complete traceability matrix from Phase 3]

## Known Gaps
[All ❌ items with suggested ADRs]

## Superseded Requirements
[Requirements whose GDD was changed after the ADR was written]
```

---
