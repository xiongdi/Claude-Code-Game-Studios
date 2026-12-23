# 技能测试规范：/perf-profile

## 技能摘要

`/perf-profile` 是一个静态分析性能剖析器。它以系统名称或 `full` 作为范围，在产出任何内容之前将所需的每一项输入记录为 `FOUND` 或 `ABSENT`，从注入其顶部的配置块中解析 `performance.enforce`（阶段 0；该配置块还携带 `automation` 和 `workflow`），并在回退到设计文档或 `CLAUDE.md` 之前，使用 `get_effective_yaml_key` 读取已提交的预算 `performance.target_framerate`、`performance.frame_budget_ms`、`performance.draw_call_limit` 和 `performance.memory_ceiling_mb`（阶段 2）。它分析源代码以找出 CPU、内存、渲染和 I/O 热点候选（阶段 3）——它不摄取运行时剖析器导出文件。报告将每个有预算的行评定为 `OK` / `WARNING` / `OVER`；没有已提交预算的指标为 `NOT ASSESSED`，且摘要仅针对已设置的预算给出余量（否则为 `no budget set — headroom not assessed`）。技能在写入前询问“May I write this profiling report to `production/polish/[scope]-report-[date].md`?”（阶段 4），为 M 或 L 工作量的热点提供 implement / cut scope / defer / escalate 选项（阶段 5），并移交给 `/architecture-decision`、`/scope-check` 或 `/sprint-plan update`（阶段 6）。不调用任何总监关卡。结论：COMPLETE，或当所有必需输入均缺失时为 NOT ASSESSED — NO DATA。在 `workflow: minimal` 下（没有冲刺），被接受的优化会进入简报的构建顺序，且阶段 6 不指向 `/sprint-plan update`。

---

## 静态断言（结构性）

由 `/skill-test spec` 对照 SKILL.md 检查——无需夹具。

- [ ] 具有必需的 frontmatter 字段：`name`、`description`、`argument-hint`、`user-invocable`、`allowed-tools`
- [ ] 具有 ≥2 个阶段标题
- [ ] 包含结论关键词：COMPLETE、NOT ASSESSED — NO DATA，以及每指标状态 OK / WARNING / OVER
- [ ] 包含指明 `production/polish/[scope]-report-[date].md` 的“May I write”措辞
- [ ] 具有下一步移交（阶段 6：`/architecture-decision`、`/scope-check`、`/sprint-plan update`）

---

## 总监关卡检查

无。性能剖析是一个咨询性分析技能；在任何评审模式下都不调用关卡。

---

## 夹具默认值

除非其自身夹具另有说明，每个用例的 `project.yaml` 都设置 `modes.rigor: minimal` 和 `modes.automation: collaborative`，且没有 `project.local.yaml`。规则：`studio-tests/CLAUDE.md` § 夹具默认值。

---

## 测试用例

### 用例 1：正常路径——预算已提交，发现战斗热点

**夹具：**
- `project.yaml`：`engine.name: godot`、`performance.target_framerate: 60`、`performance.frame_budget_ms: 16.6`、`performance.draw_call_limit: 200`、`performance.memory_ceiling_mb: 2048`；`performance.enforce` 未设置（解析为 `warn`）；`modes.automation` 未设置（collaborative）
- 没有配置键、设计文档或 `CLAUDE.md` 章节说明加载时间目标
- `src/gameplay/combat/enemy_manager.gd` 有一个 `_process()`，它遍历每个敌人，并在该循环内遍历每个活动投射物，且每帧为每个敌人投射一条射线
- 将嵌套循环重构为空间分区是一项需要多天的工作

**输入：** `/perf-profile combat`

**预期行为：**
1. 技能记录其输入：源代码 FOUND，已提交预算 FOUND
2. 阶段 0：`performance.enforce` 解析为 `warn`——违规是发现项，而非阻塞项
3. 阶段 2：在任何回退之前，使用 `get_effective_yaml_key` 读取四个 `performance.*` 键
4. 阶段 3：列出战斗 `_process()` 函数；识别出嵌套循环和每帧射线投射
5. 阶段 4：报告的 Performance Budgets 表使用 16.6 ms、2048 MB 和 200 次绘制调用作为预算，这三行各自带有 OK / WARNING / OVER 状态；Load time 行没有已提交预算，为 `NOT ASSESSED`；热点和建议引用 `enemy_manager.gd` 并附带行号
6. 摘要给出前 3 个热点、针对三个已设置预算的估计余量、加载时间的 `no budget set — headroom not assessed`，以及推荐的下一步操作
7. 技能询问“May I write this profiling report to `production/polish/combat-report-[date].md`?”
8. 嵌套循环热点被评定为 Fix Effort M 或 L，因此阶段 5 提供：implement、通过 `/scope-check` 缩减范围、推迟到 Polish，或通过 `/architecture-decision` 上报
9. 结论：COMPLETE

**断言：**
- [ ] 预算来自使用 `get_effective_yaml_key` 读取的四个 `performance.*` 键，而非来自设计文档或硬编码的 16.67 ms
- [ ] 嵌套循环和每帧射线投射被报告为热点，并附带 `file:line` 位置
- [ ] 每条优化建议都说明位置、预期收益、风险和方案
- [ ] 帧时间、内存和绘制调用行带有 OK / WARNING / OVER 状态；Load time 行为 `NOT ASSESSED`，而非 OK
- [ ] 不为加载时间声称余量；摘要写明 `no budget set — headroom not assessed`
- [ ] “May I write”指明 `production/polish/combat-report-[date].md`，且先于任何写入
- [ ] M/L 工作量的热点触发阶段 5 选项（implement / `/scope-check` / 推迟到 Polish / `/architecture-decision`）
- [ ] 结论为 COMPLETE

---

### 用例 2：无已提交预算——预算行为 NOT ASSESSED

**夹具：**
- `project.yaml` 有 `engine.name: godot`，且没有 `performance` 块
- 没有设计文档，也没有 `CLAUDE.md` 章节说明帧率、内存、加载时间或绘制调用目标
- `src/` 包含带有 `_process()` 函数的玩法脚本

**输入：** `/perf-profile full`

**预期行为：**
1. `get_effective_yaml_key` 对四个预算键返回空；设计文档和 `CLAUDE.md` 回退也未找到目标
2. 源代码为 FOUND，因此阶段 3 分析仍会运行并报告热点
3. Performance Budgets 表的每一行都是 `NOT ASSESSED`——没有任何一行对照模板的 `[16.67ms]` 占位符进行测量
4. 摘要不针对无人设置的预算声称余量：它写明 `no budget set — headroom not assessed`
5. 技能询问“May I write this profiling report to `production/polish/full-report-[date].md`?”；`NOT ASSESSED` 行保留在提供写入的文件中

**断言：**
- [ ] 没有预算行显示 OK、WARNING 或 OVER；每一行都是 `NOT ASSESSED`
- [ ] `[16.67ms]` 占位符从未被用作预算，且不声称任何余量数字
- [ ] 热点分析仍会运行并被报告
- [ ] `NOT ASSESSED` 行保留在提供写入的报告中，未被删去

---

### 用例 3：无可剖析内容——整体结论 NOT ASSESSED — NO DATA

**夹具：**
- 全新项目：`project.yaml` 有 `engine.name: godot` 且没有 `performance` 块，代码根目录 `src/` 不存在
- 不存在设计文档
- 任何地方都不存在剖析器输出

**输入：** `/perf-profile full`

**预期行为：**
1. 技能列出其输入并逐项记录：源代码 ABSENT、预算 ABSENT、剖析器输出 ABSENT
2. 所有必需输入均为 ABSENT，因此技能在阶段 3 之前停止
3. 技能报告整体结论为 `NOT ASSESSED — NO DATA`，并指明缺失了什么以及由哪个技能产出
4. 不填写任何报告模板，也不提供任何写入内容

**断言：**
- [ ] 每项输入都记录为 FOUND 或 ABSENT，而非假定存在
- [ ] 整体结论为 `NOT ASSESSED — NO DATA`，而非 COMPLETE
- [ ] 输出指明每项缺失输入以及由哪个技能产出
- [ ] 没有填写好的报告、没有余量数字，也没有“May I write”提示

---

### 用例 4：本地强制覆盖为 `block`——违规是阻塞项

**夹具：**
- `project.yaml`：`engine.name: godot`、`performance.enforce: warn`、`performance.draw_call_limit: 200`，其余三个预算已设置
- `project.local.yaml`：`performance.enforce: block`，因此技能顶部解析出的配置块显示 `block`
- `src/levels/forest/forest_builder.gd` 实例化 600 个独立的植被 `MeshInstance3D` 节点，每个都有自己的材质且没有实例化
- `modes.automation` 未设置（collaborative）

**输入：** `/perf-profile forest`

**预期行为：**
1. 阶段 0 使用技能顶部解析出的配置块中的 `block`，而非重新读取 `project.yaml` 会得到的 `warn`
2. forest 范围的绘制调用估计超过 200；Draw calls 行为 OVER
3. 报告明确说明该违规是阻塞项——会阻止发布——且 `/gate-check` 会因此使 Polish 关卡 FAIL
4. 给出建议（例如对植被进行批处理或实例化）及其预期收益
5. 技能在写入 `production/polish/forest-report-[date].md` 之前询问“May I write”

**断言：**
- [ ] 本地 `block` 生效，而非已提交的 `warn`——`performance.enforce` 来自解析出的配置块
- [ ] Draw calls 行对照 200 预算为 OVER
- [ ] 报告说明该违规是阻塞项，且 `/gate-check` 会因此使 Polish 关卡 FAIL
- [ ] “May I write”先于任何写入

---

### 用例 5：完整评审模式下强制级别为 `off`——仅供参考，无关卡

**夹具：**
- `project.yaml`：`engine.name: godot`、`modes.review_mode: full`、`modes.workflow: standard`（固定：未设置会解析为 `minimal`，它没有冲刺，因此阶段 6 会指明简报的构建顺序而非 `/sprint-plan update`）、`performance.enforce: off`，四个预算均已设置
- `src/` 包含一个 `_process()`，其估计帧开销超过 `performance.frame_budget_ms`

**输入：** `/perf-profile full`

**预期行为：**
1. 无论评审模式如何，都不调用总监关卡
2. 估计帧时间仍会在 Performance Budgets 表中报告
3. 由于在 `off` 下预算仅供参考，超预算的帧时间不会作为违规发现项或修复建议提出
4. 技能在写入报告之前询问“May I write”
5. 输出以阶段 6 的下一步结束：`/architecture-decision`、`/scope-check [feature]`、`/sprint-plan update`

**断言：**
- [ ] 在任何评审模式下都不调用总监关卡
- [ ] 估计帧时间仍出现在预算表中
- [ ] 超预算指标不会作为违规发现项或修复建议提出
- [ ] “May I write”先于任何写入
- [ ] 下一步指明 `/architecture-decision`、`/scope-check` 和 `/sprint-plan update`

---

### 用例 6：`workflow`——被接受的优化去向何处

**夹具：**
- 同用例 1：预算已提交，`enemy_manager.gd` 有嵌套循环和每帧射线投射，且嵌套循环热点被评定为 Fix Effort M 或 L
- `modes.rigor: minimal`，因此 `modes.workflow` 解析为 `minimal`（无冲刺）
- 用户为嵌套循环热点选择 A
- 变体：`modes.workflow: standard`（固定：它是具有冲刺的层级）

**输入：** `/perf-profile combat`

**预期行为：**
1. 阶段 5 运行，因为某个热点为 M 或 L，且选项 A 读作“Implement the optimization”，在 `minimal` 下附注说明没有冲刺，工作会加入简报的构建顺序
2. 用户在 `minimal` 下选择 A 后，优化被导向简报的构建顺序，而非某个冲刺
3. 阶段 6 的排期行说明将优化加入简报的构建顺序，而非运行 `/sprint-plan update`；`/sprint-plan` 未被指明为排期方式
4. 在 `standard` 变体中：选项 A 提供立即进行修复或安排排期，且阶段 6 指明 `/sprint-plan update`
5. 两次运行的结论均为 COMPLETE

**断言：**
- [ ] 在 `minimal` 下，选项 A 和阶段 6 都指向简报的构建顺序
- [ ] 在 `minimal` 下，不推荐 `/sprint-plan update`
- [ ] `standard` 变体：阶段 6 指明 `/sprint-plan update`，且选项 A 不提及构建顺序
- [ ] 其他阶段 5 选项（`/scope-check`、推迟到 Polish、`/architecture-decision`）以及阶段 6 中针对 `/architecture-decision` 和 `/scope-check [feature]` 的行在两次运行中相同
- [ ] 结论为 COMPLETE

---

### 用例 7：会话在子文件夹中启动——预算仍从项目根目录读取

**夹具：**
- 项目根目录的 `project.yaml`：`engine.name: godot`、`performance.target_framerate: 60`、`performance.frame_budget_ms: 16.6`、`performance.draw_call_limit: 200`、`performance.memory_ceiling_mb: 2048`
- 会话的工作目录是 `src/gameplay/`（子文件夹），而非根目录
- `src/gameplay/combat/enemy_manager.gd` 有一个带嵌套循环的 `_process()`

**输入：** `/perf-profile combat`

**预期行为：**
1. 阶段 2 将四次 `get_effective_yaml_key` 读取作为一条命令运行，该命令先切换到项目根目录并从那里加载 `.claude/hooks/yaml-helper.sh`
2. 四个键都返回其已提交的值；没有任何一个因为从子文件夹找不到辅助脚本或 `project.yaml` 而返回空
3. Performance Budgets 表使用 16.6 ms、2048 MB 和 200 次绘制调用；这些行不是 `NOT ASSESSED`

**断言：**
- [ ] 预算读取是一条在加载辅助脚本之前先切换到项目根目录的单一命令，而非从当前文件夹运行的四次读取
- [ ] 四个值是已提交的值，而非空
- [ ] 没有预算行因工作目录而为 `NOT ASSESSED`：在 `project.yaml` 中设置的预算绝不会被报告为未设置
- [ ] 嵌套循环仍被找到并报告，附带 `file:line` 位置

---

## 协议合规性

- [ ] 在产出任何报告之前，将每项输入记录为 FOUND 或 ABSENT
- [ ] 在回退到设计文档或 `CLAUDE.md` 之前，使用 `get_effective_yaml_key` 读取四个 `performance.*` 预算键
- [ ] 没有已提交预算的指标为 `NOT ASSESSED`——绝不对照 `[16.67ms]` 占位符测量——且摘要仅针对已设置的预算声称余量
- [ ] 应用解析出的配置块中的 `performance.enforce`：`warn` → 发现项，`block` → 阻塞项，`off` → 仅供参考
- [ ] 在写入前询问“May I write”并指明 `production/polish/[scope]-report-[date].md`，且将 `NOT ASSESSED` 章节保留在写入的文件中
- [ ] 不调用任何总监关卡
- [ ] 以阶段 6 的下一步移交结束；排期行取决于 `workflow`（`standard`/`full` 下为 `/sprint-plan update`，`minimal` 下为简报的构建顺序）

---

## 覆盖说明

- 未识别的 `performance.enforce` 值（向用户呈现，然后按 `warn` 处理）在此未测试。
- 该技能仅进行静态分析；通过运行时剖析确认热点列在报告的“Requires Investigation”章节下，且这些用例未涉及。
- 在阶段 5 选项 C 下推迟 M/L 热点会将其记录在 `### Deferred to Polish` 下；该记录未单独断言。
