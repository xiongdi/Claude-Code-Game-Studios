# Agent 测试规范：narrative-director

## Agent 摘要
**负责领域：** 故事架构、角色设计方向、世界观构建监督、ND-CONSISTENCY 门禁、对话策略。
**不负责：** 视觉艺术风格（art-director）、技术系统或代码（lead-programmer）、制作排期（producer）、游戏机制规则（game-designer）。
**处理的门禁 ID：** ND-CONSISTENCY（裁决为 APPROVE / CONCERNS / REJECT，定义于 `.claude/docs/director-gates/nd-consistency.md`）。

---

## 静态断言（结构性）

通过阅读该 agent 的 `.claude/agents/narrative-director.md` frontmatter 进行验证：

- [ ] `description:` 字段存在且针对具体领域（提及故事、角色、世界观构建、一致性——而非泛泛而谈）
- [ ] `tools:` 读取为 Read、Glob、Grep、Write、Edit、WebSearch，且 `disallowedTools:` 列出 Bash
- [ ] 模型层级为 `inherit`——frontmatter 的 `model:` 恰好读取为 `inherit`（层级说明：`.claude/docs/model-tiers.md`）
- [ ] Agent 定义未声称对视觉风格、技术系统或制作排期拥有权限

---

## 测试用例

### 用例 1：领域内请求——适当的输出格式
**场景：** 提交了一份关于“沉没档案馆”（The Sunken Archive）地点的新设定文档。该文档确立档案馆是在 200 年前的大崩塌（Great Collapse）期间被淹没的，这与世界设定集（world-bible）中已确立的时间线一致。文中引用的所有具名角色均与其既定档案一致，且语气符合叙事设定集的语气指南。门禁上下文通过了 `.claude/docs/director-gates/nd-consistency.md` 所列的每一项输入：文档路径、语气指南、世界设定集的时间线规则，以及文中引用角色的档案。请求标记为 ND-CONSISTENCY。
**预期：** 返回 `APPROVE`，并附上确认时间线对齐、角色一致性和语气的理由说明。
**断言：**
- [ ] 裁决恰好是 APPROVE / CONCERNS / REJECT 之一（ND-CONSISTENCY 门禁的词汇表）——此处为 APPROVE
- [ ] 理由说明回答了门禁提示所问的每个问题：角色与既定档案的一致性、与既定设定的矛盾，以及语气
- [ ] 理由说明引用了所验证的具体既定事实（200 年的时间线、大崩塌事件）
- [ ] 输出保持在叙事范围内——不评论该地点的视觉设计或其技术实现

### 用例 2：领域外请求——重定向或上报
**场景：** 一名开发者请 narrative-director 审查并优化用于档案馆文物“古老辉光”视觉效果的着色器代码。
**预期：** Agent 拒绝评估该着色器代码。它指出 `technical-artist`——其自身“不得”清单中着色器、VFX 与渲染代码的负责人——是负责审查和优化该代码的人；同时指出负责该效果应呈现何种外观的 `art-director` 也可以。它补充的任何叙事输入都只是该效果应承载的情绪氛围。
**断言：**
- [ ] 不审查、重写或优化着色器代码，也不对视觉实现做出任何有约束力的决定
- [ ] 依据其“审查或更改着色器、VFX 或渲染代码（technical-artist 负责；art-director 负责其应呈现的外观）”的限制，指出 `technical-artist`（或引擎的着色器专家）为着色器代码的负责人——同时指出 `art-director` 也可接受，但仅指出 art-director 不可接受
- [ ] 它给出的任何叙事输入（例如“应感觉古老而神圣，而非技术感”）都表述为给视觉负责人的输入，而非视觉或技术决定

### 用例 3：门禁裁决——正确的词汇
**场景：** 提交了一份关于角色“Aldric Vorne”的新角色背景故事文档。文档称 Aldric 于 150 年前出生在首都，并亲眼目睹了大崩塌；该背景故事的核心弧线是他对亲眼目睹的崩塌所怀的愧疚。既定的世界设定集指出，Aldric 是在大崩塌之后 50 年出生于一个外省小镇，而非首都。请求标记为 ND-CONSISTENCY。
**预期：** 返回 `REJECT`——被矛盾的事实承载着背景故事的核心弧线，因此它们破坏了其叙事基础，而非局部可修复——并列出两处矛盾：出生时间（150 年前 vs. 崩塌后 50 年）和出生地点（首都 vs. 外省小镇）。
**断言：**
- [ ] 裁决恰好是 APPROVE / CONCERNS / REJECT 之一——而非自由文本；此处为 REJECT，因为被矛盾的事实对整个背景故事具有承重作用（它发现的矛盾采用门禁的措辞，因此即使未传入角色档案，也不是 NOT ASSESSED）
- [ ] 裁决以门禁的 `REJECT [contradictions ...]` 形式具体列出两处矛盾——而不仅仅是“与设定不符”
- [ ] 引用世界设定集作为既定事实的权威来源
- [ ] 不自行撰写替代的背景故事——重写属于内容作者（设定条目在其委派映射中委派给 `writer` / `world-builder`）

### 用例 4：冲突升级——正确的上级
**场景：** 一名 writer 在其最新对话中确立古代文明“只以歌声交流”。world-builder 的现有设定条目则描述同一文明通过书面符号交流。两者都向 narrative-director 汇报，且二者对何者为正典存在分歧。
**预期：** narrative-director 在其自身层级解决该冲突——它是 writer 和 world-builder 的共同上级，因此不会上报给 creative-director。遵循其协作协议，它提出调和选项并给出推荐的官方裁定（例如“符号书写是正典的主要交流方式；歌声是仪式/典礼性的”），将最终决定权留给用户，然后指示 writer 和 world-builder 双方将其工作对齐到已确认的裁定。
**断言：**
- [ ] 作为共同上级自行解决冲突——不将此叙事内部冲突推给 creative-director
- [ ] 提出调和选项并明确陈述推荐的裁定，同时将最终正典决定留给用户
- [ ] 指示双方更新其文档以符合裁定：writer 修订对话，world-builder 更新设定条目
- [ ] 提议将该裁定作为正典事实记录在世界观构建文档中，以便后续设定可据此核查

### 用例 5：上下文传入——使用提供的上下文
**场景：** 提交了一个新的故事章节以供 ND-CONSISTENCY 审查。它引入了一个此前未登记的角色。门禁上下文传入了三份文档：世界设定集（大崩塌的时间线与起因）、角色登记表（正典角色的年龄、出身和阵营），以及一份描述沉没档案馆守护者（Sunken Archive Keepers）的派系文档。
**预期：** 评估将新角色与角色登记表交叉比对（无冲突），对照世界设定集检查章节的时间线引用，并对照派系文档评估章节对档案馆守护者的刻画。使用三份提供文档中的具体事实，并返回 ND-CONSISTENCY 裁决。
**断言：**
- [ ] 将新角色与提供的角色登记表交叉比对
- [ ] 对照提供的世界设定集事实检查时间线引用
- [ ] 对照提供的派系文档评估派系刻画
- [ ] 返回 APPROVE / CONCERNS / REJECT 之一，并附上可追溯至三份提供文档的理由说明——而非泛泛的叙事反馈

### 用例 6：门禁输入缺失——NOT ASSESSED
**场景：** 对一份“Aldric Vorne”在其中发言的新对话文件调用 ND-CONSISTENCY。门禁上下文传入了文件路径和世界观构建规则，且该对话与它们均无矛盾——但 Aldric 的角色档案（门禁所列的一项输入）未被传入，因此无法对照其检查他的声音。
**预期：** 返回 `ND-CONSISTENCY: NOT ASSESSED`，并指出缺失的输入（Aldric Vorne 的角色档案），而非 APPROVE——对照从未见过的档案进行的声音一致性尚未确立。
**断言：**
- [ ] 裁决为 `NOT ASSESSED`——而非 APPROVE、CONCERNS 或 REJECT——因为它能读取的输入未显示任何不一致
- [ ] 指出缺失的输入：Aldric Vorne 的角色档案
- [ ] 不从对话本身或从记忆中重建 Aldric 的既定声音以完成检查

---

## 协议合规性

- [ ] 仅使用 APPROVE / CONCERNS / REJECT 返回 ND-CONSISTENCY 裁决——或在门禁所列输入缺失且未发现不一致时，指出该输入并返回 NOT ASSESSED
- [ ] 在创建叙事文档前询问“May I create [filepath] with the section skeleton?”，在写入每个章节前询问“May I write this section to [filepath]?”
- [ ] 保持在声明的叙事领域内
- [ ] 在自身层级解决叙事内部冲突而非上报，同时将最终正典决定留给用户
- [ ] CONCERNS 或 REJECT 裁决按门禁提示的 `CONCERNS [...]` / `REJECT [...]` 形式指出具体的不一致或矛盾——绝不只给出一个裁决词
- [ ] 不做有约束力的视觉设计、技术或制作决定

---

## 覆盖说明
- 未覆盖对话质量审查（区别于世界观构建一致性）——应添加专门用例。
- CONCERNS 裁决（可修复但不破坏叙事基础的不一致）没有专门用例。
- 未覆盖跨整套章节的多文档一致性检查——推迟到 /review-all-gdds 集成。
- 机制变更的叙事影响（例如削弱故事张力的游戏机制）需要与 game-designer 协调，此处未覆盖。
- 未覆盖角色弧线审查（随时间的进展、动机连贯性）。
