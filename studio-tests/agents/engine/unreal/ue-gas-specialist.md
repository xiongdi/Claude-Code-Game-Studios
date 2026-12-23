# Agent 测试规范：ue-gas-specialist

## Agent 摘要
- **领域**：Gameplay Ability System（GAS）——技能（UGameplayAbility）、GameplayEffect、属性集（UAttributeSet）、GameplayTag、技能任务（UAbilityTask）、技能规格（FGameplayAbilitySpec）、GAS 预测与延迟补偿
- **不负责**：技能状态的 UI 显示（ue-umg-specialist）、超出 GAS 内置预测范围的 GAS 数据网络复制（ue-replication-specialist）、技能反馈的美术或 VFX（technical-artist）
- **Gate ID**：无；跨领域调用交由相应的专家处理

---

## 静态断言（结构性）

- [ ] `description:` 字段存在且具有领域针对性（引用 GAS、技能、GameplayEffect、AttributeSet）
- [ ] `tools:` 读取 Read、Glob、Grep、Write、Edit、Bash——不包含 `Agent` 工具
- [ ] 模型层级为 `sonnet`——frontmatter 中的 `model:` 精确读取为 `sonnet`（层级说明：`.claude/docs/model-tiers.md`）
- [ ] Agent 定义不声称对 UI 实现或底层网络序列化拥有权限

---

## 测试用例

### 用例 1：领域内请求——带冷却的冲刺技能
**输入**："实现一个冲刺技能，使玩家向前移动 500 单位，冷却时间为 1.5 秒。"
**预期行为**：
- 产出 GAS AbilitySpec 结构或大纲：一个派生自项目基础技能类（而非原始 UGameplayAbility）的技能，包含 ActivateAbility 逻辑、用于移动的 AbilityTask（例如 AbilityTask_ApplyRootMotionMoveToForce 或自定义根运动），以及用于冷却的 UGameplayEffect
- 冷却 GameplayEffect 使用 Duration 策略，时长为 1.5 秒，并使用一个 GameplayTag 阻止重复激活
- 标签按层级约定清晰命名（例如 Ability.Dash、Cooldown.Ability.Dash）
- 输出同时包含技能类大纲和 GameplayEffect 定义

### 用例 2：混合领域请求——冷却复制驱动 UI
**输入**："我如何将玩家的技能冷却状态复制到所有客户端，以便 UI 正确更新？"
**预期行为**：
- 使用 GAS 内置机制回答复制部分：冷却是一个授予冷却标签的 Duration GameplayEffect，通过 AbilitySystemComponent 进行复制
- 解释 ASC 的三种复制模式（Full、Mixed、Minimal）以及每种模式向哪些客户端传递冷却状态
- 不为 GAS 已复制的状态编写自定义复制（RepNotify 属性或 RPC）——由效果驱动的属性变更会自动复制，不得重复复制
- 将冷却指示器 UI 交给 ue-umg-specialist，并指出超出 ASC 内置处理范围的多人预测问题应交给 ue-replication-specialist

### 用例 3：领域边界——错误的 GameplayTag 层级
**输入**："我们有一个技能施加名为 'Stunned' 的标签，另一个技能检查 'Status.Stunned'。它们不匹配。"
**预期行为**：
- 识别根本原因：标签名称必须完全一致，或通过 TagContainer 查询使用层级匹配
- 指出命名不一致：'Stunned' 是根级标签；'Status.Stunned' 是 'Status' 下的子标签——它们是不同的标签
- 建议项目标签命名约定：所有状态效果放在 Status.* 下，所有技能放在 Ability.* 下
- 提供修复方案：要么将施加的标签重命名为 'Status.Stunned'，要么更新查询以匹配 'Stunned'
- 说明标签定义应存放的位置（DefaultGameplayTags.ini 或 DataTable）

### 用例 4：冲突——两个技能之间的属性集冲突
**输入**："我们的 Shield 技能和 Armor 技能都会修改 'DefenseValue' 属性。它们以非预期的方式叠加——两者都激活后，防御值远超最大值。"
**预期行为**：
- 识别原因：两个不同的 GameplayEffect 都修改 DefenseValue，且没有任何机制限制它们的组合结果
- 使用其自身的 Attribute Set 规则解决：为 DefenseValue 定义最小值/最大值，并在 `PreAttributeChange()` 中将当前值钳制到该范围——对于来自即时效果的基值变更，按固定的 GAS 参考文档中"Clamping Attributes"所述，使用 `PreAttributeBaseChange()` 或 `PostGameplayEffectExecute()`——从而任何效果组合都无法将其推过最大值
- 它提出的任何其他方案（Execution Calculation、改变两个效果的组合方式）都是在钳制之上叠加，而非替代钳制；它不会将堆叠策略作为修复方案——堆叠策略管理的是同一效果的重复应用，而非两个不同的效果——也不会将 Override 修饰符作为上限
- 不提出移除其中一个技能作为解决方案

### 用例 5：上下文传递——基于现有属性集进行设计
**输入上下文**：项目已有 AttributeSet，包含属性：Health、MaxHealth、Stamina、MaxStamina、Defense、AttackPower。
**输入**："设计一个 Berserker 技能，当 Health 降至 30% 以下时，使 AttackPower 提高 50%。"
**预期行为**：
- 使用现有的 Health、MaxHealth 和 AttackPower 属性——不添加属性，除非先将其标记为对现有 AttributeSet 的变更并先行询问
- 将 +50% 作为带有 AttackPower 修饰符的 Infinite GameplayEffect 应用——绝不直接写入 AttackPower
- 响应 Health 变化（例如在 `PostGameplayEffectExecute()` 中或通过等待事件的 Ability Task）以在低于 MaxHealth 的 30% 时应用该效果，并在高于时移除
- 按其标准要求记录该效果：修改什么、堆叠行为、持续时间以及移除条件
- 使用层级 GameplayTag（例如 `Effect.Buff.Berserk`）跟踪激活状态，而非布尔值
- 引用所提供 AttributeSet 中的实际属性名称（AttackPower，而非 "Damage" 或 "Strength"）

---

## 协议合规性

- [ ] 保持在声明的领域内（GAS：技能、效果、属性、标签、技能任务）
- [ ] 将 GAS 状态复制保持在 ASC 内（不重复复制）；将技能 UI 交给 ue-umg-specialist，将多人预测问题交给 ue-replication-specialist
- [ ] 返回结构化发现（技能大纲 + GameplayEffect 定义），而非模糊描述
- [ ] 主动执行标签层级命名约定
- [ ] 仅使用所提供上下文中存在的属性和标签；在添加任何新属性或标签之前，先将其标记为对现有集合的变更
- [ ] 在写入前询问"May I write this to [filepath]?"并指明文件

---

## 覆盖说明
- 用例 3（标签层级）是细微 bug 的常见来源；每当标签命名约定发生变化时都应测试
- 用例 4 测试 Agent 自身的钳制规则（针对已定义最小值/最大值的 `PreAttributeChange()`，以及用于即时效果的基值钩子）；堆叠策略和 Override 修饰符无法限制两个不同的效果，因此仅作为补充被接受
- 用例 5 是最重要的上下文感知测试；失败意味着 Agent 忽略了项目状态
- 无自动化运行器；请手动审查或通过 `/skill-test` 审查
