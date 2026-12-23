---
name: skill-test
description: "Validate skill files for structural compliance and behavioral correctness. Four modes: static linter, spec, category rubric, audit."
argument-hint: "static [skill-name | all] | spec [skill-or-agent-name] | category [skill-or-agent-name | all] | audit"
user-invocable: true
allowed-tools: Read, Glob, Grep, Write, Edit, Bash(bash "*/.claude/skills/skill-test/../../hooks/yaml-helper.sh" resolve_config *), Bash(bash .claude/scripts/agent-check.sh*), Bash(bash .claude/scripts/compat-inventory.sh*)
model: sonnet
---

!`bash "${CLAUDE_SKILL_DIR}/../../hooks/yaml-helper.sh" resolve_config --keys automation`

**自动化模式**：解析 `modes.automation`（`project.local.yaml` →
`project.yaml` → 默认 `collaborative`）。每次 `AskUserQuestion` 调用和
每次文件写入都遵循 `.claude/docs/automation-modes.md`
（collaborative 总是询问 · guided 仅重大事项询问 · autonomous 记录并继续；
`automation_always_ask` 类别始终提示）。

# Skill Test

验证技能（`.claude/skills/*/SKILL.md`）和代理（`.claude/agents/*.md`）
的结构合规性与行为正确性。无外部依赖——
完全在现有的技能/钩子/模板架构内运行。

**四种模式：**

| 模式 | 命令 | 用途 | Token 开销 |
|------|---------|---------|------------|
| `static` | `/skill-test static [name\|all]` | 结构检查器——每个技能 7 项合规检查，外加代理、委派和兼容性观察 | 低（约 1k/技能） |
| `spec` | `/skill-test spec [name]` | 行为验证器——评估技能或代理测试规范中的断言 | 中（每个约 5k） |
| `category` | `/skill-test category [name\|all]` | 类别评分标准——按类别专属指标检查技能或代理 | 低（每个约 2k） |
| `audit` | `/skill-test audit` | 覆盖率报告——技能、代理规范、上次测试日期 | 低（总计约 3k） |

**通过意味着什么。** 每种模式都只读取文件；没有一种会运行技能。`static`：
文件具备技能所需的结构，而非其行为正确。`spec`：仔细阅读，指令覆盖了每种情况，
而非 Claude 在运行时确实遵循它们。`category`：技能按书面内容满足其类别评分标准。
`audit`：哪些技能和代理有规范，以及各自上次检查的时间。技能的实际行为只有在运行时
才会显现：在项目的临时副本中，针对你使用的每个模型，在有技能和无技能的情况下，
发出真实请求（Anthropic 的 Agent Skills 最佳实践，“Build evaluations first”）。

---

## 阶段 1：解析参数

根据第一个参数确定模式：

- `static [name]` → 对一个技能运行 7 项结构检查，或对一个代理运行代理观察
- `static all` → 对所有技能运行 7 项结构检查（Glob `.claude/skills/*/SKILL.md`），外加对每个代理的观察
- `spec [name]` → 读取技能或代理及其测试规范，评估断言
- `category [name]` → 运行 `studio-tests/quality-rubric.md` 中类别专属的评分标准
- `category all` → 对每个技能以及目录中带有 `category:` 的每个代理运行类别评分标准
- `audit`（或无参数）→ 读取目录，列出所有技能和代理，显示覆盖率

如果参数无法识别，输出用法并停止。

**旧的规范文件夹。** Glob `CCGS Skill Testing Framework/catalog.yaml`。当它存在时，
先说明：“`CCGS Skill Testing Framework/` 在 1.2.0 中已重命名为 `studio-tests/`，
本技能只读取 `studio-tests/`。请移动你写在那里的任何规范；UPGRADING.md
（v1.1.3 → v1.2.0，`studio-tests/`）说明了方法。”然后继续使用 `studio-tests/`。

**在 `spec` 或 `category` 之前解析名称。** 在 `studio-tests/catalog.yaml` 中查找它：
`skills:` 下的条目是技能（`.claude/skills/[name]/SKILL.md`）；`agents:` 下的条目是代理
（`.claude/agents/[name].md`）。若目录中没有条目，则使用这两个文件中存在的那个。
只有当两者都不存在时，才报告“'[name]' 既不是 `.claude/skills/` 中的技能，也不是
`.claude/agents/` 中的代理。”并停止。一个同时也是普通单词的名称仍然是名称：
`/skill-test spec help` 测试的是 `/next-step` 技能，绝不是对本技能用法的请求。

这 7 项检查检查的是 SKILL.md 结构，因此仅适用于技能。给定代理名称时，`static`
只运行下面的观察：代理文件没有可检查的阶段或判定关键词。绝不要报告代理缺失。

---

## 阶段 2A：静态模式——结构检查器

对于每个被测试的技能，完整读取其 `SKILL.md` 及其 `references/` 文件夹中的每个文件，
并将它们作为一个技能运行全部 7 项检查——最长的技能会把每个阶段放在 `references/` 中。
frontmatter 检查（1、6 和 7）读取 `SKILL.md`。

### 检查 1——必需的 Frontmatter 字段
文件必须在 YAML frontmatter 块中包含以下全部内容：
- `name:`
- `description:`
- `argument-hint:`
- `user-invocable:`
- `allowed-tools:`

若缺少任何一项，则 **FAIL**。frontmatter 无法解析的文件同样在检查 1 中失败——
格式错误的 YAML 正是本检查要捕获的结构缺陷，而不是无法评估的文件；参见下面的
逐技能结果规则。

### 检查 2——多个阶段
技能必须具有 ≥2 个带编号的阶段标题。查找如下模式：
- `## Phase N` 或 `## Phase N:`
- `## N.`（带编号的顶级章节）
- 如果阶段未明确编号，则至少有 2 个不同的 `##` 标题

若找到的阶段类标题少于 2 个，则 **FAIL**。

### 检查 3——判定关键词

技能必须传达明确的结果。接受以下任意一种：

- **门禁 / 评审判定**——`PASS`、`FAIL`、`CONCERNS`、`APPROVED`、
  `BLOCKED`、`COMPLETE`、`READY`、`COMPLIANT`、`NON-COMPLIANT`
- **继续 / 终止判定**——`PROCEED`、`PIVOT`、`KILL`、`GO`、`NO-GO`
- **严重程度等级**——`CRITICAL`、`HIGH`、`MEDIUM`、`LOW`。审计类技能按严重程度
  对发现进行排序，而不是对整个运行给出单一判定。

若一个都不存在，**并且**该技能会产生评估——其描述或正文承诺进行评审、审计、检查、
门禁或就绪判断——则 **FAIL**。

若一个都不存在，且技能的输出是产物或值而非判断，则 **WARN**（绝不 FAIL）。
`/project-settings` 是参考案例：它打印并写入配置，没有可给出的判定。不要为了满足
本检查而编造一个。

> 更窄的列表——仅门禁判定，其他一律硬性 FAIL——会因并非技能自身过错的原因错误地
> 判定技能失败：`/prototype` 和 `/vertical-slice` 在自己的描述中声明了
> `PROCEED`/`PIVOT`/`KILL`，`/adopt` 和 `/security-audit` 按严重程度排序，而
> `/project-settings` 按设计就没有判定。对合法模式产生误报的检查器会失去信任。

### 检查 4——协作协议语言
技能必须包含写入前询问的语言。查找：
- `"May I write"`（规范形式）
- 文件写入指令附近的 `"before writing"` 或 `"approval"`
- 同一章节内彼此靠近的 `"ask"` + `"write"`

若缺失则 **WARN**（某些只读技能合理地跳过此项）。
若 `allowed-tools` 包含 `Write` 或 `Edit`，但未找到写入前询问的语言，则 **FAIL**。

### 检查 5——下一步交接
技能必须以推荐的下一步操作或后续路径结尾。查找：
- 提及另一个技能的最终章节（例如 `/story-done`、`/gate-check`）
- “Recommended next”或“next step”措辞
- “Follow-Up”或“After this”章节

若缺失则 **WARN**。

### 检查 6——Fork 上下文复杂度
如果 frontmatter 包含 `context: fork`，技能应具有 ≥5 个阶段标题
（`##` 级别或带编号的 Phase N 标题）。Fork 上下文用于复杂的多阶段技能；
简单技能不应使用它。

若设置了 `context: fork` 但找到的阶段少于 5 个，则 **WARN**。

### 检查 7——Argument Hint 合理性
`argument-hint` 必须非空。如果技能正文提及多个模式（例如“Mode A | Mode B”），
提示应反映它们。将提示与第一阶段“Parse Arguments”章节交叉核对。

若提示为 `""`，或文档化的模式与提示不匹配，则 **WARN**。

### 代理与委派观察（不计分）

对技能运行 `bash .claude/scripts/agent-check.sh --skill [name]`，
对代理运行 `bash .claude/scripts/agent-check.sh --agent [name]`，或在 `static all`
时运行一次 `bash .claude/scripts/agent-check.sh`。它打印观察结果，绝不给出判定，
此处任何内容都不会改变技能的判定。在 `Observations:` 下报告它们，并逐项判断：

- **`DELEGATION:`** 技能中将工作交给代理的部分。阅读它并说明简报是否给出了目标、
  输出格式、工具和来源以及边界，以及它交给代理的是仅需几次工具调用的工作，还是
  对技能自身工作的复查。其 `markers:` 是显示查看位置的词数，而非评分。
- **`AGENT:`** 所设置的模型、努力程度和轮次限制，以及描述旁边的工具：指出描述中的
  工作不需要的任何工具。
- **`NOTE:`** 无法解析的 frontmatter；`asks-user`（代理没有提问工具，因此其问题
  应放在报告末尾）；被忽略或作用超出其说明的设置（`agent-type-list`、
  `preload-off`、`disallowed-specifier`、`memory-grants`）。
- **`OVERLAP:`** 两个共享特征词的描述：说明每个是否仍能单独识别其代理，或者
  哪个请求会到达错误的代理。

如果脚本无法运行，写 `Observations: not run (<reason>)`。绝不要省略该章节：
缺失的章节读起来与干净的结果相同。

### 兼容性观察（不计分）

对技能运行 `bash .claude/scripts/compat-inventory.sh --skill [name]`，
对代理运行 `bash .claude/scripts/compat-inventory.sh --agent [name]`，或在
`static all` 时运行一次 `bash .claude/scripts/compat-inventory.sh`。每个 `FOUND:`
行都是文件依赖仅 Claude Code 提供的某个功能的位置，并带有其功能：questions、
subagents、skill-loading、shell-lines、arguments、frontmatter、instructions、
hooks、settings 或 tools。Claude Code 运行所有这些功能，因此没有一个是缺陷，
也没有一个会改变判定。在 `Compatibility:` 下报告它们，每个功能一行，包含其构造
和行号；对于 `static all`，改为给出按功能统计的 `COUNT:` 总数。`NOT FOUND:`
行表示该名称未匹配任何文件：请说明这一点。如果脚本无法运行，写
`Compatibility: not run (<reason>)`。

---

### 静态模式输出格式

对于单个技能：
```
=== Skill Static Check: /[name] ===

Check 1 — Frontmatter Fields:    PASS
Check 2 — Multiple Phases:       PASS (7 phases found)
Check 3 — Verdict Keywords:      PASS (PASS, FAIL, CONCERNS)
Check 4 — Collaborative Protocol: PASS ("May I write" found)
Check 5 — Next-Step Handoff:     WARN (no follow-up section found)
Check 6 — Fork Context Complexity: PASS (8 phases, context: fork set)
Check 7 — Argument Hint:         PASS

Observations (not scored):
  Delegation, "Phase 3: Implementation" (line 202): ux-designer, ui-programmer.
    The brief names the output file and limits but no sources to read.

Compatibility (not scored):
  questions: AskUserQuestion (lines 13, 88) · shell-lines: shell-line (line 10)
  frontmatter: allowed-tools, argument-hint, model, user-invocable (lines 4-7)

Verdict: WARNINGS (1 warning, 0 failures)
Recommended: Add a "Follow-Up Actions" section at the end of the skill.
```

对于单个代理，没有判定，只有观察：
```
=== Agent Static Check: qa-lead ===

Model: inherit · Effort: unset · Turn limit: 20
Tools: Read, Glob, Grep, Write, Edit, Bash. Fits the job (it writes test plans).
Observations (not scored):
  asks-user (lines 31, 52): tells the agent to get approval before writing.
  overlap with qa-tester (creation, regression, test): each still singled out.
Compatibility (not scored):
  frontmatter: tools, tools-string, model, maxTurns (lines 4-6)
```

WARN 或 FAIL 行会在括号中说明其原因，任何非 COMPLIANT 的判定都以一行
`Recommended:` 结尾，指出修复方法。

单技能的 `Verdict:` 是四个值之一，与 `static all` 的 Result 列相同：
**COMPLIANT**（无警告、无失败）、**WARNINGS**（有警告、无失败）、
**NON-COMPLIANT**（任何 FAIL），或 **NOT ASSESSED**（文件无法读取或解析，
或其检查无法运行——说明原因）。

对于 `static all`，生成汇总表，然后列出任何不合规的技能：
```
=== Skill Static Check: All 75 Skills ===

Skill                  | Result       | Issues
-----------------------|--------------|-------
gate-check             | COMPLIANT    |
design-review          | COMPLIANT    |
story-readiness        | WARNINGS     | Check 5: no handoff
...

Summary: 48 COMPLIANT, 3 WARNINGS, 1 NON-COMPLIANT, 1 NOT ASSESSED
Aggregate Verdict: N WARNINGS / N FAILURES / N NOT ASSESSED

Agents (observations, not scored): 49 read
  asks-user: N agents · agent-type-list: N · preload-off: N · frontmatter: N
  Overlap pairs: [each pair, with whether both are still singled out]
  Delegation blocks: N in N skills; [the ones whose brief lacks a part]

Compatibility (not scored): N FOUND lines in N of N files read
  [feature]: [construct] N files, N hits; ...   (one line per feature)
```

**`NOT ASSESSED` 在这里是逐技能的结果，而不仅仅是汇总行。** 文件缺失或
以其他方式不可读（权限、未找到），以至于任何检查都无法开始的技能，报告为
`NOT ASSESSED` 并说明原因——绝不要从表中省略，也绝不要计为 COMPLIANT。
其排序**高于 COMPLIANT**，**低于 WARNINGS 和 NON-COMPLIANT**。文件*确实*被读取
但 frontmatter 无法解析是另一种情况：检查 1 在其上失败（见上文），因此报告为
**NON-COMPLIANT**，而非 NOT ASSESSED——缺陷在技能中，而不在检查器对它的访问中。

**并且说明分母。** 标题中的 `All 75 Skills` 必须是实际检查的数量，而不是存在的
数量：只要两者不同，就报告 `[N] of [M] skills checked`。汇总的计数悄悄加起来
少于其自身标题，正是本技能应当在他人身上捕获的失败。

静态模式下不写入文件。

---

## 阶段 2B：规范模式——行为验证器

### 步骤 1——定位文件

使用阶段 1 中解析的技能或代理文件。
从 `studio-tests/catalog.yaml` 查找规范路径——使用匹配的 `skills:` 或 `agents:`
条目上的 `spec:` 字段。

如果任一缺失：
- 技能或代理缺失：阶段 1 的消息。
- 目录中缺少规范路径：“No spec path set for '[name]' in catalog.yaml.”
- 在路径处未找到规范文件：“Spec file missing at [path]. Run `/skill-test audit`
  to see coverage gaps.”

### 步骤 2——读取两个文件

完整读取技能——其 `SKILL.md` 及其 `references/` 文件夹中的每个文件——或代理文件，
以及测试规范文件。

### 步骤 3——评估断言

**针对运行它的模型所能看到的内容进行评估。** 技能在会话中运行，生成的代理在其
自己的上下文中运行，两者都加载了项目的 `CLAUDE.md` 以及它通过 `@path` 行导入的
每个文件（生成的代理会逐字引用 `coordination-rules.md` 而无需读取它）。
也要读取这些文件。其中陈述的规则对每个技能和代理都有效——引用其来源文件。
如果技能或代理自身的文件与之矛盾，则以自身文件为准：它是更具体的指令。

**对于代理**，规范的各章节针对代理文件进行评估——以及针对其 frontmatter 在
`skills:` 下列出的每个技能，Claude Code 在启动时会将它们加载到代理中：

- **静态断言**——对照代理的 frontmatter 和正文检查每一项。命名了字面值
  （`model:` 别名、frontmatter 键、工具名称）的断言是与文件的精确比较：
  `model: inherit` 不满足“Model tier is `sonnet`”，近似匹配是 FAIL，绝不是 PARTIAL。
- **测试用例**——按照下面评估技能用例的相同方式，对照代理的书面指令评估每个用例的
  预期行为。命名了门禁 ID（`LP-FEASIBILITY`、`CD-PILLARS` 等）的用例就是该门禁的
  调用：生成它的技能会让代理先读取 `.claude/docs/director-gates/[gate-id].md`，
  因此该文件的 Prompt 和 Verdicts 就是该用例中代理的指令——也要读取它。
- **重定向和升级用例**——代理被要求做另一个角色负责的工作，或遇到它无法解决的冲突。
  当已加载的 `coordination-rules.md` 覆盖了该步骤——规则 2（不在其领域外做约束性
  决定）、规则 3（将冲突升级给共同的父级）或规则 5（未经委派不触碰其目录外的文件）
  ——**并且**代理自身的文件在其协作者、委派、升级或“must not”列表中命名了负责的
  角色时，该用例即满足。引用两者；不要要求代理用自己的话重述重定向。当代理的文件
  声称该工作属于自己，或没有已加载的文件命名其归属时，则为 FAIL。
- **协议合规**——使用规范自身的 `## Protocol Compliance` 列表代替下面的四项技能检查。

**对于技能**，以相同方式对照技能的 frontmatter 和正文（`SKILL.md` 及其
`references/` 文件）检查规范的每项**静态断言**；字面值是精确比较。
`/skill-test static` 只运行其 7 项固定检查，因此规范自身的静态行——判定关键词、
阶段、在指定文件前的“May I write”——在此处评估，否则无处评估。

本步骤的其余部分同样适用于技能和代理。

对于规范中的每个**测试用例**：

1. 阅读**Fixture**描述（项目文件的假定状态）
2. 阅读**Expected behavior**步骤
3. 阅读每个**Assertion**复选框

没有 **Fixture** 的用例将其 **Input** 作为 fixture；没有 **Assertions** 列表的用例
将每个 **Expected behavior** 项目符号视为断言——大多数代理规范都是这样写的，
用例判定不会仅仅因为没有单独的检查清单而变得未定义。

对于每个断言，评估技能的书面指令在给定 fixture 状态下若被正确遵循，是否会满足它。
这是由 Claude 评估的推理检查，而非代码执行。

标记每个断言：
- **PASS**——技能指令明确满足此断言
- **PARTIAL**——技能指令部分处理了它，但存在歧义
- **FAIL**——给定 fixture，技能指令不会满足此断言
- **NOT ASSESSED**——该断言完全无法评估：它命名了规范从未定义的 fixture 状态，
  依赖于任何静态读取都无法确定的运行时行为，或引用了不存在的文件或章节
  （文件仅仅对该行为保持沉默是 FAIL 或 PARTIAL，而非此项）。其排序
  **高于 PASS**（无人能评估的断言尚未被满足），**低于 PARTIAL 和 FAIL**
  （有人识别出的歧义比无人能触及的歧义更可操作）。不要因为技能“大概”会处理
  而将无法评估的断言判定为 PASS——该判断正是规范存在所要取代的。

对于技能的**协议合规**章节（始终存在），按照评估用例断言的完全相同方式，对照
技能的文件评估规范自身列表的每一行——PASS、PARTIAL、FAIL 或 NOT ASSESSED。
规范会在那里放置没有用例重复的规则（“covered by the protocol compliance
assertions above”），因此未被评估的列表就是一组无人检查的规则。这四项检查是
底线，在列表尚未覆盖它们时添加：
- 检查技能是否在文件写入前要求“May I write”
- 检查技能是否在请求批准前呈现发现
- 检查技能是否以推荐的下一步结尾
- 检查技能是否避免未经批准自动创建文件

### 步骤 4——生成报告

```
=== Skill Spec Test: /[name] ===
Date: [date]
Spec: studio-tests/skills/[category]/[name].md

Static Assertions:
  [PASS] [assertion text]
  [NOT ASSESSED] [assertion text]
     Reason: [why it could not be evaluated]

Case 1: [Happy Path — name]
  Fixture: [summary]
  Assertions:
    [PASS] [assertion text]
    [FAIL] [assertion text]
       Reason: The skill's Phase 3 says "..." but the fixture state means "..."
  Case Verdict: FAIL

Case 2: [Edge Case — name]
  ...
  Case Verdict: PASS

Protocol Compliance:
  [PASS] Uses "May I write" before file writes
  [PASS] Presents findings before asking approval
  [PARTIAL] No explicit next-step handoff at end

Overall Verdict: FAIL (1 case failed, 1 protocol line partial)
```

用例判定是其断言中最差的结果，总体判定是静态断言、用例和协议合规中最差的结果，
顺序为：FAIL、PARTIAL、NOT ASSESSED、PASS。无人能评估的断言会使总体结果无法读作
PASS。

对于代理，标题为 `=== Agent Spec Test: [name] ===`，`Spec:` 是其在
`studio-tests/agents/` 下的路径，并且 `Static Assertions:` 块位于 Case 1 之前。

### 步骤 5——提议写入结果

“May I write these results to `studio-tests/results/skill-test-spec-[name]-[date].md`
and update `studio-tests/catalog.yaml`?”

如果同意：
- 将结果文件写入 `studio-tests/results/`
- 更新 `studio-tests/catalog.yaml` 中技能或代理的条目：
  - `last_spec: [date]`
  - `last_spec_result: PASS|PARTIAL|FAIL|NOT ASSESSED`——即总体判定

---

## 阶段 2D：类别模式——评分标准评估

### 步骤 1——定位技能和类别

使用阶段 1 中解析的技能或代理文件。
在 `studio-tests/catalog.yaml` 中查找其 `skills:` 或 `agents:` 条目上的 `category:`
字段。

如果两个文件都不存在：阶段 1 的消息。
如果没有 `category:` 字段：“No category assigned for '[name]' in catalog.yaml.
Add `category: [name]` to its entry first.”

对于 `category all`：收集每个带有 `category:` 字段的技能和代理并逐一处理，
在单独的表中报告技能和代理。
`category: utility` 技能仅按 U1（静态检查通过）和 U2（如适用，门禁模式正确）评估
——U1 跳到静态模式。
对照 `.claude/skills/*/SKILL.md` 和 `.claude/agents/*.md`（审计模式的步骤 2 glob）
进行交叉核对：按名称列出任何目录中缺失的技能或代理，或已编入目录但没有
`category:` 的，标记为 **NOT ASSESSED**——绝不要从运行中悄悄排除。

### 步骤 2——读取评分标准章节

读取 `studio-tests/quality-rubric.md`。
提取与类别匹配的章节（例如 `### gate`、`### team`；代理的类别位于
`## Agent Categories` 下，例如 `### director`）。
如果评分标准中没有该类别的章节，结果为 **NOT ASSESSED**：说明缺失的章节，
绝不要借用其他类别的指标。

### 步骤 3——读取技能

完整读取技能的 `SKILL.md` 及其 `references/` 文件夹中的每个文件，或代理的
`.claude/agents/[name].md`，以及阶段 2B 步骤 3 描述的项目上下文——由 `CLAUDE.md`
或其导入文件中的规则满足的指标即为满足，并引用该文件。其关于重定向和升级用例的
规则也决定领域、推迟和升级指标（D2、D3、L2、S1–S3、O2）。

### 步骤 4——评估评分标准指标

对于类别评分标准表中的每个指标：
1. 检查技能或代理的书面指令是否明确满足该标准
2. 标记 PASS、FAIL、WARN 或 NOT ASSESSED（指标无法评估——说明原因）
3. 对于 FAIL/WARN/NOT ASSESSED，指出文本中的确切差距（引用相关章节、指出其缺失，
   或说明无法评估的内容）

### 步骤 5——输出报告

对于代理，标题为 `=== Agent Category Check: [name] ([category]) ===`。

```
=== Skill Category Check: /[name] ([category]) ===

Metric G1 — Review mode read:      PASS
Metric G2 — Director panel width:  FAIL
  Gap: Phase 3 spawns only CD-PHASE-GATE at `workflow: full`; TD-PHASE-GATE, PR-PHASE-GATE, AD-PHASE-GATE absent
Metric G3 — Lean mode: PHASE-GATE only: PASS
Metric G4 — Solo mode: no directors:    PASS
Metric G5 — No auto-advance:       PASS

Verdict: FAIL (1 failure, 0 warnings)
Fix: Size the Phase 3 panel from `modes.workflow` — PR at `minimal`, TD + PR at
     `standard`, all four at `full` — and name any perspective a narrower panel leaves out.
```

类别判定，首个匹配者胜出：任何指标失败时为 **FAIL**；否则任何指标警告时为
**WARNINGS**；否则任何指标无法评估（评分标准章节缺失、文件不可读）时为
**NOT ASSESSED**；否则所有指标通过时为 **PASS**——与静态模式和规范模式的排序相同。
它在目录中为 `last_category_result`。

### 步骤 6——提议更新目录

“May I update `studio-tests/catalog.yaml` to record this category check
(`last_category`, `last_category_result`) for [name]?”

---

## 阶段 2C：审计模式——覆盖率报告

### 步骤 1——读取目录

读取 `studio-tests/catalog.yaml`。如果缺失，注明目录尚不存在（首次运行状态）。

### 步骤 2——枚举所有技能和代理

Glob `.claude/skills/*/SKILL.md` 获取完整的技能列表。
从每个路径提取技能名称（目录名）。

Glob `.claude/agents/*.md` 获取完整的代理列表——仓库本身而非目录才是被覆盖的集合
（`.claude/rules/skill-authoring.md` §5：门禁推导其覆盖集合，而非枚举它）。
将两个 glob 与目录的 `skills:`/`agents:` 条目比较，并按名称报告任何目录中缺失的
技能或代理，使未编入目录的项无法悄悄遗漏。
跳过旧名称别名（`changelog`、`help`、`settings`，各自描述为“Old name of …”）：
它们不在目录中，也不是缺口。

### 步骤 3——构建技能覆盖率表

对于每个技能：
- 检查规范文件是否存在（使用目录中的 `spec:` 路径，或 glob `studio-tests/skills/*/[name].md`）
- 从目录查找 `last_static`、`last_static_result`、`last_spec`、`last_spec_result`、
  `last_category`、`last_category_result`、`category`（或标记为“never”/“—”，
  如果不在目录中）
- 优先级来自目录的 `priority:` 字段（critical/high/medium/low）

### 步骤 3b——构建代理覆盖率表

对于目录 `agents:` 章节中的每个代理：
- 检查规范文件是否存在（使用目录中的 `spec:` 路径，或 glob `studio-tests/agents/*/[name].md`）
- 从目录查找 `last_spec`、`last_spec_result`、`last_category`、
  `last_category_result`、`category`

### 步骤 4——输出报告

```
=== Skill Test Coverage Audit ===
Date: [date]

SKILLS (75 total)
Specs written: 75 (100%) | Never static tested: 75 | Never category tested: 75

Skill                  | Cat      | Has Spec | Last Static | S.Result | Last Cat | C.Result | Priority
-----------------------|----------|----------|-------------|----------|----------|----------|----------
gate-check             | gate     | YES      | never       | —        | never    | —        | critical
design-review          | review   | YES      | never       | —        | never    | —        | critical
...

AGENTS (49 total)
Agent specs written: 49 (100%)

Agent                  | Category   | Has Spec | Last Spec   | Result | Last Cat | C.Result
-----------------------|------------|----------|-------------|--------|----------|----------
creative-director      | director   | YES      | never       | —      | never    | —
technical-director     | director   | YES      | never       | —      | never    | —
...

Top 5 Priority Gaps (skills with no spec, critical/high priority):
(none if all specs are written)

Skill coverage:  75/75 specs (100%)
Agent coverage:  49/49 specs (100%)
```

审计模式下不写入文件。

提议：“Would you like to run `/skill-test static all` to check structural
compliance across all skills? `/skill-test category all` to run category rubric
checks? Or `/skill-test spec [name]` to run a specific behavioral test?”

---

## 阶段 3：推荐的下一步

任何模式完成后，提供上下文相关的后续建议：

- 在 `static [name]` 之后：“Run `/skill-test spec [name]` to validate behavioral
  correctness if a test spec exists.”
- 在 `static all` 出现失败之后：“Address NON-COMPLIANT skills first. Run
  `/skill-test static [name]` individually for detailed remediation guidance.”
- 在 `spec [name]` PASS 之后：“Update `studio-tests/catalog.yaml` to record this
  pass date. Consider running `/skill-test audit` to find the next spec gap.”
- 在 `spec [name]` FAIL 之后：“Review the failing assertions and update the skill
  or agent, or the test spec, to resolve the mismatch.”
- 在 `audit` 之后：“Start with the critical-priority gaps. Use the spec template
  at `studio-tests/templates/skill-test-spec.md` (agents:
  `agent-test-spec.md`) to create new specs.”
