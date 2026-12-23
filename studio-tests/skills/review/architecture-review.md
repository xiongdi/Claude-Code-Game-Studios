# 技能测试规范：/architecture-review

## 技能摘要

`/architecture-review` 是一个 Opus 级别的技能，用于检查全部架构决策是否覆盖了游戏的设计。它从每个 GDD 中提取技术需求（TR-ID），将每条需求映射到覆盖它的 ADR，形成可追溯性矩阵，检测跨 ADR 冲突，按依赖关系对 ADR 排序（通过 `.claude/scripts/adr-dep-graph.sh`），对照 `docs/engine-reference/` 审计引擎兼容性，咨询主引擎专家，并检查 `docs/architecture/architecture.md` 对系统索引的覆盖情况。它产出 PASS / CONCERNS / NOT ASSESSED / FAIL 结论。

它接受一个聚焦参数（默认为 `full`，或 `coverage`、`consistency`、`engine`、`single-gdd [path]`、`rtm`）。在报告之后，它会在写入评审报告（`docs/architecture/architecture-review-[date].md`）、可追溯性索引和 `docs/architecture/tr-registry.yaml` 之前通过 `AskUserQuestion` 询问。它是技术设置与预制作之间的质量关卡。

---

## 静态断言（结构性）

由 `/skill-test spec` 对照 SKILL.md 检查——无需 fixture。

- [ ] 具有必需的 frontmatter 字段：`name`、`description`、`argument-hint`、`user-invocable`、`allowed-tools`
- [ ] 具有 ≥2 个阶段标题
- [ ] 包含结论关键词：PASS、CONCERNS、NOT ASSESSED、FAIL
- [ ] `allowed-tools` 包含 Write，因此存在写入审批用语（"May I update the systems index?"、"May I update `docs/architecture/tr-registry.yaml`…"）
- [ ] 末尾有下一步交接（Phase 9）
- [ ] 记录了参数模式：`full`、`coverage`、`consistency`、`engine`、`single-gdd [path]`、`rtm`

---

## 总监关卡检查

无。此技能不解析任何 `review_mode`（其配置块仅请求 `automation` 和 `workflow`），不生成任何总监关卡，也不生成任何 agent：Phase 5 中主引擎专家的二次审视在对话中依据 `references/lens-engine.md` 运行。架构签核关卡（TD-ARCHITECTURE、LP-FEASIBILITY）属于 `/create-architecture`，而非此技能。

---

## Fixture 默认值

除非其自身的 Fixture 另有说明，每个用例的 `project.yaml` 都设置 `modes.rigor: minimal` 和 `modes.automation: collaborative`，且没有 `project.local.yaml`。规则：`studio-tests/CLAUDE.md` § Fixture 默认值。

---

## 测试用例

### 用例 1：正常路径——每条需求都被一个 Accepted 状态的 ADR 覆盖

**Fixture：**
- `project.yaml` 设置 `modes.workflow: full`、`engine.name: Godot`、`engine.version: 4.6`
- `design/gdd/systems-index.md` 加两个系统 GDD（`combat.md`、`inventory.md`），每个都有 `## Summary`，并在其 Detailed Rules 中包含技术需求
- `docs/architecture/adr-0001-*.md` … `adr-0003-*.md`，每个都有 `## Status: Accepted`、`## GDD Requirements Addressed`、`## Engine Compatibility` 和 `## ADR Dependencies`，其 `**Depends On**` 行已填写——`adr-0001` 为 `None`，`adr-0002` 和 `adr-0003` 为 `ADR-0001`——因此 `adr-dep-graph.sh` 能找到真实边，且 `NO_DEPS_SECTION` 下不列出任何 ADR；它们合起来覆盖每条需求；没有两个相互矛盾
- `docs/architecture/architecture.md` 存在，并列出索引中的每个系统
- 没有先前的 `docs/architecture/architecture-review-*.md` 报告
- 所有预关卡项都存在：`tests/unit/`、`tests/integration/`（Godot 测试根目录）、`.github/workflows/tests.yml`、`design/accessibility-requirements.md`、`design/ux/interaction-patterns.md`

**输入：** `/architecture-review`

**预期行为：**
1. 新鲜度检查打印 `RECEIPT: NONE` → 完整评审
2. 技能统计分母（N_gdd、N_adr），使用定向 Grep 而非整文件加载所需章节，并报告 "Loaded [N] GDDs, [M] ADRs, engine: Godot 4.6"
3. 技能提取 TR-ID（复用任何已有的 `tr-registry.yaml` ID）并构建矩阵
4. 技能运行 `bash .claude/scripts/adr-dep-graph.sh`，并打印其 `ORDER:` 行给出的推荐实现顺序
5. 技能运行引擎审计和引擎专家审视（`references/lens-engine.md` 的 Godot 章节）
6. 报告以 `### Verdict: PASS` 结尾
7. Phase 8 询问要写入什么；Phase 9 提供 `/gate-check pre-production`

**断言：**
- [ ] 输出报告 "Loaded [N] GDDs, [M] ADRs, engine: [name + version]"
- [ ] 可追溯性矩阵列出每个 TR-ID 及其 GDD、系统、需求、ADR 覆盖情况和状态；每一行都是 ✅
- [ ] ADR 依赖顺序来自 `adr-dep-graph.sh` 的 `ORDER:` 行，而非手工追踪，并将 `adr-0001` 排在首位；`NO_DEPS_SECTION` 和 `UNFILLED_DEPS` 为空，因此无环结果是干净的图，而非结构性缺口
- [ ] 结论为 PASS 仅因为所有需求都被 **Accepted** 状态的 ADR 覆盖、不存在冲突，且引擎参考一致
- [ ] 报告头部有 `Mode: full` 和 `Workflow: full` 行
- [ ] 报告包含每个评审输入的 `review-receipts.sh hash` 行（ADR、GDD、TR 注册表、引擎参考、`project.yaml`、技能自身文件），在 TR 注册表写入之后采集
- [ ] 在 Phase 8 的 `AskUserQuestion` 之前不写入任何文件（`[A]` 全部三个文件 / `[B]` 仅报告写入 `docs/architecture/architecture-review-[date].md` / `[C]` 暂不写入）
- [ ] 结尾组件提供 `/gate-check pre-production`，因为每个预关卡清单项都是 ✅

---

### 用例 2：失败路径——基础层缺口加跨 ADR 所有权冲突

**Fixture：**
- 同用例 1，但：
  - `save-system.md`（基础层系统）要求 "Player progress persists between sessions"，且没有 ADR 处理它
  - `adr-0002` 和 `adr-0004` 都是 Accepted，且都声称对玩家的生命值拥有权威

**输入：** `/architecture-review`

**预期行为：**
1. 持久化需求显示为 `❌ GAP` 行
2. 该缺口出现在 "Coverage Gaps" 下，附有建议的 `/architecture-decision [title]`、Domain 和 Engine Risk
3. 打印冲突块 `## Conflict: [ADR-0002] vs [ADR-0004]`
4. 结论为 FAIL；Blocking Issues 至少列出该基础层缺口
5. 两个 ADR 都不被编辑；由用户决定解决方案

**断言：**
- [ ] 结论为 FAIL（一个基础层需求未被覆盖）
- [ ] 缺口行列出 TR-ID、GDD 和需求，并附有建议的 `/architecture-decision` 命令
- [ ] 冲突块列出两个 ADR 编号、类型（State / Data ownership）、每个 ADR 声称的内容、影响，以及至少两个解决方案选项
- [ ] 技能不自动解决冲突，也不编辑任一 ADR
- [ ] 如果 `docs/consistency-failures.md` 存在，Phase 8 的 `[A]` 选项会列出它（"…and append 1 conflict entry to `docs/consistency-failures.md`"），且仅当用户选择 `[A]` 时才追加该条目；`[B]`（仅报告）只写报告，不写其他内容；如果文件不存在，则不创建
- [ ] 结尾组件不提供 `/gate-check`；它提供通过 `/architecture-decision [system]` 编写缺失的 ADR

---

### 用例 3：部分路径——覆盖依赖一个 Proposed 状态的 ADR

**Fixture：**
- 同用例 1，但 `adr-0003`（唯一覆盖 `TR-inventory-001` 的 ADR）具有 `## Status: Proposed`
- `adr-0004`（Accepted）在其 `## ADR Dependencies` 表中具有 `**Depends On**: ADR-0003`

**输入：** `/architecture-review`

**预期行为：**
1. `TR-inventory-001` 标记为 `🟡 Covered (Proposed)`，而非 ✅
2. 依赖分析标记 "ADR-0004 depends on ADR-0003 — but ADR-0003 is still Proposed"
3. 结论上限为 CONCERNS，并指出解决途径：`/architecture-decision accept ADR-0003`

**断言：**
- [ ] 技能在标记覆盖之前读取每个 ADR 的 `## Status`；Proposed 状态的 ADR 绝不产生 ✅
- [ ] 当覆盖依赖 Proposed 状态的 ADR 时，结论为 CONCERNS（而非 PASS）
- [ ] 输出指出 `/architecture-decision accept ADR-0003` 作为清除该问题的途径
- [ ] 标记出对 Proposed 状态 ADR 的未解决依赖

---

### 用例 4：边界情况——缺少架构文档；格式错误的 ADR

**用例 4a——没有主架构文档：**
- 同用例 1，但 `docs/architecture/architecture.md` 不存在

**断言（4a）：**
- [ ] 报告以具名行项声明 `Architecture document coverage: NOT ASSESSED — no docs/architecture/architecture.md`，而不是不显示 Phase 6 发现
- [ ] 总体结论为 NOT ASSESSED，而非 PASS：Phase 6 属于 `full` 范围且未运行，即使每条需求都被覆盖（其他地方的 CONCERNS 或 FAIL 发现仍会优先于它）

**用例 4b——ADR 存在但都没有可扫描的章节：**
- 同用例 1（`modes.workflow: full`——在默认的 `minimal` 层级下，即没有 `modes` 块的 `project.yaml`，该技能不适用），但三个 `docs/architecture/adr-*.md` 文件都不包含 Phase 1b 扫描所寻找的六个标题中的任何一个：`## Status`、`## Decision`、`## GDD Requirements Addressed`、`## Engine Compatibility`、`## ADR Dependencies`、`## Performance Implications`

**断言（4b）：**
- [ ] 技能报告 "[N] ADRs found, none carries a scannable section — run `/architecture-decision retrofit [file]` on each"（子命令在前——若路径在前，`/architecture-decision` 会开始编写新的 ADR）
- [ ] 技能不报告零覆盖或设计失败——这是格式失败
- [ ] ADR 没有 `## Status` 的行标记为 `❓ Not assessed`，结论不是 PASS——也不是因覆盖问题而 FAIL，因为覆盖情况是未知而非缺失

---

### 用例 5：引擎专家咨询——已配置与未配置引擎

**用例 5a——已配置引擎：** 用例 1 fixture（`engine.name: Godot`）

**预期行为：**
1. 在 Phase 5 引擎审计之后，技能读取 `references/lens-engine.md`，并将其 Godot 章节应用于引擎相关的 ADR，结合引擎参考文档和审计发现；不生成任何 agent
2. 专家的发现出现在 `### Engine Specialist Findings` 下，并计入结论

**断言（5a）：**
- [ ] 透镜章节根据 `engine.name` 解析（Godot → Godot 章节；Web → 主程序员的章节）
- [ ] 它在引擎审计之后运行，确认或质疑审计发现；没有 `Agent` 调用
- [ ] 输出包含 `### Engine Specialist Findings` 章节
- [ ] 不生成也不提及任何总监关卡（TD-ARCHITECTURE、LP-FEASIBILITY 或任何其他关卡 ID）

**用例 5b——未配置引擎：** 同用例 1，但 `project.yaml` 中未设置 `engine.name`，且 `technical-preferences.md` 仍为 `[TO BE CONFIGURED]`

**断言（5b）：**
- [ ] 不运行引擎专家审视，也不生成任何 agent
- [ ] 输出记录 `Engine validation: NOT ASSESSED — no engine configured`，而不是省略该步骤
- [ ] 结论为 NOT ASSESSED，而非 PASS——引擎审计属于 `full` 范围，且没有固定引擎可供对照检查，即使每条需求都被覆盖

---

## 协议合规性

- [ ] 在任何写入审批之前显示完整的可追溯性矩阵（Phase 1a 的新鲜度问题和 Phase 2 的歧义需求问题可以更早出现）
- [ ] 每次写入审批都使用带标签选项的 `AskUserQuestion`，而非纯文本的 "May I?"
- [ ] 在请求写入之前显示要写入的内容（报告、systems-index 行）
- [ ] 绝不重新编号或删除现有的 `tr-registry.yaml` 条目；将某条目标记为弃用需与用户确认
- [ ] 结论恰好是以下之一：PASS、CONCERNS、NOT ASSESSED、FAIL
- [ ] 以通过 `AskUserQuestion` 的 Phase 9 交接结尾；当任何预关卡项为 ❌ 时不提供 `/gate-check`

---

## 覆盖说明

- `coverage`、`consistency`、`engine`、`single-gdd` 和 `rtm` 模式未单独进行 fixture 测试；用例 1–5 测试默认的 `full` 模式。
- Phase 5b（将 GDD 修订标记作为 `Needs Revision` 写入 `systems-index.md`）未测试；它需要一个与 GDD 相矛盾的 HIGH RISK 引擎发现。
- 新鲜度回执路径（全部 `UNCHANGED` 且报告覆盖或不覆盖该次运行、部分 `CHANGED`/`NEW`、`GONE`、`UNRESOLVED`）未进行 fixture 测试。
- `standard` 层级的缩减范围（仅架构文档 + 关键 ADR）未测试。
- 默认的 `minimal` 层级（没有 `modes` 块的 `project.yaml`），即技能的范围表称评审不适用的情形，未进行 fixture 测试——每个用例都固定 `modes.workflow: full`。`workflow_overrides.system_overrides` 也未测试：此技能不请求该键，因此按系统的层级对它没有影响。
