# settings.local.json 模板

创建 `.claude/settings.local.json`，用于存放不应提交到版本控制的个人覆盖设置。随附的 `.gitignore` 已经忽略了该文件。

## settings.local.json 示例

```json
{
  "permissions": {
    "allow": [
      "Bash(git add *)",
      "Bash(git commit *)",
      "Bash(npm run *)"
    ],
    "deny": [
      "Bash(git push *)"
    ]
  }
}
```

将 `*` 放在子命令之后。`Bash(git commit *)` 只允许提交；`Bash(git *)` 会允许所有 git 命令，包括 `git push`。`git status`、`git log` 和 `ls` 等只读命令不需要规则：Claude Code 会直接运行它们而不会询问。你的规则会追加到 `.claude/settings.json` 中随附的规则之上，因此其中的拒绝规则仍然生效。

## 权限模式

Claude Code 有几种权限模式。随附的 `.claude/settings.json` 会让终端会话以 `default` 模式启动；若要使用其他模式启动，请在此处设置 `permissions.defaultMode`。`setup-requirements.md` 中的“One setting Claude Code Game Studios does ship”列出了该设置能改变和不能改变的内容。你也可以在会话期间切换。游戏开发建议如下：

### 开发期间 — 手动（`default`）
Claude 在运行大多数命令和编辑文件之前都会询问。这对生产代码来说是最安全的。

### 原型制作期间 — `acceptEdits`
文件编辑以及 `mkdir`、`mv` 等常见文件系统命令会被直接接受而不会询问；其他命令仍会询问。它适用于整个工作目录，而不仅仅是 `prototypes/`，因此当你回到生产代码时请切换回来。

### 代码审查期间 — `plan`
Claude 会读取文件并运行只读命令进行探索，但不会编辑你的源文件。

### `auto`
无需常规提示即可运行：后台分类器会在每个操作运行前进行检查。本地 `defaultMode` 无法以该模式启动终端会话；请在会话期间切换（`setup-requirements.md` 列出了相关途径）。

## 在本地自定义钩子

你可以在 `settings.local.json` 中添加个人钩子，以扩展（而非覆盖）项目钩子。例如，每次 Claude 完成一次响应时记录一行个人日志：

```json
{
  "hooks": {
    "Stop": [
      {
        "matcher": "",
        "hooks": [
          {
            "type": "command",
            "command": "bash -c 'echo \"Response finished at $(date)\" >> \"$CLAUDE_PROJECT_DIR/production/session-logs/my-stops.log\"'",
            "timeout": 5
          }
        ]
      }
    ]
  }
}
```

钩子的输出仅在少数事件中会传递给 Claude，例如 `SessionStart` 和 `UserPromptSubmit`。对于其他事件（包括 `Stop`），Claude Code 会将 stdout 写入调试日志，因此只打印输出的钩子不会显示任何内容：请像上面那样写入文件，或写入其他工具。`Stop` 会在每次响应结束时触发，而不是每个会话触发一次。
