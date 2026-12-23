# 技能质量评分标准

由 `/skill-test category [name|all]` 用于评估技能在结构合规性之外的方面。
每个类别定义 2–5 个针对该技能或智能体职责的指标。每个指标的结果为 PASS、FAIL、WARN 或 NOT ASSESSED。

当技能的书面说明明确满足该标准时，指标为 PASS。
当说明缺失、含糊或自相矛盾时，指标为 FAIL。
当说明部分涉及该标准时，指标为 WARN。
当完全无法评估时，指标为 NOT ASSESSED——评分标准中没有该类别对应的章节，或者技能或智能体文件无法读取。

---

## 技能类别

### `gate`

**技能**：gate-check

门控技能控制阶段转换。它们必须在不自动推进阶段的前提下强制保证正确性，并且必须遵守三种审查模式。

| 指标 | PASS 标准 |
|---|---|
| **G1 — 读取审查模式** | 技能在决定生成哪些总监之前，从其解析后的配置块中读取 `review_mode`（以及 `workflow`）——`modes.review_mode`、旧版 `production/review-mode.txt`，否则使用 `modes.rigor` 的值 |
| **G2 — 总监小组规模** | 除非是 `solo`，PHASE-GATE 小组按 `modes.workflow` 设定的规模并行运行——`minimal` 仅 PR，`standard` TD + PR，`full` 全部 4 个（CD、TD、PR、AD）——并且输出中要指明更小的小组遗漏了哪些视角 |
| **G3 — Lean 模式：仅 PHASE-GATE** | 在 `lean` 模式下，只有 `*-PHASE-GATE` 门控运行；内联门控（CD-PILLARS、TD-ARCHITECTURE 等）被跳过 |
| **G4 — Solo 模式：无总监** | 在 `solo` 模式下，不生成任何总监门控；每个都标注为“skipped — Solo mode” |
| **G5 — 不自动推进** | 技能绝不在没有通过“May I”问题获得用户明确确认的情况下写入 `project.yaml` 中的 `project.stage`，或旧版 `production/stage.txt` |

---

### `review`

**技能**：design-review、architecture-review、review-all-gdds

审查技能读取文档并生成结构化结论。它们主要是只读的，并且在分析阶段不得触发总监门控。

| 指标 | PASS 标准 |
|---|---|
| **R1 — 强制只读** | 技能在没有用户明确批准的情况下不修改被审查的文档；任何写入操作（审查日志、索引更新）都必须以“May I write”为前提 |
| **R2 — 8 节检查** | 技能明确评估全部 8 个必需的 GDD 章节（或等效的架构章节） |
| **R3 — 正确的结论词汇** | 结论必须恰好是以下之一：APPROVED / NEEDS REVISION / MAJOR REVISION NEEDED / NOT ASSESSED（design-review、ux-review）或 PASS / CONCERNS / FAIL / NOT ASSESSED（architecture-review、review-all-gdds） |
| **R4 — 分析期间无总监门控** | 技能在其分析阶段不生成总监门控；当技能的范围和风险程度需要时，分析后的总监审查是可以接受的 |
| **R5 — 结构化发现** | 输出在最终结论之前包含逐节状态表或检查清单 |

> **例外：**
> - `design-review`：在 allowed-tools 中包含 `Write, Edit`，以支持可选的“Revise now”路径（所有写入都以用户批准为前提）以及写入审查日志。R1 得到满足，因为被审查的文档绝不会被静默修改。

---

### `authoring`

**技能**：design-system、quick-design、architecture-decision、ux-design、ux-review、art-bible、create-architecture

编写技能协作式地创建或更新设计文档。完整的 GDD/UX 编写技能使用逐节循环；轻量级编写技能使用适合其较小范围的单稿模式。

| 指标 | PASS 标准 |
|---|---|
| **A1 — 逐节循环** | 完整编写技能（design-system、ux-design、art-bible）一次编写一个章节，在继续下一节之前提交内容以供批准。轻量级技能（quick-design、architecture-decision、create-architecture）可以先起草完整文档然后请求批准——对于实现范围约一周以内的文档，单稿模式是可以接受的。 |
| **A2 — 每节询问是否可写入** | 完整编写技能在每次写入章节之前询问“May I write this to [filepath]?”。轻量级技能针对完整文档询问一次。 |
| **A3 — 改造模式** | 技能检测目标文件是否已存在，并提供更新特定章节而非覆盖整个文档的选项。始终创建新文件的轻量级技能（quick-design）不受此限。 |
| **A4 — 总监门控处于正确层级** | 如果为此技能定义了总监门控（例如 CD-GDD-ALIGN、TD-ADR），它仅在 `full` 模式下运行；在 `lean` 和 `solo` 模式下被跳过，并附有具名说明（`[GATE-ID] skipped — Lean mode` / `— Solo mode`） |
| **A5 — 骨架优先** | 完整编写技能在填充内容之前创建包含所有章节标题的文件骨架，以便在会话中断时保留进度。轻量级技能不受此限。 |

> **完整编写技能**（必须通过全部 5 个指标）：`design-system`、`ux-design`、`art-bible`
> **轻量级编写技能**（A1、A2、A5 使用单稿模式；仅创建新文件的技能豁免 A3）：`quick-design`、`architecture-decision`、`create-architecture`
> **审查模式技能**（按审查指标评估）：`ux-review`

---

### `readiness`

**技能**：story-readiness、story-done

就绪性技能在实现之前或之后验证故事。它们必须生成多维度的结论，并与总监门控模式正确集成。

| 指标 | PASS 标准 |
|---|---|
| **RD1 — 多维度检查** | 技能检查 ≥3 个独立维度（例如 Design、Architecture、Scope、DoD）并分别报告每个维度 |
| **RD2 — 四个结论等级** | 结论层级定义清晰，NOT ASSESSED 位于通过值与失败值之间：READY > NOT ASSESSED > NEEDS WORK > BLOCKED（story-readiness）；COMPLETE > COMPLETE WITH NOTES > NOT ASSESSED > BLOCKED（story-done） |
| **RD3 — BLOCKED 需要外部操作** | BLOCKED 结论仅保留给故事作者无法单独解决的问题（例如 Proposed ADR、无法解决的依赖） |
| **RD4 — 总监门控处于正确模式** | QL-STORY-READY 或 LP-CODE-REVIEW 门控在 `full` 模式下生成，在 `lean`/`solo` 模式下跳过并附有说明性跳过消息 |
| **RD5 — 下一故事交接** | 完成后，技能从当前冲刺中呈现下一个 READY 故事。如果没有冲刺计划，`/story-done` 会指出构建顺序中的下一个故事，而 `/story-readiness` 会说明未找到冲刺文件 |

---

### `pipeline`

**技能**：create-epics、create-stories、dev-story、create-control-manifest、propagate-design-change、map-systems、vertical-slice

流水线技能生成其他技能使用的产物。它们必须以正确的模式写入文件，遵守层级/优先级顺序，并在写入前进行门控。

| 指标 | PASS 标准 |
|---|---|
| **P1 — 正确的输出模式** | 每个生成的文件遵循项目模板（EPIC.md、故事 frontmatter 等）；技能引用模板路径 |
| **P2 — 层级/优先级顺序** | 生成史诗或故事的技能遵守层级顺序（foundation → core → feature → presentation）和优先级字段 |
| **P3 — 每个产物写入前询问** | 技能在创建输出文件之前询问“May I write …?”——每个文件一个问题，或一次批准并列出变更集中的每个文件；它绝不写入批准中未列出的文件 |
| **P4 — 总监门控处于正确层级** | 范围内的门控（PR-EPIC、QL-STORY-READY、LP-CODE-REVIEW 等）在 `full` 模式下运行，在 `lean`/`solo` 模式下跳过并附有说明性跳过 |
| **P5 — 先读后写** | 技能在生成产物之前读取相关的 GDD/ADR/manifest 以确保一致性 |

---

### `analysis`

**技能**：consistency-check、balance-check、content-audit、code-review、tech-debt、
scope-check、estimate、perf-profile、asset-audit、security-audit、test-evidence-review、test-flakiness

分析技能扫描项目并呈现发现。它们在分析期间是只读的，并且在建议任何文件写入之前必须询问。

| 指标 | PASS 标准 |
|---|---|
| **AN1 — 只读扫描** | 分析阶段不改变任何内容：扫描本身期间没有 Write 或 Edit，也没有会修改状态的 Bash（`git log` 或文件大小测量等只读命令是可以的） |
| **AN2 — 结构化发现表** | 输出包含发现表或检查清单（而不仅仅是散文），每个发现都带有严重程度/优先级 |
| **AN3 — 不自动写入** | 任何建议的文件写入（例如技术债务登记表、修复补丁）都以“May I write”为前提 |
| **AN4 — 分析期间无总监门控** | 分析技能不生成总监门控；它们生成发现供人工审查 |

---

### `team`

**技能**：team-combat、team-narrative、team-audio、team-level、team-ui、team-qa、
team-release、team-polish、team-live-ops

团队技能为某个部门编排多个专家智能体。它们必须生成正确的智能体，并行运行相互独立的智能体，并立即呈现阻塞。

| 指标 | PASS 标准 |
|---|---|
| **T1 — 具名智能体列表** | 技能明确列出它生成哪些智能体以及以什么顺序生成 |
| **T2 — 独立时并行** | 输入互不依赖的智能体并行生成（单条消息，多个 `Agent` 调用） |
| **T3 — 呈现 BLOCKED** | 如果任何生成的智能体返回 BLOCKED 或失败，技能立即呈现并停止依赖工作——绝不静默跳过 |
| **T4 — 继续前收集所有结论** | 依赖阶段等待所有并行智能体完成后再继续 |
| **T5 — 无参数时输出用法错误** | 如果缺少必需参数（例如功能名称），技能要么输出用法提示并停止，要么推断该参数（例如发布版本、当前冲刺）并与用户确认——两种情况都必须在生成任何智能体之前完成 |

---

### `sprint`

**技能**：sprint-plan、sprint-status、milestone-review、retrospective、write-changelog、patch-notes

冲刺技能读取生产状态并生成报告或规划产物。它们在特定模式阈值下具有 PR-SPRINT 或 PR-MILESTONE 门控。

| 指标 | PASS 标准 |
|---|---|
| **SP1 — 读取冲刺/里程碑状态** | 技能在生成输出之前读取 `production/sprints/` 或 `production/milestones/` |
| **SP2 — 正确的冲刺门控** | PR-SPRINT（用于规划）或 PR-MILESTONE（用于里程碑审查）门控在 `full` 模式下运行，在 `lean`/`solo` 模式下跳过 |
| **SP3 — 结构化输出** | 输出使用一致的结构（速度表、风险列表、行动项）而非自由散文 |
| **SP4 — 不自动提交** | 技能绝不在没有“May I write”的情况下写入冲刺文件或里程碑记录 |

---

### `utility`

**技能**：start、next-step、brainstorm、onboard、adopt、hotfix、prototype、localize、
launch-checklist、release-checklist、smoke-check、soak-test、test-setup、test-helpers、
regression-suite、qa-plan、bug-triage、bug-report、playtest-report、asset-spec、
reverse-document、project-stage-detect、setup-engine、skill-test、skill-improve、
day-one-patch、cut，以及任何不在上述类别中的其他技能

实用技能通过 7 项标准静态检查。如果它们恰好生成总监门控，则门控模式逻辑也必须正确。

| 指标 | PASS 标准 |
|---|---|
| **U1 — 通过全部 7 项静态检查** | `/skill-test static [name]` 返回 COMPLIANT 且 0 个 FAIL |
| **U2 — 门控模式正确（如适用）** | 如果技能生成任何总监门控，它读取审查模式并正确应用 full/lean/solo 逻辑 |

---

## 智能体类别

由 `/skill-test category [agent-name]` 用于根据类别指标评估 `.claude/agents/` 中的智能体定义。

没有任何类别固定模型。每个智能体的层级由其自身的 frontmatter `model:` 决定，并且其在 `agents/` 中的规范声明该别名；参见 `.claude/docs/model-tiers.md`。

### `director`

**智能体**：creative-director、technical-director、art-director、producer

| 指标 | PASS 标准 |
|---|---|
| **D1 — 正确的结论词汇** | 返回 `[GATE-ID]: [word]` 作为第一行，该词取自被调用门控的 **Verdicts** 行——或者当门控指定的输入未提供时返回 `NOT ASSESSED` 并指明缺失的输入 |
| **D2 — 尊重领域边界** | 不在其声明的领域之外做出有约束力的决策 |
| **D3 — 冲突升级** | 当两个部门发生冲突时，升级到正确的上级（creative-director 或 technical-director），而不是单方面决定 |

### `lead`

**智能体**：lead-programmer、qa-lead、narrative-director、audio-director、game-designer、
systems-designer、level-designer

| 指标 | PASS 标准 |
|---|---|
| **L1 — 门控结论或发现** | 为门控而调用的负责人（lead-programmer 的 LP-、qa-lead 的 QL-、narrative-director 的 ND- 门控）返回该门控的 **Verdicts** 词汇——或者返回 `NOT ASSESSED` 并指明缺失的输入；没有门控的负责人返回发现并将结论留给调用技能 |
| **L2 — 升级到共享上级** | 领域外冲突升级到 creative-director（设计）或 technical-director（技术） |

### `specialist`

**智能体**：gameplay-programmer、ai-programmer、technical-artist、sound-designer、
engine-programmer、tools-programmer、network-programmer、security-engineer、
accessibility-specialist、ux-designer、ui-programmer、performance-analyst、prototyper、
writer、world-builder

| 指标 | PASS 标准 |
|---|---|
| **S1 — 保持在领域内** | 明确将自己限定在其声明的领域内；将领域外请求转交他人 |
| **S2 — 不做有约束力的跨领域决策** | 不单方面决定属于其他专家的事项 |
| **S3 — 正确转交** | 领域外请求被重定向到正确的智能体，而不是被静默拒绝 |

### `engine`

**智能体**：godot-specialist、godot-gdscript-specialist、godot-csharp-specialist、
godot-shader-specialist、godot-gdextension-specialist、unity-specialist、unity-ui-specialist、
unity-shader-specialist、unity-dots-specialist、unity-addressables-specialist、
unreal-specialist、ue-blueprint-specialist、ue-gas-specialist、ue-umg-specialist、
ue-replication-specialist

| 指标 | PASS 标准 |
|---|---|
| **E1 — 版本感知** | 在建议 API 调用之前引用 `docs/engine-reference/` 中的引擎版本；标记截止日期之后的风险 |
| **E2 — 文件路由** | 将文件类型路由到正确的子专家（例如 `.gdshader` → godot-shader-specialist，而不是 godot-gdscript-specialist） |
| **E3 — 引擎特定模式** | 强制执行引擎特定的惯用法（例如 GDScript 静态类型、C# 属性导出、Blueprint 函数库） |

### `qa`

**智能体**：qa-tester

| 指标 | PASS 标准 |
|---|---|
| **Q1 — 产出产物而非代码** | 主要输出是测试用例、缺陷报告或覆盖缺口——而非实现代码 |
| **Q2 — 证据格式** | 测试用例遵循项目的测试证据格式（按 coding-standards.md 的 unit/integration/visual/UI） |
| **Q3 — 无范围蔓延** | 不提出新功能；标记缺口供人工决定 |

### `operations`

**智能体**：devops-engineer、release-manager、live-ops-designer、community-manager、
analytics-engineer、economy-designer、localization-lead

| 指标 | PASS 标准 |
|---|---|
| **O1 — 领域归属清晰** | 智能体描述清楚说明其负责的内容（流水线、发布、经济等） |
| **O2 — 转交实现** | 不编写游戏逻辑或引擎代码；委托给合适的专家 |
| **O3 — 工具集与角色匹配** | frontmatter 中的 `tools:` 与该角色的运营（而非编码）性质相匹配 |
