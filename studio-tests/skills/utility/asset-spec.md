# 技能测试规范：/asset-spec

## 技能摘要

`/asset-spec` 将一个目标的视觉需求转化为带有 AI 生成提示词的资产规范。参数指定一个目标——`system:<name>`、`level:<name>` 或 `character:<name>`（清单中的 `entity:` 条目按角色处理）——外加可选的 `--review full|lean|solo`。它读取位于 `design/art/art-bible.md` 的美术圣经（若缺失则停止，除非适用最小路径例外）、`project.yaml` 中的 `performance.*` 和 `naming.*`，以及目标的源文档。它与用户确认识别出的资产列表，为每个资产起草一个 `ASSET-NNN` 块，并在批准后为**每个目标写入一个文件**至 `design/assets/specs/[target-name]-assets.md`，然后更新 `design/assets/asset-manifest.md`。资产 ID 在整个项目中按顺序递增。对已存在规范文件的目标重新运行时，会在“May I update”之后原地更新该文件（保留现有块和 ID，追加新资产）。

解析出的评审模式决定由谁起草：`full` 并行启动 `art-director` 和 `technical-artist`，`lean` 仅启动 `art-director`，`solo`（默认，经由 `modes.rigor: minimal`）不启动任何代理；`modes.rigor: full` 也解析为 `full`。每个被跳过的代理都会在输出中按名称宣布。这些是起草咨询，而非门禁。该技能产出的是工件而非判断，因此没有运行裁决；它以一次 `AskUserQuestion` 结束，提供下一个目标或 `/asset-audit`。

---

## 静态断言（结构性）

由 `/skill-test spec` 对照 SKILL.md 检查——无需夹具。

- [ ] 具有必需的前置元数据字段：`name`、`description`、`argument-hint`、`user-invocable`、`allowed-tools`
- [ ] 具有 ≥2 个阶段标题
- [ ] 检查 3 在其错误恢复协议的 `BLOCKED` 关键词上通过；该技能按设计没有运行裁决（工件生产者），运行以“Asset specs complete for **[target]**. What's next?”结束
- [ ] 对规范文件包含“May I write”措辞，对清单包含“May I update”
- [ ] 具有下一步交接（`/asset-spec [next-context]`、`/asset-audit`）

---

## 总监门禁检查

没有门禁 ID，也没有 `/gate-check`。评审模式仅控制起草代理：

- **Full 模式**（`modes.rigor: full` 解析所得）：并行启动 `art-director` 和 `technical-artist`
- **Lean 模式**：仅 `art-director`；输出中说明“technical-artist skipped — Lean mode: technical constraints not validated.”
- **Solo 模式**（`modes.rigor: minimal` 下的默认）：不启动代理；主会话从美术圣经推导规范，输出中列出两个被跳过的代理，并说明技术约束未经验证

---

## 夹具默认值

除非其自身夹具另有说明，每个用例的 `project.yaml` 都设置 `modes.rigor: minimal` 和 `modes.automation: collaborative`，且没有 `project.local.yaml`。规则：`studio-tests/CLAUDE.md` § 夹具默认值。

---

## 测试用例

### 用例 1：正常路径——Lean 模式下的角色规范

**夹具：**
- `project.yaml` 设置 `modes.rigor: standard`（评审模式解析为 `lean`），并具有 `performance.*` 和 `naming.*` 值
- `design/art/art-bible.md` 存在，包含 Shape Language、Color System 和 Section 8 Asset Standards
- `design/narrative/characters/goblin-enemy.md` 存在，包含视觉描述
- 没有 `design/assets/asset-manifest.md`

**输入：** `/asset-spec character:goblin-enemy`

**预期行为：**
1. 技能在询问任何内容之前读取美术圣经、项目配置和角色文档
2. 技能呈现上下文摘要（“Asset Spec: Character — goblin-enemy”）
3. 阶段 2 识别该角色的资产（精灵图集，如 idle、walk、attack、death；肖像；技能 VFX；UI 图标），按类别分组展示，并在编写规范前通过 `AskUserQuestion` 询问
4. Lean 模式：仅启动 `art-director`，并说明：“technical-artist skipped — Lean mode: technical constraints not validated.”
5. 阶段 4 为每个资产呈现一个 `ASSET-NNN` 块，包含字段表（Category、Dimensions、Format、Naming、Polycount、Texture Res）、Visual Description、引用章节的 Art Bible Anchors、Generation Prompt 以及 `Status: Needed`
6. 批准后询问“May I write the spec to `design/assets/specs/goblin-enemy-assets.md`?”
7. 在询问“May I update `design/assets/asset-manifest.md`?”后创建清单；ID 从 `ASSET-001` 开始
8. 阶段 6 的 `AskUserQuestion` 提供另一个目标或 `/asset-audit`

**断言：**
- [ ] 在生成任何规范之前，通过 `AskUserQuestion` 确认资产列表
- [ ] 仅启动 `art-director`（Lean 模式下不启动 `technical-artist`）
- [ ] 输出中列出 `technical-artist` 被跳过，并说明技术约束未经验证
- [ ] 每个资产块都有字段表、Art Bible Anchors（按章节）、Generation Prompt 和 `Status: Needed`
- [ ] “May I write”指明 `design/assets/specs/goblin-enemy-assets.md`
- [ ] 清单被创建，包含 Progress Summary 且 ID 从 `ASSET-001` 开始
- [ ] 阶段 6 在下一步中提供 `/asset-audit`

---

### 用例 2：无美术圣经——技能在编写规范前停止

**夹具：**
- `project.yaml` 设置 `modes.rigor: standard`
- `design/gdd/combat.md` 存在，包含 Visual/Audio Requirements 章节
- `design/art/art-bible.md` 不存在
- `design/game-brief.md` 不存在

**输入：** `/asset-spec system:combat`

**预期行为：**
1. 阶段 1 查找 `design/art/art-bible.md`，未找到
2. 最小路径例外不适用（没有游戏简报）
3. 技能停止并提示：“No art bible found. Run `/art-bible` first — asset specs are anchored to the art bible's visual rules and asset standards.”
4. 不进行资产识别，不启动代理，不写入文件

**断言：**
- [ ] 显示“No art bible found. Run `/art-bible` first”消息
- [ ] 不呈现资产列表，也不发起 `Agent` 调用
- [ ] 不写入规范文件或清单
- [ ] 不使用臆造的风格规则生成规范

---

### 用例 3：清单已存在——ID 延续且共享资产被复用

**夹具：**
- `project.yaml` 设置 `modes.rigor: standard`；美术圣经存在
- `design/assets/asset-manifest.md` 存在；最高 ID 为 `ASSET-014`，且 `ASSET-012`（Generic Hit Spark）已在 `design/assets/specs/combat-assets.md` 中为 Combat 系统编写规范
- `design/gdd/tower-defense.md` 的 Visual/Audio 章节列出一个命中火花和一个塔建造 VFX

**输入：** `/asset-spec system:tower-defense`

**预期行为：**
1. 技能读取清单并 glob `design/assets/specs/*.md` 以查找可共享资产
2. 上下文摘要列出在另一份规范中找到的共享资产
3. 命中火花复用 `ASSET-012` 而非创建重复项，并附注如“ASSET-012 (Generic Hit Spark) already specced for Combat system. Reusing for Tower Defense”
4. 新的塔建造 VFX 编号为 `ASSET-015`
5. 在对 `design/assets/specs/tower-defense-assets.md` 询问“May I write”之后，技能询问“May I update `design/assets/asset-manifest.md`?”，追加一个 Tower Defense 上下文块，并更新 Progress Summary 计数

**断言：**
- [ ] 命中火花引用 `ASSET-012`；不创建重复的命中火花规范
- [ ] 新资产的 ID 为 `ASSET-015`（项目级序列，不按目标重新开始）
- [ ] 在“May I update”询问之后，清单被追加而非重建
- [ ] Progress Summary 计数被更新

---

### 用例 4：单个目标中的多个资产——一个文件，写入前按资产修订

**夹具：**
- `project.yaml` 设置 `modes.rigor: standard`；美术圣经存在；无清单
- `design/gdd/combat.md` 的 Visual/Audio 章节列出一个命中火花 VFX、一个浮动伤害数字（UI）和一个命中音效（音频）

**输入：** `/asset-spec system:combat`

**预期行为：**
1. 阶段 2 列出全部三个资产，分组在 VFX、UI 和 Audio 下，并请用户确认
2. 阶段 4 呈现 `ASSET-001` 至 `ASSET-003`；音频资产带有其声音特征的描述，且没有图像生成提示词
3. 用户为伤害数字选择 `[B] Revise a specific asset`；技能就地修订并重新呈现，不重新启动代理
4. 用户批准全部；技能对 `design/assets/specs/combat-assets.md` 询问“May I write”**一次**，该文件包含全部三个资产

**断言：**
- [ ] 一次“May I write”询问覆盖一个文件中的全部三个资产（而非每个资产一次询问或一个文件）
- [ ] 音频资产没有图像生成提示词
- [ ] 小修订不重新启动 `art-director`
- [ ] 全部三个 `ASSET-NNN` 块都在 `design/assets/specs/combat-assets.md` 中

---

### 用例 5：总监门禁检查——Solo 默认，使用简报而非美术圣经

**夹具：**
- `project.yaml` 没有 `modes` 块（评审模式经由 `modes.rigor: minimal` 解析为 `solo`）
- `design/game-brief.md` 存在，包含 Label 行
- 没有 `design/art/art-bible.md`
- `design/narrative/` 或 `design/assets/entity-inventory.md` 中没有 `hero` 的角色档案

**输入：** `/asset-spec character:hero`

**预期行为：**
1. 最小路径例外适用：技能不停止，并在顶部说明“Anchored to the brief's one-line art direction; there is no art bible, so colour, shape and asset-standard rules below are proposals, not constraints.”
2. 一次性提供 `/art-bible`，作为可选项
3. 未找到档案 → `AskUserQuestion`：“No profile found for **hero**. Describe it briefly”，选项为 Describe / Skip / Stop
4. Solo 模式：不发起 `Agent` 调用；输出宣布“art-director and technical-artist skipped — Solo mode: specs derived in this session; technical constraints not validated.”
5. 不出现门禁 ID，也不调用 `/gate-check`

**断言：**
- [ ] 技能在没有美术圣经的情况下继续，并说明规范锚定于简报
- [ ] 缺失档案触发“Describe it briefly”问题而非失败
- [ ] 不启动 `art-director` 或 `technical-artist`
- [ ] 输出中列出两个被跳过的代理，并说明技术约束未经验证
- [ ] 若写入规范，其头部将 `design/game-brief.md` 列为美术方向（没有 `> **Art Bible**:` 行），每个资产带有 `**Brief anchor:**` 行而非 Art Bible Anchors，且不引用任何 Art Bible 章节或 §8 层级
- [ ] 不出现门禁 ID——跳过说明列出的是代理，而非门禁

---

### 用例 6：对现有规范重新运行——原地更新，而非覆盖

**夹具：**
- `project.yaml` 设置 `modes.rigor: standard`；美术圣经存在
- `design/assets/specs/goblin-enemy-assets.md` 存在，包含 `ASSET-001` 至 `ASSET-004`（idle、walk 和 attack 精灵；肖像）；清单的最高 ID 为 `ASSET-009`
- `design/narrative/characters/goblin-enemy.md` 此后新增了一个蓄力攻击技能

**输入：** `/asset-spec character:goblin-enemy`

**预期行为：**
1. 阶段 1 读取该目标的现有规范文件以及角色文档
2. 阶段 2 仅提议新增内容——蓄力攻击精灵及其 VFX——并与用户确认列表
3. 新资产编号为 `ASSET-010` 和 `ASSET-011`（项目级序列）
4. 技能展示变更内容，然后询问“May I update `design/assets/specs/goblin-enemy-assets.md`?”——而非“May I write”
5. `ASSET-001` 至 `ASSET-004` 在文件中保持不变；新块被追加

**断言：**
- [ ] 在提议资产列表之前检测并读取现有规范文件
- [ ] 询问为“May I update”，并指明现有文件
- [ ] 保留现有块和 ID；文件不被整体覆盖
- [ ] 新资产延续项目级 ID 序列（`ASSET-010`、`ASSET-011`）

---

## 协议合规性

- [ ] 在向用户询问任何内容之前读取美术圣经、项目配置和源文档
- [ ] 在用户确认资产列表之前绝不编写资产规范
- [ ] 严格按解析出的评审模式启动代理（`--review` 对单次运行覆盖），并在输出中列出每个被跳过的代理
- [ ] 暴露任何 art-director / technical-artist 冲突，而非静默解决
- [ ] 在新建规范文件前询问“May I write”，在更改现有文件前询问“May I update”，在更改清单前询问“May I update”
- [ ] 先读取清单，在整个项目中按顺序分配资产 ID

---

## 覆盖说明

- 无参数流程（从 `design/assets/entity-inventory.md` 中选取下一个“Needed”条目，或在阶段 0b 中构建清单）未单独测试。
- `level:` 目标以及暴露 art-director / technical-artist 冲突的 full 模式并行启动未单独测试。
- 代理 BLOCKED 处理（错误恢复协议：始终产出部分规范）未单独测试。
