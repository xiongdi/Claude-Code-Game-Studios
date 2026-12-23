---
name: balance-check
description: "Find balance outliers, broken progressions, degenerate strategies, economy imbalances in formulas and data. 'Check game balance'."
argument-hint: "[system-name|path-to-data-file]"
user-invocable: true
allowed-tools: Read, Glob, Grep, Write, AskUserQuestion, Bash(bash "*/.claude/skills/balance-check/../../hooks/yaml-helper.sh" resolve_config *)
model: sonnet
---

!`bash "${CLAUDE_SKILL_DIR}/../../hooks/yaml-helper.sh" resolve_config --keys automation`

# 平衡性检查



每次 `AskUserQuestion` 调用都遵循 `.claude/docs/automation-modes.md`
（协作模式始终询问 · 引导模式仅询问重大事项 · 自主模式记录并继续；
`automation_always_ask` 类别始终提示）。

## 输入不足——在生成任何报告之前先检查这一点

**如果本技能所需的输入不存在，答案就是"无法运行"——而不是一份填好的报告。** 先检查，如果检查失败就停止。

1. 列出本技能读取的输入（数据文件、先前的报告、性能分析器输出、
   测试结果、注册表、源代码）。
2. 对每一项记录 `FOUND` 或 `ABSENT`——而不是"假定存在"。
3. 如果某个章节所需的任何输入为 ABSENT，该章节即为
   **`NOT ASSESSED — NO DATA`**。不要估算它，不要从相邻的产物推断它，
   也不要留下一个必填单元格让下一个读模板的人去填。
4. 如果**所有**必需输入均为 ABSENT，则停止，并将
   **`NOT ASSESSED — NO DATA`** 作为整个结论报告，同时说明缺失了什么以及
   由哪个技能生成它。

**`NOT ASSESSED` 的结论是一种成功。** 当没有数据时，它是对
"数据说明了什么？"这一问题的正确且有价值的回答。它防止的失败模式很
具体：一个结论枚举中没有"无法运行"状态的报告会产生
**虚假的干净通过**——一个资产审计在没有资产也没有标准的项目上返回 COMPLIANT，
或者一个性能分析报告在零性能分析器数据且从未设定预算的情况下报告
"相对于 16.67ms 预算有 >99% 的余量"。

**没有证据永远不等于证据表明不存在。** 一次扫描因为没有文件可扫描而
找不到任何匹配，并没有验证任何东西。要说明发生了这两种情况中的哪一种——
读者无法从一个绿色的结果中分辨出来。

---

## 阶段 1：确定平衡领域

根据 `$ARGUMENTS` 确定平衡领域——使用整个字符串，因为数据文件路径可能包含空格：

- **战斗** → 武器/技能 DPS、击杀时间、伤害类型交互
- **经济** → 资源产出/消耗、获取速率、物品定价
- **成长** → 经验/能力曲线、死区、能力突增
- **掉落** → 稀有度分布、保底计时器、背包压力
- **给出了文件路径** → 直接加载该文件并根据内容推断领域

如果没有参数，询问用户要检查哪个系统。

---

## 阶段 2：读取数据文件

从 `assets/data/`（网页游戏中的 `data/`）和 `design/balance/` 中读取所确定领域的相关文件。
记录每一个读取过的文件——它们将出现在报告的"数据来源"章节中。

---

## 阶段 3：读取设计文档

**先读注册表。** 如果 `design/registry/entities.yaml` 存在，请在读取
GDD 之前先读取它。它的 `constants` 和 `formulas` 章节保存了跨 GDD 的命名值和
输出范围——即平衡目标——已经提炼好，每一项都带有 `source:`
GDD 以及任何 `revised:` 日期：
```
Grep pattern="^  - name:" path="design/registry/entities.yaml" output_mode="content" -A 6
```
对于注册表列出的任何常量或公式，取其预期值
（`constants:` 和 `formulas:` 块）；这些是权威的跨文档
数值，GDD 不得与之矛盾。**如果 `design/registry/entities.yaml` 不
存在或没有条目**（它作为空存根发布，直到 `/design-system`
填充它），则跳过此步骤，仅使用 GDD。

然后从 `design/gdd/` 读取该系统的 GDD，以了解预期的设计
目标、调参旋钮和预期值范围——针对注册表尚未提供的任何内容。这是"正确"行为的基线。按章节读取：
用 Grep 工具（模式 `^#`，内容模式）找到你需要的标题，然后用 offset 和 limit
Read 那些范围。

如果数据文件为 FOUND，但两个来源都没有给出该领域的目标，
那么依据目标进行判断的章节（检测到的异常值，以及该领域有曲线时的成长
分析）即为 `NOT ASSESSED — NO DATA`。每个章节都要说明缺失了什么——
它在 `design/gdd/` 中查找的 GDD，以及注册表是不存在还是为空
——并说明 `/design-system`，它负责写入这两者。

---

## 阶段 4：执行分析

**每个领域：将每个值与其目标进行比较。** 对于数据文件中的每个命名值，
从阶段 3 取其目标——注册表常量的 `value`、注册表公式的 `output_range`，
或 GDD 所述的范围——然后进行比较。超出其目标的值是"检测到的异常值"中的一行
（`player_damage_base` 140 对比 90–110）。在任何地方都没有目标的值既不算在范围内也不算
异常值：将其列在"需要关注的值"下，标记为 `no stated range — not judged`。

然后运行领域特定的检查：

**战斗平衡：**
- 计算每个能力层级下所有武器/技能的 DPS
- 检查每个层级的击杀时间
- 找出任何支配所有其他选项的选项（严格更优）
- 检查防御性选项是否会造成无法击杀的状态
- 验证伤害类型/抗性交互是否平衡

**经济平衡：**
- 绘制所有资源产出和消耗及其流量
- 预测资源随时间的积累
- 检查是否存在无限资源循环
- 验证金币消耗是否随金币生成而扩展
- 检查是否有任何物品永远不值得购买

**成长平衡：**
- 绘制经验曲线和能力曲线
- 检查死区（过长时间没有有意义的成长）
- 检查能力突增（能力突然跃升）
- 验证内容门槛是否与预期玩家能力相符
- 检查跳过/刷取策略是否破坏预期的节奏

**掉落平衡：**
- 计算获取每个稀有度层级的预期时间
- 检查保底计时器的计算
- 验证在任何阶段都没有严格无用的掉落物
- 检查背包压力与获取速率

---

## 阶段 5：输出分析

```
## Balance Check: [System Name]

### Data Sources Analyzed
- [List of files read]

### Health Summary: [NOT ASSESSED / HEALTHY / CONCERNS / CRITICAL ISSUES]

### Outliers Detected
| Item/Value | Expected Range | Actual | Issue |
|-----------|---------------|--------|-------|

### Degenerate Strategies Found
- [Strategy description and why it is problematic]

### Progression Analysis
[Graph description or table showing progression curve health]

### Recommendations
| Priority | Issue | Suggested Fix | Impact |
|----------|-------|--------------|--------|

### Values That Need Attention
[Specific values with suggested adjustments and rationale]
```

根据最严重的问题选择健康摘要，先匹配者优先：
- **CRITICAL ISSUES** —— 存在退化策略（一个选择支配所有
  其他选择）、成长停滞或无法完成，或经济循环没有消耗
- **CONCERNS** —— 异常值或曲线问题，可通过一次调参修复，且没有
  上述严重类型的问题
- **NOT ASSESSED** —— 无可分析内容（上述无数据路径）、需要目标的章节为
  `NOT ASSESSED — NO DATA`，或某个值没有可据以判断的所述范围；说明是哪一种。
  它排在两个发现类结论之下，因为已测量的问题比缺口更可操作，
  并排在 HEALTHY 之上
- **HEALTHY** —— 每个值都对照所述目标进行了判断，没有异常值，没有
  退化策略，成长在所述目标范围内

---

## 阶段 6：修复与验证循环

在呈现报告之后，使用 `AskUserQuestion`：
- 提示："平衡性检查完成。接下来你想做什么？"
- 选项：
  - `[A] 立即修复最高优先级的问题——带我一步步处理`
  - `[B] 将报告保存到 design/balance/balance-check-[system]-[date].md`
  - `[C] 到此为止——我会手动审阅这些发现`

**作为子代理运行？** `game-designer` 预加载了本技能，而子代理
没有 `AskUserQuestion`。在你的回复末尾以简短列表的形式给出该问题及这三个选项，
然后停止：调用你的人会询问用户并把答案传回来。

如果选择 [A]：
- 询问先处理哪个问题（按优先级行引用"建议"表格）
- 引导用户更新 `assets/data/`（网页游戏中的 `data/config.json`）中的相关数据文件，或 `design/balance/` 中的公式
- 每次修复后，提议重新运行相关的平衡检查，以验证没有引入新的异常值
- 如果修复改动了 GDD 中定义或被 ADR 引用的调参旋钮，提醒用户：
  > "该值定义在设计文档中。在提交之前，对受影响的 GDD 运行 `/propagate-design-change [path]` 以查找下游影响。"

如果选择 [B]：
- 将报告写入 `design/balance/balance-check-[system]-[date].md`（如需要则创建目录）。使用当前日期作为 [date]，格式为 YYYY-MM-DD。
- 确认文件已写入，然后以如下内容结束："修复后重新运行 `/balance-check` 以验证。"

如果选择 [C]：
- 总结未解决的问题，并以如下内容结束："修复后重新运行 `/balance-check` 以验证。"
