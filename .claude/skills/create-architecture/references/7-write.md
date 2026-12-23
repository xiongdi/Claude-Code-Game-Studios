# /create-architecture — 阶段 7 和 7b：撰写与签核

> 属于 `/create-architecture` 的一部分。`SKILL.md` 指明了何时阅读本文件；它解析出的设置
> 以及其后续标题下的规则在此仍然适用。

## 阶段 7：撰写主架构文档

**本文件内容：**

- 阶段 7：主架构文档模板，然后撰写
- 阶段 7b：技术总监签核 + 首席程序员可行性评审：评审模式检查、呈现两项评估、记录签核

一旦所有章节获批，将完整文档写入
`docs/architecture/architecture.md`。

在更新时（阶段 0e `[A]`，或指定焦点区域的参数），只写入所选章节，
用 `Edit` 就地替换每个章节，并提升 `Version`；下面的询问随后会指明这些章节和版本变更。

显示一段概述文档将包含内容的摘要（分层、模块、数据流、ADR 缺口）。然后使用 `AskUserQuestion`：
- "所有章节已获批。我可以撰写主架构文档了吗？"
  - [A] 是 — 立即写入 `docs/architecture/architecture.md`
  - [B] 先内联展示完整草稿，然后再询问一次
  - [C] 还不行 — 我还有一些修改要讨论

文档结构：

```markdown
# [Game Name] — Master Architecture

## Document Status
- Version: [N]
- Last Updated: [date]
- Engine: [name + version]
- GDDs Covered: [list]
- ADRs Referenced: [list]

## Engine Knowledge Gap Summary
[Condensed from Phase 0d inventory — HIGH/MEDIUM risk domains and their implications]

## System Layer Map
[From Phase 1]

## Module Ownership
[From Phase 2]

## Data Flow
[From Phase 3]

## API Boundaries
[From Phase 4]

## ADR Audit
[From Phase 5]

## Required ADRs
[From Phase 6]

## Architecture Principles
[3-5 key principles that govern all technical decisions for this project,
derived from the game concept, GDDs, and technical preferences]

## Open Questions
[Decisions deferred — must be resolved before the relevant layer is built]
```

---

## 阶段 7b：技术总监签核 + 首席程序员可行性评审

撰写主架构文档后，在交接前执行明确的签核。

**评审模式检查** — 在启动任一关卡前应用：
- `solo` → 两者均跳过。注明："TD-ARCHITECTURE 和 LP-FEASIBILITY 已跳过 — Solo 模式。" 转到步骤 4 并将两者记录为已跳过，然后进入阶段 8。
- `lean` → 两者均跳过（两者都不是 PHASE-GATE）。注明："TD-ARCHITECTURE 和 LP-FEASIBILITY 已跳过 — Lean 模式。" 转到步骤 4 并将两者记录为已跳过，然后进入阶段 8。
- `full` → 并行启动两者。

**步骤 1 — 通过 `Agent` 使用关卡 TD-ARCHITECTURE（`.claude/docs/director-gates/td-architecture.md`）启动 `technical-director`：**

传入：架构文档路径（`docs/architecture/architecture.md`）、技术需求基线（TR-ID 及数量）、带状态的 ADR 列表，以及阶段 0d 的引擎知识缺口清单。在等待任一结果之前，先发出此调用和步骤 2 的调用。

**步骤 2 — 通过 `Agent` 使用关卡 LP-FEASIBILITY（`.claude/docs/director-gates/lp-feasibility.md`）启动 `lead-programmer`：**

传入：架构文档路径、技术需求基线摘要、ADR 列表。

**步骤 3 — 向用户呈现两项评估：**

并排展示 TD-ARCHITECTURE 结论（APPROVE / CONCERNS / REJECT）和 LP-FEASIBILITY 结论（FEASIBLE / CONCERNS / INFEASIBLE）。

使用 `AskUserQuestion` — "技术总监和首席程序员已评审架构。您希望如何继续？"
选项：`接受 — 继续交接` / `先修订被标记的项` / `讨论具体问题`。
如果任一结论为 REJECT 或 INFEASIBLE，则不要提供 `接受` — 必须先修订（或讨论）阻塞项。
`先修订被标记的项` 会重新起草每个被标记的章节，并按阶段 1–4 的方式展示以供批准；随后修订后的文档通过阶段 7 的询问一次性写入，步骤 4 记录 `REVISED after [verdict]`。
`NOT ASSESSED` 的答复绝不会被记录为 `APPROVE` 或 `FEASIBLE`：步骤 4 会连同缺失的输入一起记录（`director-gates.md`）。

**步骤 4 — 在架构文档中记录签核：**

更新 Document Status 章节：
```
- TD-ARCHITECTURE: [date] — APPROVE / CONCERNS (accepted) / REVISED after CONCERNS / REVISED after REJECT / NOT ASSESSED — [missing input] / skipped — [mode] mode
- LP-FEASIBILITY: [date] — FEASIBLE / CONCERNS (accepted) / REVISED after CONCERNS / REVISED after INFEASIBLE / NOT ASSESSED — [missing input] / skipped — [mode] mode
```

内联展示拟议的 Document Status 块，然后使用 `AskUserQuestion`：
- "我可以将签核结果更新到 Document Status 章节吗？"
  - [A] 是 — 应用到 `docs/architecture/architecture.md`
  - [B] 还不行 — 我想先重新审视这些问题

---
