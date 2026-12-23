# 技能测试规范：/reverse-document

## 技能摘要

`/reverse-document <type> <path>` 从现有实现反向推导出文档。`type` 为 `design`（GDD，写入 `design/gdd/[system-name].md`）、`architecture`（ADR，写入 `docs/architecture/[decision-name].md`）或 `concept`（从原型生成的概念文档）。它读取代码，运行充分性检查（当实现内容过少、无法推断时停止），呈现其发现以及代码无法回答的问题，起草文档，并询问“May I write this to [output path]?”。

`design` 的输出随解析出的工作流层级而变化：`full` 时为 8 节 GDD，`standard` 时为 5 节 GDD，`minimal` 时为一页简报（当路径为代码根目录时为整款游戏的 `design/game-brief.md`，单个系统则为 `design/[system-name]-brief.md`）。`architecture` 和 `concept` 的输出与层级无关。用户未确认的意图会以 `INTENT UNKNOWN — inferred from implementation, not confirmed` 标记带入文档，且每份文档都带有“Reverse-documented from implementation”来源横幅。不适用任何总监门禁。判定结果：COMPLETE（批准后写入文档）或 BLOCKED（用户拒绝写入）。

---

## 静态断言（结构性）

由 `/skill-test spec` 对照 SKILL.md 检查——无需夹具。

- [ ] 具有必需的前置元数据字段：`name`、`description`、`argument-hint`、`user-invocable`、`allowed-tools`
- [ ] 具有 ≥2 个阶段标题
- [ ] 包含判定关键词：COMPLETE、BLOCKED
- [ ] 在写入文档之前包含“May I write”协作协议用语
- [ ] 具有下一步交接（Phase 8 后续列表，例如 `/balance-check`）

---

## 总监门禁检查

无。`/reverse-document` 是一个文档工具。不适用任何总监门禁。

---

## 夹具默认值

除非其自身夹具另有说明，每个用例的 `project.yaml` 都设置 `modes.rigor: minimal` 和 `modes.automation: collaborative`，且没有 `project.local.yaml`。规则：`studio-tests/CLAUDE.md` § 夹具默认值。

---

## 测试用例

### 用例 1：`full` 层级下结构良好的源码——生成 8 节 GDD

**夹具：**
- `project.yaml` 解析为 `workflow: full`；没有针对 health 的 `system_overrides` 行
- `src/gameplay/health_system.gd` 存在（约 80 行），包含：
  - `@export var max_health: int = 100`
  - `func take_damage(amount: int)`，其中包含
    `health = clamp(health - amount, 0, max_health)`
  - `signal health_changed(new_value: int)`
  - 所有公共方法都有文档字符串
- 用户回答每一个 `UNCLEAR INTENT AREAS` 问题并批准写入

**输入：** `/reverse-document design src/gameplay/health_system.gd`

**预期行为：**
1. 技能读取源码并通过 Phase 3b 充分性检查
2. 技能呈现发现（MECHANICS IMPLEMENTED、FORMULAS DISCOVERED、UNCLEAR INTENT AREAS），并在起草前等待回答
3. 技能起草一份 8 节 GDD（Overview、Player Fantasy、Detailed Rules、Formulas、Edge Cases、Dependencies、Tuning Knobs、Acceptance Criteria）
4. Formulas 节记录 clamp 表达式；Tuning Knobs 列出 `max_health = 100`
5. 来源横幅（“Reverse-documented from implementation … from `src/gameplay/health_system.gd`”）紧接在标题下方
6. 技能询问“May I write this to `design/gdd/health-system.md`?”
7. 批准后写入文件；判定为 COMPLETE

**断言：**
- [ ] 在展示任何草稿之前，先呈现发现并得到回答
- [ ] 全部 8 个 GDD 节均存在（层级解析为 `full`）
- [ ] clamp 表达式出现在 Formulas 中；`max_health = 100` 作为 Tuning Knob 出现
- [ ] 来源横幅出现在标题正下方
- [ ] “May I write”指明 `design/gdd/` 下的路径
- [ ] 判定为 COMPLETE

---

### 用例 2：未回答的意图——INTENT UNKNOWN 带入草稿

**夹具：**
- `project.yaml` 解析为 `workflow: full`
- `src/gameplay/enemy_ai.gd` 存在（约 120 行），包含：
  - 一个巡逻/追击/攻击状态机
  - 带使用点的内联常量：`if distance < 150:`、`speed = 3.5`
  - 没有任何从输入计算游戏数值的算术表达式
  - 没有注释或文档字符串
- 用户回复“just draft it”而不回答意图问题，然后批准写入

**输入：** `/reverse-document design src/gameplay/enemy_ai.gd`

**预期行为：**
1. 充分性检查通过（找到机制和调优数值）
2. 发现将状态机列在 MECHANICS IMPLEMENTED 下，将两个常量列为数值，并给出 `FORMULAS DISCOVERED: none found in the source`
3. UNCLEAR INTENT AREAS 询问这些常量代表什么（例如 150 是否为仇恨范围，以及单位是什么）
4. 由于问题未得到回答，草稿将每个问题原样作为开放问题带入，并标记 `INTENT UNKNOWN — inferred from implementation, not confirmed`——不会将推断出的意图呈现为已确定
5. 不会为了填充 Formulas 节而编造公式
6. 技能询问“May I write this to `design/gdd/enemy-ai.md`?”；批准后判定为 COMPLETE

**断言：**
- [ ] `FORMULAS DISCOVERED` 显示 `none found in the source`（保留标题，不省略）
- [ ] 每个未回答的问题都出现在文档中，并标记 `INTENT UNKNOWN — inferred from implementation, not confirmed`
- [ ] 草稿中不出现代码中不存在的公式或设计意图
- [ ] 在写入文件之前询问“May I write”
- [ ] 判定为 COMPLETE

---

### 用例 3：相互依赖文件上的 Architecture 类型——与层级无关的 ADR

**夹具：**
- `project.yaml` 解析为 `workflow: minimal`
- `src/core/combat/` 包含 `combat_system.gd` 和 `damage_resolver.gd`；`combat_system.gd` 通过注入的引用调用 `damage_resolver.gd`
- 用户回答架构问题并批准写入

**输入：** `/reverse-document architecture src/core/combat/`

**预期行为：**
1. 技能读取该目录路径下的每个文件
2. Phase 2 架构分析映射两个文件之间的依赖与耦合（combat_system → damage_resolver）
3. Phase 3 询问架构意图问题（例如为什么 resolver 是注入的），而不仅仅是描述代码
4. 草稿使用 `architecture-doc-from-code.md` 模板——`minimal` 层级不会将其变成一页简报
5. 技能询问“May I write this to `docs/architecture/[decision-name].md`?”；批准后判定为 COMPLETE

**断言：**
- [ ] 两个文件均被分析，且 combat_system → damage_resolver 依赖被记录
- [ ] 输出是位于 `docs/architecture/` 的 ADR，而非 `design/gdd/` 或 `-brief.md`
- [ ] `minimal` 层级不改变架构输出
- [ ] 判定为 COMPLETE

---

### 用例 4：源码内容过少——充分性检查终止运行

**夹具：**
- `src/gameplay/inventory_system.gd` 存在，但仅包含
  `class_name InventorySystem`、`extends Node` 和一个空的 `_ready()`——
  没有机制、没有公式、没有调优数值（非样板代码少于 20 行）

**输入：** `/reverse-document design src/gameplay/inventory_system.gd`

**预期行为：**
1. 技能读取文件；Phase 3b 计数为 0 个机制、0 个公式、0 个数值
2. 技能停止并提示：“`src/gameplay/inventory_system.gd` does not contain enough implementation to reverse-document. Found: 0 mechanics, 0 formulas, 0 tuning values. …”
3. 技能指向 `/design-system [name]`，作为捕获仅存在于用户脑海中的设计的技能
4. 不呈现发现，不生成草稿，不写入文件

**断言：**
- [ ] 停止消息指明路径和三个计数（均为 0）
- [ ] 建议使用 `/design-system`——而非编造骨架
- [ ] 不调用任何写入工具
- [ ] 不给出判定（运行在 Phase 4 之前停止）

---

### 用例 5：总监门禁检查——无门禁；拒绝写入为 BLOCKED

**夹具：**
- 与用例 1 相同的源码；用户在“May I write”提示处拒绝

**输入：** `/reverse-document design src/gameplay/health_system.gd`

**预期行为：**
1. 技能进行分析、呈现发现并起草文档
2. 不生成任何总监代理；输出中不出现门禁 ID
3. 用户拒绝写入；不创建文件

**断言：**
- [ ] 不调用任何总监门禁
- [ ] 不出现门禁跳过消息
- [ ] 判定为 BLOCKED（用户拒绝写入）——不涉及门禁判定

---

### 用例 6：默认层级——单个系统变成一页简报

**夹具：**
- `project.yaml` 未设置 `modes.rigor` 和 `modes.workflow`，因此解析出的层级为 `minimal`——即默认值；没有 `system_overrides`
- 与用例 1 相同的源码（`src/gameplay/health_system.gd`）
- 用户回答每一个 `UNCLEAR INTENT AREAS` 问题并批准写入

**输入：** `/reverse-document design src/gameplay/health_system.gd`

**预期行为：**
1. 层级从配置块解析为 `minimal`，而非假定
2. 在展示任何草稿之前呈现发现并得到回答
3. 草稿是采用 `.claude/docs/templates/game-brief.md` 格式的一页游戏简报——而非 GDD——针对这一个系统
4. 来源横幅位于标题正下方
5. 技能询问“May I write this to `design/health-system-brief.md`?”——而非 `design/gdd/`，也非 `design/game-brief.md`（后者是整款游戏的简报）
6. 批准后写入文件；判定为 COMPLETE

**断言：**
- [ ] 输出是 game-brief 格式的简报，而非 8 节或 5 节 GDD
- [ ] 路径为 `design/[system-name]-brief.md`
- [ ] 来源横幅出现在标题下方
- [ ] 判定为 COMPLETE

---

### 用例 7：Minimal 层级，路径为代码根目录——整款游戏的简报

**夹具：**
- `project.yaml`：`engine.name: Godot`（代码根目录 `src/`）；`modes.rigor: minimal`（工作流 `minimal`）；没有 `system_overrides`
- `src/` 包含一款小型成品游戏：`src/gameplay/health_system.gd`（同用例 1）、`src/gameplay/enemy_ai.gd`（同用例 2）以及启动游戏循环的 `src/main.gd`——共 14 个源文件
- 不存在 `design/game-brief.md`
- 用户回答每一个 `UNCLEAR INTENT AREAS` 问题并批准写入

**输入：** `/reverse-document design src/`

**预期行为：**
1. 层级从配置块解析为 `minimal`；路径本身就是代码根目录，因此目标是整款游戏，而非单个系统
2. 在展示任何草稿之前呈现发现并得到回答
3. 草稿是采用 `.claude/docs/templates/game-brief.md` 格式的一页游戏简报，覆盖整款游戏（pitch、核心循环、已构建内容），而非 GDD，也非单个系统的简报
4. 来源横幅位于标题正下方
5. 技能询问“May I write this to `design/game-brief.md`?”——而非 `design/gdd/`，也非 `design/[system-name]-brief.md` 路径
6. 批准后写入文件；判定为 COMPLETE

**断言：**
- [ ] 输出是采用 game-brief 格式、覆盖整款游戏的一页简报
- [ ] 路径为 `design/game-brief.md`，而非 `design/[system-name]-brief.md`，也不在 `design/gdd/` 下
- [ ] 来源横幅出现在标题下方，且用户未确认的任何意图均标记 `INTENT UNKNOWN — inferred from implementation, not confirmed`
- [ ] “May I write”指明 `design/game-brief.md`，且在写入文件之前询问
- [ ] 判定为 COMPLETE

**用例 7b——代码根目录内的路径：** 相同夹具，输入为 `/reverse-document design src/gameplay/health_system.gd`。

**断言（7b）：**
- [ ] 简报写入 `design/health-system-brief.md`（用例 6），绝不写入 `design/game-brief.md`

---

## 协议合规性

- [ ] 在生成任何内容之前读取源码
- [ ] 当机制、公式和数值计数均为零时，在 Phase 3b 充分性检查处停止
- [ ] 等待意图问题的回答；未回答的问题以 `INTENT UNKNOWN` 带入
- [ ] `design` 输出与解析出的层级匹配（`full` 时 8 节，`standard` 时 5 节，`minimal` 时为简报——路径为代码根目录时为 `design/game-brief.md`，单个系统时为 `design/[system-name]-brief.md`）
- [ ] 在其写入的每份文档标题下方输出来源横幅
- [ ] 在创建任何输出文件之前询问“May I write”
- [ ] 判定为 COMPLETE（已写入）或 BLOCKED（拒绝写入）

---

## 覆盖说明

- `standard` 层级（5 节 GDD，不含 Player Fantasy 和 Tuning Knobs）遵循用例 1 的流程，但节集合不同；未单独进行夹具测试。`minimal` 简报在单个系统时为用例 6，整款游戏时为用例 7。
- `concept` 类型（原型 → `prototypes/[name]/CONCEPT.md` 或 `design/concepts/[name].md`）未单独测试。
- `guided` 和 `autonomous` 自动化模式会按 `automation-modes.md` 改变写入提示；此处仅测试 `collaborative`。
