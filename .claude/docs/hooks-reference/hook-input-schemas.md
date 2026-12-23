# Hook 输入/输出模式

本文档记录了每种事件类型下，每个 Claude Code hook 在 stdin 上接收的 JSON 载荷，以及 hook 的输出如何传递给用户和 Claude。每个载荷还携带通用字段 `session_id`、`transcript_path`、`cwd` 和 `hook_event_name`；下面的示例只展示事件特有的字段。完整参考请见 Claude Code hooks 文档（https://code.claude.com/docs/en/hooks）。

## PreToolUse

在工具执行之前触发。退出码 2 会**阻止**该调用。退出码 0 会让它继续走正常的权限流程——这并不代表批准，用户仍可能被询问。若想发出警告但不阻止，请以退出码 0 退出并打印 hook JSON——参见下方的[输出](#output-warnings-someone-sees)。

### PreToolUse: Bash

```json
{
  "tool_name": "Bash",
  "tool_input": {
    "command": "git commit -m 'feat: add player health system'",
    "description": "Commit changes with message",
    "timeout": 120000
  }
}
```

PowerShell 工具发送相同结构的载荷，只是 `"tool_name": "PowerShell"`，因此匹配器 `Bash|PowerShell` 可同时覆盖两者。

### PreToolUse: Write

```json
{
  "tool_name": "Write",
  "tool_input": {
    "file_path": "src/gameplay/health.gd",
    "content": "extends Node\n..."
  }
}
```

### PreToolUse: Edit

```json
{
  "tool_name": "Edit",
  "tool_input": {
    "file_path": "src/gameplay/health.gd",
    "old_string": "var health = 100",
    "new_string": "var health: int = 100"
  }
}
```

### PreToolUse: Read

```json
{
  "tool_name": "Read",
  "tool_input": {
    "file_path": "src/gameplay/health.gd"
  }
}
```

在真实载荷中，文件工具的 `file_path` 是绝对路径，并使用平台自身的分隔符——在 Windows 上是反斜杠。先剥离项目根目录，再从剩余部分的起始位置进行匹配（`assets/data/`）。像 `/assets/data/` 这样在任意位置匹配的片段，也会命中同名的父文件夹以及项目之外的文件，例如用户自己的 `~/.claude/skills/`。`validate-assets.sh` 展示了剥离的做法。

## PostToolUse

在工具完成后触发。**无法阻止**——工具已经运行过了。退出码 2 会向 Claude 显示 stderr，以便它修正刚刚写入的内容。退出码 0 时的 stderr 只会进入调试日志，因此提示性警告必须以 hook JSON 的形式输出到 stdout。

### PostToolUse: Write

```json
{
  "tool_name": "Write",
  "tool_input": {
    "file_path": "assets/data/enemy_stats.json",
    "content": "{\"goblin\": {\"health\": 50}}"
  },
  "tool_response": {
    "filePath": "assets/data/enemy_stats.json",
    "type": "create"
  }
}
```

### PostToolUse: Edit

```json
{
  "tool_name": "Edit",
  "tool_input": {
    "file_path": "assets/data/enemy_stats.json",
    "old_string": "\"health\": 50",
    "new_string": "\"health\": 75"
  },
  "tool_response": { "filePath": "assets/data/enemy_stats.json" }
}
```

## SubagentStart

当通过 `Agent` 工具生成子代理时触发（在 Claude Code 2.1.63 之前名为 `Task`；`Task` 在权限规则和 `tools:` frontmatter 中仍可作为别名使用，但 hook 载荷中的 `tool_name` 现在是 `Agent`）。代理的名称位于 `agent_type` 中——没有 `agent_name` 字段。

```json
{
  "agent_id": "agent-abc123",
  "agent_type": "game-designer"
}
```

## SessionStart

在会话启动、恢复、通过 `/clear` 清除或压缩时触发。Stdin 携带 `source`：`startup`、`resume`、`clear`、`compact` 或 `fork`。纯 stdout 会被添加到 Claude 的上下文中——正是在压缩之后恢复上下文的事件。

## PreCompact

在上下文压缩之前触发。Stdin 携带 `trigger`（`manual` 或 `auto`）。**它的输出不会到达 Claude**：stdout 进入调试日志，`systemMessage` 会被丢弃。退出码 2 会阻止压缩。

## Stop

**每次 Claude 完成一次响应时**都会触发，而不是在会话结束时只触发一次。Stdin 携带通用字段以及 `stop_hook_active` 和 `last_assistant_message`。退出码 2 会让 Claude 继续工作而不是停止。

## 输出：用户能看到的警告

发出警告但不得阻止的 hook 以退出码 0 退出——而**在退出码 0 时，stderr 不会到达任何人**。改为在 stdout 上打印一个 JSON 对象：

```json
{
  "systemMessage": "Shown to the user",
  "hookSpecificOutput": {
    "hookEventName": "PostToolUse",
    "additionalContext": "Given to Claude next to the tool result"
  }
}
```

- stdout 必须**只**包含该对象。
- `hookSpecificOutput` 内部必须包含 `hookEventName`。
- **除非你确实想这么做，否则不要写 `permissionDecision`**：在 PreToolUse 上，`"allow"` 会跳过用户的权限提示。

Claude Code Game Studios 的 hook 使用 `.claude/hooks/yaml-helper.sh` 中的 `hook_warn`，它会构建这个对象并对消息进行转义，无需 `jq`：

```bash
. .claude/hooks/yaml-helper.sh
hook_warn PostToolUse "Asset names must be lowercase: $FILE_PATH"
exit 0
```

## 退出码参考

| 退出码 | 含义 |
|-----------|---------|
| 0 | 成功。stdout 上的 JSON 对象会被读取为 hook 输出；其他 stdout 进入调试日志，但在 UserPromptSubmit、UserPromptExpansion、SessionStart 和 PostModelSwitch 上，它会被添加到 Claude 的上下文中。stderr 只进入调试日志。 |
| 2 | 在 PreToolUse（Claude 将 stderr 视为原因）、UserPromptSubmit（提示被清除）、UserPromptExpansion、Stop、SubagentStop（子代理继续工作）和 PreCompact 上阻止。在 PostToolUse 上会向 Claude 显示 stderr——工具已经运行过了。在 SessionStart、SubagentStart、PostCompact 和 PostModelSwitch 上只向用户显示 stderr。在 Notification 上会被忽略。完整的分事件表格见 Claude Code hooks 文档。 |
| 其他 | 非阻塞错误；操作继续执行。 |

**输出上限为 10,000 个字符（实测；Claude Code hooks 文档未说明这一点）。**
纯 stdout，以及 `additionalContext`、`systemMessage` 和 `initialUserMessage` 各自单独计量。超过上限时，Claude Code 会把文本保存到文件，并传递一个路径加上 2,000 个字符的预览，而且没有任何东西告诉 Claude 去读取该文件。请把 Claude 必须看到的内容控制在上限之内——`session-start.sh` 正是出于这个原因限制了其检查点预览的长度。

## 说明

- Hook 在 **stdin**（管道）上接收 JSON。使用 `INPUT=$(cat)` 来捕获。
- 如果可用，用 `jq` 解析，否则回退到 `grep` 以保证跨平台兼容性。
- 在 Windows 上，`grep -P`（Perl 正则）通常不可用。请改用 `grep -E`（POSIX 扩展正则）。
- 在 Windows 上路径分隔符可能是 `\`。比较路径时用 `sed 's|\\|/|g'` 进行规范化。
