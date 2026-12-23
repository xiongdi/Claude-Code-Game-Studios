# /architecture-decision — 交接契约

## 在流水线中的角色
通过引导协作式设计会话、交叉引用引擎参考库和现有架构立场，并将结构完整的 ADR 文件以 `Proposed` 状态写入 `docs/architecture/`，来撰写新的架构决策记录（ADR）。其 `accept` 模式是通往 `Accepted` 的唯一途径，而接受状态正是解除依赖该决策的故事和史诗阻塞的关键。

运行过程中的两项检查会输出 `NOT ASSESSED` 而非静默通过，阅读最终 ADR 的读者应当预期到它们：**引擎验证**（当未配置引擎时——`engine.name` 未设置且无旧版回退），以及 **GDD 同步**（当引用的设计文档无法读取时）。一项什么都不说的跳过检查，与一项通过的检查无法区分。

## 所需输入

### 必须存在的文件
| 文件 | 必需字段 / 章节 | 只读？ |
|------|---------------------------|-----------|
| `docs/engine-reference/[engine]/VERSION.md` | 引擎名称 + 版本、LLM 知识截止日期、各领域的截止后风险等级 | 是 |
| `docs/engine-reference/[engine]/modules/[domain].md` | 领域特定的 API 参考（若决策所属领域存在则读取） | 是 |
| `docs/engine-reference/[engine]/breaking-changes.md` | 相关领域中的截止后破坏性变更 | 是 |
| `docs/engine-reference/[engine]/deprecated-apis.md` | 新 ADR 中不得引用的 API | 是 |
| `docs/registry/architecture.yaml` | 所有现有架构立场（状态所有权、接口契约、禁止模式、性能预算）——在设计开始前检查冲突 | 是 |
| `docs/architecture/`（现有 ADR） | 扫描以确定下一个顺序 ADR 编号 | 是 |
| `design/gdd/[system].md`（与决策相关的 GDD） | 促成该决策的具体规则、公式、性能约束或集成点 | 是 |
| `project.yaml` | `engine.name` —— 推导出用于验证（步骤 5.5）的主专家（`<engine>-specialist`） | 是 |
| `.claude/docs/technical-preferences.md` | `Engine Specialists` 章节 —— 旧版回退，仅在 `project.yaml` 中 `engine.name` 缺失或为空时使用 | 是 —— 仅在 `engine.name` 缺失时必需 |

### 前置条件
- 必须已配置引擎（`docs/engine-reference/[engine]/VERSION.md` 必须存在）——若不存在，技能会提示先运行 `/setup-engine`
- 在步骤 0 继续之前，用户必须提供决策的标题或主题（若未给出参数，技能会询问）
- 若处于**改造模式**（`retrofit [path]` 参数），目标 ADR 文件必须已存在于磁盘上
- 与 `docs/registry/architecture.yaml` 中已注册架构立场的任何冲突，必须在起草 ADR 之前解决或明确接受为例外（步骤 3a 是阻塞性关卡）

## 产生的输出

### 写入的文件
| 文件 | 保证的字段 / 章节 | 备注 |
|------|------------------------------|-------|
| `docs/architecture/adr-NNNN-[slug].md` | `## Status`、`## Date`、`## Engine Compatibility`（包含引擎、领域、知识风险、截止后 API、所需验证的表格）、`## ADR Dependencies`（包含依赖、启用、阻塞、排序说明的表格）、`## Context`（问题陈述、约束、需求）、`## Decision`（+ 架构图 + 关键接口）、`## Alternatives Considered`、`## Consequences`（正面、负面）、`## Risks`、`## GDD Requirements Addressed`（表格）、`## Performance Implications`、`## Migration Plan`、`## Validation Criteria`、`## Related` | 在用户批准后创建（"May I write this ADR to docs/architecture/adr-NNNN-[slug].md?"） |
| `docs/registry/architecture.yaml` | 从 ADR 推导出的新立场条目（状态所有权、接口契约、性能预算、禁止模式）；若被覆盖，现有条目标记为 `status: superseded_by` | 在另行获得用户批准后追加（"May I update docs/registry/architecture.yaml with these N new stances?"） |

### 输出保证
- ADR 编号是 `docs/architecture/` 中现有最高 `adr-NNNN-*` 文件名之后的下一个顺序整数
- `## Status` 始终存在。撰写时写入 `Proposed`；改造模式写入用户给出的状态，但 `Accepted` 的回答会写为 `Proposed` 并移交给接受模式。只有接受模式在其依赖检查及用户确认之后才写入 `Accepted`
- `## Engine Compatibility` 始终使用引擎参考文档中经过验证的数据填充——当领域带有 MEDIUM 或 HIGH 风险时，绝不单独依赖训练数据
- `## GDD Requirements Addressed` 始终存在（若没有 GDD 促成该决策，则记录该决策将约束或启用哪些 GDD）
- `## ADR Dependencies` 始终存在（若无排序约束，字段设为 "None"）
- 若已配置引擎专家，引擎专家验证（步骤 5.5）会在文件写入前运行；专家发现的阻塞性问题会导致 Decision 章节在保存前被修订

## 不可变性规则
- 读取但不修改：`docs/architecture/` 中的所有现有 ADR 文件（包括改造模式——现有章节绝不被触碰）、`design/gdd/` 中的所有 GDD 文件、`docs/engine-reference/**`、`project.yaml`、`.claude/docs/technical-preferences.md`（旧版回退）
- 修改：`docs/architecture/adr-NNNN-[slug].md`（创建新文件；或在改造模式中追加缺失章节）、`docs/registry/architecture.yaml`（仅追加；现有条目获得 `status: superseded_by` 标注，绝不删除或重写）
- 在改造模式中：仅追加缺失的章节——绝不修改目标 ADR 文件中已存在的任何章节

## 硬性约束（绝不违反）
- 未经用户明确确认，绝不设置 `Status: Accepted`——创建时的默认值始终是 `Status: Proposed`
- **接受途径：`/architecture-decision accept ADR-NNNN`** —— 唯一设置 `Accepted` 的路径。当某个依赖仍为 Proposed 时它会拒绝，并且无论 `modes.automation` 如何都会提示确认。改造模式中对已生效决策的 `Accepted` 回答会写为 `Proposed` 并移交给此途径。没有此途径，接受状态将由十个技能各自强制执行，按下方权限归属，却无人可达。
- **接受权限：用户，或经用户明确确认的 `technical-director` —— 无其他代理，且非本技能自行决定。** 记录于此是因为每个消费者都强制执行接受的后果，而没有这一行就无人说明谁能产生它。这缩小了*谁*可以设置该字段的范围；它并未放宽上述确认规则。
- 绝不分配已被使用的 ADR 编号——始终先扫描 `docs/architecture/` 并使用下一个顺序编号
- 若存在冲突，绝不越过架构立场冲突检查（步骤 3a）——暴露冲突并要求在起草前解决或明确确认例外
- 绝不在 Decision 或 Key Interfaces 章节中引用 `docs/engine-reference/[engine]/deprecated-apis.md` 中列出的 API
- 未经询问绝不写入 ADR 文件："May I write this ADR to docs/architecture/adr-NNNN-[slug].md?"
- 未经另行询问绝不写入 `docs/registry/architecture.yaml`："May I update docs/registry/architecture.yaml with these N new stances?"
- 在改造模式中：绝不修改任何现有章节——仅追加缺失的章节

## 下游技能期望
**后续技能：** `/create-epics`、`/create-stories`、`/dev-story`、`/architecture-review`

### `/create-epics` 读取 ADR 时期望：
- `## Status` 字段——其值必须为 `Accepted`，史诗才能引用它
- `## GDD Requirements Addressed` 表格——用于将史诗链接到 GDD 可追溯性
- `## Engine Compatibility` 章节——在技术设置 → 预制作关卡期间检查

### `/create-stories` 读取 ADR 时期望：
- `### Implementation Guidelines`（位于 `## Decision` 下）——程序员代理遵循的具体 "必须 / 绝不" 模式；ADR 模板包含此子章节
- `## ADR Dependencies` 表格——引用仍为 `Proposed` 的 `Depends On` ADR 的故事会自动设为 `Status: Blocked`

### `/dev-story` 读取 ADR 时期望：
- `## Decision`（全文，逐字——非摘要）
- `### Implementation Guidelines`（位于 `## Decision` 下，逐字）
- `## Engine Compatibility`（截止后 API 风险、所需验证）
- `## ADR Dependencies`（用于检测此 ADR 的依赖是否未解决）

### `/architecture-review` 读取 ADR 时期望：
- 所有必需章节均存在（它会标记缺口）
- `## Status` 已设置（覆盖率矩阵所需）
- `## Engine Compatibility` 已标注正确的引擎版本

## 已知脆弱点
- 若 ADR 编号扫描遗漏了某个文件（例如 `docs/architecture/` 子目录中的文件或使用非标准命名模式的文件），可能会分配重复编号——所有 ADR 文件必须遵循 `adr-NNNN-[slug].md` 命名约定，并位于 `docs/architecture/` 顶层
- 接受模式仅当故事文件（位于 `production/epics/` 下）包含 `/create-stories` 所写入的任一形式的 Blocked Status 行（`> **Status**: Blocked`、`**Status:** Blocked`、`Status: Blocked`）且包含此 ADR 的 id 时，才会将故事从 `Blocked` 移至 `Ready`。一个因等待此 ADR 而被阻塞、却从未写明其 id 的故事不会被找到，并会保持 `Blocked` 直到被手动更新
- `## GDD Requirements Addressed` 表格根据用户在协作会话期间告知技能的内容填充；若用户不知道哪些 GDD 促成了该决策，此表格可能不完整——`/create-epics` 和 `/gate-check` 都依赖此链接关系实现可追溯性
- 引擎专家验证（步骤 5.5）仅在**两个**来源均未设置时跳过——`project.yaml` 中 `engine.name` 缺失或为空 **且** `.claude/docs/technical-preferences.md` 仍为 `[TO BE CONFIGURED]`。仅通过 `project.yaml` 配置的项目**确实**会获得专家验证。当两者均未设置时，截止后引擎 API 风险在 ADR 写入前不会被捕获
- `docs/registry/architecture.yaml` 按设计为仅追加；若某立场条目永久失效（未被另一 ADR 取代），必须手动移除——没有清理机制
- 在改造模式中，若现有 ADR 的章节存在但为空（例如 `## Status` 标题下无值），技能会将该章节视为存在且不填充——空的 Status 对 `/story-readiness` 等下游技能实际上不可见
