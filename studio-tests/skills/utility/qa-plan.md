# 技能测试规范：/qa-plan

## 技能摘要

`/qa-plan [sprint | feature: system-name | story: path]` 在实现之前生成 QA 计划。`sprint` 读取 `production/sprints/` 中最近的文件（或在存在时读取 `production/sprint-status.yaml`）以获取其故事列表；`feature:` 按系统名称对 `production/epics/*/story-*.md` 进行通配匹配；`story:` 加载单个文件；无参数时通过 `AskUserQuestion` 询问范围。被引用但不存在的故事文件会被标记为 MISSING，计划继续执行；范围内故事数为零时，以 `NOT ASSESSED — no stories in scope` 停止并给出路由（例如 "No sprint plan found. Run `/sprint-plan new`."）。

故事字段通过定向 grep 收集。已声明的 `Type:` 按原样接受；缺失的则根据验收标准推断并标记为缺口。没有 `## Acceptance Criteria` 的故事会被完整读取并作为 QA 发现报告，绝不会被跳过。在分类汇总表之后，展示计划（Test Summary、Automated Tests Required、Manual QA Checklist、Smoke Test Scope、Playtest Requirements、Definition of Done），然后通过一个 `AskUserQuestion`（multiSelect）询问是否写入 `production/qa/qa-plan-[sprint-slug]-[date].md` 以及是否回填故事文件中的 `## QA Test Cases`。`qa.level` 会改变计划的深度，但任何级别都不会删除 Visual/Feel 和 UI 截图行。不适用任何总监门禁。

---

## 静态断言（结构性）

由 `/skill-test spec` 对照 SKILL.md 检查——无需夹具。

- [ ] 具有必需的前置元数据字段：`name`、`description`、`argument-hint`、`user-invocable`、`allowed-tools`
- [ ] 具有 ≥2 个阶段标题
- [ ] 包含用于空范围的判定关键词 `NOT ASSESSED`
- [ ] 在写入前请求批准：一个命名 `production/qa/qa-plan-[sprint-slug]-[date].md` 的 `AskUserQuestion` 选项，以及规则 "Never write the plan without asking"
- [ ] 具有下一步交接（实现后 `/smoke-check sprint`，测试文件用 `/story-done` 检查）

---

## 总监门禁检查

无。`/qa-plan` 是一个规划工具。它不生成任何代理（`Agent` 不在其允许的工具中），也不适用任何总监门禁。

---

## 夹具默认值

除非其自身的夹具另有说明，每个用例的 `project.yaml` 都设置 `modes.rigor: minimal` 和 `modes.automation: collaborative`，且没有 `project.local.yaml`。规则：`studio-tests/CLAUDE.md` § 夹具默认值。

---

## 测试用例

### 用例 1：正常路径——包含四个已分类故事的冲刺

**夹具：**
- `production/sprints/sprint-003.md` 是最近的冲刺文件，引用了 4 个故事文件，每个都有验收标准和已声明的 Type：Logic、Integration、Visual/Feel、UI
- 这些故事引用了 `design/gdd/` 中的 GDD；`engine.name: Godot`
- `qa.level: standard`；`modes.automation: collaborative`

**输入：** `/qa-plan sprint`

**预期行为：**
1. 技能读取最近的冲刺文件并报告 "Building QA plan for 4 stories in [scope]."
2. 通过章节 grep 收集故事字段；每个已声明的 Type 都被接受，无需重新分类
3. 在生成计划之前展示分类汇总表
4. 计划的 Test Summary 将 Logic 映射到 `tests/unit/[system]/` 下的单元测试，Integration 映射到 `tests/integration/[system]/` 下的集成测试，Visual/Feel 映射到截图 + 负责人签核，UI 映射到每个涉及界面的留存截图
5. 展示计划，然后一个 multiSelect `AskUserQuestion` 提供 "Write QA plan to production/qa/qa-plan-[sprint-slug]-[date].md" 和故事回填选项
6. 写入后，下一步指明 `/smoke-check sprint`（实现后）和 `/story-done`

**断言：**
- [ ] 所有 4 个故事都出现在计划中，每个故事的已声明 Type 保持不变
- [ ] 分类汇总表出现在计划之前
- [ ] Logic 和 Integration 行指明 `tests/unit/` 和 `tests/integration/` 下的测试路径
- [ ] UI 行的手动验证是每个涉及界面的留存截图，而不是逐步走查
- [ ] 在 multiSelect 批准之前不写入任何内容，且写入路径为 `production/qa/qa-plan-[sprint-slug]-[date].md`
- [ ] 下一步指明 `/smoke-check sprint` 和 `/story-done`

---

### 用例 2：没有验收标准的故事和缺失的故事文件

**夹具：**
- 最近的冲刺文件引用了 4 个故事路径
- 一个故事没有 `## Acceptance Criteria` 章节
- 一个被引用的故事路径在磁盘上不存在
- 另外 2 个故事是完整的

**输入：** `/qa-plan sprint`

**预期行为：**
1. 缺失的路径被标记为 MISSING，计划继续执行
2. AC grep 未匹配到任何内容的故事会被完整读取，计划说明它没有可测试的标准——这是一个 QA 发现，而不是被跳过的故事
3. 2 个完整的故事被正常分类和规划
4. 在写入前请求批准

**断言：**
- [ ] 缺失的文件被报告为 MISSING，而不会导致整个计划失败
- [ ] 没有验收标准的故事被完整读取并报告为 QA 发现
- [ ] 该故事不会被静默地从计划中丢弃
- [ ] 两个完整的故事获得正常的测试分配

---

### 用例 3：模式变体——qa.level minimal

**夹具：**
- 与用例 1 相同的 4 故事冲刺
- `qa.level: minimal`

**输入：** `/qa-plan sprint`

**预期行为：**
1. 技能仅生成最小化的冒烟计划
2. 省略 "Automated Tests Required" 章节，并将 Test Summary 的 "Automated Test Required" 列留空
3. Definition of Done 仅删除测试文件和冒烟行；它仍然要求为 Visual/Feel 和 UI 故事保留每个涉及界面的截图，并为 Visual/Feel 故事提供已签核的证据文档——`qa.level` 豁免测试，但从不豁免截图
4. 在写入前请求批准

**断言：**
- [ ] 不出现 "Automated Tests Required" 章节
- [ ] Test Summary 的自动化测试列为空
- [ ] Definition of Done 没有测试文件或冒烟检查行
- [ ] Definition of Done 仍然要求为 Visual/Feel 和 UI 故事保留截图，并为 Visual/Feel 故事提供已签核的证据文档
- [ ] 在写入计划之前仍然请求批准

---

### 用例 4：没有冲刺计划——NOT ASSESSED

**夹具：**
- `production/sprints/` 不包含任何文件
- 没有 `production/sprint-status.yaml`
- `modes.rigor: standard`（因此预期有冲刺）

**输入：** `/qa-plan sprint`

**预期行为：**
1. 解析出的范围包含零个故事
2. 技能在阶段 2 之前停止并报告 `NOT ASSESSED — no stories in scope`，指明所搜索的范围和空路径
3. 技能路由："No sprint plan found. Run `/sprint-plan new`."
4. 不生成计划，也不请求写入批准

**断言：**
- [ ] 判定为 `NOT ASSESSED — no stories in scope`
- [ ] 指明空路径 `production/sprints/`
- [ ] 建议 `/sprint-plan new`
- [ ] 不生成带有空表格的计划文档，也不写入任何内容

---

### 用例 5：总监门禁检查——无

**夹具：**
- 一个包含已分类故事和验收标准的冲刺
- 任意审查模式

**输入：** `/qa-plan sprint`

**预期行为：**
1. 技能对故事进行分类并生成计划
2. 不生成任何总监或其他代理；不出现门禁 ID
3. 范围解析之后唯一的交互步骤是单次写入批准

**断言：**
- [ ] 不调用任何总监门禁，也不出现门禁跳过消息
- [ ] 不生成任何子代理
- [ ] 阶段 2–4 运行时不向用户询问任何内容
- [ ] 写入之前恰好有一个批准提示

---

## 协议合规性

- [ ] 当范围为空时以 `NOT ASSESSED — no stories in scope` 停止，并路由到生成该内容的技能
- [ ] 将缺失的故事文件标记为 MISSING 并继续
- [ ] 接受已声明的 `Type:` 值；推断并标记缺失的 Type
- [ ] 绝不因缺少验收标准章节而跳过故事
- [ ] 在请求写入之前展示分类表和计划
- [ ] 仅在 `AskUserQuestion` 批准后写入；仅当选择该选项时才回填故事文件

---

## 覆盖说明

- `feature: [system-name]` 和 `story: [path]` 范围，以及无参数时的范围询问，未单独测试。
- 没有 `Type:` 字段的故事（根据验收标准推断并标记为缺口）仅由协议合规性覆盖。
- 回填选项（编辑每个故事文件中的 `## QA Test Cases`）未详细测试。
- 在 `rigor: minimal` 下，空冲刺路由指向 `/qa-plan feature:` 或 `/qa-plan story:`，而不是 `/sprint-plan new`；未单独测试。
