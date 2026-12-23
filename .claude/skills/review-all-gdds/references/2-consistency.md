# /review-all-gdds — 阶段 2：跨 GDD 一致性

> 属于 `/review-all-gdds` 的一部分。`SKILL.md` 说明了何时读取本文件；它所解析的设置
> 以及其后续标题下的规则在此处仍然适用。

## 阶段 2：跨 GDD 一致性

**本文件包含：**

- 2a：依赖双向性
- 2b：规则矛盾
- 2c：过时引用
- 2d：数据与调参旋钮归属冲突
- 2e：公式兼容性
- 2f：验收标准交叉核对

逐一检查每一对和每一组 GDD，找出矛盾与缺口。

### 2a：依赖双向性

对于每个 GDD 的 Dependencies 部分，检查其中列出的每一项依赖是否都是
相互的：
- 如果 GDD-A 列出“depends on GDD-B”，检查 GDD-B 是否将 GDD-A 列为依赖方
- 如果 GDD-A 列出“depended on by GDD-C”，检查 GDD-C 是否将 GDD-A 列为依赖项
- 将任何单向依赖标记为一致性问题

```
⚠️  Dependency Asymmetry
[system-a].md lists: Depends On → [system-b].md
[system-b].md does NOT list [system-a].md as a dependent
→ One of these documents has a stale dependency section
```

### 2b：规则矛盾

对于任何 GDD 中定义的每条游戏规则、机制或约束，检查是否有其他 GDD 针对
同一情形定义了相互矛盾的规则：

需要扫描的类别：
- **下限/上限规则**：是否有 GDD 为某个输出定义了最小值？是否有另一个 GDD 说
  其他系统可以绕过该下限？这些相互矛盾。
- **资源归属**：如果两个 GDD 都定义了某个共享资源如何累积或消耗，它们是否一致？
- **状态转换**：如果 GDD-A 描述了角色死亡时会发生什么，
  GDD-B 对同一事件的描述是否一致？
- **时序**：如果 GDD-A 说“X 在同一帧发生”，GDD-B 是否假设
  它是异步发生的？
- **叠加规则**：如果 GDD-A 说状态效果可以叠加，GDD-B 是否假设
  它们不能叠加？

```
🔴 Rule Contradiction
[system-a].md: "Minimum [output] after reduction is [floor_value]"
[system-b].md: "[mechanic] bypasses [system-a]'s rules and can reduce [output] to 0"
→ These rules directly contradict. Which GDD is authoritative?
```

### 2c：过时引用

**如果某个 GDD 有 `## Cross-References` 表，就从该表开始检查。** 该表是
文档自身对其依赖内容的声明——`templates/guidance/game-design-document-guide.md`
告知作者该表会在此处接受机器检查，并且只要 Dependencies 中提到了另一个 GDD，
`/design-system` 就要求提供该表。对于每一行，确认 `Target GDD`
存在，且 `Specific Element Referenced` 仍以该名称存在于其中，
并且所声明的 `Nature` 仍然准确。

如果该表缺失，或仍保留模板中的方括号示例，这本身也应报告：说明该 GDD
未声明任何交叉引用，且下文的正文字面扫描是唯一执行的检查。不要将缺失的表
视为“没有依赖”——它更常见的情况是该部分从未被撰写。

**然后无论如何都要扫描正文**，无论有没有表：已声明的表能捕捉作者记得的内容，
而下文的扫描能捕捉他们没记得的内容。

对于每一处跨文档引用（GDD-A 提到来自 GDD-B 的某个机制、数值或系统名称），
验证被引用的元素是否仍以相同名称和行为存在于 GDD-B 中：

- 如果 GDD-A 说“战斗系统的连击倍率会输入到得分中”，检查
  战斗 GDD 是否确实定义了输出到得分的连击倍率
- 如果 GDD-A 引用了“[system].md 中定义的成长曲线”，检查
  [system].md 是否确实有该曲线，而不是不同的成长模型
- 如果 GDD-A 写于 GDD-B 之前，并假设了 GDD-B 后来以不同方式设计的机制，
  则将 GDD-A 标记为包含过时引用。严重程度：引用一个**不存在**的机制或公式
  属于 **Blocking**——架构将继承一条无人定义的规则；引用存在但设计不同的内容
  属于 **Warning**，除非该差异改变了引用方 GDD 所依赖的规则（此时为 Blocking）
- 如果**目标 GDD 尚未撰写**（`design/gdd/` 中没有文件）：当
  `systems-index.md` 列出了该系统（例如 `Status: Not Started`）时，属于
  **Warning**——这是对计划中工作的依赖，待该 GDD 撰写后重新检查；当既没有 GDD
  也没有 systems-index 条目时，属于 **Blocking**——将永远没有任何东西定义它

```
🔴 Stale Reference
inventory.md (written first): "Item weight uses the encumbrance formula
  from movement.md"
movement.md (written later): Defines no encumbrance formula — uses a flat
  carry limit instead
→ inventory.md references a formula that doesn't exist — Blocking
```

### 2d：数据与调参旋钮归属冲突

两个 GDD 不应同时声称拥有同一份数据或同一个调参旋钮。扫描所有 GDD 中的
所有 Tuning Knobs 部分，并标记重复项：

```
⚠️  Ownership Conflict
[system-a].md Tuning Knobs: "[multiplier_name] — controls [output] scaling"
[system-b].md Tuning Knobs: "[multiplier_name] — scales [output] with [factor]"
→ Two GDDs define multipliers on the same output. Which owns the final value?
  This will produce either a double-application bug or a design conflict.
```

### 2e：公式兼容性

对于公式相互连接的 GDD（一个的输出作为另一个的输入），检查上游公式的输出范围
是否落在下游公式的预期输入范围内：

- 如果 [system-a].md 输出的值在 [min]–[max] 之间，而 [system-b].md
  设计为接收 [min2]–[max2] 之间的值，这种不匹配是有意的吗？
- 如果经济 GDD 期望资源获取在 X 范围内，而成长 GDD 以 Y 范围生成它，
  经济系统将变得微不足道或无法触及——这是有意为之吗？

将不兼容性标记为 CONCERNS（需要设计判断，不一定错误）：

```
⚠️  Formula Range Mismatch
[system-a].md: Max [output] = [value_a] (at max [condition])
[system-b].md: Base [input] = [value_b], max [input] = [value_c]
→ Late-[stage] [scenario] can resolve in a single [event].
  Is this intentional? If not, either [system-a]'s ceiling or [system-b]'s ceiling needs adjustment.
```

### 2f：验收标准交叉核对

扫描所有 GDD 中的 Acceptance Criteria 部分，查找矛盾：

- GDD-A 标准：“玩家不能因单次攻击而死亡”
- GDD-B 标准：“Boss 攻击造成玩家最大生命值 150% 的伤害”
这些验收标准无法同时通过。

---
