---
name: prototype
description: "Asks a few questions, writes a one-page brief, builds a playable browser game as one HTML folder it plays and screenshots; with an engine set, a throwaway engine or paper prototype. Ends on proceed, pivot or kill. Use when the user says make me a game, wants to try a game idea or mechanic, needs a quick spike, asks to change a game it made, or says they love or hate it."
argument-hint: "[what to make] [--from <your game>] [--path html|engine|paper] [--review full|lean|solo] [--spike]"
user-invocable: true
allowed-tools: Read, Glob, Grep, Write, Edit, Agent, AskUserQuestion, Bash(bash "*/.claude/skills/prototype/../../hooks/yaml-helper.sh" resolve_config *), Bash(bash .claude/scripts/one-shot-new.sh *), Bash(bash .claude/scripts/page-shot.sh *), Bash(bash .claude/scripts/vendor-three.sh *), Bash(bash .claude/scripts/one-shot-check.sh *), Bash(bash .claude/scripts/one-shot-run.sh *), Bash(bash .claude/scripts/one-shot-tune.sh *), Bash(bash .claude/scripts/one-shot-share.sh *), Bash(bash .claude/scripts/references-save.sh *), Bash(bash .claude/scripts/one-shot-grow.sh *), Bash(bash .claude/scripts/door-in.sh *), Bash(bash .claude/scripts/test-run.sh web*), Bash(npm ci), Bash(npm install --save-exact *), Bash(npm run *), Bash(npm test), Bash(git rev-parse *), Bash(git init), Bash(git add prototypes/*), Bash(git add -- *), Bash(git rm src/*), Bash(git tag grown/*), Bash(git tag baseline/*), Bash(git commit -m *), Bash(git tag one-shot/*), Bash(git status *), Bash(git diff *), Bash(git log *), Bash(git restore --source *), Bash(printenv CLAUDE_CODE_EFFORT_LEVEL)
---

!`bash "${CLAUDE_SKILL_DIR}/../../hooks/yaml-helper.sh" resolve_config --keys review_mode,automation,workflow`

以上已解析——按原样使用；`--review` 在本次运行中覆盖 `review_mode`。没有
配置块 → 使用 `.claude/docs/config-resolution.md` 中的默认值。

# Prototype

## 目的

根据项目所用的引擎，有两种构建方式：

- **一次性构建：** 从该类型的问卷中提出一轮问题，根据回答写出一份好的简报，然后仅凭这份
  简报在浏览器中构建一个可玩的游戏，在交付之前运行并查看它。它留下下一小时可以继续构建的
  东西：简报、包含所有调参值的 `config.js`，以及一个 git 标签。
- **引擎或纸面原型：** 一个回答单个问题的一次性构建。

每条路线都以继续、转向或终止结束；如果没有人玩过这个构建，则为未评估。

使用提问工具提问。如果没有提问工具，就把选项编号列出并结束你的回合以等待。问题必须是回复中的
最后一项：其后不能再有任何内容。被跳过或被关闭的问题不算回答：用纯文本再次提问。每次提问都遵循
`.claude/docs/automation-modes.md`（协作模式始终提问 · 引导模式仅重大问题 · 自主模式记录并继续；
`automation_always_ask` 类别始终提示）。

## 选择路线

从 `project.yaml` 读取 `engine.name`。缺失、为空或 `[TO BE CONFIGURED]` 都视为未设置；如果
`project.yaml` 中没有引擎，则以同样的方式读取 `CLAUDE.md` 中的引擎行。

| 已设置的内容 | 路线 |
|---|---|
| 在技能名后输入了 `--spike`，或在提问中选择了快速测试 | Spike 模式 |
| `--from <path>`，或用户已经拥有一个游戏 | 一次性构建 0，然后从其交接继续一次性构建 |
| `--path engine` 或 `--path paper` | 阶段 1-9 |
| `--path html`、未设置引擎，或 `engine.name: Web` | 一次性构建：一次性构建 1 到 3 |
| 指定了某个引擎 | 阶段 1-9；阶段 3 将浏览器草图作为一个选项提供，但不推荐。若选择它，则带着阶段 1 的问题继续一次性构建 1 |

**技能启动时未设置引擎：浏览器游戏优先，** 无论卡片上要求什么，都要构建并交付它。对引擎的
期望（已安装的引擎、需要验证的网络代码、要发布到的引擎）是卡片上的一行，如卡片文件所述，
而 `/setup-engine` 是交接的下一步。绝不要在一次性构建中运行 `/setup-engine`；只有
`--path engine` 会跳过浏览器游戏。

不要为了选择路线而提问。

## 一次性构建 0：引入

**对于用户已经拥有的游戏，请阅读 `references/one-shot-0-door.md` 并遵循它：** 一份副本按原样
引入、打上标签，并在不做任何改动的情况下游玩并截图。

## 一次性构建 1：问题与简报

**现在阅读 `references/one-shot-1-card.md` 和 `.claude/genres/chipsets.yaml`，并遵循卡片
文件。** 它写出的简报具有 `.claude/docs/templates/game-brief.md` 的结构。

## 一次性构建 2：构建

**现在阅读 `references/one-shot-2-build.md` 和 `references/one-shot-2c-self-check.md`，并
遵循构建文件：** 本次会话自行构建游戏，只有在用户选择了某项工作量时才启动构建器。如果对话在
构建期间被压缩或恢复，请再次阅读它们。

## 一次性构建 3：交接

**现在阅读 `references/one-shot-3-handover.md` 并遵循它，** 直到结束：卡片、提交，然后是游玩
和结论。一次性构建不写报告，也不阅读阶段 6-9 的文件：卡片和提交就是它的记录。唯一的例外是
引擎路线的浏览器草图，`references/3-choose-path.md` 会将其送往阶段 6-9。

## 一次性构建 4：修改

**当用户在交接后要求修改时，请阅读 `references/one-shot-4-change.md` 并遵循它，** 对每次
修改，无论是在复盘期间还是之后，并配合 `references/one-shot-files.md`（游戏的文件夹以及它
可以添加的调参面板）。分享或导出游戏的请求遵循同一文件的“分享”部分。

## 一次性构建 5：扩展

**在游玩后选择“继续”（一次性构建 3，第 3 节）时，阅读 `references/one-shot-5-grow.md` 并
遵循它：** 一个问题，继续迭代，或在项目根目录将其扩展为一个 Web 项目。如果该文件不存在，
则扩展功能已关闭：告诉用户他们可以随时要求修改。在游玩后的任何时刻（修改循环中的那一行，或
`/next-step`）说“扩展它”，如果尚未给出结论，会先询问结论；在“继续”时，一次性构建 5 会提出
它的那一个问题。扩展之后，用户要求的每个功能或修改都遵循该文件的第 9 节：每次只做一个功能。

---

阶段 1-9 是引擎和纸面路线。

## 阶段 1：定义问题

**现在阅读 `references/1-question.md` 并遵循它** —— 本阶段的步骤在该文件中，不在此处。如果
对话在本阶段被压缩或恢复，请再次阅读它。

## 阶段 2：加载概念上下文

**现在阅读 `references/2-load-context.md` 并遵循它**（其回退文件是
`.claude/docs/technical-preferences.md`）—— 本阶段的步骤在该文件中，不在此处。如果对话在
本阶段被压缩或恢复，请再次阅读它。

## 阶段 3：选择原型路径

**现在阅读 `references/3-choose-path.md` 并遵循它** —— 本阶段的步骤在该文件中，不在此处。
如果对话在本阶段被压缩或恢复，请再次阅读它。

## 阶段 4：规划原型

**现在阅读 `references/4-plan.md` 并遵循它** —— 本阶段的步骤在该文件中，不在此处。如果
对话在本阶段被压缩或恢复，请再次阅读它。

## 阶段 5：实现

**现在阅读 `references/5-implement.md` 并遵循它** —— 本阶段的步骤在该文件中，不在此处。如果
对话在本阶段被压缩或恢复，请再次阅读它。

## 阶段 6：试玩复盘

**现在阅读 `references/6-debrief.md` 并遵循它** —— 本阶段的步骤在该文件中，不在此处。如果
对话在本阶段被压缩或恢复，请再次阅读它。

## 阶段 7：生成原型报告

**现在阅读 `references/7-report.md` 和 `.claude/docs/templates/prototype-report.md`，并
遵循前者** —— 本阶段的步骤在该文件中，不在此处。如果对话在本阶段被压缩或恢复，请再次阅读它。

## 阶段 8：创意总监评审

**现在阅读 `references/8-cd-review.md` 并遵循它**（门禁在 `.claude/docs/director-gates.md`
中）—— 本阶段的步骤在该文件中，不在此处。如果对话在本阶段被压缩或恢复，请再次阅读它。

## 阶段 9：总结与后续步骤

**现在阅读 `references/9-summary.md` 并遵循它** —— 本阶段的步骤在该文件中，不在此处。如果
对话在本阶段被压缩或恢复，请再次阅读它。

## Spike 模式

**触发方式：** 在技能名后输入 `--spike`，或在阶段 1 中选择“制作中期 Spike”。

**现在阅读 `references/spike-mode.md` 并遵循它** —— 本阶段的步骤在该文件中，不在此处。如果
对话在本阶段被压缩或恢复，请再次阅读它。

## 重要约束

**所有路线：**

- 原型代码绝不从生产源文件导入，生产代码也绝不从 `prototypes/` 导入。
- **同一概念出现 3 次转向结论会强制做出终止决定。** 问自己：“这是正确的想法，还是我陷入了
  沉没成本陷阱？” 重新制作一个新概念的原型，通常比对一个挣扎中的概念进行第四次迭代更好。
- 构建 2-3 个不同的概念变体并保留最好的，胜过把一个概念迭代到死。
- **联网或多人游戏：** 本地构建无法验证联网机制的手感。延迟会改变战斗、移动和预测的手感。
  使用本地构建来了解该机制是否*有趣*，绝不要将其作为在真实网络条件下*手感良好*的证据；那需要
  真实的同伴或模拟延迟。

**仅限引擎和纸面路线：**

- 总工作量上限为 1 天：概念原型只测试一个机制。如果范围扩大，停下来并简化问题。
- 不做打磨：没有菜单、没有游戏结束、没有音乐、没有 UI，除非它就是该机制本身。
- 如果在引擎迭代 2 小时后仍卡住，重新界定问题或切换路径。
- 在继续时，生产代码从头编写；原型的代码绝不会被重构进生产代码。（一次性构建则可以在继续时
  的扩展问题上扩展进项目。）
