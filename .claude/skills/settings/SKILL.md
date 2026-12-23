---
name: settings
description: "Old name of /project-settings. Prints one line, then runs /project-settings."
argument-hint: "[key | key=value | --local key=value]"
user-invocable: true
disable-model-invocation: true
allowed-tools: Skill(project-settings)
model: sonnet
---

# /settings — /project-settings 的旧名称

若干 AI 工具为它们自己的命令保留了 `/settings`，因此此技能现在名为
`/project-settings`。

1. 按原样打印这一行，作为你回复的第一行：

   /settings is now /project-settings. Running /project-settings.

2. 使用 Skill 工具运行 `project-settings` 技能，原样传递这些参数
   （如果此处为空，则不传任何参数）：$ARGUMENTS

此处不要做其他任何事情：`/project-settings` 会完成工作。
