---
name: content-audit
description: "Audit GDD content counts against what's implemented — planned vs built."
argument-hint: "[system-name | --summary | (no arg = full audit)]"
user-invocable: true
allowed-tools: Read, Glob, Grep, Write, Bash(bash "*/.claude/skills/content-audit/../../hooks/yaml-helper.sh" resolve_config *)
model: sonnet
---

!`bash "${CLAUDE_SKILL_DIR}/../../hooks/yaml-helper.sh" resolve_config --keys workflow,automation`

**自动化模式**：解析 `modes.automation`（`project.local.yaml` →
`project.yaml` → 默认 `collaborative`）。每次 `AskUserQuestion` 调用和
每次文件写入都遵循 `.claude/docs/automation-modes.md`
（collaborative 始终询问 · guided 仅重大事项询问 · autonomous 记录并继续；
`automation_always_ask` 类别始终提示）。

已在上面解析——按原样使用。若无该块 → 使用 `.claude/docs/config-resolution.md` 中的默认值。

# 内容审计

> 在审计前先解析 `modes.workflow`：本技能依赖层级的行为
> （“仅审计必需章节中的规格”）遵循解析出的层级，绝不
> 假定某个层级。当 `design/gdd/systems-index.md` 等必需输入
> 缺失时，报告
> **`NOT ASSESSED — NO DATA`**，而不是计算缺口百分比（当没有任何规格时
> 该计算会除以零）。


当调用本技能时：

解析参数：
- 无参数 → 对所有系统进行完整审计
- `[system-name]` → 仅审计该单个系统
- `--summary` → 仅输出汇总表，不写入文件

---

**`workflow`**（见 `.claude/docs/workflow-modes.md`）：
- `full` — 对照所有 GDD 规格进行完整的内容数量审计。
- `standard` — 仅审计必需章节中的规格；将在此层级之外发现的任何数量
  列为未审计。
- `minimal` — 无法运行（不存在系统索引）。

## 输入不足——在生成任何报告之前先检查此项

**如果本技能所需的输入不存在，答案就是“无法运行”——
而不是一份填好的报告。** 先检查，若检查失败则停止。

1. 列出本技能读取的输入（数据文件、先前报告、性能分析输出、
   测试结果、注册表、源代码）。
2. 对每一项记录 `FOUND` 或 `ABSENT`——而不是“假定存在”。
3. 如果某个章节所需的任何输入为 ABSENT，该章节即为
   **`NOT ASSESSED — NO DATA`**。不要估算它，不要从相邻产物推断它，
   也不要留下一个强制单元格等着下一个读模板的人来填。
4. 如果**所有**必需输入均为 ABSENT，则停止并报告
   **`NOT ASSESSED — NO DATA`** 作为整个结论，并说明缺失了什么以及
   由哪个技能生成（`design/gdd/systems-index.md` 由 `/map-systems` 生成，GDD 由 `/design-system` 生成）。

**`NOT ASSESSED` 的结论是一种成功。** 当没有数据时，它是对
“数据说明了什么？”的正确且有价值的回答。它防止的失败模式很具体：
一个结论枚举中没有“无法运行”状态的报告会产生
**虚假的通过**——例如在没有资产也没有标准的项目上返回 COMPLIANT 的资产审计，
或者在没有性能分析数据、也从未设定预算的情况下报告“相对 16.67ms 预算有 >99% 余量”的性能分析。

**没有证据永远不等于证据表明不存在。** 一次扫描因为没有文件可扫描而
找不到任何匹配，并没有验证任何东西。要说明发生了哪一种情况——
读者无法从一个绿色的结果中分辨出来。

---

## 阶段 1 — 上下文收集

1. **读取 `design/gdd/systems-index.md`**，获取完整的系统列表、其
   类别以及 MVP/优先级层级。按章节读取：用 Grep 工具（模式 `^#`，content 模式）
   找到所需标题，再用 offset 和 limit 读取这些范围。

2. **注册表优先计数**：如果 `design/registry/entities.yaml` 存在，先读取它。
   其 `entities` 和 `items` 章节就是本次审计要计数的跨 GDD 命名内容，
   每条已提炼并带有 `source:` GDD：
   ```
   Grep pattern="^  - name:" path="design/registry/entities.yaml" output_mode="content" -A 2
   ```
   `- name:` 出现在注册表的全部四个章节中；只保留其 `-A 2` 上下文显示
   位于 `entities:` 或 `items:` 之下的名称（即本次审计计数的命名内容——
   而非 `formulas:`/`constants:`）。将这些作为**计划中的**命名内容集合，
   无需完整读取拥有它们的 GDD。
   **如果 `design/registry/entities.yaml` 不存在或没有条目**（在 `/design-system`
   填充它之前，它作为空存根发布），跳过此步骤并依赖下面的 GDD 扫描——
   行为不变，只是开销更大。

3. **L0 预扫描**：在完整读取任何 GDD 之前，运行**两次** grep——它们
   回答不同的问题，不得共用同一个模式：

   a. 哪些 GDD 带有 Summary（分母 / 失败开放检查）：
   ```
   Grep pattern="^## Summary" glob="design/gdd/*.md" output_mode="files_with_matches"
   ```

   b. 哪些 GDD 实际声明了内容数量（收窄步骤）：
   ```
   Grep pattern="[0-9]+[[:space:]]+(enemies|enemy types|levels|areas|maps|stages|items|weapons|equipment|abilities|skills|spells|cutscenes|conversations|dialogue scenes|bosses|quests)|(enemy|item|weapon|ability|level) types:" glob="design/gdd/*.md" output_mode="files_with_matches"
   ```

   > **保持两次扫描相互独立。** `## Summary` 会匹配每一个合规的 GDD，
   > 因此与它取并集不会收窄任何范围，而像
   > `N enemies` 这样的字面占位符不会匹配任何真实 GDD。模式 (b) 匹配数字后跟
   > 步骤 5 实际提取的内容名词。

   **在缺少 Summary 时失败开放。** 确定分母：glob
   `design/gdd/*.md` 并计数 **N**。**扫描 (a)** 匹配数少于 N 意味着
   这些 GDD 早于 `## Summary`——绝不要把缺失的 Summary 视为系统不在范围内；
   (a) 零匹配意味着“尚无 GDD 带有 Summary”，而不是“没有可审计内容”。
   完整读取未匹配的在范围内 GDD。

   对于单系统审计：跳过此步骤，直接完整读取。
   对于完整审计：完整读取**扫描 (b)** 匹配**且尚未被步骤 2 的注册表条目
   完全覆盖**的 GDD，再加上扫描 (a) 遗漏的每一个 GDD——**失败开放规则优先于
   此收窄**：没有 `## Summary` 的 GDD 即使扫描 (b) 未匹配它也要完整读取。
   只有带有 Summary 且没有内容数量表述的 GDD（纯机制 GDD）才记为
   “无可审计内容数量”，无需完整读取。

4. **完整读取在范围内的 GDD 文件**（如果给出了系统名称，则读取该单个系统的 GDD）。
   此步骤需要整个 GDD：按其标题分范围读取（用 Grep 工具找到：模式 `^#`，
   content 模式），因为对超过 40 KB 的文件进行整文件 Read 会被拒绝。

5. **对每个 GDD，提取明确的内容数量或列表**，并记录其所在的 `##` 章节——
   在 `standard` 层级下，位于必需章节（`.claude/docs/workflow-modes.md`）之外的数量
   会进入“此层级未审计”列表，绝不进入清单。查找类似模式：
   - “N enemies” / “enemy types:” / 命名敌人列表
   - “N levels” / “N areas” / “N maps” / “N stages”
   - “N items” / “N weapons” / “N equipment pieces”
   - “N abilities” / “N skills” / “N spells”
   - “N dialogue scenes” / “N conversations” / “N cutscenes”
   - “N quests” / “N missions” / “N objectives”
   - 任何明确枚举的列表（命名内容条目的项目符号列表）

6. **根据提取的数据构建内容清单表**：

   | System | Content Type | Specified Count/List | Source GDD |
   |--------|-------------|---------------------|------------|

   注意：如果某个 GDD 定性描述了内容但未给出数量，记录
   “Unspecified”并标记它——未指定的数量是值得注意的设计缺口。

---

## 阶段 2 — 实现扫描

对阶段 1 中发现的每种内容类型，扫描相关目录以统计已实现的内容。
使用 Glob 和 Grep 定位文件。

**在 Unreal 上，内容位于 `Content/`**——地图和数据资产都是——而
代码根目录（`Source/<Module>/`）只存放 C++。因此在 Unreal 上，下面每个
`assets/…` glob 也要在 `Content/` 下运行（用 `*.uasset` 代替数据扩展名），
关卡则是 `Content/**/*.umap`。跳过这一点会在每个 Unreal 项目上找到零个关卡
并报告它们为 NOT STARTED。

**在 Unity 上，内容位于 `Assets/` 下**（精确比较大小写——
`.claude/docs/code-root-resolution.md`），很少位于 `data/` 文件夹中。因此在
Unity 上，下面每个 `assets/…` glob 也要在 `Assets/` 下运行，无需
`data/` 段——对于物品，`Assets/**/items/**`、`Assets/**/Items/**` 和
`Assets/**/*Item*.asset`——数据文件包括 `.asset`（ScriptableObjects）
和 `.prefab`。跳过这一点会在 Unity 项目上找到零个物品、能力、任务和对话
并报告它们为 NOT STARTED。

**关卡 / 区域 / 地图：**
- Glob `assets/**/*.tscn`、`assets/**/*.unity`、`assets/**/*.umap`
- 在**代码根目录**中 Glob 场景文件：`*.tscn`（Godot）、`*.unity`（Unity）；在 Unreal 上，
  改用 `Content/**/*.umap`（见上）。Web 没有场景文件：其关卡是位于 `data/` 或
  `assets/data/` 下 `levels/` 文件夹中的数据文件。按 `.claude/docs/code-root-resolution.md`
  解析根目录。**如果代码根目录无法解析，报告 `NOT ASSESSED — code root unresolved`
  而不是零命中。**
- 在名为 `levels/`、`areas/`、`maps/`、
  `worlds/`、`stages/` 的子目录中查找场景文件
- 统计看起来是关卡/场景定义（而非 UI 场景）的唯一文件数

**敌人 / 角色 / NPC：**
- Glob `assets/data/**/enemies/**`、`assets/data/**/characters/**`
- Glob `<code root>/**/enemies/**`、`<code root>/**/characters/**`
- 查找定义实体属性的 `.json`、`.tres`、`.asset`、`.yaml` 数据文件
- 在角色子目录中查找场景/预制体文件

**物品 / 装备 / 战利品：**
- Glob `assets/data/**/items/**`、`assets/data/**/equipment/**`、
  `assets/data/**/loot/**`
- 查找 `.json`、`.tres`、`.asset` 数据文件

**能力 / 技能 / 法术：**
- Glob `assets/data/**/abilities/**`、`assets/data/**/skills/**`、
  `assets/data/**/spells/**`
- 查找 `.json`、`.tres`、`.asset` 数据文件

**对话 / 交谈 / 过场动画：**
- Glob `assets/**/*.dialogue`、`assets/**/*.csv`、`assets/**/*.ink`
- 在 `assets/data/` 中 Grep 对话数据文件

**任务 / 使命：**
- Glob `assets/data/**/quests/**`、`assets/data/**/missions/**`
- 查找 `.json`、`.yaml` 定义文件

**引擎特定说明（在报告中说明）：**
- 计数是近似值——本技能无法完美解析每种引擎
  格式，也无法区分仅编辑器使用的文件与已发布内容
- 场景文件可能同时包含玩法内容和系统/UI 场景；扫描
  会统计所有匹配并注明此注意事项

---

## 阶段 3 — 缺口报告

生成缺口表：

```
| System | Content Type | Specified | Found | Gap | Status |
|--------|-------------|-----------|-------|-----|--------|
```

**状态类别：**
- `COMPLETE` — Found ≥ Specified（100%+）
- `IN PROGRESS` — Found 为 Specified 的 50–99%
- `EARLY` — Found 为 Specified 的 1–49%
- `NOT STARTED` — Found 为 0

**优先级标记：**
如果满足以下条件，在报告中将系统标记为 `HIGH PRIORITY`：
- 状态为 `NOT STARTED` 或 `EARLY`，且
- 该系统在系统索引中被标记为 MVP 或 Vertical Slice，或
- 系统索引显示该系统正在阻塞下游系统

**汇总行：**
- 指定的内容条目总数（所有 Specified 列值之和）
- 找到的内容条目总数（所有 Found 列值之和）
- 总体缺口百分比：`(Specified - Found) / Specified * 100`

Found 为 `NOT ASSESSED`（代码根目录无法解析）的行没有 Gap 或
Status，绝不为 `NOT STARTED`，且不计入两个总计；汇总中会点名它。

---

## 阶段 4 — 输出

### 完整审计和单系统模式

向用户呈现缺口表和汇总。询问：“我可以将完整报告写入 `docs/content-audit-[YYYY-MM-DD].md` 吗？”

如果同意，写入文件：

```markdown
# Content Audit — [Date]

## Summary
- **Total specified**: [N] content items across [M] systems
- **Total found**: [N]
- **Gap**: [N] items ([X%] unimplemented)
- **Scope**: [Full audit | System: name] — [all GDD sections | required sections only (workflow: standard)]
- **Not audited at this tier**: [counts found only outside the required sections — or "none"; omit at `full`]

> Note: Counts are approximations based on file scanning.
> The audit cannot distinguish shipped content from editor/test assets.
> Manual verification is recommended for any HIGH PRIORITY gaps.

## Gap Table

| System | Content Type | Specified | Found | Gap | Status |
|--------|-------------|-----------|-------|-----|--------|

## HIGH PRIORITY Gaps

[List systems flagged HIGH PRIORITY with rationale]

## Per-System Breakdown

### [System Name]
- **GDD**: `design/gdd/[file].md`
- **Content types audited**: [list]
- **Notes**: [any caveats about scan accuracy for this system]

## Recommendation

Focus implementation effort on:
1. [Highest-gap HIGH PRIORITY system]
2. [Second system]
3. [Third system]

## Unspecified Content Counts

The following GDDs describe content without giving explicit counts.
Consider adding counts to improve auditability:
[List of GDDs and content types with "Unspecified"]
```

写入报告后，询问：

> “你想为其中任何内容缺口创建待办故事吗？”

如果同意：对用户选择的每个系统，建议一个故事标题，并根据缺口大小
引导他们使用 `/create-stories [epic-slug]` 或 `/quick-design`。

### --summary 模式

直接在对话中打印缺口表和汇总。不写入文件。
以如下内容结尾：“运行不带 `--summary` 的 `/content-audit` 以写入完整报告。”

---

## 阶段 5 — 后续步骤

审计之后，推荐价值最高的后续操作：

- 如果任何系统为 `NOT STARTED` 且标记为 MVP → “运行 `/design-system [name]`
  在实现开始前向 GDD 添加缺失的内容数量。”
- 如果总缺口 >50% → “运行 `/sprint-plan` 将内容工作分配到即将到来的冲刺中。”
- 如果任何系统被标记为 HIGH PRIORITY → “为每个 HIGH PRIORITY 缺口运行 `/create-stories [epic-slug]`。”
- 如果使用了 `--summary` → “运行 `/content-audit`（不带参数）以将完整报告写入 `docs/`。”

以与本次运行相符的结论收尾：
- 结论：**COMPLETE** — 内容审计已完成。
- 结论：**NOT ASSESSED — NO DATA** — 某个必需输入缺失（见
  顶部说明）、范围内没有任何内容给出数量（没有注册表条目，且每个 GDD 都是
  “Unspecified”或“无可审计内容数量”），或无法取得 Found 计数
  （`NOT ASSESSED — code root unresolved`）；说明是哪一种，对于缺失的数量
  说明 `/design-system`。绝不要为无法计算缺口的运行打印 COMPLETE。
