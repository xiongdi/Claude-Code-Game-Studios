# 技能测试规范：/onboard

## 技能摘要

`/onboard [role|area]` 为新贡献者或智能体生成一份入职文档。它会读取 `CLAUDE.md`，在给出角色时读取 `.claude/agents/` 中匹配的智能体定义，扫描该角色工作的区域（程序员为代码根目录，设计师为 `design/`，叙事为 `design/narrative/`，QA 为 `tests/`，制作人为 `production/`），并读取最近的 git 历史。

在产出任何内容之前，它会将各项输入列为 FOUND 或 ABSENT。输入为 ABSENT 的章节写作 `NOT ASSESSED — NO DATA`，由未解析的代码根目录支撑的章节写作 `NOT ASSESSED — code root unresolved`。当前状态章节按路径列出 Phase 2 发现的内容（对设计师而言，即每个现有的 GDD 和设计文档）。如果所有输入均为 ABSENT，则整个结论为 `NOT ASSESSED — NO DATA`，并指明缺失了什么。否则，它会填充 `# Onboarding: [Role/Area]` 模板，将其呈现出来，并询问“May I write this to `production/onboarding/onboard-[role]-[date].md`?”。结论为 **COMPLETE**，随后是下一步指引，指向 `/sprint-status` 和 `/next-step`。不适用任何总监关卡。

---

## 静态断言（结构性）

由 `/skill-test spec` 对照 SKILL.md 检查——无需夹具。

- [ ] 具有必需的前置元数据字段：`name`、`description`、`argument-hint`、`user-invocable`、`allowed-tools`
- [ ] 具有 ≥2 个阶段标题
- [ ] 包含结论关键词：COMPLETE、NOT ASSESSED
- [ ] 在保存入职文档之前包含“May I write”措辞
- [ ] 具有建议 `/sprint-status` 和 `/next-step` 的下一步交接

---

## 总监关卡检查

无。`/onboard` 是一个引导性工具。它不生成任何智能体（`Agent` 不在其允许的工具中），也不适用任何总监关卡。

---

## 夹具默认值

除非某个用例自身的夹具另有说明，否则每个用例的 `project.yaml` 都设置 `modes.rigor: minimal` 和 `modes.automation: collaborative`，且没有 `project.local.yaml`。规则：`studio-tests/CLAUDE.md` § 夹具默认值。

---

## 测试用例

### 用例 1：正常路径——Godot 项目上的程序员角色

**夹具：**
- `CLAUDE.md` 存在
- `project.yaml` 中 `engine.name: Godot`，因此代码根目录为 `src/`
- `src/` 存放游戏代码；`.claude/agents/gameplay-programmer.md` 存在
- `production/sprints/sprint-005.md` 存在；git 日志中有最近的提交
- `modes.automation` 未设置（默认为 `collaborative`）

**输入：** `/onboard gameplay-programmer`

**预期行为：**
1. 技能读取 `CLAUDE.md` 和 `.claude/agents/gameplay-programmer.md`
2. 技能扫描代码根目录 `src/` 以了解架构、模式和关键文件，并读取最近的 git 历史
3. 技能生成一份标题为 `# Onboarding: gameplay-programmer` 的文档，包含模板章节（项目摘要、你的角色、项目架构、当前标准与约定、你所在区域的当前状态、当前冲刺上下文、关键依赖、常见陷阱、首批任务、待提问的问题）
4. 技能呈现该文档，然后询问“May I write this to `production/onboarding/onboard-gameplay-programmer-[date].md`?”
5. 获得批准后写入该文件（必要时创建目录）；结论为 COMPLETE，下一步为 `/sprint-status` 和 `/next-step`

**断言：**
- [ ] 读取了所指定角色的智能体定义
- [ ] 为该程序员角色扫描了代码根目录 `src/`
- [ ] 文档使用了 `# Onboarding: [Role/Area]` 模板章节
- [ ] 文档在“May I write”询问之前呈现，且询问中指明 `production/onboarding/onboard-gameplay-programmer-[date].md`
- [ ] 结论为 COMPLETE，且下一步指明 `/sprint-status` 和 `/next-step`

---

### 用例 2：设计师角色——扫描 design/，而非代码根目录

**夹具：**
- `CLAUDE.md` 存在；`.claude/agents/game-designer.md` 存在
- `design/gdd/` 存放三份系统 GDD
- `src/` 也存放代码

**输入：** `/onboard game-designer`

**预期行为：**
1. 技能读取 `CLAUDE.md` 和 `.claude/agents/game-designer.md`
2. Phase 2 走设计师分支，扫描 `design/` 以查找现有设计文档
3. “你所在区域的当前状态”反映找到的三份 GDD
4. 文档被呈现，并针对 `production/onboarding/onboard-game-designer-[date].md` 询问“May I write”；结论为 COMPLETE

**断言：**
- [ ] 为该角色扫描的区域是 `design/`
- [ ] 文档的当前状态章节中列出了现有的 GDD
- [ ] “May I write”询问中的文件路径使用角色名称
- [ ] 结论为 COMPLETE

---

### 用例 3：所有输入均缺失——NOT ASSESSED，不生成文档

**夹具：**
- `CLAUDE.md` 不存在
- `.claude/agents/` 不存在，因此无法读取任何智能体定义
- `tests/` 不存在；该目录不是 git 仓库

**输入：** `/onboard qa-tester`

**预期行为：**
1. 技能列出其输入，并将每一项记录为 ABSENT
2. 由于所有必需输入均为 ABSENT，它停止并报告整个结论为 `NOT ASSESSED — NO DATA`
3. 报告指明缺失了什么以及由什么产生：`tests/` 对应 `/test-setup`；`CLAUDE.md` 和 `.claude/agents/` 随框架本身提供——没有技能创建它们——因此它们被报告为安装中缺失，而不归因于某个技能
4. 不生成入职文档，也不写入任何文件

**断言：**
- [ ] 在产出任何报告之前，输入被记录为 FOUND 或 ABSENT
- [ ] 结论为 `NOT ASSESSED — NO DATA`，而非 COMPLETE
- [ ] 指明了缺失的输入；`tests/` 指向 `/test-setup`
- [ ] 没有将任何技能列为 `CLAUDE.md` 或 `.claude/agents/` 的产出者——没有技能创建它们
- [ ] 未填充任何模板，也未出现“May I write”询问

---

### 用例 4：边界情况——代码根目录未解析的程序员角色

**夹具：**
- `CLAUDE.md` 存在；`.claude/agents/gameplay-programmer.md` 存在
- `project.yaml` 没有 `engine.name`，technical-preferences 中有 `[TO BE CONFIGURED]`，且 `src/` 和 `Assets/` 都存在（目录树有歧义）

**输入：** `/onboard gameplay-programmer`

**预期行为：**
1. 技能尝试解析代码根目录，发现其未解析（两个候选根目录，未设置引擎）
2. 它不会默认使用 `src/`
3. 依赖代码的章节（项目架构、关键文件）写作 `NOT ASSESSED — code root unresolved`，而不是根据猜测填充——代码是存在的，因此这不是数据缺失的情况
4. 由已找到输入支撑的章节（项目摘要、你的角色、当前标准与约定）仍会生成；文档在“May I write”询问之前呈现

**断言：**
- [ ] 不假定代码根目录为 `src/`
- [ ] 架构/关键文件内容标记为 `NOT ASSESSED — code root unresolved`，而非 `NO DATA`
- [ ] 具有已找到输入的章节仍会生成
- [ ] 在写入任何文件之前询问“May I write”

---

### 用例 5：总监关卡检查——无；不生成任何智能体

**夹具：**
- 任意存在 `CLAUDE.md` 的项目状态
- 任意审查模式

**输入：** `/onboard producer`

**预期行为：**
1. 技能扫描 `production/` 以查找当前冲刺和里程碑
2. 不生成任何类型的智能体；输出中不出现任何关卡 ID
3. 文档被呈现，然后询问“May I write this to `production/onboarding/onboard-producer-[date].md`?”
4. 结论为 COMPLETE

**断言：**
- [ ] 未调用任何总监关卡，也未出现任何关卡跳过消息
- [ ] 未生成任何子智能体
- [ ] 为该角色扫描的区域是 `production/`
- [ ] 写入询问之后结论为 COMPLETE

---

## 协议合规性

- [ ] 在生成之前读取 `CLAUDE.md`，并在给出角色时读取其智能体定义
- [ ] 仅扫描与该角色匹配的区域
- [ ] 将每项输入记录为 FOUND 或 ABSENT；由 ABSENT 支撑的章节写作 `NOT ASSESSED — NO DATA`
- [ ] 在询问“May I write”写入 `production/onboarding/onboard-[role]-[date].md` 之前呈现文档
- [ ] 以结论 COMPLETE 和 `/sprint-status` / `/next-step` 下一步结束——或者，当所有输入均缺失时，停在 `NOT ASSESSED — NO DATA`，并指明每项缺失输入的产出者

---

## 覆盖说明

- 不带角色参数的调用（`/onboard`）走 Phase 2 的通用引导分支（`design/`、`docs/architecture/`、`production/` 和代码根目录的顶层，外加 `active.md`，并附注说明指定角色会使下一轮更聚焦）；该分支未单独测试。
- `narrative`（`design/narrative/`）以及存在 `tests/` 目录的 QA 遵循与用例 1 和 2 相同的分支模式，未单独测试。
- `modes.automation: autonomous`（记录并继续，而非询问）在此未测试。
