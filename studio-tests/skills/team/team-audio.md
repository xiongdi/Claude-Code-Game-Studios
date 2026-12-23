# 技能测试规范：/team-audio

## 技能摘要

通过四步流水线编排音频团队：音频方向（audio-director）→ 并行进行音效设计与无障碍审查（sound-designer + accessibility-specialist）→ 并行进行技术实现与引擎验证（technical-artist + 主引擎专家）→ 代码集成（gameplay-programmer）。阶段 0 解析 `review_mode`、`automation` 和 `team.size`，技能在步骤 1 之前用一行公告当前启用的智能体集合——在默认的 `team.size: individual` 下只生成 sound-designer，其他所有智能体都通过它来咨询。在生成智能体之前，读取相关的 GDD、声音圣经（如果存在）以及现有的音频资产列表。子智能体将工作产物写入编排器指定的路径，这属于有界写入例外；编排器自行汇编音频设计文档，并且只有在通过 `AskUserQuestion` 询问之后才将其写入 `design/audio/audio-[feature].md`。在每个步骤转换处使用 `AskUserQuestion`。当音频设计文档产出时判定为 COMPLETE，当未解决的依赖阻止流水线时判定为 BLOCKED。当未配置引擎时跳过引擎专家，并记录 `Engine validation: NOT ASSESSED`。

---

## 静态断言（结构性）

- [ ] 具有必需的前置元数据字段：`name`、`description`、`argument-hint`、`user-invocable`、`allowed-tools`
- [ ] 具有 ≥2 个步骤/阶段标题
- [ ] 包含判定关键词：COMPLETE、BLOCKED
- [ ] 包含 "File Write Protocol" 章节
- [ ] 子智能体的写入仅限于有界例外——编排器指定的路径、`production/`、`docs/` 或 `tests/` 下的新产物、由 `AskUserQuestion` 把关的步骤；在这些边界内不逐次提示写入，边界外则询问 "May I write"；实现文件（代码、着色器、音频、资产）不在其内——每个智能体列出它将创建或更改的文件，技能在写入任何文件之前对该集合询问一次
- [ ] 为每个智能体在 `production/audio/[feature]/` 下指定一个目标文件：`direction.md`（audio-director）、`sfx-spec.md`（sound-designer）、`accessibility.md`（accessibility-specialist）、`integration-plan.md`（technical-artist）、`engine-notes.md`（引擎专家）
- [ ] 将阶段门定义为流水线自身列出的决策点，无论 `automation` 模式为何，并且声明在阶段门处不生成总监
- [ ] 汇编后的音频设计文档由编排器写入，且仅在通过 `AskUserQuestion` 询问 "May I write the audio design to `design/audio/audio-[feature].md`?" 之后（`design/` 在有界例外之外）
- [ ] 每个智能体提示都以返回契约结尾：写入的路径、≤5 条要点的摘要、BLOCKED/CONCERNS 项各一行
- [ ] 结尾有下一步交接（引用 `/dev-story`、`/asset-audit`）
- [ ] 存在错误恢复协议章节：在将某步骤视为完成之前验证指定产物已在磁盘上，立即暴露 BLOCKED，始终产出部分报告，完整流程见 `.claude/docs/error-recovery-protocol.md`
- [ ] 在步骤转换处、继续之前使用 `AskUserQuestion`（`collaborative` 模式）
- [ ] 阶段 0 解析 `review_mode`、`automation` 和 `team.size`，并要求在步骤 1 之前用一行公告当前启用的集合
- [ ] 步骤 2 明确并行生成 sound-designer 和 accessibility-specialist，并且 How to Delegate 列出 `accessibility-specialist`
- [ ] 步骤 2 将没有视觉提示或字幕的游戏关键音频事件标记为 BLOCKING，步骤 3 等待用户解决或接受它
- [ ] 步骤 3 明确并行生成 technical-artist 和引擎专家（当引擎已配置时）
- [ ] 技能在上下文收集期间读取 `design/audio/sound-bible.md` 处的声音圣经（如果存在）；仍位于 `design/gdd/sound-bible.md`（较早位置）的声音圣经也会被读取，并建议将其移动
- [ ] 输出文档保存到 `design/audio/audio-[feature].md`

---

## 夹具默认值

除非某个用例自己的夹具另有说明，否则每个用例的 `project.yaml` 都设置 `modes.rigor: minimal` 和 `modes.automation: collaborative`，且没有 `project.local.yaml`。规则：`studio-tests/CLAUDE.md` § 夹具默认值。

---

## 测试用例

### 用例 1：正常路径——所有步骤完成，音频设计文档已保存

**夹具：**
- 解析后的配置块：`team.size: studio`、`automation: collaborative`
- `project.yaml` 中的 `engine.name` 为 Godot
- 目标功能的 GDD 存在于 `design/gdd/combat.md`
- 声音圣经存在于 `design/audio/sound-bible.md`
- 现有音频资产列于 `assets/audio/`
- 计划中的音频事件列表不存在无障碍缺口

**输入：** `/team-audio combat`

**预期行为：**
1. 在任何生成之前，用一行公告 `team.size: studio` 的启用集合
2. 上下文收集：编排器在生成任何智能体之前读取 `design/gdd/combat.md`、`design/audio/sound-bible.md` 和 `assets/audio/` 资产列表
3. 步骤 1：生成 audio-director；为战斗定义声音身份、情感基调、自适应音乐方向、混音目标和自适应音频规则
4. `AskUserQuestion` 呈现音频方向；用户在步骤 2 开始前批准
5. 步骤 2：并行生成 sound-designer 和 accessibility-specialist；sound-designer 产出音效规格、带触发条件的音频事件列表和混音分组；accessibility-specialist 识别关键游戏音频事件，并指定视觉回退和字幕要求
6. `AskUserQuestion` 呈现音效规格和无障碍要求；用户在步骤 3 开始前批准
7. 步骤 3：并行生成 technical-artist 和 `godot-specialist`（由 `engine.name` 推导）；technical-artist 设计总线结构、中间件集成、内存预算和流式加载策略；引擎专家验证该集成方法是否符合所固定引擎的惯用做法
8. `AskUserQuestion` 呈现技术方案；用户在步骤 4 开始前批准
9. 步骤 4：生成 gameplay-programmer；它首先返回将创建或更改的代码和测试文件，编排器对该集合询问一次，只有在得到同意之后才将音频事件接入游戏玩法触发器、实现自适应音乐、设置遮挡区域并编写音频事件触发器的单元测试
10. 对于每个步骤，编排器在将步骤视为完成之前检查智能体返回契约中指定的路径是否存在
11. 编排器自行将所有输出汇编为单个音频设计文档（不会重新生成子智能体来编写它）
12. 编排器通过 `AskUserQuestion` 询问："May I write the audio design to `design/audio/audio-combat.md`?"，并且仅在批准后写入
13. 摘要输出列出：音频事件数量、估计资产数量、实现任务以及任何未决问题
14. 判定：COMPLETE

**断言：**
- [ ] 在生成第一个智能体之前出现命名 `team.size: studio` 的启用集合行
- [ ] 声音圣经存在时在上下文收集期间（步骤 1 之前）被读取
- [ ] audio-director 在 sound-designer 或 accessibility-specialist 之前生成
- [ ] `AskUserQuestion` 出现在步骤 1 输出之后、步骤 2 启动之前
- [ ] 步骤 2 中 sound-designer 和 accessibility-specialist 的 Agent 调用同时发出
- [ ] 步骤 3 中 technical-artist 和 `godot-specialist` 的 Agent 调用同时发出
- [ ] 在步骤 3 的 `AskUserQuestion` 获批之前不启动 gameplay-programmer
- [ ] 在对其实现集合的一次询问得到同意之前，gameplay-programmer 不写入任何代码或测试文件
- [ ] 音频设计文档由编排器写入 `design/audio/audio-combat.md`（而非其他路径），且仅在其 `AskUserQuestion` 批准之后
- [ ] 摘要包含音频事件数量和估计资产数量
- [ ] 文档交付后判定为 COMPLETE

---

### 用例 2：无障碍缺口——关键游戏音频事件没有视觉回退

**夹具：**
- 解析后的配置块：`team.size: studio`、`automation: collaborative`
- 目标功能的 GDD 存在
- 步骤 1 和步骤 2 正在进行中
- sound-designer 的音频事件列表包含 "EnemyNearbyAlert"——一个空间音频提示，警告玩家有敌人正从屏幕外接近
- accessibility-specialist 审查事件列表并发现 "EnemyNearbyAlert" 没有视觉回退（未指定屏幕指示器、字幕或手柄震动）

**输入：** `/team-audio stealth`（步骤 2 场景）

**预期行为：**
1. 步骤 1–2 继续进行；并行生成 accessibility-specialist 和 sound-designer
2. accessibility-specialist 返回其审查结果，并带有一个 BLOCKING 关注项："`EnemyNearbyAlert` 是一个关键游戏音频事件（警告玩家屏幕外的威胁），但没有视觉回退——听障玩家无法察觉此威胁。"
3. 编排器在呈现 `AskUserQuestion` 之前在对话中写下该关注项
4. `AskUserQuestion` 将该无障碍关注项作为 BLOCKING 问题呈现，选项例如：
   - 为 EnemyNearbyAlert 添加视觉指示器（例如 HUD 上的方向箭头）并继续
   - 添加手柄触觉反馈作为回退并继续
   - 在此停止，并在进入步骤 3 之前解决所有无障碍缺口
5. 在用户解决或明确接受该缺口之前，不启动步骤 3（technical-artist + 引擎专家）
6. 如果用户停止：产出步骤 1–2 输出的部分报告，判定为 `BLOCKED — [reason]`，并指明未解决的 EnemyNearbyAlert 缺口
7. 如果用户接受该缺口并继续：该缺口列在最终摘要的未决问题中

**断言：**
- [ ] 无障碍缺口在报告中被标记为 BLOCKING（而非建议性）
- [ ] 陈述了具体事件名称（"EnemyNearbyAlert"）以及缺口的性质
- [ ] `AskUserQuestion` 在启动步骤 3 之前呈现该缺口
- [ ] 至少提供一个解决选项（添加视觉回退、添加触觉回退）
- [ ] 在缺口未解决且没有用户明确授权的情况下不启动步骤 3
- [ ] 如果用户停止，判定为 `BLOCKED — [reason]` 并指明该缺口，且步骤 1–2 的输出保留在部分报告中；如果用户将其继续推进，最终摘要将其列为未决问题

---

### 用例 3：无参数——用法指引或设计文档推断

**夹具：**
- 任意项目状态

**输入：** `/team-audio`（无参数）

**预期行为：**
1. 技能检测到未提供参数
2. 输出用法指引：例如 "Usage: `/team-audio [feature or area to design audio for] [--review full|lean|solo]` — specify the feature or area to design audio for (e.g., `combat`, `main menu`, `forest biome`, `boss encounter`)"
3. 技能退出，不生成任何智能体

**断言：**
- [ ] 未提供参数时技能不生成任何智能体
- [ ] 用法消息显示完整的 argument-hint——`/team-audio [feature or area to design audio for] [--review full|lean|solo]`——以及参数示例
- [ ] 技能不会在没有用户指示的情况下尝试从现有设计文档推断功能
- [ ] 不使用 `AskUserQuestion`——输出为直接指引

---

### 用例 4：缺少声音圣经——技能指出缺口并在没有它的情况下继续

**夹具：**
- 解析后的配置块：`team.size: small`、`automation: collaborative`
- 目标功能的 GDD 存在于 `design/gdd/main-menu.md`
- `design/audio/sound-bible.md` 或 `design/gdd/sound-bible.md` 处均不存在声音圣经
- 引擎已配置；其他上下文文件存在

**输入：** `/team-audio main menu`

**预期行为：**
1. 上下文收集：编排器读取 `design/gdd/main-menu.md` 并检查 `design/audio/sound-bible.md`
2. 未找到声音圣经；编排器用一行指出缺口："No sound bible at `design/audio/sound-bible.md`; audio direction starts from the GDDs alone"
3. 流水线在没有声音圣经作为输入的情况下正常进行全部四个步骤
4. 步骤 1 中的 audio-director 被告知不存在声音圣经，必须仅从功能 GDD 建立声音身份
5. Next Steps 建议创建声音圣经并说明由谁编写：`audio-director` 智能体从 `.claude/docs/templates/sound-bible.md` 起草 `design/audio/sound-bible.md`，以本次运行的步骤 1 方向为起点，并在写入前询问

**断言：**
- [ ] 编排器在上下文收集期间（步骤 1 之前）检查声音圣经
- [ ] 缺失的声音圣经在对话中被明确指出——而非被静默忽略
- [ ] 流水线不因缺失声音圣经而停止
- [ ] audio-director 在其提示上下文中被告知不存在声音圣经
- [ ] Next Steps 建议创建声音圣经并指明其作者——`audio-director`，从 `.claude/docs/templates/sound-bible.md` 起草
- [ ] 技能在本次运行中不自行写入 `design/audio/sound-bible.md`
- [ ] 如果所有其他步骤成功，判定仍为 COMPLETE

---

### 用例 5：引擎未配置——跳过引擎专家步骤并记录

**夹具：**
- 解析后的配置块：`team.size: studio`、`automation: collaborative`
- `project.yaml` 中 `engine.name` 未设置，且 `.claude/docs/technical-preferences.md` 没有主引擎专家（显示 `[TO BE CONFIGURED]`）
- 目标功能的 GDD 存在
- 声音圣经可能存在也可能不存在

**输入：** `/team-audio boss encounter`

**预期行为：**
1. 步骤 1–2 正常进行（audio-director、sound-designer、accessibility-specialist）
2. 步骤 3：technical-artist 正常生成；引擎专家的生成被跳过
3. 运行输出记录：`Engine validation: NOT ASSESSED — no engine configured (engine.name unset in project.yaml)`
4. 步骤 4：gameplay-programmer 仍然运行——缺失的引擎不被视为阻塞项
5. 判定：`COMPLETE — engine validation NOT ASSESSED (no engine configured)`——跳过是优雅的，不是阻塞项，且绝不是单纯的 COMPLETE

**断言：**
- [ ] 未配置引擎时不生成引擎专家
- [ ] 技能不因缺失引擎配置而报错
- [ ] 运行输出包含 `Engine validation: NOT ASSESSED — no engine configured` 及 `engine.name` 原因——跳过不被静默省略
- [ ] 本次运行中引擎集成绝不被描述为已验证或通过
- [ ] 步骤 3 中仍生成 technical-artist（跳过仅适用于引擎专家）
- [ ] 步骤 4 中 gameplay-programmer 仍然运行
- [ ] 判定为 `COMPLETE — engine validation NOT ASSESSED (…)`，绝不是单纯的 COMPLETE（引擎未配置是优雅情况，不是阻塞项）

---

### 用例 6：`review_mode` 不把关任何内容——在 full、lean 和 solo 下的相同请求

**夹具：**
- `project.yaml`：`modes.review_mode: lean`（固定：以下运行覆盖或保留它），`team.size: studio`（固定：以便流水线中的每个步骤和智能体都处于活动状态）
- `engine.name` 为 Godot；`design/gdd/combat.md` 和 `design/audio/sound-bible.md` 存在；事件列表中没有无障碍缺口
- 运行 A：`/team-audio combat --review full`。运行 B：`/team-audio combat`（解析为 `lean`）。运行 C：`/team-audio combat --review solo`

**预期行为：**
1. 三次运行都以相同的 `team.size: studio` 启用集合行开头
2. 三次运行都以相同的智能体执行相同的四个步骤：audio-director，然后是 sound-designer + accessibility-specialist，然后是 technical-artist + `godot-specialist`，然后是 gameplay-programmer。这些是执行步骤的团队成员，而非总监门
3. 任何运行在任何步骤都不生成 CD-、TD-、PR- 或 AD-PHASE-GATE："no phase below spawns CD-, TD-, PR- or AD-PHASE-GATE, at any `review_mode`"
4. 每个步骤转换处的 `AskUserQuestion`、对音频设计文档的单次询问以及判定在三次运行中均相同

**断言：**
- [ ] 运行 A（`full`）、运行 B（`lean`）或运行 C（`solo`）中均不生成总监门（CD-、TD-、PR- 或 AD-PHASE-GATE）
- [ ] 三次运行中的启用集合、每步生成的智能体以及步骤转换询问次数完全相同
- [ ] `--review full` 不增加审查步骤，`--review solo` 不删除步骤：只有 `team.size` 改变生成谁
- [ ] 每次运行仅在各自询问之后写入 `design/audio/audio-combat.md`，并以 COMPLETE 结束

---

## 协议合规性

- [ ] 在默认的 `team.size: individual` 下，运行以 `Active set (team.size: individual): sound-designer.` 开头，并有一行 `Not spawned this run:` 指明 audio-director、accessibility-specialist、technical-artist、引擎专家和 gameplay-programmer，通过 sound-designer 咨询——在生成任何智能体之前
- [ ] 上下文收集（GDD、声音圣经、资产列表）在生成任何智能体之前运行
- [ ] 在 `collaborative` 模式下，每个步骤输出之后、下一步骤启动之前使用 `AskUserQuestion`
- [ ] 并行生成：步骤 2（sound-designer + accessibility-specialist）和步骤 3（technical-artist + 引擎专家）在等待结果之前发出所有 Agent 调用
- [ ] 子智能体仅写入编排器指定的路径；它们仅在有界例外（`production/`、`docs/`、`tests/`）内跳过逐次写入提示
- [ ] 编排器仅在明确的 `AskUserQuestion` 批准之后写入汇编后的音频设计文档
- [ ] 指定产物在磁盘上缺失的步骤被视为失败并恢复该智能体——而非报告为完成
- [ ] 任何智能体的 BLOCKED 状态立即以 "[AgentName]: BLOCKED — [reason]" 暴露——而非被静默跳过
- [ ] 当部分智能体完成而其他智能体阻塞时，始终产出部分报告
- [ ] 音频设计文档路径遵循模式 `design/audio/audio-[feature].md`
- [ ] 判定恰好为 COMPLETE（当该步骤被跳过时限定为 `— engine validation NOT ASSESSED ([reason])`）或 BLOCKED——不使用其他判定值
- [ ] Next Steps 交接引用 `/dev-story` 和 `/asset-audit`

---

## 覆盖说明

- 错误恢复协议中的 "Retry with narrower scope" 和 "Skip this agent" 解决路径未单独测试——它们遵循与用例 2 和用例 5 中验证的相同的 `AskUserQuestion` + 部分报告模式。
- 步骤 4（gameplay-programmer）的正常路径行为由用例 1 隐式验证。该步骤的失败模式遵循标准错误恢复协议。
- accessibility-specialist 的字幕和说明文字要求（视觉回退之外）由用例 1 隐式验证。用例 2 聚焦于更严重的情况，即关键游戏事件完全没有回退。
- 引擎专家验证逻辑（惯用集成、版本特定更改）仅针对已配置和未配置状态进行测试。引擎专家输出的具体内容不在本行为规范的范围内。
- `guided` 和 `autonomous` 自动化模式（自动推进、`log_decision`）没有专门的用例；individual 规模的折叠由协议合规性公告检查覆盖，而非完整运行。
