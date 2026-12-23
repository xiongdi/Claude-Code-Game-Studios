---
name: code-review
description: "Architectural review of written code: coding standards, SOLID, testability, performance."
argument-hint: "[path-to-file-or-directory]"
user-invocable: true
allowed-tools: Read, Glob, Grep, Bash(git log *), Agent, AskUserQuestion, Bash(bash "*/.claude/skills/code-review/../../hooks/yaml-helper.sh" resolve_config *)
model: sonnet
---

!`bash "${CLAUDE_SKILL_DIR}/../../hooks/yaml-helper.sh" resolve_config --keys automation`

# 代码审查



每个问题都遵循 `.claude/docs/automation-modes.md`
（协作模式始终询问 · 引导模式仅重大问题询问 · 自主模式记录并继续；
`automation_always_ask` 类别始终提示）。

## 输入不足——在生成任何报告之前先检查这一点

**如果本技能所需的输入不存在，答案就是"无法运行"——
而不是一份填好的报告。** 先检查，如果检查失败就停止。

1. 列出本技能读取的输入（数据文件、先前的报告、性能分析器输出、
   测试结果、注册表、源代码）。
2. 对每一项记录 `FOUND` 或 `ABSENT`——而不是"假定存在"。
3. 如果某个章节所需的任何输入为 ABSENT，该章节就是
   **`NOT ASSESSED — NO DATA`**。不要估算它，不要从相邻的产物推断它，
   也不要留下一个必填单元格让下一个读模板的人去填。
4. 如果**所有**必需输入均为 ABSENT，则停止，并将
   **`NOT ASSESSED — NO DATA`** 作为整个结论报告，同时说明缺失了什么以及
   由哪个技能产出它。

**`NOT ASSESSED` 的结论是一种成功。** 当没有数据时，它是对
"数据说明了什么？"这一问题的正确且有价值的回答。它防止的失败模式很具体：
一个结论枚举中没有"无法运行"状态的报告会产生
**虚假的干净通过**——例如资产审计在一个既无资产也无标准的项目上返回 COMPLIANT，
或者性能剖析在零性能分析器数据且从未设定预算的情况下报告
"相对 16.67ms 预算有 >99% 余量"。

**没有证据永远不等于证据表明不存在。** 一次扫描因为没有文件可扫描而
找不到任何匹配，并没有验证任何东西。要说明发生了这两种情况中的哪一种——
读者无法从一个绿色的结果中分辨出来。

---

## 阶段 1：加载目标文件

完整读取目标文件。读取 CLAUDE.md 以获取项目编码标准。

---

## 阶段 2：识别引擎专家

从 `project.yaml` 读取 `specialists` 块；如果不存在，则回退到
`.claude/docs/technical-preferences.md` 的 `## Engine Specialists` 章节。注意：

- **主专家**——由 `engine.name` 推导出的 `<engine>-specialist`（Godot→`godot-specialist`、Unity→`unity-specialist`、Unreal→`unreal-specialist`、Web→`lead-programmer`）；用于架构和广泛的引擎关注点
- **语言/代码专家**——`specialists.code`——在审查项目主要语言文件时使用
- **着色器专家**——`specialists.shader`——在审查着色器文件时使用
- **UI 专家**——`specialists.ui`——在审查 UI 代码时使用

**值为 `null` 表示未设置——将该键视为不存在并跳过其
专家。绝不要把它当作代理名称来启动。** v1.0 迁移会为旧文件未命名的任何专家写入 `null`，
并且只要*一个*成员被设置就会写入整个块——因此一个只配置了代码
专家的项目会带有 `shader: null` 和 `ui: null`。配置读取器会为这些返回
四字符字符串 `"null"`，它非空，因此会被读作已配置。`null`、空值和缺失在这里是同一状态。

如果未配置引擎（`project.yaml` 中没有 `engine.name`，且 `technical-preferences.md` 显示 `[TO BE CONFIGURED]` 或缺失），则跳过引擎专家步骤。**在本次运行的输出中记录 ``Engine validation: NOT ASSESSED — no engine configured (`engine.name` unset in `project.yaml`)``。** 一个什么都不说的被跳过检查与一个通过的检查无法区分；读者无法判断引擎指导从未被寻求过。

---

## 阶段 3：ADR 合规性检查

**参数：** `/code-review [file(s)]` 可以选择性地将故事文件路径作为最后一个参数（例如 `/code-review Assets/Scripts/Combat/Attack.cs production/epics/combat/story-001.md`）。如果提供了故事路径，读取它以提取起支配作用的 ADR 引用。

按优先级顺序搜索 ADR 引用：
1. 故事文件（如果作为参数提供）
2. 实现文件顶部的头部注释
3. 引用这些文件的提交消息（`git log --oneline -- [file]`）

查找类似 `ADR-NNNN` 或 `docs/architecture/adr-` 的模式（不区分大小写）。

如果未找到 ADR 引用，注明："未找到 ADR 引用——ADR 合规性检查已跳过。要进行完整的 ADR 合规性审查，请提供故事路径：`/code-review [files] [story-path]`。"

对于每个被引用的 ADR，**只加载本检查所需的章节——绝不要无限制地完整读取。** 一份内容充实的 ADR 会超过 25k token 的读取上限，而一次被截断的读取唯一的补救办法是分页读取剩余部分——这是读取文件最昂贵的方式。使用与 `/dev-story` 和 `/create-stories` 相同的模式：

1. **映射标题**（开销小——仅行号）：用带行号的方式 grep ADR 中的 `^## `
2. **仅对 `## Decision` 和 `## Consequences` 进行有界读取**，使用行号设置 offset 和 limit 读取范围，使其在下一个标题开始处结束。如果标题映射为空（早于模板的非标准 ADR），则回退到一次完整读取；如果该读取在上限处被截断，则直接 grep 决策/后果内容，而不是分页读取剩余部分。

被引用的 ADR 文件缺失或无法读取，会使 ADR
合规性成为 `NOT ASSESSED — [ADR] could not be read`：要指明它。完全没有引用则是 `NO ADRS FOUND`，这是不同的结果。

根据这两个章节，对任何偏差进行分类：

- **ARCHITECTURAL VIOLATION**（BLOCKING）：使用了 ADR 中明确拒绝的模式
- **ADR DRIFT**（WARNING）：在没有使用被禁止模式的情况下，明显偏离所选方法
- **MINOR DEVIATION**（INFO）：与 ADR 指导的细微差异，不影响整体架构

---

## 阶段 4：标准合规性

识别系统类别（引擎、玩法、AI、网络、UI、工具）并评估：

- [ ] 公共方法和类有文档注释
- [ ] 每个方法的圈复杂度低于 10
- [ ] 没有方法超过 40 行（不包括数据声明）
- [ ] 依赖是注入的（游戏状态不使用静态单例）
- [ ] 配置值从数据文件加载
- [ ] 系统暴露接口（而非依赖具体类）

---

## 阶段 5：架构与 SOLID

**架构：**
- [ ] 正确的依赖方向（引擎 <- 玩法，而非反向）
- [ ] 模块之间没有循环依赖
- [ ] 适当的层分离（UI 不拥有游戏状态）
- [ ] 使用事件/信号进行跨系统通信
- [ ] 与代码库中已建立的模式一致

**SOLID：**
- [ ] 单一职责：每个类只有一个变更理由
- [ ] 开闭原则：可扩展而无需修改
- [ ] 里氏替换：子类型可替换基类型
- [ ] 接口隔离：没有臃肿的接口
- [ ] 依赖倒置：依赖抽象，而非具体实现

---

## 阶段 6：游戏特定关注点

- [ ] 帧率无关性（使用 delta time）
- [ ] 热路径（更新循环）中没有分配
- [ ] 适当的 null/空状态处理
- [ ] 在需要处保证线程安全
- [ ] 资源清理（无泄漏）

---

## 阶段 7：引擎审查与可测试性

本阶段最多启动**一个**辅助代理：下面的引擎审查者。
可测试性由你自己完成；绝不要启动 `qa-tester` 或第二个专家。

### 引擎审查（一个全新上下文的辅助代理）

如果配置了引擎，启动**一个**阶段 2 中主专家类型的辅助代理。它在
未编写该代码的上下文中进行审查；这就是它保持为辅助代理的原因。它的任务说明以字段形式列出：

- `files`：审查中的每个文件，各自带有其类型（代码、着色器、UI、引擎架构）
- `lens`：本技能的 `references/lens-engine.md` 的完整路径（本技能启动时的基础
  目录，然后是该路径），以及其块适用的已配置专家（`specialists.code`、`.shader`、`.ui`；`null`
  的会被排除，其文件归入主专家块）。辅助代理读取
  lens 文件：不要在这里加载它
- `engine`：`engine.name` 和 `engine.version`
- `return`：`helper-result/1`——`status`（done / blocked / not_assessed）、
  `conclusion`、`evidence`（每个发现一条：file:line、引用的代码、
  原因）、`actions_taken`（为空：它不写入任何内容）、`confidence`、`caveats`

在读取结果之前检查它是否包含这些字段；空或格式错误的结果
意味着引擎审查没有运行。

> **在报告每个引擎发现之前先验证它。不要未经检查就传递发现。**
> 对于每个发现，在报告中记录：
>
> - 它所指的**文件和行号**。
> - **证据**——引用的代码，或触发它的具体输入/状态。
> - **置信度**——`VERIFIED`（你自己检查过）或 `UNVERIFIED —
>   reviewer claim`（你无法检查）。
>
> 你无法验证的发现应报告为未验证或被丢弃，绝不能因为措辞自信
> 就被提升为缺陷。
>
> **为什么这是强制性的。** 审查者在推导时是可靠的，在诊断现有代码时则不可靠：
> 关于一个短函数的**错误**断言可能足够流畅，能通过粗略浏览，
> 而一个声称的 bug 在你枚举输入后可能就站不住脚了。

### 可测试性（由你自己完成）

对于逻辑和集成故事，对照故事的
`## QA Test Cases` 和 `## Acceptance Criteria` 检查实现：
- [ ] 所有测试钩子和接口是否都暴露了（没有隐藏在 private/internal 访问之后）？指出测试需要的方法以及它被隐藏在哪里。
- [ ] 每个 QA 测试用例是否都映射到可测试的代码路径？指出任何没有映射的。
- [ ] 是否有任何验收标准按当前实现无法测试（例如硬编码值、没有注入接缝）？
- [ ] 实现是否引入了 QA 测试用例未覆盖的边界情况？
- [ ] 是否有应该测试但没有测试的可观察副作用？

对于视觉/手感 和 UI 故事：检查 `## QA Test Cases` 中的手动验证步骤
按当前实现是否可实现——对于每个步骤，手动检查者需要达到的状态
是否真的可达，以及如何达到？

---

## 阶段 8：输出审查

```
## Code Review: [File/System Name]

### Engine Specialist Findings: [N/A — no engine configured / CLEAN / ISSUES FOUND]
[Findings from the engine review, or "No engine configured." if skipped]

### Testability: [N/A — no story path given / N/A — Visual/Feel or Config story / TESTABLE / GAPS / BLOCKING]
[Testability findings: test hooks, coverage gaps, untestable paths, new edge cases]
[If BLOCKING: implementation must expose [X] before tests in ## QA Test Cases can run]

### ADR Compliance: [NOT ASSESSED / NO ADRS FOUND / COMPLIANT / DRIFT / VIOLATION]
[List each ADR checked, result, and any deviations with severity]

### Standards Compliance: [X/6 passing]
[List failures with line references; a missing doc comment names the method or class]

### Architecture: [NOT ASSESSED / CLEAN / MINOR ISSUES / VIOLATIONS FOUND]
[List specific architectural concerns]

### SOLID: [NOT ASSESSED / COMPLIANT / ISSUES FOUND]
[List specific violations]

### Game-Specific Concerns
[List game development specific issues]

### Positive Observations
[What is done well -- always include this section]

### Required Changes
[Must-fix items before approval — ARCHITECTURAL VIOLATIONs always appear here]

### Suggestions
[Nice-to-have improvements]

### Verdict: [NOT ASSESSED / APPROVED / APPROVED WITH SUGGESTIONS / CHANGES REQUIRED]
```

选择结论，第一个匹配的优先：
- **CHANGES REQUIRED**——Required Changes 下的任何内容
- **NOT ASSESSED**——没有可审查的内容（上面的无数据路径）、引擎
  专家审查没有运行——未配置引擎，或引擎辅助代理
  结果为空或格式错误——或任何报告章节显示 `NOT ASSESSED`（ADR
  合规性中引用的 ADR 无法读取、架构、SOLID）；
  指明是哪一个。NOT ASSESSED 排在 CHANGES REQUIRED 之下，因为已知
  缺陷比被跳过的检查更可操作，并且排在两种批准之上：一个
  跳过了引擎检查的审查尚未批准该代码。（`NO ADRS
  FOUND` 不是 NOT ASSESSED：没有 ADR 可检查时，它不会阻止
  批准。）
- **APPROVED WITH SUGGESTIONS**——只有 Suggestions
- **APPROVED**——没有必需更改也没有建议

本技能是只读的——不写入任何文件。

---

## 阶段 9：后续步骤

询问：
- 提示："代码审查完成——结论：[NOT ASSESSED / APPROVED / APPROVED WITH SUGGESTIONS / CHANGES REQUIRED]。你希望如何继续？"（阶段 8 的结论，逐字照搬）
- 选项（根据结论调整）：
  - 如果 APPROVED：
    - `[A] 运行 /story-done 将故事标记为完成`
    - `[B] 到此为止`
  - 如果 APPROVED WITH SUGGESTIONS：
    - `[A] 应用建议，然后运行 /story-done`
    - `[B] 现在运行 /story-done——建议留待以后处理`
    - `[C] 到此为止`
  - 如果 CHANGES REQUIRED：
    - `[A] 修复问题并重新运行 /code-review`
    - `[B] 无论如何运行 /story-done，并记录例外`
    - `[C] 到此为止`
  - 如果 NOT ASSESSED：
    - `[A] 修复阻止审查的问题（给我指出代码、运行 /setup-engine，或修复无法读取的 ADR 引用），然后重新运行 /code-review`
    - `[B] 到此为止`

如果发现 ARCHITECTURAL VIOLATION：
- 如果该违规与**现有 ADR** 矛盾：修复实现以符合 `docs/architecture/[adr-file].md`。如果设计确实已改变，运行 `/architecture-decision` 以正式*修订*现有 ADR——不要创建与之竞争的 ADR。
- 如果被违反的模式**没有 ADR**：在修复代码之前运行 `/architecture-decision` 以记录正确的方法。
