# 总监关卡 — 共享评审模式

所有总监与负责人评审关卡的索引。技能引用本索引中的关卡 ID，而不是内联嵌入提示词——从而在提示词需要更新时消除偏差。每个关卡的完整定义（触发条件、需传递的上下文、提示词、裁决）都存放在 `.claude/docs/director-gates/` 下以其关卡 ID 小写命名的独立文件中。

**适用范围**：全部 7 个制作阶段（概念 → 发布）、全部 3 位 Tier 1 总监、所有关键 Tier 2 负责人。任何技能、团队编排器或工作流都可以调用这些关卡。

**当技能为某个关卡生成总监时，它绝不能自己读取关卡定义文件。请在 `Agent` 提示词中包含关卡定义文件路径，并指示总监代理先读取它，然后只传递该关卡所在行要求的上下文字段。关卡定义由被生成的代理在其自身的上下文窗口中读取。**

---

## 关卡索引

按前缀区分代理：`CD-` creative-director · `TD-` technical-director · `PR-` producer · `AD-` art-director · `LP-` lead-programmer · `QL-` qa-lead · `ND-` narrative-director。以下定义文件位于 `.claude/docs/director-gates/`；每个文件的头部都标明了其代理的模型层级。

| 关卡 ID | 用途 | 定义文件 |
|---------|---------|-----------------|
| CD-PILLARS | 支柱定义后的支柱压力测试 | cd-pillars.md |
| CD-GDD-ALIGN | 系统 GDD 编写后的 GDD 支柱对齐检查 | cd-gdd-align.md |
| CD-SYSTEMS | `/map-systems` 之后的系统分解愿景检查 | cd-systems.md |
| CD-NARRATIVE | 故事/设定文档的叙事一致性 | cd-narrative.md |
| CD-PLAYTEST | 对试玩报告的玩家体验验证 | cd-playtest.md |
| CD-PHASE-GATE | 阶段转换时的创意就绪度 | cd-phase-gate.md |
| TD-SYSTEM-BOUNDARY | GDD 编写前的系统边界评审 | td-system-boundary.md |
| TD-FEASIBILITY | 早期概念风险的技术可行性 | td-feasibility.md |
| TD-ARCHITECTURE | 主架构文档签核 | td-architecture.md |
| TD-ADR | 单个 ADR 在 Accepted 之前的评审 | td-adr.md |
| TD-ENGINE-RISK | 针对截止日期后 API 的引擎版本风险 | td-engine-risk.md |
| TD-PHASE-GATE | 阶段转换时的技术就绪度 | td-phase-gate.md |
| TD-MANIFEST | 控制清单写入前的评审 | td-manifest.md |
| TD-CHANGE-IMPACT | 设计变更影响评估评审 | td-change-impact.md |
| PR-SCOPE | 范围与时间线验证 | pr-scope.md |
| PR-SPRINT | 冲刺计划可行性评审 | pr-sprint.md |
| PR-MILESTONE | 里程碑风险评估 | pr-milestone.md |
| PR-EPIC | 故事拆分前的史诗结构可行性 | pr-epic.md |
| PR-PHASE-GATE | 阶段转换时的制作就绪度 | pr-phase-gate.md |
| AD-CONCEPT-VISUAL | 支柱锁定后的视觉识别锚点 | ad-concept-visual.md |
| AD-ART-BIBLE | 资产制作前的美术圣经签核 | ad-art-bible.md |
| AD-PHASE-GATE | 阶段转换时的视觉就绪度 | ad-phase-gate.md |
| LP-FEASIBILITY | 架构的实现可行性 | lp-feasibility.md |
| LP-CODE-REVIEW | 对已实现故事的代码评审 | lp-code-review.md |
| QL-STORY-READY | 冲刺前验收标准的可测试性 | ql-story-ready.md |
| QL-TEST-COVERAGE | 单个故事关闭前的测试覆盖率评审（`/story-done`） | ql-test-coverage.md |
| ND-CONSISTENCY | 写作者交付物的叙事一致性 | nd-consistency.md |
| AD-VISUAL | 美术/技术美术决策的视觉一致性 | ad-visual.md |

---

## 评审模式

评审强度控制关卡是否运行。

**全局配置**：`project.yaml` 中的 `modes.review_mode` —— 单个词：`full`、`lean` 或 `solo`。旧版回退：`production/review-mode.txt`（单行，相同取值）；两者同时存在时以 `project.yaml` 为准。`/start` 从不写入它：若未设置，则跟随 `modes.rigor`（`minimal` → `solo`，`standard` → `lean`，`full` → `full`）。仅在需要时通过 `/project-settings modes.review_mode=<value>` 显式设置。

**单次运行覆盖**：任何使用关卡的技能都接受 `--review [full|lean|solo]`，仅覆盖该次运行的全局配置。

| 模式 | 运行内容 |
|------|-----------|
| `full` | 所有关卡启用——每个工作流步骤都经过评审 |
| `lean` | 仅 PHASE-GATE（`/gate-check`）——跳过各技能级关卡。即 `rigor: standard` 的取值 |
| `solo` | 任何地方都不运行总监关卡（游戏开发马拉松、原型、最高速度）。**默认**——即 `rigor: minimal` 的取值 |

**一个例外：** 只要 narrative-director 在团队中，`/team-narrative` 在任何评审模式下都会运行 ND-CONSISTENCY——它是该流水线唯一的叙事一致性检查，而非可选评审。

---

## 调用模式（复制到任何技能中）

**强制要求：在每次生成关卡之前先应用评审模式。**

该值已经解析完成——技能调用
`` !`bash "${CLAUDE_SKILL_DIR}/../../hooks/yaml-helper.sh" resolve_config --keys review_mode` ``
（并具备相应的 `allowed-tools` 授权——参见 `config-resolution.md`），并从输出的块中读取 `review_mode`。**不要**在此处重新推导它。完整链路（`project.local.yaml` → `project.yaml` → `production/review-mode.txt` → `modes.rigor` 展开，`standard`→`lean`）、其默认值及其失败模式在 `.claude/docs/config-resolution.md` 中有详细说明，并由配置测试套件覆盖。

如果技能接受内联的 `--review [mode]` 参数，它会覆盖该次运行解析出的值。

应用解析出的模式：
- `solo` → **跳过所有关卡**。记录：`[GATE-ID] skipped — Solo mode`
- `lean` → **除非这是 PHASE-GATE（CD-PHASE-GATE、TD-PHASE-GATE、PR-PHASE-GATE、AD-PHASE-GATE），否则跳过**。记录：`[GATE-ID] skipped — Lean mode`
- `full` → 照常生成

> **PHASE-GATE 面板宽度是第二个独立维度。** `review_mode` 决定四个 PHASE-GATE 是否运行；`modes.workflow` 决定其中运行几个——`minimal` → 仅 PR，`standard` → TD + PR，`full` → 全部四个。该规则及其理由位于 `/gate-check` 第 4b 节，它是唯一生成 PHASE-GATE 的技能。本索引中的其他关卡都是单总监关卡，不受影响。宽度从不软化裁决：下面的升级规则对实际运行者同样适用。

```
# Apply mode check, then:
Spawn `[agent-name]` via `Agent`:
- Gate: [GATE-ID] — `Agent` prompt instructs the agent to read
  `.claude/docs/director-gates/[gate-id].md` FIRST (parent must not read it)
- Context: [fields under that gate's **Context to pass**]
- Await the verdict before proceeding.
```

对于并行生成（在同一关卡点生成多位总监）：对每个关卡应用模式检查，然后同时生成所有存活的代理——在等待任何结果之前发出所有 `Agent` 调用；在继续之前收集所有裁决。

---

## 标准裁决格式

每个关卡返回其三种裁决之一——或在无法判断时返回 NOT ASSESSED。技能必须处理全部四种。三个判断词由各关卡自行定义——其定义文件的 **Verdicts** 行是权威依据——下表中的行是其含义（TD-FEASIBILITY 的 VIABLE / CONCERNS / HIGH RISK，PR-MILESTONE 的 ON TRACK / AT RISK / OFF TRACK）。NOT ASSESSED 在每个关卡中都是同一个词，因此没有 Verdicts 行会列出它：

| 裁决 | 含义 | 默认操作 |
|---------|---------|----------------|
| **APPROVE / READY** | 无问题。继续。 | 继续工作流 |
| **CONCERNS [list]** | 存在问题但不阻塞。 | 通过 `AskUserQuestion` 向用户呈现——选项：`Revise flagged items` / `Accept and proceed` / `Discuss further`。Revise flagged items：由起草该章节的专家重新起草；修订经过技能正常的先批准后写入步骤，并在头部记录 `REVISED [date]`。 |
| **REJECT / NOT READY [blockers]** | 存在阻塞问题。不要继续。 | 向用户呈现阻塞项。在解决之前不要写入文件或推进阶段。 |
| **NOT ASSESSED [what was missing]** | 关卡指定的某个输入缺失或无法读取，因此未作出判断。 | 指明缺失的内容。绝不要将其视为 APPROVE/READY：补充输入并重新运行关卡，或记录 NOT ASSESSED 并让技能自身的裁决反映这一点。 |

**排序**：NOT ASSESSED 位于 REJECT / NOT READY 和 CONCERNS 之下，位于 APPROVE / READY 之上——已知问题比未知问题更可操作，而一个无法查看的关卡并未批准任何东西。如果总监发现了问题同时又缺少输入，则以其问题对应的词作答，并在理由中指明缺失的输入。技能报告为缺失的产物是信息，而非缺失的输入。在阶段关卡中，目标阶段所要求的产物缺失是一项发现（NOT READY 或 CONCERNS）；而 `/gate-check` 以“在 [phase] 之前不预期”或“在 `workflow: [tier]` 下不要求”放行的产物则不是发现——阶段关卡评判的是即将进入的阶段是否就绪，而非更晚的阶段。

**升级规则**：当多位总监并行生成时，按该排序应用最严格的裁决——一个 NOT READY 覆盖所有 READY 裁决，一个 NOT ASSESSED 则使结果无法成为 READY。

---

## 记录关卡结果

关卡解决后，在相关文档的状态头部记录裁决：

```markdown
> **[Director] Review ([GATE-ID])**: APPROVED [date] / CONCERNS (accepted) [date] / REVISED [date] / NOT ASSESSED [date] — [missing input]
```

对于阶段关卡，视情况记录在 `docs/architecture/architecture.md` 或 `production/session-state/active.md` 中。

---

## 并行关卡协议

在需要多位总监的检查点（最常见于 `/gate-check`）：

```
Spawn in parallel (issue all `Agent` calls before waiting for any result):
creative-director → CD-PHASE-GATE, technical-director → TD-PHASE-GATE,
producer → PR-PHASE-GATE, art-director → AD-PHASE-GATE

Collect every verdict from the directors that ran, then apply escalation rules:
- Any NOT READY / REJECT → overall verdict minimum FAIL
- Any CONCERNS → overall verdict minimum CONCERNS
- Any NOT ASSESSED (and no NOT READY / REJECT or CONCERNS) → overall verdict at best NOT ASSESSED
- All READY / APPROVE → eligible for PASS (still subject to artifact checks)
```

---

## 各阶段的关卡覆盖

| 阶段 | 必需关卡 | 可选关卡 |
|-------|---------------|----------------|
| **概念** | CD-PILLARS, AD-CONCEPT-VISUAL | TD-FEASIBILITY, PR-SCOPE |
| **系统设计** | TD-SYSTEM-BOUNDARY, CD-SYSTEMS, PR-SCOPE, CD-GDD-ALIGN（每个 GDD） | ND-CONSISTENCY, AD-VISUAL, TD-CHANGE-IMPACT（GDD 修订时） |
| **技术设置** | TD-ARCHITECTURE, TD-ADR（每个 ADR）, TD-MANIFEST, LP-FEASIBILITY, AD-ART-BIBLE | TD-ENGINE-RISK |
| **预制作** | PR-EPIC, QL-STORY-READY（每个故事）, PR-SPRINT, PHASE-GATE 面板（通过 gate-check——`minimal` 时 PR，`standard` 时 TD + PR，`full` 时全部四个） | CD-PLAYTEST |
| **制作** | LP-CODE-REVIEW（每个故事）, QL-STORY-READY, PR-SPRINT（每个冲刺）, QL-TEST-COVERAGE（每个故事，通过 `/story-done`） | PR-MILESTONE, AD-VISUAL, TD-CHANGE-IMPACT（GDD 修订时） |
| **打磨** | CD-PLAYTEST, PR-MILESTONE | AD-VISUAL |
| **发布** | PHASE-GATE 面板（通过 gate-check——`minimal` 时 PR，`standard` 时 TD + PR，`full` 时全部四个） | — |
