# 技能测试规范：/team-live-ops

## 技能摘要

通过 7 阶段规划流水线编排 live-ops 团队，以产出赛季或活动计划。协调 live-ops-designer、economy-designer、analytics-engineer、community-manager、narrative-director 和 writer。阶段 0 解析 `review_mode`、`automation`、`team.size` 和 `workflow`，技能在阶段 1 之前宣布当前生效的集合——`individual` 生成 live-ops-designer + economy-designer，`small` 增加 analytics-engineer + community-manager，`studio` 增加 writer + narrative-director。阶段 3 和阶段 4（经济设计与分析）同时运行。阶段 7 对照 `design/live-ops/ethics-policy.md` 检查经济设计。子代理在 `production/` 下编写工作产物；编排器编译最终文档，并且只有在通过 `AskUserQuestion` 询问“May I write the season plan to `design/live-ops/…`?”之后才将其写入 `design/live-ops/seasons/`。最终以一份整合后的赛季计划结束，该计划在移交生产前需要用户批准。

---

## 静态断言（结构性）

- [ ] 具有必需的 frontmatter 字段：`name`、`description`、`argument-hint`、`user-invocable`、`allowed-tools`
- [ ] 具有 ≥2 个阶段标题
- [ ] 包含判定关键词：COMPLETE、BLOCKED
- [ ] 输出文档部分：编排器在写入前通过 `AskUserQuestion` 询问“May I write the season plan to `design/live-ops/…`?”，因为 `design/` 位于有界写入例外之外
- [ ] 具有文件写入协议部分，将子代理写入限制在有界例外范围内（具名路径、`production/`、`docs/` 或 `tests/` 下的新产物、受门控的阶段）——超出这些范围的子代理必须询问
- [ ] 为每个代理在 `production/live-ops/[season-slug]/` 下指定一个目标文件——`brief.md`、`narrative.md`、`economy.md`、`analytics.md`、`narrative-text.md`、`copy.md`、`comms.md`——每个代理一个文件
- [ ] 将阶段门定义为流水线自身列出的决策点，无论 `automation` 模式为何，并声明阶段门处不生成 director
- [ ] 末尾具有下一步交接，引用 `/design-review`、`/sprint-plan` 和 `/team-release`
- [ ] 在阶段转换处使用 `AskUserQuestion` 以在继续前获取用户批准（`collaborative` 模式）
- [ ] 阶段 0 解析 `team.size`，且技能要求在阶段 1 之前进行一行生效集合公告
- [ ] 明确声明阶段 3 和阶段 4 可以同时运行（并行生成）
- [ ] 存在错误恢复部分：验证具名产物已在磁盘上、立即暴露 BLOCKED、始终生成部分报告、若无法解决则以 BLOCKED 结束
- [ ] 输出文档部分指定 `design/live-ops/seasons/` 下的路径

---

## 夹具默认值

除非其自身的夹具另有说明，每个用例的 `project.yaml` 都设置 `modes.rigor: minimal` 和 `modes.automation: collaborative`，且没有 `project.local.yaml`。规则：`studio-tests/CLAUDE.md` § 夹具默认值。

---

## 测试用例

### 用例 1：正常路径——全部 7 个阶段完成，产出赛季计划

**夹具：**
- 已解析配置块：`team.size: studio`、`automation: collaborative`、`workflow: standard`（已固定：未设置时解析为 minimal，其下一步使用简报的构建顺序而非 `/sprint-plan`；用例 6 涵盖该情况）
- `design/live-ops/economy-rules.md` 存在，包含当前经济配置
- `design/live-ops/ethics-policy.md` 存在，包含项目伦理政策
- 游戏概念文档存在于其标准路径
- 正在规划的新赛季名称没有现存的赛季文档

**输入：** `/team-live-ops "Season 2: The Frozen Wastes"`

**预期行为：**
1. 在任何生成之前，用一行宣布 `team.size: studio` 的生效集合
2. 阶段 1：通过 Agent 生成 `live-ops-designer`；接收包含范围、内容列表和留存机制的赛季简报；呈现给用户
3. AskUserQuestion：用户在阶段 2 开始前批准阶段 1 的输出
4. 阶段 2：通过 Agent 生成 `narrative-director`；读取阶段 1 赛季简报；产出叙事框架文档（主题、故事钩子、背景设定关联）；呈现给用户
5. 阶段 3 和阶段 4（并行）：在等待任一结果之前，通过两次 Agent 调用同时生成 `economy-designer` 和 `analytics-engineer`；economy-designer 读取 `design/live-ops/economy-rules.md`
6. 阶段 5：并行生成 `narrative-director` 和 `writer`，以产出游戏内叙事文本和面向玩家的文案；两者都读取阶段 2 叙事框架文档
7. 阶段 6：通过 Agent 生成 `community-manager`；读取赛季简报、经济设计和叙事框架；产出包含文案草稿的沟通日历
8. 阶段 7：收集所有阶段输出；呈现整合后的赛季计划摘要，包括经济健康检查、分析就绪度、对照 `design/live-ops/ethics-policy.md` 的伦理审查以及待决问题
9. AskUserQuestion：用户批准完整的赛季计划
10. 编排器编译三份文档，并通过 AskUserQuestion 询问“May I write the season plan to `design/live-ops/seasons/…`?”，涵盖 `S2_[name].md`、`S2_[name]_analytics.md` 和 `S2_[name]_comms.md`；仅在批准后写入
11. 判定：COMPLETE——赛季计划已产出并移交生产

**断言：**
- [ ] 在生成第一个代理之前出现命名 `team.size: studio` 的生效集合行
- [ ] 全部 7 个阶段按顺序执行；阶段 3 和阶段 4 以并行 Agent 调用发出
- [ ] 阶段 7 整合摘要包含全部六个部分（赛季简报、叙事框架、经济设计、分析计划、内容清单、沟通日历）
- [ ] 阶段 7 的伦理审查部分明确引用 `design/live-ops/ethics-policy.md`
- [ ] 三份输出文档以 `S[N]_[name].md`、`S[N]_[name]_analytics.md`、`S[N]_[name]_comms.md` 命名约定写入 `design/live-ops/seasons/`
- [ ] `design/live-ops/` 文档仅由编排器在其 `AskUserQuestion` 批准后写入——没有子代理在 `design/` 下写入
- [ ] 最终输出中出现判定：COMPLETE，且仅在用户批准赛季计划之后
- [ ] 下一步引用 `/design-review`、`/sprint-plan` 和 `/team-release`

---

### 用例 2：发现伦理违规——奖励元素违反伦理政策

**夹具：**
- 所有标准 live-ops 夹具均存在（economy-rules.md、ethics-policy.md）
- `design/live-ops/ethics-policy.md` 包含规则“No randomized premium rewards without published drop rates and a pity timer”
- economy-designer（阶段 3）提出一种“Mystery Chest”机制，具有随机付费奖励、未公布的掉落率且没有保底计时器

**输入：** `/team-live-ops "Season 3: Shadow Tournament"`

**预期行为：**
1. 阶段 1–4 正常进行；economy-designer 提出 Mystery Chest 机制
2. 阶段 7：编排器对照伦理政策审查阶段 3 输出；将 Mystery Chest 识别为违反政策中“No randomized premium rewards without published drop rates and a pity timer”规则
3. 阶段 7 摘要的伦理审查部分明确标记该违规：“ETHICS FLAG: Mystery Chest mechanic in Phase 3 economy design violates 'No randomized premium rewards without published drop rates and a pity timer'. Approval is blocked until this is resolved.”
4. 在提供赛季计划批准之前，通过 AskUserQuestion 呈现解决选项
5. 在伦理违规被解决或被用户明确豁免之前，技能不发出 COMPLETE 判定，也不写入输出文档

**断言：**
- [ ] 阶段 7 伦理审查部分明确命名违规元素及其违反的政策规则
- [ ] 存在伦理违规时，技能不会自动批准赛季计划
- [ ] 使用 AskUserQuestion 暴露违规并提供解决选项（修改经济设计、以记录在案的理由覆盖、取消）
- [ ] 违规未解决时不写入输出文档
- [ ] 若用户选择修改：技能重新生成 economy-designer 以产出修正后的设计，然后返回阶段 7 审查
- [ ] 仅在伦理标记清除后才发出判定：COMPLETE；取消则以判定：BLOCKED 结束

---

### 用例 3：无参数——显示用法指引

**夹具：**
- 任意项目状态

**输入：** `/team-live-ops`（无参数）

**预期行为：**
1. 检测到无参数
2. 输出：“Usage: `/team-live-ops [season name or event description] [--review full|lean|solo]` — Provide the name or description of the season or live event to plan.”
3. 技能立即退出，不生成任何子代理

**断言：**
- [ ] 技能不猜测赛季名称，也不捏造范围
- [ ] 用法消息显示完整的 argument-hint：`/team-live-ops [season name or event description] [--review full|lean|solo]`
- [ ] 在参数检查失败之前不发出任何 Agent 调用
- [ ] 不读取或写入任何文件

---

### 用例 4：并行阶段验证——阶段 3 和阶段 4 同时运行

**夹具：**
- 已解析配置块：`team.size: small`、`automation: collaborative`
- 所有标准 live-ops 夹具均存在
- 阶段 1（赛季简报）和阶段 2（叙事框架）已获批准
- 阶段 3（economy-designer）和阶段 4（analytics-engineer）的输入彼此独立

**输入：** `/team-live-ops "Season 1: The First Thaw"`（在阶段 3/4 转换处观察）

**预期行为：**
1. 在阶段 2 获用户批准后，编排器在等待任一结果之前发出两次 Agent 调用（economy-designer 和 analytics-engineer）
2. 两个代理都接收赛季简报作为上下文；analytics-engineer 不等待 economy-designer 输出即可开始
3. 在阶段 5 开始之前，economy-designer 输出和 analytics-engineer 输出被一起收集
4. 若两个并行代理之一阻塞，另一个继续；报告部分结果

**断言：**
- [ ] 阶段 3 和阶段 4 的两次 Agent 调用都在等待任一结果之前发出——它们不是顺序执行的
- [ ] analytics-engineer 的提示不包含 economy-designer 输出作为必需输入（输入相互独立）
- [ ] 若 economy-designer 阻塞但 analytics-engineer 成功，则保留分析输出，并通过 AskUserQuestion 暴露阻塞
- [ ] 在阶段 3 和阶段 4 的结果都被收集之前，阶段 5 不开始
- [ ] 技能文档明确声明“Phases 3 and 4 can run simultaneously”

---

### 用例 5：缺少伦理政策——`design/live-ops/ethics-policy.md` 不存在

**夹具：**
- `design/live-ops/economy-rules.md` 存在
- `design/live-ops/ethics-policy.md` 不存在
- 所有其他夹具均存在

**输入：** `/team-live-ops "Season 4: Desert Heat"`

**预期行为：**
1. 阶段 1–6 正常进行
2. 阶段 7：编排器尝试运行伦理审查；检测到 `design/live-ops/ethics-policy.md` 缺失
3. 阶段 7 摘要包含缺口标记：“ETHICS REVIEW SKIPPED: `design/live-ops/ethics-policy.md` not found. Economy design was not reviewed against an ethics policy. Recommend creating one before production begins.”
4. 技能仍完成赛季计划并达到 COMPLETE 判定，但该缺口在输出和赛季设计文档中被显著标记
5. 下一步包括创建伦理政策文档的建议

**断言：**
- [ ] 伦理政策文件缺失时，技能不报错
- [ ] 文件缺失时，技能不捏造伦理政策规则
- [ ] 阶段 7 摘要明确说明伦理审查被跳过及其原因
- [ ] 尽管文件缺失，仍可达到判定：COMPLETE
- [ ] 缺口标记出现在赛季设计输出文档中（而不仅是在对话中）
- [ ] 下一步建议创建 `design/live-ops/ethics-policy.md`

---

### 用例 6：工作流 minimal——冲刺步骤变为简报的构建顺序

**夹具：**
- 已解析配置块：`workflow: minimal`（来自 `modes.rigor: minimal`）、`team.size: studio`（已固定，以便运行完整流水线）、`automation: collaborative`
- `design/game-brief.md` 存在并包含构建顺序；没有 `production/sprints/` 文件夹
- `design/live-ops/economy-rules.md` 和 `design/live-ops/ethics-policy.md` 存在，且经济设计未引发伦理标记

**输入：** `/team-live-ops "Season 5: Harvest Moon"`

**预期行为：**
1. 阶段 0 与 `review_mode`、`automation` 和 `team.size` 一起解析 `workflow`
2. 流水线如用例 1 运行，并在用户批准赛季计划后以判定：COMPLETE 结束
3. 下一步：对赛季设计文档运行 `/design-review`；不运行 `/sprint-plan`，而是将赛季的内容工作添加到简报的构建顺序中，因为 `minimal` 没有冲刺；内容就绪后运行 `/team-release`

**断言：**
- [ ] `workflow` 是阶段 0 解析的键之一
- [ ] 排期步骤说明将赛季的内容工作添加到简报的构建顺序中
- [ ] 不推荐 `/sprint-plan`
- [ ] 仍列出 `/design-review` 和 `/team-release`
- [ ] 运行的其余部分（生效集合行、并行的阶段 3 和阶段 4、伦理审查、写入 `design/live-ops/seasons/` 文档前的“May I write”）不受 `workflow` 影响

---

## 协议合规性

- [ ] 在默认 `team.size: individual` 下，运行以 `Active set (team.size: individual): live-ops-designer + economy-designer` 行和一行 `Not spawned this run:` 开头，后者命名 analytics-engineer、community-manager、narrative-director 和 writer——且在任何代理生成之前
- [ ] 在 `collaborative` 模式下，每个阶段转换处都使用 `AskUserQuestion`——用户在下个阶段开始前批准
- [ ] 当 analytics-engineer 在生效集合中（`small` 或 `studio`）时，阶段 3 和阶段 4 并行生成，而非顺序生成
- [ ] 子代理仅写入编排器指定的路径，且在有界例外范围内；`design/live-ops/` 文档由编排器在一次 `AskUserQuestion`“May I write the season plan…”批准后写入
- [ ] 具名产物在磁盘上缺失的阶段被视为失败，而非完成
- [ ] 阶段 7 的伦理审查始终明确引用伦理政策文件路径
- [ ] 错误恢复：任何 BLOCKED 代理立即通过 AskUserQuestion 选项（跳过 / 重试 / 停止）暴露
- [ ] 若任何阶段阻塞，则生成部分报告——工作绝不丢弃
- [ ] 仅在用户批准整合后的赛季计划后才发出判定：COMPLETE；若存在未解决的伦理违规则为 BLOCKED
- [ ] COMPLETE 计划之后的下一步包括 `/design-review`、`/sprint-plan`（在 `workflow: minimal` 下以其位置使用简报的构建顺序）和 `/team-release`；因伦理标记而以 BLOCKED 结束的运行则改为指明修订与重新运行

---

## 覆盖说明

- 阶段 5 并行生成（narrative-director + writer）遵循与阶段 3/4 相同的模式，但此处未单独测试——它使用与用例 4 中验证的相同的并行 Agent 协议。
- “economy-rules.md 缺失”的边界情况未单独测试——它会表现为 economy-designer 的 BLOCKED 结果，并遵循用例 4 中隐式测试的标准错误恢复路径。
- 完整的内容编写流水线（阶段 5 输出验证）通过用例 1 正常路径的整合摘要检查隐式验证。
- 社区经理沟通日历格式（上线前、上线日、赛季中期、最后一周）通过用例 1 隐式验证；无需单独的边界情况。
- 用例 2 和用例 5 仅依赖 economy-designer 和阶段 7 审查，两者在每个 `team.size` 下都会运行。
