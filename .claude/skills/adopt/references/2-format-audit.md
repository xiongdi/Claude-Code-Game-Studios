# /adopt — 阶段 2：格式审计

> 属于 `/adopt` 的一部分。`SKILL.md` 说明了何时阅读本文件；它解析出的设置以及其后续标题下的规则在此仍然适用。

## 阶段 2：格式审计

**本文件内容：**

- 2a：GDD 格式审计
- 2b：ADR 格式审计
- 2c：systems-index.md 格式审计
- 2d：故事格式审计
- 2e：基础设施审计
- 2f：项目配置审计
- 2g：v1.0 迁移检查

对于范围内的每种工件类型（基于参数模式**以及解析出的工作流层级**），不仅要检查文件是否存在，还要检查其是否包含模板所要求的内部结构。在 `minimal` 层级下，将审计范围限定为 `design/game-brief.md`——不要审计 GDD、ADR 或 UX 规范（它们不在预期之内）。步骤 2e（仅 Engine 参考行）、2f（项目配置）和 2g（v1.0 迁移检查）在每个层级都会运行。

### 2a：GDD 格式审计

**以确定性方式收集章节存在情况——不要通过阅读 GDD 来统计标题。** 对于阶段 1 中发现的每个 GDD，将其路径显式传递给结构检查脚本：

```
Bash: bash .claude/scripts/gdd-structure-check.sh [path-to-gdd]
```

**一次传递一个路径；不要不带参数调用它。** 无参数形式只扫描 `design/gdd/`，而棕地项目的 GDD 并不保证位于该目录——请传递阶段 1 找到的任何路径。脚本会为每个文件打印一个 `PRESENT:` 列表，并在适用时打印一个 `ABSENT:` 列表。它只报告**存在情况**，不做 REQUIRED/ADVISORY 判断（那是下面的层级逻辑），并且它已经接受 `## Detailed Design` 作为满足 `Detailed Rules` 要求，因此不要将该别名标记为缺失。

如果脚本对某个路径打印 `Not found:` 或报错，那是**发现失败，而非格式缺口**——将其报告为“无法审计 [path]”，并且不要将其计为缺失章节的发现。

**然后对每个文件的 PRESENT/ABSENT 列表应用上面解析出的工作流层级。** 哪些章节是**必需的**（缺失 = 缺口）与**建议性的**（缺失 = 仅供参考）：
- **`full`** —— 全部 8 个章节均为必需。
- **`standard`** —— 5 个必需章节（Overview、Detailed Rules、Edge Cases、Dependencies、Acceptance Criteria）+ 对于任何定义数值规则（速率、曲线、阈值、成本——系统的 `Category` 只是提示，而非判断依据）的系统，Formulas 为必需；Player Fantasy 和 Tuning Knobs 为建议性。
- **`minimal`** —— 不预期存在 GDD；改为对照 `.claude/docs/templates/game-brief.md` 审计 `design/game-brief.md`：六个必需字段均存在且不是占位符（1.3.0 之前的简报中 Features 为 MVP）；其他行均为建议性。任何确实存在的 GDD 都按 `standard` 标准检查，且为建议性。

脚本的 8 个规范标签为：Overview、Player Fantasy、Detailed Rules、Formulas、Edge Cases、Dependencies、Tuning Knobs、Acceptance Criteria。

报告为 PRESENT 的章节仍可能是一个空标题。对于每个 GDD，还要通过定向 grep（而非完整阅读）记录：
- 仅含占位符的章节——脚本的 `PLACEHOLDER:` 行会列出仅包含 `[To be designed]` 或为空的现有章节；单行存根正文在效果上相同，因此请抽查较短的章节。
- `**Status**:` 头部字段——`Grep pattern="^>?[[:space:]]*\*\*Status\*\*:"`。有效值：`Draft`、`In Design`、`Designed`、`In Review`、`Approved`、`Implemented`、`Needs Revision`。

> **`>?` 是关键，`Draft`/`Implemented` 同样关键。** 两个生成器都将该字段写在引用块内——`.claude/docs/templates/game-design-document.md` 和 `/design-system` 都会生成 `> **Status**: …`——因此以 `^\*\*Status\*\*:` 为锚点将匹配不到任何内容，并把*每一个*符合模板的 GDD 都报告为缺少 Status。模板自身的值列表提供了 `Draft` 和 `Implemented`，因此两者都必须算作有效。

### 2b：ADR 格式审计

对于找到的每个 ADR 文件，检查以下关键章节：

| 章节 | 缺失时的影响 |
|---|---|
| `## Status` | **BLOCKING** —— `/story-readiness` 的 ADR 状态检查会静默通过所有内容 |
| `## ADR Dependencies` | HIGH —— `/architecture-review` 中的依赖排序会失效 |
| `## Engine Compatibility` | HIGH —— 截止日期后的 API 风险未知 |
| `## GDD Requirements Addressed` | MEDIUM —— 可追溯性矩阵失去覆盖 |
| `## Performance Implications` | LOW —— 非流水线关键 |

对于每个 ADR，记录：哪些章节存在、哪些缺失、若 Status 章节存在则记录当前 Status 值。

### 2c：systems-index.md 格式审计

如果 `design/gdd/systems-index.md` 存在：

1. **带括号的状态值** —— Grep 查找任何包含括号的 Status 单元格：`"Needs Revision ("`、`"In Progress ("` 等。这些会破坏 `/gate-check`、`/create-stories` 和 `/architecture-review` 中的精确字符串匹配。**BLOCKING。**

2. **有效状态值** —— 检查 Status 列的值是否仅来自：`Not Started`、`In Progress`、`In Review`、`Designed`、`Approved`、`Needs Revision`。标记任何无法识别的值。

3. **列结构** —— 检查表格是否至少包含：System name、Layer、Priority、Status 列。缺少列会降低技能功能。

### 2d：故事格式审计

对于找到的每个故事文件：

- **`Manifest Version:` 字段** —— 故事头部中是否存在？（LOW —— 若缺失则自动通过）
- **TR-ID 引用** —— 故事是否包含 `TR-[a-z]+-[0-9]+` 模式？（MEDIUM —— 无陈旧性跟踪）
- **ADR 引用** —— 故事是否至少引用一个 ADR？（检查 `ADR-` 模式）
- **Status 字段** —— 是否存在且可读？
- **验收标准** —— 故事是否有复选框列表（`- [ ]`）？

### 2e：基础设施审计

| 工件 | 路径 | 缺失时的影响 |
|---|---|---|
| TR 注册表 | `docs/architecture/tr-registry.yaml` | HIGH —— 没有稳定的需求 ID |
| 控制清单 | `docs/architecture/control-manifest.md` | HIGH —— 故事没有层级规则 |
| 清单版本戳 | 清单头部：`Manifest Version:` | MEDIUM —— 陈旧性检查失效 |
| 冲刺状态 | `production/sprint-status.yaml` | MEDIUM —— `/sprint-status` 回退到 markdown |
| 阶段文件 | `project.yaml` 中的 `project.stage`（回退 `production/stage.txt`） | MEDIUM —— 阶段自动检测不可靠 |
| 引擎参考 | `docs/engine-reference/[engine]/VERSION.md` | HIGH —— ADR 引擎检查失效 |
| 架构可追溯性 | `docs/architecture/requirements-traceability.md` | MEDIUM —— 没有持久化矩阵 |

在 `workflow: minimal` 下，仅 Engine 参考行适用。TR 注册表、控制清单及其版本戳、冲刺状态、阶段文件和可追溯性矩阵不在最小路径上，因此它们的缺失不算缺口。

### 2f：项目配置审计

读取 `project.yaml`（主要配置存储）和 `.claude/docs/technical-preferences.md`（旧版镜像）。如果任一来源具有真实值，则该设置视为已配置（在 technical-preferences.md 中，`[TO BE CONFIGURED]` 表示未配置）：
- `engine.name`/`version`/`language`/`rendering`/`physics`（否则为 Engine/Language/Rendering/Physics 字段）→ 若两者均未配置则为 HIGH（ADR 技能失败）
- `naming.*`（否则为 Naming conventions）→ MEDIUM
- `performance.*`（否则为 Performance budgets）→ MEDIUM
- Forbidden Patterns、Allowed Libraries（仅 technical-preferences.md——未迁移到 project.yaml）→ LOW（按设计初始为空）

### 2g：v1.0 迁移检查

当仓库根目录下不存在 `project.yaml`，且至少存在一个旧版文件时，该项目即为**需要迁移的 v1.0 项目**：`production/stage.txt`、`production/review-mode.txt`，或包含真实值的 `.claude/docs/technical-preferences.md`。

“真实值”是指转换器实际迁移的键之一——Engine、Language、Rendering、Physics、命名、平台和性能字段、Framework 或 specialists。而不仅仅是“某个条目已填写”：随附模板自带一个从不迁移的散文默认值（`- **Required Tests**: …`），若将其计入，会使每个全新克隆都被读作 v1.0 项目。

不要手动迁移。运行转换器，它是确定性的，并由框架自身的测试套件覆盖：

```bash
bash .claude/scripts/migrate-v1-config.sh --dry-run
```

试运行不写入任何内容；记录它列出的内容以供报告使用。不要在审计期间运行转换器——阶段 2 静默读取。该迁移在阶段 3 中被归类为 BLOCKING，位于计划之首，并且**阶段 7 将其作为第一个操作提供**：报告试运行列出的内容，然后询问“我可以运行转换器吗？它会写入 `project.yaml` 和 `production/migration-report.md`。”如果用户批准，则不带 `--dry-run` 运行它。它会写入 `project.yaml` 以及 `production/migration-report.md`，并且**不删除任何内容**——整个操作可通过 `git checkout` 保持可逆。

然后告诉用户在运行以下命令之前阅读 `production/migration-report.md`：

```bash
bash .claude/scripts/migrate-v1-config.sh --finalize
```

`--finalize` 仅在证明其值已存在于 `project.yaml` 中后才会删除旧版文件；若不匹配，则不删除任何内容并以退出码 4 退出。它从不删除 `technical-preferences.md`，因为该文件仍保存着 Forbidden Patterns 和 Allowed Libraries。

**如果脚本以退出码 3 拒绝**，不要绕过它。退出码 3 表示以下两种情况之一，消息会说明是哪一种：

- **值不一致** —— 存在两个事实来源，且无法知道用户最后编辑的是哪一个。将其呈现出来，让用户决定。
- **已存在 `production/migration-report.md`** —— 此处已运行过迁移，因此这些是迁移后的遗留物，下一步是 `--finalize`，而不是再次 `migrate`。

两个文件仅仅*存在*并不构成退出码 3，且不得报告为冲突：`/start` 在每个新的 v1.1 项目上都会写入 `production/stage.txt` 作为镜像，因此一致是正常状态。脚本会输出 `the legacy files mirror it (values agree)` 并以退出码 0 退出。

在阶段 3 中归类为 **BLOCKING**：在迁移运行之前，每个技能都通过旧版回退链读取配置，且 v1.1 设置不可用。

---
