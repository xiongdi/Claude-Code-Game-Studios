> 门禁定义。生成技能将此文件的路径传递给总监智能体；由该 AGENT 读取它——父会话不应读取。

# AD-ART-BIBLE — 美术圣经签核

智能体：`art-director` | 模型层级：session（继承） | 领域：视觉识别、美术圣经、视觉制作就绪度

**触发时机**：美术圣经起草完成后（`/art-bible`），在资产制作开始之前

**需传递的上下文**：
- 美术圣经路径（`design/art/art-bible.md`）
- 游戏支柱与核心幻想
- 平台与性能约束（来自 `project.yaml` 的 `platform.*` 和 `performance.*`，若缺失则回退到 `.claude/docs/technical-preferences.md`）
- 头脑风暴期间选定的视觉识别锚点（来自 `design/gdd/game-concept.md`；若不存在 `design/gdd/game-concept.md`，则改为传递 `design/game-brief.md` 中的 Label 行，旧版简报中为 "Art & audio direction"）

**提示词**：
> "审查这份美术圣经的完整性与内部一致性。色彩系统是否与情绪目标相匹配？形状语言是否源自视觉识别陈述？资产标准在平台约束下是否可实现？角色设计方向是否为美术师提供了足够的工作依据，同时又不过度规定？各章节之间是否存在矛盾？外包团队能否仅凭此文档、无需额外简报即可制作资产？返回 APPROVE（美术圣经已可投入制作）、CONCERNS [需要澄清的具体章节]，或 REJECT [必须在资产制作开始前解决的根本性不一致]。"

**判定结果**：APPROVE / CONCERNS / REJECT
