---
name: consistency-check
description: "Scan GDDs against the entity registry for cross-document conflicts. Grep-first approach targets conflicting sections, different stats."
argument-hint: "[full | since-last-review | entity:<name> | item:<name>]"
user-invocable: true
allowed-tools: Read, Glob, Grep, Write, Edit, AskUserQuestion, Bash(bash "*/.claude/skills/consistency-check/../../hooks/yaml-helper.sh" resolve_config *), Bash(git log *), Bash(bash .claude/scripts/registry.sh validate*)
model: sonnet
---

!`bash "${CLAUDE_SKILL_DIR}/../../hooks/yaml-helper.sh" resolve_config --keys automation,workflow,system_overrides`



# 一致性检查

通过将所有 GDD 与实体注册表（`design/registry/entities.yaml`）进行比对，检测跨文档的不一致。采用 grep 优先的方法：只读取一次注册表，然后仅定位提及已注册名称的 GDD 章节——除非需要调查冲突，否则不读取完整文档。

**此技能是写入时的安全网。** 它捕获 `/design-system` 的逐章节检查可能遗漏的问题，以及 `/review-all-gdds` 的整体审查发现得太晚的问题。

**何时运行：**
- 每写完一份新 GDD 之后（在进入下一个系统之前）
- 在运行 `/review-all-gdds` 之前（以便该技能从干净的基线开始）
- 在运行 `/create-architecture` 之前（不一致会污染下游的 ADR）
- 按需运行：`/consistency-check entity:[name]` 专门检查某一个实体

**输出：** 冲突报告 + 可选的注册表修正

---

每次 `AskUserQuestion` 调用都遵循 `.claude/docs/automation-modes.md`（协作模式始终询问 · 引导模式仅重大事项询问 · 自主模式记录日志并继续；`automation_always_ask` 类别始终提示）。

**`workflow`**（参见 `.claude/docs/workflow-modes.md`），按每份 GDD 的**有效**层级应用——当该块列出某个 GDD 所属系统（其文件名主干）的 `system_overrides` 行时使用该行，否则使用项目值：
- `full` — 对所有 GDD 章节进行完整的实体注册表交叉检查。
- `standard` — 仅对必需章节进行交叉检查。报告的 Scope 行会说明这一点，并且在这些章节之外为已注册名称陈述的每个值都会列为在此层级未检查（Phase 3 会应用此规则）。
- `minimal` — 无意义（没有 GDD 可检查）。

## Phase 1: 解析参数并加载注册表

**模式：**
- 无参数 / `full` — 对照所有 GDD 检查所有已注册条目
- `since-last-review` — 仅检查自上次审查报告以来修改过的 GDD
- `entity:<name>` — 在所有 GDD 中检查某一个特定实体
- `item:<name>` — 在所有 GDD 中检查某一个特定物品

**加载注册表：**

```
Read path="design/registry/entities.yaml"
```

如果文件不存在或没有条目：
> "实体注册表为空。运行 `/design-system` 来编写 GDD——每份 GDD 完成后注册表会自动填充。目前没有可检查的内容。"

判定：**NOT ASSESSED — entity registry empty**。停止：没有进行任何比对，因此没有可给出的 PASS，也没有可写入的内容。

从注册表构建四个查找表：
- **entity_map**: `{ name → { source, attributes, referenced_by } }`
- **item_map**: `{ name → { source, value_gold, weight, ... } }`
- **formula_map**: `{ name → { source, variables, output_range } }`
- **constant_map**: `{ name → { source, value, unit } }`

统计已注册条目总数。报告：
```
Registry loaded: [N] entities, [N] items, [N] formulas, [N] constants
Scope: [full | since-last-review | entity:name]
```

对于 `entity:<name>` 或 `item:<name>`，如果注册表中没有该名称的条目，则判定为 **NOT ASSESSED — `<name>` is not in the registry**：列出最接近的已注册名称并停止。检查一个未注册的名称不会比对任何内容，因此这不是 PASS。

---

## Phase 2: 定位范围内的 GDD

```
Glob pattern="design/gdd/*.md"
```

排除位于 `design/gdd/` 中但不是系统 GDD 的文档：`game-concept.md`、`systems-index.md`、`game-pillars.md`、`gameplay-tags.md`、`entity-registry.md`、`fixture-swap-ledger.md`、`sound-bible.md` 以及任何 `gdd-cross-review-*.md`（`/review-all-gdds` 写在此处的报告）。实体注册表本身是 `design/registry/entities.yaml`，在此 glob 之外。

对于 `since-last-review` 模式：
```bash
git log --name-only --pretty=format: -- design/gdd/ | grep "\.md$" | sort -u
```
限制为自最近的 `design/gdd/gdd-cross-review-*.md` 文件创建日期以来修改过的 GDD。

在扫描前报告范围内的 GDD 列表。**如果列表为空**——不存在系统 GDD，或 `since-last-review` 未发现任何变更——则判定为 **NOT ASSESSED — no GDDs in scope**：说明是哪个过滤器产生了零结果，并停止。扫描空集不会发现冲突，因此这不是 PASS。

---

## Phase 3: Grep 优先的冲突扫描

对于每个已注册条目，在每个范围内的 GDD 中 grep 该条目的名称。不要进行完整读取——只提取匹配行及其直接上下文（-C 3 行）。

这是核心优化：与其读取 10 份 GDD × 每份 400 行（4,000 行），不如 grep 50 个实体名称 × 10 份 GDD（50 次定向搜索，每次命中返回约 10 行）。

**在有效层级为 `standard` 的 GDD 中，仅比对必需章节下的命中。** 有效层级是按 GDD 计算的：`system_overrides.<stem>` 会以任一方向替换该 GDD 的项目层级（`full` 行会使所有章节都被比对）。对每个此类 GDD 执行一次 `^## ` 的 grep 以获取其标题和行号，并将每个名称命中归入其上方最近的标题：只有 Overview、Detailed Rules / Detailed Design、Formulas、Edge Cases、Dependencies 或 Acceptance Criteria 下的命中才会被比对——此外当 `project.yaml` 设置 `workflow_overrides.tuning_knobs: true` 时还包括 Tuning Knobs（读取该标志一次；它只会增加该章节）。任何其他命中（未设置该标志时的 Tuning Knobs、Player Fantasy、任何其他章节）不会产生发现，也不会被记录；在报告的 `Not checked at this tier` 行中列出每个陈述了值的命中（名称、GDD、章节）。

### 3a: 实体扫描

对于 entity_map 中的每个实体：

```
Grep pattern="[entity_name]" glob="design/gdd/*.md" output_mode="content" -C 3
```

对于每个 GDD 命中，提取实体名称附近提到的值：
- 任何数值属性（数量、成本、持续时间、范围、速率）
- 任何分类属性（类型、层级、类别）
- 任何派生值（总计、输出、结果）
- entity_map 中注册的任何其他属性

将提取的值与注册表条目进行比对。

**冲突检测：**
- 注册表说 `[entity_name].[attribute] = [value_A]`。GDD 说 `[entity_name] has [value_B]`。→ **CONFLICT**
- 注册表说 `[item_name].[attribute] = [value_A]`。GDD 说 `[item_name] is [value_B]`。→ **CONFLICT**
- GDD 提及 `[entity_name]` 但未指定该属性。→ **NOTE**（无冲突，只是无法验证）

### 3b: 物品扫描

对于 item_map 中的每个物品，在所有 GDD 中 grep 该物品名称。提取：
- 售价 / 价值 / 金币价值
- 重量
- 堆叠规则（可堆叠 / 不可堆叠）
- 类别

与注册表条目值进行比对。

### 3c: 公式扫描

对于 formula_map 中的每个公式，在所有 GDD 中 grep 该公式名称。提取：
- 公式附近提到的变量名
- 提到的输出范围或上限值

与注册表条目进行比对：
- 变量名不同 → **CONFLICT**
- 输出范围陈述不同 → **CONFLICT**

### 3d: 常量扫描

对于 constant_map 中的每个常量，在所有 GDD 中 grep 该常量名称。提取：
- 常量名称附近提到的任何数值

与注册表值进行比对：
- 数字不同 → **CONFLICT**

---

## Phase 4: 深入调查（仅冲突）

对于 Phase 3 中发现的每个冲突，对冲突的 GDD 进行定向的完整章节读取以获取精确上下文：

```
Read path="design/gdd/[conflicting_gdd].md"
```
（如果文件较大，可使用更宽上下文的 Grep）

按章节读取：使用 Grep 工具（模式 `^#`，content 模式）找到冲突章节的标题，并用 offset 和 limit 读取该范围。

用完整上下文确认冲突。确定：
1. **哪份 GDD 是正确的？** 检查注册表中的 `source:` 字段——源 GDD 是权威所有者。任何与之矛盾的其他 GDD 才是需要更新的那个。
2. **注册表本身是否过时？** 如果源 GDD 在注册表条目写入之后被更新（检查 git log），注册表可能已过时。
3. **这是否是真正的设计变更？** 如果冲突代表一个有意的设计决策，解决方式是：更新源 GDD、更新注册表，然后修正所有其他 GDD。

对每个冲突进行分类：
- **🔴 CONFLICT** — 同一命名的实体/物品/公式/常量在不同 GDD 中具有不同的值。必须在架构开始前解决。
- **⚠️ STALE REGISTRY** — 源 GDD 的值已变更但注册表未更新。注册表需要更新；其他 GDD 可能已经正确。
- **ℹ️ UNVERIFIABLE** — 提及了实体但未陈述可比较的属性。不是冲突；只是记录该引用。

---

## Phase 5: 输出报告

```
## Consistency Check Report
Date: [date]
Registry entries checked: [N entities, N items, N formulas, N constants]
GDDs scanned: [N] ([list names])
Scope: [all GDD sections | required sections only — workflow: standard | per GDD — name each GDD whose effective tier differs, and its tier]
Not checked at this tier: [each value stated outside the required sections (name, GDD, section) — or "none"; omit when every GDD is at `full`]

---

### Conflicts Found (must resolve before architecture)

🔴 [Entity/Item/Formula/Constant Name]
   Registry (source: [gdd]): [attribute] = [value]
   Conflict in [other_gdd].md: [attribute] = [different_value]
   → Resolution needed: [which doc to change and to what]

---

### Stale Registry Entries (registry behind the GDD)

⚠️ [Entry Name]
   Registry says: [value] (written [date])
   Source GDD now says: [new value]
   → Update registry entry to match source GDD, then check referenced_by docs.

---

### Unverifiable References (no conflict, informational)

ℹ️ [gdd].md mentions [entity_name] but states no comparable attributes.
   No conflict detected. No action required.

---

### Clean Entries (no issues found)

✅ [N] registry entries verified across all GDDs with no conflicts.

---

Verdict: PASS | CONFLICTS FOUND | NOT ASSESSED
```

**判定：**
- **CONFLICTS FOUND** — 检测到一个或多个冲突。列出解决步骤。
- **NOT ASSESSED** — 没有进行任何比对：实体注册表为空或指定实体不在其中（Phase 1），或范围内没有 GDD（Phase 2）。说明是哪一种情况。
- **PASS** — 无冲突。注册表与 GDD 在所有已检查的值上一致，且至少覆盖一份 GDD。

---

## Phase 6: 注册表修正

**写入前先重新读取。** Phase 1 在扫描之前读取了注册表，而其他技能或会话可能在此之后修改了它。在每次 Edit 之前，读取当前的 `design/registry/entities.yaml`，在其章节中找到该条目，并将 Edit 锚定在该条目的当前文本上，绝不锚定在 Phase 1 看到的内容上。在其章节的最后一个现有条目之后追加新条目。

如果发现过时的注册表条目，询问：
> "我可以更新 `design/registry/entities.yaml` 来修正这 [N] 个过时条目吗？"

对于每个过时条目：
- 更新 `value` / 属性字段
- 将 `revised:` 设置为今天的日期
- 添加一条包含旧值的 YAML 注释：`# was: [old_value] before [date]`

如果在 GDD 中发现了注册表中没有的新条目，询问：
> "发现 GDD 中提及了 [N] 个实体/物品，它们尚未在注册表中。我可以将它们添加到 `design/registry/entities.yaml` 吗？"

只添加出现在多于一份 GDD 中的条目（真正的跨系统事实）。

**绝不删除注册表条目。** 如果某个条目从所有 GDD 中被移除，则设置 `status: deprecated`。

写入后，运行 `bash .claude/scripts/registry.sh validate`，并在给出判定之前修正关于本次写入新增或修改的条目的每一行（DUPLICATE、STATUS 或 LAYOUT 行，或针对其命名的路径的 PATH_MISSING 行）；对于关于其他条目的行，向用户指出而不是未经请求就修正。如果脚本缺失或没有输出，说明注册表检查未运行，然后对照文件头部的规则重新读取你写入的条目。

写入后：判定：**COMPLETE** — 一致性检查完成。
如果冲突仍未解决：判定：**BLOCKED** — [N] 个冲突需要手动解决，之后才能开始架构。

### 6b: 追加到 Reflexion 日志

如果发现了任何 🔴 CONFLICT 条目（无论是否已解决），询问："我可以将 [N] 个条目追加到 `docs/consistency-failures.md`（如果不存在则创建）吗？" 若同意，则为每个冲突追加一个条目；若拒绝，则说明冲突未被记录。

```markdown
### [YYYY-MM-DD] — /consistency-check — 🔴 CONFLICT
**Domain**: [system domain(s) involved]
**Documents involved**: [source GDD] vs [conflicting GDD]
**What happened**: [specific conflict — entity name, attribute, differing values]
**Resolution**: [how it was fixed, or "Unresolved — manual action needed"]
**Pattern**: [generalised lesson, e.g. "Item values defined in combat GDD were not
referenced in economy GDD before authoring — always check entities.yaml first"]
```

如果 `docs/consistency-failures.md` 不存在，在追加之前用此头部创建它：

```markdown
# Consistency Failure Log

<!-- Auto-maintained by /consistency-check. Do not edit manually. -->
<!-- One entry per detected conflict, in chronological order. -->

| Date | GDD A | GDD B | Conflict Type | Status |
|------|-------|-------|---------------|--------|
```

然后追加新的冲突条目。绝不要自行跳过记录——文件缺失不是丢失冲突历史的理由；只有用户的"否"才是。

---

## Phase 7: 会话状态与收尾

静默追加到 `production/session-state/active.md`（如果文件不存在则创建）：

```
<!-- CONSISTENCY-CHECK: [date] | GDDs checked: [N] | Conflicts found: [N] | Log: docs/consistency-failures.md -->
```

> **指向 `docs/consistency-failures.md`——即 Phase 6 实际追加到的文件。**
> 面包屑是留给未来会话跟随的指针。如果它指向一个没有任何东西写入的文件，就会让该会话去寻找它永远找不到的冲突历史，而且过程中不会有任何报错。绝不要在此处编造报告文件名。

然后以 `AskUserQuestion` 组件收尾：

- **提示**："一致性检查完成——发现 [N] 个冲突。接下来做什么？"
- **选项**：
  - `[A] 立即修复最高优先级的冲突`
  - `[B] 对冲突最多的 GDD 运行 /design-review`
  - `[C] 到此为止`

在协作模式和引导模式下，绝不要以纯文本结束该技能——始终以此组件收尾。在自主模式下，打印发现和建议的下一步，然后通过 `log_decision` 记录（不使用组件）。

---

## 恢复 / 参考

- **如果 PASS**：运行 `/review-all-gdds` 进行整体设计理论审查，或者如果所有 MVP GDD 都已完成，则运行 `/create-architecture`。
- **如果 CONFLICTS FOUND**：修正被标记的 GDD，然后重新运行 `/consistency-check` 以确认解决。
- **如果 STALE REGISTRY**：更新注册表（Phase 6），然后重新运行以验证。
- 每写完一份新 GDD 后运行 `/consistency-check` 以尽早发现问题，而不是等到架构阶段。
