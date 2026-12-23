> 门禁定义。生成技能会将此文件的路径传递给 director agent；由 AGENT 读取它——父会话不应读取。

# CD-PHASE-GATE — 阶段转换时的创意就绪度

Agent：`creative-director` | 模型层级：Opus | 领域：愿景、支柱、玩家体验

**触发条件**：在 `/gate-check` 中当 `modes.workflow` 为 `full` 时——评审小组按工作流收窄，只有完整小组才包含 creative-director；与 TD-PHASE-GATE、PR-PHASE-GATE 和 AD-PHASE-GATE 并行生成

**需传递的上下文**：
- 目标阶段名称及解析后的 `workflow` 层级
- 目标门禁在解析层级下的必需和推荐产物（来自 `/gate-check` 加载的门禁文件）
- 所有现存产物的列表（文件路径）
- 游戏支柱与核心幻想

**提示词**：
> "从创意方向的角度审查当前项目状态是否满足 [target phase] 门禁的就绪要求，以该门禁在此层级所要求的内容（即你收到的必需产物列表）为评判依据。本阶段所要求的设计产物是否忠实体现了游戏支柱？当前状态是否保持了核心幻想？迄今为止存在的 GDD、架构或构建中的任何设计决策，是否损害了预期的玩家体验？
> 必需产物若被标记为“none”，则构成一项发现；若被标记为“not expected before [phase]”或“not required at `workflow: [tier]`”，则不构成发现。
> 返回 READY、CONCERNS [列表] 或 NOT READY [阻塞项]。"

**判定结果**：READY / CONCERNS / NOT READY
