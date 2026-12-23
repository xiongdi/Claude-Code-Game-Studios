# 技能测试规范：/team-polish

## 技能摘要

通过六阶段流水线编排打磨团队：性能评估（performance-analyst，其报告携带优化清单，每项均标明负责人）→ 优化（由各负责人在当前激活集合中实施该清单——engine-programmer 负责引擎级根因，tools-programmer 负责内容工具；performance-analyst 不编写任何游戏代码）→ 视觉打磨（technical-artist，与阶段 2 并行）→ 音频打磨（sound-designer，与阶段 2 并行）→ 加固（qa-tester）→ 签核（编排者收集所有结果并给出 READY FOR RELEASE、NOT ASSESSED 或 NEEDS MORE WORK——当预算未提交或某阶段未运行时为 NOT ASSESSED）。阶段 0 解析 `review_mode`、`automation`、`team.size` 和 `workflow`，技能在阶段 1 之前宣布激活集合——默认的 `individual` 仅生成 performance-analyst + technical-artist，因此没有程序员处于激活状态，报告将优化清单标明为移交至 `/dev-story`；`small` 增加 sound-designer、qa-tester 和 engine-programmer（完整流水线）；`studio` 保留该集合并增加一次对抗性审查。每个 agent 在有界写入例外下（无需逐次写入提示）将带日期的报告写入 `production/polish/` 下的指定路径，编排者声明目前尚无任何内容读取 `production/polish/`。阶段 2–4 的代码、着色器、音频和资源变更不在该例外范围内：一次询问覆盖整个集合。在每个阶段转换处使用 `AskUserQuestion`。仅当阶段 1 识别出引擎级根因时，才条件性地生成 engine-programmer。

---

## 静态断言（结构性）

- [ ] 具有必需的前置元数据字段：`name`、`description`、`argument-hint`、`user-invocable`、`allowed-tools`
- [ ] 具有 ≥2 个阶段标题
- [ ] 包含判定关键词：READY FOR RELEASE、NOT ASSESSED、NEEDS MORE WORK——并声明 NOT ASSESSED 的排序高于 READY FOR RELEASE 且低于 NEEDS MORE WORK
- [ ] 包含“文件写入协议”章节
- [ ] 文件写入委托给子 agent——编排者不直接写入文件
- [ ] 为每个 agent 在 `production/polish/` 下指定目标路径：`[area]-report-[date].md`（performance-analyst）、`[area]-render-notes-[date].md`（technical-artist）、`[area]-engine-fixes-[date].md`（engine-programmer）、`[area]-tool-fixes-[date].md`（tools-programmer）、`[area]-audio-notes-[date].md`（sound-designer）、`[area]-verification-[date].md`（qa-tester）
- [ ] 子 agent 无需逐次写入提示即可写入这些指定的 `production/` 路径（有界例外），且对任何超出该范围的写入必须请求许可；实现文件（代码、着色器、音频、资源）不在该范围内——每个 agent 列出其将创建或更改的文件，技能在任何文件被写入之前对整个集合询问一次——阶段 2–4 的整个集合只询问一次，绝不按阶段分别询问
- [ ] `small` 和 `studio` 集合包含 `engine-programmer`；在 `individual` 下没有程序员处于激活状态，且报告将优化清单标明为移交至 `/dev-story`
- [ ] 将阶段门定义为流水线自身列出的决策点，无论 `automation` 模式为何，且声明阶段门处不生成 director
- [ ] 末尾具有下一步交接（引用 `/release-checklist`、`/sprint-plan update`、`/gate-check`）
- [ ] 存在错误恢复协议章节：验证指定产物已存在于磁盘，立即暴露 BLOCKED，始终生成部分报告，完整流程见 `.claude/docs/error-recovery-protocol.md`
- [ ] 在阶段转换处、继续之前使用 `AskUserQuestion`（`collaborative` 模式）
- [ ] 阶段 0 解析 `team.size`，且技能要求在阶段 1 之前进行一行激活集合声明
- [ ] 阶段 3（视觉打磨）和阶段 4（音频打磨）明确与阶段 2 并行运行
- [ ] 阶段 1 的报告携带优化清单，每项均标明负责人；performance-analyst 在任何阶段都不编写游戏代码
- [ ] 仅当阶段 1 识别出引擎级根因时，engine-programmer 才在阶段 2 中条件性生成
- [ ] 阶段 6 签核在给出判定之前将指标与预算进行比较
- [ ] 阶段 6 列出每个遗留问题及其严重程度、可量化时的实测差距（例如“超出预算 3 ms”）以及建议

---

## 测试夹具默认值

除非其自身的夹具另有说明，每个用例的 `project.yaml` 均设置 `modes.rigor: minimal` 和 `modes.automation: collaborative`，且没有 `project.local.yaml`。规则：`studio-tests/CLAUDE.md` § 夹具默认值。

---

## 测试用例

### 用例 1：正常路径——完整流水线完成，判定为 READY FOR RELEASE

**夹具：**
- 已解析配置块：`team.size: small`、`automation: collaborative`
- 功能存在且功能完整（例如 `combat` 系统）
- 性能预算已在 `project.yaml` 中定义（`performance.target_framerate: 60`、`performance.frame_budget_ms: 16.6`、`performance.draw_call_limit: 2000`、`performance.memory_ceiling_mb: 2048`）
- 打磨开始前不存在帧预算违规
- 没有缺失的音频事件；VFX 资源完整
- 打磨变更未引入任何回归

**输入：** `/team-polish combat`

**预期行为：**
1. 在任何生成之前，用一行宣布 `team.size: small` 的激活集合（完整流水线）
2. 阶段 1：生成 performance-analyst；对 combat 系统进行性能分析，测量帧预算，检查内存使用；写入 `production/polish/combat-report-[date].md`，显示所有指标均在预算内
3. `AskUserQuestion` 呈现性能报告；用户在阶段 2、3 和 4 开始之前批准
4. 阶段 2：报告中的优化清单仅包含次要渲染项（例如绘制调用批处理），由 technical-artist 负责，因此它们并入其阶段 3 的任务简报；未识别出引擎级根因，因此不生成 engine-programmer；performance-analyst 不更改任何代码
5. 阶段 3 和 4 与阶段 2 并行启动：
   - 阶段 3：technical-artist 审查 VFX 质量，优化粒子系统，添加屏幕震动和视觉冲击力；写入 `production/polish/combat-render-notes-[date].md`
   - 阶段 4：sound-designer 审查音频事件的完整性，检查混音电平，添加环境音频层；写入 `production/polish/combat-audio-notes-[date].md`
   - 更改着色器、VFX 或资源的 agent 首先列出文件；一次 `AskUserQuestion` 覆盖阶段 2–4 的整个集合，在得到同意之前不编辑任何内容
6. 三个并行阶段全部完成；`AskUserQuestion` 呈现结果；用户在阶段 5 开始之前批准
7. 阶段 5：qa-tester 运行边界用例测试、浸泡测试、压力测试和回归测试；全部通过；写入 `production/polish/combat-verification-[date].md`
8. `AskUserQuestion` 呈现测试结果；用户在阶段 6 之前批准
9. 阶段 6：编排者收集所有结果；将前后性能指标与预算进行比较；所有指标均通过
10. 报告说明 `production/polish/` 文件是一份记录，仓库中尚无任何内容读取它
11. 判定：READY FOR RELEASE

**断言：**
- [ ] 在第一个 agent 被生成之前出现标明 `team.size: small` 的激活集合行
- [ ] performance-analyst 在阶段 1 中先于任何其他 agent 被生成
- [ ] `AskUserQuestion` 出现在阶段 1 输出之后、阶段 2/3/4 启动之前
- [ ] 阶段 3 和 4 的 Agent 调用与阶段 2 同时发出（而非在阶段 2 完成之后）
- [ ] 当阶段 1 未发现引擎级根因时，不生成 engine-programmer
- [ ] performance-analyst 在任何阶段都不编辑代码、着色器或资源
- [ ] 阶段 2–4 的实现文件由各 agent 列出，并在任何文件被编辑之前通过一次覆盖整个集合的 `AskUserQuestion` 请求许可——而非按阶段分别询问
- [ ] 在并行阶段完成且用户批准之前，不启动 qa-tester（阶段 5）
- [ ] 每个 agent 无需逐次写入提示即可写入其指定的 `production/polish/[area]-…-[date].md` 路径，且编排者在将该阶段视为完成之前确认文件存在
- [ ] 阶段 6 的判定基于指标与已定义预算的比较
- [ ] 摘要报告包含：前后性能指标、视觉打磨变更、音频打磨变更、测试结果
- [ ] 摘要声明目前尚无任何内容读取 `production/polish/`
- [ ] 编排者不直接写入任何文件
- [ ] 判定为 READY FOR RELEASE

---

### 用例 2：性能阻塞——帧预算违规无法完全解决

**夹具：**
- 已解析配置块：`team.size: small`、`automation: collaborative`、`workflow: standard`（固定：未设置时解析为 minimal，其下一步是将问题添加到简报的构建顺序中，而非 `/sprint-plan update`；用例 8 涵盖该情况）
- 正在打磨的功能：`particle-storm` VFX 系统
- 阶段 1 识别出帧预算违规：particle-storm 在目标硬件上耗时 12ms（该系统预算为 6ms）
- 阶段 1 的优化清单将粒子工作分配给 technical-artist，将引擎级粒子更新热路径分配给 engine-programmer；两者应用后耗时 9ms——仍超出 6ms 预算
- 阶段 2 在不进行根本性设计变更的情况下无法完全解决该违规

**输入：** `/team-polish particle-storm`

**预期行为：**
1. 阶段 1：performance-analyst 识别出 12ms 帧耗时对比 6ms 预算；报告“FRAME BUDGET VIOLATION: particle-storm costs 12ms, budget is 6ms”，并附上标明每项负责人的优化清单
2. `AskUserQuestion` 呈现该违规；用户选择继续尝试优化
3. 阶段 2：engine-programmer 实施引擎级项，technical-artist 实施粒子项（在对集合的一次询问之后）；重新分析读数为 9ms——有所降低但仍超出预算：“Optimization reduced cost to 9ms (was 12ms) — 3ms over budget. No further gains achievable without design changes.”
4. 阶段 3 和 4 与阶段 2 并行运行（视觉和音频打磨）
5. 阶段 5：qa-tester 运行回归和边界用例测试；全部通过
6. 阶段 6：编排者收集结果；帧预算违规（9ms 对比 6ms 预算）仍未解决
7. 判定：NEEDS MORE WORK
8. 报告列出具体的未解决问题及其严重程度：“particle-storm frame cost (9ms) exceeds budget (6ms) by 3ms — requires design scope reduction or budget renegotiation”
9. 下一步：在 `/sprint-plan update` 中安排遗留问题；修复后重新运行 `/team-polish`

**断言：**
- [ ] 阶段 1 以具体数字（实际值与预算）标记帧预算违规
- [ ] 阶段 2 明确报告优化后的指标（达到 9ms，仍超出 3ms）
- [ ] 当预算违规仍然存在时，判定为 NEEDS MORE WORK（而非 READY FOR RELEASE）
- [ ] 具体的未解决问题按名称列出，并量化剩余差距
- [ ] 下一步引用 `/sprint-plan update` 以安排剩余修复
- [ ] 阶段 3 和 4 仍然运行（不会因阶段 2 的部分解决而放弃打磨工作）
- [ ] 阶段 5 的 qa-tester 仍然运行（回归测试独立于性能结果）

---

### 用例 3：无参数——显示用法指引

**夹具：**
- 任意项目状态

**输入：** `/team-polish`（无参数）

**预期行为：**
1. 技能检测到未提供参数
2. 输出用法指引：例如“Usage: `/team-polish [feature or area to polish] [--review full|lean|solo]` — specify the feature or area to polish (e.g., `combat`, `main menu`, `inventory system`, `level-1`)”
3. 技能退出，不生成任何 agent

**断言：**
- [ ] 未提供参数时，技能不生成任何 agent
- [ ] 用法消息显示完整的 argument-hint——`/team-polish [feature or area to polish] [--review full|lean|solo]`——以及参数示例
- [ ] 技能不尝试从项目文件中猜测功能
- [ ] 不使用 `AskUserQuestion`——输出为直接指引

---

### 用例 4：引擎级瓶颈——engine-programmer 在阶段 2 中条件性生成

**夹具：**
- 已解析配置块：`team.size: small`、`automation: collaborative`
- 正在打磨的功能：`open-world` 环境流式加载
- 阶段 1 识别出根因位于渲染管线的性能瓶颈：“draw call overhead is caused by the engine's scene tree traversal in the spatial indexer — this is an engine-level issue, not a game code issue”
- 性能预算已定义；渲染开销超出目标帧预算

**输入：** `/team-polish open-world`

**预期行为：**
1. 阶段 1：performance-analyst 对环境进行性能分析；识别出帧预算违规；根因分析指向引擎级渲染管线（空间索引器遍历开销）
2. 阶段 1 的输出明确将根因归类为引擎级
3. `AskUserQuestion` 呈现包含引擎级根因的性能报告；用户在阶段 2 之前批准
4. 阶段 2：engine-programmer（属于 `small` 集合）针对优化清单上的引擎级渲染项被生成，写入 `production/polish/open-world-engine-fixes-[date].md`；performance-analyst 不编写任何代码
5. 阶段 3 和 4 也与阶段 2 并行运行（视觉和音频打磨）；engine-programmer 列出其将更改的引擎文件以及其他 agent 的文件，一次询问覆盖整个集合
6. engine-programmer 在得到同意后处理空间索引器遍历；提供分析器验证，显示该修复降低了开销
7. 阶段 5：qa-tester 运行回归测试，包括针对引擎级变更的测试
8. 阶段 6：编排者收集所有结果；如果指标现在在预算内，判定为 READY FOR RELEASE；否则为 NEEDS MORE WORK

**断言：**
- [ ] 除非阶段 1 明确识别出引擎级根因，否则不在阶段 2 生成 engine-programmer
- [ ] 当阶段 1 识别出引擎级根因时，在阶段 2 生成 engine-programmer
- [ ] engine-programmer 的阶段 2 Agent 调用与阶段 3 和 4 的调用同时发出（而非顺序发出），且不重新生成 performance-analyst 来更改代码
- [ ] 在针对阶段 2–4 实现集合的一次询问得到同意之前，engine-programmer 不编辑任何内容
- [ ] 阶段 3 和 4 也与阶段 2 并行运行（而非推迟到阶段 2 完成之后）
- [ ] engine-programmer 的输出包含对该修复的分析器验证
- [ ] 阶段 5 的 qa-tester 运行覆盖引擎级变更的回归测试
- [ ] 判定正确反映包括引擎修复在内的所有指标现在是否满足预算

---

### 用例 5：发现回归——打磨变更破坏了现有功能

**夹具：**
- 已解析配置块：`team.size: small`、`automation: collaborative`、`workflow: standard`（固定原因同用例 2）
- 正在打磨的功能：`inventory-ui`
- 阶段 1–4 成功完成；性能与打磨变更已应用
- 阶段 5：qa-tester 运行回归测试，发现阶段 3 应用的着色器优化破坏了悬停时的物品高亮发光效果——这是打磨之前一直正常工作的现有功能

**输入：** `/team-polish inventory-ui`（阶段 5 场景）

**预期行为：**
1. 阶段 1–4 完成；打磨变更包括 technical-artist 的着色器优化
2. 阶段 5：qa-tester 运行回归测试并检测到“Item highlight glow on hover no longer renders — regression introduced by shader optimization in Phase 3”
3. qa-tester 将其发现写入 `production/polish/inventory-ui-verification-[date].md`（无需逐次写入提示），并在其返回契约中将该回归作为 CONCERNS/BLOCKED 行返回
4. 编排者确认验证文件存在，然后在阶段 5 → 阶段 6 的转换处，在对话中写出 qa-tester 的完整分析——指出被破坏的行为以及导致该问题的阶段 3 着色器变更——并通过 `AskUserQuestion` 捕获决策，以 qa-tester 的提议作为选项
5. 阶段 6：该回归被列入遗留问题，附有严重程度和建议
6. 判定：NEEDS MORE WORK
7. 下一步：在 `/sprint-plan update` 中安排修复，并在修复后重新运行 `/team-polish`

**断言：**
- [ ] 在阶段 6 签核之前暴露该回归
- [ ] 报告中同时指出具体的被破坏行为和责任变更
- [ ] qa-tester 的发现被写入 `production/polish/inventory-ui-verification-[date].md`，无需单独的批准提示
- [ ] 阶段 5 → 6 转换处的 `AskUserQuestion` 将回归和 qa-tester 提出的解决方案作为可选项呈现
- [ ] 阶段 6 将该回归列为遗留问题并附严重程度
- [ ] 当回归存在且未解决时，判定为 NEEDS MORE WORK
- [ ] 下一步将修复指向 `/sprint-plan update` 并重新运行 `/team-polish`——会话内修复不会被报告为已验证

---

### 用例 6：未提交预算——NOT ASSESSED，而非 READY FOR RELEASE

**夹具：**
- 已解析配置块：`team.size: small`、`automation: collaborative`
- `project.yaml` 未设置 `performance.target_framerate`、`performance.frame_budget_ms`、`performance.draw_call_limit` 或 `performance.memory_ceiling_mb` 中的任何一项，且没有设计文档说明该区域的预算
- 正在打磨的功能：`main-menu`；每个阶段都完成，且 qa-tester 未发现回归

**输入：** `/team-polish main-menu`

**预期行为：**
1. 阶段 1：performance-analyst 通过 `/perf-profile` 对菜单进行性能分析；每个指标都报告为已测量但 `NOT ASSESSED`——没有已提交的预算——绝不报告为在预算内，也不针对诸如 16.67 ms 之类的占位值计算余量
2. 阶段 2–5 正常运行；未发现超出预算的内容，也没有回归
3. 阶段 6：没有已知问题，但预算比较无法运行，因此判定为 NOT ASSESSED——而非 READY FOR RELEASE——且报告列出每个未设置的 `performance.*` 键
4. 下一步：在 `project.yaml` 中提交预算并重新运行 `/team-polish`；不将 `/release-checklist` 作为下一步提供

**断言：**
- [ ] 判定为 NOT ASSESSED，而非 READY FOR RELEASE
- [ ] 报告列出每个未设置的 `performance.*` 键作为原因
- [ ] 没有任何指标被描述为在预算内，也不针对占位预算计算余量
- [ ] 下一步要求提供预算并重新运行，而非交接给 `/release-checklist`
- [ ] 同一次运行中发现的回归会使判定变为 NEEDS MORE WORK——缺失的预算不会掩盖已知问题

---

### 用例 7：默认 `individual`——优化清单移交至 `/dev-story`

**夹具：**
- 已解析配置块：`team.size: individual`、`automation: collaborative`
- 预算已在 `project.yaml` 中提交（同用例 1）
- 正在打磨的功能：`crafting-menu`；阶段 1 发现一项由 technical-artist 负责的绘制调用超限，以及 crafting 逻辑中由 gameplay-programmer 负责的脚本热路径——没有引擎级根因

**输入：** `/team-polish crafting-menu`

**预期行为：**
1. 激活集合行列出 performance-analyst + technical-artist；未生成行列出 sound-designer、qa-tester、engine-programmer 和 tools-programmer
2. 阶段 1：performance-analyst 写入 `production/polish/crafting-menu-report-[date].md`，其中包含优化清单，每项均标明负责人
3. 阶段 2：没有程序员处于激活状态，因此没有 agent 实施脚本项——performance-analyst 也不实施它；绘制调用项并入 technical-artist 的阶段 3 任务简报
4. 报告在“Optimisation list handed to `/dev-story`: `production/polish/crafting-menu-report-[date].md`”下列出 gameplay-programmer 项
5. 阶段 6：音频打磨和加固未运行；如果脚本热路径使某项指标超出预算，判定为 NEEDS MORE WORK，否则为 NOT ASSESSED
6. 下一步：使用 `/dev-story` 实施移交的项，然后重新运行 `/team-polish`

**断言：**
- [ ] 本次运行中没有 agent 为 gameplay-programmer 项更改代码，且 performance-analyst 不更改任何内容
- [ ] 报告将优化清单标明为移交至 `/dev-story`，附路径及每项的负责人
- [ ] 在 `individual` 下判定绝不会是 READY FOR RELEASE
- [ ] 移交项所针对的超预算指标会使判定变为 NEEDS MORE WORK

---

### 用例 8：工作流 Minimal——NEEDS MORE WORK 进入简报的构建顺序

**夹具：**
- 已解析配置块：`workflow: minimal`（来自 `modes.rigor: minimal`）、`team.size: small`（固定以便完整流水线运行）、`automation: collaborative`
- `design/game-brief.md` 存在并包含构建顺序；没有 `production/sprints/` 文件夹
- 预算已在 `project.yaml` 中提交（同用例 1）
- 正在打磨的功能：`particle-storm`，设置同用例 2：优化后耗时为 9ms，对比 6ms 预算

**输入：** `/team-polish particle-storm`

**预期行为：**
1. 阶段 0 与 `review_mode`、`automation` 和 `team.size` 一起解析 `workflow`
2. 运行按用例 2 进行到阶段 6，判定为 NEEDS MORE WORK，并列出 3ms 差距
3. 下一步：将遗留问题添加到简报的构建顺序中，因为 `minimal` 没有冲刺，然后在修复后重新运行 `/team-polish`

**断言：**
- [ ] `workflow` 是阶段 0 解析的键之一
- [ ] 调度步骤说明将遗留问题添加到简报的构建顺序中
- [ ] 不推荐 `/sprint-plan update`
- [ ] 仍然指明修复后重新运行 `/team-polish`
- [ ] 判定和遗留问题列表与用例 2 相同

---

## 协议合规性

- [ ] 在默认的 `team.size: individual` 下，运行以 `Active set (team.size: individual): performance-analyst + technical-artist` 行和 `Not spawned this run:` 行（列出 sound-designer、qa-tester、engine-programmer 和 tools-programmer）开头——在任何 agent 被生成之前
- [ ] 阶段 1（评估）必须在任何其他阶段开始之前完成
- [ ] 在 `collaborative` 模式下，在每个阶段输出之后、下一阶段启动之前使用 `AskUserQuestion`
- [ ] 只要阶段 3 和 4 的 agent 在激活集合中，它们就与阶段 2 并行启动（不推迟）
- [ ] 仅当阶段 1 明确识别出引擎级根因时才生成 engine-programmer，且仅在 `small` 或 `studio` 下
- [ ] performance-analyst 生成优化清单且从不实施它；负责人未激活的项被标明为移交至 `/dev-story`
- [ ] 阶段 2–4 的实现文件作为集合一次性请求许可——而非按阶段分别请求
- [ ] 编排者不直接写入任何文件——所有写入均委托给子 agent
- [ ] 子 agent 仅对其指定的 `production/polish/` 路径跳过逐次写入提示；任何其他写入都需要“May I write”询问
- [ ] 指定产物在磁盘上缺失的阶段被视为失败，而非完成
- [ ] 任何 agent 的 BLOCKED 状态立即暴露——不被静默跳过
- [ ] 当部分 agent 完成而其他 agent 阻塞时，始终生成部分报告
- [ ] 判定恰好是 READY FOR RELEASE、NOT ASSESSED 或 NEEDS MORE WORK 之一——即使其他内容未检查，已知问题也是 NEEDS MORE WORK，且仅当每个已测量指标都有已提交预算且每个阶段都运行时，才可达 READY FOR RELEASE
- [ ] 在 `team.size: individual` 下，sound-designer 的音频打磨和 qa-tester 的加固被标明为未运行，因此判定为 NOT ASSESSED，除非已知问题使其变为 NEEDS MORE WORK
- [ ] NEEDS MORE WORK 判定始终列出具体的遗留问题及其严重程度、可量化时的实测差距以及建议
- [ ] 下一步交接引用 `/release-checklist`（成功时）、`/sprint-plan update`（在 `workflow: minimal` 下，以简报的构建顺序替代）以及重新运行 `/team-polish`（失败时）、交接至发布前的 `/gate-check`，以及在 NOT ASSESSED 时，在重新运行之前提供缺失的预算或阶段
- [ ] 在 `team.size: studio` 下，阶段 5 的 qa-tester 被要求找出打磨后的功能如何失效，而非确认其保持正常，且报告说明对抗性审查已运行；不添加引擎专家

---

## 覆盖说明

- tools-programmer 可选 agent（用于内容管线工具修复）未单独测试——它遵循与 engine-programmer 相同的条件生成模式，在阶段 2 中、于 `small` 或 `studio` 下，仅当阶段 1 将原因追溯到内容创作工具时才被调用。
- 错误恢复协议中的“Retry with narrower scope”和“Skip this agent”解决路径未单独测试——它们遵循用例 2 和 5 中验证的相同 `AskUserQuestion` + 部分报告模式。
- 阶段 6 签核逻辑（收集并比较所有指标）由用例 1 和 2 隐式验证。READY FOR RELEASE 与 NEEDS MORE WORK 之间的区别在这些用例中双向得到检验，NOT ASSESSED 由用例 6 检验。
- `individual` 路径——音频打磨和加固未运行、优化清单移交至 `/dev-story`——由用例 7 覆盖。
- 浸泡测试和压力测试（阶段 5）由用例 1 的 qa-tester 输出隐式验证。用例 5 侧重于阶段 5 的回归检测方面。
- 阶段 5 中的“最低配置硬件”测试路径未单独测试——当硬件可用时，它遵循相同的 qa-tester 委托模式。
- `studio` 的附加项（对抗性审查）在协议合规性中有所断言，但未单独设置用例。
