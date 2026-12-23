> 门禁定义。生成技能会将此文件的路径传递给总监代理；由该 AGENT 读取它——父会话不应读取。

# AD-PHASE-GATE — 阶段转换时的视觉就绪度

代理：`art-director` | 模型层级：session（继承） | 领域：视觉识别、美术圣经、视觉制作就绪度

**触发条件**：在 `/gate-check` 中当 `modes.workflow` 为 `full` 时——面板按工作流收窄，只有完整面板才包含 art-director；与 CD-PHASE-GATE、TD-PHASE-GATE 和 PR-PHASE-GATE 并行生成

**要传递的上下文**：
- 目标阶段名称以及解析后的 `workflow` 层级
- 目标门禁在解析层级下要求和建议的产物（来自 `/gate-check` 加载的门禁文件）
- 所有现存美术/视觉产物的列表（文件路径）
- 来自 `design/gdd/game-concept.md` 的视觉识别锚点（如果存在；如果没有 `design/gdd/game-concept.md`，则使用 `design/game-brief.md` 的 Label 行，旧版简报中的 "Art & audio direction"）
- 美术圣经路径（如果存在）（`design/art/art-bible.md`）

**提示词**：
> "从视觉方向的角度审查当前项目状态是否达到 [目标阶段] 门禁的就绪度，并对照此门禁在该层级下的要求（即你收到的必需产物列表）进行评判。视觉识别是否已在此阶段要求的程度上建立并记录在案？此阶段要求的视觉产物是否已就位？视觉团队能否在不存在会导致后续高昂返工的视觉方向缺口的情况下开始工作？是否存在被推迟到其最晚责任时刻之后的视觉决策？
> 作为 "none" 传入的必需产物属于一项发现；作为 "not expected before [phase]" 或 "not required at `workflow: [tier]`" 传入的则不属于发现。
> 返回 READY、CONCERNS [可能导致制作返工的具体视觉方向缺口]，或 NOT READY [此阶段成功之前必须存在的视觉阻塞项——指明缺少哪个产物以及它为何在此阶段重要]。"

**判定结果**：READY / CONCERNS / NOT READY
