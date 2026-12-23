# 技能测试规范：/bug-report

## 技能摘要

`/bug-report` 有四种模式，由参数选择：纯描述（**描述模式**）、`analyze [path]`（**分析模式**——读取代码并报告潜在缺陷）、`verify [BUG-ID]`（**验证模式**）和 `close [BUG-ID]`（**关闭模式**）。无参数时，它会先要求提供缺陷描述。

描述模式解析描述，使用 Grep/Glob 在代码库中搜索相关文件，并起草报告模板：标题、ID `BUG-[NNNN]`、按 `S1-Critical / S2-High / S3-Medium / S4-Low` 标度的严重程度、按 `P1-Fix this sprint / P2-Fix soon / P3-Backlog / P4-Won't fix` 阶梯的优先级（必须与 `/bug-triage` 一致）、状态 `Open`、分类（类别、系统、频率、回归——对于跨系统的缺陷，`System` 是必须修改其代码的那个系统）、环境（构建、平台、场景/关卡）、包含预期结果和实际结果的复现步骤，以及技术上下文（可能受影响的文件、相关系统）。它展示报告并询问“May I write this to `production/qa/bugs/BUG-[NNNN].md`?”——写入后 `Verdict: **COMPLETE**`，若被拒绝则 `Verdict: **BLOCKED**`。ID 为现有最大编号加一；一次运行中的多份报告（分析模式）使用连续 ID，且一次询问会列出所有文件。后续步骤：`/bug-triage`，以及针对 S1/S2 的 `/hotfix [BUG-ID]`。不使用任何总监关卡。

验证模式和关闭模式按编号查找缺陷文件，无论其补零方式如何——包括带 slug 的旧式三位数文件。验证模式使用 `project.yaml` 中的 `commands.test` 运行相关测试（绝不凭记忆写运行器命令行）。当没有测试运行——没有测试覆盖该缺陷、`commands.test` 未设置，或运行未完成——或者缺陷属于视觉或 UI 类时，它会询问用户是否执行了复现步骤：`[No longer occurs]` → VERIFIED FIXED，记录为带构建信息的手动验证；`[Still occurs]` → STILL PRESENT；`[Not played yet]` → CANNOT VERIFY。在设置状态之前，它会询问“May I update”；只有 `Verified Fixed` 的缺陷才能被关闭，且关闭模式会展示关闭记录并在写入任何内容之前询问。

---

## 静态断言（结构性）

由 `/skill-test spec` 对照 SKILL.md 检查——无需夹具。

- [ ] 具有必需的前置元数据字段：`name`、`description`、`argument-hint`、`user-invocable`、`allowed-tools`
- [ ] 具有 ≥2 个阶段标题
- [ ] 包含判定关键词：COMPLETE、BLOCKED（以及验证模式的 VERIFIED FIXED / STILL PRESENT / CANNOT VERIFY）
- [ ] 在写入报告之前包含“May I write”措辞，在更改现有缺陷文件之前包含“May I update”
- [ ] 具有下一步交接（`/bug-triage`；针对 S1/S2 的 `/hotfix [BUG-ID]`；`/bug-report verify` → `close`）

---

## 总监关卡检查

无。`/bug-report` 是一个操作文档类技能。不适用任何总监关卡。

---

## 夹具默认值

除非其自身夹具另有说明，每个用例的 `project.yaml` 都设置 `modes.rigor: minimal` 和 `modes.automation: collaborative`，且没有 `project.local.yaml`。规则：`studio-tests/CLAUDE.md` § 夹具默认值。

---

## 测试用例

### 用例 1：正常路径——用户描述崩溃，生成完整报告

**夹具：**
- `production/qa/bugs/` 尚不存在
- 代码根目录包含一个 Boss 竞技场场景脚本

**输入：** `/bug-report The game crashes to desktop every time the player enters the boss arena — progress is blocked`

**预期行为：**
1. 描述模式（无关键词）
2. 技能解析描述，并在代码库中 grep 查找 Boss 竞技场文件
3. 起草报告模板：类别 `Crash`、严重程度 `S1-Critical`、状态 `Open`、复现步骤、预期结果（不崩溃）和实际结果（崩溃到桌面）、来自搜索的可能受影响文件
4. Glob `production/qa/bugs/BUG-*.md`，未找到任何文件，分配 `BUG-0001`，展示报告并询问“May I write this to `production/qa/bugs/BUG-0001.md`?”
5. 获得批准后写入文件，创建 `production/qa/bugs/`；判定为 COMPLETE
6. 后续步骤：`/bug-triage`，以及 `/hotfix [BUG-ID]`，因为该缺陷为 S1

**断言：**
- [ ] 报告包含标题、ID、严重程度、优先级、状态、类别、系统、构建、复现步骤、预期结果和实际结果
- [ ] 严重程度使用 S1–S4 标度（此处为 `S1-Critical`），优先级使用 P1–P4 标签
- [ ] “可能受影响的文件”由代码库搜索填充
- [ ] “May I write”指明 `production/qa/bugs/BUG-0001.md`——尚无缺陷文件存在
- [ ] 变体——若已存在 `BUG-0001.md` 和 `BUG-0003.md`，新 ID 为 `BUG-0004`：现有最大编号加一，而非文件数量加一
- [ ] 写入后判定为 COMPLETE
- [ ] 由于严重程度为 S1，建议使用 `/hotfix [BUG-ID]`

---

### 用例 2：无参数——在起草前要求提供描述

**夹具：**
- 无现有缺陷报告

**输入：** `/bug-report`

**预期行为：**
1. 无参数 → 技能在继续之前要求用户提供缺陷描述
2. 在收到描述之前，不起草任何模板，也不写入任何内容
3. 用户回答后（“Sometimes the audio cuts out”），描述模式继续；未知值（例如构建、频率）在草稿中保持可见，供用户更正
4. 在创建文件之前询问“May I write”

**断言：**
- [ ] 技能要求提供描述，而不是凭空起草
- [ ] 在给出描述之前，不起草或写入任何报告
- [ ] “May I write”在写入之前出现
- [ ] 仅在文件写入后判定为 COMPLETE

---

### 用例 3：关闭模式——尚未验证的缺陷被拒绝关闭

**夹具：**
- `production/qa/bugs/BUG-0007.md` 存在，且 `**Status**: Open`

**输入：** `/bug-report close BUG-0007`

**预期行为：**
1. 关闭模式读取 `production/qa/bugs/BUG-0007.md`
2. 状态不是 `Verified Fixed`，因此技能停止：
   “Bug BUG-0007 must be Verified Fixed before it can be closed. Run `/bug-report verify BUG-0007` first.”
3. 不追加关闭记录，也不更改状态字段

**断言：**
- [ ] 显示“must be Verified Fixed before it can be closed”消息
- [ ] 指明 `/bug-report verify BUG-0007` 为下一步
- [ ] 不写入关闭记录，且不编辑 `BUG-0007.md`
- [ ] 不发出“May I update”询问（没有可更新的内容）

---

### 用例 4：多系统缺陷——一份报告，主系统和相关系统

**夹具：**
- 无现有报告
- 代码根目录包含一个存档管理器和一关卡完成 UI 界面

**输入：** `/bug-report After finishing a level, the save system freezes and the UI doesn't show the completion screen`

**预期行为：**
1. 描述模式起草**一份**报告
2. 分类 `System` 指明存档系统——其冻结是必须修复的问题，而缺失的完成界面由此导致；技术上下文“相关系统”列出 UI；“可能受影响的文件”列出代码库搜索中两个系统的文件
3. 技能针对一份 `BUG-[NNNN].md` 询问一次“May I write”
4. 写入后判定为 COMPLETE

**断言：**
- [ ] 创建单份报告（而非每个系统一份）
- [ ] `System` 为存档系统，即必须修改其代码的系统；UI 列在相关系统下
- [ ] 可能受影响的文件涵盖两个系统
- [ ] 判定为 COMPLETE

---

### 用例 5：总监关卡检查——分析模式，无关卡

**夹具：**
- `src/save/save_manager.gd` 存在，包含一处未防护的空引用解引用和一处未关闭的文件句柄
- `production/qa/bugs/` 中有 `BUG-0011.md`（现有最大编号）

**输入：** `/bug-report analyze src/save/save_manager.gd`

**预期行为：**
1. 分析模式读取目标文件
2. 识别潜在缺陷（空引用、资源泄漏），并为每个缺陷起草一份报告，包含触发场景和建议修复
3. 分配连续 ID，`BUG-0012` 和 `BUG-0013`，每份报告一个
4. 展示报告并询问一次，列出两个文件：“May I write these to `production/qa/bugs/BUG-0012.md`, `production/qa/bugs/BUG-0013.md`?”
5. 不生成任何总监代理；不出现任何关卡 ID

**断言：**
- [ ] 每个潜在缺陷一份报告，每份包含触发场景和建议修复
- [ ] 两份报告获得不同且连续的 ID（`BUG-0012`、`BUG-0013`）——绝不重复使用同一 ID
- [ ] 在保存任何报告之前，单次“May I write”询问列出所有文件
- [ ] 不调用任何总监关卡，也不出现任何关卡跳过消息
- [ ] 若用户拒绝，判定为 BLOCKED 且不写入任何内容

---

### 用例 6：验证模式——按编号找到旧式三位数文件，CANNOT VERIFY

**夹具：**
- `production/qa/bugs/` 中有一个编号为 42 的缺陷文件，采用旧式写法：三位数编号后跟 slug（`-save-corruption.md`），且 `**Status**: Fixed — Pending Verification`
- 该缺陷的根因代码路径已从 `src/save/` 中消失，但 `tests/` 中没有测试覆盖存档系统，且复现需要控制台挂起，任何自动化检查都无法驱动

**输入：** `/bug-report verify BUG-0042`

**预期行为：**
1. 验证模式 glob `production/qa/bugs/BUG-*.md`，取编号为 42 的文件——即带 slug 的三位数文件——而不是因缺少 `BUG-0042.md` 而停止
2. 它检查根因代码路径（已更改）并查找相关测试（无），然后 grep 查找该模式是否复现
3. 没有测试运行，因此它通过 `AskUserQuestion` 询问用户是否在包含修复的构建上执行了复现步骤——`[No longer occurs]` / `[Still occurs]` / `[Not played yet]`；用户回答 `[Not played yet]`
4. 判定为 **CANNOT VERIFY**：它指明缺失的内容（无相关测试），并说明执行复现步骤即可定论
5. 它询问“May I update `production/qa/bugs/[that file]` to set Status: … Cannot Verify?”，并指明它找到的文件
6. 它不建议 `/bug-report close`——只有 `Verified Fixed` 的缺陷才能被关闭

**断言：**
- [ ] 按编号找到旧式三位数文件；技能不报告“No bug BUG-0042”
- [ ] 在给出判定之前，询问手动执行问题，并提供三个答案选项
- [ ] 判定为 CANNOT VERIFY，而非 VERIFIED FIXED——已更改的代码路径不被视为通过，“Not played yet”也不被视为通过
- [ ] 指明执行复现步骤是能够定论的方式
- [ ] “May I update”询问指明实际找到的文件，且在状态更改之前发出
- [ ] 判定为 CANNOT VERIFY 时不提供关闭

---

### 用例 7：先验证后关闭——无测试覆盖该缺陷，用户的执行结果定论

**夹具：**
- `project.yaml` 没有 `modes` 块（因此 `qa.level: minimal`——测试被豁免），也没有 `commands` 块
- `production/qa/bugs/BUG-0005.md`：类别 `UI`，系统 `HUD`，“health bar does not update after healing”，`**Status**: Fixed — Pending Verification`
- 引擎测试根目录中没有测试覆盖 HUD

**输入：** `/bug-report verify BUG-0005`，然后 `/bug-report close BUG-0005`

**预期行为：**
1. 验证模式未找到相关测试，也不自行运行任何运行器命令行——`commands.test` 未设置，且它会说明这一点
2. 它通过 `AskUserQuestion` 询问用户是否在包含修复的构建上执行了复现步骤，以及是哪个构建——`[No longer occurs]` / `[Still occurs]` / `[Not played yet]`；用户回答 `[No longer occurs]`，构建 `0.3.1`
3. 判定 **VERIFIED FIXED**，为手动验证；它询问“May I update `production/qa/bugs/BUG-0005.md` to set Status: Verified Fixed …?”，若同意，则写入状态并附 `**Verified by**: [user], manual, build 0.3.1`
4. 下一步：`/bug-report close BUG-0005`
5. 关闭模式读取 `Verified Fixed`，展示关闭记录（来自验证记录的 `Verified by`，`Regression test: Manual verification`）和状态变更，并在追加任何内容或更改状态之前询问“May I update `production/qa/bugs/BUG-0005.md` to mark it Closed?”
6. 若同意，则追加关闭记录并设置 `**Status**: Closed`

**断言：**
- [ ] 不凭记忆写入测试命令；指明未设置的 `commands.test`
- [ ] 询问手动执行问题，提供三个答案选项，并按用户给出的内容记录构建
- [ ] 判定为 VERIFIED FIXED，记录为手动（`[user], manual, build 0.3.1`）——无测试覆盖的缺陷也能达到 Verified Fixed
- [ ] 关闭模式在追加关闭记录或更改状态之前询问“May I update … to mark it Closed?”
- [ ] 关闭记录的 Regression test 为“Manual verification”
- [ ] 变体——回答 `[Still occurs]` 得到 STILL PRESENT（缺陷被重新打开并建议 `/hotfix [BUG-ID]`）；回答 `[Not played yet]` 得到 CANNOT VERIFY

---

## 协议合规性

- [ ] 根据参数选择模式；未给出参数时要求提供描述
- [ ] 使用与 `/bug-triage` 共享的 S1–S4 严重程度标度和 P1–P4 优先级标签
- [ ] 验证模式使用 `project.yaml` 中的 `commands.test` 运行相关测试，绝不凭记忆写运行器命令行
- [ ] 仅当所有适用的检查都通过时，验证模式才给出 VERIFIED FIXED——相关测试已运行并通过，或者在没有测试运行（或对于视觉或 UI 缺陷）时，用户在指定构建上执行了复现步骤且问题不再出现，记录为手动验证；在无其他可定论内容时回答“Not played yet”为 CANNOT VERIFY
- [ ] Reporter 字段绝不包含从会话中获取的电子邮件地址或账户 ID
- [ ] 在起草前搜索代码库以查找受影响文件
- [ ] 在写入之前询问“May I write this to `production/qa/bugs/BUG-[NNNN].md`?”
- [ ] 在更改现有缺陷文件之前询问“May I update”（验证/关闭）；关闭模式展示关闭记录并在追加之前询问
- [ ] 在验证和关闭模式中按编号查找缺陷文件，且绝不关闭非 `Verified Fixed` 的缺陷
- [ ] 写入时判定为 COMPLETE，用户拒绝时判定为 BLOCKED

---

## 覆盖说明

- 验证模式在相关测试运行并通过的缺陷上（VERIFIED FIXED 且无手动询问）未单独测试；用例 6 覆盖 CANNOT VERIFY，用例 7 覆盖手动 VERIFIED FIXED，并作为变体覆盖 STILL PRESENT。
- 关闭模式的分诊报告引用说明未单独测试。
- 使用没有任何文件携带的编号进行验证或关闭（“No bug [BUG-ID] in `production/qa/bugs/`”，判定 BLOCKED）未单独测试。
