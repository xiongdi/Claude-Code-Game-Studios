---
name: onboard
description: "Onboarding doc for a new contributor or agent — project state, conventions, priorities relevant to the specified role."
argument-hint: "[role|area]"
user-invocable: true
allowed-tools: Read, Glob, Grep, Write, Bash(bash "*/.claude/skills/onboard/../../hooks/yaml-helper.sh" resolve_config *)
model: haiku
---

!`bash "${CLAUDE_SKILL_DIR}/../../hooks/yaml-helper.sh" resolve_config --keys automation`

**自动化模式**：解析 `modes.automation`（`project.local.yaml` →
`project.yaml` → 默认 `collaborative`）。每次 `AskUserQuestion` 调用和
每次文件写入都遵循 `.claude/docs/automation-modes.md`
（collaborative 始终询问 · guided 仅重大事项询问 · autonomous 记录并继续；
`automation_always_ask` 类别始终提示）。

# 入职引导

## 输入不足——在生成任何报告之前先检查这一点

**如果本技能所需的输入不存在，答案就是"无法运行"——
而不是一份填好的报告。** 先检查，若检查失败则停止。

1. 列出本技能读取的输入（数据文件、先前的报告、性能分析器输出、
   测试结果、注册表、源代码）。
2. 对每一项记录 `FOUND` 或 `ABSENT`——而不是"假定存在"。
3. 如果某个章节所需的任何输入为 ABSENT，该章节就是
   **`NOT ASSESSED — NO DATA`**。不要估算它，不要从相邻的产物推断它，
   也不要留下一个必须由下一个读模板的人来填写的单元格。
4. 如果**所有**必需输入均为 ABSENT，则停止，并将
   **`NOT ASSESSED — NO DATA`** 作为整个结论报告，同时说明缺失了什么以及
   哪个技能会产出它。

**`NOT ASSESSED` 的结论是一种成功。** 当没有数据时，它是对
"数据说明了什么？"这一问题的正确且有价值的回答。它防止的失败模式很
具体：一个结论枚举中没有"无法运行"状态的报告会产生
**虚假的通过结果**——资产审计在一个既无资产也无标准的项目上返回 COMPLIANT，
或者性能分析在零分析器数据且从未设定预算的情况下报告"相对 16.67ms 预算有 >99% 余量"。

**证据的缺失永远不是缺失的证据。** 一次扫描因为没有文件可扫描而找不到匹配项，
并没有验证任何东西。要说明发生的是这两种情况中的哪一种——读者无法从
一个绿色的结果中分辨出来。

---

## 阶段 1：加载项目上下文

阅读 CLAUDE.md 以了解项目概览和标准。

如果指定了具体角色，则从 `.claude/agents/` 读取相关的智能体定义。

`CLAUDE.md` 和 `.claude/agents/` 随框架一同提供——没有技能会创建它们。如果其中任何一个缺失，请报告它从安装中缺失。

---

## 阶段 2：扫描相关区域

- 对于程序员：扫描代码根目录（按 `.claude/docs/code-root-resolution.md` 解析）以了解架构、模式、关键文件。根目录未解析意味着扫描未运行：它所供给的章节应读作 `NOT ASSESSED — code root unresolved`，绝不要猜测 `src/`
- 对于设计师：扫描 `design/` 以查找现有设计文档
- 对于叙事：扫描 `design/narrative/` 以查找世界观构建和故事文档
- 对于 QA：扫描 `tests/` 以查找现有测试覆盖（`/test-setup` 会创建它）
- 对于制作：扫描 `production/` 以查找当前冲刺和里程碑
- **未给出角色或区域**：进行总体介绍——列出 `design/`、
  `docs/architecture/`、`production/` 和代码根目录的顶层内容，读取
  `production/session-state/active.md`（如果存在），并说明指定角色会让下一轮更有针对性（例如 `/onboard programmer`）

阅读最近的变更（如果可用则使用 git log）以了解当前的推进势头。

---

## 阶段 3：生成入职文档

```markdown
# 入职引导：[角色/区域]

## 项目摘要
[用 2-3 句话概括这款游戏是什么以及它的当前状态]

## 你的角色
[该角色在此项目中做什么、主要职责、向谁汇报]

## 项目架构
[与该角色相关的架构概览]

### 关键目录
| 目录 | 内容 | 你的交互方式 |
|-----------|----------|-----------------|

### 关键文件
| 文件 | 用途 | 阅读优先级 |
|------|---------|--------------|

## 当前标准与约定
[来自 CLAUDE.md 和智能体定义中与该角色相关的约定摘要]

## 你所在区域的当前状态
[已经构建了什么、正在进行什么、接下来计划什么。按路径指明
阶段 2 发现了什么——对于设计师，即每份现有的 GDD 和设计文档——或者
说明它什么也没发现]

## 当前冲刺上下文
[团队现在正在做什么，以及对该角色的期望是什么]

## 关键依赖
[该角色最常与之交互的其他角色/系统]

## 常见陷阱
[在该区域会让新贡献者出错的事情]

## 首批任务
[建议的入门任务，以便熟悉情况并投入产出]

1. [先阅读这些文档]
2. [审阅这些代码/内容]
3. [从这个小任务开始]

## 需要提出的问题
[新贡献者为了完全熟悉情况应该提出的问题]
```

---

## 阶段 4：保存文档

向用户展示入职文档。

询问："我可以将其写入 `production/onboarding/onboard-[role]-[date].md` 吗？"

如果同意，则写入该文件，必要时创建目录。

---

## 阶段 5：后续步骤

结论：**COMPLETE**——入职文档已生成。

- 在新贡献者的首次会话之前，将入职文档分享给他们。
- 运行 `/sprint-status` 向新贡献者展示当前进度。
- 如果贡献者需要关于下一步做什么的指导，运行 `/next-step`。
