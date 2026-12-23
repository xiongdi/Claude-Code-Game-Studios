> 门禁定义。生成技能会将此文件的路径传递给主管 agent；由 AGENT 读取它——父会话不应读取。

# QL-STORY-READY — QA 负责人故事就绪检查

Agent：`qa-lead` | 模型层级：session（继承）

**触发时机**：在故事被纳入冲刺之前——由 `/create-stories` 和 `/story-readiness` 调用

**需传递的上下文**：
- 故事文件路径——或者，来自 `/create-stories`（它在写入任何故事之前运行此门禁）时，为内联的故事内容
- 故事类型（Logic / Integration / Visual/Feel / UI / Config/Data）
- 验收标准列表（逐字取自故事）
- 故事所覆盖的 GDD 需求（TR-ID 及文本）

**提示词**：
> “在故事进入冲刺之前，审查其验收标准的可测试性。所有标准是否都足够具体，使开发者能够明确无误地知道何时完成？对于 Logic 类型的故事：每条标准是否都能通过自动化测试验证？对于 Integration 故事：每条标准是否都能在受控测试环境中观察到？标记那些过于模糊、无法据此实现的标准，并标记那些需要完整游戏构建才能测试的标准（将这些标记为 DEFERRED，而非 BLOCKED）。返回 ADEQUATE（标准按原文即可实现）、GAPS [需要细化的具体标准]，或 INADEQUATE [标准过于模糊——故事必须在纳入冲刺前修订]。”

**判定结果**：ADEQUATE / GAPS / INADEQUATE
