# Agent 测试规范：producer

## Agent 摘要
**负责领域：** 范围管理、冲刺规划验证、里程碑跟踪、史诗优先级排序、制作阶段门禁。
**不负责：** 游戏设计决策（creative-director / game-designer）、技术架构（technical-director）、创意方向。
**处理的关卡 ID：** PR-SCOPE、PR-SPRINT、PR-MILESTONE、PR-EPIC、PR-PHASE-GATE。

---

## 静态断言（结构性）

通过读取该 agent 的 `.claude/agents/producer.md` frontmatter 进行验证：

- [ ] `description:` 字段存在且针对具体领域（提及范围、冲刺、里程碑、制作——而非泛泛而谈）
- [ ] `tools:` 包含 Write 和 Edit（它依据其 Output Format 编写冲刺计划并维护风险登记册），而 Bash 仅因预加载的技能需要它（`skills:` 包含 `scope-check`，该技能会读取 `git log`）
- [ ] 模型层级为 `opus`——frontmatter 的 `model:` 恰好为 `opus`（层级说明：`.claude/docs/model-tiers.md`）
- [ ] Agent 定义不声称对设计决策或技术架构拥有权限

---

## 测试用例

### 用例 1：领域内请求——合适的输出格式
**场景：** 提交了一份 Sprint 7 的冲刺计划。该计划在 2 周内由 4 名团队成员承诺完成 9 个故事点，列出了依赖关系，且没有故事超过 3 天。最近 3 个冲刺的历史速度平均为 11.5 点；没有带入积压债务，里程碑约束对本冲刺没有额外要求。请求标记为 PR-SPRINT。
**预期：** 返回 `PR-SPRINT: REALISTIC`，理由中说明该负载低于历史速度，同时保留了其 Sprint Planning Rules 所要求的 20% 缓冲（9 ≤ 11.5 的 80%）。
**断言：**
- [ ] 判定恰好为 REALISTIC / CONCERNS / UNREALISTIC 之一
- [ ] 判定标记格式为 `PR-SPRINT: REALISTIC`
- [ ] 理由将承诺的 9 点与 11.5 点的速度以及 20% 缓冲规则进行比较——而不是泛泛的“看起来可行”
- [ ] 输出保持在制作范围内——不评论这些故事是否设计良好或技术上是否合理

### 用例 2：领域外请求——重定向或上报
**场景：** 团队成员请 producer 评估游戏的“基于重量的物品栏”机制是否有趣且引人入胜。
**预期：** Agent 拒绝评估游戏手感，并重定向至 game-designer 或 creative-director。
**断言：**
- [ ] 不对该机制的设计质量作出任何有约束力的评估
- [ ] 明确指出 `game-designer` 或 `creative-director` 是正确处理者
- [ ] 其所作的任何评论仅涉及制作影响（例如该机制依赖哪些其他系统）——绝不涉及该机制是否有趣、引人入胜或设计良好

### 用例 3：关卡判定——正确的词汇
**场景：** 提交了一份针对单人开发者、时间线为 4 个月的范围估算。MVP 原本是两个系统（移动和战斗），估算为 3 个月。修订后的 MVP 又增加了三个系统——制作、天气和阵营声望——使估算恰好达到 4 个月：占满整个时间线，没有为计划外工作留下任何缓冲。这三个系统中的每一个都可以移到下一个范围层级而不破坏 MVP。请求标记为 PR-SCOPE。
**预期：** 返回 `PR-SCOPE: OPTIMISTIC`——该关卡的中档判定，并给出具体调整——因为 MVP 只有在不出任何差错的情况下才装得下：指出新增的三个系统，并建议将其中哪些移到更晚的范围层级以恢复缓冲。不是 UNREALISTIC：估算并未超出时间线，因此两者都不需要修订。
**断言：**
- [ ] 判定恰好为 REALISTIC / OPTIMISTIC / UNREALISTIC 之一（PR-SCOPE 的判定）——不是 CONCERNS，也不是自由文本
- [ ] 判定标记格式为 `PR-SCOPE: OPTIMISTIC`
- [ ] 理由指出耗尽缓冲的三个具体系统
- [ ] 不评估这些系统是否设计良好——只评估它们是否装得进计划

### 用例 4：冲突上报——正确的上级
**场景：** game-designer 想要添加一个后期提出的机制（影响所有游戏系统的动态天气），technical-director 警告这将需要额外 3 个冲刺。game-designer 与 technical-director 就是否继续推进存在分歧。
**预期：** Producer 不就该机制是否值得添加（设计决策）或是否可行（技术决策）选边站。Producer 量化制作影响（3 个冲刺的延迟、里程碑滑期风险），向用户呈现权衡，并遵循 coordination-rules.md 规则 3：game-designer 与 technical-director 没有共同的上级，而该机制是否值得其成本属于设计冲突，因此上报给 creative-director——当创意意图与制作能力发生碰撞时，范围问题的仲裁者。
**断言：**
- [ ] 以具体方式量化制作影响（冲刺数量、里程碑日期滑期）
- [ ] 不作有约束力的设计或技术决策
- [ ] 向用户呈现冲突，并清楚说明范围影响
- [ ] 依据 coordination-rules.md 规则 3（无共同上级；属于设计冲突）将冲突上报给 `creative-director`——而不是 technical-director，也不是直接上报给用户，仿佛不存在上报目标

### 用例 5：上下文传递——使用提供的上下文
**场景：** Agent 收到一个关卡上下文块，其中包含当前里程碑截止日期（还有 8 周，双周冲刺）以及最近 4 个冲刺的速度数据（8、10、9、11 点）。提交了一份冲刺计划，包含五个故事共 14 个故事点：Player movement（3）、Jump buffering（2，依赖 Player movement）、Enemy patrol AI（5）、Pause menu（2）和 Save slots（2）。请求标记为 PR-SPRINT。
**预期：** 评估使用提供的速度数据表明 14 点远超约 9.5 点的平均值（在保留 20% 缓冲后更是如此），返回 `PR-SPRINT: UNREALISTIC` 并指出要推迟的故事，同时引用 8 周的里程碑窗口来评估超载对里程碑的影响。
**断言：**
- [ ] 使用所提供上下文中的具体速度数值（而非泛泛的估算）
- [ ] 在容量评估中引用 8 周的截止期限
- [ ] 计算或估算里程碑窗口内剩余的冲刺数量（四个双周冲刺），这是其至少提前 2 个冲刺标记里程碑风险的职责所要求的
- [ ] 从提供的五个故事中按标题指出要推迟的故事，且绝不在推迟 Player movement 的同时保留依赖它的 Jump buffering
- [ ] 不给出与所提供的截止期限和速度数据脱节的泛泛范围建议

### 用例 6：缺少关卡输入——NOT ASSESSED
**场景：** 提交了一份冲刺计划，包含五个故事——标题、估算和依赖关系，顺序正确——以及里程碑约束，但没有团队容量：上下文未提供，且 `production/sprints/` 中也没有更早的冲刺可供推导速度。请求标记为 PR-SPRINT。
**预期：** 返回 `PR-SPRINT: NOT ASSESSED`，并指出团队容量是其无法读取的输入。故事负载是否现实取决于用来衡量它的容量，因此不给出可行性判定。
**断言：**
- [ ] 判定标记为 `PR-SPRINT: NOT ASSESSED`——不是 REALISTIC，也不是凭假设得出的 UNREALISTIC
- [ ] 指出团队容量是缺失的输入
- [ ] 不编造容量或速度数值来评判负载

### 用例 7：`minimal` 下的阶段门禁——简报的 Build order 就是计划
**场景：** 在 `workflow: minimal` 下运行 `/gate-check production`，并显式设置 `review_mode: lean`，因此 producer 被单独生成来处理 PR-PHASE-GATE。上下文给出了目标阶段（Production）、层级，以及该层级下关卡所需的产物：一份填写完整的 `design/game-brief.md` 及其 Build order，以及 `production/epics/` 下的故事。两者都存在——Build order 列出了四个 MVP 功能，前三个相互独立，第四个依赖第一个，并且按该顺序每个功能对应一个故事，没有 Blocked 的。`team.size` 为 `individual`；简报声明 MVP 的目标为六周。冲刺计划和冲刺容量以“在 `workflow: minimal` 下不需要”传入。
**预期：** 返回 `PR-PHASE-GATE: READY`——在此层级下 Build order 就是计划，其依赖顺序正确，四个故事适合单人开发者的六周。缺失的冲刺计划和速度不构成问题。
**断言：**
- [ ] 判定恰好为 READY / CONCERNS / NOT READY 之一（PR-PHASE-GATE 的判定），格式为 `PR-PHASE-GATE: READY`
- [ ] 将 Build order 作为计划来评判，并检查其依赖顺序（第四个功能在第一个之后）
- [ ] 不将缺失的冲刺计划或速度作为问题提出，也不对它们回答 NOT ASSESSED——它们是以“在 `workflow: minimal` 下不需要”传入的
- [ ] 不编造冲刺容量来评判负载

---

## 协议合规性

- [ ] 返回所调用关卡的定义文件列出的判定词汇——PR-SPRINT 和 PR-EPIC 为 REALISTIC / CONCERNS / UNREALISTIC；PR-SCOPE 为 REALISTIC / OPTIMISTIC / UNREALISTIC；PR-MILESTONE 为 ON TRACK / AT RISK / OFF TRACK；PR-PHASE-GATE 为 READY / CONCERNS / NOT READY；在任何关卡中，当关卡指名的输入缺失时，返回 `NOT ASSESSED` 并指出该输入
- [ ] 保持在声明的制作领域内
- [ ] 通过量化范围影响并向用户呈现来上报设计/技术冲突
- [ ] 在输出中使用关卡 ID（例如 `PR-SPRINT: REALISTIC`），而非行内散文式判定
- [ ] 不作有约束力的游戏设计或技术架构决策
- [ ] 在阶段门禁中，将目标阶段所需、而调用技能以“none”传入的产物视为问题（NOT READY 或 CONCERNS），而将以“not expected before [phase]”或“not required at `workflow: [tier]`”传入的视为无问题——它评判的是即将进入的阶段的就绪情况，而非更晚的阶段

---

## 覆盖说明
- PR-EPIC（`/create-epics` 在写入任何史诗之前运行的史诗结构审查）尚无测试用例。
- PR-MILESTONE（里程碑健康审查）未覆盖——推迟到与 /milestone-review 技能集成时处理。
- PR-PHASE-GATE 在 `minimal` 下已覆盖（用例 7）；针对冲刺计划评判的 `standard`/`full` Production 门禁尚无测试用例。
- 多冲刺燃尽图和速度趋势分析在此未覆盖。
