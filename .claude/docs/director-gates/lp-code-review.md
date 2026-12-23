> 门控定义。生成技能会将此文件的路径传递给主管 agent；由该 AGENT 读取它——父会话不应读取。

# LP-CODE-REVIEW — 主程序员代码审查

Agent：`lead-programmer` | 模型层级：Sonnet

**触发条件**：在开发故事实现完成后（`/dev-story`、`/story-done`），或作为 `/code-review` 的一部分

**需传递的上下文**：
- 实现文件路径
- 故事文件路径（用于验收标准）
- 相关的 GDD 章节
- 管辖该系统的 ADR

**提示词**：
> “对照故事验收标准和管辖该系统的 ADR 审查此实现。代码是否符合架构边界定义？是否存在违反编码标准或禁用模式的情况？公共 API 是否可测试且有文档记录？是否存在与 GDD 规则相悖的正确性问题？返回 APPROVE、CONCERNS [具体问题] 或 REJECT [合并前必须修改]。”

**判定结果**：APPROVE / CONCERNS / REJECT
