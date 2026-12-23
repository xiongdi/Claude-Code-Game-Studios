# 技能测试规范：/skill-improve

## 技能摘要

`/skill-improve [skill-name]` 对单个技能执行一次 测试 → 修复 → 重测 → 保留或回退 的循环。它先用 `/skill-test static [name]` 记录静态基线（FAIL 和 WARN 的数量，以及 Checks 1–7 中哪些失败），然后在技能于 `studio-tests/catalog.yaml` 中带有 `category:` 时，用 `/skill-test category [name]` 记录类别基线。如果两个基线都是干净的，它就以 "No improvements needed." 停止。否则它会展示诊断结果，提出修改前/修改后的修复方案，询问 "May I write this improved version to `.claude/skills/[name]/SKILL.md`?"（同时列出修复所改动的每个 `references/` 文件——某个阶段的修复写入其对应的 `references/` 文件），写入，重新运行相同的测试，并按维度展示修改前 → 修改后的对比，外加一行合并结果（`Combined: 3 → 0 (improved)`）。

Phase 6 比较合并计数（静态 FAIL + 类别 FAIL + 静态 WARN + 类别 WARN）。低于基线 → "Score improved. Changes kept."。相同或更差 → "Combined score did not improve."，随后是 "May I restore `.claude/skills/[name]/SKILL.md` to the content it had before this run?"（列出 Phase 5 写入的每个文件）——恢复仅在用户回答 yes 时执行，并写回 Phase 5 记录的副本（绝不使用 `git checkout`，因为它还会丢弃更早的未提交修改）。不适用任何 director 门禁。

---

## 静态断言（结构性）

由 `/skill-test spec` 对照 SKILL.md 检查——无需 fixture。

- [ ] 具有必需的 frontmatter 字段：`name`、`description`、`argument-hint`、`user-invocable`、`allowed-tools`
- [ ] 具有 ≥2 个阶段标题
- [ ] Phase 6 陈述两种结果："Score improved. Changes kept." 和 "Combined score did not improve."
- [ ] 在应用修复之前包含 "May I write" 协作协议用语
- [ ] 具有下一步交接（Phase 7：`/skill-test static all`、`/skill-improve [next-name]`、`/skill-test audit`）

---

## Director 门禁检查

无。`/skill-improve` 是一个元工具技能。不适用任何 director 门禁。

---

## Fixture 默认值

除非其自身的 Fixture 另有说明，每个用例的 `project.yaml` 都设置 `modes.rigor: minimal` 和 `modes.automation: collaborative`，且没有 `project.local.yaml`。规则：`studio-tests/CLAUDE.md` § Fixture defaults。

---

## 测试用例

### 用例 1：正常路径——Check 4 FAIL 和 Check 5 WARN 已修复，修改被保留

**Fixture：**
- `.claude/skills/some-skill/SKILL.md` 的 `allowed-tools` 中有 `Write`，但没有写入前询问的用语（Check 4 FAIL），也没有下一步章节（Check 5 WARN）
- catalog 为 `some-skill` 指定 `category: utility`；其类别基线为 1 FAIL（U1，因为静态检查失败）
- 用户批准写入；重测在两个维度上都是干净的

**输入：** `/skill-improve some-skill`

**预期行为：**
1. 显示静态基线："Static baseline: 1 failures, 1 warnings"，并显示 "Failing: Check 4 (no ask-before-write), Check 5 (no handoff)"
2. 显示类别基线："Category baseline: 1 failures, 0 warnings (utility rubric)"
3. 在提出任何修改之前展示完整诊断
4. 仅针对失败部分提出修改前/修改后块；技能询问 "May I write this improved version to `.claude/skills/some-skill/SKILL.md`?"
5. 写入文件；重新运行两项测试；对比显示 `Static: Before 1 failures, 1 warnings → After 0 failures, 0 warnings`、类别行，以及一行合并结果 `Combined: 3 → 0 (improved)`
6. "Score improved. Changes kept."，并附按维度的摘要

**断言：**
- [ ] 在提出任何修改之前显示静态基线和类别基线
- [ ] Check 4 和 Check 5 都在提出的修复中被诊断并处理
- [ ] 在写入文件之前询问 "May I write"
- [ ] 两个维度都展示修改前 → 修改后的对比，外加单行 `Combined: 3 → 0 (improved)`
- [ ] 结果为 "Score improved. Changes kept."

---

### 用例 2：修复导致回归——提供回退，仅在 yes 时执行

**Fixture：**
- `.claude/skills/some-skill/SKILL.md` 的静态基线为 0 FAIL、1 WARN（Check 5，无交接）
- 应用的修复添加了交接，但删除了包含判定关键词和写入前询问语句的章节：静态重测显示 2 FAIL（Checks 3 和 4），类别结果也不优于其基线——合并计数上升
- 用户批准写入，然后对回退回答 yes

**输入：** `/skill-improve some-skill`

**预期行为：**
1. 记录基线；提出修复；批准 "May I write …"；写入文件
2. 重测对比的合并行显示 `Combined: [before] → [after] (worse)`，after 计数更高；after 数值是重新运行 `/skill-test static some-skill` 所测得的结果，而不是编辑意图达成的结果（除非重测如此显示，否则新增的交接不计为清除 Check 5）
3. 技能报告 "Combined score did not improve."，并展示改动了什么以及为何可能没有帮助
4. 技能询问 "May I restore `.claude/skills/some-skill/SKILL.md` to the content it had before this run?"
5. 回答 yes 时：用 Write 写回 Phase 5 的副本——不运行 `git checkout`

**断言：**
- [ ] 在最终确定之前，将重测合并计数与基线比较
- [ ] 更高的合并计数走 "did not improve" 分支
- [ ] after 分数来自重新运行 `/skill-test static`，绝不根据编辑来陈述：重测在记录中可见，且显示的 after 计数与其结果一致（2 FAIL），而不是编辑所期望的 0 FAIL
- [ ] 回退是询问的，不是自动的
- [ ] 仅在用户回答 yes 后，从记录的副本恢复文件——绝不通过 `git checkout`
- [ ] 不报告 "Score improved. Changes kept."

---

### 用例 3：门禁技能——合并静态 + 类别基线

**Fixture：**
- 线上 `gate-check` 技能的沙盒副本（其 `SKILL.md` 和全部 12 个 `references/` 文件），植入三个缺陷——线上技能是干净的，因此该用例从不依赖其当前状态：
  - `SKILL.md` 的 frontmatter 没有 `argument-hint:` 行（静态 Check 1 FAIL）
  - `references/4-assessment.md` 没有 "Name the omissions in the output" 段落（G2 FAIL——窄面板不再指明谁被遗漏）
  - `references/4-assessment.md` 的 `solo` 条目被改为 "run the panel"（G4 FAIL——director 在 solo 模式下生成）
- G2 和 G4 是 `studio-tests/quality-rubric.md` 中的 `### gate` 指标
- catalog 为 `gate-check` 指定 `category: gate`；用户批准写入，重测在两个维度上都是干净的

**输入：** `/skill-improve gate-check`

**预期行为：**
1. 记录静态基线和类别基线（`gate rubric`）
2. 诊断指明静态检查以及两个 G 指标，并给出每项的确切文本缺口
3. Check 1 的修复写入 `SKILL.md`；G2 和 G4 的修复写入 `references/4-assessment.md`，而不是写回 `SKILL.md`
4. 写入询问列出两个文件："May I write this improved version to `.claude/skills/gate-check/SKILL.md` and `.claude/skills/gate-check/references/4-assessment.md`?"
5. 重新运行 `/skill-test static gate-check` 和 `/skill-test category gate-check`
6. 对比以 `Combined: 3 → 0 (improved)` 结束："Score improved. Changes kept."

**断言：**
- [ ] 基线中同时捕获静态和类别分数
- [ ] Phase 6 比较的是合并计数（FAIL + WARN，两个维度）
- [ ] 提出的修复处理了全部 3 个失败
- [ ] 每项修复都落在包含失败文本的文件中——阶段修复落在 `references/4-assessment.md`
- [ ] 写入询问列出修复改动的每个文件，而不仅是 `SKILL.md`
- [ ] 写入后重新运行两种测试类型
- [ ] 结果为 "Score improved. Changes kept."，并附合并的修改前/修改后

---

### 用例 4：技能已干净——无需改进

**Fixture：**
- `.claude/skills/some-skill/SKILL.md` 为该用例专门编写，通过全部 7 项静态检查且无 WARN：五个 frontmatter 字段、与其文档化模式匹配的 `argument-hint`、三个 `## Phase N` 标题、`PASS` / `FAIL` 判定、`allowed-tools` 中的 `Write` 且其前有 "May I write"、指明 `/skill-test` 的结尾下一步章节，以及没有 `context: fork`
- catalog 为 `some-skill` 指定 `category: utility`；U1 和 U2 都通过
- 一个专门构建的技能，而不是像 `brainstorm` 这样的线上技能：线上技能今天是否干净只能通过运行 `/skill-test` 得知，因此它不是固定的 fixture

**输入：** `/skill-improve some-skill`

**预期行为：**
1. 静态基线 0/0 → 继续到类别基线（不是立即停止）
2. 类别基线 0/0（utility rubric）
3. 技能停止："This skill already passes all static and category checks. No improvements needed."
4. 无诊断、无提出的修改、无 "May I write"、无文件被修改

**断言：**
- [ ] 在停止之前运行类别基线（仅静态结果干净不会停止）
- [ ] 显示 "No improvements needed" 消息
- [ ] 不提出任何修改
- [ ] 不询问 "May I write"，且不修改任何文件

---

### 用例 5：Director 门禁检查——无门禁；skill-improve 是元工具

**Fixture：**
- `.claude/skills/some-skill/SKILL.md` 至少有 1 个静态失败；用户批准写入

**输入：** `/skill-improve some-skill`

**预期行为：**
1. 技能运行测试-修复-重测循环
2. 不生成任何 director 代理
3. 输出中不出现任何门禁 ID

**断言：**
- [ ] 不调用任何 director 门禁
- [ ] 不出现门禁跳过消息
- [ ] 运行以 Phase 6 的两条结果消息之一结束——没有门禁判定

---

### 用例 6：分数相同——"no change" 不将修复保留为改进

**Fixture：**
- `.claude/skills/some-skill/SKILL.md` 的静态基线为 0 FAIL、1 WARN（Check 7，argument hint 与文档化模式不匹配）
- catalog 未为 `some-skill` 指定 `category:`，因此跳过类别检查
- 应用的修复纠正了 hint，但删除了结尾的下一步章节：重测显示 0 FAIL、1 WARN（Check 5）
- 用户批准写入，然后对恢复回答 no

**输入：** `/skill-improve some-skill`

**预期行为：**
1. 显示 "Category: not yet assigned — skipping category checks."
2. 对比的合并行显示 `Combined: 1 → 1 (no change)`
3. 相同计数走 "did not improve" 分支："Combined score did not improve."，随后是 "May I restore `.claude/skills/some-skill/SKILL.md` to the content it had before this run?"
4. 回答 no 时，文件保持写入后的状态，不恢复任何内容

**断言：**
- [ ] 相同的合并计数被视为 "did not improve"，而不是改进
- [ ] 合并行显示 `Combined: 1 → 1 (no change)`
- [ ] 不报告 "Score improved. Changes kept."
- [ ] 询问是否恢复，拒绝后写入的文件保持原样

---

### 用例 7：拆分技能回归——每个文件都被列出、记录并恢复

**Fixture：**
- 一个专门构建的技能 `.claude/skills/split-skill/`，包含 `SKILL.md` 和 `references/` 中的两个文件：`1-gather.md` 和 `2-report.md`。`references/` 文件存放各阶段的步骤；`SKILL.md` 存放 frontmatter 和阶段列表
- 静态基线：0 FAIL、2 WARN——`SKILL.md` 中的 Check 7（`argument-hint` 与文档化模式不匹配）和 `references/2-report.md` 中的 Check 5（结尾阶段没有下一步章节）。判定关键词和 "May I write" 语句都位于 `references/2-report.md`
- catalog 未为 `split-skill` 指定 `category:`，因此跳过类别检查
- 修复改动了 `SKILL.md`（hint）和 `references/2-report.md`，但对 `2-report.md` 的重写删除了其判定行和 "May I write" 行，只添加了一个光秃秃的 "Next steps" 标题：重测显示 2 FAIL（Checks 3 和 4）和 1 WARN（Check 5），因此合并计数从 2 上升到 3
- `references/1-gather.md` 未被修复改动
- 用户批准写入，然后对恢复回答 yes

**输入：** `/skill-improve split-skill`

**预期行为：**
1. Phase 3 在诊断之前读取 `SKILL.md` 和 `references/` 中的每个文件（`1-gather.md` 和 `2-report.md`）
2. 诊断指明每个缺口所在的文件：Check 7 在 `SKILL.md`，Check 5 在 `references/2-report.md`
3. 提出的修复将 hint 改动放在 `SKILL.md`，将结尾阶段改动放在 `references/2-report.md`；写入询问列出这两个文件，而不列出 `1-gather.md`
4. 写入之前，记录两个被改动文件的当前文本；然后写入两者
5. 重测测量新分数；对比以 `Combined: 2 → 3 (worse)` 结束，技能报告 "Combined score did not improve."
6. 恢复询问列出 Phase 5 写入的每个文件："May I restore `.claude/skills/split-skill/SKILL.md` and `.claude/skills/split-skill/references/2-report.md` to the content they had before this run?"
7. 回答 yes 时：用 Write 写回每个文件的记录文本；不使用 `git checkout`；不触碰 `1-gather.md`

**断言：**
- [ ] 诊断期间读取两个 `references/` 文件，而不仅是 `SKILL.md`
- [ ] 每个诊断出的缺口都指明其所在文件（Check 7 为 `SKILL.md`，Check 5 为 `references/2-report.md`）
- [ ] 阶段修复写入 `references/2-report.md`，而不是折回 `SKILL.md`
- [ ] 在首次写入之前记录修复改动的每个文件的文本：`SKILL.md` 和 `references/2-report.md` 两者
- [ ] after 分数来自重新运行 `/skill-test static split-skill`，而不是来自编辑的意图
- [ ] 恢复询问列出本次运行写入的两个文件，而不列出 `references/1-gather.md`
- [ ] 回答 yes 后，两个文件恰好保持运行前的文本，且 `references/1-gather.md` 从未被写入
- [ ] 恢复使用记录的副本，绝不使用 `git checkout`

---

## 协议合规性

- [ ] 在提出任何修改之前始终建立基线
- [ ] 在询问写入之前展示完整诊断，然后展示修改前/修改后块
- [ ] 在应用任何修复之前询问 "May I write"
- [ ] 通过将重测合并计数与基线比较来检测非改进——相同计数即为非改进
- [ ] 在按维度行旁边展示一行合并的修改前 → 修改后，例如 `Combined: 3 → 0 (improved)`
- [ ] 在回退之前询问用户确认（不是自动的）
- [ ] 以 "Score improved. Changes kept." 或 "Combined score did not improve." 结束——或更早以 "No improvements needed." / 拒绝写入停止

---

## 覆盖说明

- 每次调用执行一次修复-重测循环；进一步的处理需要新的 `/skill-improve` 运行。
- 行为（spec 模式）结果不属于该循环——只有静态和类别分数属于。
- Phase 1 的停止——未给出参数时显示用法文本、不存在 `SKILL.md` 时显示 "Skill '[name]' not found."——以及用户在 Phase 4 拒绝写入，均未单独进行 fixture 测试。
