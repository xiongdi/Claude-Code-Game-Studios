# 为 Claude Code Game Studios 做贡献

CCGS 是一个使用 Claude Code 进行独立游戏开发的协调框架。
欢迎贡献——包括缺陷修复、填补真实空白的新技能、代理改进以及钩子修复。不符合框架方向的 PR 将被关闭，且不会给出冗长的解释。

## 什么样的 PR 是好的

- **缺陷修复**——某处出了问题，这里是修复方案
- **新技能**——解决尚未被覆盖的工作流空白
- **改进**现有的代理、技能或钩子
- **文档更正**——错误的信息、失效的引用、过时的步骤

以 PR 形式提交的功能请求将被关闭。请改为提交 issue。

**本仓库不是什么：**
CCGS 是帮助你构建游戏的系统，而不是存放你用它所构建的游戏的地方。GDD、ADR、PRD、游戏概念、关卡设计、叙事文档，或 CCGS 为你的项目生成的任何其他产出，都不会在此合并——请将它们保留在你自己的仓库中。

## 不可协商的技术规则

以下这些内容如果你遗漏了，你的 PR 将被拒绝。

**技能文件**
- 技能位于 `.claude/skills/<name>/SKILL.md`——必须使用子目录格式。扁平的 `.md` 文件会被 Claude Code 静默忽略。
- SKILL.md 必须包含 YAML frontmatter：`name`、`description`、
  `argument-hint`、`allowed-tools` 和 `model`
- 模型层级：只读状态检查使用 `haiku`，多文档综合与阶段门控使用 `opus`，其余一切使用 `sonnet`

**钩子**
- 使用 `grep -E`——绝不要使用 `grep -P`（Perl 正则表达式在 Windows Git Bash 上会出错）
- 为未安装 `jq` 或 `python` 的系统包含回退方案
- 钩子在每次会话启动时都会运行——当不适用时，它们必须快速且优雅地退出（`exit 0`）

**代理**
- 新代理必须包含一个**协作协议**章节，描述该代理如何提问并将决策权交给用户
- 未经用户明确授权，代理不得修改其文档化领域之外的文件

**参考文档**
- 如果你的 PR 新增或更改了技能、代理或钩子，请更新对应的参考文档（agent-roster、skills-reference、hooks-reference 或 rules-reference）。新增内容却未更新索引的 PR 将被退回。

## 协作原则

CCGS 不是一个自主系统。每个工作流都遵循：
**提问 → 选项 → 决策 → 草稿 → 批准 → 写入**

技能和代理必须先询问再行动。未经用户明确确认，任何内容都不会写入文件。如果你的贡献中有代理单方面做出决策或写入文件，它不会被合并。

## 测试你的更改

在 Claude Code 会话中运行它，并确认端到端可用。对于技能，调用该技能并验证输出与技能声称的功能相符。对于钩子，触发相关事件并确认钩子正确触发且干净退出。

在你的 PR 描述中包含一段简短说明，描述你测试了什么以及输出是什么样的。

## 提交格式

使用 [Conventional Commits](https://www.conventionalcommits.org/)：

```
feat: add /retrospective skill for end-of-sprint reviews
fix: correct grep -P usage in session-start hook
docs: update skills-reference with new /qa-plan entry
```

类型：`feat`、`fix`、`docs`、`chore`、`refactor`、`test`

## PR 流程

- 你的 PR 将通过 CODEOWNERS 自动分配给维护者
- 评审在方便时进行——这是一个由单人维护的项目
- 如果你的 PR 开放数周仍无反馈，留一条提醒评论是可以的
- 已合并的贡献者会在发布说明中致谢

## 平台兼容性

CCGS 必须能在 Windows（Git Bash）、macOS 和 Linux 上运行。如果你的钩子或脚本使用了任何平台特定的内容，它将被拒绝。如有疑问，请在 Windows 上测试。
