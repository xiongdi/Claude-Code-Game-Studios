# Agent Teams（实验性——需主动启用）

> 按需参考。在 v1.1 中已从 `coordination-rules.md`（一个始终加载的
> CLAUDE.md 导入文件）中降级——当你确实在考虑组建团队时再阅读本文，而不是
> 每一轮都读。

多个独立的 Claude Code *会话*同时运行，通过共享任务列表进行协调。
每个会话都有自己的上下文窗口和 token 预算。
需要设置 `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1` 环境变量。

## 何时使用 agent teams

- 工作跨越多个子系统，且这些子系统不会触及相同的文件
- 每个工作流都需要超过 30 分钟，并且能从真正的并行中获益
- 一位资深 agent（technical-director、producer）需要协调 3 个以上同时处理不同 epic 的专家
  会话

## 何时不使用 agent teams

- 一个会话的输出是另一个会话的输入（改用顺序执行的 subagents）
- 任务能放进单个会话的上下文中（改用 subagents）
- 成本是一个顾虑——每个团队成员都会独立消耗 token

## 当前状态

通过 `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1` 主动启用。采用后请在此处记录
首次使用情况。
