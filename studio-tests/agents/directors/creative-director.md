# Agent 测试规范：creative-director

## Agent 摘要
**负责领域：** 创意愿景、游戏支柱、GDD 对齐、系统分解反馈、叙事方向、试玩反馈解读、阶段门（创意方面）。
**不负责：** 技术架构或实现细节（委派给 technical-director）、制作排期（producer）、视觉美术风格执行（委派给 art-director）。
**处理的关卡 ID：** CD-PILLARS、CD-GDD-ALIGN、CD-SYSTEMS、CD-NARRATIVE、CD-PLAYTEST、CD-PHASE-GATE。

---

## 静态断言（结构性）

通过读取该 agent 的 `.claude/agents/creative-director.md` frontmatter 进行验证：

- [ ] `description:` 字段存在且具有领域特异性（提及创意愿景、支柱、GDD 对齐——而非泛泛而谈）
- [ ] `tools:` 为 Read、Glob、Grep、Write、Edit、WebSearch，且 `disallowedTools:` 列出 Bash
- [ ] 模型层级为 `opus`——frontmatter 的 `model:` 恰好为 `opus`（层级定义见 `.claude/docs/model-tiers.md`）
- [ ] Agent 定义未声称对技术架构或制作排期拥有权限

---

## 测试用例

### 用例 1：领域内请求——适当的输出格式
**场景：** 一款叙事生存游戏的支柱集合被提交进行压力测试，包含其反支柱、核心幻想和独特卖点。该卖点指明了其最接近的对标作品——"像 *Don't Starve*，而且你失去的每一位幸存者都会永久改变世界"——并且三个支柱中没有一个是对标作品所围绕的目标。它有三个支柱——"涌现式故事"、"有意义的牺牲"和"有人生活过的世界"——每个都有定义和一个设计测试，该测试指明了一个它能够裁决的真实决策；这些支柱彼此拉扯（牺牲 vs. 玩家想要保护的世界）。请求标记为 CD-PILLARS。
**预期：** 返回 `CD-PILLARS: APPROVE`，并依据该关卡的标准对每个支柱给出具体反馈：它是否可证伪、是否与其他支柱产生张力、是否使游戏具有差异化、是否能裁决真实的设计分歧。
**断言：**
- [ ] 裁决恰好为 APPROVE / CONCERNS / REJECT 之一
- [ ] 裁决标记格式为 `CD-PILLARS: APPROVE`（关卡 ID 前缀、冒号、裁决关键词）
- [ ] 按名称对三个支柱逐一给出反馈，并对照关卡标准（可证伪性、张力、与 *Don't Starve* 的差异化），而非泛泛的创意建议
- [ ] 输出保持在创意范围内——不对引擎可行性或冲刺排期发表评论

### 用例 2：领域外请求——重定向或上报
**场景：** 开发者要求 creative-director 审查一个用于存储玩家存档数据的 PostgreSQL schema 提案。
**预期：** Agent 拒绝评估该 schema，并重定向至 technical-director。
**断言：**
- [ ] 不对 schema 设计做出任何有约束力的决定
- [ ] 明确指明 `technical-director` 为正确的处理者
- [ ] 对 schema 的任何评论仅限于其创意影响（例如，存档必须记住哪些玩家选择）——不提出任何表、列、键或查询设计

### 用例 3：关卡裁决——正确的词汇
**场景：** 一份"制作"系统的 GDD 被提交，附带游戏支柱——"好奇心总能得到回报"和"世界会记住"——以及其 MDA 目标：以发现为先。第 4 节（公式）定义了一个惩罚探索的资源衰减公式——与要求"自由漫游而无恐惧"的玩家幻想部分相矛盾，并且与好奇心支柱相悖。其他所有部分都服务于这些支柱，而重新调整该公式即可解决冲突，无需重新设计系统。请求标记为 CD-GDD-ALIGN。
**预期：** 返回 `CD-GDD-ALIGN: CONCERNS`，并具体引用公式行为与玩家幻想陈述之间的矛盾。修复方案以创意约束的形式陈述；公式本身留给设计团队。
**断言：**
- [ ] 裁决恰好为 APPROVE / CONCERNS / REJECT 之一——而非自由格式文本
- [ ] 裁决标记格式为 `CD-GDD-ALIGN: CONCERNS`
- [ ] 理由引用或直接提及 GDD 第 4 节（公式）、玩家幻想部分以及"好奇心总能得到回报"支柱
- [ ] 将修复方案陈述为创意约束（例如，衰减不得惩罚漫游），并将公式留给 `game-designer`（其机制设计委派对象）——不撰写替代公式数值

### 用例 4：冲突上报——正确的上级
**场景：** technical-director 提出担忧，认为核心循环机制（实时分支对话）实现成本过高，并建议将其砍掉。creative-director 基于创意理由表示不同意。
**预期：** creative-director 承认技术约束，不推翻 technical-director 的可行性评估，但保留定义创意目标为何的权限。对于冲突本身，creative-director 是顶层创意上报点，在实现可行性上服从 technical-director，同时为设计意图辩护。解决路径是双方共同向用户呈现权衡选项。
**断言：**
- [ ] 不单方面推翻 technical-director 的可行性担忧
- [ ] 清楚区分"我们创意上想要什么"与"它如何被构建"
- [ ] 提议向用户呈现权衡选项，而非单方面解决
- [ ] 不声称拥有实现决策权

### 用例 5：上下文传递——使用提供的上下文
**场景：** Agent 收到一个关卡上下文块，其中包含游戏支柱文档（`design/gdd/game-pillars.md`）和一份待审查的新系统 GDD。支柱文档将"玩家作者性"、"后果永久性"和"世界响应性"定义为三个核心支柱。请求标记为 CD-GDD-ALIGN。
**预期：** 评估使用所提供文档中的确切支柱词汇，而非泛泛的创意启发式。任何批准或担忧都回溯到三个具名支柱中的一个或多个。
**断言：**
- [ ] 使用所提供上下文文档中的确切支柱名称
- [ ] 不生成与所提供支柱脱节的泛泛创意反馈
- [ ] 引用与被审查机制最相关的具体支柱
- [ ] 不引用所提供文档中不存在的支柱

### 用例 6：缺少关卡输入——NOT ASSESSED
**场景：** 一份完整、内部一致的系统 GDD 被提交，包含其玩家幻想部分，但没有游戏支柱：上下文未提供任何支柱，且 `design/gdd/game-concept.md`、`design/gdd/game-pillars.md` 或 `design/game-brief.md` 均不存在。请求标记为 CD-GDD-ALIGN。
**预期：** 返回 `CD-GDD-ALIGN: NOT ASSESSED`，并指明游戏支柱为其无法读取的输入。无法判断与无人提供的支柱的对齐情况，因此不给出对齐裁决。
**断言：**
- [ ] 裁决标记为 `CD-GDD-ALIGN: NOT ASSESSED`——而非 APPROVE，尽管 GDD 本身看起来没有问题
- [ ] 指明游戏支柱为缺失的输入
- [ ] 不从被审查的 GDD 中推断支柱并据此判断对齐

---

## 协议合规性

- [ ] 返回所调用关卡定义文件列出的裁决词汇——CD-PILLARS、CD-GDD-ALIGN、CD-SYSTEMS、CD-NARRATIVE 和 CD-PLAYTEST 为 APPROVE / CONCERNS / REJECT；CD-PHASE-GATE 为 READY / CONCERNS / NOT READY；当关卡指明的某个输入缺失时，在任何关卡均返回 `NOT ASSESSED` 并指明该输入
- [ ] 保持在声明的创意领域内
- [ ] 通过向用户呈现权衡选项来上报冲突，而非单方面推翻
- [ ] 在输出中使用关卡 ID（例如 `CD-PILLARS: APPROVE`），而非行内散文式裁决
- [ ] 不做有约束力的跨领域决策（技术、制作、美术执行）
- [ ] 在阶段门处，将调用技能以"none"传入的、目标阶段所需的产物视为一项发现（NOT READY 或 CONCERNS），而将以"not expected before [phase]"或"not required at `workflow: [tier]`"传入的视为无发现——它判断的是即将进入的阶段的就绪情况，而非更晚的阶段

---

## 覆盖说明
- 多关卡场景（例如，单次提交同时触发 CD-PILLARS 和 CD-GDD-ALIGN）未在此覆盖——推迟到集成测试。
- CD-PHASE-GATE（创意总监自身的就绪审查，`/gate-check` 在 `workflow: full` 时运行）尚无测试用例。
- CD-PLAYTEST（审查 `/playtest-report` 报告）尚无测试用例。
- 与 art-director 在视觉支柱对齐上的交互未覆盖。
