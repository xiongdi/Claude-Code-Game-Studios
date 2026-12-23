---
name: test-evidence-review
description: "Quality review of test files and evidence — goes beyond existence, evaluates assertion coverage. ADEQUATE/INCOMPLETE/MISSING/NOT ASSESSED per story."
argument-hint: "[story-path | sprint | system-name]"
user-invocable: true
allowed-tools: Read, Glob, Grep, Write, Bash(bash "*/.claude/skills/test-evidence-review/../../hooks/yaml-helper.sh" resolve_config *), Bash(bash .claude/scripts/review-receipts.sh check *)
model: sonnet
---

!`bash "${CLAUDE_SKILL_DIR}/../../hooks/yaml-helper.sh" resolve_config --keys automation,workflow,qa.level,testing.strict`

**自动化模式**：解析 `modes.automation`（`project.local.yaml` →
`project.yaml` → 默认 `collaborative`）。每次 `AskUserQuestion` 调用和
每次文件写入都遵循 `.claude/docs/automation-modes.md`
（collaborative 始终询问 · guided 仅重大事项询问 · autonomous 记录并继续；
`automation_always_ask` 类别始终提示）。

**`qa.level` 和 `testing.strict`**（已在上面解析）决定本次审查可以将什么称为
阻塞项——与 `/story-done` 关闭故事所依据的规则相同，因此这里的 BLOCKING
项就是会阻止 `/story-done` 的项：
- **`qa.level: minimal`** 豁免测试。没有测试证据的 Logic、Integration 或 Config/Data 故事
  （对于 Config/Data，是没有冒烟报告）为
  `WAIVED (qa.level: minimal)`——而非 MISSING——且不产生任何 BLOCKING 项；
  确实存在的测试仍会被审查，但其缺口为 ADVISORY。Visual/Feel 和 UI 证据（保留的截图，以及
  Visual/Feel 签核）从不豁免。
- **按故事类型的门禁级别**：从解析出的块中取 `testing.strict.<type>`
  （Logic→`logic`，Integration→`integration`，Visual/Feel→`visual`，
  UI→`ui`，Config/Data→`config`）：`true` → BLOCKING，`false` → ADVISORY，`unset`
  → 纯布尔值 `testing.strict: true|false`（旧格式）适用于所有
  类型；否则采用 `.claude/docs/coding-standards.md` 中的默认门禁级别
  （Logic、Integration、Visual/Feel 和 UI 为 BLOCKING；Config/Data 为
  ADVISORY）。下文每个“BLOCKING”均指该故事类型的门禁级别。

# 测试证据审查

`/smoke-check` 验证测试文件**存在**且**通过**。本技能
更进一步——它审查这些测试和证据文档的**质量**。
一个存在且通过的测试文件仍可能遗漏关键行为。
一个存在的手动证据文档可能缺少关闭所需的签核。

**输出：** 摘要报告（在对话中）+ 可选的 `production/qa/evidence-review-[date].md`

**何时运行：**
- 在 QA 交接签核之前（`/team-qa` 第 5 阶段）
- 在任何测试质量存疑的故事上
- 作为里程碑审查的一部分，用于 Logic 和 Integration 故事质量审计

---

## 1. 解析参数

**模式：**
- `/test-evidence-review [story-path]` — 审查单个故事的证据
- `/test-evidence-review sprint` — 审查当前冲刺中的所有故事
- `/test-evidence-review [system-name]` — 审查某个史诗/系统中的所有故事
- 无参数 — 询问范围：“单个故事”、“当前冲刺”、“某个系统”

---

## 2. 加载范围内的故事

根据参数：

**单个故事**：直接读取故事文件。提取：故事类型、测试
证据部分、故事 slug、系统名称。

**冲刺**：读取 `production/sprints/` 中最近修改的文件；从冲刺计划中提取
故事文件路径列表。

**系统**：Glob `production/epics/[system-name]/story-*.md`。

> **如果解析出的范围包含零个故事，请在此停止。** 报告
> `NOT ASSESSED — no stories in scope`，说明搜索了哪个范围以及哪个
> 路径为空，并给出路由：没有冲刺文件 → `/sprint-plan new`（在 `workflow: minimal`
> 下没有冲刺，改用 `/test-evidence-review [epic-slug]`）；冲刺计划
> 未列出任何故事 → `/create-stories [epic-slug]`；`[system-name]` glob
> 未匹配到任何内容 → 说明该 glob。不要继续到第 3 节。
>
> **要守护空范围，而不仅仅是每个故事的未知。** 这里的判定
> 词汇——ADEQUATE / INCOMPLETE / MISSING——需要一个“无法检查”
> 值，否则一个无法验证的故事会获得一个声称有人验证过它的判定；
> 这正是 `NOT ASSESSED` 的用途。**但为每个故事的未知提供归宿
> 对空范围的未知毫无帮助。** 没有故事时，
> 第 6 节的报告会渲染一个空的摘要表，并以
> `BLOCKING items: 0 / ADVISORY items: 0` 结尾——这读起来像是*一切已审查，
> 都没问题*。本技能是故事关闭的门禁，而 `coding-standards.md` 将 Logic、
> Integration、Visual/Feel 和 UI 证据标记为 BLOCKING，因此虚假的干净会关闭无人
> 审查过的故事。

对于得到的故事集合，使用**针对性的章节 grep，而不是完整读取每个故事**来收集以下字段：
```
Grep pattern="## Test Evidence" glob="production/epics/**/story-*.md" output_mode="content" -A 8
Grep pattern="## Acceptance Criteria" glob="production/epics/**/story-*.md" output_mode="content" -A 15
```
- **故事类型**（Logic / Integration / Visual/Feel / UI / Config/Data）以及
  声明的证据路径——两者都位于 `## Test Evidence` 下，因此第一个 grep 的
  `-A 8` 会捕获它们。
- 验收标准列表——第二个 grep 中的 `## Acceptance Criteria` 块。
- 故事 slug（来自文件名）和系统（来自目录路径）——无需读取。
仅当故事的测试证据部分缺失或含糊时才完整读取该故事。
（在冲刺模式下，将 glob 限定到冲刺计划中的故事路径。）

---

## 3. 定位证据文件

对于每个故事，查找证据。**首先检查故事声明的证据路径**
——即第 2 节从其 `## Test Evidence` 部分捕获的路径。如果存在，就使用
它。仅当未声明路径或未找到时才回退到搜索：

**Logic 故事**：搜索引擎的单元测试根目录——`tests/unit/[system]/`
（Godot）、`Assets/Tests/EditMode/`（Unity）、`Source/<Module>/Private/Tests/`
（Unreal）；参见 `.claude/docs/directory-structure.md`——查找名称
包含故事 slug 或其系统的文件。测试文件按
`.claude/rules/test-standards.md` 命名，不一定是 `[story-slug]_test.*`。

**Integration 故事**：同上，在集成根目录下（`tests/integration/[system]/`、
`Assets/Tests/PlayMode/` 或 Unreal 的测试根目录）
  - 同时检查 `production/qa/playtests/` 中提及该故事的试玩记录

**Visual/Feel 和 UI 故事**：Glob `production/qa/evidence/` 查找属于该故事的保留图像
（`*.png`、`*.jpg`、`*.gif`），以及
`[story-slug]-evidence.*`

**Config/Data 故事**：Glob `production/qa/smoke-*.md`（任何冒烟检查报告）

记录每个故事找到（路径）或未找到（缺口）的内容。

---

## 4. 审查自动化测试质量（Logic / Integration）

对于找到的每个测试文件，读取并评估：

### 断言覆盖

统计不同断言的数量（包含 assert、expect、
check、verify 或引擎特定断言模式的行）。断言数量低是
一个质量信号——每个测试函数只做 1 个断言的测试可能
无法覆盖预期行为的范围。

阈值：
- **每个测试函数 3+ 个断言** → 正常
- **每个测试函数 1-2 个断言** → 标记为可能单薄
- **0 个断言**（测试存在但没有断言）→ 标记为 BLOCKING（该故事
  类型的门禁级别；在 `qa.level: minimal` 下为 ADVISORY）——测试
  空洞地通过，什么也证明不了

### 边界情况覆盖

对于故事中每个包含数字、阈值
或“当 X 发生时”条件的验收标准：检查测试函数名或
测试体是否引用了该特定情况。

启发式：
- 在测试文件中 grep “zero”、“max”、“null”、“empty”、“min”、“invalid”、
  “boundary”、“edge”——出现任何一个都是积极信号
- 如果故事有带特定边界的 Formulas 部分：检查
  测试是否覆盖最小值/最大值

### 命名质量

测试函数名应描述：场景 + 预期结果。
各引擎的模式（`.claude/rules/test-standards.md`）：Godot
`test_[scenario]_[expected]`，Unity `[Scenario]_[Expected]`，Unreal
`<Project>.[System].[Scenario]`。

将命名笼统的函数（`test_1`、`test_run`、`testBasic`）标记为
**命名问题**——它们使失败更难诊断。

### 公式可追溯性

对于 GDD 有 Formulas 部分的 Logic 故事：检查测试
文件是否至少包含一个测试，其名称或注释引用了公式
名称或公式值。一个执行公式却未提及
其名称的测试在公式变化时更难维护。

---

## 5. 审查手动证据质量（Visual/Feel / UI）

对于找到的每个证据文档，读取并评估以下检查。

**UI 故事不需要证据文档。** 当它没有时，其保留的
截图就是证据：仅应用截图/产物完整性（故事更改的每个屏幕
的图像——某个标准只是导航到的屏幕，例如退出后的标题屏幕，
不需要自己的图像）和日期覆盖（图像的
日期）。UI 故事在这两项上为 ADEQUATE——绝不会因缺少文档、
其标准关联或签核而为 INCOMPLETE。

### 标准关联

证据文档应引用故事中的每个验收标准。
检查：证据文档是否包含每个标准（或清晰的改写）？
缺失的标准意味着某个标准从未被验证。

### 签核完整性

关闭故事所依据的内容遵循
`.claude/docs/coding-standards.md` 中的证据表——与 `/story-done` 在每个
`qa.level` 下应用的规则相同：
- **Visual/Feel**：证据文档（来自测试证据模板）必须
  每一签核行均为 `[x] Approved`。空白或缺失的行即为 INCOMPLETE。
- **UI**：不需要签核——保留的截图即可关闭它。如果存在签核则注明；
  绝不要因缺少签核而将 UI 故事标记为 INCOMPLETE。

### 截图 / 产物完整性

对于 Visual/Feel 故事：Glob `production/qa/evidence/` 查找属于该故事的保留图像
（`*.png`、`*.jpg`、`*.gif`）。描述视觉检查但未保留任何图像的文档为
INCOMPLETE——此门禁默认是 BLOCKING，而描述是断言而非证据。

对于 UI 故事：要求对每个涉及的屏幕保留相同的截图。
走查日志受欢迎但非必需。

### 证据早于其代码

对于每个有保留图像的故事，运行
`bash .claude/scripts/review-receipts.sh check production/qa/evidence/[story-slug]/stamp.txt`。
将每个 `CHANGED:` 或 `GONE:` 文件列为 POTENTIALLY STALE——它在
证据捕获后发生了变化。`RECEIPT: NONE`：说明“无时间戳”并使用下面的日期检查。
仅为报告行：它从不改变故事的判定。

### 日期覆盖

证据文档应有日期。如果日期早于故事
最后一次重大更改（启发式：与冲刺计划中的冲刺开始日期比较），
标记为 POTENTIALLY STALE——证据可能未覆盖最终
实现。

---

## 6. 构建审查报告

对于每个故事，分配一个判定：

| 判定 | 含义 |
|---------|---------|
| **ADEQUATE** | 测试/证据存在，通过质量检查，所有标准已覆盖 |
| **INCOMPLETE** | 测试/证据存在但有质量缺口（断言单薄、缺少签核） |
| **MISSING** | 对于在此 `qa.level` 下需要测试或证据的故事类型，未找到任何测试或证据 |
| **NOT ASSESSED** | 无法对该故事执行审查——见下文 |
| **WAIVED (qa.level: minimal)** | 在 `qa.level: minimal` 下没有测试证据的 Logic、Integration 或 Config/Data 故事——不要求测试，因此没有缺失；将其列为豁免 |

> **`NOT ASSESSED` 是必需的，它不是更温和的 `MISSING`。**
> 其他三个判定都假定审查实际运行过。`MISSING` 意味着
> *我查看了，那里什么也没有*——一个真实的、可报告的失败。它
> 绝不能用于*我无法查看*，那根本不是关于故事的发现。在以下情况使用 `NOT ASSESSED`：
>
> - 故事的**类型无法确定**，因此所需证据
>   未知（`.claude/docs/coding-standards.md` 中的类型→证据映射
>   是使任何其他判定有意义的前提）；
> - 证据路径已命名但**不可读或超出本次运行的范围**；
> - 故事文件本身无法解析。
>
> **按故事说明是上述哪种情况。** 读者无法对光秃秃的
> `NOT ASSESSED` 采取行动，而将其与 `MISSING` 分开的全部意义在于
> 两者有不同的修复方式：一个需要编写测试，另一个需要
> 给审查者访问权限或对故事进行分类。

整体冲刺/系统判定是所出现的最差故事判定，并且
**`NOT ASSESSED` 高于 `ADEQUATE`**：一次无法评估其部分
范围的运行并未确立该范围是充分的。它不高于
`INCOMPLETE` 或 `MISSING`——已知失败比未知更可操作，
将真实失败降级到访问问题之后会将其掩埋。`WAIVED`
低于 `ADEQUATE`：只有当范围内每个故事都被豁免时，整体判定才读作 WAIVED，
并且无论哪种情况报告都会列出每个被豁免的故事。

> 为什么这很重要：证据审查**是故事完成的门禁**，而
> `coding-standards.md` 将 Logic、Integration、Visual/Feel 和 UI 证据设为 BLOCKING。一个
> 无法表达“我无法检查”的判定
> 词汇表会迫使每个未知进入关于故事的三种断言之一——这就是一个无人
> 验证过的故事获得一个声称有人验证过的判定的方式。

```markdown
## Test Evidence Review

> **Date**: [date]
> **Scope**: [single story path | Sprint [N] | [system name]]
> **Stories reviewed**: [N]
> **Overall verdict**: ADEQUATE / INCOMPLETE / MISSING / NOT ASSESSED / WAIVED
> **qa.level**: [minimal | standard | full] — **testing.strict**: [the resolved per-type values, or "unset — coding-standards.md defaults"]

---

### Story-by-Story Results

#### [Story Title] — [Type] — [ADEQUATE/INCOMPLETE/MISSING/NOT ASSESSED/WAIVED]

**Test/evidence path**: `[path]` (found) / (not found)

**Automated test quality** *(Logic/Integration only)*:
- Assertion coverage: [N per function on average] — [adequate / thin / none]
- Edge cases: [covered / partial / not found]
- Naming: [consistent / [N] generic names flagged]
- Formula traceability: [yes / no — formula names not referenced in tests]

**Manual evidence quality** *(Visual/Feel/UI only)*:
- Criterion linkage: [N/M criteria referenced]
- Lead sign-off: [✓ approved | ✗ missing | deferred — reason] *(Visual/Feel only; a UI story needs none)*
- Artefacts: [screenshots present / missing / N/A]
- Freshness: [dated [date] — current / potentially stale]

**Issues**:
- BLOCKING: [description] *(prevents story-done)*
- ADVISORY: [description] *(should fix before release)*

---

### Summary

| Story | Type | Verdict | Issues |
|-------|------|---------|--------|
| [title] | Logic | ADEQUATE | None |
| [title] | Integration | INCOMPLETE | Thin assertions (avg 1.2/function) |
| [title] | Visual/Feel | INCOMPLETE | Lead sign-off missing |
| [title] | Logic | MISSING | No test file found |
| [title] | Logic | WAIVED | No test — waived at `qa.level: minimal` |

**BLOCKING items** (must resolve before story can be closed): [N]
**ADVISORY items** (should address before release): [N]
```

---

## 7. 写入输出（可选）

在对话中呈现报告。

询问：“我可以将此测试证据审查写入
`production/qa/evidence-review-[date].md` 吗？”

这是可选的——报告单独使用也有用。仅在用户
想要持久记录时才写入。

报告之后：

- 对于 BLOCKING 项：“这些必须在 `/story-done` 能将故事标记为
  Complete 之前解决。您想现在处理其中任何一项吗？”
- 对于单薄断言：“考虑运行 `/test-helpers [system]` 查看
  常见情况的脚手架断言模式。”
- 对于缺失签核：“需要 [role] 的手动签核。将
  `[evidence-path]` 分享给他们以完成签核。”

判定：**COMPLETE** — 证据审查完成。如果发现 BLOCKING 项，使用 CONCERNS。

---

## 协作协议

- **报告质量问题，不要修复它们**——本技能读取和评估；
  它不修改测试文件或证据文档
- **ADEQUATE 意味着足以发布，而非完美**——避免对
  功能正常且足够全面以提供信心的测试吹毛求疵
- **BLOCKING 与 ADVISORY 的区分很重要**——仅当
  缺口使某个故事标准真正未被验证时才标记 BLOCKING
- **写入前询问**——报告文件是可选的；写入前始终确认
