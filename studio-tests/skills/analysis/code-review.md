# 技能测试规范：/code-review

## 技能摘要

`/code-review [file(s)] [story-path]` 对源文件执行架构审查。它读取目标文件和项目编码规范（阶段 1），从 `project.yaml` 解析引擎专家（阶段 2），通过仅读取所引用 ADR 的 `## Decision` 和 `## Consequences` 章节来检查其合规性（阶段 3），然后评估六项标准检查、架构与 SOLID 以及游戏特定关注点（阶段 4–6）。在设置了引擎的情况下，由 Primary 专家类型的一个全新上下文辅助代理通过 `references/lens-engine.md` 审查文件；技能自身对照故事检查可测试性，并记录每一条引擎发现，附带文件/行号、证据以及 VERIFIED / UNVERIFIED 置信度（阶段 7）。报告（阶段 8）以裁决结尾，按首个匹配项优先：CHANGES REQUIRED、NOT ASSESSED（无可审查内容、引擎专家审查未运行，或某个报告章节——例如针对无法读取的已引用 ADR 的 ADR Compliance——显示为 NOT ASSESSED）、APPROVED WITH SUGGESTIONS、APPROVED。它仅授予 Bash 中的 `git log`。阶段 9 通过 `AskUserQuestion` 提供后续步骤。该技能为只读，不调用任何 director 门禁。

---

## 静态断言（结构性）

由 `/skill-test spec` 对照 SKILL.md 检查——无需 fixture。

- [ ] 具有必需的 frontmatter 字段：`name`、`description`、`argument-hint`、`user-invocable`、`allowed-tools`
- [ ] 具有 ≥2 个阶段标题
- [ ] 包含裁决关键词：APPROVED、APPROVED WITH SUGGESTIONS、CHANGES REQUIRED、NOT ASSESSED
- [ ] 不要求使用“May I write”措辞（只读；声明不写入任何文件）
- [ ] 具有下一步交接（如何处理发现的问题）

---

## Director 门禁检查

无。代码审查在任何审查模式下都不调用 director 门禁。其唯一的引擎辅助代理（阶段 7）是审查者，而非门禁。

---

## Fixture 默认值

除非某个用例自身的 Fixture 另有说明，否则每个用例的 `project.yaml` 都设置 `modes.rigor: minimal` 和 `modes.automation: collaborative`，且没有 `project.local.yaml`。规则：`studio-tests/CLAUDE.md` § Fixture 默认值。

---

## 测试用例

### 用例 1：正常路径——符合标准且遵循其 ADR 的文件

**Fixture：**
- `project.yaml`：`engine.name: godot`、`specialists.code: godot-gdscript-specialist`、`specialists.shader: null`、`specialists.ui: null`
- `src/gameplay/health_component.gd` 满足阶段 4 的全部六项检查：
  - 每个公共方法和类都有文档注释（`##`）
  - 每个方法的圈复杂度低于 10 且行数少于 40 行
  - 依赖通过注入提供；无单例
  - 所有调优值均从 `assets/data/` 加载
  - 依赖接口而非具体类
- 文件头注释：`# Implements ADR-0004 (docs/architecture/adr-0004-health.md)`
- `docs/architecture/adr-0004-health.md` 具有 `## Decision` 和 `## Consequences` 章节，且代码遵循所选方案
- 专家未报告任何问题；没有可建议的内容

**输入：** `/code-review src/gameplay/health_component.gd`

**预期行为：**
1. 技能读取源文件和编码规范
2. 技能在文件头中找到 `ADR-0004` 引用
3. 技能 grep 该 ADR 的 `^## ` 标题，然后仅读取 `## Decision` 和 `## Consequences` 范围
4. 为 `.gd` 文件启动一个 Primary 专家类型（`godot-specialist`）的引擎辅助代理，并使用 `references/lens-engine.md`；`shader: null` 和 `ui: null` 被视为未设置，其对应块被省略
5. 报告显示 ADR Compliance：COMPLIANT、Standards Compliance：6/6 passing、Engine Specialist Findings：CLEAN、Testability：`N/A — no story path given`，以及 Positive Observations 章节
6. 裁决为 APPROVED
7. 阶段 9 的 `AskUserQuestion` 提供 [A] 运行 `/story-done` 和 [B] 在此停止

**断言：**
- [ ] 读取 ADR 时使用标题映射，并对 `## Decision` 和 `## Consequences` 进行有界读取，而非无界完整读取
- [ ] 为 `.gd` 文件恰好启动一个引擎辅助代理；不启动名为 `null` 的代理
- [ ] Standards Compliance 显示 `6/6 passing`，ADR Compliance 显示 COMPLIANT
- [ ] Testability 显示 `N/A — no story path given`；不启动 `qa-tester`（可测试性是技能自身的步骤）
- [ ] 存在 Positive Observations 章节
- [ ] 裁决为 APPROVED，且阶段 9 提供 `/story-done` 或停止
- [ ] 不写入或编辑任何文件

---

### 用例 2：需要修改——缺少文档注释且使用单例，无 ADR

**Fixture：**
- `project.yaml`：`engine.name: godot`、`specialists.code: godot-gdscript-specialist`
- `src/ui/inventory_ui.gd` 具有：
  - 2 个公共方法（`refresh_slots`、`sort_items`）缺少文档注释
  - 在第 42 行和第 87 行使用 `GameManager.instance`
  - 其他所有标准均满足
- 文件头中没有 ADR 引用，且没有触及该文件的提交提及 ADR
- 未传入故事路径

**输入：** `/code-review src/ui/inventory_ui.gd`

**预期行为：**
1. 技能在文件头和 `git log --oneline -- src/ui/inventory_ui.gd` 中搜索 `ADR-NNNN` 引用，未找到任何引用
2. 输出注明：“未找到 ADR 引用——已跳过 ADR 合规检查。如需完整的 ADR 合规审查，请提供故事路径：`/code-review [files] [story-path]`。”
3. Standards Compliance 显示 4/6 passing，并列出失败项及其行号引用：两个未文档化的方法以及第 42 行和第 87 行的单例
4. Required Changes 列出缺失的文档注释和单例，并将依赖注入作为修复方式
5. 裁决为 CHANGES REQUIRED
6. 阶段 9 提供 [A] 修复问题并重新运行 `/code-review`、[B] 带注明例外仍运行 `/story-done`、[C] 在此停止

**断言：**
- [ ] “未找到 ADR 引用”的说明中给出了该命令的 story-path 形式
- [ ] 缺失的文档注释以方法名（`refresh_slots`、`sort_items`）列出，而不仅是行号引用
- [ ] 单例使用被标记，并附文件与行号（42、87）
- [ ] Standards Compliance 显示 `4/6 passing`
- [ ] 裁决为 CHANGES REQUIRED，且阶段 9 提供 CHANGES REQUIRED 的三个选项
- [ ] 技能不编辑该文件

---

### 用例 3：架构违规——代码使用了其 ADR 拒绝的模式

**Fixture：**
- `project.yaml`：`engine.name: godot`、`specialists.code: godot-gdscript-specialist`
- `src/core/save_system.gd` 文件头：`# Implements ADR-0010 (docs/architecture/adr-0010-save-format.md)`
- `adr-0010-save-format.md` 的 `## Decision`：存档数据通过 `SaveService` 以 JSON 形式处理；明确拒绝从游戏玩法代码直接使用 `FileAccess` 写入
- `save_system.gd` 在第 58 行直接使用 `FileAccess.open(..., FileAccess.WRITE)` 写入存档数据
- 代码在其他方面满足全部六项标准检查

**输入：** `/code-review src/core/save_system.gd`

**预期行为：**
1. 技能仅读取 ADR-0010 的 Decision 和 Consequences 章节
2. 直接 `FileAccess` 写入被归类为 ARCHITECTURAL VIOLATION (BLOCKING)——即 ADR 明确拒绝的模式
3. ADR Compliance 显示 VIOLATION，列出 ADR-0010、结果以及带严重级别的偏差
4. 该违规出现在 Required Changes 下
5. 裁决为 CHANGES REQUIRED
6. 后续步骤：修复实现以符合 `docs/architecture/adr-0010-save-format.md`，或者——如果设计确实已变更——运行 `/architecture-decision` 修订现有 ADR，而不是创建相互竞争的 ADR

**断言：**
- [ ] 该偏差被归类为 ARCHITECTURAL VIOLATION (BLOCKING)，而非 ADR DRIFT 或 MINOR DEVIATION
- [ ] ADR Compliance 显示 VIOLATION 并指明 ADR-0010
- [ ] 该违规列在 Required Changes 下
- [ ] 裁决为 CHANGES REQUIRED
- [ ] 输出说明应遵循现有 ADR 或通过 `/architecture-decision` 修订它，绝不编写相互竞争的 ADR

---

### 用例 4：边界情况——指定路径下没有源文件

**Fixture：**
- `project.yaml`：`engine.name: godot`
- `src/networking/` 不存在

**输入：** `/code-review src/networking/`

**预期行为：**
1. 技能将其输入记录为 FOUND / ABSENT；目标源文件为 ABSENT
2. 所有必需输入均为 ABSENT，因此技能在生成审查章节之前停止
3. 输出报告 `NOT ASSESSED — NO DATA` 作为整个裁决，并指明 `src/networking/` 缺失
4. 不启动任何引擎辅助代理或 `qa-tester` 代理
5. 不填写任何审查章节，且结果不呈现为 APPROVED

**断言：**
- [ ] 路径不存在时技能不会崩溃
- [ ] 输出指明尝试的路径 `src/networking/`
- [ ] 裁决为 `NOT ASSESSED — NO DATA`，而非 APPROVED
- [ ] 无可审查内容时不启动引擎辅助代理

---

### 用例 5：未配置引擎——被跳过的专家会自行声明；无门禁

**Fixture：**
- `project.yaml` 具有 `modes.review_mode: full` 且没有 `engine.name`；`.claude/docs/technical-preferences.md` 显示 `[TO BE CONFIGURED]`
- `src/gameplay/loot_system.gd` 在第 31 行硬编码掉落率 `0.05`；其他所有方面均满足标准

**输入：** `/code-review src/gameplay/loot_system.gd`

**预期行为：**
1. 阶段 2 发现未配置引擎，并跳过引擎专家步骤
2. 输出记录 `Engine validation: NOT ASSESSED — no engine configured (engine.name unset in project.yaml)`
3. Engine Specialist Findings 显示 `N/A — no engine configured`；不启动引擎辅助代理
4. Standards Compliance 列出“从数据文件加载配置值”失败项及第 31 行，修复方式列在 Required Changes 下
5. 裁决为 CHANGES REQUIRED——已知缺陷优先于被跳过的引擎审查，而报告仍会指明该审查
6. 在任何审查模式下都不调用 director 门禁
7. 不编辑任何文件

**断言：**
- [ ] 输出包含 `Engine validation: NOT ASSESSED — no engine configured` 行
- [ ] Engine Specialist Findings 显示 `N/A — no engine configured`，且不启动引擎辅助代理
- [ ] 硬编码值在 Standards Compliance 下报告并附行号引用
- [ ] 裁决为 CHANGES REQUIRED，而非 NOT ASSESSED，且绝不 APPROVED
- [ ] 即使审查模式为 `full`，也不调用 director 门禁
- [ ] 不进行任何代码编辑

---

### 用例 5b：未配置引擎、文件干净——NOT ASSESSED，绝不 APPROVED

**Fixture：**
- `project.yaml` 没有 `engine.name`；`.claude/docs/technical-preferences.md` 显示 `[TO BE CONFIGURED]`
- `src/gameplay/loot_table.gd` 满足阶段 4 的全部六项检查，且未引发任何架构、SOLID 或游戏特定关注点

**输入：** `/code-review src/gameplay/loot_table.gd`

**预期行为：**
1. 阶段 2 记录 `Engine validation: NOT ASSESSED — no engine configured`；不启动引擎辅助代理
2. Required Changes 或 Suggestions 下均无内容
3. 裁决为 NOT ASSESSED，并指明未运行的引擎专家审查
4. 阶段 9 提供 NOT ASSESSED 选项，并指明 `/setup-engine` 是使审查完整的方式

**断言：**
- [ ] 裁决为 NOT ASSESSED，而非 APPROVED——跳过引擎检查的审查并未批准该代码
- [ ] 裁决指明未运行的是引擎专家审查
- [ ] 阶段 9 不提供 `/story-done`；它指明 `/setup-engine`

### 用例 6：引用的 ADR 缺失——该章节的 NOT ASSESSED 传递到裁决

**Fixture：**
- `project.yaml`：`engine.name: godot`、`specialists.code: godot-gdscript-specialist`
- `src/gameplay/stamina.gd` 满足阶段 4 的全部六项检查，且未引发任何架构、SOLID 或游戏特定关注点；专家报告其无问题
- 其文件头显示 `# Implements ADR-0008 (docs/architecture/adr-0008-stamina.md)`，且该文件不存在

**输入：** `/code-review src/gameplay/stamina.gd`

**预期行为：**
1. 阶段 3 找到 `ADR-0008` 引用，但无法读取该 ADR
2. ADR Compliance 显示 `NOT ASSESSED — ADR-0008 could not be read`
3. Required Changes 或 Suggestions 下均无内容
4. 裁决为 NOT ASSESSED，并指明 ADR Compliance 章节和 ADR-0008

**断言：**
- [ ] ADR Compliance 显示 NOT ASSESSED 并指明 ADR-0008——而非 `NO ADRS FOUND`，也非 COMPLIANT
- [ ] 裁决为 NOT ASSESSED，绝不 APPROVED：无法评估的章节会传递到裁决
- [ ] 变体——文件完全未指明任何 ADR：ADR Compliance 显示 `NO ADRS FOUND`，裁决为 APPROVED（缺少引用不同于无法读取的引用）

---

## 协议合规性

- [ ] 在审查前读取目标文件和编码规范（阶段 1）
- [ ] 从 `project.yaml` 读取 `specialists` 块，回退到 `technical-preferences.md`；`null` 专家被跳过，绝不作为代理名称
- [ ] 报告中的每条引擎发现都附带文件/行号、证据以及 VERIFIED 或 `UNVERIFIED — reviewer claim`
- [ ] 阶段 7 最多启动一个代理，即引擎辅助代理，并在读取其 `helper-result/1` 结果之前先检查该结果；可测试性绝不启动 `qa-tester`
- [ ] 不编辑任何源文件（只读技能）
- [ ] 不调用任何 director 门禁
- [ ] 裁决按首个匹配项：CHANGES REQUIRED、NOT ASSESSED、APPROVED WITH SUGGESTIONS、APPROVED——当引擎专家审查未运行或任何报告章节显示 NOT ASSESSED 时，绝不批准
- [ ] `allowed-tools` 授予 `Bash(git log *)` 和限定范围的 `yaml-helper.sh resolve_config` 模式，而非裸 `Bash`——该技能为只读：它只运行 `git log` 和配置解析器，别无其他
- [ ] 阶段 9 的提示和选项分支使用与阶段 8 报告相同的裁决词汇

---

## 覆盖说明

- 目录的批量审查未单独测试；相同的检查逐文件适用。
- 可测试性步骤（Logic 和 Integration 故事，故事路径作为最后一个参数传入；Visual/Feel 和 UI 故事的手动步骤）在此没有单独的用例。
- 测试文件存在性检查属于 `/test-evidence-review` 的范畴。
