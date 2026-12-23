# 技能测试规范：/release-checklist

## 技能摘要

`/release-checklist [platform: pc|console|mobile|all]` 会构建一份限定于当前项目的发布前检查清单。它会解析 `modes.rigor`、`modes.workflow`、`project.stage` 和 `platform.cert_tier`，读取 `CLAUDE.md` 以及 `production/milestones/` 中的当前里程碑，并从 `production/qa/bugs/` 读取未关闭的缺陷（Severity 和 Status 行）。缺陷条目使用已解析 `workflow` 对应的发布门禁阈值——在 `full` 下，未关闭的 S1、S2 或 S3 即判定失败；在 `standard`/`minimal` 下，仅未关闭的 S1 判定失败（未关闭的 S2/S3 列为风险）——若没有缺陷文件，则显示 `NOT ASSESSED — no bug records`，绝不显示为零。它会扫描代码根目录中的 TODO / FIXME / HACK，并始终说明分母（`scanned [N] source files: …`）；若无法解析出代码根目录，则显示 `NOT ASSESSED — code root unresolved`；若根目录不存在或为空，则显示 `NOT ASSESSED — no source files found to scan`。缺少测试输出时报告为 `Test results: NOT ASSESSED — no test output or CI logs found`。

检查清单包含 Codebase Health、Build Verification、Quality Gates 和 Content Complete 各节，设备区块由参数决定（默认为 `all`），随后是**仅**由 `platform.cert_tier` 决定的认证区块：`none` → 单行 "Certification: omitted — cert_tier is 'none' …"；`itch` → itch.io 行；`steam` → Steamworks 行；`console` → TRC/XR/Lotcheck 行。`cert_tier` 未设置时，意味着询问哪些平台在范围内，或输出 `### Certification: NOT ASSESSED — cert tier unknown`；未设置绝不会被当作 `none`。清单以 Store / Distribution、Launch Readiness 和 `### Go / No-Go: [READY / NOT ASSESSED / NOT READY]` 结尾——按首个匹配项判定：先 NOT READY（存在阻塞项失败），再 NOT ASSESSED（任何章节或条目为 NOT ASSESSED），最后 READY——然后询问 "May I write this to `production/releases/release-checklist-[version].md`?"。不适用任何总监门禁。

---

## 静态断言（结构性）

由 `/skill-test spec` 对照 SKILL.md 检查——无需 fixture。

- [ ] 具有必需的前置元数据字段：`name`、`description`、`argument-hint`、`user-invocable`、`allowed-tools`
- [ ] 具有 ≥2 个阶段标题
- [ ] 包含判定关键词：READY、NOT READY、NOT ASSESSED
- [ ] 在写入检查清单之前包含 "May I write" 措辞
- [ ] 具有下一步交接（正式判定用 `/gate-check`，签核用 `/team-release`）

---

## 总监门禁检查

无。`/release-checklist` 不生成任何 agent（`Agent` 不在其允许工具中）。Sign-offs Required 列表（QA Lead、Technical Director、Producer、Creative Director）是供人使用的检查清单，而非生成的门禁。正式的阶段推进由 `/gate-check` 负责。

---

## Fixture 默认值

除非某个用例自身的 Fixture 另有说明，否则每个用例的 `project.yaml` 都设置 `modes.rigor: minimal` 和 `modes.automation: collaborative`，且没有 `project.local.yaml`。规则：`studio-tests/CLAUDE.md` § Fixture defaults。

---

## 测试用例

### 用例 1：正常路径——Steam 层级的 PC 构建

**Fixture：**
- `platform.cert_tier: steam`；`project.stage: Polish`；`engine.name: Godot`
- `src/` 中有 40 个源文件，包含 3 个 TODO、1 个 FIXME 和 0 个 HACK 注释
- `production/milestones/` 中存有当前里程碑
- `production/qa/bugs/` 中存有 `BUG-0003.md`（S1，`**Status**: Closed`）和 `BUG-0004.md`（S4，`**Status**: Open`）；`modes.rigor` 未设置（`workflow: minimal`）
- 存在 CI 测试输出

**输入：** `/release-checklist pc`

**预期行为：**
1. 技能读取 `CLAUDE.md` 和当前里程碑
2. Codebase Health 说明分母：`scanned 40 source files: 3 TODO, 1 FIXME, 0 HACK`，并列出该 FIXME
3. 输出 PC 设备区块；不输出 Console 或 Mobile 设备区块
4. 认证区块仅为 Steamworks 区块
5. 随后是 Store / Distribution、Launch Readiness 和 Go / No-Go 行
6. 技能展示条目总数和已知阻塞项，然后询问 "May I write this to `production/releases/release-checklist-[version].md`?"；下一步指明 `/gate-check` 和 `/team-release`

**断言：**
- [ ] TODO/FIXME/HACK 计数与扫描的文件数一同报告
- [ ] 仅出现 PC 设备区块
- [ ] 认证区块包含 Steamworks 行，且不包含 itch.io 或主机认证行
- [ ] Go / No-Go 为 READY 或 NOT READY——绝不会是 NOT ASSESSED，因为此 fixture 中的每个章节都可被评估
- [ ] Quality Gates 的缺陷行根据 `production/qa/bugs/` 计数（0 个未关闭的 S1、S2 或 S3）；已关闭的 S1 和未关闭的 S4 均不导致失败
- [ ] 在提出指明 `production/releases/release-checklist-[version].md` 的 "May I write" 询问之前，不写入任何内容

---

### 用例 2：设备参数与认证层级是两个独立维度

**Fixture：**
- `platform.cert_tier: itch`
- 代码根目录中存在源文件

**输入：** `/release-checklist console`

**预期行为：**
1. `console` 参数选择 Console 设备区块（挂起/恢复、用户切换、控制器提示）
2. 认证遵循 `cert_tier`，而非参数：仅 itch.io 区块
3. 不出现 Steamworks 行，也不出现 TRC/XR/Lotcheck 行

**断言：**
- [ ] 存在 Console 设备区块
- [ ] 唯一的认证区块是 itch.io
- [ ] 不出现主机认证行（TRC/Lotcheck、第一方提交）
- [ ] 不出现 Steamworks 行

---

### 用例 3：cert_tier 为 none 与未设置——输出不同

**Fixture：**
- 运行 A：`platform.cert_tier: none`
- 运行 B：`platform.cert_tier` 缺失（解析后的区块显示其为未设置），且用户无法说明哪些平台在范围内

**输入：** `/release-checklist`（无参数 → 为 `all` 输出设备区块）

**预期行为：**
1. 运行 A 不输出认证区块，仅输出行 "Certification: omitted — cert_tier is 'none' (internal build, alpha or jam release)."
2. 运行 B 询问哪些平台在范围内，而不是输出所有轨道；若无回答，则输出 `### Certification: NOT ASSESSED — cert tier unknown` 并说明原因
3. 两次运行中，`all` 参数都不会导致输出所有认证轨道

**断言：**
- [ ] 运行 A 显示 "omitted — cert_tier is 'none'" 行，且无认证行
- [ ] 运行 B 询问哪些平台在范围内
- [ ] 运行 B 的认证章节为 `NOT ASSESSED — cert tier unknown`，而非 `none` 行
- [ ] 两次运行都不会同时输出 itch.io、Steamworks 和主机认证

---

### 用例 4：边界情况——无可扫描内容、无测试输出

**Fixture：**
- `platform.cert_tier: steam`
- 无 `engine.name`、无旧版引擎值，且 `src/`、`Assets/`、`Source/` 均不存在（代码根目录未解析）
- 无测试输出目录或 CI 日志
- `production/qa/bugs/` 中存有一个缺陷 `BUG-0002.md`（S2，`**Status**: Closed`）

**输入：** `/release-checklist pc`

**预期行为：**
1. 代码根目录未解析，因此不执行扫描
2. Codebase Health 显示 `NOT ASSESSED — code root unresolved`（`.claude/docs/code-root-resolution.md`），而非 `0` 个 TODO/FIXME/HACK
3. 测试行显示 `Test results: NOT ASSESSED — no test output or CI logs found`，而非被省略
4. 检查清单的其余部分仍会生成并提供写入

**断言：**
- [ ] 不为 TODO/FIXME/HACK 报告裸 `0` 计数
- [ ] Codebase Health 为 `NOT ASSESSED — code root unresolved`
- [ ] 存在测试结果的 NOT ASSESSED 行
- [ ] Go / No-Go 绝不会是 READY：它是 NOT ASSESSED 并指明两个未评估章节，或在有阻塞项失败时为 NOT READY
- [ ] 写入仍等待 "May I write" 询问

---

### 用例 5：总监门禁检查——无；签核仅列出，不生成

**Fixture：**
- `platform.cert_tier: console`；存在源文件
- 任意审查模式

**输入：** `/release-checklist all`

**预期行为：**
1. 技能生成包含所有设备区块和主机认证区块的检查清单
2. Sign-offs Required 列表以未勾选条目形式出现
3. 不生成任何总监或其他 agent；不出现门禁 ID
4. 下一步指向 `/gate-check` 和 `/team-release`

**断言：**
- [ ] 不调用任何总监门禁，也不出现门禁跳过消息
- [ ] 不生成任何子 agent，尽管列出了签核
- [ ] 主机认证区块是唯一的认证区块
- [ ] 下一步指明 `/gate-check` 和 `/team-release`

---

### 用例 6：已知阻塞项优先于未评估章节

**Fixture：**
- `platform.cert_tier: steam`；`project.stage: Polish`
- 无 `engine.name`、无旧版引擎值，且 `src/`、`Assets/`、`Source/` 均不存在（代码根目录未解析）
- 存在 CI 测试输出
- `production/qa/bugs/BUG-0007.md` 是一个 S1（Critical）缺陷，`**Status**: Open`

**输入：** `/release-checklist pc`

**预期行为：**
1. Codebase Health 显示 `NOT ASSESSED — code root unresolved`
2. Quality Gates 的 "Zero open S1 (Critical) bugs" 失败——这是阻塞项，在所有层级均如此
3. Go / No-Go 为 NOT READY：首个匹配项胜出，且 NOT READY 排在 NOT ASSESSED 之前
4. Rationale 将 S1 缺陷列为阻塞项；未评估的 Codebase Health 章节仍显示 NOT ASSESSED，而非被丢弃

**断言：**
- [ ] Go / No-Go 为 NOT READY——而非 NOT ASSESSED
- [ ] S1 缺陷在 Rationale 中列为阻塞项
- [ ] Codebase Health 仍显示 `NOT ASSESSED — code root unresolved`

---

### 用例 7：缺陷阈值遵循工作流层级

**Fixture：**
- `platform.cert_tier: steam`；存在源文件；存在 CI 测试输出
- 运行 A：`modes.rigor: standard`（`workflow: standard`）；`production/qa/bugs/BUG-0012.md` 是一个 S2（High）缺陷，`**Status**: Open`，且无其他未关闭缺陷
- 运行 B：`modes.rigor: full`（`workflow: full`）；`production/qa/bugs/BUG-0013.md` 是一个 S3（Medium）缺陷，`**Status**: Open`，且无其他未关闭缺陷

**输入：** `/release-checklist pc`

**预期行为：**
1. 两次运行都从 `production/qa/bugs/` 读取缺陷，而非从里程碑读取
2. 运行 A：未关闭的 S2 不导致任何条目失败——在 `standard` 下仅未关闭的 S1 阻塞——并在 Rationale 中列为风险；不输出 S2/S3 行
3. 运行 B："Zero open S2 (High) and S3 (Medium) bugs" 行因未关闭的 S3 而失败，该缺陷在 Rationale 中列为阻塞项；Go / No-Go 为 NOT READY

**断言：**
- [ ] 运行 A 的 Go / No-Go 不因该 S2 而为 NOT READY，且该 S2 在 Rationale 中作为风险出现
- [ ] 运行 B 的 Go / No-Go 为 NOT READY，并指明 BUG-0013 为阻塞项
- [ ] 两次运行都不为 `workflow: full` 下的 S3 提供 "documented exception"

---

### 用例 8：无缺陷记录——NOT ASSESSED，而非零

**Fixture：**
- `platform.cert_tier: steam`；存在源文件；存在 CI 测试输出
- `production/qa/bugs/` 不存在

**输入：** `/release-checklist pc`

**预期行为：**
1. Quality Gates 的缺陷行显示 `NOT ASSESSED — no bug records`，而非 `0`
2. 缺陷条目不被勾选
3. Go / No-Go 为 NOT ASSESSED（指明缺陷条目），除非其他位置有阻塞项失败——绝不会是 READY
4. 输出说明缺陷通过 `/bug-report` 提交

**断言：**
- [ ] 无裸 `0` 缺陷计数，且 "Zero open S1 (Critical) bugs" 条目未被勾选
- [ ] 出现 `NOT ASSESSED — no bug records`
- [ ] Go / No-Go 不是 READY

---

## 协议合规性

- [ ] 解析 `platform.cert_tier`，并仅按 `none | itch | steam | console` 分支
- [ ] 将未设置的 `cert_tier` 视为提问（或 NOT ASSESSED），绝不视为 `none`
- [ ] 设备区块由参数选择，认证由 `cert_tier` 选择
- [ ] 每次扫描计数都说明分母，或报告 NOT ASSESSED
- [ ] 从 `production/qa/bugs/` 读取未关闭缺陷，并应用已解析 `workflow` 对应的发布门禁阈值（`full` 下为 S1–S3，`standard`/`minimal` 下为 S1）；无缺陷文件 → `NOT ASSESSED — no bug records`
- [ ] Go / No-Go 取首个匹配项：NOT READY，然后 NOT ASSESSED，然后 READY
- [ ] 在询问 "May I write" 之前展示总数和阻塞项
- [ ] 以 `/gate-check` 和 `/team-release` 作为下一步结尾

---

## 覆盖说明

- `project.stage` 范围限定（未到达阶段的条目标记为超出范围）以及 `modes.rigor: minimal` 的裁剪未单独测试。
- 移动设备区块（按设计将 App Store / Play Store 行保留在设备区块中）没有专门的用例测试。
- READY 与 NOT READY 的判定方式取决于未勾选条目和用户输入；需要实际运行才能验证理由文本。
- 已解析但不存在或为空的代码根目录显示 `NOT ASSESSED — no source files found to scan`；未单独测试。
