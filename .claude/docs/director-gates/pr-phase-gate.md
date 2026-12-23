> 门禁定义。生成技能会将此文件的路径传递给主管代理；由该 AGENT 读取它——父会话不应读取。

# PR-PHASE-GATE — 阶段转换时的生产就绪度

代理：`producer` | 模型层级：Opus | 领域：范围、时间线、依赖关系、生产风险

**触发条件**：在每次 `/gate-check` 主管评审组中——在每个 `modes.workflow` 下 producer 都在评审组中；与评审组其余成员并行生成（在 `minimal` 下单独生成，在 `standard` 下与 TD-PHASE-GATE 一起，在 `full` 下与 TD-PHASE-GATE、CD-PHASE-GATE 和 AD-PHASE-GATE 一起）

**需传递的上下文**：
- 目标阶段名称以及解析后的 `workflow` 层级
- 在解析后的层级下，目标门禁的必需和推荐产物（来自 `/gate-check` 加载的门禁文件）
- 当前存在的冲刺和里程碑产物——在 `minimal` 下，`design/game-brief.md` 中的 Build order 就是计划（该层级没有冲刺计划）
- 团队规模（`team.size`）和冲刺容量（来自当前冲刺计划，如果存在）
- 当前被阻塞的故事数量

**提示词**：
> “从生产角度审查当前项目状态是否满足 [目标阶段] 门禁就绪度，依据该门禁在此层级下的要求（即你收到的必需产物清单）进行判断。范围对于所述时间线和团队规模是否现实？[目标阶段] 的工作是否已规划到该门禁所要求的深度——从 Production 门禁起，`standard`/`full` 下需要冲刺计划，`minimal` 下需要简报中的 Build order；在此之前，不期望有冲刺计划——并且其依赖关系是否已排序，使团队能够按顺序执行？哪些里程碑或进度风险可能导致 [目标阶段] 的启动（即其前两个冲刺，在该层级按冲刺规划的情况下）脱轨？作为“none”传入的必需产物是一项发现；作为“not expected before [phase]”或“not required at `workflow: [tier]`”传入的则不是发现。返回 READY、CONCERNS [列表] 或 NOT READY [阻塞项]。”

**判定**：READY / CONCERNS / NOT READY
