---
name: changelog
description: "Old name of /write-changelog. Prints one line, then runs /write-changelog."
argument-hint: "[version|sprint-number]"
user-invocable: true
disable-model-invocation: true
allowed-tools: Skill(write-changelog)
model: sonnet
---

# /changelog — /write-changelog 的旧名称

多个 AI 工具都保留 `/changelog` 作为它们自己的命令，因此此技能现在改为
`/write-changelog`。

1. 将这一行原样打印，作为你回复的第一行：

   /changelog is now /write-changelog. Running /write-changelog.

2. 使用 Skill 工具运行 `write-changelog` 技能，原样传递这些参数
   （如果为空，则不传任何参数）：$ARGUMENTS

此处不要做其他任何事情：`/write-changelog` 会完成工作。
