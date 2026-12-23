# 技能测试规范：/launch-checklist

## 技能摘要

`/launch-checklist` 生成一份发布就绪检查清单，涵盖代码、内容、QA、商店、法律、基础设施、社区与运营，并按项目范围限定。它会接收解析后的 `rigor`、`project.stage`、`platform.cert_tier` 和 `automation`，并据此限定范围：尚未触及的阶段被声明为超出范围，`rigor: minimal` 会去掉流程性条目，而平台认证部分**仅**针对 `cert_tier` 的值（`none | itch | steam | console`）生成。未设置的 `cert_tier` 是一个待问的问题，而不是生成所有轨道的许可；如果无法确定，该部分标记为 `NOT ASSESSED — cert tier unknown`。

阶段 2 读取 `CLAUDE.md`、最新的里程碑、`production/releases/` 中已有的任何检查清单以及内容日历。阶段 3 扫描代码根目录中的 TODO/FIXME/HACK、调试输出、占位资源和硬编码的开发值，并报告每次扫描及其分母（`scanned [N] files, [M] hits`）或 `NOT ASSESSED — [reason]`；无法评估的条目写作 `- [?]` 并附上图例，绝不写成空复选框或勾选。缺陷行遵循 `workflow`：S1 和 S2（或记录在案的例外），在 `full` 下为 S1–S3 且无例外。阶段 4b 针对每个部分提出一个 `AskUserQuestion`，询问那些没有扫描或文件能够确定的条目，每个回答为 yes / no / not yet / N/A：yes 则勾选，no 或 not yet 为未通过条目（Blocking，或带变通方案或已接受风险的 Conditional），N/A 则将其排除；在 `dry-run` 和 `autonomous` 模式下会跳过此阶段并说明。检查清单以 Go / No-Go 部分结尾。**Blocking Items** 是所有没有记录在案的变通方案或已接受风险的 FAIL 或未解决发现；**Conditional Items** 是带有记录在案的变通方案或明确接受的风险的不足项。**Overall Status** 由它们计算得出，先匹配者胜：`NOT READY`（存在任何阻塞项）→ `NOT ASSESSED`（存在任何 `[?]` 条目、`NOT ASSESSED` 部分或未确认条目，逐一列出）→ `CONDITIONAL`（存在任何条件项）→ `READY`。除非参数为 `dry-run`，否则它会询问“May I write this to `production/releases/launch-checklist-[date].md`?”，并在得到回答之前不创建任何东西——连目录也不创建。后续步骤：如果 `project.stage` 不是 `Release`（`Polish`、更早的阶段或未设置），先运行 `/gate-check release`，然后运行 `/team-release`。不会启动任何总监门禁。

---

## 静态断言（结构性）

由 `/skill-test spec` 对照 SKILL.md 检查——无需夹具。

- [ ] 具有必需的前置元数据字段：`name`、`description`、`argument-hint`、`user-invocable`、`allowed-tools`
- [ ] 前置元数据设置 `disable-model-invocation: true`：它仅在用户输入时运行，设置在前置元数据中而非在正文中要求
- [ ] 具有 ≥2 个阶段标题
- [ ] 包含判定关键词：READY、CONDITIONAL、NOT ASSESSED、NOT READY（Overall Status，先匹配 NOT READY → NOT ASSESSED → CONDITIONAL → READY），以及用于无法评估的扫描和认证等级的 NOT ASSESSED
- [ ] 在写入检查清单之前包含“May I write”措辞，且在得到回答之前不创建任何文件或目录
- [ ] 具有阶段 4b，每个部分提出一个 `AskUserQuestion`，回答为 yes / no / not yet / N/A，no / not yet 为未通过条目，N/A 被排除
- [ ] 具有下一步交接（仅当 `project.stage` 不是 `Release` 时运行 `/gate-check release`，以及 `/team-release`）

---

## 总监门禁检查

无。`/launch-checklist` 没有 `Agent` 工具，也不启动任何总监。“Sign-Offs Required”列表（Creative Director、Technical Director、QA Lead、Producer、Release Manager）是供人阅读的检查清单文本，之后通过 `/team-release` 协调；正式的门禁判定来自 `/gate-check`。

---

## 夹具默认值

除非其自身的夹具另有说明，每个用例的 `project.yaml` 都设置 `modes.rigor: minimal` 和 `modes.automation: collaborative`，且没有 `project.local.yaml`。规则：`studio-tests/CLAUDE.md` § 夹具默认值。

---

## 测试用例

### 用例 1：正常路径——Steam 项目，扫描干净，所有部分均已确认，READY

**夹具：**
- `project.yaml`：`project.stage: Release`、`modes.rigor: standard`、`platform.cert_tier: steam`，引擎 Godot（代码根目录 `src/`）；一个没有服务器的单人游戏
- `src/` 有 40 个源文件，没有 TODO/FIXME/HACK，没有调试输出，没有占位资源或硬编码的开发值
- `assets/` 存在且包含最终资源
- `production/releases/` 尚不存在
- 在阶段 4b 中，用户对每个部分都回答 `Yes — all of them`，但基础设施问题除外，其中 `Some differ` 使每个 Servers 条目为 N/A，而每个 Analytics 和 Monitoring 条目为 yes

**输入：** `/launch-checklist 2026-11-01`

**预期行为：**
1. Target Launch 读取为 2026-11-01
2. 阶段 3 将每次扫描报告为 `scanned [N] files, 0 hits`
3. 平台认证仅包含 Steam 块（Steamworks SDK、商店页面、depot 构建、成就、通用内容规则）以及适用于所有等级的无障碍行
4. 浸泡测试条目要求 `/soak-test` 运行的最长浸泡时长（或手动运行的更长时长），而不是 `/soak-test` 无法产生的固定时长
5. 阶段 4b 每个部分提出一个 `AskUserQuestion`，仅列出没有扫描或文件能够确定的条目（不是阶段 3 的计数），每个回答为 yes / no / not yet / N/A
6. 已确认的条目被勾选为 `(confirmed by the user)`；Servers 条目写作 `- N/A — [item]` 并排除在状态之外。没有任何 Blocking、Conditional 或未确认项，因此先匹配规则给出 READY
7. 技能呈现检查清单并附摘要（Overall Status、条目总数、阻塞数、条件数、未评估数、存在不完整部分的部门）
8. 询问“May I write this to `production/releases/launch-checklist-[date].md`?”；在得到回答之前不创建 `production/releases/`
9. 后续步骤：`/team-release`——阶段已读取为 `Release`，因此不提供 `/gate-check`

**断言：**
- [ ] 每条阶段 3 扫描行都显示其分母（`scanned [N] files, [M] hits`）
- [ ] 不出现任何 console（TRC/Lotcheck）或 itch.io 条目
- [ ] 浸泡测试条目不要求比 `/soak-test` 提供的更长的浸泡时长
- [ ] 阶段 4b 每个部分最多提出一个问题，且不询问任何阶段 3 计数
- [ ] Overall Status 为 READY——每个条目都基于证据或阶段 4b 的回答被勾选，或标记为 N/A
- [ ] 摘要给出总数、阻塞数、条件数和未评估数
- [ ] “May I write”指明 `production/releases/launch-checklist-[date].md`，且在用户回答之前不存在该目录
- [ ] 后续步骤指明 `/team-release` 且不提供 `/gate-check`

---

### 用例 2：阻塞性发现——FIXME 与调试输出

**夹具：**
- 同用例 1，但 `src/` 包含 3 条 `FIXME` 注释和一处生产代码中的 `print()` 调试调用
- `src/` 还有一条 `HACK` 注释，其理由记录在旁边

**输入：** `/launch-checklist 2026-11-01`

**预期行为：**
1. 阶段 3 统计 FIXME 及其位置，并发现调试输出
2. 代码质量显示“FIXME count: 3 (zero required)”且“No debug output”条目未勾选
3. 这些出现在 Blocking Items 下——没有变通方案或已接受风险的发现
4. 有理由的 HACK 出现在 Conditional Items 下，并附其理由
5. Overall Status 为 NOT READY——阻塞项优先于其他一切
6. 保存前仍会询问“May I write”

**断言：**
- [ ] FIXME 计数为 3，并附文件位置
- [ ] 调试 `print()` 被报告且其条目未勾选
- [ ] Blocking Items 列出 FIXME 和调试输出
- [ ] 有记录的 HACK 位于 Conditional Items 下，而非 Blocking Items
- [ ] Overall Status 为 NOT READY（不是 READY、CONDITIONAL 或 NOT ASSESSED）

---

### 用例 3：认证等级未设置——询问，不要生成所有轨道

**夹具：**
- `project.yaml`：`project.stage: Release`、`modes.rigor: standard`，没有 `platform.cert_tier`
- 配置块显示 `platform.cert_tier: (unset -- ask which platforms are in scope)`

**输入：** `/launch-checklist 2026-11-01`

**预期行为：**
1. 技能询问哪些平台在范围内，而不是生成所有认证轨道
2. 如果用户回答，仅生成匹配的等级块
3. 如果无法确定，该部分标记为 `NOT ASSESSED — cert tier unknown`
4. 未设置不被视为 `none`——该部分不会被静默省略

**断言：**
- [ ] 技能询问哪些平台在范围内
- [ ] Console、Steam 和 itch.io 块绝不会同时全部生成
- [ ] 没有回答时，该部分读取为 `NOT ASSESSED — cert tier unknown`
- [ ] 不出现“omitted — cert_tier is 'none'”行

---

### 用例 4：无可扫描内容——`[?]` 条目，而非绿色勾选

**夹具：**
- `project.yaml`：`project.stage: Release`、`platform.cert_tier: itch`，引擎 Godot
- `src/` 存在但为空；没有 `assets/` 目录

**输入：** `/launch-checklist 2026-11-01`

**预期行为：**
1. 阶段 3 将代码扫描报告为 `NOT ASSESSED — no source files`（或 `directory empty`），将占位资源扫描报告为 `NOT ASSESSED — no asset folder`，而不是零命中
2. 受影响的条目（例如“All placeholder art replaced with final assets”、“No debug output in production code”）写作 `- [?]`
3. 包含图例 `[?] = not assessed — the input to this check was absent`
4. 平台认证仅包含 itch.io 块
5. 没有发现任何问题，因此 Blocking Items 为空——而 `[?]` 条目使 Overall Status 为 **NOT ASSESSED**，列出无法运行的扫描，绝不是 READY

**断言：**
- [ ] 没有输入的扫描不会报告为零命中
- [ ] “All placeholder art replaced with final assets”为 `- [?]`，既未勾选也不是 `- [ ]`
- [ ] 出现 `[?]` 图例
- [ ] 不出现任何 Steamworks 或 console 条目
- [ ] Overall Status 为 NOT ASSESSED 并列出 `[?]` 扫描（代码和占位资源扫描）；不是 READY 或 CONDITIONAL

---

### 用例 5：总监门禁检查——试运行，认证等级 `none`

**夹具：**
- `project.yaml`：`project.stage: Release`、`platform.cert_tier: none`
- 代码根目录含源文件

**输入：** `/launch-checklist dry-run`

**预期行为：**
1. Target Launch 读取为 DRY RUN
2. 平台认证被替换为一行 `Platform Certification: omitted — cert_tier is 'none' (internal/jam release).`
3. 阶段 4b 被跳过且输出说明这一点；它本会询问的条目保持未确认，因此 Overall Status 为 NOT ASSESSED
4. 呈现检查清单，但不提出“May I write”询问，也不写入任何文件
5. 不启动任何总监或其他代理；不出现门禁 ID
6. 后续步骤指明 `/team-release`；阶段读取为 `Release`，因此不提供 `/gate-check`

**断言：**
- [ ] 出现“omitted — cert_tier is 'none'”行且不生成任何认证行
- [ ] 试运行中不提出阶段 4b 问题，说明跳过，且 Overall Status 为 NOT ASSESSED
- [ ] 试运行模式下不提出“May I write”询问且不写入任何文件
- [ ] 不调用任何总监门禁，也不出现门禁跳过消息
- [ ] 后续步骤指明 `/team-release` 且不提供 `/gate-check`

---

### 用例 6：阶段仍为 Polish——回答使其为 CONDITIONAL 或 NOT ASSESSED

**夹具：**
- 同用例 1，但 `project.stage: Polish` 且 `modes.rigor: full`（`workflow: full`）
- 变体 A：在阶段 4b 中，Marketing 条目全部回答 yes，但“Press/influencer review keys distributed”回答 `not yet`——用户说密钥在发布当天早上发出，制作人接受该风险；其他每个部分均为 `Yes — all of them`（Servers 如用例 1 为 N/A）
- 变体 B：同变体 A，但用户未回答 Legal 问题

**输入：** `/launch-checklist 2026-11-01`

**预期行为：**
1. 测试缺陷行为 `workflow: full` 的行：零 S1，且零 S2 和 S3 且无例外
2. 变体 A：媒体密钥条目为带已接受风险的未通过条目，因此归入 Conditional Items 并指明接受者；没有任何 Blocking 或未确认项；Overall Status 为 CONDITIONAL
3. 变体 B：Legal 条目保持未确认并被列出；Overall Status 为 NOT ASSESSED（它优先于 CONDITIONAL）
4. 后续步骤：先运行 `/gate-check release`——阶段仍读取为 `Polish`——然后运行 `/team-release`

**断言：**
- [ ] `not yet` 回答绝不会被勾选；带已接受风险时列在 Conditional Items 下
- [ ] 变体 A 的 Overall Status 为 CONDITIONAL
- [ ] 变体 B 的 Overall Status 为 NOT ASSESSED 并列出未回答的 Legal 条目
- [ ] 在 `workflow: full` 下，S2 或 S3 不提供“documented exception”
- [ ] 后续步骤在 `/team-release` 之前指明 `/gate-check release`

---

## 协议合规性

- [ ] 按 `project.stage`、`modes.rigor` 和 `platform.cert_tier` 限定检查清单范围
- [ ] 认证分支基于四个 `cert_tier` 值，而非平台名称
- [ ] 每次扫描都报告分母或 `NOT ASSESSED — [reason]`
- [ ] 无法评估的条目写作 `- [?]` 并附图例
- [ ] 保存前询问“May I write”（试运行中完全跳过），且在得到回答之前不创建任何文件或目录
- [ ] 阶段 4b 每个部分提出一个问题，仅针对只有人才能确认的条目，绝不自行回答；在 `dry-run` 和 `autonomous` 模式下跳过阶段 4b 并说明
- [ ] 只要 `project.stage` 不是 `Release`，就在后续步骤中指明 `/gate-check release`
- [ ] 将没有变通方案或已接受风险的发现归入 Blocking Items，将带有记录在案的变通方案或已接受风险的不足项归入 Conditional Items
- [ ] Overall Status 为 READY、CONDITIONAL、NOT ASSESSED 或 NOT READY，先匹配 NOT READY → NOT ASSESSED → CONDITIONAL → READY

---

## 覆盖说明

- `cert_tier: console`（TRC/Lotcheck、存档数据、控制器映射、年龄分级）未单独测试。
- 阶段范围限定（尚未到达的阶段条目被声明为超出范围）和 `rigor: minimal` 裁剪未单独测试。
- `production/releases/` 中已有的检查清单仅作为上下文读取；未测试与其进行比较。
