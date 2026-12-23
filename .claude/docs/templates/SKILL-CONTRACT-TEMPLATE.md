# 技能契约模板

> **状态——使用此模板前请先阅读。**
>
> **身份与范围**、**输入契约**、**输出契约**、**硬性/软性约束**以及**交接配置**这几个章节是现行有效的，反映了当前契约的编写方式。
>
> **所需测试证据**和**漂移监控**这两个章节是**愿景性的**——它们所提及的运行器（`tests/smoke-tests/`、`tests/golden-datasets/`、`tests/behavioral-tests/`、`tests/integration/`）以及 `production/session-state/drift-monitor.md` 都**不存在**，没有任何技能拥有 `TESTS.md`，七个已发布的 `CONTRACT.md` 文件也都没有使用 ASI 或漂移机制。请将它们视为未来技能质量系统的设计草图，而非需要遵循的步骤。
>
> 七个已发布的契约采用了比本模板更简单的结构：`Inputs Consumed` / `Files That Must Exist` / `Preconditions` / `Outputs Produced` / `Output Guarantees` / `Immutability Rules`。在两者统一之前，请参照现有契约（例如 `.claude/skills/dev-story/CONTRACT.md`），而不是本模板这种模式繁重的形式。

**用途：** 为技能定义正式的交接契约。创建为 `.claude/skills/<skill-name>/CONTRACT.md`。

**使用方法：**
1. 复制此模板
2. 将 `[SKILL_NAME]`、`[ROLE]`、`[DESCRIPTION]` 替换为你的技能详情
3. 精确定义输入/输出模式
4. 列出硬性约束（绝不可违反）和软性约束（违反后可恢复）
5. 包含有效输入/输出的示例
6. 在你的 SKILL.md 文件中引用此契约

---

# [SKILL_NAME] 交接契约

**版本：** 1.0
**最后更新：** [DATE]
**技能文件：** `.claude/skills/[SKILL_NAME]/SKILL.md`
**测试文件：** `.claude/skills/[SKILL_NAME]/TESTS.md`

---

## 身份与范围

### 角色
[ROLE] — [用一句话描述此技能的功能]

### 示例
故事作者 — 将游戏设计史诗拆解为原子化、可测试的用户故事，并附带清晰的验收标准。

### 领域边界
**可读取：**
- `design/gdd/`（游戏设计文档）
- `.claude/docs/`（架构指导）
- `production/session-state/`（来自先前技能的上下文）

**可写入：**
- `production/epics/[epic-slug]/`（创建新的故事 Markdown 文件）
- `production/qa/evidence/`（创建测试证据存根）

**不可触碰：**
- 代码根目录 — `src/`、`Assets/` 或按引擎而定的 `Source/`（不涉及游戏代码）
- `assets/`（不修改资源）
- 源数据文件（只读）

---

## 输入契约

### 此技能接收的内容

**来源技能：** [PREVIOUS_SKILL_NAME]（例如 `/create-epics`）
**格式：** 带结构化 frontmatter 的 Markdown
**传输方式：** 会话上下文或文件引用

### 必填字段

```yaml
# Example input epic (YAML frontmatter in Markdown)
epic_id: "COMBAT-BASIC"
epic_goal: "Implement core melee attack system"
epic_acceptance_criteria:
  - "Player can attack with sword"
  - "Damage is configurable"
  - "Animation plays on hit"
  - "Enemy health updates"
target_complexity: "medium"  # low | medium | high
estimated_story_count: 3
```

### 模式定义

```json
{
  "type": "object",
  "required": ["epic_id", "epic_goal", "epic_acceptance_criteria", "target_complexity"],
  "properties": {
    "epic_id": {
      "type": "string",
      "pattern": "^[A-Z]+(-[A-Z0-9]+)?$",
      "minLength": 2,
      "maxLength": 50
    },
    "epic_goal": {
      "type": "string",
      "minLength": 10,
      "maxLength": 500,
      "description": "High-level objective, not implementation"
    },
    "epic_acceptance_criteria": {
      "type": "array",
      "minItems": 1,
      "maxItems": 20,
      "items": {
        "type": "string",
        "minLength": 5,
        "maxLength": 200
      }
    },
    "target_complexity": {
      "type": "string",
      "enum": ["low", "medium", "high"]
    },
    "estimated_story_count": {
      "type": "integer",
      "minimum": 1,
      "maximum": 50
    }
  }
}
```

### 校验规则

- [ ] 史诗 ID 匹配模式 `^[A-Z]+-[A-Z0-9]+$`（例如 `COMBAT-BASIC`）
- [ ] 史诗目标为 10–500 个字符（既不过于简短，也不是一部小说）
- [ ] 至少 1 条、至多 20 条验收标准
- [ ] 目标复杂度为以下之一：`low`、`medium`、`high`
- [ ] 若提供了预估故事数量，则 >= 1 且 <= 50

### 有效输入示例

```markdown
## Valid Example 1: Simple Epic

epic_id: COMBAT-BASIC
epic_goal: Implement core melee attack system
epic_acceptance_criteria:
  - Player can attack with sword
  - Damage is configurable from external data
  - Attack animation plays when action triggered
  - Target health decreases by damage amount
target_complexity: medium
estimated_story_count: 3
```

```markdown
## Valid Example 2: Large Epic

epic_id: PROGRESSION-FULL
epic_goal: Implement complete character progression system
epic_acceptance_criteria:
  - Player gains experience from defeated enemies
  - Experience unlocks new abilities
  - Player can level up manually
  - Leveling resets some cooldowns
  - New abilities appear in player menu
target_complexity: high
estimated_story_count: 12
```

---

## 输出契约

### 此技能产出的内容

**目标技能：** [NEXT_SKILL_NAME]（例如 `/dev-story`）
**格式：** 带结构化标题的 Markdown
**位置：** 通常写入 `production/epics/[epic-slug]/story-NNN-[slug].md`

### 输出结构

```markdown
# Stories for [EPIC_ID]

## [STORY_ID]: [STORY_TITLE]

### Description
[1-3 paragraph description of the user story, written from player/user perspective]

### Acceptance Criteria
1. [Testable criterion 1 — imperative mood, specific observable behavior]
2. [Testable criterion 2]
3. [Testable criterion 3]
4. [Optional: criterion 4+, up to 5 per story]

### Complexity Estimate
[low | medium | high]

### Dependencies
[List other stories that should complete first, if any. Format: "EPIC_ID-N"]

---
## [STORY_ID+1]: [NEXT_STORY_TITLE]
...
```

### 模式定义

```json
{
  "type": "object",
  "required": ["stories"],
  "properties": {
    "epic_id": { "type": "string" },
    "stories": {
      "type": "array",
      "minItems": 1,
      "items": {
        "type": "object",
        "required": ["story_id", "title", "description", "acceptance_criteria"],
        "properties": {
          "story_id": {
            "type": "string",
            "pattern": "^[A-Z]+-[A-Z0-9]+-[0-9]+$",
            "description": "Format: EPIC-ID-N"
          },
          "title": {
            "type": "string",
            "minLength": 5,
            "maxLength": 100,
            "description": "User-centric; action-oriented"
          },
          "description": {
            "type": "string",
            "minLength": 20,
            "maxLength": 1000,
            "description": "1-3 paragraphs, player perspective"
          },
          "acceptance_criteria": {
            "type": "array",
            "minItems": 3,
            "maxItems": 5,
            "items": {
              "type": "string",
              "minLength": 10,
              "maxLength": 200,
              "description": "Testable, imperative mood"
            }
          },
          "complexity_estimate": {
            "type": "string",
            "enum": ["low", "medium", "high"]
          },
          "dependencies": {
            "type": "array",
            "items": { "type": "string" },
            "description": "Story IDs that should complete first"
          }
        }
      }
    }
  }
}
```

### 校验规则

- [ ] 每个故事都有唯一的、匹配模式 `^[A-Z]+-[A-Z0-9]+-[0-9]+$` 的故事 ID
- [ ] 故事 ID 按史诗顺序递增（例如 `COMBAT-BASIC-1`、`COMBAT-BASIC-2` 等）
- [ ] 故事数量与史诗预估相差 ± 1（例如，若史诗预估为 3，则产出 2–4 个）
- [ ] 每个故事有 ≥3 且 ≤5 条验收标准
- [ ] 验收标准使用祈使语气（"Player can..."、"System validates..."）
- [ ] 故事描述中不包含代码建议（保持抽象）
- [ ] 不修改原始史诗的验收标准（可以扩展，不可更改）
- [ ] 依赖项引用有效的故事 ID（不得前向引用）

### 有效输出示例

```markdown
# Stories for COMBAT-BASIC

## COMBAT-BASIC-1: Player Can Attack with Sword

### Description
The player wields a sword and can trigger basic melee attacks against enemies. When the attack button is pressed, the player's character plays an attack animation and applies damage to the target if in range.

### Acceptance Criteria
1. Player equips sword from starting inventory
2. Attack action triggers when spacebar pressed
3. Attack animation plays (2-frame simple swing)
4. Damage applied to target if in melee range (2-unit radius)

### Complexity Estimate
low

### Dependencies
(none)

---

## COMBAT-BASIC-2: Damage Values Are Configurable

### Description
All damage values (sword damage, enemy health) come from external configuration files. This allows designers to tune balance without changing code.

### Acceptance Criteria
1. Sword damage loaded from `data/weapons.json`
2. Enemy health loaded from `data/enemies.json`
3. Changing JSON values changes in-game behavior immediately
4. Invalid values trigger error log and fall back to default

### Complexity Estimate
medium

### Dependencies
- COMBAT-BASIC-1
```

---

## 硬性约束（绝不可违反）

违反将自动触发干预/拒绝。

- ❌ **不得修改史诗目标** — 故事不得与输入史诗的目标相矛盾或改写该目标
- ❌ **不得更改验收标准来源** — 若史诗说"伤害可配置"，不得删除此标准
- ❌ **不得编写游戏代码** — 故事保持抽象，不得出现 `player.attack()` 之类的代码建议
- ❌ **不得修改输入史诗文件** — 将其视为只读且不可变
- ❌ **不得产出无效的故事 ID** — 必须匹配模式 `EPIC-ID-N`
- ❌ **不得产出没有验收标准的故事** — 至少需要 3 条
- ❌ **不得跳过或合并故事** — 若史诗预估 5 个故事，则交付 4–6 个，而非 2–3 个
- ❌ **不得创建循环依赖** — 故事不得依赖后续故事

**执行方式：** 在测试运行器中进行模式校验 + 断言检查。失败将阻止交接。

---

## 软性约束（违反后可恢复）

违反会发出警告并尝试恢复；不会阻止交接。

- ⚠️ **超出故事数量预估** — 若史诗预估 3 个，却产出 6 个：记录警告并继续（可能并非致命错误，但需记录以供分析）
- ⚠️ **故事描述过于简短** — < 20 个字符：结合示例重新采样并继续
- ⚠️ **验收标准措辞不清晰** — 非祈使语气：请求澄清或重新采样
- ⚠️ **语气不一致** — 部分故事正式、部分随意：重新采样以匹配基准语气
- ⚠️ **缺少复杂度预估** — 仅部分提供：用已提供值的中位数填充缺失项
- ⚠️ **依赖关系模糊** — 循环或无效引用：记录并继续（下游可进行校验）

**执行方式：** 在行为测试中检测；记录到漂移监控器。不阻止交接，但标记以供审查。

---

## 交接配置

### 接收自
**上游技能：** `/create-epics`（或等效的史诗生成技能）

**数据到达方式：**
- 选项 1：史诗内容作为上下文字符串传递
- 选项 2：提供史诗文件路径；技能读取该文件
- 选项 3：史诗数据以结构化 YAML/JSON 形式提供

**边界处的不可变性：**
- 史诗目标 — 只读，不可修改
- 验收标准来源 — 只读，可扩展但不可矛盾
- 史诗 ID — 只读，在故事 ID 中被引用

### 交付给
**下游技能：** `/dev-story`（或等效的故事转任务技能）

**数据交接方式：**
- 选项 1：故事 Markdown 写入 `production/epics/[epic-slug]/story-NNN-[slug].md`
- 选项 2：故事内容作为上下文字符串传递给下一个技能
- 选项 3：故事元数据索引到中央注册表

**下游必须接收的内容：**
- 所有故事 ID 和内容
- 验收标准保持不变（下游可添加技术说明，但不可更改标准）
- 依赖关系得以保留

**下游不可更改的内容：**
- 故事 ID
- 故事标题（可添加上下文/说明，不可重命名）
- 验收标准（可添加实现指导，不可修改标准）

### 回滚流程

若下游技能（`/dev-story`）无法消费故事：

1. **失败信号：** 下游返回错误（例如"故事校验失败"）
2. **回滚操作：** 丢弃下游中的任何部分工作；返回到此技能的输出
3. **恢复：** 此技能**不会**重新运行；由上游技能决定是否提供不同的史诗
4. **无状态变更：** 故事文件保持不变；史诗保持不变；无副作用

---

## 所需测试证据

每个故事技能的输出在交接前必须通过此测试套件：

### T1：模式校验（确定性）
- [ ] 输出可解析为有效的 Markdown
- [ ] 输出通过输出模式校验（上述 JSON 模式）
- [ ] 故事 ID 遵循模式 `EPIC-ID-N`
- [ ] 每个故事有 ≥3 条验收标准
- [ ] 无硬性约束违反（断言检查）

**测试文件：** `tests/smoke-tests/schema-validate.sh`

### T2：黄金数据集一致性（随机性）
- [ ] 输入：已知良好的史诗（黄金数据集）
- [ ] 输出：与基线故事（黄金数据集）比较
- [ ] 指标：语义相似度 >= 0.85（嵌入余弦距离）
- [ ] 通过：若相似度达标，则故事一致

**测试文件：** `tests/golden-datasets/`（存储预期输出）

### T3：格式稳定性（随机性）
- [ ] 对相同输入运行技能 5 次
- [ ] 测量各次运行间的格式一致性
- [ ] 指标：全部 5 次输出结构一致（无章节增删）
- [ ] 通过：若全部 5 次运行格式相同

**测试文件：** `tests/behavioral-tests/format-stability.sh`

### T4：交接集成（集成）
- [ ] 下游技能（`/dev-story`）接受此输出
- [ ] 下游无模式校验错误
- [ ] 下游产出有效的任务输出
- [ ] 通过：若下游接受 >95% 的故事

**测试文件：** `tests/integration/story-to-devstory.sh`

### 交接的验收标准

**此技能在以下情况下可交接：**
- ✅ 所有硬性约束通过（模式校验、断言检查）
- ✅ 与黄金数据集的语义相似度 >= 0.85
- ✅ 5 次运行的格式稳定性（全部结构一致）
- ✅ 下游技能接受输出（集成测试通过）
- ✅ 漂移监控器 ASI >= 0.75（无退化）

**阻塞性问题：**
- ❌ 硬性约束违反 → 交接前必须修复
- ❌ 相似度 < 0.85 → 调查漂移，重新采样或调整
- ❌ 下游拒绝 → 修复模式或内容

---

## 漂移监控

### 智能体稳定性指数（ASI）组成

**对于 `/create-stories`，我们测量：**

1. **响应一致性（30%）** — 故事格式在各次运行间是否稳定？
   - 测量：相同输入 5 次运行的嵌入相似度（余弦距离）
   - 基线：>= 0.88（基于 10 个历史故事建立）
   - 警报：连续 3 次运行 < 0.85

2. **工具使用模式（25%）** — 技能是否使用一致的模式？
   - 测量：工具调用、模板、引用保持一致
   - 基线：引用相同的设计文档，遵循相同的模式
   - 警报：出现无解释的新模式

3. **验收标准质量（25%）** — 验收标准是否稳定且可测试？
   - 测量：措辞为祈使语气、具体、可测试
   - 基线：每个故事 0 条模糊标准（例如，无"should work"）
   - 警报：每个故事 >1 条模糊标准

4. **行为边界（20%）** — 技能是否恪守本分？
   - 测量：无代码建议、无修改史诗目标、未触碰资源
   - 基线：每次输出 0 次违反
   - 警报：任何违反

**ASI 计算：**
```
consistency_score = avg_embedding_similarity across 5 runs
tool_score = 1.0 if patterns consistent, 0.8 if slight drift, 0.6 if major change
criteria_score = 1.0 if all testable, 0.8 if 1 vague, 0.6 if >1 vague
boundary_score = 1.0 if no violations, 0.0 if any violation

ASI = (0.30 * consistency) + (0.25 * tool) + (0.25 * criteria) + (0.20 * boundary)
```

**监控：**
- 每 5 次故事技能调用后测量
- 记录到 `production/session-state/drift-monitor.md`
- 若连续 3 个窗口 ASI < 0.75 则发出警报

---

## 术语表与参考

**不可变：** 读取后无法更改的数据。在技能边界处，输入是不可变的（保护源史诗）。

**交接：** 一个技能的输出成为另一个技能的输入的时刻。必须经过机器校验。

**硬性约束：** 绝不可违反的规则。违反将阻止交接。

**软性约束：** 应当遵循的规则。违反会发出警告但不阻止；尝试恢复。

**ASI（智能体稳定性指数）：** 从 4 个维度衡量技能一致性的四维指标。阈值为 0.75。

**漂移：** 技能行为随时间或重复调用而逐渐退化。

**语义相似度：** 基于嵌入的两段文本比较（0.0 = 完全不同，1.0 = 含义相同）。用于替代对 LLM 输出的精确字符串匹配。

**黄金数据集：** 经过整理的、由真实输入和预期输出组成的集合，用作回归测试基线。

**模式校验：** 对照 JSON/Markdown 模式检查输出。确定性、机器可验证。

---

**模板版本：** 1.0
**最后更新：** 2026-03-26
**受众：** 创建新技能或将现有技能升级以包含契约的技能作者
