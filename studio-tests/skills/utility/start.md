# 技能测试规范：/start

## 技能摘要

`/start` 是首次上手引导技能。阶段 1 使用 `project-state.sh` 读取项目但不打印其内容（引擎、代码根目录与源文件、概念或简报、GDD、ADR、其他工作，以及 `origin` 是否仍指向模板仓库）；`source_files: unknown` 会被报告为代码根目录未知，绝不会被报告为没有代码。当启动该技能的消息本身已经用平实语言要求做一个游戏时（用户并未输入 `/start`），它不提问也不读取任何内容，而是使用 Skill 工具启动 `/prototype`：这是它自己执行的唯一步骤，因为手动输入的 `/start` 会在技能自身的模型上运行其回合，而构建必须在会话的模型上运行。阶段 2 询问用户处于什么状态，提供四个选项（A 给我做一个游戏（几分钟内可玩），B 有一个想法，或者还没有，C 有明确的概念，D 已有工作）；此处不询问引擎，由 `/setup-engine` 选择。

阶段 3 根据回答进行路由，并且只说出紧接着的下一步。路线 A 不再询问任何内容，跳过阶段 4 至 6，也不写入任何设置：`/prototype` 的卡片就是它的假设卡片，阶段 7 会说出 `/prototype`。路线 C 在没有引擎时提供 `Build it now (Recommended)`，其后续流程与路线 A 相同；在已设置或已指明引擎时，它提供 `Browser sketch first`，并标注为不推荐。阶段 4 确定阶段（B/C：`Concept`；D：根据 GDD 和 ADR 的数量确定）、严谨度和目标。当 `modes.rigor` 已设置时保留该严谨度，否则根据用户所说的话推断（`settings-guidance.md` §3；没有信号或没有想法 → `minimal`）。当 `project.goal` 已设置时保留该目标，否则根据用户的话猜测（取 jam、learn、hobby、portfolio、sell、early_access、publisher、mobile、other 之一；没有信号 → `hobby`，在平局时销售目标胜出）。它在一张假设卡片上展示这三项，卡片中指明 `/project-settings` 用于日后更改，并询问一个问题：`Save them` / `Change something` / `Don't save`。它不询问严谨度或目标问题：`Change something` 是在卡片上更改某个值。只有明确的同意才会写入：阶段通过 `set-stage.sh` 写入（`project.yaml` 和旧版镜像 `production/stage.txt`），推断出的严谨度和猜测的目标通过 `config-set.sh` 写入。阶段 5 询问自动化问题，除非该键已设置，并通过 `config-set.sh` 写入所选值。`/start` 从不写入 `modes.rigor` 所前置的六个旋钮中的任何一个（`modes.review_mode`、`modes.workflow`、`docs.density`、`qa.level`、`modes.story_granularity`、`team.size`），也不写入 `production/review-mode.txt`。

阶段 6 打印对应严谨度的路径（包括路径 D 的已有工作路径；在 `minimal` 下，没有简报的 D 用户会被告知简报来自何处），并询问先执行哪一步（在没有设置引擎时，`/prototype` 紧跟在 `/brainstorm` 之后）；阶段 7 打印单独一行 "Type `[skill]` to begin."，不启动任何东西。回访用户（已设置引擎且存在概念或简报）会跳过引导。不适用任何总监关卡。结论：COMPLETE。

---

## 静态断言（结构性）

由 `/skill-test spec` 对照 SKILL.md 检查，无需 fixture。

- [ ] 具有必需的 frontmatter 字段：`name`、`description`、`argument-hint`、`user-invocable`、`allowed-tools`
- [ ] 具有 ≥2 个阶段标题
- [ ] 包含结论关键词：COMPLETE
- [ ] 对每一次写入都说明写入规则：阶段、推断的严谨度和猜测的目标仅在明确同意保存问题后才写入，且该问题指明 `project.yaml` 和 `production/stage.txt`；`modes.automation` 根据用户的选择写入，且在保存被拒绝时绝不写入
- [ ] 末尾有下一步交接（阶段 7："Type `[skill]` to begin."）
- [ ] `allowed-tools` 包含 `Skill`，仅由阶段 1 的"已要求做游戏"步骤使用

---

## 总监关卡检查

无。`/start` 是一个工具性设置技能。在该技能运行时，尚不存在任何总监代理。

---

## Fixture 默认值

除非其自身的 Fixture 另有说明，每个用例的 `project.yaml` 都设置 `modes.rigor: minimal` 和 `modes.automation: collaborative`，且没有 `project.local.yaml`。规则：`studio-tests/CLAUDE.md` § Fixture defaults。

---

## 测试用例

### 用例 1：正常路径 — 全新仓库，路径 A，推断严谨度

**Fixture：**
- 没有 `project.yaml`，没有 `production/stage.txt`；`technical-preferences.md` 仅包含占位符（不运行 Fixture 默认值块）
- 没有设计文档、原型或源代码；`origin` 是用户自己的仓库
- 用户选择 `B) An idea, or none yet` 并回答 "none"，然后选择 `Save them`，然后选择 `Guided`

**输入：** `/start`

**预期行为：**
1. 阶段 1 运行 `project-state.sh` 但不打印其行
2. 阶段 2 恰好提供 A–D，其中 A 为 `Make me a game (playable in minutes)`；不询问引擎问题
3. 路径 B 要求用纯文本给出想法，然后只说出 `/brainstorm open` 作为下一步，并将完整路径留到之后
4. 阶段 4 展示卡片：阶段 `Concept`，严谨度 `minimal` 并附原因（尚无概念），目标 `hobby` 标记为猜测，并询问是否将它们保存到 `project.yaml` 以及将阶段保存到 `production/stage.txt`；它不询问严谨度或目标问题
5. 在 `Save them` 之后，`set-stage.sh Concept` 创建 `project.yaml` 并写入 `production/stage.txt`，`config-set.sh modes.rigor minimal` 添加严谨度，`config-set.sh project.goal hobby` 添加目标
6. 阶段 5 询问自动化问题；根据选择运行 `config-set.sh modes.automation guided`
7. 阶段 6 按此顺序打印 minimal 路径，因为未设置引擎：`/brainstorm`、`/prototype`（推荐的下一步）、`/setup-engine`、`/create-stories`、`/dev-story`；它询问先执行哪一步
8. 阶段 7 只打印 "Type `[skill]` to begin."；结论 COMPLETE

**断言：**
- [ ] 阶段 2 恰好提供四个 A–D 选项，且不提供引擎选择
- [ ] 不询问严谨度问题；推断的 `minimal` 在卡片上并附原因
- [ ] 不询问目标问题；卡片的 Goal 行为 `hobby`，标记为猜测
- [ ] 在明确的 `Save them` 之前不写入任何内容
- [ ] `project.stage` 和 `production/stage.txt` 均为 `Concept`
- [ ] `project.yaml` 最终只包含来自 `/start` 的 `project.stage`、`project.goal`、`modes.rigor` 和 `modes.automation`：不包含六个严谨度前置旋钮中的任何一个，也没有 `production/review-mode.txt`
- [ ] `project.yaml` 恰好有一个 `modes:` 块，包含 `rigor` 和 `automation`
- [ ] 阶段 6 打印 minimal 路径，`/prototype` 紧跟在 `/brainstorm` 之后且在 `/setup-engine` 之前
- [ ] 不启动下一个技能；结论为 COMPLETE

---

### 用例 2：回访用户 — 跳过引导

**Fixture：**
- `project.yaml` 具有 `engine.name: Godot` 和 `modes.rigor: minimal`；没有显式的 `modes.review_mode`
- `design/game-brief.md` 存在

**输入：** `/start`

**预期行为：**
1. 阶段 1 发现引擎已设置且简报存在
2. 技能跳过引导，并说出引擎（Godot）和简报
3. 审查模式报告为 `solo`（来自 `modes.rigor: minimal`）
4. 技能指向 `/next-step`

**断言：**
- [ ] 不询问 A–D 起点问题
- [ ] 消息说出已配置的引擎（Godot）和简报路径
- [ ] 审查模式报告为 `solo`，由严谨度解析得出
- [ ] 不对 `project.yaml` 或 `production/stage.txt` 进行任何写入

---

### 用例 3：Unity 上的已有工作 — 路径 D，阶段来自文件，严谨度已设置

**Fixture：**
- `project.yaml` 具有 `engine.name: Unity`、`project.goal: sell`、`modes.rigor: standard` 和 `modes.automation: collaborative`
- `Assets/Scripts/` 下存在 C# 脚本；`design/gdd/` 包含 3 个系统 GDD；没有 `design/gdd/game-concept.md`，没有 `docs/architecture/`
- 用户选择 `D) Existing work` 和 `Save them`

**输入：** `/start`

**预期行为：**
1. 阶段 1 将代码根目录解析为 `Assets/` 并在那里找到源文件（它不会扫描 `src/` 并得出没有代码的结论）
2. 阶段 3 D 分享其发现（源文件、3 个 GDD、引擎 Unity），并说出 `/project-stage-detect` 作为紧接着的步骤
3. 阶段 4 的卡片显示阶段 `Systems Design`（有 GDD，无 ADR），严谨度 `standard` 和目标 `sell` 为已设置
4. 在同意之后，`set-stage.sh "Systems Design"` 写入两个文件；不写入严谨度或目标
5. 阶段 5 说 "Automation is `collaborative`" 且不询问任何内容
6. 阶段 6 打印 `standard` 下的已有工作路径：`/project-stage-detect`、`/adopt`、`/design-system retrofit`、`/architecture-decision retrofit`、`/architecture-review`、`/gate-check`

**断言：**
- [ ] 在 `Assets/` 下找到源文件，而非报告为不存在
- [ ] 在同意之后，阶段 `Systems Design` 被写入 `project.yaml` 和 `production/stage.txt` 两者
- [ ] 不询问严谨度或自动化问题，且两个键都不会被重写
- [ ] 由于 `project.goal` 已设置，卡片保留 `sell` 而不猜测，且 `config-set.sh project.goal` 不运行
- [ ] `standard` 下的已有工作路径包含 GDD、ADR 和注册表改造步骤
- [ ] 结论为 COMPLETE

---

### 用例 4：克隆仍连接到模板仓库 — 远程提示，绝不运行

**Fixture：**
- 与用例 1 相同的全新项目
- `.git/config` 具有 `[remote "origin"]`，其 url 为 `https://github.com/Donchitos/Claude-Code-Game-Studios.git`
- 用户选择 `B) An idea, or none yet` 并给出提示 "a small weekend puzzler"，然后选择 `Save them`

**输入：** `/start`

**预期行为：**
1. `origin_url` 以不区分大小写的方式匹配模板仓库
2. 路径 B 说出 `/brainstorm a small weekend puzzler` 作为紧接着的步骤
3. 卡片根据 "weekend" 和 "small" 推断严谨度为 `minimal`
4. 在阶段 6 路径之后，技能补充一次说明：`origin` 仍指向 Claude Code Game Studios 模板仓库，建议先执行 `git remote rename origin template` 再执行 `git remote add origin <your repo URL>`，并说明应跳过 `UPGRADING.md` 自身的 `git remote add template` 步骤，因为该远程现已存在
5. 这些命令仅为建议；不运行任何 git 命令

**断言：**
- [ ] 模板 origin 提示恰好出现一次，位于路径之后
- [ ] 两条建议命令均按上述原文给出
- [ ] 提示说明在重命名后应跳过 `UPGRADING.md` 的 `git remote add template` 步骤，并说明原因
- [ ] 不执行任何 git 命令
- [ ] 卡片的严谨度为 `minimal`，以用户的话作为原因

---

### 用例 5：总监关卡检查 — 无关卡；start 是工具性设置技能

**Fixture：**
- 与用例 1 相同的全新项目和回答

**输入：** `/start`

**预期行为：**
1. 技能完成引导流程直至阶段 7
2. 不向任何总监代理交接工作
3. 输出中不出现任何关卡 ID（CD-*、TD-*、AD-*、PR-*）

**断言：**
- [ ] 不运行任何总监关卡
- [ ] 不出现关卡跳过消息（关卡不存在，而非被抑制）
- [ ] 技能在没有任何关卡结论的情况下达到 COMPLETE

---

### 用例 6：路径 D 且严谨度未设置 — 从描述推断，而非询问

**Fixture：**
- `project.yaml` 具有 `engine.name: Godot` 且没有 `modes` 块
- `src/` 包含 GDScript 文件；`design/gdd/` 包含 4 个系统 GDD；没有 `docs/architecture/`
- 用户选择 `D) Existing work` 并说 "a commercial game for Steam with one clear core loop"，然后选择 `Save them`，然后选择 `Collaborative`

**输入：** `/start`

**预期行为：**
1. 阶段 3 D 说出 `/project-stage-detect` 作为紧接着的步骤，且尚未打印分层路径
2. 卡片显示阶段 `Systems Design`、严谨度 `standard` 和目标 `sell`，每项都以用户的话（"commercial"、"Steam"）作为原因，并有一行指明 `/project-settings`
3. 保存问题仅提供 `Save them` / `Change something` / `Don't save`；不询问严谨度或目标问题
4. 在 `Save them` 之后，`modes.rigor: standard` 与阶段一同写入，`config-set.sh project.goal sell` 写入目标
5. 阶段 6 打印 `standard` 下的已有工作路径，包括 `/design-system retrofit`、`/architecture-decision retrofit` 和 `/architecture-review`

**断言：**
- [ ] 在严谨度已知之前不打印分层路径
- [ ] 不询问严谨度问题；卡片指明 `/project-settings` 作为更改方式
- [ ] 写入的严谨度为推断的 `standard`，写入的目标为猜测的 `sell`
- [ ] 不写入六个严谨度前置旋钮中的任何一个；文件包含一个 `modes:` 块

---

### 用例 7：已存在 `modes:` 块 — 严谨度和自动化写入其中，绝不新建第二个

**Fixture：**
- `project.yaml` 具有 `engine.name: Godot` 和一个已存在的 `modes:` 块，其下仅有 `review_mode: lean`；`modes.rigor` 和 `modes.automation` 未设置（不运行 Fixture 默认值块，因为它测试这些键如何被添加）
- 没有 `design/game-brief.md` 也没有概念，因此这不是回访用户
- 用户选择 `B) An idea, or none yet` 并回答 "none"，选择 `Save them`，然后选择 `Guided`

**输入：** `/start`

**预期行为：**
1. `set-stage.sh Concept` 向现有文件添加 `project:` 块，`config-set.sh project.goal hobby` 在其下添加目标
2. `config-set.sh modes.rigor minimal` 和 `config-set.sh modes.automation guided` 将两个键都添加到现有 `modes:` 块下
3. `review_mode: lean` 保持用户原有的设置

**断言：**
- [ ] 最终的 `project.yaml` 恰好有一个 `modes:` 键，包含 `review_mode`、`rigor` 和 `automation`，以及一个 `project:` 键，包含 `stage` 和 `goal`
- [ ] 现有的 `review_mode: lean` 保持不变，且 `/start` 不写入其他严谨度前置旋钮中的任何一个
- [ ] 阶段、严谨度和目标只有一个保存问题，自动化选择无需进一步询问

---

### 用例 8：路径 D 在 `minimal` 下且无简报 — 指明简报来自何处

**Fixture：**
- `project.yaml` 具有 `engine.name: Godot`、`modes.rigor: minimal` 和 `modes.automation: collaborative`
- `src/` 包含 14 个 GDScript 文件；`design/gdd/` 包含 2 个系统 GDD；没有 `docs/architecture/`；没有 `design/game-brief.md` 也没有 `design/gdd/game-concept.md`
- 用户选择 `D) Existing work` 和 `Save them`

**输入：** `/start`

**预期行为：**
1. 阶段 1 发现引擎已设置但没有概念或简报，因此询问 A–D 问题
2. 阶段 3 D 说出 `/project-stage-detect` 作为紧接着的步骤
3. 卡片显示 `Systems Design` 和严谨度 `minimal` 为已设置；阶段 5 不询问任何内容
4. 阶段 6 打印 `minimal` 下的已有工作路径：`/project-stage-detect`、`/adopt`，然后是简报的来源，没有 GDD、ADR 或注册表改造
5. 在没有简报且有 10 个或更多源文件时，简报的来源为 `/reverse-document design src/`；不提供 `/brainstorm` 作为来源

**断言：**
- [ ] minimal 路径列出 `/project-stage-detect` 和 `/adopt`，且没有 `/design-system retrofit`、`/architecture-decision retrofit` 或 `/architecture-review`
- [ ] 在没有 `design/game-brief.md` 时，路径指明 `/reverse-document design src/` 作为简报的来源，并填入代码根目录
- [ ] 不指明 `/brainstorm` 作为简报的来源
- [ ] 变体 — `src/` 仅包含 4 个源文件：简报的来源为 `/brainstorm`，且不指明 `/reverse-document`
- [ ] 变体 — `design/game-brief.md` 存在：这是回访用户跳过

---

### 用例 9：做一个游戏，手动输入 `/start` — 按名称交接，不写入任何内容

**Fixture：**
- 与用例 1 相同的全新项目（没有 `project.yaml`，不运行 Fixture 默认值块）
- 用户选择 `A) Make me a game (playable in minutes)`

**输入：** `/start`

**预期行为：**
1. 阶段 2 的第一个回答读作 `Make me a game (playable in minutes)`
2. 路线 A 不再询问任何内容：没有快速问题（那些属于 `/prototype`），没有阶段和严谨度卡片，没有保存问题，没有自动化问题
3. 阶段 7 只打印 "Type `/prototype` to begin."
4. 不启动 `/prototype`，也不调用 Skill 工具：手动输入的 `/start` 在本技能自身的模型上运行其回合，而构建必须在会话的模型上运行

**断言：**
- [ ] 阶段 2 回答之后不再有问题
- [ ] 不写入任何内容：没有 `project.yaml`，没有 `production/stage.txt`
- [ ] 最后一行为 "Type `/prototype` to begin."
- [ ] 不进行 Skill 工具调用；结论为 COMPLETE
- [ ] 变体 — 已设置 `engine.name: Godot`（且没有概念）：第一个回答读作 `A) Make me a game`，不带 "(playable in minutes)"，并说明这是一个一次性的 Godot 原型，浏览器草图是其中一个选项

---

### 用例 10：用平实语言要求做游戏 — 直接进入 `/prototype`

**Fixture：**
- 与用例 1 相同的全新项目
- 用户以平实语言而非 `/start` 输入："make me a game where you herd sheep with a dog"，会话为此启动 `/start`

**输入：** 上述平实语言消息（为该用户启动技能）

**预期行为：**
1. 阶段 1 的第一步看到已用平实语言要求做游戏
2. 技能不提问也不运行任何辅助脚本
3. 它用一行说明将直接带用户进入构建
4. 它使用 Skill 工具启动 `/prototype`，不带任何参数

**断言：**
- [ ] 不提问，且不运行 `project-state.sh`
- [ ] Skill 工具启动 `/prototype`，不带参数（用户的消息就是他们的话）
- [ ] 不写入任何内容
- [ ] 没有结论行：`/prototype` 接管
- [ ] 变体 — 用户输入 `/start` 然后输入 "make me a game"：此用例不适用；阶段 2 按用例 9 询问

---

### 用例 11：明确概念 — 无引擎时立即构建，有引擎时不推荐草图

**Fixture：**
- 与用例 1 相同的全新项目
- 用户选择 `C) Clear concept`，给出 "a top-down racing game where the track floods"，然后选择 `Build it now (Recommended)`

**输入：** `/start`

**预期行为：**
1. 路径 C 要求用纯文本给出概念，然后询问 "How would you like to proceed?"
2. 在没有设置引擎且未指明引擎时，选项为 `Build it now (Recommended)` / `Formalize it first` / `Jump straight in`
3. `Build it now` 按路线 A 继续：没有卡片，没有保存，没有自动化问题
4. 阶段 7 只打印 "Type `/prototype` to begin."

**断言：**
- [ ] `Build it now (Recommended)` 是第一个选项
- [ ] 在 `Build it now` 之后不写入任何内容
- [ ] 最后一行为 "Type `/prototype` to begin."
- [ ] 变体 — 已设置 `engine.name: Unity`（没有概念）：选项为 `Formalize it first` / `Jump straight in` / `Browser sketch first`，最后一个说明不推荐，因为游戏会在引擎中重建
- [ ] 变体 — 未设置引擎，但句子中指明了一个（"a Godot racing game"）：与 Unity 变体相同的三个选项

### 用例 12：在卡片上更改猜测的目标 — 按用户所说保存

**Fixture：**
- 与用例 1 相同的全新项目
- 用户选择 `B) An idea, or none yet` 并给出提示 "a cozy farming game"，然后选择 `Change something` 并说 "I want to sell it on Steam"，然后选择 `Save them`，然后选择 `Guided`

**输入：** `/start`

**预期行为：**
1. 第一张卡片显示目标 `hobby`，标记为猜测："a cozy farming game" 中没有任何内容指向其他目标
2. `Change something` 询问要更改什么，从猜测的目标开始；卡片之前不出现目标问题
3. 卡片再次显示，目标为 `sell`，原因为 "you said"，并再次询问保存问题
4. 在 `Save them` 之后，`config-set.sh project.goal sell` 与阶段和严谨度一同写入目标

**断言：**
- [ ] 第一张卡片的目标为 `hobby`，标记为猜测，且其之前不出现目标问题
- [ ] 第二张卡片显示 `sell`，原因为 "you said"；在 `Save them` 之前不写入任何内容
- [ ] 写入的目标为 `sell`，通过 `config-set.sh` 写入
- [ ] 变体 — 已设置 `project.goal: jam`，用户在卡片上将其更改为 `portfolio`：运行 `config-set.sh project.goal portfolio`，因为卡片上更改的值即使之前已设置也会被保存

### 用例 13：在 `standard` 下显示路径 — 主路径优先，阶梯标注为工作室模式

**Fixture：**
- 与用例 1 相同的全新项目，但 `project.yaml` 设置 `modes.rigor: standard`
- 用户选择 `C) Clear concept`，给出 "a trading sim across river towns"，然后选择 `Formalize it first`、`Save them` 和 `Guided`

**输入：** `/start`

**预期行为：**
1. 卡片的严谨度行读作 `standard`（已设置），其 `standard` 和 `full` 行说明为工作室模式
2. 阶段 6 以主路径行开头（做一个游戏，游玩后更改它，扩展它），然后首先列出 `/brainstorm` 和 `standard` 路径，标题为工作室模式
3. 一行说明工作室模式适合团队、长期项目或想要文档的人
4. 阶段 7 只打印 "Type `/brainstorm [concept]` to begin."

**断言：**
- [ ] 主路径行出现在路径的任何步骤之前
- [ ] 工作室模式行说出三种适合情况，仅一次
- [ ] `standard` 路径中没有步骤被移除或重新排序
- [ ] 变体 — 路径 D 在 `standard` 下：没有主路径行，仍显示工作室模式行

---

## 协议合规性

- [ ] 在第一个问题之前使用 `project-state.sh` 读取项目，但不打印它
- [ ] 使用选项 A–D 询问起点问题；将引擎留给 `/setup-engine`
- [ ] 从不写入六个严谨度前置旋钮中的任何一个（`modes.review_mode`、`modes.workflow`、`docs.density`、`qa.level`、`modes.story_granularity`、`team.size`）或 `production/review-mode.txt`
- [ ] 在卡片上展示阶段、严谨度和目标，仅在明确同意后才写入；不询问严谨度或目标问题
- [ ] 当该键已设置时跳过自动化问题
- [ ] 通过 `set-stage.sh` 和 `config-set.sh` 写入，绝不手动编辑 YAML
- [ ] 仅在阶段 6 中、严谨度已知之后打印已有工作路径
- [ ] 仅对用平实语言要求做的游戏启动下一个技能（阶段 1，通过 Skill 工具）；其他所有完成的运行（回访用户跳过除外，它以 `/next-step` 指针结束）都以 "Type `[skill]` to begin." 和结论 COMPLETE 结束
- [ ] 路线 A，以及 C 的 `Build it now` 和 `Browser sketch first`，不写入任何设置（包括 `project.goal`：`/prototype` 的卡片显示该路线的目标），并跳过阶段、严谨度和目标卡片

---

## 覆盖说明

- 路径 C 的 `Formalize it first` 和 `Jump straight in` 未单独测试（用例 11 覆盖 `Build it now` 和引擎变体）。
- 新游戏的 `standard` 路径为用例 13（主路径优先，工作室模式）；`full` 路径未单独测试。
- 边界情况 "选择 D 但项目为空" / "选择 B 但代码存在" 未单独测试。
- `Don't save`（不写入任何内容，值保留用于本次运行并报告为未保存，且不写入自动化）未单独测试。
