# 环境配置要求

本模板需要安装若干工具才能发挥完整功能。
钩子在没有可选工具的情况下仍可继续运行，只会失去该工具所支持的检查。必需的工具则是真正必需的：没有 Python 3，所有设置都会回退到默认值，并且暂存了数据 JSON 的提交会被阻止；在 Windows 上如果没有 Git Bash，每个钩子都会自行跳过，因此它们的检查都不会运行（会话启动时会说明这一点）。

## 必需

| 工具 | 用途 | 安装 |
| ---- | ---- | ---- |
| **Git** | 版本控制、分支管理 | [git-scm.com](https://git-scm.com/) |
| **Claude Code** | AI 智能体 CLI | 原生安装器：`curl -fsSL https://claude.ai/install.sh \| bash`（macOS、Linux、WSL）或 `irm https://claude.ai/install.ps1 \| iex`（Windows PowerShell）。npm 也可用：`npm install -g @anthropic-ai/claude-code`（Node.js 22+）。参见 [code.claude.com/docs/en/setup](https://code.claude.com/docs/en/setup) |
| **Python 3** | 为每个技能和钩子读取 `project.yaml` | [python.org](https://www.python.org/)。没有它，所有设置都会静默回退到默认值，并且暂存了数据 JSON 的提交会被阻止，因为无法对其进行校验 |
| **Bash** | 运行每个钩子 | macOS 和 Linux 内置。在 Windows 上，请在首次会话前安装 [Git for Windows](https://git-scm.com/downloads/win)。没有 Git Bash 时，Claude Code 会在 PowerShell 中运行钩子。此时每个 Claude Code Game Studios 钩子命令都会直接以 0 退出而不执行，会话启动时会打印一条警告：没有任何调用会被拒绝，但在安装 Git Bash 之前，读取、写入和提交检查都处于关闭状态。而普通的 `bash "..."` 钩子命令反而会导致每次 Read、Write、Edit 和 shell 调用都被拒绝（在 Claude Code 2.1.312 中观察到）。Git 不在 `PATH` 中也没关系：Claude Code 会在 `C:\Program Files\Git` 找到它，或者将 `CLAUDE_CODE_GIT_BASH_PATH` 设置为其 `bash.exe` |

## 推荐

| 工具 | 使用者 | 用途 | 安装 |
| ---- | ---- | ---- | ---- |
| **jq** | 钩子（12 个中的 8 个） | 在提交/推送/资源/智能体钩子中解析 JSON | 见下文 |

### 安装 jq

**Windows**（任选其一）：
```
winget install jqlang.jq
choco install jq
scoop install jq
```

**macOS**：
```
brew install jq
```

**Linux**：
```
sudo apt install jq     # Debian/Ubuntu
sudo dnf install jq     # Fedora
sudo pacman -S jq       # Arch
```

## 平台说明

### Windows
- Git for Windows 包含 **Git Bash**，它提供 `settings.json` 中所有钩子所使用的 `bash` 命令
- 如果 Claude Code 找不到 Git Bash，请在设置的 `env` 块中将 `CLAUDE_CODE_GIT_BASH_PATH` 设置为其 `bash.exe`（例如在 JSON 中写 `C:\\Program Files\\Git\\bin\\bash.exe`）
- `settings.json` 中的每个钩子命令都是一行，两种 shell 都能读取：
  ``echo `# <#` >/dev/null; bash "$CLAUDE_PROJECT_DIR/.claude/hooks/[name].sh"; exit $? #> ; exit 0``。
  bash 会运行钩子并保留其判定结果；PowerShell（Claude Code 在找不到 Git Bash 时使用它）会把 bash 部分当作注释读取并以 0 退出。你自己编写的钩子也需要采用相同形式：在没有 Git Bash 的机器上，普通的 `bash "..."` 命令会阻止所有工具调用

### macOS / Linux
- Bash 原生可用
- 通过包管理器安装 `jq` 以获得完整的钩子支持

## 验证你的环境

运行以下命令检查前置条件：

```bash
git --version          # Should show git version
bash --version         # Should show bash version
jq --version           # Should show jq version (optional)
python --version       # Required: Python 3 (python3 or py also work)
```

## 缺少可选工具时会发生什么

| 缺少的工具 | 影响 |
| ---- | ---- |
| **jq** | 没有任何损失：每个钩子都会回退到使用 `grep` 读取其 JSON 输入。jq 只是在处理异常输入时更稳健。 |
| **Python 3** | 并非可选（见“必需”）。所有设置都会回退到默认值，因为 `project.yaml` 是通过 Python 读取的；资源钩子会跳过 JSON 校验并说明这一点；暂存了数据 JSON 的提交会被阻止。 |
| **两者都缺** | 与缺少 Python 时相同。 |

## 可选性能设置

Claude Code Game Studios 有意**不**为以下设置提供任何值。每项设置的最佳值取决于你的机器、你的 Claude 套餐以及你的工作方式，因此在此处提交的值只会是每个用户都会在不知不觉中继承的猜测。请在 `.claude/settings.local.json` 中设置你想要的项，该文件被 git 忽略，仅属于你自己。

| 设置 | 作用 | 何时更改 |
| ---- | ---- | ---- |
| `promptCacheTtl` | 主对话的提示缓存存活多久。 | 如果你在长时间会话中会有间隔，请调高它；缓存在中断后仍然存活可避免重新发送上下文。 |
| `subagentPromptCacheTtl` | 同上，但针对子智能体和其他非对话请求。 | 对于像本项目这样有 49 个智能体的项目值得调高，其中 `team-*` 技能会反复生成。 |
| `autoCompactWindow` | 上下文达到多满时 Claude Code 会对其进行压缩。 | 如果压缩总是在任务中途让你措手不及，请调低它；如果你宁愿减少压缩频率并保留更多历史，请调高它。 |
| `skillListingBudgetFraction` | 技能列表可占用的上下文比例。 | Claude Code Game Studios 附带 75 个技能，因此列表并不小。如果你希望为工作留出更多空间，请调低它；`skillListingMaxDescChars` 则会改为裁剪每个描述。 |

`sandbox.enabled` 将 shell 命令与你的文件系统和网络隔离。它值得开启，但它**仅在 macOS、Linux 和 WSL2 上运行**——在原生 Windows 上不可用，而 Windows 是 Claude Code Game Studios 的主要平台。在 Windows 上，当你需要沙箱运行时，请在 WSL2 内运行 Claude Code。在 Linux 和 WSL2 上，它还会拒绝游戏窗口所需的套接字，因此为截取游戏画面而启动的引擎会在沙箱之外运行，并且 Claude Code 会先询问你（`.claude/docs/run-and-observe.md`，“Inside Claude Code's sandbox”）。

### Claude Code Game Studios 确实附带的一项设置

`.claude/settings.json` 中的 `permissions.defaultMode` 被有意设置为 `default`。这样，**在项目根目录**启动的终端会话会以 Claude Code 的先询问模式启动，因此即使你自己的配置设置了 `acceptEdits` 或 `auto`，文件编辑也会等待你的批准。

它设置的是会话启动时的模式。它是一道兜底措施，而非保证，以下途径会绕过它：

- **在子文件夹中启动**，例如 `design/` 或代码根目录（`src/`、`Assets/` 或 `Source/`，取决于引擎）。Claude Code 只会从它启动所在的文件夹加载 `.claude/settings.json`，因此该会话不会拥有本项目的任何钩子、拒绝规则或权限模式。请从根目录启动。
- **恢复会话。** 恢复的会话会保留其结束时的模式。
- **在会话期间切换**：Shift+Tab、回答“Yes, and switch to auto mode”，或允许本次会话的所有编辑。
- **在命令行使用 `claude --permission-mode auto`**。
- **VS Code 扩展**，它从不读取项目的 `.claude/settings.json` 来决定对话启动时的模式。请在 VS Code 用户设置中将 `claudeCode.initialPermissionMode` 设置为 `default` 以获得相同行为。
- **桌面应用**，它会记住你上次为某个文件夹选择的模式并使用该模式。

在任何无需询问即可接受编辑的模式下，框架的“May I write?”只是对模型的指令，而不是停止信号。

若要以不同模式启动终端会话，请在 `.claude/settings.local.json` 中设置 `permissions.defaultMode`，它具有更高优先级。终端会话接受其中的任何模式，但 `auto` 和 `bypassPermissions` 除外。请先了解你正在关闭什么。

## 推荐的 IDE

Claude Code 可与任何编辑器配合使用，但本模板针对以下环境进行了优化：
- **VS Code** 配合 Claude Code 扩展
- **Cursor**（兼容 Claude Code）
- 基于终端的 Claude Code CLI
