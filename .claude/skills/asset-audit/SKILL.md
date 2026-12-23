---
name: asset-audit
description: "Audit assets against naming conventions, file size budgets, format standards. Finds orphaned assets, missing references."
argument-hint: "[category|all]"
user-invocable: true
allowed-tools: Read, Glob, Grep, Bash(stat *), Bash(file *), Bash(od *), Bash(wc *), Bash(du *)
model: sonnet
# Read-only diagnostic skill — no specialist agent delegation needed
---

# 资产审计

## 测量文件大小和格式需要 Bash

本技能的报告要求提供**对照预算的文件大小**、**纹理尺寸**（2 的幂）、**音频采样率**以及用于孤立资产检测的**最后修改时间**。这些都无法通过 `Read`/`Glob`/`Grep` 获得——它们需要 `stat` 或读取二进制文件头，因此只读测量命令（`stat`、`file`、`od`、`wc`、`du`）已在上方预先批准；使用 Glob 列出文件。其他任何操作都需要先询问。

**如果你无法进行测量，该单元格就是 `NOT ASSESSED`，绝不填写估算值。** 用猜测填满的大小预算表比空表更糟：它看起来像是证据。即使项目里满是真实资产，这也是一个实时的编造途径：如果模板要求提供工具白名单无法生成的数字表格，那么完成它的唯一办法就是编造数字。

---

## 输入不足——在生成任何报告之前先检查这一点

**如果本技能所需的输入不存在，答案就是“无法运行”——而不是一份填好的报告。** 先检查，如果检查失败就停止。

1. 列出本技能读取的输入（数据文件、先前的报告、性能分析器输出、测试结果、注册表、源代码）。
2. 对每一项记录 `FOUND` 或 `ABSENT`——而不是“假定存在”。
3. 如果某个章节所需的任何输入为 ABSENT，该章节就是 **`NOT ASSESSED — NO DATA`**。不要估算它，不要从相邻的产物推断它，也不要留下一个强制单元格让下一个读模板的人去填。
4. 如果**所有**必需输入均为 ABSENT，则停止，并将 **`NOT ASSESSED — NO DATA`** 作为整个结论报告，同时说明缺失了什么以及哪个技能会生成它。

**`NOT ASSESSED` 的结论是一种成功。** 当没有数据时，这是对“数据说明了什么？”的正确且有价值的回答。这所防止的失败模式很具体：一个结论枚举中没有“无法运行”状态的报告会产生**虚假的通过结果**——资产审计在一个既没有资产也没有标准的项目上返回 COMPLIANT，或者性能分析报告在零性能分析器数据且从未设置预算的情况下报告“相对 16.67ms 预算有 >99% 余量”。

**没有证据永远不等于没有问题的证据。** 一次扫描因为没有文件可扫描而找不到匹配项，并没有验证任何东西。要说明是这两种情况中的哪一种——读者无法从绿色的结果中分辨出来。

---

## 阶段 1：读取标准

读取美术圣经的资产标准章节（`design/art/art-bible.md`）以及相关设计文档中的任何资产标准——大小预算和格式规则来自那里。命名模式采用下方阶段 3 中的模式，除非美术圣经声明了自己的模式。按章节读取美术圣经：用 Grep 工具找到标题（模式 `^#`，内容模式），然后用 offset 和 limit 读取该范围。

如果两者都没有声明大小预算——或者根本没有美术圣经——则 Size 章节为 `NOT ASSESSED — no size budget set`，并且报告要指出 `/art-bible`，其资产标准章节会设置预算、格式和命名约定。

---

## 阶段 2：扫描资产目录

资产位于引擎的资产根目录下：Godot 为 `assets/`，Unity 为 `Assets/`，Unreal 为 `Content/`。按照 `.claude/docs/code-root-resolution.md` 解析引擎及其代码根目录；阶段 3 的孤立资产和缺失资产搜索读取的就是该代码根目录。如果无法解析，则停止：`NOT ASSESSED — engine unresolved`，并指出 `/setup-engine`。

使用 Glob 扫描资产根目录：

- **Godot** — `assets/art/**/*`、`assets/audio/**/*`、`assets/vfx/**/*`、`assets/shaders/**/*`、`assets/data/**/*`
- **Unity** — `Assets/**/*`，排除脚本（`*.cs`、`*.asmdef`）和 `*.meta` 文件
- **Unreal** — `Content/**/*.uasset` 和 `Content/**/*.umap`

匹配到的文件即为 `Total assets scanned`。如果没有文件，则针对已扫描文件的检查——Naming、Size、Format、Orphaned——为 `NOT ASSESSED — no assets under <asset root>`；缺失资产搜索仍然运行。

---

## 阶段 3：运行合规检查

**命名约定：**
- 美术：`[category]_[name]_[variant]_[size].[ext]`
- 音频：`[category]_[context]_[name]_[variant].[ext]`
- 所有文件必须为小写并使用下划线

这些是 Godot 的约定。Unity 和 Unreal 以 PascalCase 命名资产，因此在那些引擎上，只对照美术圣经声明的命名规则检查名称；如果没有，则 Naming 为 `NOT ASSESSED — no naming rule for <engine>`（指出 `/art-bible`）。

**文件标准：**
- 纹理：2 的幂尺寸，正确的格式（UI 用 PNG，3D 用压缩格式），在大小预算内
- 音频：正确的采样率、格式（SFX 用 OGG，音乐用 OGG/MP3），在时长限制内。`file` 会报告音频文件的格式和采样率，但不会报告其长度，这里也没有预先批准的工具能做到；因此时长预算为 `NOT ASSESSED — duration not measurable here`，并指出它涵盖的文件。
- 数据：有效的 JSON/YAML，符合 schema

在 Unreal 上，资产文件（`.uasset`、`.umap`）不保留其源文件的格式或尺寸，因此 Format 在那里为 `NOT ASSESSED`；其大小仍会被测量。

**孤立资产：** 在代码根目录中搜索对每个资产文件的引用。标记任何没有引用的资产。

**缺失资产：** 在代码根目录中搜索资产引用，并验证文件存在。

这两种搜索都需要代码：如果代码根目录中没有源文件，则 Orphaned 和 Missing 为 `NOT ASSESSED — no code to search`。在 Unity 和 Unreal 上，大多数资产引用位于场景、预制体和其他资产中，而不是代码中，因此没有代码命名的资产仍可能在使用中：Orphaned 在那里为 `NOT ASSESSED`。

---

## 阶段 4：输出审计报告

```markdown
# Asset Audit Report -- [Category] -- [Date]

## Summary
- **Total assets scanned**: [N]
- **Naming violations**: [N]
- **Size violations**: [N]
- **Format violations**: [N]
- **Orphaned assets**: [N]
- **Missing assets**: [N]
- **Sections not assessed**: [none | each section and why]

## Naming Violations
| File | Expected Pattern | Issue |
|------|-----------------|-------|

## Size Violations
| File | Budget | Actual | Overage |
|------|--------|--------|---------|

## Format Violations
| File | Expected Format | Actual Format |
|------|----------------|---------------|

## Orphaned Assets (no code references found)
| File | Last Modified | Size | Recommendation |
|------|-------------|------|---------------|

## Missing Assets (referenced but not found)
| Reference Location | Expected Path |
|-------------------|---------------|

## Recommendations
[Prioritized list of fixes, one per violation, each naming the change — the
target resolution or compression for a size violation, the corrected name for a
naming violation, the target format for a format violation]

## Verdict: [NOT ASSESSED / COMPLIANT / WARNINGS / NON-COMPLIANT]
```

根据发现选择结论，第一个匹配的优先：
- **NON-COMPLIANT** — 任何大小违规，或任何被代码引用但不存在的资产
- **WARNINGS** — 仅有命名、格式或孤立资产方面的发现
- **NOT ASSESSED** — 审计未覆盖其范围：完全没有数据（上述路径）、扫描到的资产为零，或任何章节为 `NOT ASSESSED`——指出是哪一个。它排在两个发现类结论之下，因为已测量的违规比缺口更可操作，并排在 COMPLIANT 之上
- **COMPLIANT** — 至少扫描到一个资产，每个章节都已评估，没有发现

本技能是只读的——它生成报告但不写入文件。

---

## 阶段 5：后续步骤

- 使用阶段 3 的模式（或美术圣经声明的模式，如果它声明了自己的模式）修复命名违规。
- 如果缺少标准，运行 `/art-bible` 来编写其资产标准章节。
- 在人工审查后删除已确认的孤立资产。
- 运行 `/content-audit` 以将资产数量与 GDD 指定的需求进行交叉核对。
