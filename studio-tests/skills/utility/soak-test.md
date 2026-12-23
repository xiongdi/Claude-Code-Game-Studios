# 技能测试规范：/soak-test

## 技能摘要

`/soak-test [duration] [focus]` 为一次长时间游玩会话生成观察协议——由人进行游玩，由技能编写计划。时长可选 `30m`、`1h`、`2h` 或 `4h`（默认 `1h`）；关注点可选 `memory`、`stability`、`balance` 或 `all`（默认 `all`）。它会从 `project.yaml` 读取 `engine.name` 和 `performance.*`（若缺失则回退到 `technical-preferences.md`）、游戏概念或简报、最新的试玩测试与 QA 计划，然后为所选时长构建定时检查点，并给出针对具体引擎的内存指导，其告警阈值相对于本次会话自身的 T+0 基线，单位按显示值记录。它给出的引擎工具名和计数器名未被 `docs/engine-reference/` 覆盖，因此被标记为 NOT SOURCEABLE——这些只是供测试者在 T+0 时确认的指引，并记录实际使用的工具。

协议文档包含一个 Verdict 部分，提供 PASS / PASS WITH CONCERNS / NOT ASSESSED / FAIL 供测试者在会话结束后填写；短时浸泡测试不能返回 PASS。技能在写入前会询问“May I write this soak test protocol to `production/qa/soak-test-[date]-[duration].md`?”，并且从不自行运行浸泡测试。其运行步骤以 `/bug-triage sprint` 结尾，或在 `workflow: minimal`（没有冲刺）时以 `/bug-triage full` 结尾。不适用任何总监门禁。

---

## 静态断言（结构性）

由 `/skill-test spec` 对照 SKILL.md 检查——无需夹具。

- [ ] 具有必需的 frontmatter 字段：`name`、`description`、`argument-hint`、`user-invocable`、`allowed-tools`
- [ ] 具有 ≥2 个阶段标题
- [ ] 包含判定关键词：PASS、PASS WITH CONCERNS、NOT ASSESSED、FAIL
- [ ] 在写入协议之前包含“May I write”协作协议用语
- [ ] 具有下一步交接（会话结束后为 `/bug-triage sprint`，在 `workflow: minimal` 时为 `/bug-triage full`；修复 FAIL 后为 `/smoke-check`）

---

## 总监门禁检查

无。`/soak-test` 是一个 QA 规划工具。不适用任何总监门禁。

---

## 夹具默认值

除非某个用例自身的夹具另有说明，否则每个用例的 `project.yaml` 都设置 `modes.rigor: minimal` 和 `modes.automation: collaborative`，且没有 `project.local.yaml`。规则：`studio-tests/CLAUDE.md` § 夹具默认值。

---

## 测试用例

### 用例 1：正常路径——Godot 上的 2 小时全关注点浸泡测试

**夹具：**
- `project.yaml` 具有 `engine.name: Godot`、`performance.target_framerate: 60` 和 `modes.workflow: standard`（已固定：未设置会解析为 minimal，其运行步骤以 `/bug-triage full` 结尾，见用例 6）
- `design/gdd/game-concept.md` 说明了预期的会话时长
- 用户批准写入

**输入：** `/soak-test 2h all`

**预期行为：**
1. 技能加载上下文：引擎、性能预算、概念、最新的试玩测试与 QA 计划
2. `2h` 的检查点：T+0、T+20、T+40、T+60、T+80、T+100、T+120
3. Godot 内存项：调试器的内存监视器、Static Memory（单位按显示值）、Object Count、Orphan Nodes——这些名称被标记为 NOT SOURCEABLE，因为 `docs/engine-reference/godot/` 未覆盖它们，需由测试者在 T+0 时确认；在前 15 分钟后，若内存相对 T+0 增长 > 20% 则告警；场景卸载后 Orphan Nodes 必须回到其 T+0 值
4. 稳定性项（60 fps 目标）和平衡/疲劳项均包含在内
5. 协议文档包含 Pre-Session Setup、Baseline (T+0)、每个检查点的 Checkpoint Log、Post-Session Analysis，以及留给测试者填写的 Verdict 部分
6. 技能询问“May I write this soak test protocol to `production/qa/soak-test-[date]-2h.md`?”
7. 写入后，打印以 `/bug-triage sprint` 结尾的运行步骤

**断言：**
- [ ] 检查点恰好为 T+0、T+20、T+40、T+60、T+80、T+100、T+120
- [ ] 内存阈值相对于 T+0，且单位按显示值记录（不假定单位）
- [ ] Godot 工具名和计数器名被标记为 NOT SOURCEABLE，而非作为已验证内容呈现，且 Pre-Session Setup 要求填写实际使用的工具
- [ ] 内存、稳定性和平衡观察项全部存在（关注点 `all`）
- [ ] “May I write”询问中给出 `production/qa/soak-test-[date]-2h.md`
- [ ] 技能本身不给出任何判定——协议的 Verdict 部分留给测试者

---

### 用例 2：无参数——应用默认值

**夹具：**
- 未提供参数；引擎已配置

**输入：** `/soak-test`

**预期行为：**
1. 时长默认为 `1h`，关注点默认为 `all`——无需提问即可开始
2. 检查点：T+0、T+15、T+30、T+45、T+60
3. 协议头部记录 `Duration: 1h` 和 `Focus: all`
4. 技能询问“May I write this soak test protocol to `production/qa/soak-test-[date]-1h.md`?”

**断言：**
- [ ] 未给出参数时使用时长 `1h` 和关注点 `all`
- [ ] 检查点恰好为 T+0、T+15、T+30、T+45、T+60
- [ ] 输出路径以 `-1h.md` 结尾
- [ ] 在“May I write”批准之前不写入任何内容

---

### 用例 3：Unreal 上的窄关注点——4 小时内存浸泡测试

**夹具：**
- `project.yaml` 具有 `engine.name: Unreal`

**输入：** `/soak-test 4h memory`

**预期行为：**
1. `4h` 的检查点：T+0、T+30、T+60、T+90、T+120、T+180、T+240
2. Unreal 内存项：每个检查点读取一次内存——`stat memory`，因 `docs/engine-reference/unreal/` 未覆盖它而标记为 NOT SOURCEABLE；记录 Physical Memory Used 和 Available（单位按显示值）
3. 告警阈值：整个浸泡测试期间 Physical Memory Used 相对本次运行的 T+0 增长 > 20%——不使用绝对 MB 阈值
4. 不生成平衡/疲劳观察项（关注点为 `memory`）
5. 输出路径 `production/qa/soak-test-[date]-4h.md`

**断言：**
- [ ] 检查点恰好为 T+0、T+30、T+60、T+90、T+120、T+180、T+240
- [ ] Unreal 阈值是相对的 > 20% 增长，而非绝对大小
- [ ] `stat memory` 被标记为 NOT SOURCEABLE，是待确认的指引而非已验证的命令
- [ ] 关注点为 `memory` 时省略平衡/疲劳项
- [ ] “May I write”中给出 `-4h.md` 路径

---

### 用例 4：无性能预算——“未设置”，绝不臆造

**夹具：**
- `project.yaml` 具有 `engine.name: Unity`，且没有 `performance` 块
- `technical-preferences.md` 的 Performance Budgets 为 `[TO BE CONFIGURED]`

**输入：** `/soak-test 30m memory`

**预期行为：**
1. 技能从 `project.yaml` 回退到 `technical-preferences.md` 获取预算
2. 预算说明为 `Memory ceiling: not set`、`Target FPS: not set`、`Frame budget: not set`——不提供任何数字替代
3. 检查点：T+0、T+10、T+20、T+30
4. Unity 内存项：内存分析器，标记为 NOT SOURCEABLE（未被 `docs/engine-reference/unity/` 覆盖）；记录 Total Reserved Memory、GC Allocated、Object Count（单位按显示值）；当 GC Allocated 在 3 个及以上检查点间单调增长时告警
5. 技能在写入 `production/qa/soak-test-[date]-30m.md` 之前询问“May I write”

**断言：**
- [ ] 缺失的预算记录为“not set”，而非填入默认值
- [ ] 检查点恰好为 T+0、T+10、T+20、T+30
- [ ] Unity 阈值是无单位的单调增长检查
- [ ] 在写入文件之前询问“May I write”

---

### 用例 5：总监门禁检查——无门禁；soak-test 是规划工具

**夹具：**
- 引擎已配置；提供了有效的时长和关注点

**输入：** `/soak-test 1h stability`

**预期行为：**
1. 技能生成并写入浸泡测试协议
2. 不启动任何总监代理
3. 输出中不出现任何门禁 ID

**断言：**
- [ ] 不调用任何总监门禁
- [ ] 不出现任何门禁跳过消息
- [ ] 运行以“Protocol written.”及运行步骤结束——没有门禁判定，技能也不给出浸泡测试判定

---

### 用例 6：最小工作流——运行步骤以 `/bug-triage full` 结尾

**夹具：**
- `project.yaml`：`engine.name: Godot`、`modes.workflow: minimal`（已固定：用例 1 固定为 `standard`；本用例测试相反情况）
- 没有 `production/sprints/` 目录；用户批准写入

**输入：** `/soak-test 1h all`

**预期行为：**
1. 协议按用例 2 的方式构建并写入
2. 写入后，“Protocol written.”列出运行步骤；第 5 步为 `/bug-triage full`，因为 `workflow: minimal` 没有冲刺
3. 结尾行仍说明修复 FAIL 后再次运行 `/smoke-check`

**断言：**
- [ ] 会话后步骤为 `/bug-triage full`，而非 `/bug-triage sprint`
- [ ] 步骤 1–4 和 `/smoke-check` 行与 `standard` 运行保持不变
- [ ] 工作流从 `project.yaml` 解析，且仅改变该步骤

---

## 协议合规性

- [ ] 解析 `[duration] [focus]`，默认值为 `1h` 和 `all`
- [ ] 使用阶段 3 检查点表中对应所选时长的内容
- [ ] 内存告警阈值是相对于 T+0 的比率或增量；单位按显示值记录
- [ ] 未被 `docs/engine-reference/` 覆盖的引擎工具名被标记为 NOT SOURCEABLE；若测试者找不到内存工具，则判定为 NOT ASSESSED
- [ ] 协议的 Verdict 部分提供 PASS / PASS WITH CONCERNS / NOT ASSESSED / FAIL，并说明短时浸泡测试不能返回 PASS
- [ ] 在创建 `production/qa/soak-test-[date]-[duration].md` 之前询问“May I write”
- [ ] 从不尝试自行运行浸泡测试

---

## 覆盖说明

- `stability` 和 `balance` 关注点值遵循用例 3 的模式，只是观察组不同；未单独测试。
- 在 `rigor: minimal` 时，技能读取 `design/game-brief.md` 而非游戏概念；未单独测试。
- 执行协议超出本技能的范围——它生成计划，由人来运行。
