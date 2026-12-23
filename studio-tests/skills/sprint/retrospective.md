# 技能测试规范：/retrospective

## 技能摘要

`/retrospective` 生成冲刺或里程碑回顾。在加载任何数据之前，它会检查
`production/retrospectives/` 中是否已有回顾，并提供更新现有回顾或重新开始（归档旧文件）的选项。它从 `production/sprints/` 读取冲刺计划（或里程碑定义），在存在时使用
`production/sprint-status.yaml` 作为完成情况的主要来源，运行 `git log` 获取冲刺期间记录，统计 TODO/FIXME/HACK 标记，并读取之前的回顾以跟进其行动项。输出涵盖指标、速度趋势、做得好的地方、做得不好的地方、遇到的阻碍、估算准确性、遗留工作分析、技术债务状态、先前行动项跟进、下一迭代行动项、流程改进和总结；输入缺失的章节显示 `NOT ASSESSED — NO DATA`，yaml 中每个 `blocked` 故事都是一个阻碍并配有行动项。当不存在冲刺数据时，它提供手动输入或停止——并且在 `workflow: minimal` 时，提供回顾已关闭故事。不使用任何总监关卡——回顾是团队自我反思的产物。该技能会询问“May I write this to `production/retrospectives/retro-sprint-[N]-[date].md`?”（在 Start fresh 之后也会说明归档重命名），之后提供启动
`/sprint-plan new` 的选项。判定结果：COMPLETE
（回顾已保存）或 BLOCKED（用户在没有数据提示处停止或拒绝写入）。

---

## 静态断言（结构性）

由 `/skill-test spec` 对照 SKILL.md 检查——无需测试夹具。

- [ ] 具有必需的 frontmatter 字段：`name`、`description`、`argument-hint`、`user-invocable`、`allowed-tools`
- [ ] 具有 ≥2 个阶段标题
- [ ] 包含判定关键词：COMPLETE、BLOCKED
- [ ] 包含“May I write”措辞（技能会写入回顾文档）
- [ ] 具有下一步交接（提供启动 `/sprint-plan new`；里程碑回顾后提供 `/gate-check`）

---

## 总监关卡检查

无。回顾是团队自我反思文档；不调用任何关卡。

---

## 夹具默认值

除非其自身的夹具另有说明，每个用例的 `project.yaml` 都设置 `modes.rigor: minimal` 和
`modes.automation: collaborative`，且没有 `project.local.yaml`。规则：`studio-tests/CLAUDE.md` §
夹具默认值。

---

## 测试用例

### 用例 1：正常路径——结果混合的冲刺

**夹具：**
- `production/sprints/sprint-005.md` 存在，包含 6 个故事；`production/sprints/` 中不存在更早的冲刺计划
- `production/sprint-status.yaml` 涵盖冲刺 5：4 个故事为 `done`，1 个为 `blocked`
  （`blocker: "Waiting on the save-format decision"`），1 个仍为 `backlog`
- `project.yaml` 设置 `modes.workflow: standard`
- `production/retrospectives/` 中没有任何回顾

**输入：** `/retrospective sprint-005`

**预期行为：**
1. 技能用 glob 匹配 `production/retrospectives/retro-sprint-005-*.md`——无匹配
2. 技能读取冲刺计划和 `production/sprint-status.yaml`，使用
   yaml 作为完成情况的主要来源（6 个中完成 4 个）
3. 技能运行 `git log` 获取冲刺期间记录，并统计 TODO/FIXME/HACK 标记
4. 技能按模板生成回顾。由于没有更早的冲刺或回顾，速度趋势和先前行动项跟进显示
   `NOT ASSESSED — NO DATA`，并说明缺失的内容
5. 技能展示回顾和主要发现（完成率、速度趋势——报告为未评估、最大阻碍、最重要的行动项）
6. 技能询问“May I write this to
   `production/retrospectives/retro-sprint-005-[today's date].md`?”
7. 用户批准；文件被写入；判定为 COMPLETE
8. 技能询问是否现在开始冲刺规划（`/sprint-plan new`）

**断言：**
- [ ] 回顾包含做得好的地方、做得不好的地方和下一迭代行动项章节
- [ ] 完成指标来自 `production/sprint-status.yaml`（6 个中完成 4 个），而非来自 Markdown 扫描
- [ ] 被阻碍的故事出现在遇到的阻碍下，其阻碍为“Waiting on the save-format decision”，并有行动项处理它
- [ ] 速度趋势显示 `NOT ASSESSED — NO DATA`——不会从单个冲刺编造 Increasing / Stable / Decreasing 趋势或更早冲刺的行
- [ ] 先前行动项跟进显示 `NOT ASSESSED — NO DATA`（没有更早的回顾），而非空表格
- [ ] “May I write”提示指明 `production/retrospectives/retro-sprint-005-[today's date].md`，并出现在写入之前
- [ ] 写入后判定为 COMPLETE，随后提供启动 `/sprint-plan new` 的选项

---

### 用例 2：无冲刺数据——手动输入回退

**夹具：**
- 用户调用 `/retrospective sprint-009`
- `production/sprints/sprint-009.md` 不存在，且
  `production/sprint-status.yaml` 中没有冲刺 9
- `project.yaml` 设置 `modes.workflow: standard`
- 不存在 sprint-009 的回顾

**输入：** `/retrospective sprint-009`

**预期行为：**
1. 技能找不到 sprint-009 的冲刺计划
2. 技能输出“No sprint data found for sprint-009 …”
3. 技能通过 `AskUserQuestion` 询问：[A] 手动提供数据，[B] 停止
4. 用户选择 [A] 并描述冲刺的任务、日期和结果
5. 技能将该输入作为事实来源，并将其格式化到回顾结构中
6. 技能询问“May I write”，并在批准后写入文档

**断言：**
- [ ] 冲刺文件缺失时技能不会崩溃或生成空文档，并说明未找到 sprint-009 的冲刺数据
- [ ] `AskUserQuestion` 提供 [A] 手动提供数据和 [B] 停止——不提供 [C] 回顾已关闭故事，该选项仅在 `workflow: minimal` 时提供
- [ ] 手动输入被格式化到回顾结构中（做得好的地方 / 做得不好的地方 / 下一迭代行动项）
- [ ] 文件写入前仍会出现“May I write”提示

---

### 用例 3：存在先前回顾——更新现有或重新开始

**夹具：**
- `production/retrospectives/retro-sprint-005-[earlier date].md` 已存在且有内容
- `production/sprints/sprint-005.md` 存在
- 用户重新运行 `/retrospective sprint-005`，并在被询问时选择 [B] Start fresh

**输入：** `/retrospective sprint-005`

**预期行为：**
1. 在加载任何冲刺数据之前，技能用 glob 匹配
   `production/retrospectives/retro-sprint-005-*.md` 并找到现有文件
2. 技能通过 `AskUserQuestion` 询问：“An existing retrospective was found:
   [filename]. How do you want to proceed?”，选项为 [A] 更新现有和
   [B] 重新开始（归档旧文件）
3. 用户选择 [B]；技能从空白开始编译——旧文件此时尚未被改动
4. 技能询问“May I write this to
   `production/retrospectives/retro-sprint-005-[today's date].md`?”，同一询问还说明将旧文件重命名为其 `-archived-[date]` 名称
5. 用户批准；技能重命名旧文件，然后写入新文件；判定为 COMPLETE

**断言：**
- [ ] 技能在加载冲刺数据之前检查是否存在现有回顾
- [ ] 向用户提供更新现有或重新开始——旧文件绝不会被静默覆盖
- [ ] 在“May I write”提示被批准之前，旧文件不会被重命名，且该提示同时指明新的带日期路径 `retro-sprint-005-[today's date].md` 和重命名操作
- [ ] 批准后，旧文件保留在 `-archived-[date]` 名称下，不会被删除或覆盖
- [ ] 写入后判定为 COMPLETE

---

### 用例 4：边界情况——先前回顾中未解决的行动项

**夹具：**
- `production/retrospectives/retro-sprint-004-[date].md` 存在，包含 2 个标记为 `[ ]`（未完成）的行动项
- `production/sprints/sprint-005.md` 存在；不存在 sprint-005 的回顾
- 用户运行 `/retrospective sprint-005`

**输入：** `/retrospective sprint-005`

**预期行为：**
1. 技能读取 `production/retrospectives/` 中的先前回顾
2. 技能检查 sprint-004 的行动项是否已处理——有 2 个未处理
3. 新回顾的“先前行动项跟进”表格列出这两个项目，状态不是 Done
4. 跟进表格与“下一迭代行动项”分开

**断言：**
- [ ] 技能读取 `production/retrospectives/` 中的先前回顾以检查其行动项
- [ ] 两个未解决项目都出现在“先前行动项跟进”表格中
- [ ] 它们的状态为 Not Started 或 In Progress——不是 Done
- [ ] 跟进表格与新生成的“下一迭代行动项”不同

---

### 用例 5：关卡合规——任何模式下都不调用关卡

**夹具：**
- `production/sprints/sprint-005.md` 存在，包含完整的故事
- `project.yaml` 设置 `modes.review_mode: full`

**输入：** `/retrospective sprint-005`

**预期行为：**
1. 技能编译回顾
2. 不调用任何总监关卡（回顾是团队自我反思，不是交付关卡）
3. 技能请求用户批准，并在确认后写入文件
4. 判定为 COMPLETE

**断言：**
- [ ] 无论审查模式如何，都不调用任何总监关卡
- [ ] 输出不包含任何关卡调用或关卡结果标记
- [ ] 技能从编译直接进入“May I write”提示
- [ ] `review_mode` 不在技能解析的键中（它解析 `automation`、`workflow`、`qa.level`）

---

### 用例 6：最小工作流——回顾已关闭故事

**夹具：**
- `project.yaml` 既不设置 `modes.rigor` 也不设置 `modes.workflow`，因此注入的块显示
  `workflow: minimal (rigor:minimal)`
- `production/sprints/`、`production/milestones/` 和
  `production/retrospectives/` 不存在
- `production/epics/core/` 下有 3 个故事为 `Status: Complete`；1 个为
  `Status: In Progress`

**输入：** `/retrospective sprint-001`

**预期行为：**
1. 技能找不到 sprint-001 的回顾和冲刺数据
2. 在 `workflow: minimal` 时，技能通过 `AskUserQuestion` 询问三个选项：
   [A] 手动提供数据，[B] 停止，[C] 回顾已关闭故事
3. 用户选择 [C]；技能读取 3 个 `Complete` 故事并继续到阶段 3
4. 回顾涵盖这 3 个故事；需要冲刺数据的章节（计划与实际、速度、遗留工作、估算准确性）显示
   `NOT ASSESSED — NO DATA`
5. 技能询问“May I write this to
   `production/retrospectives/retro-sprint-001-[today's date].md`?”；用户
   批准；判定为 COMPLETE
6. 阶段 6 跳过启动冲刺规划的问题：技能指向回顾文件，并说明其行动项进入简报的构建顺序

**断言：**
- [ ] 无数据提示在 [A] 和 [B] 之外提供 [C] 回顾已关闭故事
- [ ] 选择 [C] 后从 `Complete` 故事继续到阶段 3——运行不会以 BLOCKED 停止
- [ ] `In Progress` 故事不会被报告为已完成工作
- [ ] 需要冲刺数据的章节显示 `NOT ASSESSED — NO DATA`，而非编造的数字
- [ ] “May I write”出现在写入之前，写入后判定为 COMPLETE
- [ ] 写入后不提供启动 `/sprint-plan new` 的选项——技能指明回顾文件，并说明行动项进入简报的构建顺序

---

## 协议合规

- [ ] 在加载冲刺数据之前检查是否存在现有回顾
- [ ] 输入缺失的章节显示 `NOT ASSESSED — NO DATA`——绝不是估算值或空表格
- [ ] 在请求写入之前始终展示回顾及其主要发现
- [ ] 在写入回顾文件之前始终询问“May I write”
- [ ] 不调用任何总监关卡
- [ ] 写入后判定为 COMPLETE，当用户在没有数据提示处停止或拒绝写入时为 BLOCKED
- [ ] 检查先前回顾中未解决的行动项
- [ ] 仅在工作流有冲刺时在末尾提供 `/sprint-plan new`；在 `minimal` 时改为将行动项指向简报的构建顺序

---

## 覆盖说明

- 里程碑回顾（`retro-[milestone-name]-[date].md`，随后运行
  `/gate-check`）未在此单独测试。
- 无数据提示处的 [B] 停止选项和拒绝写入（两者判定均为
  BLOCKED）未测试。
