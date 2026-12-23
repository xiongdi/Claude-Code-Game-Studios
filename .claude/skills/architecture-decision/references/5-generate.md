# /architecture-decision — 步骤 5：生成 ADR

> 属于 `/architecture-decision` 的一部分。`SKILL.md` 说明了何时读取本文件；它所解析的设置以及其后续标题下的规则在此仍然适用。

## 5. 生成 ADR

**本文件内容：**

- ADR 模板
- 5.5 引擎专家验证
- 5.6 技术总监战略评审，含评审模式检查
- 5.7 GDD 同步检查：已发现、未发现、无法检查
- 写入批准
- 更新架构注册表，以及注册表追加逻辑

遵循以下格式：

```markdown
# ADR-[NNNN]: [Title]

## Status
[Proposed | Accepted | Deprecated | Superseded by ADR-XXXX]

## Date
[Date of decision]

## Last Verified
[YYYY-MM-DD — when this ADR was last confirmed accurate against the current
engine version and design. Update this date when you re-read and confirm it is
still correct, even if nothing changed.]

## Decision Makers
[Who was involved in this decision]

## Summary
[2 sentences: what problem this ADR solves, and what was decided. Written for
tiered context loading — a skill scanning 20 ADRs uses this to decide whether to
read the full decision. Be specific: name the system, the problem, and the
chosen approach.]

## Engine Compatibility

| Field | Value |
|-------|-------|
| **Engine** | [e.g. Godot 4.7] |
| **Domain** | [Physics / Rendering / UI / Audio / Navigation / Animation / Networking / Core / Input] |
| **Layer** | [Foundation / Core / Feature / Presentation] |
| **Knowledge Risk** | [LOW / MEDIUM / HIGH — from VERSION.md] |
| **References Consulted** | [List engine-reference docs read, e.g. `docs/engine-reference/godot/modules/physics.md`] |
| **Post-Cutoff APIs Used** | [Any APIs from post-LLM-cutoff versions this decision depends on, or "None"] |
| **Verification Required** | [Specific behaviours to test before shipping, or "None"] |

## ADR Dependencies

| Field | Value |
|-------|-------|
| **Depends On** | [ADR-NNNN (must be Accepted before this can be implemented), or "None"] |
| **Enables** | [ADR-NNNN (this ADR unlocks that decision), or "None"] |
| **Blocks** | [Epic/Story name — cannot start until this ADR is Accepted, or "None"] |
| **Ordering Note** | [Any sequencing constraint that isn't captured above] |

## Context

### Problem Statement
[What problem are we solving? Why does this decision need to be made now?]

### Constraints
- [Technical constraints]
- [Timeline constraints]
- [Resource constraints]
- [Compatibility requirements]

### Requirements
- [Must support X]
- [Must perform within Y budget]
- [Must integrate with Z]

## Decision

[The specific technical decision made, described in enough detail for someone
to implement it.]

### Architecture Diagram
[ASCII diagram or description of the system architecture this creates]

### Key Interfaces
[API contracts or interface definitions this decision creates]

### Implementation Guidelines
[Specific guidance for the programmer implementing this decision — the rules a
`/create-control-manifest` or `/dev-story` run should follow. State mandates as
"must / must never" so they extract cleanly.]

## Alternatives Considered

### Alternative 1: [Name]
- **Description**: [How this would work]
- **Pros**: [Advantages]
- **Cons**: [Disadvantages]
- **Rejection Reason**: [Why this was not chosen]

### Alternative 2: [Name]
- **Description**: [How this would work]
- **Pros**: [Advantages]
- **Cons**: [Disadvantages]
- **Rejection Reason**: [Why this was not chosen]

## Consequences

### Positive
- [Good outcomes of this decision]

### Negative
- [Trade-offs and costs accepted]

## Risks
- [Things that could go wrong]
- [Mitigation for each risk]

## GDD Requirements Addressed

| GDD System | Requirement | How This ADR Addresses It |
|------------|-------------|--------------------------|
| [system-name].md | [specific rule, formula, or performance constraint from that GDD] | [how this decision satisfies it] |

## Performance Implications
- **CPU**: [Expected impact]
- **Memory**: [Expected impact]
- **Load Time**: [Expected impact]
- **Network**: [Expected impact, if applicable]

## Migration Plan
[If this changes existing code, how do we get from here to there?]

## Validation Criteria
[How will we know this decision was correct? What metrics or tests?]

## Related
- [Links to related ADRs — note if supersedes, contradicts, or depends on]
- [Links to related design documents]
```

**始终填写 Layer 行。** 缺少 Layer 行的 ADR 在任何读取它的地方都会被计为关键（Foundation），因此在 `standard` 模式下其建议性条目会变成阻塞项。该值是 ADR 自身的层级，即它在构建中必须多早存在：`docs/architecture/architecture.md` 的层级映射所给出的、本决策所管辖系统的层级。如果没有层级映射，或映射中没有该系统，则询问用户，以四个值作为选项。绝不要从引用该 ADR 的 epic 中取值，也绝不要复用 `Domain` 的值（Engine Compatibility 下的模板注释说明了原因）。

5.5. **引擎专家验证** — 在保存之前，通过 `Agent` 启动**主引擎专家**来验证草拟的 ADR：
   - 解析主专家：由 `project.yaml` 中的 `engine.name` 推导出 `<engine>-specialist`（Godot→`godot-specialist`，Unity→`unity-specialist`，Unreal→`unreal-specialist`，Web→`lead-programmer`）；如果 `engine.name` 缺失或为空，则读取 `.claude/docs/technical-preferences.md` 中 `## Engine Specialists` 部分的 Primary 行
   - 如果未配置引擎（两个来源都未给出引擎），跳过此步骤，**在本次运行的输出中记录 ``Engine validation: NOT ASSESSED — no engine configured (`engine.name` unset in `project.yaml`)``。** 一个什么都不说的跳过检查与一个通过的检查无法区分；读者无法得知从未寻求过引擎指导。
   - 以 `subagent_type: [primary specialist]` 启动，传入：ADR 的 Engine Compatibility 部分、Decision 部分、Key Interfaces，以及引擎参考文档路径。要求他们：
     1. 确认所提议的方法对于所固定的引擎版本是符合惯例的
     2. 标记任何在训练截止后已弃用或发生变更的 API 或模式
     3. 识别当前 ADR 草稿中未捕获的引擎特定风险或陷阱
   - 如果专家识别出**阻塞性问题**（错误的 API、已弃用的方法、引擎版本不兼容）：相应地修订 Decision 和 Engine Compatibility 部分，然后在继续之前与用户确认这些更改
   - 如果专家仅发现**次要备注**：将其纳入 ADR 的 Risks 小节

**评审模式检查** — 在启动 TD-ADR 之前应用：
- `solo` → 跳过。注明："TD-ADR skipped — Solo mode." 继续执行步骤 5.7（GDD 同步检查）。
- `lean` → 跳过（不是 PHASE-GATE）。注明："TD-ADR skipped — Lean mode." 继续执行步骤 5.7（GDD 同步检查）。
- `full` → 照常启动。

5.6. **技术总监战略评审** — 在引擎专家验证之后，通过 `Agent` 使用门禁 **TD-ADR**（`.claude/docs/director-gates/td-adr.md`）启动 `technical-director`：
   - 传入：ADR 文件路径（或草稿内容）、引擎版本、领域、同一领域中任何现有的 ADR
   - TD 验证架构一致性（此决策是否与整个系统一致？）——这与引擎专家的 API 级检查不同
   - 若为 CONCERNS：逐字向用户展示，并使用 `director-gates.md` 中的标准选项询问——`Revise flagged items` / `Accept and proceed` / `Discuss further`。仅在 `Revise flagged items` 时修订被标记的 Decision 或 Alternatives 部分。
   - 若为 REJECT：逐字展示阻塞项，并在继续之前修订 Decision 或 Alternatives 部分。
   - 修订后的草稿仍会通过下方的写入批准到达用户；在此之前不会写入任何内容。`NOT ASSESSED` 的回答不是批准——请指出缺失的输入（`director-gates.md`）。

5.7. **GDD 同步检查** — 在呈现写入批准之前，扫描 "GDD Requirements Addressed" 部分中引用的所有 GDD，检查其与 ADR 的 Key Interfaces 和 Decision 部分是否存在命名不一致（重命名的信号、API 方法或数据类型）。如果发现任何不一致，将其作为**醒目的警告块**呈现在写入批准之前——而不是作为脚注：

```
⚠️ GDD SYNC REQUIRED
[gdd-filename].md uses names this ADR has renamed:
  [old_name] → [new_name_from_adr]
  [old_name_2] → [new_name_2_from_adr]
The GDD must be updated before or alongside writing this ADR to prevent
developers reading the GDD from implementing the wrong interface.
```

**此检查有三种结果，而非两种。** 上述两种是"已发现"和"未发现"；第三种是**无法检查**，它绝不能走静默分支而表现得像一次干净的结果。

- **未发现** — 打印一行，不要保持沉默：
  `GDD sync: checked [N] referenced GDD(s), no naming inconsistencies.`
  静默通过无法与从未运行的检查区分，而此检查正是为了防止开发者依据过时的 GDD 实现错误的接口。
- **无法检查** — ADR 没有 `GDD Requirements Addressed` 部分、未指明任何 GDD，或所指明的 GDD 在磁盘上不存在。打印：
  `GDD sync: NOT ASSESSED — [which reason, and which files]`
  **不要**将未引用任何 GDD 的 ADR 视为其 GDD 一致。没有进行任何比较。

只有警告块本身是有条件的；检查始终会报告。

5. **写入批准** — 使用 `AskUserQuestion`：

如果发现了 GDD 同步问题：
- "ADR draft is complete. How would you like to proceed?"
  - [A] Write ADR + update GDD in the same pass
  - [B] Write ADR only — I'll update the GDD manually
  - [C] Not yet — I need to review further

如果没有 GDD 同步问题：
- "ADR draft is complete. May I write it?"
  - [A] Write ADR to `docs/architecture/adr-[NNNN]-[slug].md`
  - [B] Not yet — I need to review further

如果对任何写入选项回答是，则写入文件，必要时创建目录。
对于带 GDD 更新的选项 [A]：同时更新 GDD 文件以使用新名称。

6. **更新架构注册表**

扫描已写入的 ADR，寻找应注册的新架构立场：
- 它声明拥有的状态
- 它定义的接口契约（信号签名、方法 API）
- 它声明的性能预算
- 它明确做出的 API 选择
- 它禁止的模式（Consequences → Negative 或明确的 "do not use X"）

呈现候选条目：
```
Registry candidates from this ADR:
  NEW state ownership:      player_stamina → stamina-system
  NEW interface contract:   stamina_depleted signal
  NEW performance budget:   stamina-system: 0.5ms/frame
  NEW forbidden pattern:    polling stamina each frame (use signal instead)
  EXISTING (referenced_by update only): player_health → already registered ✅
```

**注册表追加逻辑**：写入 `docs/registry/architecture.yaml` 时，不要假定各部分是空的。该文件可能已有本次会话中先前 ADR 写入的条目。在每次 Edit 调用之前：
1. 读取 `docs/registry/architecture.yaml` 的当前状态
2. 找到正确的部分（state_ownership、interfaces、forbidden_patterns、api_decisions）
3. 如果该部分仍是空列表（`state_ownership: []`），将 `[]` 替换为第一个条目：键单独占一行，条目在其下方缩进两个空格，如同文件中的注释示例。在 `[]` 之后追加条目会使文件成为无效 YAML。否则，将新条目追加到该部分最后一个现有条目之后
4. 如果该部分已有条目，使用最后一个条目的结尾内容作为 `old_string` 锚点，并在其后追加新条目

**阻塞 — 未经用户明确批准，不得写入 `docs/registry/architecture.yaml`。**

使用 `AskUserQuestion` 询问：
- "May I update `docs/registry/architecture.yaml` with these [N] new stances?"
  - 选项："Yes — update the registry"、"Not yet — I want to review the candidates"、"Skip registry update"

仅在用户选择是时继续。如果是：追加新条目。绝不要修改现有条目——如果某个立场正在变更，将旧条目设置为 `status: "superseded_by: ADR-[NNNN]"` 并添加新条目。保留引号：不加引号时，第二个冒号会使文件成为无效 YAML。

写入后，运行 `bash .claude/scripts/registry.sh validate`，并在继续之前修复关于本次写入新增或更改的条目的每一行（DUPLICATE、STATUS 或 LAYOUT 行，UNQUOTED 行（为其指明的值加引号），或为其指明的路径的 PATH_MISSING 行）；关于其他条目的行请向用户指出，而不是未经请求就修复。如果脚本缺失或没有输出，说明注册表检查未运行，然后对照文件头部的规则重新读取你写入的条目。

---
