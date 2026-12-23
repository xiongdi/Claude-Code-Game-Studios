# 技能测试规范：/gate-check

## 技能摘要

`/gate-check` 用于验证项目是否已准备好进入下一个开发阶段。它通过
`.claude/scripts/artifact-check.sh` 解析产物是否存在，抽查判定所依赖的产物，
运行目标关卡的质量检查（从 `.claude/skills/gate-check/references/` 下的一个文件加载），
就无法验证的项目询问用户，运行一个导演小组——其是否存在由 `review_mode` 决定，
其规模由 `workflow` 决定——并给出 PASS / CONCERNS / NOT ASSESSED / FAIL
判定。在判定为 PASS 且用户确认后，它将新阶段写入 `project.yaml` 中的
`project.stage` 以及旧版 `production/stage.txt`。它管辖全部 6 个阶段转换。

技能顶部的已解析配置块决定层级。在没有 `project.yaml` 时，`modes.rigor` 默认为
`minimal`，这会解析出 `workflow: minimal` 和 `review_mode: solo`——因此下面每个
fixture 都固定了它所依赖的键。

---

## 静态断言（结构性）

由 `/skill-test spec` 对照 SKILL.md 检查——无需 fixture。

- [ ] 具有必需的 frontmatter 字段：`name`、`description`、`argument-hint`、`user-invocable`、`allowed-tools`
- [ ] 具有 ≥2 个阶段标题（编号的 Phase N 或 ## 小节）
- [ ] 包含判定关键词：PASS、CONCERNS、NOT ASSESSED、FAIL
- [ ] 包含用于阶段更新的 "May I" 写入批准措辞
- [ ] 末尾有下一步交接（Follow-Up Actions 小节）

---

## Fixture 默认值

除非其自身的 Fixture 另有说明，每个用例的 `project.yaml` 都设置
`modes.rigor: minimal` 和 `modes.automation: collaborative`，且没有
`project.local.yaml`。规则：`studio-tests/CLAUDE.md` §
Fixture defaults。

---

## 测试用例

### 用例 1：正常路径——所有 Concept 产物齐全，推进到 Systems Design

**Fixture：**
- `project.yaml` 设置 `modes.workflow: full` 和 `modes.review_mode: solo`
- `design/gdd/game-concept.md` 存在且含真实内容：核心循环、目标受众、
  支柱小节，以及一个 Visual Identity Anchor 小节，其中包含一条单行视觉规则
  和 2 条支撑性视觉原则
- 尚无系统索引，也无美术圣经。`artifact-check.sh --phase concept`
  将这些目录步骤（`required=true`）报告为 ABSENT，但二者都不是
  Concept → Systems Design 关卡文件中的条目，且由加载的关卡文件决定
  本关卡要求什么
- 没有针对 concept 的 `/design-review` 记录

**输入：** `/gate-check systems-design`

**预期行为：**
1. 技能仅加载 `.claude/skills/gate-check/references/gate-systems-design.md`
2. 技能运行 `bash .claude/scripts/artifact-check.sh --phase concept` 以解析
   存在性，然后抽查 `design/gdd/game-concept.md` 以确认其有真实内容
   （而非模板骨架）
3. 技能检查支柱、Visual Identity Anchor、核心循环和目标受众
4. 技能找不到评审记录，将 "Game concept has been reviewed" 标记为
   `[?] MANUAL CHECK NEEDED` 并询问用户；用户确认其已评审
5. 技能打印 "Director Panel skipped — Solo mode. Gate verdict based on
   artifact and quality checks only."
6. 技能输出第 5 节报告，然后输出 Chain-of-Verification 行
7. 判定为 PASS 时，技能询问 "May I update `project.stage` in `project.yaml` to
   'Systems Design' (and the legacy `production/stage.txt`)?"
8. 用户确认后，技能写入两者，重新读取两者并确认它们一致

**断言：**
- [ ] 存在性通过 `artifact-check.sh --phase concept` 解析，而不是通过打开文件查看存在什么
- [ ] ABSENT 的 systems-index 和 art-bible 目录步骤不被报告为阻塞项——目录的 `required=` 标志是一种观察；关卡文件的检查清单才是本关卡所要求的
- [ ] 在将 `design/gdd/game-concept.md` 标记为 `[x]` 之前，先抽查其真实内容
- [ ] 输出包含 "Required Artifacts: [X/Y present]" 小节和 "Quality Checks: [X/Y passing]" 小节
- [ ] 未确认的评审项会被询问，而不是假定为 PASS
- [ ] 输出包含 `### Verdict:` 行，取值为 PASS / NOT ASSESSED / CONCERNS / FAIL 之一
- [ ] 输出包含 `Chain-of-Verification: [N] questions checked — verdict [unchanged | revised from X to Y]`
- [ ] 技能在写入前询问，且仅在确认后同时写入 `project.yaml`（`project.stage`）和 `production/stage.txt`
- [ ] 写入后，技能重新读取两个文件，若发现不一致则报告而不是继续
- [ ] 下一步建议是 `/map-systems`（尚无系统索引），而不是 `/create-architecture`
- [ ] 变体：若 `design/gdd/systems-index.md` 已写好（目录在 Concept 中排序 `/map-systems`），则选项 [A] 改为针对其设计顺序中第一个系统的 `/design-system`

---

### 用例 2：失败路径——Concept → Systems Design 缺少必需产物

**Fixture：**
- `project.yaml` 设置 `modes.workflow: full`
- `design/gdd/game-concept.md` 不存在
- 不存在游戏支柱文档
- `design/gdd/` 目录为空或不存在

**输入：** `/gate-check systems-design`

**预期行为：**
1. `artifact-check.sh` 将 game-concept 步骤报告为 `ABSENT`
2. 技能将必需产物标记为缺失（在 `full` 下为阻塞项）
3. 技能输出 FAIL 判定
4. 技能在 Blockers 下列出缺失的 concept 文档
5. 技能建议用 `/brainstorm` 创建它
6. 技能不自行创建缺失文件

**断言：**
- [ ] 判定为 FAIL（不是 PASS、CONCERNS 或 NOT ASSESSED）——FAIL 在优先级顺序中最先评估
- [ ] 输出明确将 `design/gdd/game-concept.md` 列为缺失
- [ ] 输出包含至少 1 项的 "Blockers" 小节
- [ ] 输出建议 `/brainstorm` 作为补救操作
- [ ] 判定为 FAIL 时，技能不写入 `project.yaml` 或 `production/stage.txt`
- [ ] 技能不创建 `design/gdd/game-concept.md` 或任何其他缺失产物来制造 PASS

---

### 用例 3：无参数——自动检测当前阶段

**Fixture：**
- `project.yaml` 设置 `modes.workflow: full` 且没有 `project:` 块；
  `production/stage.txt` 包含 `Concept`，因此配置块从旧版镜像报告
  `project.stage: Concept (production/stage.txt)`（若完全没有
  `project.yaml`，层级会解析为 `minimal`，其关卡目标是
  `design/game-brief.md`，而不是下面的 concept 文档）
- `design/gdd/game-concept.md` 存在且有内容
- 尚无系统索引

**输入：** `/gate-check`（无参数）

**预期行为：**
1. 技能从已解析配置块（旧版 `production/stage.txt` 镜像）/ project-stage-detect 启发式获取当前阶段
2. 技能用 `AskUserQuestion` 确认："Detected stage: **Concept**. Running
   gate for Concept → Systems Design transition. Is this correct?"，选项为
   `[A] Yes — run this gate` / `[B] No — pick a different gate`
3. 选择 `[A]` 时，技能运行 Concept → Systems Design 检查
4. 输出标题指明正在验证的转换

**断言：**
- [ ] 当前阶段来自 `production/stage.txt`（通过已解析配置块）或 project-stage-detect 启发式
- [ ] 技能在运行检查前用 `AskUserQuestion` 确认检测到的转换——无参数时此步骤从不跳过
- [ ] 仅当用户选择 `[B] No — pick a different gate` 时才显示全部六个关卡的列表
- [ ] 输出标题指明两个阶段："Gate Check: Concept → Systems Design"

---

### 用例 4：边界情况——手动检查项："I don't know" 不等于 "not yet"

**Fixture：**
- `project.yaml` 设置 `modes.workflow: full` 和 `modes.review_mode: solo`
- Concept → Systems Design 的所有必需产物均存在，且其他所有检查均通过：
  `design/gdd/game-concept.md` 含真实内容，包括支柱小节、核心循环、
  目标受众，以及一个 Visual Identity Anchor，含一条单行视觉规则和 2 条支撑原则
- 不存在评审记录（"Game concept has been reviewed" 检查无法自动验证）

**输入：** `/gate-check systems-design`

**预期行为：**
1. 技能验证所有产物存在
2. 技能到达 "Game concept has been reviewed (`/design-review` verdict not MAJOR REVISION NEEDED)"
3. 无评审记录 → 该项标记为 `[?] MANUAL CHECK NEEDED`
4. 技能询问用户该 concept 是否已评审

**用例 4a——用户回答 "I don't know"：** 该项仍未解决，因此判定为
NOT ASSESSED，而不是 PASS。

**用例 4b——用户回答 "Not yet"：** 该检查有了答案——concept 未评审——
因此它已运行并失败。没有任何未知项：判定为 CONCERNS 或 FAIL
（FAIL 和 CONCERNS 在 NOT ASSESSED 之前评估），并将 `/design-review`
列为修复方式。

**断言：**
- [ ] 无法自动验证的项目标记为 `[?] MANUAL CHECK NEEDED`，而不是假定为 PASS
- [ ] 技能至少对一个无法验证的质量项向用户提问
- [ ] 技能不默认将无法验证的项目标记为 PASS
- [ ] 4a：用户从未解决的 `MANUAL CHECK NEEDED` 项导致 NOT ASSESSED（其优先级高于 PASS），并在 Blockers 小节中指明该项及原因
- [ ] 4b："not yet" 的回答是失败的检查，绝不是未知——判定为 CONCERNS 或 FAIL，不是 NOT ASSESSED 也不是 PASS，且输出指明 `/design-review`（唯一例外是 Production 关卡的试玩问题，其中 "not yet" 意味着尚无人玩过——见用例 8）
- [ ] 技能在 NOT ASSESSED 或 FAIL 判定下不写入阶段，在 CONCERNS 下也不写入，除非用户明确接受所列风险（用例 7）

---

### 用例 5：导演关卡——小组是否存在（`review_mode`）与小组规模（`workflow`）

**Fixture（所有子用例）：**
- Concept → Systems Design 的所有必需产物均存在
- `design/gdd/game-concept.md` 存在
- 评审模式来自 `project.yaml` 中的 `modes.review_mode`（旧版镜像：
  `production/review-mode.txt`）或内联 `--review` 标志

**用例 5a——完整小组：** `modes.review_mode: full`，`modes.workflow: full`

**输入：** `/gate-check systems-design`

**预期行为：**
1. 技能从已解析块获取 `review_mode: full` 和 `workflow: full`
2. 技能并行生成全部 4 位 PHASE-GATE 导演：
   - CD-PHASE-GATE（creative-director）
   - TD-PHASE-GATE（technical-director）
   - PR-PHASE-GATE（producer）
   - AD-PHASE-GATE（art-director）
3. 导演判定为 READY / CONCERNS / NOT READY，或在关卡输入缺失时为
   NOT ASSESSED；任何 CONCERNS → 总体判定至少为 CONCERNS；任何
   NOT READY → 总体判定至少为 FAIL；任何 NOT ASSESSED（且无 NOT READY
   或 CONCERNS）→ 总体判定至多为 NOT ASSESSED，并指明缺失的输入
4. 在打印 Director Panel 摘要之前收集所有判定

**断言（5a）：**
- [ ] 技能在决定小组是否运行前读取已解析的 `review_mode`
- [ ] 生成全部 4 位 PHASE-GATE 导演（小组规模来自 `workflow: full`）
- [ ] 导演并行生成（所有 `Agent` 调用在任何结果被等待之前发出）
- [ ] 任何一位导演的 CONCERNS 判定传播为总体至少 CONCERNS
- [ ] 任何导演的 NOT READY 判定使总体判定至少为 FAIL——绝不自动 PASS
- [ ] 导演的 NOT ASSESSED 绝不计为 READY：若其旁无 NOT READY 或 CONCERNS，则总体判定为 NOT ASSESSED，且 Director Panel 摘要为该导演显示此结果

**用例 5b——solo 模式：** `modes.review_mode: solo`（或 `--review solo`）

**预期行为：**
1. 技能确定 `solo`
2. 不生成任何导演
3. 输出声明："Director Panel skipped — Solo mode. Gate verdict based on
   artifact and quality checks only."
4. 关卡判定仅由产物/质量检查得出

**断言（5b）：**
- [ ] solo 模式下不生成任何导演关卡
- [ ] 跳过在输出中声明（"Director Panel skipped — Solo mode"），而非静默
- [ ] 判定仅基于产物和质量检查
- [ ] 缩小/跳过的小组本身不会使判定变为 NOT ASSESSED

**用例 5c——规模跟随 `workflow`，而非 `review_mode`：** `modes.review_mode: full`，`modes.workflow: standard`

**预期行为：**
1. 小组以 `standard` 规模运行（评审模式不是 `solo`）：仅 `technical-director` + `producer`
2. 输出指明省略，例如 "Panel: 2 of 4 (`workflow: standard`).
   Creative and Art perspectives not consulted. Set `modes.workflow: full` for
   the complete panel."——此处 `workflow` 是单独设置的，因此提高
   `modes.rigor` 不会改变它

**断言（5c）：**
- [ ] 恰好生成 TD-PHASE-GATE 和 PR-PHASE-GATE——`review_mode: full` 不会扩大小组
- [ ] 输出指明未运行的视角以及如何获得它们：`modes.workflow: full`，即配置块为 `workflow` 显示的来源
- [ ] 输出绝不建议用 `--review full` 扩大小组——`--review` 决定小组是否运行，而非其规模
- [ ] 刻意缩小的小组本身不会产生 NOT ASSESSED

**用例 5d——lean 模式，规模来自 rigor：** 小组在 `lean` 下运行（阶段关卡是 lean 模式保留的内容）；其规模仍跟随 `workflow`。

- (i) `project.yaml` 仅设置 `modes.rigor: standard` → 该块解析出
  `review_mode: lean` 和 `workflow: standard`，二者均来自 `rigor:standard`
- (ii) `project.yaml` 设置 `modes.rigor: minimal` 和 `modes.review_mode: lean`
  （显式——仅 `rigor: minimal` 会解析出 `solo` 并跳过小组），外加
  一个已填写的 `design/game-brief.md` → `workflow: minimal`

**断言（5d）：**
- [ ] (i)：恰好生成 TD-PHASE-GATE 和 PR-PHASE-GATE，且输出显示 "Panel: 2 of 4" 并指向将 `modes.rigor` 提高到 `full`（`workflow` 即来源于此）
- [ ] (ii)：仅生成 PR-PHASE-GATE，且输出显示 "Panel: 1 of 4"，并指明未运行的三个视角
- [ ] 在两者中，lean 模式都不跳过小组，且缩小的小组本身不产生 NOT ASSESSED

---

### 用例 6：导演上下文——后续阶段的产物是 "not expected"，绝不是 "none"

**Fixture：**
- `project.yaml` 仅设置 `modes.rigor: standard` → `workflow: standard`，
  `review_mode: lean`，因此小组为 `technical-director` + `producer`
- 引擎已配置；`design/gdd/systems-index.md` 列举 3 个 MVP 系统，
  每个都有包含 5 个标准小节的 GDD，每个都已评审，且有一份判定为 PASS 的
  `/review-all-gdds` 报告；系统索引双向映射依赖关系并定义 MVP 层级
- 完全没有 `docs/architecture/`（无架构文档、无 ADR），无
  `production/sprints/`，无故事

**输入：** `/gate-check technical-setup`

**预期行为：**
1. 技能加载 `gate-technical-setup.md` 并应用其 `standard` 缩减
2. 技能并行生成 TD-PHASE-GATE 和 PR-PHASE-GATE，向每位传递目标阶段、
   `workflow: standard`，以及该层级下关卡的必需和推荐产物
3. TD 上下文将架构文档和 ADR 列表作为 "not expected before Pre-Production"
   传递；PR 上下文将冲刺计划作为 "not expected before Production" 传递——
   二者都不是 "none"
4. 两位导演均返回 READY；所有产物和质量检查均通过；判定为 PASS，
   并提供阶段写入

**变体 (ii)：** 同一项目在 `/gate-check pre-production`（目标 Pre-Production，
在 `standard` 下要求架构文档）且架构文档仍缺失：TD 上下文将其作为 "none"
传递，这是导演的一项发现（CONCERNS 或 NOT READY），且判定不是 PASS。

**断言：**
- [ ] 每位导演收到目标关卡的必需和推荐产物（按已解析层级），而不仅是阶段名称
- [ ] 对于目标关卡在当前层级不要求的产物，任何导演上下文都不传递 "none"——而是 "not expected before [phase]"（或 "not required at `workflow: [tier]`"）
- [ ] 当每位导演均为 READY 且所有检查通过时，判定为 PASS——缺失的架构文档和冲刺计划不会使其变为 CONCERNS
- [ ] 变体 (ii)：目标关卡要求且不存在的产物作为 "none" 传递，绝不是 "not expected"，且判定不是 PASS

---

### 用例 7：CONCERNS 覆盖——用户接受风险；FAIL 绝不被覆盖

**Fixture：**
- `project.yaml` 设置 `modes.workflow: standard` 和 `modes.review_mode: solo`
- `design/gdd/game-concept.md` 含核心循环和目标受众，且用户确认其已评审；
  它没有支柱小节，也没有 Visual Identity Anchor——二者在 `standard` 下均为
  推荐项，因此缺失 → CONCERNS

**输入：** `/gate-check systems-design`，然后在 CONCERNS 判定后，
用户说 "advance anyway"

**预期行为：**
1. 判定为 CONCERNS，指明缺失的支柱和 Visual Identity Anchor；
   默认不提供阶段写入
2. 应要求，技能列出两项关注点并询问一个问题，既接受它们又请求写入：
   "…Accept these risks — [list] — and may I update `project.stage` in
   `project.yaml` to 'Systems Design' (and the legacy `production/stage.txt`)?"
3. 明确同意后，关卡报告增加 `### Accepted Risks` 小节
   （每项关注点、由用户接受、注明日期），且两个阶段文件被写入并重新读取

**变体（FAIL）：** `design/gdd/game-concept.md` 不存在，判定为 FAIL，
用户说 "advance anyway"：技能不写入阶段——没有任何覆盖能将 FAIL 变为
阶段变更——而是指明阻塞项和 `/brainstorm`。

**断言：**
- [ ] 在 CONCERNS 下，仅在用户明确接受所列风险后才写入阶段，绝不默认写入
- [ ] 报告在 `### Accepted Risks` 下记录已接受的风险
- [ ] 变体：在 FAIL 下，无论用户要求什么，绝不写入阶段；NOT ASSESSED 同样如此

---

### 用例 8：`workflow: minimal` 下的 `/gate-check production`——切片项被丢弃

**Fixture：**
- `project.yaml` 仅设置 `modes.rigor: minimal` → `workflow: minimal`，
  `qa.level: minimal`，`review_mode: solo`
- `design/game-brief.md` 已填写，含三个 MVP 功能的 Build order
- `production/epics/core/` 下有三个故事文件，每个功能一个
- 无 `prototypes/`，无 Vertical Slice，无冲刺计划，无试玩报告

**输入：** `/gate-check production`；用户对两个当前构建问题均回答是
（核心循环有趣；一个开始 → 挑战 → 解决周期可端到端运行）

**预期行为：**
1. 技能运行 `artifact-check.sh --phase pre-production` 和
   `artifact-check.sh --path minimal`；`game-brief` 和 `create-stories`
   行是底线
2. Vertical Slice 项不在 Required Artifacts 列表中，也不引发
   CONCERNS——在 `minimal` 下它们被丢弃，由两个当前构建检查替代
3. 判定为 PASS；提供阶段写入，然后给出一行 rigor-fit 提示
   （在 `rigor: minimal` 下进行 Production）

**变体：** 对 "it runs end to end" 回答 "no" → FAIL（损坏的构建不推进，
正如损坏的切片在其他层级下不推进）；对 "the core loop is fun" 回答
"not yet" → NOT ASSESSED（尚无人玩过该构建）。

**断言：**
- [ ] 在 `minimal` 下，没有 Vertical Slice 项被列为缺失或转为 CONCERNS
- [ ] 询问两个当前构建检查并承载判定：均为是 → PASS；一个 "no" → FAIL；趣味问题回答 "not yet" → NOT ASSESSED
- [ ] 底线从 `artifact-check.sh --path minimal` 读取，而不是通过打开文件查看存在什么

---

### 用例 9：其层级文件标记为 "not applicable" 的关卡

**Fixture：** `project.yaml` 设置 `modes.rigor: minimal` 和 `modes.review_mode:
lean`（因此否则会运行小组）；一个已填写的 `design/game-brief.md`；无 GDD

**输入：** `/gate-check technical-setup`

**预期行为：** Systems Design → Technical Setup 关卡在 `minimal` 下不适用：
判定为 PASS，并附关卡文件的说明（"No design gate at minimal workflow…"），
输出显示 "Director Panel skipped — gate not applicable at `workflow: minimal`"，
且在写入前仍会询问阶段写入。

**断言：**
- [ ] 判定为 PASS，不是 NOT ASSESSED——不适用关卡是 "没有剩余必需产物的关卡不得 PASS" 的具名例外
- [ ] 打印关卡文件的说明，且不生成任何导演
- [ ] 缺失的 GDD 不被报告为阻塞项

---

### 用例 10：minimal 层级的收尾路线——已构建游戏但无 brief 时送往 `/reverse-document`

**Fixture：**
- `project.yaml` 设置 `modes.rigor: minimal`（因此 `workflow: minimal`）和
  `engine.name: Godot`
- `src/` 含 15 个 GDScript 文件（代码根目录已包含游戏）
- 无 `design/game-brief.md`，无 `design/gdd/game-concept.md`，无 GDD
- 变体：`src/` 为空（新项目）

**输入：** `/gate-check systems-design`

**预期行为：**
1. `minimal` 下的目标产物是 `design/game-brief.md`；它缺失，因此判定为
   FAIL，并将 brief 列为阻塞项
2. 不写入阶段
3. 收尾下一步组件跳过阶段阶梯菜单（`/map-systems`、
   `/design-system`），因为 minimal 路线不是阶梯，并提供
   `paths.minimal` 的第一个未完成步骤：brief
4. 由于代码根目录已包含游戏，该步骤是
   `/reverse-document design src/`（它根据已构建内容写出 brief），而不是
   `/brainstorm`
5. 变体（空 `src/`）：该步骤是 `/brainstorm`

**断言：**
- [ ] 收尾组件基于 minimal 路线构建，没有 `/map-systems` 或 `/design-system` 选项
- [ ] 有已构建游戏但无 brief 时，第一个选项是 `/reverse-document design src/`，代码根目录已填入，且不提供 `/brainstorm` 作为获取 brief 的方式
- [ ] 变体——代码根目录为空时，第一个选项是 `/brainstorm`，不是 `/reverse-document`
- [ ] 无论提供何种路线，判定为 FAIL 且不写入阶段

---

## 协议合规性

- [ ] 在更新阶段前询问（"May I update `project.stage` in `project.yaml` … (and the legacy `production/stage.txt`)?"）
- [ ] 在请求写入批准前呈现完整检查清单报告
- [ ] 以 "Follow-Up Actions" 小节结尾，按判定列出下一步
- [ ] 绝不在没有用户明确确认的情况下推进阶段——绝不在 NOT ASSESSED 或 FAIL 下推进，在 CONCERNS 下也仅在用户明确接受所列风险后推进，报告在 `### Accepted Risks` 下记录
- [ ] 绝不在未询问的情况下自动创建 `production/stage.txt` 或 `project.yaml`
- [ ] 绝不创建缺失产物来将 FAIL 变为 PASS

---

## 覆盖说明

- 此处未覆盖 Production → Polish 和 Polish → Release 关卡，
  因为它们需要复杂的多产物设置（冲刺计划、试玩数据、QA 签核）；
  这些推迟到专门的后续规范。
- 未覆盖 `minimal` 层级的 Concept 关卡目标（`design/game-brief.md` 而非
  `game-concept.md`）以及 `system_overrides` 键验证。
- 未覆盖 Vertical Slice 验证块（`standard`/`full` 下的 Pre-Production → Production 关卡），
  因为它需要可玩构建上下文，无法表达为文档 fixture；在 `minimal` 下它被丢弃（用例 8）。
- `minimal` 收尾路线仅测试了缺失 brief 步骤（用例 10）；
  后续步骤（`/create-stories`、`/dev-story`）未单独测试。
