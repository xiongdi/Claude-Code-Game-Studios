# ADR-[NNNN]: [标题]

## 状态

[Proposed | Accepted | Deprecated | Superseded by ADR-XXXX]

> **谁可以将其移至 `Accepted`：用户，或 `technical-director` 在用户明确确认后。
> 其他任何 agent 均不可，任何 skill 也不可自行操作。**
> 在此说明的原因：引用 `Proposed` 状态 ADR 的 story 会被设为 `Blocked`，
> 而 epic 要求 `Accepted`，因此该字段需要一个明确的负责人。
> `technical-director` 是 `coordination-rules.md` 已经将技术冲突上报给的角色，
> 而 ADR 正是将这一决策持久化的形式。
>
> 这**不会**放宽现有规则，即未经用户明确确认绝不设置 `Status: Accepted`——
> 它只是收窄了在确认存在后*哪个 agent*可以设置该字段。认为某个 ADR 已就绪的
> agent 应说明这一点并上报；它不得编辑此字段。

## 日期

[决策日期]

## 最后验证

[YYYY-MM-DD — 本 ADR 最后一次对照当前引擎版本和设计确认准确的时间。
当你重新阅读并确认其仍然正确时更新此日期，即使没有任何变化。]

## 决策者

[参与此决策的人员]

## 摘要

[2 句话：本 ADR 解决什么问题，以及做出了什么决定。为分层上下文加载而写——
扫描 20 个 ADR 的 skill 会用它来决定是否阅读完整决策。要具体：说明系统、
问题和所选方案。]

## 引擎兼容性

| 字段 | 值 |
|-------|-------|
| **Engine** | [例如 Godot 4.7] |
| **Domain** | [Physics / Rendering / UI / Audio / Navigation / Animation / Networking / Core / Input] |
| **Layer** | [Foundation / Core / Feature / Presentation] |
| **Knowledge Risk** | [LOW / MEDIUM / HIGH — 来自 VERSION.md] |
| **References Consulted** | [已阅读的引擎参考文档列表，例如 `docs/engine-reference/godot/modules/physics.md`] |
| **Post-Cutoff APIs Used** | [本决策依赖的任何 LLM 截止日期之后版本的 API，或 "None"] |
| **Verification Required** | [发布前需要测试的具体行为，或 "None"] |

> **注意**：如果 Knowledge Risk 为 MEDIUM 或 HIGH，当项目升级引擎版本时，
> 本 ADR 必须重新验证。将其标记为 "Superseded" 并编写新的 ADR。

> **`Layer` 是 ADR 自身的层级，而非引用它的 epic 的层级——并且它与 `Domain`
> 属于不同的分类体系。** 多个位置会根据 ADR 是否*关键（Foundation 层）*进行分支判断：
> `/create-stories`、`/create-epics`、`/architecture-decision`、`/story-readiness`、
> `/propagate-design-change` 和 `gate-pre-production.md`；缺失该行会被视为关键。
> 在 `standard` 模式下，`/create-stories` 会因缺失关键 ADR 而**停止**，对非关键 ADR
> 则仅**警告**，因此该行决定一次运行是否会中止。不要从引用它的 epic 推断层级：
> Foundation 层的 ADR 通常会被 Core 层的 epic 引用，那样会得出错误答案。
>
> 词汇表与 epic 和 story 已使用的 `Foundation / Core / Feature / Presentation` 相同——
> 不要发明第五个值，也不要在此处复用 `Domain` 的值。`Domain` 表示*它涉及引擎的
> 哪个部分*；`Layer` 表示*它必须在构建的哪个早期阶段存在*。

## ADR 依赖

| 字段 | 值 |
|-------|-------|
| **Depends On** | [ADR-NNNN（必须为 Accepted 才能实现本 ADR），或 "None"] |
| **Enables** | [ADR-NNNN（本 ADR 解锁该决策），或 "None"] |
| **Blocks** | [Epic/Story 名称 — 在本 ADR 被 Accepted 之前无法开始，或 "None"] |
| **Ordering Note** | [上述未涵盖的任何顺序约束] |

## 背景

### 问题陈述
[我们要解决什么问题？为什么现在必须做出这个决策？]

### 当前状态
[系统目前如何工作？当前方法有什么问题？]

### 约束
- [技术约束]
- [时间线约束]
- [资源约束]
- [兼容性要求]

### 需求
- [必须支持 X]
- [必须在 Y 预算内运行]
- [必须与 Z 集成]

## 决策

[做出的具体技术决策，描述得足够详细以便他人实现。]

### 架构图
[本决策所创建系统架构的 ASCII 图或描述]

### 关键接口
[本决策创建的 API 契约或接口定义]

### 实现指南
[给实现本决策的程序员的具体指导——`/create-control-manifest` 或 `/dev-story`
运行时应遵循的规则。将强制要求表述为 "must / must never"，以便它们能被干净地提取。]

## 考虑过的替代方案

### 替代方案 1：[名称]
- **描述**：[这将如何工作]
- **优点**：[优势]
- **缺点**：[劣势]
- **预估工作量**：[与所选方案相比的相对工作量]
- **拒绝原因**：[为何未选择此方案]

### 替代方案 2：[名称]
- **描述**：[这将如何工作]
- **优点**：[优势]
- **缺点**：[劣势]
- **预估工作量**：[与所选方案相比的相对工作量]
- **拒绝原因**：[为何未选择此方案]

## 后果

### 正面
- [本决策带来的良好结果]

### 负面
- [接受的权衡与成本]

### 中性
- [既非好也非坏、只是不同的变化]

## 风险
- [可能出错的事项]
- [每项风险的缓解措施]

## 涉及的 GDD 需求

<!-- 本节为必填。每个 ADR 都必须追溯到至少一项 GDD 需求，或明确说明它是
     无 GDD 依赖的基础性决策。可追溯性由 /architecture-review 审计。 -->

| GDD 系统 | 需求 | 本 ADR 如何满足 |
|------------|-------------|--------------------------|
| [system-name].md | [该 GDD 中的具体规则、公式或性能约束] | [本决策如何满足它] |

> 如果这是没有直接 GDD 依赖的基础性决策，请写：
> "Foundational — no GDD requirement. Enables: [列出本决策解锁或约束的 GDD 系统]"

## 性能影响
- **CPU**：[预期影响]
- **内存**：[预期影响]
- **加载时间**：[预期影响]
- **网络**：[预期影响，如适用]

## 迁移计划
[如果这会更改现有代码，我们如何从当前状态过渡到目标状态？]

**回滚计划**：[如果本决策被证明有误，如何回退]

## 验证标准
[我们如何知道本决策是正确的？哪些指标或测试？]

## 相关
- [相关 ADR 的链接——注明是否取代、矛盾或依赖于]
- [相关设计文档的链接]
- [实现后相关代码文件的链接]
