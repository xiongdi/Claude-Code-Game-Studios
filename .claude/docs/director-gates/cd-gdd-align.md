> 门控定义。生成技能会将此文件的路径传递给总监 agent；由该 AGENT 读取它——父会话不应读取。

# CD-GDD-ALIGN — GDD 支柱对齐检查

Agent：`creative-director` | 模型层级：Opus | 领域：愿景、支柱、玩家体验

**触发条件**：在系统 GDD 编写完成后（design-system，或任何产出 GDD 的工作流）

**需传递的上下文**：
- GDD 文件路径
- 游戏支柱（来自 `design/gdd/game-concept.md` 或 `design/gdd/game-pillars.md`；若两者都不存在，`design/game-brief.md` 中没有支柱——传递其推介语和“他们感受到什么”那一行）
- 本游戏的 MDA 美学目标
- 系统声明的 Player Fantasy 部分

**提示词**：
> “审查此系统 GDD 的支柱对齐情况。每个部分是否都服务于所声明的支柱？是否存在与某个支柱相矛盾或削弱它的机制或规则？Player Fantasy 部分是否与游戏的核心幻想相符？返回 APPROVE、CONCERNS [存在问题的具体部分]，或 REJECT [必须重新设计后才能实现此系统的支柱违规]。”

**判定**：APPROVE / CONCERNS / REJECT
