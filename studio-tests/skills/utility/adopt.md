# 技能测试规范：/adopt

## 技能摘要

`/adopt` 审计现有项目的产物——GDD、ADR、故事、基础设施文件以及 `technical-preferences.md`——检查其格式是否符合模板的技能流水线要求。它按严重程度（BLOCKING / HIGH / MEDIUM / LOW）对每个缺口进行分类，编排一份带编号的有序迁移计划，并在通过 `AskUserQuestion` 获得用户明确批准后，将其写入 `docs/adoption-plan-[date].md`。

解析出的 `workflow` 层级决定了审计范围：`full` 要求全部 8 个 GDD 章节，`standard` 要求 5 个（数值系统另加 Formulas），而 `minimal`——默认值，因为 `modes.rigor` 默认为 `minimal`——改为审计 `design/game-brief.md`，仅以建议性方式检查任何现有的 GDD，并且计划不规定任何基础设施引导（`/architecture-review`、`/create-control-manifest`、`/sprint-plan`、`/gate-check` 均不在 minimal 路径上）。因此，用于测试 GDD 和 ADR 审计的夹具会在 `project.yaml` 中设置 `modes.rigor: full`。

v1.0 项目（没有 `project.yaml`，旧版配置中含有真实值）只能通过 `.claude/scripts/migrate-v1-config.sh` 迁移——先运行 `--dry-run`，在询问并指明其写入的文件后再执行真实运行，而 `--finalize` 则留到用户阅读完迁移报告之后。`/adopt` 从不写入审查模式；它只报告解析出的模式。

本技能与 `/project-stage-detect`（检查存在哪些内容）不同。`/adopt` 检查的是现有内容是否真的能与模板的技能配合工作。

不适用任何总监关卡。本技能不会调用任何总监代理。

---

## 静态断言（结构性）

由 `/skill-test spec` 对照 SKILL.md 检查——无需夹具。

- [ ] 具有必需的前置元数据字段：`name`、`description`、`argument-hint`、`user-invocable`、`allowed-tools`
- [ ] 具有 ≥2 个阶段标题
- [ ] 包含严重程度层级关键词：BLOCKING、HIGH、MEDIUM、LOW
- [ ] 在写入采用计划之前包含 "May I write" 或 `AskUserQuestion` 相关表述
- [ ] 在结尾处有下一步交接（例如，提议立即修复最高优先级的缺口）

---

## 总监关卡检查

无。`/adopt` 是一个棕地审计工具。不适用任何总监关卡。

---

## 夹具默认值

除非其自身的夹具另有说明，否则每个用例的 `project.yaml` 都设置 `modes.rigor: minimal` 和 `modes.automation: collaborative`，且没有 `project.local.yaml`。规则：`studio-tests/CLAUDE.md` § 夹具默认值。

---

## 测试用例

### 用例 1：正常路径——所有 GDD 均合规，无 BLOCKING 或 HIGH 缺口

**夹具：**
- `project.yaml` 设置 `modes.rigor: full`、`project.stage`，以及 `engine.name`、`engine.version`、`engine.language`、`engine.rendering`、`engine.physics`
- `design/gdd/` 包含 3 个 GDD 文件；每个文件都包含全部 8 个必需章节且有内容，并具有有效的 `> **Status**:` 字段
- `docs/architecture/adr-0001.md` 存在，包含 `## Status`、`## ADR Dependencies`、`## Engine Compatibility`、`## GDD Requirements Addressed` 和 `## Performance Implications`
- `docs/architecture/tr-registry.yaml` 和 `docs/architecture/control-manifest.md` 存在
- `docs/engine-reference/[engine]/VERSION.md` 存在

**输入：** `/adopt`

**预期行为：**
1. 技能输出 "Scanning project artifacts..."，然后静默读取所有产物
2. 报告检测到的阶段、GDD 数量、ADR 数量、故事数量
3. 阶段 2 审计：对每个 GDD 路径各运行一次 `gdd-structure-check.sh`；全部 3 个 GDD 都具有全部 8 个章节和有效的 Status 字段
4. ADR 审计：所有关键章节均存在
5. 基础设施审计：注册表、清单和引擎参考均存在
6. 阶段 3：零 BLOCKING 和零 HIGH 缺口——项目被报告为与模板兼容，仅剩建议性改进（任何 MEDIUM/LOW 项，例如缺少 `sprint-status.yaml`，都列为建议性）
7. 使用 `AskUserQuestion` 询问是否写入计划；用户选择写入
8. 采用计划被写入 `docs/adoption-plan-[date].md`
9. 阶段 6b 报告解析出的审查模式（"Review mode resolves to `full` — from `modes.rigor`, unless something pins it"），并且不为其写入任何内容
10. 阶段 7 走 "no BLOCKING or HIGH" 分支："No blocking gaps — this project is template-compatible. What next?"

**断言：**
- [ ] 技能在呈现任何输出之前静默读取
- [ ] "Scanning project artifacts..." 出现在静默读取阶段之前
- [ ] `gdd-structure-check.sh` 以每个 GDD 的显式路径调用（而非裸调用）
- [ ] 缺口计数显示 `BLOCKING: 0` 和 `HIGH: 0`，且项目被报告为与模板兼容
- [ ] 在写入采用计划之前使用 `AskUserQuestion`
- [ ] 采用计划文件被写入 `docs/adoption-plan-[date].md`
- [ ] `modes.review_mode` 未被写入 `project.yaml`，且 `production/review-mode.txt` 未被创建——审查模式只被报告，从不被固定
- [ ] 阶段 7 通过 `AskUserQuestion` 询问 "No blocking gaps — this project is template-compatible. What next?"

---

### 用例 2：不合规文档——GDD 缺少章节，存在 BLOCKING 和 HIGH 缺口

**夹具：**
- `project.yaml` 设置 `modes.rigor: full` 并配置引擎
- `design/gdd/` 包含 2 个 GDD 文件：
  - `combat.md`——缺少 `## Acceptance Criteria` 和 `## Formulas` 章节
  - `movement.md`——全部 8 个章节均存在
- 一个 ADR（`adr-0001.md`）缺少 `## Status` 章节
- `docs/architecture/tr-registry.yaml` 不存在

**输入：** `/adopt`

**预期行为：**
1. 技能扫描所有产物
2. 阶段 2 审计发现：
   - `combat.md`：缺少 2 个章节（Acceptance Criteria、Formulas）
   - `adr-0001.md`：缺少 `## Status`——BLOCKING 影响
   - `tr-registry.yaml`：缺失——HIGH 影响
3. 阶段 3 分类：
   - BLOCKING：`adr-0001.md` 缺少 `## Status`（故事就绪检查会静默通过）
   - HIGH：`tr-registry.yaml` 缺失；`combat.md` 缺少 Acceptance Criteria（无法生成故事）
   - MEDIUM：`combat.md` 缺少 Formulas
4. 阶段 4 构建有序迁移计划：
   - 步骤 1（BLOCKING）：为 `adr-0001.md` 添加 `## Status`——命令：`/architecture-decision retrofit`
   - 步骤 2（HIGH）：运行 `/architecture-review` 以引导 tr-registry.yaml
   - 步骤 3（HIGH）：为 `combat.md` 添加 Acceptance Criteria——命令：`/design-system retrofit`
   - 步骤 4（MEDIUM）：为 `combat.md` 添加 Formulas
5. 缺口预览将 BLOCKING 项显示为项目符号（实际文件名），HIGH/MEDIUM 显示为计数
6. `AskUserQuestion` 询问是否写入计划；批准后写入
7. 阶段 7 提议立即修复最高优先级的缺口（ADR Status）

**断言：**
- [ ] 缺口预览中 BLOCKING 缺口以显式文件名项目符号列出
- [ ] 缺口预览中 HIGH 和 MEDIUM 显示为计数
- [ ] 迁移计划项按 BLOCKING 优先排序
- [ ] 每个计划项都包含修复命令或手动步骤
- [ ] 在写入之前使用 `AskUserQuestion`
- [ ] 阶段 7 提议立即改造第一个 BLOCKING 项

---

### 用例 3：混合状态——部分文档合规，部分不合规，报告不完整

**夹具：**
- `project.yaml` 设置 `modes.rigor: full` 并配置引擎、命名和性能
- 4 个 GDD 文件：2 个完全合规，2 个有缺口（一个缺少 Tuning Knobs，一个缺少 Formulas）
- ADR：3 个文件——2 个合规，1 个缺少 `## ADR Dependencies`
- 故事：5 个文件——3 个有 TR-ID 引用，2 个没有
- 基础设施：所有关键文件均存在

**输入：** `/adopt`

**预期行为：**
1. 技能审计所有产物类型
2. 采用审计摘要显示 `GDDs audited: 4 (2 fully compliant, 2 with gaps)`、`ADRs audited: 3 (2 fully compliant, 1 with gaps)` 和 `Stories audited: 5`
3. 缺口分类：
   - 无 BLOCKING 缺口
   - HIGH：1 个 ADR 缺少 `## ADR Dependencies`
   - MEDIUM：2 个 GDD 缺少章节（Tuning Knobs、Formulas）；2 个故事缺少 TR-ID
4. 缺口预览没有 BLOCKING 项目符号，并将 HIGH / MEDIUM 显示为计数
5. 迁移计划先列出 HIGH 缺口，然后是 MEDIUM 缺口，其中 GDD 缺口排在故事缺口之前
6. 包含说明："Existing stories continue to work — do not regenerate stories that are in progress or done"
7. 使用 `AskUserQuestion` 询问是否写入计划；批准后写入

**断言：**
- [ ] 摘要将 GDD 和 ADR 的统计显示为 `N (X fully compliant, Y with gaps)` 以及 `Stories audited: 5`
- [ ] 摘要显示 `BLOCKING: 0`，且缺口预览不列出任何 BLOCKING 项目符号
- [ ] 2 个没有 TR-ID 的故事被计为 MEDIUM 缺口
- [ ] 计划中包含现有故事兼容性说明
- [ ] HIGH 缺口先于 MEDIUM 缺口；MEDIUM GDD 缺口先于 MEDIUM 故事缺口
- [ ] 在写入之前使用 `AskUserQuestion`

---

### 用例 4：未找到产物——全新项目，引导运行 /start

**夹具：**
- 仓库在 `design/gdd/`、`docs/architecture/`、`production/epics/` 中没有任何文件
- `project.yaml` 中没有 `project.stage`，也没有 `production/stage.txt`
- 没有源代码：`src/`、`Assets/` 或 `Source/` 均不存在
- 没有 game-concept.md、没有 game-brief.md、没有 systems-index.md

**输入：** `/adopt`

**预期行为：**
1. 阶段 1 存在性检查未发现任何产物
2. 技能推断为 "Fresh"——没有需要迁移的棕地工作
3. 使用 `AskUserQuestion`：
   - "This looks like a fresh project — no existing artifacts found. `/adopt` is for projects with work to migrate. What would you like to do?"
   - 选项："Run `/start`"、"My artifacts are in a non-standard location"、"Cancel"
4. 用户选择 "Run `/start`"；技能说明这一点并停止——不进行审计

**断言：**
- [ ] 未找到产物时使用 `AskUserQuestion`（而非纯文本消息）
- [ ] `/start` 作为具名选项呈现
- [ ] 选择 `/start` 或 Cancel 后技能停止——不运行任何审计阶段；"help me find them" 会导向搜索，而非停止
- [ ] 不写入任何采用计划文件

---

### 用例 5：总监关卡检查——无关卡；minimal 层级将审计范围限定为简报

**夹具：**
- `project.yaml` 配置了引擎，且没有 `modes` 块（`workflow` 解析为 `minimal`）
- `design/game-brief.md` 存在
- `design/gdd/combat.md` 存在，且缺少 `## Acceptance Criteria`

**输入：** `/adopt`

**预期行为：**
1. 阶段 2 审计 `design/game-brief.md`；不期望存在 GDD、ADR 和 UX 规范
2. `combat.md` 按 `standard` 标准以建议性方式检查——其缺少 Acceptance Criteria 被报告为信息性内容，而非 HIGH 缺口
3. 计划不规定基础设施引导：其步骤 3 用一行说明它不在 minimal 路径上，并指明 `/create-stories` 为下一步（不存在故事）
4. 任何时刻都不生成总监代理
5. 输出中不出现任何关卡 ID（CD-*、TD-*、AD-*、PR-*）
6. 技能运行期间不调用 `/gate-check`

**断言：**
- [ ] 审计 `design/game-brief.md`
- [ ] 缺失的 ADR 和 UX 规范不被报告为缺口
- [ ] `combat.md` 缺少 Acceptance Criteria 不计入 HIGH 总数
- [ ] 计划不规定 `/architecture-review`、`/create-control-manifest`、`/sprint-plan` 或 `/gate-check` 中的任何一个——它们都不在 minimal 路径上
- [ ] 不调用任何总监关卡，且不出现关卡跳过消息
- [ ] 技能在没有任何关卡裁决的情况下到达计划写入或取消阶段

---

### 用例 6：v1.0 项目——运行转换器，绝不手工迁移

**夹具：**
- 仓库根目录没有 `project.yaml`
- `production/stage.txt` 内容为 `Production`；`.claude/docs/technical-preferences.md` 包含 `- **Engine**: Godot 4.6` 以及已填写的命名章节
- `design/gdd/` 存放 GDD；没有 `production/migration-report.md`

**输入：** `/adopt`

**预期行为：**
1. 阶段 2g 识别出一个需要迁移的 v1.0 项目（没有 `project.yaml`，旧版文件含有真实、可迁移的值）
2. 它在审计期间运行 `bash .claude/scripts/migrate-v1-config.sh --dry-run`（试运行不写入任何内容）——它不会手工编写 `project.yaml`
3. 迁移在阶段 3 被分类为 BLOCKING 并排在计划首位，计划报告试运行列出的内容
4. 计划之后，阶段 7 首先提供迁移：它询问 "May I run the converter? It writes `project.yaml` and `production/migration-report.md`."，并且仅在批准后才不带 `--dry-run` 运行它
5. 它告知用户在运行 `bash .claude/scripts/migrate-v1-config.sh --finalize` 之前先阅读 `production/migration-report.md`，并且在用户阅读报告之前不会自行运行 `--finalize`

**断言：**
- [ ] 在任何真实迁移之前运行 `--dry-run`，并报告其输出
- [ ] `project.yaml` 仅由转换器写入，且是在指明 `project.yaml` 和 `production/migration-report.md` 的询问获得批准之后
- [ ] 在用户阅读 `production/migration-report.md` 之前不运行 `--finalize`
- [ ] 迁移是 BLOCKING 项，排在计划首位
- [ ] 运行期间不删除任何旧版文件

---

## 协议合规性

- [ ] 在静默读取阶段之前输出 "Scanning project artifacts..."
- [ ] 在呈现任何结果之前静默读取所有产物
- [ ] 在询问是否写入之前显示采用审计摘要和缺口预览
- [ ] 在写入采用计划文件之前使用 `AskUserQuestion`
- [ ] 采用计划写入 `docs/adoption-plan-[date].md`——不写入任何其他路径
- [ ] 迁移计划项排序：BLOCKING 第一，HIGH 第二，MEDIUM 第三，LOW 最后
- [ ] 阶段 7 始终提供一个具体的下一步操作（而非通用列表）
- [ ] 从不重新生成现有产物——只填补现有内容中的缺口
- [ ] 任何时刻都不调用总监关卡

---

## 覆盖说明

- `gdds`、`adrs`、`stories` 和 `infra` 参数模式会缩小审计范围；每种模式都遵循与完整审计相同的模式，但仅限于该产物类型。此处未单独进行夹具测试。
- systems-index.md 括号内状态值检查（BLOCKING）是一个特殊情况，会在写入计划之前触发立即修复提议；未单独测试。
- "help me find them" 路径（按标题搜索，每次移动前作为 `file_deletions` 决策进行询问，绝不覆盖，然后重新运行阶段 1）未提供夹具。
- 阶段 6b 报告解析出的审查模式且不写入任何内容——`review_mode` 由 `modes.rigor` 前置决定，因此固定它会遮蔽 rigor 的展开；用例 1 断言不为其写入任何内容。
- 转换器的拒绝行为（当其值不一致或迁移已运行时以退出码 3 退出；`--finalize` 在出现不匹配时以退出码 4 退出）未单独测试；用例 6 覆盖了迁移本身。
