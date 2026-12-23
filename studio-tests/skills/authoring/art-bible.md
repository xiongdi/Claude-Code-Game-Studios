# 技能测试规范：/art-bible

## 技能摘要

`/art-bible` 在 `design/art/art-bible.md` 编写美术圣经，共九个部分：1 视觉标识声明、2 情绪与氛围、3 形状语言、4 色彩系统、5 角色设计方向、6 环境设计语言、7 UI/HUD 视觉方向、8 资产标准、9 参考方向。

它首先读取 `design/gdd/game-concept.md`（或在 `rigor: minimal` 时读取 `design/game-brief.md`），若两者都不存在则停止。一个双标签页的 `AskUserQuestion` 为本次会话定调：**范围**（其中已解析的 `workflow` 层级所要求的选项标记为推荐）和**参考**（自由文本）。编写是渐进式的：第 1–4 部分和第 9 部分由生成的 `art-director` 起草（2–4 在一次调用中完成）；第 5–8 部分由技能自身在 `references/` 中的视角下起草（`lens-art-director.md`；第 7 部分另加 `lens-ux-designer.md`，第 8 部分另加 `lens-technical-artist.md`，每个视角各自显示为一个块）。每个部分都会在下一部分开始之前立即呈现、获批并写入文件；除此之外不会生成任何其他内容。第 5–6 部分为一次起草，但它们的批准和写入仍逐部分进行，第 2–4 部分亦然。首次写入时会询问“May I create `design/art/art-bible.md` from the art bible template?”；每个部分只有在获得一个选项名称中指明写入的批准（`[A] Lock this in and write it to design/art/art-bible.md`）之后才会被写入。只有所选范围内的部分才会被编写，收尾时会说明被排除的部分及其原因。

如果文件已存在，技能会通过两次 Grep（标题和占位符标记）构建部分状态表，而不读取整个文档，并且只编写状态为 Empty 或 Placeholder 的部分。

在范围内的部分写完后，阶段 5 仅在 `full` 评审模式下运行 AD-ART-BIBLE 签核，并将结论记录在美术圣经的状态头中。阶段 6 以一次按项目状态过滤的下一步 `AskUserQuestion` 收尾。

---

## 静态断言（结构性）

由 `/skill-test spec` 对照 SKILL.md 检查——无需 fixture。

- [ ] 具有必需的 frontmatter 字段：`name`、`description`、`argument-hint`、`user-invocable`、`allowed-tools`
- [ ] 具有 ≥2 个阶段标题
- [ ] 包含记录在状态头中的门禁结论关键词：`APPROVED`、`CONCERNS`
- [ ] 包含写入前询问的措辞：文件存在之前询问“May I create `design/art/art-bible.md` from the art bible template?”，以及一个选项名称中指明写入的逐部分批准选项（`Lock this in and write it to design/art/art-bible.md`）
- [ ] 记录了 AD-ART-BIBLE 导演门禁及其模式行为
- [ ] 具有下一步交接（例如 `/map-systems`、`/create-architecture`）

---

## 导演门禁检查

| 门禁 ID      | 触发条件                                        | 模式守卫 |
|--------------|----------------------------------------------------------|------------|
| AD-ART-BIBLE | 阶段 5——在阶段 1 范围内的所有部分写完之后 | 仅 full；lean 注明“AD-ART-BIBLE skipped — Lean mode.”，solo 注明“AD-ART-BIBLE skipped — Solo mode.” |

技能自行运行该门禁，读取其定义（`.claude/docs/director-gates/ad-art-bible.md`）作为检查清单，对照磁盘上的美术圣经，并使用该定义列出的四项输入：美术圣经路径、游戏支柱与核心幻想、平台与性能约束（`platform.*` 和 `performance.*`），以及视觉标识锚点。对于一页式简报，它使用简报中的推介语和“what they feel”一行作为支柱与幻想，并使用其 Label 行（旧版简报中为“Art & audio direction”）作为锚点。

在各视角下起草不算门禁：它在所有评审模式下都会运行。

---

## Fixture 默认值

除非某个用例自身的 Fixture 另有说明，否则每个用例的 `project.yaml` 都设置 `modes.rigor: minimal` 和 `modes.automation: collaborative`，且没有 `project.local.yaml`。规则：`studio-tests/CLAUDE.md` § Fixture defaults。

---

## 测试用例

### 用例 1：正常路径——Full 模式、full 工作流、全部九个部分、AD-ART-BIBLE 批准

**Fixture：**
- 没有 `design/art/art-bible.md`
- `design/gdd/game-concept.md` 存在，包含支柱和一个 Visual Identity Anchor 部分
- `project.yaml` 具有 `modes.review_mode: full` 和 `modes.workflow: full`
- AD-ART-BIBLE 返回 APPROVE

**输入：** `/art-bible`

**预期行为：**
1. 阶段 0 读取游戏概念并提取标题、推介语、支柱、Visual Identity Anchor 和平台
2. 阶段 1 提出一次 `AskUserQuestion`，包含一个范围标签页（Full bible 标记为推荐，因为 `full` 要求全部 9 个部分）和一个自由文本的参考标签页，并说明它找到的锚点
3. 第 1 部分：`art-director` 起草；用户从 `[A] Lock this in and write it to design/art/art-bible.md` / `[B] Revise the one-liner` / `[C] Revise a supporting principle` / `[D] Describe my own direction` 中选择；在“May I create `design/art/art-bible.md` from the art bible template?”之后，文件从 `.claude/docs/templates/art-bible.md` 创建，获批的部分替换第 1 部分的 `[To be designed]` 行
4. 第 2–4 部分：一次 `art-director` 调用返回三个带标签的块；第 2 部分被呈现、以指明写入的选项获批并写入，然后才呈现第 3 部分，依此类推
5. 第 5–6 部分：一起起草；逐部分呈现、批准并写入
6. 第 7 部分：一个美术视角和一个 UX 视角（UX 视角）作为独立的块；第 8 部分：一个美术视角和一个技术视角（technical-art 视角）作为独立的块；第 9 部分：`art-director`
7. 阶段 5：技能在第九部分写完后运行 AD-ART-BIBLE，输入为美术圣经路径、支柱与核心幻想、平台与性能约束，以及视觉标识锚点
8. 状态头记录 `> **Art Director Sign-Off (AD-ART-BIBLE)**: APPROVED [date]`
9. 阶段 6：`AskUserQuestion` 提供下一步，始终包含 `/create-architecture` 和“Stop here”

**断言：**
- [ ] 范围标签页将“Full bible — all 9 sections”标记为推荐并说明原因
- [ ] 第 1–4 部分和第 9 部分来自生成的 `art-director`；第 5–8 部分在其视角下起草，不生成任何内容
- [ ] 第 2–4 部分来自单次 `art-director` 调用，但逐部分呈现、批准并写入
- [ ] 在任何部分写入之前，必须先有一个选项名称中指明写入的批准（`Lock this in and write it to design/art/art-bible.md`），且每个部分都在批准后立即写入
- [ ] 文件仅在“May I create `design/art/art-bible.md` from the art bible template?”——一个指明该文件的询问——之后才从 `.claude/docs/templates/art-bible.md` 创建，因此其九个 `## N. Name` 标题正是改造模式（用例 4）所读取的标题
- [ ] AD-ART-BIBLE 仅在全部九个部分写完后运行，其结论标记首先单独打印在一行
- [ ] AD-ART-BIBLE 使用全部四项上下文：美术圣经路径、支柱与核心幻想、平台与性能约束，以及视觉标识锚点
- [ ] APPROVE 结论记录在美术圣经的状态头行中
- [ ] 收尾选项包含 `/create-architecture` 和“Stop here”

---

### 用例 2：AD-ART-BIBLE 返回 CONCERNS 或 NOT ASSESSED

**Fixture：**
- 全部九个部分已写入 `design/art/art-bible.md`
- `project.yaml` 具有 `modes.review_mode: full` 和 `modes.workflow: full`
- 场景 (a)：AD-ART-BIBLE 返回 CONCERNS：“Color System does not match the Mood & Atmosphere targets for combat”
- 场景 (b)：AD-ART-BIBLE 返回 NOT ASSESSED——没有可用的平台或性能约束来对照检查资产标准

**输入：** `/art-bible`（到达阶段 5）

**预期行为：**
1. (a) CONCERNS 通过 `AskUserQuestion` 呈现给用户，使用 `director-gates.md` 中的标准选项：`Revise flagged items` / `Accept and proceed` / `Discuss further`
2. (a) 若选择“Accept and proceed”：状态头记录 `CONCERNS (accepted) [date]`
3. (a) 若选择“Revise flagged items”：`art-director` 重新起草第 4 部分；它被展示给用户，并以指明写入的选项获批后才写入；随后状态头记录 `REVISED [date]`
4. (b) 缺失的输入被指明，状态头记录 `NOT ASSESSED [date] — [missing input]`，绝不记录 `APPROVED`
5. 阶段 6 仅在结论记录之后运行

**断言：**
- [ ] (a) CONCERNS 以三个标准选项展示给用户，而非自动接受
- [ ] (a) “Accept and proceed”在状态头中记录 `CONCERNS (accepted) [date]`
- [ ] (a) 被标记的部分在其自身视角下重新起草，并在写入前获批；状态头记录 `REVISED [date]`
- [ ] (b) NOT ASSESSED 按原样记录，并指明缺失的输入——而非记录为批准
- [ ] 在结论记录之前不呈现阶段 6 的下一步

---

### 用例 3：Lean 模式、Standard 工作流——仅核心部分，跳过门禁

**Fixture：**
- 没有现成的美术圣经
- `design/gdd/game-concept.md` 存在
- `project.yaml` 具有 `modes.review_mode: lean` 和 `modes.workflow: standard`
- 用户选择推荐的选项

**输入：** `/art-bible`

**预期行为：**
1. 范围标签页将“Visual identity core (sections 1–4 only)”标记为推荐，并说明“Sections 1–4 are what `standard` requires; 5–9 are available if you want them.”
2. 第 1–4 部分由 `art-director` 起草，每个部分在下一个之前获批并写入
3. 阶段 3 和 4（第 5–9 部分）不运行，因为它们不在所选范围内
4. 阶段 5 不运行 AD-ART-BIBLE，并打印“AD-ART-BIBLE skipped — Lean mode.”
5. 阶段 6 首先说明第 5–9 部分本次未编写（不在所选范围内），然后呈现下一步

**断言：**
- [ ] 范围推荐为第 1–4 部分，并附有 `standard` 的解释
- [ ] 仅编写第 1–4 部分
- [ ] 收尾说明第 5–9 部分未编写并说明原因，使四部分的美术圣经不会被读作完整
- [ ] AD-ART-BIBLE 在 lean 模式下不运行，跳过说明为“AD-ART-BIBLE skipped — Lean mode.”
- [ ] 每次写入前仍需要逐部分的用户批准

---

### 用例 4：已有美术圣经——仅改造不完整的部分

**Fixture：**
- `design/art/art-bible.md` 存在，第 1–4 部分已完整写入
- 第 5 部分的标题后是 `[To be designed]`
- 第 6–9 部分有标题但标题之间没有任何内容
- `design/gdd/game-concept.md` 存在；`project.yaml` 具有 `modes.workflow: full` 和 `modes.review_mode: full`
- 在范围标签页中用户选择 `Resume — fill in missing sections`
- AD-ART-BIBLE 返回 APPROVE

**输入：** `/art-bible`

**预期行为：**
1. 阶段 0 对 `design/art/art-bible.md` 执行 Glob 并找到它
2. 技能运行两次 Grep——`^## ` 标题和占位符标记（`[To be designed]`、`[TBD]`、`[To be written]`、`TODO`）——而不读取整个文档；有歧义的部分仅按行范围读取
3. 它构建状态表（第 1–4 部分 Complete，第 5 部分 Placeholder，第 6–9 部分 Empty）并说明：“Found existing art bible at `design/art/art-bible.md`. 4 sections are complete, 5 need content. I'll work on the incomplete sections only — existing content will not be touched.”
4. 仅第 5–9 部分被编写、批准并写入；第 1–4 部分不被重新编写或重写
5. 在第九部分写完后，阶段 5 运行 AD-ART-BIBLE——在 `full` 评审模式下改造同样以签核结束——状态头记录 `APPROVED [date]`
6. 阶段 6 说明第 1–4 部分本次未编写（已完成）

**断言：**
- [ ] 部分状态来自两次 Grep，而非对文件的完整读取
- [ ] 改造消息说明已完成和未完成的数量，并说明不会触碰现有内容
- [ ] 仅编写 Empty 和 Placeholder 部分；Complete 部分保持不变
- [ ] 状态表的行使用技能编写的部分名称（例如 `Mood & Atmosphere`、`Shape Language`、`Reference Direction`）
- [ ] AD-ART-BIBLE 在改造部分写完后运行，与全新运行后一样

---

### 用例 5：Solo 模式与缺失概念

**Fixture：**
- 场景 (a)：没有 `design/gdd/game-concept.md`；`design/game-brief.md` 存在；`project.yaml` 具有 `modes.review_mode: solo` 和 `modes.workflow: minimal`
- 场景 (b)：`design/gdd/game-concept.md` 和 `design/game-brief.md` 都不存在

**输入：** `/art-bible`

**预期行为：**
1. (a) 阶段 0 读取一页式简报（工作标题、推介语、“what they feel”一行、Label 行）代替概念文档
2. (a) 在范围问题之前，技能说明在 `minimal` 下不需要美术圣经，并提供第 1–4 部分，而不是默认全部 9 个部分
3. (a) 每个编写的部分仍按 full 模式的方式起草（第 1–4 部分由 `art-director` 起草）——solo 评审模式跳过的是签核，而非起草
4. (a) 阶段 5 打印“AD-ART-BIBLE skipped — Solo mode.”且门禁不运行；在“May I record the skipped sign-off in `design/art/art-bible.md`'s header?”回答是时，状态头记录 `> **Art Director Sign-Off (AD-ART-BIBLE)**: SKIPPED [date] — solo mode`
5. (a) 阶段 6 在 `workflow: minimal` 下提供 `/create-stories`、`/dev-story [next story]` 和 Stop here——而非 `/create-architecture` 或 GDD/`/map-systems` 选项池
6. (b) 技能停止并提示：“No game concept found. Run `/brainstorm` first — the art bible is authored after the game concept is approved.”不创建任何文件

**断言：**
- [ ] (a) 游戏概念缺失时使用游戏简报
- [ ] (a) 技能在询问范围问题之前说明在 `minimal` 下不需要美术圣经
- [ ] (a) `art-director` 在 solo 模式下仍起草第 1–4 部分
- [ ] (a) AD-ART-BIBLE 不运行；跳过说明为“AD-ART-BIBLE skipped — Solo mode.”，状态头记录带模式和日期的 SKIPPED 签核行
- [ ] (a) 阶段 6 的选项池是 `workflow: minimal` 集合，而非 `standard`/`full` 的 GDD 选项池
- [ ] (b) 技能以 `/brainstorm` 消息停止，不写入任何内容

---

## 协议合规性

- [ ] 在编写前读取游戏概念（或游戏简报）；若两者都不存在，则以 `/brainstorm` 消息停止
- [ ] 第 1–4 部分和第 9 部分由 `art-director` 起草，第 5–8 部分在其视角下起草；编排器绝不单凭品味起草
- [ ] 每个部分逐部分呈现、批准并写入——批准和写入绝不批量进行
- [ ] 文件仅在“May I create `design/art/art-bible.md`…”询问之后创建，且每个部分仅在获得选项名称中指明写入的批准之后才写入
- [ ] 仅编写所选范围内的部分，收尾时说明每个被排除的部分及其原因
- [ ] 美术视角与 UX 或技术视角之间的冲突会呈现给用户，绝不静默解决
- [ ] AD-ART-BIBLE 仅在 full 模式下、在范围内的部分写完后运行；lean 和 solo 打印指明门禁和模式的跳过说明
- [ ] 以一次按项目状态过滤的下一步 `AskUserQuestion` 结束——在 `standard`/`full` 下始终包含 `/create-architecture` 和“Stop here”；在 `workflow: minimal` 下包含 `/create-stories` 或 `/dev-story [next story]` 加 Stop here

---

## 覆盖说明

- AD-ART-BIBLE 的 REJECT 结论未单独测试；按照标准结论规则，技能会呈现阻塞项，并在其解决之前不推进，被标记的部分按最初起草的方式重新起草，并如用例 2 (a) 那样重新获批。
- 在 `workflow: standard` 下，仅当存在视觉资产故事时才需要美术圣经。该条件未通过 fixture 测试；用例 3 仅覆盖 `standard` 的范围推荐。
- 第 7 部分（美术 vs UX）和第 8 部分（美术 vs 技术）的冲突处理仅由协议合规性覆盖，没有专门的 fixture。
- “Asset standards only (section 8)”范围选项未通过 fixture 测试（用例 4 覆盖“Resume”）。
- `docs.density` 深度变化以及 `guided` / `autonomous` 自动化模式未测试。
- 阶段 6 的选项过滤（当 `design/gdd/systems-index.md` 存在时跳过 `/map-systems` 等）未单独测试。
