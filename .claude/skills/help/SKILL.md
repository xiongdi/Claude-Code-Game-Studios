---
name: help
description: "Old name of /next-step. Prints one line, then runs /next-step."
argument-hint: "[optional: what you just finished, e.g. 'finished design-review' or 'stuck on ADRs']"
user-invocable: true
disable-model-invocation: true
allowed-tools: Skill(next-step)
model: haiku
---

# /help — /next-step 的旧名称

大多数 AI 工具都会把 `/help` 保留给自己的命令，因此此技能现在名为
`/next-step`。

1. 按原样打印这一行，作为你回复的第一行：

   /help 现在改为 /next-step。正在运行 /next-step。

2. 使用 Skill 工具运行 `next-step` 技能，原样传递这些参数
   （如果为空，则不传）：$ARGUMENTS

此处不要做其他任何事情：`/next-step` 会完成工作。
