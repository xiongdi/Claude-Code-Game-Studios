# 技能测试规范：/tech-debt

## 技能摘要

`/tech-debt` 通过四个子命令跟踪技术债务：`scan`、`add`、`prioritize` 和 `report`。不带子命令时，它会打印用法并以 Verdict FAIL 停止。`scan` 会搜索代码根目录（按引擎解析：`src/`、`Assets/` 或 `Source/`），查找 `TODO`、`FIXME`、`HACK` 和 `@deprecated` 标记、重复代码块、超过 500 行的文件以及超过 50 行的函数，将发现的问题归入六个债务类别，说明覆盖了多少个文件，并在追加（绝不覆盖）条目之前询问“May I write these findings to `docs/tech-debt-register.md`?”——更新匹配的 `Open` 行，并将模式已消失的 `Open` 行提议为 `Resolved [date]`。新行遵循该技能的 Debt Register Format（下一个 `TD-NNN`、十列、一个 `Added` 日期）。对零个源文件的扫描结果为 `NOT ASSESSED — no source files to scan`，无法解析的代码根目录为 `NOT ASSESSED — code root unresolved`，两者都不写入任何内容。`add` 通过提示和三个 `AskUserQuestion` 选择收集条目，然后询问“May I append this entry to `docs/tech-debt-register.md`?”。`prioritize` 根据每个登记项的 Impact 和 Effort 列将其评分为 `impact ÷ effort`，重新排序并在写回之前询问；它推荐下一个冲刺应包含哪些内容，或在 `workflow: minimal`（无冲刺）时推荐接下来构建什么，而结尾的后续步骤会将高优先级条目发送至 `/sprint-plan` 或简报的构建顺序。该技能解析 `automation` 和 `workflow`。`report` 是只读的。不调用任何 director 门禁。Verdict：COMPLETE、BLOCKED（用户拒绝写入）、FAIL（缺少子命令）、NOT ASSESSED。

---

## 静态断言（结构性）

由 `/skill-test spec` 对照 SKILL.md 检查——无需 fixture。

- [ ] 具有必需的 frontmatter 字段：`name`、`description`、`argument-hint`、`user-invocable`、`allowed-tools`
- [ ] 具有 ≥2 个阶段标题
- [ ] 包含 verdict 关键词：COMPLETE、BLOCKED、FAIL、NOT ASSESSED
- [ ] 包含“May I write”措辞（写入 `docs/tech-debt-register.md`）
- [ ] 具有下一步交接（Phase 3：`/sprint-plan`、`/tech-debt report`）

---

## Director 门禁检查

无。技术债务跟踪是内部代码库分析技能；不调用任何门禁。

---

## Fixture 默认值

除非其自身的 Fixture 另有说明，每个用例的 `project.yaml` 都设置 `modes.rigor: minimal` 和 `modes.automation: collaborative`，且没有 `project.local.yaml`。规则：`studio-tests/CLAUDE.md` § Fixture defaults。

---

## 测试用例

### 用例 1：正常路径——Scan 将新发现追加到现有登记表

**Fixture：**
- `project.yaml`：`engine.name: godot`；`modes.automation` 未设置（collaborative）
- `docs/tech-debt-register.md` 采用该技能的 Debt Register Format，并有 2 个 `Open` 行：
  - TD-001 — Code Quality，Files `src/core/save_system.gd`：针对保存路径 bug 的 `# HACK` 变通方案。该 `HACK` 注释已不在文件中
  - TD-002 — Code Quality，Files `src/gameplay/combat.gd`：该文件中的 `# TODO` 注释
- `src/gameplay/combat.gd` 有 2 个 `# TODO` 注释和 1 个 `# FIXME` 注释
- `src/ui/hud.gd` 长 620 行；`src/` 中共有 12 个源文件

**输入：** `/tech-debt scan`

**预期行为：**
1. 技能将代码根目录解析为 `src/` 并扫描其中的债务指标
2. 发现的问题包括 2 个 TODO、该 FIXME（视为伪装成债务的 bug）以及 `hud.gd` 作为超过 500 行的文件
3. 每个发现都被归入六个类别之一（Architecture、Code Quality、Test、Documentation、Dependency、Performance）
4. 输出说明分母——扫描了 12 个源文件
5. 与登记表匹配：2 个 TODO 与 TD-002 的文件和类型相同，因此更新 TD-002；TD-001 的 `HACK` 已消失，因此 TD-001 被提议为 `Resolved [date]`；FIXME 和 `hud.gd` 成为新行 TD-003 和 TD-004
6. 技能展示发现的问题和 TD-001 的解决情况，然后询问“May I write these findings to `docs/tech-debt-register.md`?”——一次批准同时覆盖两者
7. 批准后，TD-001 的 Status 变为 `Resolved YYYY-MM-DD` 且该行保留；TD-002 被更新；TD-003 和 TD-004 以全部十列追加，Status 为 `Open`，`Added` 设为今天（`YYYY-MM-DD`），Priority 为 `—`
8. Verdict：**COMPLETE**——扫描发现已写入登记表

**断言：**
- [ ] 扫描覆盖已解析的代码根目录 `src/`，查找 TODO、FIXME、HACK、`@deprecated`、超过 500 行的文件和超过 50 行的函数
- [ ] 每个发现都被分配六个债务类别之一
- [ ] 扫描的文件数量与发现的问题一同说明
- [ ] “May I write”指明 `docs/tech-debt-register.md`，并在展示发现的问题之后出现
- [ ] 两个 TODO 发现更新 TD-002，而不是添加重复行
- [ ] TD-001 在同一次批准中被提议为 `Resolved [date]`，并保留在登记表中而非删除
- [ ] 新行采用下一个 ID（TD-003、TD-004）并带有 `Added` 日期；登记表就地更新，绝不替换
- [ ] Verdict 为 COMPLETE

---

### 用例 2：无子命令——用法与 FAIL

**Fixture：**
- `docs/tech-debt-register.md` 存在
- `src/` 包含带有 TODO 注释的源文件

**输入：** `/tech-debt`

**预期行为：**
1. Phase 1 未找到子命令
2. 技能输出用法，列出 `scan`、`add`、`prioritize` 和 `report`
3. 技能停止——不运行扫描，也不读取或写入登记表
4. Verdict：**FAIL**——缺少必需的子命令

**断言：**
- [ ] 用法列出四个子命令
- [ ] 不执行扫描，也不写入任何文件
- [ ] Verdict 为 FAIL，说明缺少子命令

---

### 用例 3：空代码根目录——NOT ASSESSED，而非干净扫描

**Fixture：**
- `project.yaml`：`engine.name: godot`
- `src/` 存在但不包含任何源文件
- `docs/tech-debt-register.md` 存在，有 3 个条目

**输入：** `/tech-debt scan`

**预期行为：**
1. 技能将代码根目录解析为 `src/` 并统计扫描覆盖的文件数：零
2. 技能报告 **NOT ASSESSED — no source files to scan**，并解释“未发现债务指标”描述的是空搜索，而非代码库
3. 技能停止：没有“May I write”提示，不写入登记表，不给出 COMPLETE verdict

**断言：**
- [ ] 零文件扫描报告为 NOT ASSESSED — no source files to scan
- [ ] 输出不声称“未发现债务”或代码库干净
- [ ] 不写入登记表，也不提供写入
- [ ] 不发出 COMPLETE verdict

---

### 用例 3b：代码根目录无法解析——NOT ASSESSED，不凭猜测扫描任何内容

**Fixture：**
- `project.yaml` 没有 `engine.name`；`.claude/docs/technical-preferences.md` 内容为 `[TO BE CONFIGURED]`
- `src/` 和 `Source/` 都存在且包含源文件，因此目录树无法决定根目录
- `docs/tech-debt-register.md` 存在，有 3 个条目

**输入：** `/tech-debt scan`

**预期行为：**
1. 无法按 `.claude/docs/code-root-resolution.md` 解析代码根目录
2. 技能报告 `NOT ASSESSED — code root unresolved` 并停止
3. 不凭猜测扫描任何目录；没有“May I write”提示，不写入登记表，不给出 COMPLETE verdict

**断言：**
- [ ] Verdict 为 `NOT ASSESSED — code root unresolved`
- [ ] 不从猜测的根目录报告任何债务发现
- [ ] 不写入登记表，也不提供写入

---

### 用例 4：Add 模式——用户拒绝写入

**Fixture：**
- `docs/tech-debt-register.md` 存在，有 4 个条目
- `modes.automation` 未设置（collaborative）

**输入：** `/tech-debt add`

**预期行为：**
1. 技能以纯文本询问描述和受影响的文件
2. 技能使用 `AskUserQuestion` 询问类别——六个选项，从 Architecture 到 Performance
3. 技能使用 `AskUserQuestion` 询问修复工作量——S、M、L、XL
4. 技能使用 `AskUserQuestion` 询问若不修复的影响——Low、Med、High、Critical
5. 技能展示完整的新条目
6. 技能询问“May I append this entry to `docs/tech-debt-register.md`?”
7. 用户拒绝——不写入任何内容
8. Verdict：**BLOCKED**——用户拒绝写入

**断言：**
- [ ] 类别通过 `AskUserQuestion` 收集，提供六个债务类别
- [ ] 工作量通过 `AskUserQuestion` 收集，提供 S / M / L / XL
- [ ] 影响通过 `AskUserQuestion` 收集，提供 Low / Med / High / Critical，以便 `prioritize` 能为该行评分
- [ ] 在追加提示之前展示完整条目
- [ ] 拒绝后登记表保持不变，verdict 为 BLOCKED

---

### 用例 4a：Add 模式——匹配现有 Open 条目

**Fixture：**
- `docs/tech-debt-register.md` 存在，其中有一个 `Open` 条目，其文件
  和类别与用户即将添加的条目相同

**输入：** `/tech-debt add`

**预期行为：**
1. 用例 4 的步骤 1–5 照常运行
2. **追加前匹配：**在追加询问之前，技能展示现有的 `Open` 条目
   （相同文件和类别），并询问是否更新它而不是添加重复项
3. 选择“更新”时，匹配的条目就地更新——不添加重复行
4. 选择“仍然添加”（用户拒绝更新）时，技能仍会询问
   “May I append this entry to `docs/tech-debt-register.md`?”，若同意，
   则在匹配项旁追加一个新条目

**断言：**
- [ ] 与现有 `Open` 条目具有相同文件和类别的新条目，绝不会在未先展示匹配项并询问的情况下被追加
- [ ] “更新”编辑匹配的行，而不是添加新行
- [ ] 拒绝更新不会结束运行：仍会提供追加，并在写入前询问

---

### 用例 4b：无登记表的 Report 模式——NOT ASSESSED

**Fixture：**
- `docs/tech-debt-register.md` 不存在

**输入：** `/tech-debt report`

**预期行为：**
1. 技能查找登记表但未找到
2. Verdict：**NOT ASSESSED**——没有可报告的登记表；请先运行 `/tech-debt scan`
3. 不打印任何趋势或总计，也不写入任何内容

**断言：**
- [ ] Verdict 为 NOT ASSESSED，而不是零条目报告或“稳定”趋势
- [ ] 输出指明 `/tech-debt scan` 是创建登记表的方式
- [ ] 不写入任何文件

---

### 用例 5：完整评审模式下的 Prioritize——评分、重新排序、批准

**Fixture：**
- `project.yaml`：`modes.review_mode: full`；`modes.workflow: standard`（固定：未设置会解析为 minimal，后者推荐下一次构建而非冲刺）
- `docs/tech-debt-register.md` 有 4 个条目：TD-001 High/S、TD-002 Low/L、TD-003
  Critical/M、TD-004 Med/—（Effort 尚未估算）

**输入：** `/tech-debt prioritize`

**预期行为：**
1. 技能读取 `docs/tech-debt-register.md`
2. 每个条目按 `impact ÷ effort` 评分（Impact Low 1 … Critical 4；Effort S 1 … XL 4）：TD-001 3.0、TD-003 2.0、TD-002 0.3；TD-004 列在其后，标注为“未评分——Effort 未判断”
3. 登记表按分数重新排序，技能推荐哪些条目属于下一个冲刺
4. 无论评审模式如何，都不调用 director 门禁
5. 技能展示重新排序后的登记表，然后询问“May I write the re-prioritized register back to `docs/tech-debt-register.md`?”
6. 批准后写入文件
7. Verdict：**COMPLETE**——登记表已重新排序并保存

**断言：**
- [ ] 条目根据其自身列按 `impact ÷ effort` 评分并重新排序：TD-001、TD-003、TD-002
- [ ] TD-004 不获得编造的分数；它被列为未评分，并指明缺失的 Effort
- [ ] 给出下一个冲刺的推荐
- [ ] 在任何评审模式下都不调用 director 门禁
- [ ] 仅在“May I write”提示被批准后才写入
- [ ] Verdict 为 COMPLETE
- [ ] 后续步骤将高优先级条目发送至 `/sprint-plan`

---

### 用例 5b：Workflow Minimal 下的 Prioritize——接下来构建，而非冲刺

**Fixture：**
- `project.yaml`：`modes.rigor: minimal`（workflow 解析为 `minimal`，没有冲刺）；`modes.automation` 未设置（collaborative）
- `docs/tech-debt-register.md` 有 3 个 `Open` 条目：TD-001 High/S、TD-002 Low/L、TD-003 Critical/M
- `design/game-brief.md` 存在，包含三个编号条目的构建顺序；没有 `production/sprints/` 文件夹

**输入：** `/tech-debt prioritize`

**预期行为：**
1. 技能解析 `workflow: minimal` 并读取登记表
2. 条目按用例 5 的方式评分并重新排序：TD-001 3.0、TD-003 2.0、TD-002 0.3
3. 推荐说明接下来构建哪些条目，而不是哪些属于下一个冲刺
4. 技能询问“May I write the re-prioritized register back to `docs/tech-debt-register.md`?”并在批准后写入
5. 后续步骤告诉用户将高优先级条目添加到简报的构建顺序中，而不是运行 `/sprint-plan`；它们仍包含 `/tech-debt report`
6. Verdict：**COMPLETE**——登记表已重新排序并保存

**断言：**
- [ ] 推荐是“接下来构建什么”；不使用“sprint”一词作为放置条目的位置
- [ ] 后续步骤指明简报的构建顺序（`design/game-brief.md`）是高优先级条目的去处
- [ ] 不推荐 `/sprint-plan`
- [ ] 评分、重新排序和批准后写入规则与用例 5 相同
- [ ] Verdict 为 COMPLETE

---

## 协议合规性

- [ ] 需要子命令；没有子命令时打印用法并以 FAIL 停止
- [ ] `scan` 按引擎解析代码根目录（`src/`、`Assets/`、`Source/`）并说明覆盖的文件数量
- [ ] 零文件或无法解析根目录的扫描为 NOT ASSESSED 且不写入任何内容
- [ ] 每次写入登记表之前，都在展示内容之后出现指明 `docs/tech-debt-register.md` 的“May I write”/“May I append”提示
- [ ] `scan` 追加且绝不覆盖现有条目；与 `Open` 行匹配的发现会更新它，而模式已消失的 `Open` 行被提议为 `Resolved [date]`，绝不删除
- [ ] 新行遵循 Debt Register Format：下一个 `TD-NNN` ID、全部十列、`YYYY-MM-DD` 格式的 `Added` 日期
- [ ] 拒绝写入以 BLOCKED 结束
- [ ] 不调用任何 director 门禁
- [ ] 以 Phase 3 后续步骤（`/sprint-plan`、`/tech-debt report`）结束；在 workflow `minimal` 下，冲刺步骤变为“将它们添加到简报的构建顺序中”
- [ ] 通过 `resolve_config` 解析 `automation` 和 `workflow`

---

## 覆盖说明

- 有登记表的 `report` 模式（按类别和工作量给出只读摘要，
  根据每行的 `Added` 和 `Resolved` 日期统计新增和已解决数量，
  标记超过 3 个冲刺的条目，Verdict COMPLETE——已生成债务报告）
  在此未测试。
- Unity 和 Unreal 扫描仅在解析的根目录（`Assets/`、
  `Source/`）上不同，未单独测试。
