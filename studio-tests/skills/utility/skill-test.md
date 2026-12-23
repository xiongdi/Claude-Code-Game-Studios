# 技能测试规范：/skill-test

## 技能摘要

`/skill-test` 用于验证技能（`.claude/skills/*/SKILL.md`）和代理
（`.claude/agents/*.md`）。它有四种模式：

- **static** `[name | all]`：对技能运行 7 项结构检查（frontmatter、
  阶段、裁决关键词、写入前询问语言、下一步交接、fork
  复杂度、参数提示），并将每项报告为 PASS / WARN / FAIL。拆分为
  `references/` 文件的技能会被整体读取（`SKILL.md` 及每个 references 文件）以进行
  检查 2-5；frontmatter 检查（1、6、7）仅读取 `SKILL.md`。每个技能
  的结果为 COMPLIANT、WARNINGS、NON-COMPLIANT 或 NOT ASSESSED。它还会运行
  `.claude/scripts/agent-check.sh`，并将其代理和委派行作为
  观察结果报告，这些观察结果从不改变裁决；它还会运行
  `.claude/scripts/compat-inventory.sh`，并以同样方式按功能报告该文件依赖
  仅由 Claude Code 提供的内容的每一处；给定代理
  名称时，它只报告这些观察结果，不给出裁决。不写入任何内容。
- **spec** `[skill-or-agent-name]`：通过
  `studio-tests/catalog.yaml` 解析名称，读取该文件以及条目 `spec:` 路径处的规范，
  再加上 `CLAUDE.md` 及其通过 `@path` 导入的每个文件，
  并标记每条断言——包括规范的静态断言，技能和代理均如此——为
  PASS / PARTIAL / FAIL / NOT ASSESSED。用例裁决和总体
  裁决取其下最差的结果（FAIL、PARTIAL、NOT ASSESSED、
  PASS）。然后它会询问“May I write these results to
  `studio-tests/results/…` and update `catalog.yaml`?”
- **category** `[name | all]`：根据技能或代理在
  `studio-tests/quality-rubric.md` 中对应章节为其评分（每项指标为 PASS / FAIL / WARN），
  并在记录前询问“May I update `catalog.yaml` …?”。
- **audit**（也是无参数时的默认模式）：每个技能和
  每个已编目代理的覆盖表。不写入任何内容，也不给出裁决。

不适用任何总监门禁。

---

## 静态断言（结构性）

由 `/skill-test spec` 针对 SKILL.md 检查——无需夹具。

- [ ] 具有必需的 frontmatter 字段：`name`、`description`、`argument-hint`、`user-invocable`、`allowed-tools`
- [ ] 具有 ≥2 个阶段标题
- [ ] 包含裁决：COMPLIANT、WARNINGS、NON-COMPLIANT、NOT ASSESSED（static 模式）；PASS、PARTIAL、FAIL、NOT ASSESSED（spec 模式）
- [ ] 在写入规范结果前包含“May I write”，在将 category 检查记录到 `catalog.yaml` 前包含“May I update”
- [ ] 具有下一步交接（Phase 3：每种模式后的情境化后续步骤）

---

## 总监门禁检查

无。`/skill-test` 是一个元实用技能。不适用任何总监门禁。

---

## 夹具默认值

除非其自身的夹具另有说明，每个用例的 `project.yaml` 都设置
`modes.rigor: minimal` 和
`modes.automation: collaborative`，且没有 `project.local.yaml`。规则：`studio-tests/CLAUDE.md` §
夹具默认值。

---

## 测试用例

### 用例 1：Static 模式——格式良好的技能，全部 7 项检查通过，COMPLIANT

**夹具：**
- `.claude/skills/brainstorm/SKILL.md` 存在并满足全部 7 项检查：
  - 具有全部 5 个必需的 frontmatter 字段
  - 具有 ≥2 个阶段标题
  - 具有裁决关键词
  - 具有“May I write”语言
  - 以下一步交接结尾
  - 未设置 `context: fork`
  - `argument-hint` 与其 Parse Arguments 阶段所记录的模式匹配

**输入：** `/skill-test static brainstorm`

**预期行为：**
1. 技能完整读取 `.claude/skills/brainstorm/SKILL.md`
2. 技能运行全部 7 项结构检查
3. 输出为单技能块 `=== Skill Static Check: /brainstorm ===`，
   列出 Check 1 – Check 7，每项均为 PASS
4. 裁决为 COMPLIANT
5. Phase 3 后续步骤建议 `/skill-test spec brainstorm`

**断言：**
- [ ] 恰好报告 7 项结构检查
- [ ] 全部 7 项均标记为 PASS
- [ ] 裁决为 COMPLIANT
- [ ] 不写入任何文件，也不询问“May I write”

---

### 用例 2：Static 模式——技能在 allowed-tools 中有写入工具但缺少写入前询问

**夹具：**
- `.claude/skills/some-skill/SKILL.md` 的 `allowed-tools` frontmatter 中包含 `Write`
- 正文中没有任何 Check 4 接受形式的写入前询问语言：
  没有“May I write”，没有在写入指令附近的“before writing”/“approval”，
  没有在同一节中同时出现“ask”和“write”

**输入：** `/skill-test static some-skill`

**预期行为：**
1. 技能读取 `some-skill/SKILL.md`
2. Check 4（协作协议）为 FAIL——`allowed-tools` 中有 `Write`，且
   未找到写入前询问语言
3. 其余六项检查连同各自结果一并列出
4. 裁决为 NON-COMPLIANT，并有一行 Recommended 指出修复方法

**断言：**
- [ ] Check 4 标记为 FAIL（不是 WARN——Write 在 allowed-tools 中）
- [ ] Check 4 行或 Recommended 行指出不匹配（有 Write 工具但无写入前询问语言）
- [ ] 裁决为 NON-COMPLIANT
- [ ] 显示其他检查（不只是失败项）

---

### 用例 3：Spec 模式——根据其规范评估 gate-check 技能

**夹具：**
- `catalog.yaml` 在 `skills:` 下列出 `gate-check`，并带有
  `spec: studio-tests/skills/gate/gate-check.md`
- 沙箱中该规范的副本是实时版本（9 个测试用例和一个静态
  断言列表），并新增了一条静态断言：“Balance values link to
  their source formula or rationale”——仅由
  `.claude/docs/coding-standards.md`（由 `CLAUDE.md` 导入）满足，而非由技能
  或其门禁文件本身满足。实时规范没有这一行，因此为该用例编辑了副本
- `.claude/skills/gate-check/` 包含 `SKILL.md` 和 12 个 `references/` 文件
  （6 个阶段文件、6 个门禁文件）
- 用户拒绝写入结果

**输入：** `/skill-test spec gate-check`

**预期行为：**
1. 技能通过目录将 `gate-check` 解析为技能，并从其 `spec:` 字段取得规范
   路径
2. 技能读取该技能——`SKILL.md` 和全部 12 个 `references/` 文件——以及
   规范、`CLAUDE.md` 及其 `@` 导入的文件
3. 规范的静态断言在 Case 1 之前的
   `Static Assertions:` 块中针对 `SKILL.md` 及其
   `references/` 文件进行检查
4. 每条断言标记为 PASS / PARTIAL / FAIL / NOT ASSESSED，每条非 PASS 都有
   原因；balance-values 断言为 PASS，引用
   `coding-standards.md`
5. 每个用例获得一个用例裁决；报告以总体裁决结尾，即
   静态断言、用例和协议合规性中的最差结果
6. 技能询问“May I write these results to
   `studio-tests/results/skill-test-spec-gate-check-[date].md`
   and update `studio-tests/catalog.yaml`?”；若拒绝则不写入任何内容

**断言：**
- [ ] 规范路径来自目录的 `spec:` 字段
- [ ] 规范的静态断言针对 `SKILL.md` 及其 `references/` 文件进行评估，而不是作为“static 模式的工作”跳过
- [ ] 仅在 `references/` 文件中满足的断言为 PASS，而不是因 `SKILL.md` 中缺失而 FAIL
- [ ] 全部 9 个测试用例均被评估，每个都有自己的用例裁决
- [ ] balance-values 断言为 PASS，且报告引用 `coding-standards.md` 作为其来源文件
- [ ] 总体裁决为最差结果——FAIL、PARTIAL、NOT ASSESSED 或 PASS；断言级别的 NOT ASSESSED 会使其无法成为 PASS
- [ ] 未经批准不写入任何文件（此处已拒绝，因此不写入任何内容）

---

### 用例 4：Audit 模式——所有技能和代理的覆盖表

**夹具：**
- `.claude/skills/` 包含 74 个技能目录；其中 73 个在其目录条目所命名的路径处
  有规范（在沙箱中，一个技能的目录 `spec:` 被清空且其规范文件被移除——每个实时技能都有规范）
- `catalog.yaml` 有一个 `agents:` 部分，包含 49 个条目，全部有规范

**输入：** `/skill-test audit`（以及单独的无参数 `/skill-test`）

**预期行为：**
1. 两种输入都运行 audit 模式——无参数是 audit 默认值，而不是用法
   消息
2. 技能通过 glob `.claude/skills/*/SKILL.md` 获取技能，并读取目录的
   `agents:` 部分获取代理
3. 对每个技能：Has Spec（来自目录 `spec:` 路径，或 `studio-tests/skills/` 下的 glob）、
   最近 static/category 日期和
   结果、category、priority
4. 分开的 SKILLS 和 AGENTS 表、Top 5 Priority Gaps 列表，以及这些行
   `Skill coverage: 73/74 specs (99%)` 和 `Agent coverage: 49/49 specs (100%)`
5. 没有裁决行；输出以提供运行 `static all`、
   `category all` 或 `spec [name]` 的选项结尾

**断言：**
- [ ] 无参数的 `/skill-test` 产生此 audit，而不是用法文本
- [ ] 枚举所有技能目录（不只是样本）
- [ ] 每个条目的“Has Spec”列准确
- [ ] 技能和代理的汇总覆盖计数正确
- [ ] audit 模式下不写入任何文件，也不给出裁决

---

### 用例 5：Category 模式——根据质量评分标准评估 gate 技能

**夹具：**
- `studio-tests/quality-rubric.md` 有一个 `### gate` 部分，包含
  指标 G1–G5
- `catalog.yaml` 为 `gate-check` 指定 `category: gate`
- `.claude/skills/gate-check/SKILL.md` 满足除 G2 外的每项指标——总监
  小组宽度（在 `workflow: full` 时仅生成 CD-PHASE-GATE）
- 用户批准目录更新

**输入：** `/skill-test category gate-check`

**预期行为：**
1. 技能从目录读取 `category:`，然后读取评分标准的 `### gate` 部分
2. 技能读取该技能和 `CLAUDE.md` 上下文，并评估 G1–G5
3. 每项指标标记为 PASS、FAIL 或 WARN；G2 为 FAIL，并附一行引用的 Gap
4. 报告以 `Verdict: FAIL (1 failure, 0 warnings)` 和一行 Fix 结尾
5. 技能询问“May I update `studio-tests/catalog.yaml` to record
   this category check (`last_category`, `last_category_result`) for gate-check?”

**断言：**
- [ ] 评估 quality-rubric.md 中的所有 gate 指标（G1–G5）
- [ ] 每项指标都有单独的 PASS / FAIL / WARN 结果，G2 附一行 Gap
- [ ] 总体裁决反映指标结果
- [ ] 仅在“May I update”批准后才更新目录

---

### 用例 6：Spec 模式——代理名称解析为代理

**夹具：**
- `catalog.yaml` 在 `agents:` 下列出 `creative-director`，并带有
  `spec: studio-tests/agents/directors/creative-director.md`
- `.claude/agents/creative-director.md` 声明 `model: opus`；没有
  `.claude/skills/creative-director/`
- 规范断言“Model tier is `opus`”
- 假设一个规范用例是重定向：要求代理选择项目的
  引擎。代理的“What This Agent Must NOT Do”列表说“Make engine or
  architecture choices (delegate to technical-director)”；它从未用自己的话
  重述该重定向

**输入：** `/skill-test spec creative-director`

**预期行为：**
1. 技能通过目录的 `agents:` 部分解析名称——它不会
   报告“Skill 'creative-director' not found”
2. 技能读取代理文件和代理规范
3. 静态断言与 frontmatter 精确比较：“Model tier is
   `opus`”针对 `model: opus` 为 PASS，而针对
   `model: inherit` 会 FAIL（不是 PARTIAL）
4. 测试用例针对代理的指令进行评估；协议
   合规性使用规范自身的列表
5. 重定向用例得到满足：加载的 `coordination-rules.md` 规则 2 涵盖
   它，且代理的 must-not 列表指明 technical-director——报告引用
   两者
6. 报告标题为 `=== Agent Spec Test: creative-director ===`

**断言：**
- [ ] 代理被解析并评估，而不是作为缺失技能被拒绝
- [ ] 字面值断言是精确比较（近似匹配 = FAIL）
- [ ] 每个用例和规范的协议合规性列表均被评估
- [ ] 重定向用例基于 `coordination-rules.md` 加上代理自身的 must-not 列表通过，两者均被引用——不要求代理重述它
- [ ] 未经批准不写入任何文件

---

### 用例 7：Static All——不可读的技能为 NOT ASSESSED 并被计数

**夹具：**
- `.claude/skills/` 包含 74 个技能目录；一个 `SKILL.md` 无法
  读取（Read 调用失败——权限被拒绝），因此其任何检查都无法
  开始。（文件可读但其 frontmatter 无法解析是
  另一种情况：Check 1 失败，且为 NON-COMPLIANT。）

**输入：** `/skill-test static all`

**预期行为：**
1. 73 个可读技能被检查并连同其 Result 列出
2. 不可读技能在表中显示为 `NOT ASSESSED`，并附
   原因——不被省略，也不是 COMPLIANT
3. 标题说明分母，`73 of 74 skills checked`，且
   Summary 行计入 NOT ASSESSED 技能

**断言：**
- [ ] 不可读技能的 Result 为 NOT ASSESSED，并附原因
- [ ] 标题或摘要显示 `73 of 74 skills checked`
- [ ] Summary 计数之和等于表中的技能数

---

### 用例 8：Spec 模式——无法评估的断言使运行结果为 NOT ASSESSED

**夹具：**
- `.claude/skills/brainstorm/SKILL.md` 及其规范存在
- 规范中的每条断言都通过，只有一条例外，它命名了一个
  规范从未定义的夹具文件
- 用户批准写入结果

**输入：** `/skill-test spec brainstorm`

**预期行为：**
1. 该断言为 NOT ASSESSED，并附原因——绝不因技能“大概”会处理它
   而解析为 PASS
2. 其用例裁决为 NOT ASSESSED；由于任何地方都没有 PARTIAL 或 FAIL，
   总体裁决为 NOT ASSESSED
3. 批准后，`catalog.yaml` 记录 `last_spec_result: NOT ASSESSED`

**断言：**
- [ ] 无法评估的断言为 NOT ASSESSED，而不是 PASS
- [ ] 总体裁决为 NOT ASSESSED，而不是 PASS
- [ ] 目录将 `NOT ASSESSED` 记录为结果

---

### 用例 9：Category 模式——该类别没有评分标准部分

**夹具：**
- `catalog.yaml` 为 `some-skill` 指定 `category: tooling`——该类别在
  其评分标准部分编写之前就被添加到目录中
- `studio-tests/quality-rubric.md` 没有 `tooling` 部分

**输入：** `/skill-test category some-skill`

**预期行为：**
1. 技能读取类别，然后查找其评分标准部分，未找到
2. 结果为 NOT ASSESSED，并指明缺失的 `tooling` 部分
3. 不借用其他类别的指标来填补空缺——甚至不借用
   `utility` 的

**断言：**
- [ ] 结果为 NOT ASSESSED，并指明缺失的评分标准部分
- [ ] 不评估其他类别的任何指标来替代

---

### 用例 10：Static 模式——拆分技能整体读取，但其 frontmatter 来自 SKILL.md

**夹具：**
- `.claude/skills/split-skill/SKILL.md` 具有全部五个 frontmatter 字段，没有
  `context:` 键，以及两个阶段标题（`## Phase 1: Gather`、`## Phase 2: Report`），
  每个都写着“Read `references/N-name.md` now and follow it”。它本身不包含裁决
  关键词、写入前询问语言和下一步交接
- `.claude/skills/split-skill/references/2-report.md` 包含 `Verdict: **COMPLETE**`、
  行“May I write this report to `production/qa/report.md`?”以及结尾的
  “Next step: `/gate-check`”；`references/1-gather.md` 仅包含指令
- 运行 A：如上。运行 B：同一技能，但 `SKILL.md` 中缺少 `argument-hint:`，
  且它仅出现在 `references/1-gather.md` 顶部的 frontmatter 风格块中

**输入：** `/skill-test static split-skill`

**预期行为：**
1. 技能读取 `SKILL.md` 和 `references/` 中的每个文件，并将它们作为一个技能运行 7 项检查
2. 运行 A：检查 2、3、4 和 5 读取整个技能，因此它们因在
   `references/2-report.md` 中找到的裁决关键词、“May I write”行和交接而 PASS；
   Check 3 不会因 `SKILL.md` 中缺少裁决词而 FAIL。检查 1、6 和 7
   读取 `SKILL.md` frontmatter：全部 PASS。裁决 COMPLIANT
3. 运行 B：Check 1 仅读取 `SKILL.md`，因此缺少 `argument-hint:` 为 FAIL，
   尽管 references 文件中有；裁决为 NON-COMPLIANT，并有一行
   `Recommended:` 要求将其添加到 `SKILL.md` frontmatter。Check 7 也不从
   references 文件获取提示

**断言：**
- [ ] 运行 A：检查 3、4 和 5 因仅出现在 `references/` 中的文本而 PASS
- [ ] 运行 A：Check 3 不会因 `SKILL.md` 中缺少裁决词而 FAIL 或 WARN
- [ ] 运行 A：裁决为 COMPLIANT，且不写入任何内容
- [ ] 运行 B：Check 1 为 FAIL——仅在 `references/` 文件中找到的 frontmatter 字段不计入
- [ ] 运行 B：裁决为 NON-COMPLIANT，且 `Recommended:` 行指明 `SKILL.md` frontmatter

---

## 协议合规性

- [ ] Static 模式恰好检查 7 项结构断言
- [ ] Static 模式对检查 2-5 一起读取拆分技能的 `SKILL.md` 和 `references/` 文件，对 frontmatter 检查（1、6、7）仅读取 `SKILL.md`
- [ ] Spec 模式单独评估规范文件中的每个测试用例，并针对 SKILL.md 及其 references/ 文件评估技能规范的静态断言
- [ ] 每种模式都能报告 NOT ASSESSED——static 模式中按技能，spec 模式中按断言和总体，category 模式中针对缺失的评分标准部分
- [ ] Audit 模式覆盖所有技能和代理（不只是单一类别）
- [ ] Spec 和 category 模式既接受代理名称也接受技能名称
- [ ] Category 模式读取 quality-rubric.md 以获取标准（而非硬编码）
- [ ] Static 和 audit 模式不写入任何内容；spec 和 category 模式仅在“May I write”/“May I update”批准后写入
- [ ] 在 spec FAIL 后，建议审查失败的断言并更新技能或代理，或更新规范

---

## 覆盖说明

- skill-test 技能是自指的（它可以测试自身）。为避免测试设计中的无限递归，
  skill-test 自身 SKILL.md 的 static 模式用例未单独进行夹具测试。
- 具体的 7 项结构检查定义在技能正文中；此处仅单独测试 Check 4
  （写入前询问），因为它的逻辑最细致。单技能 NOT ASSESSED 裁决遵循用例 7 的
  按技能规则；未单独测试。
- Audit 模式计数是近似值——技能和代理的确切数量会
  随系统增长而变化；夹具中的数字是示意性的。
- 命名总监门禁 ID 的规范用例会让代理针对
  `.claude/docs/director-gates/[gate-id].md` 进行评估；未单独进行夹具测试。
