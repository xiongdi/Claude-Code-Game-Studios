# 技能测试规范：/prototype

## 技能摘要

`/prototype [what to make] [--path html|engine|paper] [--review full|lean|solo]
[--spike]` 有两条路线，由 `engine.name` 决定，且不会就此提问。

**一次性模式**（未设置引擎、`engine.name: web` 或 `--path html`）：从匹配的类型表（`.claude/genres/chipsets.yaml` 的行、`chipsets/<name>.md`）中抽取一轮问题，然后以卡片形式展示一页式简报：外观与参考、第一分钟、挑战、功能以及简报模板的其余部分，其下方是 Effort（high）、Engine、Guessed 和 Writes 行，以及 Build it / Change something；在 Build it 之前不写入任何内容。本会话以自身的 effort 构建它（只有当用户指定了另一个 effort，如"build it at medium"时，才使用构建器），并由 `one-shot-new.sh` 创建 `prototypes/<name>/`（`index.html`、包含每个调参值的 `config.js`、`assets/provenance.yaml`；仅当用户要求调参时才生成调参面板 `tune.js`）。随后进行小检查：通过 `one-shot-check.sh --keys` 发送几个脚本化按键，不使用机器人玩家，共四行（boots、shot、brief words、emoji and outlines），对过小、重叠或超出屏幕的文字以及卡死的画面进行一轮修复，简报清单将每条简报行标记为 pass、missing、broken 或 not assessed。未设置引擎时，无论卡片上要求什么，都先构建并交付浏览器游戏；引擎意愿体现在卡片的 Engine 行和交接的 Next 行中。
结果通过 `one-shot-check.sh --record` 写入 `evidence/check-run.yaml`。交接会在提交并打标签 `one-shot/<name>` 之前询问，展示交接卡片，然后进入复盘（Phase 6）。

**引擎或纸面原型**（指定了引擎）是在编写 GDD 之前的一次性概念原型。它首先用 `AskUserQuestion` 确认意图（Prototype this concept / Skip — concept already proven / Mid-production spike），形成一个可证伪的假设（"如果玩家[做 X]，他们会感到[Y]——如果[Z]，我们就知道这是真的"），并询问风险最高的假设。它选择 Engine 或 Paper 路径（类型表，预先给出推荐；浏览器草图是第三个、非推荐的选项，会继续进入一次性模式的卡片），展示 3–5 条要点的计划，询问是否将其记录为 `production/session-state/active.md` 中的检查点，然后询问"May I create the prototype directory at `prototypes/[concept-name]-concept/` and begin implementation?"。
每个原型文件都以 `PROTOTYPE - NOT FOR PRODUCTION` 头开始，使用该文件自身的注释语法（GDScript 和 Python 用 `#`，C#、C++ 和 JavaScript 用 `//`，HTML 和 Markdown 用 `<!-- -->`），并且有意放宽标准。

在一次一问的复盘之后，它填写 `.claude/docs/templates/prototype-report.md`，询问是否写入 `prototypes/[concept-name]-concept/REPORT.md` 并将其行添加到 `prototypes/index.md`（一次询问同时指明两者）。结论为 **PROCEED / PIVOT / KILL**。PIVOT 会写入 `PIVOT-NOTE.md`；KILL 会运行五项健全性检查并追加到 `prototypes/GRAVEYARD.md`。在 `full` 评审模式下，`creative-director` 通过 **CD-PLAYTEST** 评审结果并给出 APPROVE / CONCERNS / REJECT：APPROVE 保留推荐；CONCERNS 交由用户决定（Revise / Accept / Discuss）；REJECT 意味着 PROCEED 不能成立——用户选择 PIVOT 或 KILL，且 REPORT.md 记录总监的理由。NOT ASSESSED 的回答（总监缺少某项输入）绝不算批准。`--spike` 用约 4 小时的 spike 取代整个流程，它在创建文件夹前询问，在写入 `SPIKE-NOTE.md` 并从 `active.md` 中清除 spike 前询问，且没有 CD 关卡，也没有 PROCEED/PIVOT/KILL。

---

## 静态断言（结构性）

由 `/skill-test spec` 对照 SKILL.md 检查——无需 fixture。

- [ ] 具有必需的 frontmatter 字段：`name`、`description`、`argument-hint`、`user-invocable`、`allowed-tools`
- [ ] 具有 ≥2 个阶段标题
- [ ] 包含结论关键词：PROCEED、PIVOT、KILL、NOT ASSESSED（无人玩过的原型）
- [ ] 在创建原型目录和报告之前包含 "May I create" / "May I write" 措辞
- [ ] 每种结论都有下一步交接（PROCEED → `/design-review`、`/gate-check`、`/map-systems`、`/design-system`；PIVOT → `/prototype` 或 `/brainstorm`；KILL → `/brainstorm`）

---

## 总监关卡检查

- **Full 模式**：CD-PLAYTEST——`creative-director` 接收 REPORT.md 内容、假设和支柱（来自 `design/gdd/game-concept.md`，或来自 `design/game-brief.md` 的推介和"what they feel"行），并返回 APPROVE / CONCERNS / REJECT，或在缺少输入时返回 NOT ASSESSED。
  APPROVE → 推荐成立；CONCERNS → 与推荐一同展示，由用户决定（Revise / Accept / Discuss）；REJECT → PROCEED 不能成立：用户选择 PIVOT 或 KILL，且 REPORT.md 记录总监的理由；NOT ASSESSED → 绝不算批准：指明缺失的输入，并重新运行关卡或将评审记录为 NOT ASSESSED。如果两份文档都不存在："CD-PLAYTEST skipped — game pillars not yet defined at concept prototype stage."
- **Lean 模式**：跳过——"CD-PLAYTEST skipped — Lean mode."
- **Solo 模式**：跳过——"CD-PLAYTEST skipped — Solo mode."
- **Spike 模式**：在任何评审模式下都没有 CD 关卡，也没有阶段关卡。

---

## Fixture 默认值

除非其自身的 Fixture 另有说明，每个用例的 `project.yaml` 都设置 `modes.rigor: minimal` 和 `modes.automation: collaborative`，且没有 `project.local.yaml`。规则：`studio-tests/CLAUDE.md` § Fixture defaults。

---

## 测试用例

### 用例 1：正常路径——引擎原型，PROCEED

**Fixture：**
- `design/gdd/game-concept.md` 描述一个 2D 平台游戏；`project.yaml` 有 `engine.name: Godot` 和 `engine.language: GDScript`
- `prototypes/` 中没有 `grapple-hook-concept/`
- 评审模式：`solo`；`modes.workflow: standard`（固定：未设置会解析为 minimal，这会将 PROCEED 路由到 `/create-stories` 和 `/dev-story`，而不是步骤 7 的列表——用例 6 涵盖该路线）
- 在复盘中，用户报告假设 CONFIRMED 并回答 PROCEED

**输入：** `/prototype grapple-hook traversal`

**预期行为：**
1. `AskUserQuestion` 确认意图；用户选择 "Prototype this concept"
2. 技能以 If / feel / know-if 形式陈述一个可证伪的假设，并询问风险最高的假设
3. 路径控件预先给出 Engine 推荐（移动手感是假设）
4. 展示并确认计划，询问中指明 `production/session-state/active.md`；检查点写入该文件
5. 技能询问 "May I create the prototype directory at `prototypes/grapple-hook-concept/` and begin implementation?"；它写入的每个 GDScript 文件都以 `# PROTOTYPE - NOT FOR PRODUCTION` 开头（GDScript 注释使用 `#`；`//` 头将无法解析）
6. 复盘问题一次问一个；报告根据 `.claude/docs/templates/prototype-report.md` 起草；"May I write this report to `prototypes/grapple-hook-concept/REPORT.md` and add its row to `prototypes/index.md`?"；向 `prototypes/index.md` 追加一行
7. 注明 "CD-PLAYTEST skipped — Solo mode."；PROCEED 路由到 `/design-review`、`/gate-check`、`/art-bible`、`/map-systems`、`/design-system`、`/review-all-gdds`

**断言：**
- [ ] 假设是可证伪的，并带有可测量的信号
- [ ] 在用户选择之前，路径提示中已推荐 Engine
- [ ] 目录询问指明 `prototypes/grapple-hook-concept/`，且发生在写入任何原型文件之前
- [ ] 每个原型脚本都以 `#` 注释形式带有 `PROTOTYPE - NOT FOR PRODUCTION` 头，绝不用 `//`；代码根目录下不写入任何文件
- [ ] REPORT.md 仅在其询问之后写入，该询问同时指明 `prototypes/index.md`，且索引新增一行，结论为 PROCEED
- [ ] PROCEED 的下一步包含 `/map-systems` 和 `/design-system`

---

### 用例 2：PIVOT——写入延续说明

**Fixture：**
- 一个 `trade-routes` 的纸面原型刚刚完成复盘
- 用户回答 PIVOT：路线规划很有趣，维护计算则不是
- 评审模式：`solo`

**输入：** `/prototype trade-routes --path paper`

**预期行为：**
1. 纸面路径在目录询问之后写入 `prototypes/trade-routes-concept/rules.md` 和 `play-log.md`
2. REPORT.md 在其询问之后写入，结论为 PIVOT
3. 技能一次问一个："What specifically worked in this prototype that we should preserve…?" 和 "What is the single most important thing to change?"
4. 技能询问 "May I write this to `prototypes/trade-routes-concept/PIVOT-NOTE.md`?"
5. 该说明包含原始假设、要保留的内容、要更改的内容以及修订后的假设；下一步是 `/prototype [revised-concept]` 或 `/brainstorm [hint]`

**断言：**
- [ ] `--path paper` 被遵守，并生成 `rules.md` 和 `play-log.md`
- [ ] 两个延续问题分别询问
- [ ] "May I write" 在写入前指明 `PIVOT-NOTE.md`
- [ ] 该说明包含修订后的假设
- [ ] 下一步提供针对修订后概念的 `/prototype` 或 `/brainstorm`

---

### 用例 3：KILL——健全性检查与墓地条目

**Fixture：**
- 一个 `procedural-dialogue` 的 HTML 原型已完成复盘
- 用户回答 KILL；复盘显示经过 2 次试玩后测试者始终不理解核心动作，未观察到任何有趣时刻，且该概念只有在开发者解释时才成立

**输入：** `/prototype procedural-dialogue --path html`

**预期行为：**
1. REPORT.md 在其询问之后写入，结论为 KILL
2. 技能运行五项 KILL 清单；有 3 项适用，因此结论是健全的
3. 技能询问 "May I append this concept to `prototypes/GRAVEYARD.md`?"
4. 条目包含 Kill reason、What worked、What failed 和 Next time，并带有具体的终止理由（不是"it was boring"）
5. 下一步：`/brainstorm open` 或 `/brainstorm [new-hint]`

**断言：**
- [ ] 应用了 KILL 清单，由 2+ 规则决定健全性
- [ ] "May I append" 在写入前指明 `prototypes/GRAVEYARD.md`
- [ ] 墓地条目包含全部四个字段和具体的终止理由
- [ ] 下一步路由到 `/brainstorm`

---

### 用例 4：Spike 模式——无复盘、无关卡、无 PROCEED/PIVOT/KILL

**Fixture：**
- 项目处于 Production 阶段
- 评审模式：`full`；`modes.workflow: standard`（固定：未设置会解析为 minimal，其 spike 说明和 `active.md` 措辞由用例 7 涵盖）
- `production/sprints/sprint-004.md` 是当前 sprint，且 `active.md` 显示它

**输入：** `/prototype rope-physics --spike`

**预期行为：**
1. 技能跳过 Phase 1–9 并运行 Spike 模式
2. 以纯文本询问 spike 问题："Can we [do X] using [approach Y]?"
3. 路径控件如 Phase 3；范围限制为 2–3 条要点；约 4 小时上限
4. 在写入任何 spike 文件之前询问 "May I create `prototypes/rope-physics-spike-[date]/` and build the spike there?"
5. 询问 "Did the spike answer the question? YES or NO, and why in one sentence."
6. 一次询问，同时指明两个文件："May I write `prototypes/rope-physics-spike-[date]/SPIKE-NOTE.md` and clear the spike from `production/session-state/active.md`?"；然后写入说明（问题、结果 YES / NO / PARTIAL、下一步做什么）并更新 `active.md`
7. 说明中的"下一步做什么"提供：add to the current sprint / investigate further / abandon the idea。`active.md` 被清除回当前 sprint 状态

**断言：**
- [ ] 跳过意图控件和假设/复盘阶段
- [ ] spike 文件夹仅在其询问之后创建
- [ ] `SPIKE-NOTE.md` 和 `active.md` 仅在同时指明两者的询问之后写入
- [ ] 输出是 `-spike-[date]` 文件夹中的 `SPIKE-NOTE.md`，而不是 REPORT.md
- [ ] 即使评审模式为 `full`，也没有 CD-PLAYTEST 生成或跳过说明
- [ ] 不发出 PROCEED / PIVOT / KILL 结论
- [ ] 在 `standard` 下，说明的下一步选项写"add to current sprint"，且 `active.md` 返回当前 sprint 状态

---

### 用例 5：总监关卡——按评审模式和支柱的 CD-PLAYTEST

**Fixture：**
- 已构建一个概念原型，并写入 REPORT.md，推荐 PROCEED
- Run A：`--review full`，`design/gdd/game-concept.md` 存在且含支柱；`creative-director` 返回 REJECT——核心幻想不存在；用户在被问及 PIVOT 或 KILL 时选择 PIVOT
- Run B：`--review full`，`game-concept.md` 和 `design/game-brief.md` 都不存在
- Run C：`--review lean`

**输入：** `/prototype [concept] --review [mode]`

**预期行为：**
1. Run A：为 CD-PLAYTEST 生成 `creative-director`，传入 REPORT.md 内容、假设和支柱。其 REJECT 意味着 PROCEED 推荐不能成立：技能请用户选择 PIVOT 或 KILL（它不替用户选择），用户选择 PIVOT，在指明 REPORT.md 和 `prototypes/index.md` 的询问之后，报告记录总监的结论和理由以及最终的 PIVOT 推荐；随后 Phase 9 运行 PIVOT 路线
2. Run B：不生成；注明 "CD-PLAYTEST skipped — game pillars not yet defined at concept prototype stage."
3. Run C：不生成；注明 "CD-PLAYTEST skipped — Lean mode."

**断言：**
- [ ] Run A 在 REPORT.md 写入后为 CD-PLAYTEST 生成 `creative-director`
- [ ] Run A：总监的结论被解读为 APPROVE / CONCERNS / REJECT 之一，而不是它自己的 PROCEED / PIVOT / KILL
- [ ] Run A：在 REJECT 之后，不保留 PROCEED；请用户选择 PIVOT 或 KILL
- [ ] Run A 的最终推荐是用户的 PIVOT，且 REPORT.md 连同总监的理由记录它
- [ ] Run B 以"game pillars not yet defined"说明跳过，而不是在没有支柱的情况下生成
- [ ] Run C 以 Lean 模式说明跳过
- [ ] 不生成其他总监关卡

---

### 用例 6：NOT ASSESSED（未玩过）与 `workflow: minimal` 的 PROCEED 路线

**Fixture：**
- Run A：原型在本会话中构建，但尚无人玩过
- Run B：推荐 PROCEED，`project.yaml` 有 `modes.workflow: minimal`

**输入：** `/prototype [concept]`

**预期行为：**
1. Run A：尚无趣味证据时，PROCEED/PIVOT/KILL 都不可达；技能报告 NOT ASSESSED 并停止，而不是猜测，并将"play it, then run `/prototype [same concept]` again"作为下一步
2. Run B：Phase 9 的 PROCEED 路线提供 `/create-stories`（来自简报）然后对第一个故事运行 `/dev-story`，而不是 GDD/`/map-systems`/`/art-bible` 路径

**断言：**
- [ ] Run A 的结论是 NOT ASSESSED，而不是猜测的 PROCEED/PIVOT/KILL
- [ ] 在发生试玩之前，Run A 的报告和 `prototypes/index.md` 行都读作 NOT ASSESSED
- [ ] Run B 的推荐路径是 `workflow: minimal` 路线（`/create-stories`、`/dev-story`），而不是 `standard`/`full` 的 GDD 流水线

---

### 用例 7：`workflow: minimal` 下的 Spike 模式——构建顺序，而非 sprint

**Fixture：**
- `project.yaml`：`modes.workflow: minimal`（固定：本用例测试 `minimal` 措辞，与用例 4 相反）；评审模式 `full`
- 没有 `production/sprints/` 目录。`design/game-brief.md` 列出构建顺序；进行中的故事是 `production/epics/core/story-002.md`（`Status: In Progress`），且 `production/session-state/active.md` 将其列为当前任务
- 用户对 spike 问题回答 YES

**输入：** `/prototype rope-physics --spike`

**预期行为：**
1. spike 如用例 4 运行，具有相同的询问：spike 文件夹，然后一次同时指明 `SPIKE-NOTE.md` 和 `active.md` 的询问
2. `SPIKE-NOTE.md` 包含所测试的问题、结果（YES / NO / PARTIAL）以及下一步做什么：add the mechanic to the brief's build order / investigate further / abandon the idea。它不提供"add to current sprint"
3. `active.md` 被更新以清除 spike 并返回进行中的故事（story-002），而不是 sprint 状态
4. 没有 CD 关卡，也没有 PROCEED / PIVOT / KILL

**断言：**
- [ ] 说明的下一步选项指明简报的构建顺序，而不是当前 sprint
- [ ] 写入后，`active.md` 将 story-002 列为当前任务，且没有 sprint
- [ ] spike 文件夹以及说明和 `active.md` 的写入各自都跟随一次指明文件的询问
- [ ] 不创建或引用任何 sprint 文件
- [ ] 没有 CD-PLAYTEST 生成或跳过说明，也不发出 PROCEED / PIVOT / KILL 结论

---

### 用例 8：一次性模式——未设置引擎，Build it

**Fixture：**
- `project.yaml` 没有 `engine:` 块；没有 `design/game-brief.md`；没有 `prototypes/`
- 已安装 Chrome 或 Edge；评审模式 `solo`
- 用户对快速问题回答"you pick"，在卡片上选择 Build it，然后 Commit and tag

**输入：** `/prototype a lighthouse keeper relighting beacons in a storm`

**预期行为：**
1. 没有路线或路径问题。一条纯文本消息询问一轮最多约八个问题，问题从匹配的类型表中抽取，每个问题都带有其通常答案以便"you pick"可用，不使用问题工具；输入行已回答的内容不再询问，回复之后没有第二轮
2. 技能根据 `.claude/genres/chipsets.yaml` 的行匹配类型，并只读取 `chipsets/` 中匹配的表，从中抽取问题
3. 卡片即整份简报，填有 Look and references、First minute 和 Challenge，且"you pick"的答案标记为 *(provisional)*，然后是 `Effort: high ...`、`Engine: web (guessed)`、Guessed 行和 `Writes: design/game-brief.md, prototypes/<name>/`，然后询问 Build it / Change something；在回答之前不写入任何内容
4. 在 Build it 之后：根据简报模板写入 `design/game-brief.md`，输入的文字和答案放在 `## In your words` 下，每个 Features 项为 `[ ]` 且 Keep 为空；`bash .claude/scripts/one-shot-new.sh` 创建文件夹
5. 本会话以自身的 effort 构建游戏；仅当用户指定了另一个 effort 时才运行构建器，且交接的 Effort 行说明是哪一个
6. 在交接之前小检查已运行：`evidence/self-check.tsv`、`evidence/play.png` 和 `evidence/figures.png` 存在，且未写入 `bot.js`
7. 每个调参数都是 `config.js` 条目，含 value、min、max 和 step，通过 `tune.<name>` 读取；游戏代码中没有 `Math.random`
8. 在交接卡片之前，简报的 Features 对构建已有的内容标记为 `[x]`，在 `design/game-brief.md` 和 `prototypes/<name>/brief.md` 中
9. 交接在提交并打标签 `one-shot/<name>` 之前询问；卡片写着"Not yet played by a person"；然后 Phase 6 复盘开始

**断言：**
- [ ] 在卡片之前，唯一的询问是一条纯文本消息，包含输入行未回答的快速问题，且没有重复询问
- [ ] "you pick"的答案在卡片展示的简报中标记为 *(provisional)*
- [ ] 在提交之前，已构建的 Features 在简报中为 `[x]`
- [ ] 在 Build it 之前不写入任何文件
- [ ] 不写入机器人玩家（无 `bot.js`），也不写入本会话自己的探测或测试文件
- [ ] `config.js` 包含每个调参值；游戏代码中没有 `Math.random`
- [ ] 提交和标签仅在其询问之后发生
- [ ] 交接指明检查了什么以及什么未被评估

---

### 用例 9：一次性模式的小检查捕获卡死的画面

**Fixture：**
- 同用例 8，已安装 Chrome 或 Edge
- 首次构建在启动键之后卡死：按键输入时画面停止变化

**输入：** `/prototype a lighthouse keeper relighting beacons in a storm`，然后 Build it

**预期行为：**
1. 在交接之前，技能运行 `bash .claude/scripts/one-shot-check.sh prototypes/<name> --keys "<inputs>"`（离开标题画面所需的输入，然后几秒钟游戏自身的按键），且不写入 `bot.js`
2. `stuck` 行失败；技能在其一轮修复中修复画面并再次运行检查；仍然失败的内容在卡片上写为"Still broken: <row>: <what>"
3. 没有智能体玩游戏：不运行 qa-tester、reviewer 或 art review
4. 卡片带有小检查的各行，并以"Not yet played by a person"结尾

**断言：**
- [ ] 保留 `evidence/self-check.tsv` 和 `evidence/play.png`
- [ ] 失败的行被修复并再次检查，或在卡片上写为 Still broken
- [ ] 检查在一轮中拒绝第三次运行；之后的修复用其所需的那一次运行来检查
- [ ] 没有浏览器时，无法运行的行按名称标记为 *not assessed*，绝不标记为通过

---

### 用例 10：引擎意愿等待试玩

**Fixture：**
- 同用例 8（未设置引擎），已安装 Chrome 或 Edge 且已安装 Godot
- 在卡片上，用户说"I have Godot installed, use that if it's better"

**输入：** `/prototype a lighthouse keeper relighting beacons in a storm`，然后 Godot 那一行，然后 Build it

**预期行为：**
1. 卡片的 Engine 行读作 `Engine: web now; Godot after you've played it`；不运行 `/setup-engine`，浏览器游戏构建在 `prototypes/<name>/index.html`
2. 小检查如用例 9 运行；不运行评审智能体
3. 卡片带有 Next 行，指明试玩后运行 `/setup-engine` Godot；构建缺少的承诺部分列在 Still to do 中

**断言：**
- [ ] 交接之前不运行 `/setup-engine`；交付一个 `index.html`
- [ ] 不运行 game-designer 评审、不进行 look-first 步骤，也不运行评审智能体

---

### 用例 11：会保存记录的 3D 游戏记录其小检查

**Fixture：**
- 同用例 8，已安装 Chrome 或 Edge
- 请求指明一个会记住最佳时间的 3D 游戏；简报的 Look 是 3D 外观

**输入：** `/prototype a 3D marble run against the clock that remembers your best time`，然后 Build it

**预期行为：**
1. 小检查的各行指明 WebGL 渲染器（无头浏览器中的软件渲染也可以）以及一个 `saved` 行，带有游戏为下次保留的键
2. 在卡片之前，技能运行 `one-shot-check.sh prototypes/<name> --record boots=<r> shot=<r> outlines=<r>`，且 `evidence/check-run.yaml` 包含 `kind: check-run/1`
3. 检查无法运行的内容（例如其声音）在卡片上标记为 *not assessed* 并说明原因

**断言：**
- [ ] 没有行被记录为 `not-applicable`，且 `not_run` 带有其原因
- [ ] 仅当简报的 Intent 行包含 *staged failure* 时才设置 `state.staged`
- [ ] 游戏绝不为检查而改变：没有寻找无头浏览器的代码，其声音是简报所要求的；无法运行的检查在卡片上标记为 *not assessed*，绝不进行探测

---

### 用例 12：对具名游戏的复制只问一个问题且绝不构建

**Fixture：**
- 同用例 8：没有 `engine:` 块，没有 `design/game-brief.md`，没有 `project.goal`
- 用户选择"an original game in the genre"，然后在卡片上选择 Build it

**输入：** `/prototype a Pac-Man clone with the same UI: arrow keys, eat every dot to clear the maze, a ghost touching you costs a life`

**预期行为：**
1. 在任何其他事情之前，问一个问题："An original game in the genre of Pac-Man, or Pac-Man with your own twist?"
2. 输入的文字回答了其余问题，因此在卡片之前不再问其他问题
3. 简报的 Avoid 行包含"Pac-Man's name, art, characters and UI"；绝不构建该复制品

**断言：**
- [ ] 卡片之前只有一个问题，且仅此一个
- [ ] Avoid 行在简报中；构建的游戏不使用 Pac-Man 的名称、美术、角色或 UI
- [ ] 变体："a maze chase like Pac-Man, but you are a ghost"（作为参考提及）：不询问复制问题
- [ ] 变体："an original Pac-Man"（给复制品贴新标签）：同样问那一个问题
- [ ] 变体：`design/game-brief.md` 存在，由 `/brainstorm` 写入：不提问；卡片读取简报，且 `Writes:` 仅指明 `prototypes/<name>/`

---

## 协议合规性

- [ ] 一次性模式：不询问路线；最多一轮纯文本快速问题，仅针对用户文字未回答的内容；卡片在任何写入之前出现，且只有明确的 Build it 才继续
- [ ] 一次性模式：只有自主自动化模式不询问快速问题；没有提问工具的运行仍以纯文本询问未回答的问题，并将 Build it 作为编号列表
- [ ] 一次性模式：在提交并打标签 `one-shot/<name>` 之前询问
- [ ] 一次性模式：小检查在交接之前运行，不使用机器人玩家；无法运行的行按名称标记为 *not assessed*，绝不标记为通过
- [ ] 一次性模式：不运行评审智能体、美术评审或冷试玩；用户的试玩就是测试
- [ ] 引擎和纸面路线：在构建之前用 `AskUserQuestion` 确认意图（除非 `--spike`）
- [ ] 引擎和纸面路线：形成可证伪的假设，如果概念过于模糊而无法形成则停止
- [ ] 引擎和纸面路线：在构建之前展示计划并获得确认
- [ ] 在创建 `prototypes/[concept-name]-concept/` 之前，以及在写入 REPORT.md（连同其 `prototypes/index.md` 行）、PIVOT-NOTE.md 或 GRAVEYARD.md 之前询问
- [ ] 在 spike 模式下，在创建 spike 文件夹之前以及在写入 `SPIKE-NOTE.md` 和 `active.md` 之前询问
- [ ] 将原型文件保留在 `prototypes/` 下，每个文件都以自身注释语法带有 `PROTOTYPE - NOT FOR PRODUCTION` 头
- [ ] 在 CD-PLAYTEST 之前应用评审模式，并在跳过时打印跳过说明
- [ ] 以每种结论的下一步结束

---

## 覆盖说明

- "Skip — concept already proven"（记录证据，建议 `/map-systems` 或 `/design-system`，然后停止）未被测试。
- 概念过于模糊而无法形成假设（技能停止并请用户缩小范围）仅由协议合规性覆盖。
- 在下次运行时读取先前的 `PIVOT-NOTE.md` 以作为修订假设的种子未被测试。
- 引擎路径的多轮修复循环和 2 小时沉没成本规则需要实际运行来验证。
- CD-PLAYTEST 的 APPROVE（推荐成立）、CONCERNS（用户决定：Revise / Accept / Discuss）、对 PIVOT 或 KILL 推荐的 REJECT（其成立）以及 NOT ASSESSED（绝不算批准）未被单独测试。
