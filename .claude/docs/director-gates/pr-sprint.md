> 门控定义。生成技能将此文件的路径传递给 director agent；由 AGENT 读取它——父会话不应读取。

# PR-SPRINT — Sprint 可行性评审

Agent：`producer` | 模型层级：Opus | 领域：范围、时间线、依赖关系、生产风险

**触发条件**：在最终确定 sprint 计划（`/sprint-plan`）之前，以及任何
sprint 中期范围变更之后

**需传递的上下文**：
- 拟定的 sprint 故事列表（标题、估算、依赖关系）
- 团队容量（可用工时）
- 当前 sprint 积压债务（如有）
- 里程碑约束

**提示词**：
> “评审此 sprint 计划的可行性。故事负载对于可用容量是否现实？故事是否按依赖关系正确排序？故事之间是否存在可能在 sprint 中途造成阻塞的隐藏依赖？考虑到技术复杂度，是否有故事被低估？返回 REALISTIC（计划可实现）、CONCERNS [具体风险] 或 UNREALISTIC [必须缩减 sprint 范围——指出应推迟哪些故事]。”

**判定结果**：REALISTIC / CONCERNS / UNREALISTIC
