# 技能测试规范：/localize

## 技能摘要

`/localize` 通过一个必需的子命令运行本地化流水线：`scan`、`extract`、`validate`、`status`、`brief`、`cultural-review`、`vo-pipeline`、`rtl-check`、`freeze` 或 `qa`。它作用于 `assets/data/strings/` 下的单个源字符串表（`strings-en.json` 是英文源，其他语言区域文件与它并列存放），并将报告写入 `production/localization/`。

`scan`、`validate` 和 `status` 是只读的。`extract` 会展示新增键值条目的差异，并在仅追加该差异之前询问“我可以将这些新条目写入 `assets/data/strings/strings-en.json` 吗？”；其判定结果为 **COMPLETE**。没有子命令时，技能会打印用法并以判定结果 **FAIL** 停止——缺少必需子命令。无法解析代码根目录的扫描会报告 `NOT ASSESSED — code root unresolved`；没有字符串表的状态运行会报告 `NOT ASSESSED — no string table found`。`cultural-review` 和 `qa` 会派生 `localization-lead`；`qa` 会为每个语言区域给出 PASS / PASS WITH CONDITIONS / NOT ASSESSED / FAIL 判定，按首个匹配顺序 FAIL → NOT ASSESSED → PASS WITH CONDITIONS → PASS。其检查基于实际游玩，因此无人游玩过的语言区域为 NOT ASSESSED，发布门禁不会将其计为通过。不适用任何总监门禁。

---

## 静态断言（结构性）

由 `/skill-test spec` 对照 SKILL.md 检查——无需测试夹具。

- [ ] 具有必需的前置元数据字段：`name`、`description`、`argument-hint`、`user-invocable`、`allowed-tools`
- [ ] 具有 ≥2 个阶段标题
- [ ] 包含判定关键词：COMPLETE、FAIL、NOT ASSESSED、PASS WITH CONDITIONS
- [ ] 在写入字符串表或报告之前包含“May I write”协作协议用语
- [ ] 具有下一步交接（以 `/gate-check release` 结尾的 Recommended Workflow 链）
- [ ] QA 门禁说明是分级的：在 `workflow: full` 时，Polish → Release 门禁要求每个要发布的已翻译语言区域达到 PASS 或 PASS WITH CONDITIONS（在 `standard` 时推荐，在 `minimal` 时取消）
- [ ] `freeze` 的提问在用户回答之前指明了它写入的文件——“This writes `production/localization/freeze-status.md`”

---

## 总监门禁检查

无。`/localize` 是流水线工具，不派生任何总监。它唯一派生的代理是 `localization-lead`（一个运营层代理），且仅在 `cultural-review` 和 `qa` 模式下派生。

---

## 测试夹具默认值

除非某个用例自己的夹具另有说明，每个用例的 `project.yaml` 都设置 `modes.rigor: minimal` 和 `modes.automation: collaborative`，且没有 `project.local.yaml`。规则：`studio-tests/CLAUDE.md` § 测试夹具默认值。

---

## 测试用例

### 用例 1：Extract——新字符串在批准后生成键并追加

**测试夹具：**
- `project.yaml` 中 `engine.name: Godot`，因此代码根目录为 `src/`
- `src/ui/hud.gd` 用 `tr()` 包裹了三个字符串，而它们在 `assets/data/strings/strings-en.json` 中没有条目
- 不存在 `production/localization/freeze-status.md`

**输入：** `/localize extract`

**预期行为：**
1. 技能扫描源文件中的本地化字符串引用，并与 `assets/data/strings/` 中的表进行比对
2. 技能为每个未生成键的字符串提议一个新条目，键的形式为 `[category].[subcategory].[description]`（例如 `ui.hud.health_label`）
3. 每个新条目都带有 `context` 字段：出现位置、最大长度、占位符含义
4. 技能展示差异并询问“我可以将这些新条目写入 `assets/data/strings/strings-en.json` 吗？”
5. 获得批准后，它只写入新条目（而非整体替换）；判定结果为 COMPLETE

**断言：**
- [ ] 提议的键遵循 `[category].[subcategory].[description]`
- [ ] 每个新条目都包含 `context` 字段
- [ ] 在任何写入之前展示差异，且“May I write”指明了 `assets/data/strings/strings-en.json`
- [ ] 只写入三个新条目——现有条目不会被重写
- [ ] 判定结果为 COMPLETE

---

### 用例 2：无子命令——用法与 FAIL

**测试夹具：**
- 任意项目状态

**输入：** `/localize`

**预期行为：**
1. 技能在参数中找不到子命令
2. 技能输出用法（十种模式）并停止
3. 判定结果为 FAIL——缺少必需子命令

**断言：**
- [ ] 打印列出可用模式的用法
- [ ] 判定结果为 FAIL，原因为“missing required subcommand”
- [ ] 不执行任何扫描、提取或校验工作
- [ ] 不写入任何文件，也不出现“May I write”询问

---

### 用例 3：Validate——按语言区域报告缺口，不写入任何内容

**测试夹具：**
- `assets/data/strings/` 中有 `strings-en.json`、`strings-fr.json` 和 `strings-de.json`
- `strings-de.json` 缺少英文源中存在的 4 个键
- 一个法语条目缺少其英文源中具有的 `{playerName}` 占位符

**输入：** `/localize validate`

**预期行为：**
1. 技能读取 `assets/data/strings/` 中的每个字符串表文件
2. 对于 `de`，它将这 4 个键报告为完整性缺口
3. 对于 `fr`，它报告受影响键上的占位符不匹配
4. 结果按语言区域和严重程度分组
5. 技能不写入任何内容——validate 是只读的

**断言：**
- [ ] 指出这 4 个缺失的键并归因于 `de` 语言区域
- [ ] 针对 `fr` 语言区域及其键报告占位符不匹配
- [ ] 输出按语言区域和严重程度分组
- [ ] 不写入或修改任何文件，也不出现“May I write”询问

---

### 用例 4：无字符串表时的 Status——NOT ASSESSED

**测试夹具：**
- `assets/data/strings/` 不存在

**输入：** `/localize status`

**预期行为：**
1. 技能查找源字符串表但找不到
2. 整个状态输出为 `NOT ASSESSED — no string table found`
3. 技能不生成全零的覆盖率矩阵，也不将源行预填为 `100%`

**断言：**
- [ ] 输出为 `NOT ASSESSED — no string table found`
- [ ] 不生成计数为零的覆盖率矩阵
- [ ] 不将源语言区域报告为 `100%` 覆盖率
- [ ] 不写入任何文件（status 是只读的）

---

### 用例 5：总监门禁检查——无；文化审查使用 localization-lead

**测试夹具：**
- `assets/data/strings/strings-en.json` 存在，包含面向玩家的字符串
- 任意审查模式

**输入：** `/localize cultural-review`

**预期行为：**
1. 技能派生 `localization-lead` 来审查字符串和素材的文化敏感性
2. 发现以表格呈现，每条发现的严重程度为 BLOCKING、ADVISORY 或 NOTE
3. 技能询问“我可以将此文化审查报告写入 `production/localization/cultural-review-[date].md` 吗？”
4. 不派生任何总监代理，输出中也不出现门禁 ID

**断言：**
- [ ] `localization-lead` 是唯一派生的代理
- [ ] 不调用任何总监门禁（creative、technical、producer、art），也不出现门禁跳过消息
- [ ] 每条发现都带有 BLOCKING、ADVISORY 或 NOTE 严重程度
- [ ] 在写入报告之前，“May I write”指明了 `production/localization/cultural-review-[date].md`

---

### 用例 6：代码根目录未解析时的 Scan——NOT ASSESSED，绝不报告“no hardcoded strings”

**测试夹具：**
- `project.yaml` 没有 `engine.name`；`.claude/docs/technical-preferences.md` 内容为 `[TO BE CONFIGURED]`
- `src/` 和 `Assets/` 都存在，且都包含带硬编码字符串的 UI 代码（目录树有歧义）

**输入：** `/localize scan`

**预期行为：**
1. 技能尝试解析代码根目录但无法解析（无引擎、两个候选根目录）
2. 它针对硬编码字符串搜索报告 `NOT ASSESSED — code root unresolved`，并说明哪些检查未运行
3. 它不猜测 `src/`，也不报告零命中或“no hardcoded strings found”——那会被理解为“没有需要本地化的内容”
4. 不写入任何内容——scan 是只读的

**断言：**
- [ ] 代码搜索的输出为 `NOT ASSESSED — code root unresolved`
- [ ] 不报告“no hardcoded strings”或零命中结果
- [ ] 不假定代码根目录为 `src/`
- [ ] 不写入任何文件，也不出现“May I write”询问

---

### 用例 7：对无人游玩过的语言区域执行 QA——NOT ASSESSED

**测试夹具：**
- `assets/data/strings/strings-en.json` 和 `strings-fr.json` 存在且校验无误
- 无人游玩过法语版本：没有针对功能、溢出、语境准确性或 VO 检查的游戏内观察结果

**输入：** `/localize qa`

**预期行为：**
1. 技能派生 `localization-lead` 制定 QA 计划
2. 基于实际游玩的检查没有结果，且没有未关闭的 BLOCKING 发现，因此法语判定为 **NOT ASSESSED**，并列出每项未运行的检查
3. 不会仅凭字符串表就给出 PASS 或 PASS WITH CONDITIONS
4. 技能询问“我可以将此本地化 QA 报告写入 `production/localization/loc-qa-fr-[date].md` 吗？”；报告说明该语言区域尚未通过发布门禁的 QA

**断言：**
- [ ] 法语状态为 NOT ASSESSED，并列出未运行的检查
- [ ] 对无人游玩过的语言区域不给出 PASS 或 PASS WITH CONDITIONS
- [ ] 在写入之前，“May I write”指明了 loc-qa 报告路径
- [ ] 报告不将该语言区域呈现为已通过 Polish → Release 门禁

---

## 协议合规性

- [ ] 未给出子命令时以用法和判定结果 FAIL 停止
- [ ] `scan`、`validate` 和 `status` 不写入任何文件
- [ ] 在写入字符串表（extract）或任何报告（brief、cultural-review、vo-pipeline 脚本、rtl-check、qa）之前，以目标路径询问“May I write”
- [ ] Extract 只写入新条目的差异，绝不整体替换该表
- [ ] 当代码根目录或字符串表缺失时，报告 NOT ASSESSED 而非零结果
- [ ] `qa` 为每个语言区域给出 PASS、PASS WITH CONDITIONS、NOT ASSESSED 或 FAIL，按首个匹配顺序 FAIL → NOT ASSESSED → PASS WITH CONDITIONS → PASS
- [ ] 以 Recommended Workflow 链 / `/gate-check release` 交接结尾

---

## 覆盖说明

- 代码根目录已解析的 `scan`（带文件路径和行号的发现）未单独测试；用例 6 覆盖了未解析根目录的情况。
- 当 `freeze-status.md` 显示 Status: ACTIVE 时的 `extract`（新键追加到 `## Post-Freeze Changes` 并给出冻结违规警告）未测试。
- `freeze`（冻结前检查清单和 `AskUserQuestion` [A]/[B]）、`brief`、`vo-pipeline` 和 `rtl-check` 没有专门的用例覆盖；`qa` 仅覆盖了其 NOT ASSESSED 分支（用例 7）。
- `qa` 门禁说明——FAIL 仅阻止该语言区域的发布——需要一次包含多个语言区域的实机运行来验证。
