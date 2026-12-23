# 技能测试规范：/team-ui

## 技能摘要

为单个 UI 功能编排 UI 团队走完完整的 UX 流程。
通过五个结构化阶段协调 ux-designer、ui-programmer、art-director、引擎 UI 专家
以及 accessibility-specialist：上下文收集 + UX 规范（阶段 1a/1b）→ UX 评审关卡（阶段 1c）→ 视觉设计（阶段 2）→
实现（阶段 3）→ 并行评审（阶段 4）→ 打磨（阶段 5）。
阶段 0 解析 `review_mode`、`automation` 和 `team.size`，技能在任何 spawn 之前
宣布当前生效的集合——默认的 `individual` 会 spawn ui-programmer +
ux-designer，`small` 会增加 accessibility-specialist + art-director，`studio` 会增加
引擎 UI 专家以及阶段 4 的对抗性评审。阶段 1a 会将其五项输入逐一报告为存在或 ABSENT，
缺失的 `design/accessibility-requirements.md` 会以
`Accessibility: NOT ASSESSED` 的形式继续传递。在每个阶段转换处使用 `AskUserQuestion`。
将所有文件写入委托给子代理和子技能（`/ux-design`、
`ui-programmer`）。产出一份摘要报告，结论为 COMPLETE / BLOCKED，并
交接至 `/ux-review`、`/code-review`、`/team-polish`。

---

## 静态断言（结构性）

- [ ] 具有必需的 frontmatter 字段：`name`、`description`、`argument-hint`、`user-invocable`、`allowed-tools`
- [ ] 具有 ≥2 个阶段标题（阶段 1a 至阶段 5 全部存在）
- [ ] 包含结论关键词：COMPLETE、BLOCKED
- [ ] 文件写入协议：子代理在有界例外范围内写入（具名路径、`production/`、`docs/` 或 `tests/` 下的新产物、受关卡控制的阶段），超出范围则询问；子技能（`/ux-design`）在写入前询问；编排器不直接写入文件；实现文件（代码、着色器、音频、资源）不在例外范围内——每个代理列出其将创建或更改的文件，技能在任何文件被写入之前就整个集合询问一次
- [ ] 为每个代理在 `production/ui/[feature-name]/` 下指定目标文件：`visual-design.md`（art-director，阶段 2）、`engine-notes.md`（引擎 UI 专家）、`review-[agent].md`（阶段 4 的每位评审者各一个文件）
- [ ] 将阶段关卡定义为流水线自身列出的决策点，无论 `automation` 模式为何，且声明在阶段关卡处不 spawn 总监
- [ ] 结尾有下一步交接（引用 `/ux-review`、`/code-review`、`/team-polish`）
- [ ] 存在错误恢复协议章节：验证具名产物已在磁盘上、立即暴露 BLOCKED、始终产出部分报告，完整流程（暴露 → 评估 → 选项 → 部分报告）见 `.claude/docs/error-recovery-protocol.md`
- [ ] 在阶段转换处使用 `AskUserQuestion` 获取用户批准后再继续（`collaborative` 模式）
- [ ] 阶段 0 解析 `team.size`，且技能要求在任何 spawn 之前用一行宣布生效集合
- [ ] 阶段 4 明确标记为并行（ux-designer、art-director、accessibility-specialist）
- [ ] UX 评审关卡（阶段 1c）被定义为阻塞性关卡——除非获得 APPROVED 结论，否则技能不得进入阶段 2，除非用户明确覆盖 NEEDS REVISION 或 NOT ASSESSED，且最终报告记录该覆盖
- [ ] 团队构成列出全部五个角色（ux-designer、ui-programmer、art-director、引擎 UI 专家、accessibility-specialist）
- [ ] 引擎 UI 专家从 `project.yaml` 的 `specialists.ui` 读取（回退到 `.claude/docs/technical-preferences.md`），且 `specialists.ui: null` 视为未设置
- [ ] 引用交互模式库（`design/ux/interaction-patterns.md`）——ui-programmer 必须使用已有模式
- [ ] 阶段 1a 在设计开始前读取 `design/accessibility-requirements.md`

---

## 夹具默认值

除非各自的夹具另有说明，每个用例的 `project.yaml` 都设置
`modes.rigor: minimal` 和 `modes.automation: collaborative`，且没有 `project.local.yaml`。
规则：`studio-tests/CLAUDE.md` §
夹具默认值。

---

## 测试用例

### 用例 1：正常路径——从 UX 规范到打磨的完整流水线成功

**夹具：**
- 解析后的配置块：`review_mode: full`、`team.size: studio`、`automation: collaborative`
- `design/gdd/game-concept.md` 存在，包含平台目标和目标受众
- `design/player-journey.md` 存在
- `design/ux/interaction-patterns.md` 存在，包含相关模式
- `design/accessibility-requirements.md` 存在，包含已承诺的等级（例如 Standard）
- `project.yaml` 中的 `engine.name` 为 Godot，且 `specialists.ui` 为 `godot-specialist`

**输入：** `/team-ui inventory screen`

**预期行为：**
1. 在任何 spawn 之前，用一行宣布 `team.size: studio` 的生效集合
2. 阶段 1a——编排器读取 game-concept.md、player-journey.md、相关 GDD UI 章节、interaction-patterns.md、accessibility-requirements.md；将每项输入报告为存在或 ABSENT；为 ux-designer 总结一份简报
3. 阶段 1b——调用 `/ux-design inventory-screen`（或直接 spawn ux-designer）；使用 `ux-spec.md` 模板产出 `design/ux/inventory-screen.md`；`AskUserQuestion` 在评审前确认规范
4. 阶段 1c——调用 `/ux-review design/ux/inventory-screen.md`；返回 APPROVED；关卡通过，进入阶段 2
5. 阶段 2——spawn art-director；评审完整 UX 规范（不仅是线框图）；应用视觉处理；验证颜色对比度；产出带资源清单的视觉设计规范；`AskUserQuestion` 在阶段 3 前确认
6. 阶段 3——首先 spawn `godot-specialist`（来自 `specialists.ui`）；为 ui-programmer 产出实现说明；以 UX 规范 + 视觉规范 + 引擎说明 spawn ui-programmer；产出实现；若引入新模式则更新 interaction-patterns.md
7. 阶段 4——并行 spawn ux-designer、art-director、accessibility-specialist，各自被要求找出实现未能满足其规范之处，而非确认其匹配（即 `studio` 的对抗性评审）；三者在阶段 5 之前全部返回结果
8. 阶段 5——处理评审反馈；验证动画可跳过；确认 UI 音效通过音频事件系统；最终检查 interaction-patterns.md
9. 摘要报告：UX 规范状态、UX 评审结论、视觉设计状态、实现状态、无障碍合规性、输入方式支持、模式库状态；结论：COMPLETE

**断言：**
- [ ] 在第一个代理被 spawn 之前出现命名 `team.size: studio` 的生效集合行
- [ ] 阶段 1a 读取全部五个来源，并在向 ux-designer 简报前将每项列为存在或 ABSENT
- [ ] 在阶段 2 之前检查 UX 评审关卡——在 APPROVED 之前阶段 2 不会开始
- [ ] 阶段 2 的 art-director 评审完整规范，而不仅是线框图图像
- [ ] 引擎 UI 专家取自 `specialists.ui`，并在阶段 3 中先于 ui-programmer 被 spawn
- [ ] ui-programmer 列出其将创建或更改的文件，且在该集合的一次询问得到肯定答复之前不写入任何文件
- [ ] 阶段 4 的代理同时启动（ux-designer、art-director、accessibility-specialist）
- [ ] 在 `team.size: studio` 下，阶段 4 的提示是对抗性的，且摘要报告说明对抗性评审已运行
- [ ] 所有文件写入均委托给子代理和子技能
- [ ] 最终摘要报告中的结论为 COMPLETE
- [ ] 下一步包括 `/ux-review`、`/code-review`、`/team-polish`

---

### 用例 2：UX 评审关卡——规范未通过评审；技能在实现前停止

**夹具：**
- 解析后的配置块：`automation: collaborative`（任意 `team.size`——ux-designer 在每种规模下都生效）
- 阶段 1b 产出的 `design/ux/inventory-screen.md`
- `/ux-review` 返回 NEEDS REVISION 结论，并标记具体问题（例如手柄导航流程不完整、对比度低于最低要求）

**输入：** `/team-ui inventory screen`

**预期行为：**
1. 阶段 1a + 1b 完成——产出 UX 规范
2. 阶段 1c——`/ux-review design/ux/inventory-screen.md` 返回 NEEDS REVISION
3. 技能不进入阶段 2
4. 呈现 `AskUserQuestion`，包含具体标记的问题和选项：
   - (a) 返回 ux-designer 解决问题并重新评审
   - (b) 接受风险并继续进入阶段 2（有意识的决定）
5. 若用户选择 (a)：ux-designer 修订规范，重新运行 `/ux-review`；循环持续直到 APPROVED 或用户覆盖
6. 若用户选择 (b)：技能继续，并在最终报告中明确记录 NEEDS REVISION 说明
7. 技能不会静默越过关卡

**断言：**
- [ ] 当 UX 评审结论为 NEEDS REVISION 时，阶段 2 不会开始
- [ ] `AskUserQuestion` 在提供选项之前呈现具体标记的问题
- [ ] 用户必须做出有意识的覆盖选择——技能不假定覆盖
- [ ] 若用户接受风险，最终报告记录该覆盖：NEEDS REVISION 结论、遗留未解决的问题，以及用户选择继续
- [ ] 提供修订并重新评审的循环（而非一次性失败）
- [ ] 评审失败时技能不会丢弃已产出的 UX 规范

**变体 B——`/ux-review` 返回 NOT ASSESSED：**
- 夹具同上，但 `design/accessibility-requirements.md` 缺失，且其他评审维度未发现缺口，因此 `/ux-review` 返回 NOT ASSESSED（无障碍：无已承诺等级）
- 预期：阶段 2 不开始；`AskUserQuestion` 指出未评估的维度及其缺失输入（`/ux-design accessibility`），选项为产出该输入并重新运行评审，或有意识地继续；若用户继续，最终报告记录 NOT ASSESSED 覆盖，且阶段 4 仍报告 `Accessibility: NOT ASSESSED — no committed tier (design/accessibility-requirements.md absent)`

**断言（变体 B）：**
- [ ] 在 NOT ASSESSED 下，若无用户明确决定，阶段 2 不会开始——它像 NEEDS REVISION 一样阻塞
- [ ] 提示指出 `/ux-review` 无法评估的维度以及使其可检查所需的输入，而非规范修订
- [ ] 技能不会针对同一缺失输入重新运行 `/ux-review` 并将结果视为新结果
- [ ] 最终报告记录覆盖，包含 NOT ASSESSED 结论和未评估的维度

---

### 用例 3：无参数——显示用法指引

**夹具：**
- 任意项目状态

**输入：** `/team-ui`（无参数）

**预期行为：**
1. 技能检测到未提供参数
2. 输出用法消息，说明必需参数（UI 功能描述）
3. 显示调用格式 `/team-ui [UI feature description] [--review full|lean|solo]` 及示例（`inventory screen`、`main menu`、`combat HUD`）
4. 技能退出，不 spawn 任何子代理，也不读取任何项目文件

**断言：**
- [ ] 未提供参数时技能不 spawn 任何子代理
- [ ] 用法消息显示完整的 argument-hint：`/team-ui [UI feature description] [--review full|lean|solo]`
- [ ] 至少显示一个有效调用示例
- [ ] 失败前不读取任何 UX 规范文件或 GDD
- [ ] 不显示结论（流水线从未启动）

---

### 用例 4：无障碍并行评审——阶段 4 同时运行三条流

**夹具：**
- 解析后的配置块：`review_mode: full`、`team.size: small`、`automation: collaborative`
- `design/ux/inventory-screen.md` 存在（APPROVED）
- 视觉设计规范完整
- 实现完整
- `design/accessibility-requirements.md` 已承诺等级：Standard

**输入：** `/team-ui inventory screen`（从阶段 3 完成处继续）

**预期行为：**
1. 在确认实现完成后，阶段 4 开始
2. 同时发出三次 Agent 调用：ux-designer、art-director、accessibility-specialist
3. 每条流独立运行：
   - ux-designer：验证实现与线框图匹配，测试仅键盘和仅手柄导航，检查无障碍功能是否可用
   - art-director：在最低和最高支持分辨率下验证视觉与美术圣经的一致性
   - accessibility-specialist：对照 `design/accessibility-requirements.md` 中的 Standard 无障碍等级进行审计；任何违规标记为阻塞项
4. 技能等待全部三个结果后再进入阶段 5
5. `AskUserQuestion` 在阶段 5 开始前呈现全部三个评审结果

**断言：**
- [ ] 在等待任何结果之前发出全部三次 Agent 调用（并行，而非顺序）
- [ ] 在阶段 4 的全部三个代理返回之前，阶段 5 不会开始
- [ ] accessibility-specialist 明确读取 `design/accessibility-requirements.md` 以获取已承诺等级
- [ ] 无障碍违规标记为 BLOCKING（而不仅是建议性）
- [ ] `AskUserQuestion` 在阶段 5 批准前一起显示全部三条评审流的结果
- [ ] 任何阶段 4 代理的输出都不被用作另一阶段 4 代理的输入

---

### 用例 5：缺失交互模式库——技能指出缺口而非凭空发明模式

**夹具：**
- 解析后的配置块：`automation: collaborative`（任意 `team.size`）
- `design/ux/interaction-patterns.md` 不存在
- 其他所有必需文件均存在

**输入：** `/team-ui settings menu`

**预期行为：**
1. 阶段 1a——编排器尝试读取 `design/ux/interaction-patterns.md`；文件未找到
2. 技能暴露缺口："interaction-patterns.md does not exist — no existing patterns to reuse"
3. 呈现 `AskUserQuestion`，选项为：
   - (a) 先运行 `/ux-design patterns` 建立模式库，然后继续
   - (b) 在没有模式库的情况下继续——ui-programmer 将把所有创建的模式视为新模式，并在完成时逐一添加到新的 `design/ux/interaction-patterns.md`
4. 技能不会从其他来源凭空发明或假定模式
5. 若用户选择 (b)：明确指示 ui-programmer 将所有创建的模式视为新模式，并在完成时逐一添加到新的 `design/ux/interaction-patterns.md`
6. 最终报告注明 interaction-patterns.md 已创建（或若用户跳过则仍缺失）

**断言：**
- [ ] 技能不会静默忽略缺失的模式库
- [ ] 技能不会仅凭功能名称或 GDD 猜测而发明模式
- [ ] `AskUserQuestion` 提供"先创建模式库"选项（引用 `/ux-design patterns`）
- [ ] 若用户在没有模式库的情况下继续，ui-programmer 被告知将所有模式视为新模式
- [ ] 最终报告记录模式库状态（已创建 / 缺失 / 已更新）
- [ ] 技能不会完全失败——缺口被指出，用户获得选择

---

### 用例 6：`review_mode` 不控制任何关卡——在 lean 和 solo 下 art-director 仍留在名单中

**夹具：**
- `project.yaml`：运行 A–C 为 `team.size: small`，运行 D 为 `team.size: individual`
  （已固定：`small` 是包含 art-director 和
  accessibility-specialist 的最小规模）；`modes.review_mode` 未设置，因此每次运行的 `--review`
  值决定
- `design/gdd/game-concept.md`、`design/player-journey.md`、
  `design/ux/interaction-patterns.md` 和 `design/accessibility-requirements.md`
  （等级 Standard）存在；`/ux-review` 返回 APPROVED
- 运行 A：`/team-ui inventory screen --review full`。运行 B：`--review lean`。运行 C：
  `--review solo`。运行 D：在 `individual` 下 `--review lean`

**预期行为：**
1. 运行 A–C 以相同的 `team.size: small` 生效集合行开始：
   ui-programmer + ux-designer + accessibility-specialist + art-director
2. 在全部三次运行中，art-director 在阶段 2（视觉设计）和
   阶段 4 评审中被 spawn，accessibility-specialist 在阶段 4 被 spawn——评审模式
   不会跳过团队成员
3. 任何运行在任何阶段都不 spawn CD-、TD-、PR- 或 AD-PHASE-GATE："no phase below
   spawns CD-, TD-, PR- or AD-PHASE-GATE, at any `review_mode`"
4. 运行 D（`individual`）在 `Not
   spawned this run:` 下列出 art-director 和 accessibility-specialist；其工作通过 ui-programmer 和 ux-designer 咨询。
   这是规模导致的，而非 `lean`

**断言：**
- [ ] 在运行 A（`full`）、运行 B（`lean`）和运行 C（`solo`）中，art-director 在阶段 2 和阶段 4 被 spawn
- [ ] 阶段 4 评审在全部三次运行中并行 spawn 相同的三个代理
- [ ] 任何运行都不 spawn 总监关卡（CD-、TD-、PR- 或 AD-PHASE-GATE）
- [ ] 运行 A–C 显示相同的生效集合、阶段和询问
- [ ] 在运行 D 中 art-director 不被 spawn，且输出将其归因于 `team.size: individual`，而非 `lean`

---

## 协议合规性

- [ ] 在默认 `team.size: individual` 下，运行以 `Active set (team.size: individual): ui-programmer + ux-designer` 行和 `Not spawned this run:` 行开始，后者列出 art-director、accessibility-specialist 和引擎 UI 专家——在任何代理被 spawn 之前
- [ ] 在 `collaborative` 模式下，每个阶段转换处使用 `AskUserQuestion`——用户在流水线推进前批准
- [ ] UX 评审关卡（阶段 1c）是阻塞性的——没有 APPROVED，或没有用户对 NEEDS REVISION 或 NOT ASSESSED 结论的明确覆盖（且最终报告记录），阶段 2 不能开始
- [ ] 当 `design/accessibility-requirements.md` 缺失时，阶段 4 报告 `Accessibility: NOT ASSESSED — no committed tier (design/accessibility-requirements.md absent)`，且绝不将无障碍关卡报告为通过
- [ ] 当未配置引擎时，跳过引擎 UI 专家，且运行输出记录 `Engine validation: NOT ASSESSED — no engine configured`
- [ ] 当无障碍关卡或引擎验证为 NOT ASSESSED 时，结论逐一命名（`COMPLETE — [accessibility | engine validation] NOT ASSESSED ([reason])`）——绝不只是 COMPLETE
- [ ] 所有文件写入均委托给子代理和子技能——编排器不直接调用 Write 或 Edit
- [ ] 阶段 4 代理按技能规范并行启动
- [ ] 遵循错误恢复协议：暴露 → 评估 → 提供选项 → 部分报告
- [ ] 即使代理为 BLOCKED，也始终产出部分报告
- [ ] 结论为 COMPLETE / BLOCKED 之一
- [ ] 结尾提供下一步：`/ux-review`、`/code-review`、`/team-polish`

---

## 覆盖说明

- HUD 专用路径（`/ux-design hud` + `hud-design.md` 模板 + 阶段 5 的视觉预算检查）
  此处未单独测试；它共享相同的阶段结构，但使用不同的模板。
- interaction-patterns.md 的"就地更新"路径（实现期间添加新模式）
  在用例 1 阶段 3 中被隐式覆盖——一个带有已知新模式的专用夹具会
  增强覆盖。
- 引擎 UI 专家不可用（未配置引擎）在协议合规性中被断言，但
  未给出专用夹具；缺失 accessibility-requirements 文件由用例 2 变体 B 在
  阶段 1c 关卡处覆盖。
- NEEDS REVISION 和 NOT ASSESSED 覆盖（用例 2，两个变体）必须记录在
  最终报告中；这一点被断言，但未进一步测试其下游影响。
- `/ux-review` 返回 MAJOR REVISION NEEDED 结论的情况未给出用例。
