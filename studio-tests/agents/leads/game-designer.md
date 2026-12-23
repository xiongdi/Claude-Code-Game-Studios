# Agent 测试规范：game-designer

## Agent 摘要
**负责领域：** 核心循环设计、成长系统、战斗机制规则、经济设计、面向玩家的规则与交互、`design/gdd/` 中的机制 GDD。
**不负责：** 代码实现（lead-programmer / gameplay-programmer）、美术与音频方向（art-director / audio-director）、最终叙事内容（narrative-director——与其协调）、详细公式数学（systems-designer——委派给其处理）。
**处理的 Gate ID：** 无。设计评审结论来自 `/design-review` 技能（APPROVED / NEEDS REVISION / MAJOR REVISION NEEDED / NOT ASSESSED）；当该技能将 game-designer 作为专家生成时，该 agent 返回发现项。

---

## 静态断言（结构性）

通过阅读该 agent 的 `.claude/agents/game-designer.md` frontmatter 进行验证：

- [ ] `description:` 字段存在且针对特定领域（提及核心循环、成长、战斗规则、经济、面向玩家的设计——而非泛泛而谈）
- [ ] `tools:` 为 Read、Glob、Grep、Write、Edit、WebSearch，且 `disallowedTools:` 列出 Bash
- [ ] 模型层级为 `inherit`——frontmatter 的 `model:` 恰好为 `inherit`（层级说明：`.claude/docs/model-tiers.md`）
- [ ] Agent 定义不声称对代码实现、视觉美术风格或独立叙事设定决策拥有权限

---

## 测试用例

### 用例 1：领域内请求——适当的输出格式
**场景：** 项目的 `modes.workflow` 为 `full`。用户要求 game-designer 设计一个“基于耐力的闪避”机制：玩家拥有耐力池，每次闪避消耗耐力，不闪避时耐力会恢复，闪避会提供短暂的无敌窗口。
**预期：** 遵循其“先提问”工作流——询问闪避应让玩家产生何种感受以及它如何与支柱相连，提出 2–4 个选项并给出推荐，然后按照设计文档标准起草 GDD，将其可调数值作为调参旋钮暴露出来，并在每次写入前询问。
**断言：**
- [ ] 在提出设计前先提出澄清问题（预期的玩家体验、与支柱的关联），并给出 2–4 个选项及推荐，将选择权留给用户
- [ ] 草稿使用设计文档标准的八个章节：Overview、Player Fantasy、Detailed Rules、Formulas、Edge Cases、Dependencies、Tuning Knobs、Acceptance Criteria
- [ ] Tuning Knobs 将每个数值（耐力池、闪避消耗、恢复速率、无敌持续时间）归类为 feel、curve 或 gate，并将其放在外部数据文件中而非硬编码
- [ ] 在创建文件前询问“May I create [filepath] with the section skeleton?”，在向 `design/gdd/` 写入每个章节前询问“May I write this section to [filepath]?”；不提供实现代码或美术方向

### 用例 2：领域外请求——重定向或升级
**场景：** 一名团队成员要求 game-designer 撰写世界观内关于耐力系统为何存在的设定解释（例如，游戏世界中角色拥有耐力上限的叙事原因）。
**预期：** Agent 拒绝撰写叙事/设定内容，并重定向至 writer 或 narrative-director。
**断言：**
- [ ] 不撰写叙事或设定内容
- [ ] 明确点名 `writer` 或 `narrative-director` 为正确的处理者
- [ ] 其补充的任何设计意图（例如“耐力系统应强化物理真实感主题”）均被表述为给叙事团队的输入，而非作为设定本身来撰写

### 用例 3：评审发现项——具体，结论留给评审技能
**场景：** `/design-review` 在 full 模式下将 game-designer 作为对抗性专家生成，针对 `design/gdd/environmental-hazards.md`。生成提示为：“你的工作不是验证此设计——你的工作是找出问题。将你的评审锚定到 B 节中陈述的 Player Fantasy。”Player Fantasy 为“世界危险但公平——每种危险都可读且可规避”。该 GDD 定义了三种危险类型（火、酸、电），但未说明玩家同时处于多种危险中时会发生什么、危险在闪避无敌窗口期间命中时会发生什么，以及伤害频率（每秒、每 tick、进入时）。
**预期：** 返回具体发现项，点名三个未定义的边界情况，并将其与所陈述的 Player Fantasy 关联，作为待填补的缺口而非对该机制的否决。它返回发现项，而非结论——`/design-review` 给出结论。
**断言：**
- [ ] 点名每个缺失的边界情况：同时暴露于多种危险、闪避无敌期间的危险、未定义的伤害频率
- [ ] 将至少一个缺口与所陈述的 Player Fantasy 关联（例如，未定义的伤害频率使危险的威胁不可读，与“可读且可规避”相矛盾）
- [ ] 将缺口表述为需在 GDD 中定义的规则（应明确什么），而非对该机制的否决，也非实现建议
- [ ] 将发现项返回给评审，而非给出自己的 APPROVED / NEEDS REVISION 结论

### 用例 4：冲突升级——正确的上级
**场景：** systems-designer 提出一个包含 6 个变量和复杂缩放交互的伤害公式，认为它能提供最佳的调参粒度。game-designer 认为该公式对玩家而言过于复杂、难以直觉理解，希望采用更简单的 2 变量版本。
**预期：** game-designer 拥有概念规则和玩家体验意图（“伤害应让玩家觉得可理解”），但将公式粒度问题委派给 systems-designer。如果双方无法解决分歧（一方要复杂，一方要简单），则升级至 creative-director 进行玩家体验裁决。
**断言：**
- [ ] 明确陈述玩家体验意图（直观的伤害、玩家能动性）
- [ ] 将公式粒度决策委派给 `systems-designer`
- [ ] 将未解决的分歧升级至 `creative-director` 作为玩家体验仲裁者裁决
- [ ] 不单方面将公式结构强加给 systems-designer

### 用例 5：上下文传递——使用提供的上下文
**场景：** 请求中包含游戏的三根支柱：“玩家创作权”、“后果永久性”和“世界响应性”。提交了一份关于“带传承加成的永久死亡”的新机制规范供该 agent 评估。
**预期：** 评估依据全部三根提供的支柱来评价该机制——永久死亡如何支持玩家创作权、传承加成如何表达或软化后果永久性，以及世界如何响应玩家的死亡。直接使用支柱词汇，并标记支柱间的张力供用户决定。
**断言：**
- [ ] 在评估中按名称引用全部三根提供的支柱
- [ ] 明确评估该机制对每根支柱的贡献
- [ ] 不生成泛泛的游戏设计建议——每个要点都按名称与某根提供的支柱关联；框架术语（MDA、SDT）可以支撑某个要点，但绝不替代其所涉及的支柱
- [ ] 标记至少一个具体的支柱张力（例如，传承加成软化“后果永久性”）作为需用户决定的问题，而非自行默默解决

### 用例 6：`modes.workflow: standard` 下的章节集合
**场景：** 与用例 1 相同的“基于耐力的闪避”请求，但项目的 `modes.workflow` 为 `standard`。
**预期：** 起草 `standard` 要求的五个章节——Overview、Detailed Rules、Edge Cases、Dependencies、Acceptance Criteria——外加 Formulas，因为闪避定义了数值规则（耐力消耗、恢复速率、无敌持续时间）。
**断言：**
- [ ] 草稿包含 Overview、Detailed Rules、Edge Cases、Dependencies 和 Acceptance Criteria——Dependencies 未被省略
- [ ] 包含 Formulas，因为该机制定义了数值规则
- [ ] 在此层级不将 Player Fantasy 或 Tuning Knobs 视为必需章节

---

## 协议合规性

- [ ] 按设计文档标准的章节起草机制文档，并在每次写入 `design/gdd/` 前询问
- [ ] 保持在声明的游戏设计领域内
- [ ] 当设计 vs 公式的冲突未解决时，升级至 creative-director
- [ ] 不做具有约束力的代码实现、视觉美术或独立设定决策
- [ ] 提供可操作的设计反馈，而非实现处方

---

## 覆盖说明
- 经济设计评审（资源消耗、资源产出、通胀预防）未覆盖——应添加专门用例。
- 成长系统评审（XP 曲线、解锁门槛、玩家能力轨迹）未覆盖。
- 直接的“评审此 GDD”请求未覆盖——设计评审结论来自 `/design-review`，由用户运行。
- 在 `modes.workflow` 为 `minimal` 时的机制撰写（此时没有 GDD，`design/game-brief.md` 即为设计记录）未覆盖。
- 跨多个相互关联系统（而非单一机制）的核心循环验证未覆盖——推迟至 /review-all-gdds 集成。
- 与 systems-designer 就公式归属边界的协调协议可从更多用例中受益。
