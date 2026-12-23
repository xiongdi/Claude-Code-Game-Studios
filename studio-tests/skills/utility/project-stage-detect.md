# 技能测试规范：/project-stage-detect

## 技能摘要

`/project-stage-detect [role]` 用于确定项目所处的开发阶段及其缺口。它首先执行一次确定性检查（`bash .claude/scripts/artifact-check.sh`，该脚本对每个产物报告 PRESENT / ABSENT / SHORT / PATTERN_MISS / NO_CHECK），然后扫描 `design/`、代码根目录、`production/`、`prototypes/`、`docs/architecture/` 和 `tests/`。

已配置的阶段（`project.yaml` 中的 `project.stage`，否则使用旧式的 `production/stage.txt`）对"阶段是什么"具有权威性，但该技能始终也会运行其启发式判断，并在产物与配置不一致时明确说明。启发式判断按从最先进到最基础的顺序检查：Production = 代码根目录有 10 个以上源文件；Pre-Production = 已配置引擎、源文件少于 10 个；Technical Setup = 有系统索引、无引擎；Systems Design = 有概念文档、无完整系统索引；Concept = 无概念文档；Polish 和 Release 仅能显式指定。解析出的工作流层级决定哪些缺失文档算作缺口（在 `minimal` 层级下，GDD/ADR/冲刺计划均不算）。代码根目录无法解析意味着未统计源文件：报告 `NOT ASSESSED — code root unresolved`，绝不报告为零个文件。

报告包含**阶段置信度**，按首个匹配项优先：FAIL（关键缺口阻碍进展）→ CONCERNS（信号不明确——当配置阶段与观察到的阶段不一致时始终如此）→ NOT ASSESSED（阶段所依赖的某项检查未运行，并指明是哪项）→ PASS（明确检测到）。在 `workflow: minimal` 下，配置阶段永远不会推进（该路径上不运行 `/gate-check`），因此其落后于观察到的阶段会被报告，但不视为不一致。该技能展示摘要、缺口和后续步骤，然后询问"May I write the full stage analysis to production/project-stage-report.md?"。它从不写入阶段本身。不适用任何总监门禁。

---

## 静态断言（结构性）

由 `/skill-test spec` 对照 SKILL.md 检查——无需测试夹具。

- [ ] 具有必需的 frontmatter 字段：`name`、`description`、`argument-hint`、`user-invocable`、`allowed-tools`
- [ ] 具有 ≥2 个阶段标题
- [ ] 包含全部七个阶段名称：Concept、Systems Design、Technical Setup、Pre-Production、Production、Polish、Release
- [ ] 包含阶段置信度取值 PASS、CONCERNS、NOT ASSESSED 和 FAIL，并具有首个匹配顺序
- [ ] 在写入 `production/project-stage-report.md` 之前包含"May I write"措辞
- [ ] 具有后续步骤交接（Follow-Up Actions 中列出 `/map-systems`、`/reverse-document`、`/architecture-decision`、`/sprint-plan`、`/milestone-review`）

---

## 总监门禁检查

无。`/project-stage-detect` 是一个诊断工具。它不生成任何代理（`Agent` 不在其允许工具中），也不适用任何总监门禁。

---

## 测试夹具默认值

除非各用例自身的夹具另有说明，每个用例的 `project.yaml` 都设置 `modes.rigor: minimal` 和 `modes.automation: collaborative`，且没有 `project.local.yaml`。规则：`studio-tests/CLAUDE.md` § 测试夹具默认值。

---

## 测试用例

### 用例 1：配置阶段与产物一致

**夹具：**
- `project.yaml` 中 `project.stage: Production` 且 `engine.name: Godot`
- `src/` 有 24 个源文件；`design/gdd/` 有 4 个 GDD 和 `systems-index.md`，每个已索引系统对应一个 GDD
- `docs/architecture/` 有 `architecture.md` 和 5 个 ADR；`design/art/art-bible.md` 和 UX 规范均存在；`tests/unit/` 为每个系统保存了测试——`full` 层级标记的任何文档类型都不缺失，因此没有需要权衡的缺口
- `production/sprints/sprint-002.md` 存在
- 解析出的工作流层级：`full`

**输入：** `/project-stage-detect`

**预期行为：**
1. 技能在手动扫描之前先运行 `bash .claude/scripts/artifact-check.sh`
2. 技能从 `project.yaml` 读取配置阶段 `Production`
3. 技能仍然运行启发式判断；24 个源文件（10+）表明为 Production
4. 报告说明配置阶段与观察到的阶段一致；阶段置信度为 PASS
5. 技能展示摘要、缺口和后续步骤，然后询问"May I write the full stage analysis to production/project-stage-report.md?"

**断言：**
- [ ] `artifact-check.sh` 作为第一个扫描步骤运行
- [ ] 检测到的阶段为 Production，且启发式结果与配置结果一并报告
- [ ] 阶段置信度为 PASS
- [ ] "May I write" 指明 `production/project-stage-report.md`，且在批准之前不写入任何内容
- [ ] `project.yaml` 和 `production/stage.txt` 均未被修改

---

### 用例 2：无配置阶段——从产物推断，应用角色过滤

**夹具：**
- `project.yaml` 中没有 `project.stage`，也没有 `production/stage.txt`
- `engine.name: Godot`；`src/` 有 14 个源文件
- `design/gdd/` 有 3 个 GDD；`docs/architecture/` 没有 ADR
- 解析出的工作流层级：`full`

**输入：** `/project-stage-detect programmer`

**预期行为：**
1. 技能未找到配置阶段，于是从启发式判断自动检测
2. 14 个源文件（10+）→ 阶段为 Production
3. programmer 角色将建议聚焦于架构文档、测试覆盖率和缺失的 ADR
4. 缺失的 ADR 作为缺口呈现，并附带一个澄清性问题，同时建议使用 `/architecture-decision` 或 `/reverse-document architecture`
5. 技能在写入报告前询问；任何地方都不写入阶段值

**断言：**
- [ ] 推断出的阶段为 Production，依据是 10+ 源文件规则
- [ ] 针对 programmer 角色，建议聚焦于架构文档、测试和 ADR
- [ ] ADR 缺口以澄清性问题的形式表述，而不仅仅是列出
- [ ] 不向 `project.yaml` 或 `production/stage.txt` 写入任何阶段值

---

### 用例 3：配置阶段与产物矛盾

**夹具：**
- `project.yaml` 中 `project.stage: Release`
- `engine.name: Godot`；`src/` 有 2 个源文件；没有 ADR、没有架构文档、没有史诗
- 解析出的工作流层级：`full`

**输入：** `/project-stage-detect`

**预期行为：**
1. 技能读取配置阶段 `Release`
2. 启发式判断表明为 Pre-Production（已配置引擎、源文件少于 10 个）
3. 技能报告两者，并明确说明它们不一致——配置阶段可能已过时，或者工作存在于本仓库之外
4. 配置值不会被静默替换，不一致也不会被隐藏在自信的结果背后

**断言：**
- [ ] 输出同时指明配置阶段（Release）和观察到的阶段（Pre-Production）
- [ ] 明确说明不一致
- [ ] 阶段置信度为 CONCERNS（信号不明确），或者如果同时发现关键缺口则为 FAIL——绝不为 PASS
- [ ] 配置阶段既不会被静默覆盖，也不会在任何文件中被重写

---

### 用例 4：最小工作流层级——缺失文档不算缺口

**夹具：**
- 解析出的工作流层级：`minimal`
- `project.yaml` 中 `project.stage: Concept`，正如 `/start` 所写入的——最小路径上没有任何环节运行 `/gate-check`，因此它从未推进
- `design/game-brief.md` 存在；`engine.name: Godot`；`src/` 有 5 个源文件
- 没有 GDD、没有美术圣经、没有 ADR、没有史诗、没有冲刺计划

**输入：** `/project-stage-detect`

**预期行为：**
1. 技能使用解析出的层级 `minimal`，而不是假定某个层级
2. 它将一份简报加一个引擎视为正常状态
3. 它不会将缺失的 GDD、美术圣经、UX 规范、ADR、史诗或冲刺计划标记为缺口
4. 它不会为缺失的 GDD 建议 `/reverse-document`，也不会建议 `/sprint-plan`
5. Production 行通过简报的构建顺序来报告故事，绝不报告"无冲刺计划"
6. 启发式判断观察到 Pre-Production（已配置引擎、源文件少于 10 个）；配置的 Concept 被报告为在该层级下未推进——这是预期中的滞后，而非不一致——因此它本身不会使阶段置信度变为 CONCERNS

**断言：**
- [ ] 没有将任何缺失的 GDD、美术圣经、ADR、史诗或冲刺计划列为缺口
- [ ] 不会为缺失的 GDD 建议 `/reverse-document`（此夹具已有简报；用例 7 涵盖缺失简报的情况），也不会建议 `/sprint-plan`
- [ ] Production 完整性行提及简报的构建顺序
- [ ] 配置的 Concept 阶段不会被报告为与观察到的阶段不一致
- [ ] 报告仍在"May I write"询问之后提供

---

### 用例 5：总监门禁检查——无；拒绝写入则不留下文件

**夹具：**
- 任意项目状态
- 任意审查模式
- 用户拒绝"May I write"询问

**输入：** `/project-stage-detect`

**预期行为：**
1. 技能完成检测并展示摘要
2. 不生成任何总监或其他代理；不出现任何门禁 ID
3. 技能询问"May I write the full stage analysis to production/project-stage-report.md?"
4. 用户拒绝；不创建任何文件

**断言：**
- [ ] 不调用任何总监门禁，也不出现任何门禁跳过消息
- [ ] 不生成任何子代理
- [ ] 在写入询问之前展示摘要
- [ ] 拒绝之后，不创建 `production/project-stage-report.md`

---

### 用例 6：代码根目录无法解析——NOT ASSESSED，而非全新项目

**夹具：**
- 没有 `project.stage`，没有 `production/stage.txt`
- `project.yaml` 中没有 `engine.name`；`.claude/docs/technical-preferences.md` 内容为 `[TO BE CONFIGURED]`
- `src/` 和 `Assets/` 都存在，且各自包含源文件（目录树不明确）
- `design/gdd/game-concept.md` 和 `design/gdd/systems-index.md` 存在，每个已索引系统都有对应的 GDD；`docs/architecture/` 包含 Foundation 层的 ADR——`standard` 层级标记的任何内容都不缺失
- 解析出的工作流层级：`standard`

**输入：** `/project-stage-detect`

**预期行为：**
1. 代码根目录无法解析（无引擎、两个候选根目录），因此不运行源文件计数
2. Source Code 部分显示 `NOT ASSESSED — code root unresolved`——而不是"0 个源文件"，且项目不会被称作全新项目
3. 没有该计数，Production 行（10+ 源文件）既不能确认也不能排除——其下方的行会显示 Technical Setup（有系统索引、无引擎）——因此报告说明哪项检查未运行，而不是静默地落在较低阶段上
4. 没有配置阶段且没有缺口，因此没有任何项排在它之上：阶段置信度为 **NOT ASSESSED**，并指明无法解析的代码根目录。两个候选根目录是检查无法运行的原因，而不是不明确的信号（CONCERNS）

**断言：**
- [ ] 不报告源文件计数为零；Source Code 行为 `NOT ASSESSED — code root unresolved`
- [ ] 不假定代码根目录为 `src/`
- [ ] 阶段置信度为 NOT ASSESSED，并指明未运行的检查——而非 PASS
- [ ] 报告仍在"May I write"询问之后提供

---

### 用例 7：最小工作流、无游戏简报——后续步骤取决于代码量

**夹具：**
- 解析出的工作流层级：`minimal`
- 没有 `project.stage`，也没有 `production/stage.txt`；`engine.name: Godot`（代码根目录 `src/`）
- 没有 `design/game-brief.md`，没有 `design/gdd/` 文件，没有冲刺计划
- 场景 (a)：`src/` 有 14 个源文件
- 场景 (b)：`src/` 有 3 个源文件

**输入：** `/project-stage-detect`

**预期行为：**
1. 技能使用解析出的层级 `minimal`；缺失的 GDD、ADR、史诗和冲刺计划仍然不算缺口
2. 缺失的 `design/game-brief.md` 会被报告，且 Follow-Up Actions 会处理它
3. (a) 代码根目录已经包含游戏（10 个或更多源文件），因此后续步骤是 `/reverse-document design src/`——根据已构建的内容撰写简报——而不是 `/brainstorm`
4. (b) 代码很少时，后续步骤是 `/brainstorm`，而不是 `/reverse-document`
5. 两种情况下都不建议 `/sprint-plan`；报告在"May I write"询问之后提供

**断言：**
- [ ] 在 `minimal` 层级下报告缺失的游戏简报
- [ ] (a) 建议 `/reverse-document design <code root>`，指明解析出的代码根目录（`src/`），且不建议 `/brainstorm`
- [ ] (b) 建议 `/brainstorm`，且不建议 `/reverse-document`
- [ ] 两种场景中的建议都以源文件计数（10 个或更多）为条件，该计数在解析出的代码根目录中统计
- [ ] 不报告任何 GDD、ADR、史诗或冲刺计划缺口，且不建议 `/sprint-plan`

---

## 协议合规性

- [ ] 在手动扫描产物之前运行 `artifact-check.sh`
- [ ] 存在时读取 `project.stage`（然后是 `production/stage.txt`），并始终同时运行启发式判断
- [ ] 当配置阶段与观察到的阶段不一致时明确说明
- [ ] 仅按解析出的工作流层级允许的范围呈现缺口，每个缺口附带一个澄清性问题
- [ ] 将阶段置信度报告为 PASS / CONCERNS / NOT ASSESSED / FAIL，首个匹配顺序为 FAIL → CONCERNS → NOT ASSESSED → PASS；配置/观察不一致为 CONCERNS
- [ ] 将无法解析的代码根目录报告为 `NOT ASSESSED — code root unresolved`，绝不报告为零个源文件
- [ ] 在写入 `production/project-stage-report.md` 之前询问"May I write"；从不写入阶段值

---

## 覆盖说明

- Concept（无概念文档）和 Technical Setup（有系统索引、无引擎）遵循相同的启发式表格，未单独进行夹具测试。
- Polish 和 Release 是仅能显式指定的阶段；它们只能来自配置值，用例 3 已涵盖。
- `standard` 层级（仅对已构建系统缺失的 GDD 和关键 ADR 进行标记）未单独测试。
