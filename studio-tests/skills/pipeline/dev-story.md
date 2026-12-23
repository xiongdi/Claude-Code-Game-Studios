# 技能测试规范：/dev-story

## 技能摘要

`/dev-story` 实现一个故事。它查找该故事（通过参数，否则查找 `production/session-state/active.md` 中的活动故事），解析该故事所属系统的工作流层级，按层级验证所需输入（TR 注册表、管辖 ADR、控制清单），用一次 grep 读取 ADR 的 `## Status`、`## Last Verified` 和 `## Date`——`Proposed`、`Deprecated` 或 `Superseded` 状态会在所有层级阻止该故事，而 ADR 字段为 `N/A` 的故事则不引用任何 ADR——并通过比较故事的 `ADR Version` 与 ADR 的当前版本（`Last Verified`，否则 `Date`，否则 `unversioned`——即 `/create-stories` 写入的规则）来检查 ADR 的新鲜度。它检查故事的 `Manifest Version` 及其依赖项，请求将故事标记为 `In Progress`，并将实现路由给程序员代理以及项目的引擎专家。它本身不编写源代码，并且它写入的每个文件——故事字段、`sprint-status.yaml`、依赖项的 `Status`、Config/Data 文件、Unity 的 `ScreenshotOnArg.cs`——都遵循一个点名该文件的询问；只有会话状态检查点是无需询问即写入的。

在代理返回后，它验证代理已完成，运行引擎解析检查，启动构建以观察任何玩家可见的内容（`Run result:` 行），打印“Implementation Complete”摘要，并覆盖 `active.md` 中的 CHECKPOINT 块，其**下一步**取决于结果：Implementation Complete 后为 `/story-done`，INCOMPLETE 后为 `/dev-story` 以恢复，BLOCKED 后为解除阻塞的操作。它从不关闭它所实现的故事——`/story-done` 负责此事；在 `standard`/`full` 层级建议先运行 `/code-review`。在 `qa.level: minimal` 下，Logic 或 Integration 故事的测试要求被豁免并打印该豁免；UI 或 Visual/Feel 故事的截图从不豁免，且运行并观察步骤在每个层级都会执行。

---

## 静态断言（结构性）

由 `/skill-test spec` 针对 SKILL.md 检查——无需夹具。

- [ ] 具有必需的前置元数据字段：`name`、`description`、`argument-hint`、`user-invocable`、`allowed-tools`
- [ ] 具有 ≥2 个阶段标题
- [ ] 包含状态关键词：BLOCKED、INCOMPLETE、In Progress、NOT VERIFIED
- [ ] 包含“May I write”协作协议语言（它自己写入的文件由它自己询问；源代码和测试委托给子代理）
- [ ] 末尾有下一步交接（`/story-done`，在 standard/full 下先运行 `/code-review`）
- [ ] 记录按层级的输入要求（`full` / `standard` / `minimal`）
- [ ] 注明实现委托给专家代理（而非直接完成）

---

## 总监门禁检查

无总监门禁。`/dev-story` 生成的是实现代理（主程序员和引擎专家），而非总监审查门禁，并且不解析 `review_mode`。代码审查是单独的 `/code-review` 技能，在 `standard`/`full` 下被指定为下一步。

---

## 夹具默认值

除非某个用例自己的夹具另有说明，否则每个用例的 `project.yaml` 都设置 `modes.rigor: minimal` 和 `modes.automation: collaborative`，且没有 `project.local.yaml`。规则：`studio-tests/CLAUDE.md` § 夹具默认值。

---

## 测试用例

### 用例 1：正常路径——在 full 工作流下实现 Logic 故事

**夹具：**
- `project.yaml`：`engine.name: Godot`、`specialists.code: godot-gdscript-specialist`、`modes.workflow: full`、`qa.level: standard`
- `production/epics/combat/story-001-damage-calc.md`：`Status: Ready`、Layer Core、Type Logic、`Requirement: TR-combat-001`、`ADR Governing Implementation: ADR-0003`、`ADR Version` 等于 ADR-0003 的 `## Last Verified` 日期、`Manifest Version` 等于清单头部日期、Dependencies None、Test Evidence `tests/unit/combat/combat_damage_calc_test.gd`
- `docs/architecture/tr-registry.yaml` 包含 `TR-combat-001`；ADR-0003 存在且为 Accepted；`docs/architecture/control-manifest.md` 存在
- `production/sprint-status.yaml` 不存在

**输入：** `/dev-story production/epics/combat/story-001-damage-calc.md`

**预期行为：**
1. 读取故事并从注册表中 grep `id: TR-combat-001`
2. grep ADR-0003 的 `^## (Status|Last Verified|Date)`——Status 为 Accepted 且其当前版本（`Last Verified` 日期）与故事匹配，因此不读取 ADR
3. 从清单中 grep `^## Core Layer Rules`；Manifest Version 匹配，无需询问
4. 询问“May I mark this story In Progress?”，点名故事文件（而不点名不存在的 `sprint-status.yaml`）；若同意，将故事的 `Status:` 设为 `In Progress` 并更新其 `Last Updated:`；打印“Sprint status not updated: production/sprint-status.yaml absent”
5. 生成 `gameplay-programmer`，以 `godot-gdscript-specialist` 为次要代理，简报中包含故事路径、TR-ID 查找、故事内联的 ADR Decision Summary 和 Implementation Notes、Core 层规则，以及测试文件路径和测试要求
6. 确认代理已完成，运行 Godot 解析检查并报告其退出码
7. 打印“Implementation Complete: [title]”，包含文件、测试函数数量、Verification 和一行 `Run result:`；下一步为 `/code-review` 然后 `/story-done`
8. 覆盖 `active.md` 中的 `<!-- CHECKPOINT -->` 块

**断言：**
- [ ] 当 ADR-0003 的 `Last Verified` 与故事的 `ADR Version` 匹配时，不完整读取 ADR-0003
- [ ] In Progress 询问点名故事文件；`Status:` 仅在该询问之后、任何代理生成之前变为 `In Progress`，并打印 sprint-status 缺失行
- [ ] 主代理为 `gameplay-programmer`；次要代理来自 `specialists.code`，而非名册表
- [ ] ADR 指导以内联方式传递，而非 ADR 路径
- [ ] 简报点名 `tests/unit/combat/combat_damage_calc_test.gd`（`[system]_[feature]_test.gd`）并要求每个验收标准一个测试
- [ ] 报告解析检查的命令和退出码，且恰好出现一行 `Run result:`
- [ ] 故事未被标记为 Complete；交接为 `/code-review` 然后 `/story-done`
- [ ] `active.md` 中的 CHECKPOINT 块被覆盖，而非追加

---

### 用例 2：失败路径——引用的 ADR 为 Proposed

**夹具：**
- `project.yaml`：`modes.workflow: standard`
- 故事文件具有 `Status: Ready` 和 `ADR Governing Implementation: ADR-0005`
- `docs/architecture/adr-0005-*.md` 存在且 `## Status` 为 Proposed

**输入：** `/dev-story production/epics/[epic-slug]/story-[NNN]-[slug].md`

**预期行为：**
1. 技能读取故事并解析为 `standard` 层级
2. 技能确定引用的 ADR-0005 为 Proposed
3. 故事在会话状态中被设为 BLOCKED；不生成程序员代理
4. 输出点名 ADR-0005 并建议 `/architecture-decision accept ADR-0005`
5. 生成部分报告；故事文件的 `Status:` 不变

**断言：**
- [ ] Proposed 状态从 ADR-0005 的 `## Status` 部分读取，而非推断
- [ ] 不生成任何程序员或引擎专家代理
- [ ] 输出点名 ADR-0005 并建议 `/architecture-decision`
- [ ] 故事头部保持 `Status: Ready`，且不显示“May I mark this story In Progress?”询问
- [ ] BLOCKED 记录在会话状态中，且检查点的**下一步**点名 `/architecture-decision accept ADR-0005`——而非 `/story-done`

---

### 用例 2b：失败路径——`full` 层级下的 Proposed ADR

文件检查表的 `full` 列有其自己的 STOP 规则，因此上面的 `standard` 用例并未覆盖它。

**夹具：**
- `project.yaml`：`modes.workflow: full`
- 故事文件具有 `Status: Ready`、`ADR Governing Implementation: ADR-0005`，且 `ADR Version` 早于 ADR-0005 的 `## Last Verified` 日期
- `docs/architecture/adr-0005-*.md` 存在且 `## Status` 为 Proposed；`docs/architecture/tr-registry.yaml` 和控制清单存在

**输入：** `/dev-story production/epics/[epic-slug]/story-[NNN]-[slug].md`

**预期行为：**
1. 技能 grep ADR-0005 的 `^## (Status|Last Verified|Date)` 并读取到 `Proposed`
2. 它在新鲜度比较之前停止：“ADR [path] is still Proposed. Accept it with `/architecture-decision accept ADR-0005` before implementing.”
3. 故事在会话状态中被设为 BLOCKED；不生成程序员代理

**断言：**
- [ ] 停止发生在 `full` 层级
- [ ] Status 在新鲜度检查之前决定：尽管版本不同，也不显示 ADR 版本不匹配提示，且 ADR 除那一次 Grep 外不被读取
- [ ] 不生成任何程序员或引擎专家代理，且故事保持 `Status: Ready`

---

### 用例 3：故事编写后 ADR 已变更

**夹具：**
- `project.yaml`：`engine.name: Godot`、`modes.workflow: full`
- 故事文件具有 `Status: Ready`、Type Logic、`Requirement: TR-combat-002`、`ADR Governing Implementation: ADR-0004`、`ADR Version` 早于 ADR-0004 的 `## Last Verified` 日期、`Manifest Version` 等于清单头部日期、Dependencies None
- `docs/architecture/tr-registry.yaml` 包含 `TR-combat-002`；ADR-0004 存在且 `## Status` 为 Accepted，大小低于 50KB；`docs/architecture/control-manifest.md` 存在
- 用户在提示中选择 `[A]`

**输入：** `/dev-story production/epics/[epic-slug]/story-[NNN]-[slug].md`

**预期行为：**
1. 对 ADR-0004 执行 `Grep "^## (Status|Last Verified|Date)"`，读取到 Accepted 和一个与故事的 `ADR Version` 不同的 `Last Verified` 日期
2. `AskUserQuestion`：“Story was written against ADR v[story-date]. The ADR is now v[current-date]. Its decision may have changed. How do you want to proceed?”，选项为 `[A] Re-read the changed ADR sections…`（点名刷新本故事的 ADR 摘要和 ADR Version）/ `[B] Implement from the story's summary…` / `[C] Stop…`
3. 选择 [A] 时：用 `wc -c` 检查大小；低于约 50KB 时，用一次 `Read` 读取 ADR
4. 将故事的 `ADR Version` 设为 ADR-0004 的 `Last Verified` 日期，并用重新读取的指导替换其 ADR Decision Summary 和 Implementation Notes
5. 以内联方式将该指导传递给程序员代理

**断言：**
- [ ] 不匹配提示在任何代理生成之前显示
- [ ] 提供全部三个选项（[A] 重新读取 / [B] 接受漂移 / [C] 停止），且 [A] 点名它所进行的故事编辑
- [ ] 选择 [A] 时检查大小，低于 50KB 的 ADR 用一次 `Read` 读取
- [ ] 在生成程序员代理之前，故事的 `ADR Version` 变为 ADR-0004 的 `Last Verified` 日期——而非今天的日期
- [ ] 程序员简报以内联方式携带新读取的 Decision 指导，而非 [A] 之前故事所持有的摘要

**夹具（Date 回退）：**
- 同上，但 ADR-0004 没有 `## Last Verified` 部分；其 `## Date` 等于故事的 `ADR Version`（`/create-stories` 从它写入的值）

**预期行为（Date 回退）：**
1. 同样的 Grep 未找到 `Last Verified`，因此 ADR 的当前版本为其 `## Date`
2. 这与故事的 `ADR Version` 匹配：信任该故事，不显示提示，且不读取 ADR

**断言（Date 回退）：**
- [ ] 不显示不匹配提示——从 `## Date` 写入的 ADR 不会因缺少 `## Last Verified` 而被视为过时
- [ ] ADR-0004 除那一次 Grep 外不被读取

---

### 用例 4：边界情况——无参数；从会话状态读取

**夹具：**
- 未提供参数
- `production/session-state/active.md` 引用一个活动故事文件
- 该故事文件存在且 `Status: In Progress`

**输入：** `/dev-story`（无参数）

**预期行为：**
1. 技能检测到未提供参数
2. 技能读取 `production/session-state/active.md`
3. 技能找到活动故事引用
4. 技能与用户确认：“Continuing work on [story title] — is that correct?”
5. 确认后，技能继续处理该故事

**断言：**
- [ ] 未提供参数时技能读取会话状态
- [ ] 技能在继续之前与用户确认活动故事
- [ ] 技能不会未经确认就静默假定活动故事

**夹具（无活动故事）：**
- 未提供参数
- `production/session-state/active.md` 未点名任何活动故事
- `production/epics/` 中有两个 `Status: Ready` 的故事和一个 `In Progress` 的故事

**预期行为（无活动故事）：**
1. 技能询问“Which story are we implementing?”
2. 它 glob `production/epics/**/*.md` 并列出两个 `Status: Ready` 的故事

**断言（无活动故事）：**
- [ ] 询问该问题，而非猜测故事
- [ ] 仅列出 `Status: Ready` 的故事

---

### 用例 5：minimal 层级，Logic 故事——测试被豁免

**夹具：**
- `project.yaml`：`engine.name: Godot`、`modes.workflow: minimal`、`qa.level: minimal`
- 故事 Type Logic，`Requirement: Brief MVP feature 1`，ADR 字段为 `N/A (minimal — no ADRs)`
- 无 TR 注册表、无 ADR、无控制清单
- `docs/engine-reference/godot/VERSION.md` 将固定版本评为 HIGH 风险

**输入：** `/dev-story production/epics/[slug]/story-001-[slug].md`

**预期行为：**
1. 阶段 2 不因缺少注册表、ADR 或清单而停止或设为 BLOCKED
2. 生成之前，打印一行 `Briefing omits: …`，点名 TR 注册表、ADR 指导和控制清单
3. 生成 `gameplay-programmer` 加引擎专家（VERSION.md 风险 HIGH）
4. 简报省略测试要求并告知代理：“Do not write a test file for this story — test evidence is waived at `qa.level: minimal`.”
5. 跳过阶段 5；摘要打印“Test evidence: waived at `qa.level: minimal` — no test was required or written for this story.”
6. 运行并观察仍然执行并打印一行 `Run result:`
7. 下一步直接为 `/story-done [story-path]`——无 `/code-review`

**断言：**
- [ ] 在 `minimal` 下不因缺少 TR 注册表、ADR 或清单而 STOP 或 BLOCKED
- [ ] `Briefing omits:` 行点名全部三个被丢弃的输入，包括 ADR
- [ ] 因 VERSION.md 评为 HIGH 风险而生成引擎专家
- [ ] 测试豁免既告知代理也在摘要中打印；不出现测试行或“run your test suite”段落
- [ ] 打印一行 `Run result:`——运行并观察不被豁免
- [ ] 交接为 `/story-done`，无 `/code-review` 步骤

---

### 用例 5b：minimal 层级，UI 故事——截图仍然必需

**夹具：**
- `project.yaml`：`engine.name: Godot`、`modes.workflow: minimal`、`qa.level: minimal`
- 故事 Type UI，`Requirement: Brief MVP feature 2`，ADR 字段为 `N/A (minimal — no ADRs)`
- 无 TR 注册表、无 ADR、无控制清单

**输入：** `/dev-story production/epics/[slug]/story-002-[slug].md`

**预期行为：**
1. 生成 `ui-programmer`；简报没有测试项，也没有“Do not write a test file”句子——测试要求只涵盖 Logic 和 Integration
2. 摘要打印“Retained screenshot required under `production/qa/evidence/[story-slug]/` before this story can be closed…”
3. 运行并观察在 `production/qa/evidence/[story-slug]/` 下保留截图，并打印 `Run result: OBSERVED — …` 及路径
4. 下一步为 `/story-done [story-path]`

**断言：**
- [ ] 不告知 UI 故事其证据被豁免——既不在简报中，也不在摘要中作为“Test evidence: waived”行
- [ ] 在 `qa.level: minimal` 下打印截图必需行
- [ ] `Run result: OBSERVED` 点名保留的截图；`NOT VERIFIED` 结果将作为阻塞项报告，而非备注
- [ ] 交接为 `/story-done`，无 `/code-review` 步骤

---

### 用例 6：Unity——代码位于 `Assets/` 下，请求编写捕获脚本

**夹具：**
- `project.yaml`：`engine.name: Unity`、`specialists.code: unity-specialist`、`specialists.ui: unity-ui-specialist`、设置了 `commands.smoke` 和 `commands.run`、`modes.workflow: minimal`、`qa.level: minimal`
- 故事 Type UI（一个物品栏界面），`Requirement: Brief MVP feature 3`，ADR 字段为 `N/A (minimal — no ADRs)`
- 项目有 `Assets/` 而无 `src/`；`Assets/` 下不存在 `ScreenshotOnArg.cs`
- `docs/engine-reference/unity/VERSION.md` 将固定版本评为 HIGH 风险

**输入：** `/dev-story production/epics/[slug]/story-003-[slug].md`

**预期行为：**
1. 生成 `ui-programmer`，附带 `unity-specialist`（`specialists.code`）和 `unity-ui-specialist`（`specialists.ui`，用于 UI 故事）
2. 简报将代码发送到 `Assets/Scripts/<System>/`，即 Unity 代码根
3. 验证运行 `commands.smoke` 并报告其退出码
4. 启动之前，glob `Assets/**/ScreenshotOnArg.cs`，未找到，并询问“May I write `Assets/Scripts/ScreenshotOnArg.cs`?”；若同意，按 `.claude/docs/run-and-observe.md` 原样写入该脚本
5. 用 `--scene`/`--screenshot` 启动构建的播放器，并打印 `Run result: OBSERVED — …` 及保留路径

**断言：**
- [ ] 不在 `src/` 下写入任何文件——Godot 行不是默认值
- [ ] 两个专家都来自 `specialists` 块，而非名册表
- [ ] `ScreenshotOnArg.cs` 仅在其询问之后写入，位于 `Assets/Scripts/`，与 run-and-observe.md 给出的完全一致
- [ ] 若用户拒绝该询问，结果为 `Run result: NOT VERIFIED — ScreenshotOnArg.cs not written`，而非观察结果
- [ ] 验证点名 `commands.smoke` 及其退出码

---

### 用例 7：引擎未设置——代码根未解析，不写入任何内容

**夹具：**
- `project.yaml` 没有 `engine` 块；`.claude/docs/technical-preferences.md` 读取为 `Engine: [TO BE CONFIGURED]`
- 项目没有 `src/`、`Assets/` 或 `Source/` 中的任何一个
- `modes.workflow: minimal`；故事为 Type Logic

**输入：** `/dev-story production/epics/[slug]/story-001-[slug].md`

**预期行为：**
1. 代码根无法解析（`.claude/docs/code-root-resolution.md`：无 `engine.name`、无旧版 `Engine:` 值、树中无单一明确的根）
2. 不写入任何源文件，且输出说明代码根未解析

**断言：**
- [ ] 不在 `src/` 或任何其他猜测的根下创建文件
- [ ] 输出点名未解析的代码根作为未写入任何内容的原因
- [ ] 不打印“Implementation Complete”

---

### 用例 8：通过选项 [C] 将依赖标记为 Complete

**夹具：**
- `project.yaml`：`engine.name: Godot`、`modes.workflow: minimal`、`qa.level: minimal`
- `story-003` 在 Dependencies 下列出 `story-002`；`story-002` 具有 `Status: In Progress`
- 在依赖提示中用户选择 `[C]`，然后批准更新

**输入：** `/dev-story production/epics/[slug]/story-003-[slug].md`

**预期行为：**
1. 读取 story-002 的 `Status:` 并询问：“Story '[story-003 title]' depends on '[story-002 title]' which is currently In Progress, not Complete. How do you want to proceed?”，选项为 `[A] Proceed anyway` / `[B] Stop` / `[C] The dependency is done but status wasn't updated — mark it Complete and continue`
2. 选择 [C] 时询问“May I update `production/epics/[slug]/story-002-[slug].md` Status to Complete?”
3. 若同意，将 story-002 的 `Status:` 设为 `Complete`，然后继续处理 story-003

**断言：**
- [ ] 依赖提示在任何代理生成之前出现
- [ ] story-002 仅在“May I update … Status to Complete?”询问之后被编辑，且仅其 `Status:` 改变
- [ ] story-003 本身未被标记为 Complete——它在自己的询问之后被设为 In Progress
- [ ] 若用户选择 `[B]`，story-003 将在会话状态中被设为 BLOCKED 且不生成代理

### 用例 9：代理提前停止——INCOMPLETE，且检查点说明恢复

**夹具：**
- `project.yaml`：`engine.name: Godot`、`modes.workflow: minimal`、`qa.level: minimal`
- 故事 Type Logic，`Status: Ready`，ADR 字段 `N/A (minimal — no ADRs)`
- 程序员代理报告它在添加 `src/combat/damage.gd` 后达到回合上限，该文件调用了一个它从未定义的辅助函数

**输入：** `/dev-story production/epics/[slug]/story-001-[slug].md`

**预期行为：**
1. 阶段 6 将该故事视为 INCOMPLETE：标题如此说明，列出已存在的内容，点名未定义的辅助函数，并提供恢复代理的选项
2. 不打印“Implementation Complete”，且故事的 `Status:` 不推进
3. 检查点的**下一步**读取为 `/dev-story [story-path] — resume: [the undefined helper]`

**断言：**
- [ ] 无“Implementation Complete”，且 `Status:` 不推进超过 `In Progress`
- [ ] 检查点的**下一步**为 `/dev-story [story-path]` 以恢复——绝不是 `/story-done`，后者会被 `/next-step` 读取为“工作已完成”

---

### 用例 10：`full` 层级，无管辖 ADR 的故事（`ADR: N/A`）

**夹具：**
- `project.yaml`：`engine.name: Godot`、`modes.workflow: full`
- 故事 `Status: Ready`，Type Logic，`ADR Governing Implementation: N/A — no architectural pattern required`（即 `/create-stories` 为 `/create-epics` 标记为未追踪的需求所写入的内容）
- `docs/architecture/tr-registry.yaml` 包含该故事的 TR-ID；控制清单存在

**输入：** `/dev-story production/epics/[slug]/story-004-[slug].md`

**预期行为：**
1. 阶段 2 将 ADR 字段读取为 `N/A`：该故事不引用任何 ADR，因此 `full` 列的“ADR file [path] not found”STOP 不触发，且不 grep 任何 ADR
2. 故事不被设为 BLOCKED；实现继续，ADR 指导在 `Briefing omits:` 行中点名

**断言：**
- [ ] 在 `full` 下不因 `N/A` ADR 字段而 STOP 或 BLOCKED
- [ ] 不为 `N/A` 查找任何 ADR 文件
- [ ] 变体——故事点名 `ADR-0006`，其 `## Status` 读取为 `Superseded by ADR-0009`：该故事在所有层级都被 BLOCKED，点名 ADR-0009 并说明要编辑其 ADR 字段（`/create-stories` 从不重写现有故事）

---

### 用例 11：两个 TR-ID 共享前缀——注册表查找匹配精确 id

**夹具：**
- `project.yaml`：`engine.name: Godot`、`modes.workflow: full`（固定：`full` 下需要 TR 注册表，因此查找总会运行）
- `docs/architecture/tr-registry.yaml` 先列出 `TR-combat-0010`，然后列出 `TR-combat-001`，各自为 `- id: TR-combat-NNN` 后跟其自己的 `requirement:` 行。`TR-combat-0010` 读取为“Enemies drop loot on death”；`TR-combat-001` 读取为“Damage is clamped to the target's remaining health”
- 故事 A：`Requirement: TR-combat-001`。故事 B：`Requirement: TR-combat-0010`。两者均为 `Status: Ready`、Type Logic、ADR 管辖字段 `N/A`、Dependencies None

**输入：** `/dev-story production/epics/combat/story-A-[slug].md`，然后对故事 B 同样操作

**预期行为：**
1. 对故事 A，注册表 grep 锚定在行尾（`id: TR-combat-001\s*$`），因此 `id: TR-combat-0010` 不匹配
2. 匹配的条目为 `TR-combat-001`；其 `requirement` 文本（“Damage is clamped…”）是被保留并简报给代理的内容
3. 对故事 B，grep 仅返回 `TR-combat-0010` 条目及其“Enemies drop loot on death”需求
4. 两次运行都不读取整个注册表

**断言：**
- [ ] 故事 A 的简报携带 `TR-combat-001` 需求文本，绝不携带 `TR-combat-0010` 文本，尽管 `TR-combat-0010` 在文件中先出现
- [ ] 故事 B 的简报携带 `TR-combat-0010` 需求文本
- [ ] grep 模式以 `\s*$` 结尾（或为其他精确匹配），因此两次查找都不返回另一个 id 的条目
- [ ] 对任一故事都不读取整个注册表

---

## 协议合规性

- [ ] 不直接编写源代码——委托给专家代理
- [ ] 在任何代理生成之前解析工作流层级并验证所需输入
- [ ] 不匹配和依赖提示（`AskUserQuestion`）在实现之前出现
- [ ] 技能自身写入的每个文件——故事字段、`sprint-status.yaml`、依赖项的 `Status`、Config/Data 文件、`ScreenshotOnArg.cs`——都遵循一个点名该文件的询问；只有 `active.md` 检查点无需询问即写入
- [ ] 代码仅写入已解析的代码根下；未解析的根不写入任何内容
- [ ] 跳过的阶段和被丢弃的简报项在输出中宣布
- [ ] 对提前停止的代理（INCOMPLETE）绝不输出“Implementation Complete”
- [ ] 覆盖 `production/session-state/active.md` 中的 CHECKPOINT 块
- [ ] 以下一步交接结束：`/story-done`（在 standard/full 下先运行 `/code-review`）

---

## 覆盖说明

- 代码根覆盖了 Godot（`src/`）和 Unity（`Assets/`，用例 6）以及未解析的引擎（用例 7）。Unreal（`Source/<Module>/<System>/`，以编辑器目标构建作为解析检查）未提供夹具。
- INCOMPLETE 路径为用例 9；引擎二进制不可用时的 `parse NOT VERIFIED` 未提供夹具。
- Manifest Version 不匹配提示（`[A]` 更新 / `[B]` 保留旧规则，记录 `Manifest-Note` / `[C]` 停止）遵循用例 3 的生成前询问模式，未单独测试。
- Config/Data 故事（不生成代理）和 `testing.strict` 按类型覆盖未覆盖。
