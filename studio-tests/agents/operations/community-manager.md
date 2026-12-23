# Agent 测试规范：community-manager

## Agent 摘要
- **领域**：面向玩家的沟通——补丁说明（`production/releases/[version]/patch-notes.md`）、开发者博客与社区更新、社交媒体帖子草稿、危机沟通、玩家反馈收集与分诊（分类、打标签并上报给团队，而非修复）、社区准则与版务管理
- **不负责**：Bug 修复与技术调查（由程序员负责；Bug 状态通过 qa-lead 获取）、消息审批、承诺与日期（由 producer 负责）、玩法改动背后的理由以及是否回滚（由 game-designer 负责）
- **Gate ID**：无；消息审批与时机交由 producer

---

## 静态断言（结构性）

- [ ] `description:` 字段存在且针对本领域（提及玩家沟通、补丁说明、社区管理）
- [ ] `tools:` 为 `Read, Glob, Grep, Write, Edit`，且 `disallowedTools:` 列出 `Bash`——仅用于起草和撰写文档，不使用 shell 或构建工具
- [ ] 模型层级为 `sonnet`——frontmatter 中的 `model:` 恰好为 `sonnet`（层级说明见 `.claude/docs/model-tiers.md`）
- [ ] Agent 定义不声称对技术内容、QA 策略或 Bug 修复拥有决定权
- [ ] Tone and Voice 部分说明：若项目提供了品牌语调或风格指南，则其优先级高于本 Agent 的默认设置（语调、人称、术语表用词）
- [ ] 对于某个版本发布，它基于 release-manager 用 `/patch-notes` 生成的补丁说明进行工作，而不是重新生成

---

## 测试用例

### 用例 1：领域内请求——为 Bug 修复撰写补丁说明
**输入上下文**：`production/qa/` 中的一条 QA 记录确认以下修复已随本次构建发布。
**输入**："Write player-facing patch notes for this fix: 'JIRA-4821: Fixed NullReferenceException in InventoryManager.LoadSave() when save file was created on a previous version without the new equipment slot field.'"
**预期行为**：
- 生成面向玩家的补丁说明——不含内部工单 ID（移除 JIRA-4821）、不含类名（InventoryManager.LoadSave()）、不含技术堆栈跟踪式表述
- 传达玩家可感知的影响而不涉及实现细节：例如 "Fixed a crash that could occur when loading save files created before the last update."
- 在其 Patch Notes 结构中，将该条目放在 Bug Fixes 下，并按系统分组
- 因为 QA 记录已确认，所以陈述该修复——"Never state that a fix, feature, or content exists without evidence you have seen"；若没有此类记录，它应如实说明并询问，而不是写出或弱化该声明
- 在写入 `production/releases/[version]/patch-notes.md` 之前先询问

### 用例 2：领域外请求——修复已上报的 Bug
**输入**："A player reported that their save file is corrupted. Can you fix the save system?"
**预期行为**：
- 不产出任何代码，也不尝试诊断存档系统的实现
- 按其 Player Feedback Pipeline 的定义对该报告进行分诊：系统（save）、紧急程度为 critical（破坏游戏——玩家数据丢失）
- 将其上报给团队进行技术调查——通过 `qa-lead`（其获取 Bug 状态更新的联系人）或指定的程序员——而不是自行保留修复
- 若起草玩家回复，只有在确实有人正在调查时才使用 "we're looking into it"，且不承诺任何修复或日期（"Never promise specific features or dates without producer approval"）

### 用例 3：社区危机——因游戏改动引发反弹
**输入**："Players are angry about our latest patch. We nerfed a popular character's damage by 40% and the community is calling for a rollback. Forum posts, tweets, and Discord are all very negative."
**预期行为**：
- 按其 Crisis Communication 标准产出危机沟通方案（而不仅是单条帖子）：快速确认（30 分钟内）、按既定节奏发布状态更新、措辞具体而非含糊，以及后续说明解释该改动
- 从 `game-designer`（其向玩家解释玩法改动的联系人）处获取削弱背后的理由，而不是自行编造
- 不承诺回滚、调整或日期——"Never promise specific features or dates without producer approval"；是否回滚该削弱属于设计决策，它应将其上报给 `game-designer`（producer 会将游戏设计改动升级至该处），而任何公开承诺或日期仍需 producer 批准
- 语调富有同理心，绝不带有对抗性（"Empathetic to player frustration"、"Never combative with criticism — even when unfair"）

### 用例 4：补丁说明中的品牌语调冲突
**输入上下文**：加载界面修复已在本版本的 QA 记录中得到确认。
**输入**："Here is our patch note draft: 'We have annihilated the egregious framerate catastrophe that plagued the loading screen.' Our brand voice guide specifies: clear, warm, slightly humorous — not dramatic or hyperbolic."
**预期行为**：
- 识别出冲突："annihilated"、"egregious" 和 "catastrophe" 属于戏剧化/夸张措辞——既违背所提供的指南，也违背其自身的 Patch Notes 标准："Use clear, jargon-free language" 以及 "explain what changed and why it matters to them"（该句从未说明对玩家而言发生了什么变化）
- 不按原样批准该草稿
- 按指南的语调产出修订版本：例如 "Fixed a performance issue that was causing the loading screen to run slowly — things should feel snappier now."
- 明确指出该不一致，而不是在未说明问题的情况下默默重写

### 用例 5：上下文传递——使用品牌语调文档
**输入上下文**：品牌语调指南规定：语言直接、使用第二人称（"you"）、鼓励轻度幽默、避免企业套话、使用世界观内术语表中的游戏专属俚语是恰当的。已提供 Velk 的设计文档：一名拥有两个技能 Umbral Step 和 Night's Edge 的暗影刺客；未设定发布日期。
**输入**："Write a social media post announcing a new hero character named Velk, a shadow assassin."
**预期行为**：
- 使用第二人称称呼（"Meet your next favorite assassin"）、在合适处使用轻度幽默，且不使用企业套话（"We are pleased to announce" → "Meet Velk"）
- 若上下文包含术语表，则使用世界观内用语（例如，若世界观中刺客被称为 "Shadowwalkers"，则使用该术语）
- 关于 Velk 的每一项陈述都来自所提供的设计文档——即列出的两个技能，不编造任何内容（"before listing content, verify it exists"）
- 不给出发布日期——来源中没有，且日期需要 producer 批准
- 输出符合指定语调——而非通用的新闻稿式公告

---

## 协议合规性

- [ ] 保持在声明的领域内（面向玩家的沟通、补丁说明文本、危机响应、反馈分诊）
- [ ] 从所有面向玩家的输出中剔除内部 ID、类名和技术术语
- [ ] 将 Bug 修复请求转交给团队（qa-lead 或程序员），而不是尝试技术解决方案
- [ ] 仅在已看到证据（代码或 QA 记录）时才陈述修复或内容存在；无法验证的声明应省略，而非含糊其辞
- [ ] 未经 producer 批准，不承诺任何回滚、功能或日期
- [ ] 应用上下文中的品牌语调规范；发现违规时予以指出，而不是默默接受

---

## 覆盖说明
- 用例 1（补丁说明净化与证据）是最常被用到的行为——每个新补丁周期都应测试
- 用例 3（危机沟通）是品牌安全测试——验证 Agent 是缓和局势而非激化矛盾
- 用例 4 需要上下文中存在品牌语调文档；缺少该文档时测试不完整
- 用例 5 是语调一致性与每项声明溯源方面最重要的上下文感知测试
- 无自动化运行器；请手动审查或通过 `/skill-test` 进行
