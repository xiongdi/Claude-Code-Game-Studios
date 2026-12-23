# /architecture-review — 阶段 5 和 5b：引擎交叉核对与设计修订标记

> 属于 `/architecture-review` 的一部分。`SKILL.md` 说明了何时阅读本文件；它所解析的设置以及其后续标题下的规则在此仍然适用。

## 阶段 5：引擎兼容性交叉核对

**本文件内容：**

- 版本一致性
- 截止日期后 API 一致性
- 已弃用 API 检查
- 缺失的引擎兼容性章节
- 引擎专家视角

在所有 ADR 中检查引擎一致性：

### 版本一致性
- 所有提及引擎版本的 ADR 是否一致认同同一版本？
- 如果任何 ADR 是针对较旧的引擎版本编写的，将其标记为可能已过时

### 截止日期后 API 一致性
- 收集所有 ADR 中的全部“Post-Cutoff APIs Used”字段
- 对每一项，对照相关模块参考文档进行验证
- 检查是否有两个 ADR 对同一个截止日期后 API 做出相互矛盾的假设

### 已弃用 API 检查
- 在所有 ADR 中搜索 `deprecated-apis.md` 中列出的 API 名称
- 标记任何引用了已弃用 API 的 ADR

### 缺失的引擎兼容性章节
- 列出所有完全缺失引擎兼容性章节的 ADR
- 这些是盲点——它们的引擎假设未知

输出格式：
```
### Engine Audit Results
Engine: [name + version]
ADRs with Engine Compatibility section: X / Y total

Deprecated API References:
  - ADR-0002: uses [deprecated API] — deprecated since [version]

Stale Version References:
  - ADR-0001: written for [older version] — current project version is [version]

Post-Cutoff API Conflicts:
  - ADR-0004 and ADR-0007 both use [API] with incompatible assumptions
```

---

### 引擎专家视角

完成上述引擎审计后，在此处亲自进行**主引擎专家**的二次审视。即使对方要求“Godot 专家的”视角，也不要为此启动代理：专家所检查的内容在 `references/lens-engine.md` 中。
- 从 `project.yaml` 中的 `engine.name` 解析引擎（Godot、Unity、Unreal 或 Web，其中 Web 使用主程序员的章节）；如果 `engine.name` 缺失或为空，则读取 `.claude/docs/technical-preferences.md` 中 `## Engine Specialists` 章节的 Primary 行
- 如果未配置引擎（两个来源均未给出引擎），跳过此审视，**在本次运行的输出中记录 ``Engine validation: NOT ASSESSED — no engine configured (`engine.name` unset in `project.yaml`)``。** 一个什么都不说的跳过检查与通过的检查无法区分；读者无法得知从未寻求过引擎指导。
- 否则，阅读 `references/lens-engine.md`，将其针对该引擎的章节应用于所有包含引擎特定决策或 `Post-Cutoff APIs Used` 字段的 ADR，并结合引擎参考文档和审计发现：确认或质疑每项发现，找出审计遗漏的引擎反模式（例如，使用错误的 Godot 节点类型、Unity 组件耦合、Unreal 子系统误用），并标记那些假设了固定版本并不具备的引擎行为的 ADR。

将额外发现纳入阶段 5 输出中的 `### Engine Specialist Findings` 下。这些发现会进入最终裁决——这些问题与审计发现的问题具有同等权重。

---

## 阶段 5b：设计修订标记（架构 → GDD 反馈）

对于阶段 5 中的每个 **HIGH RISK 引擎发现**，检查是否有任何 GDD 做出了与已验证的引擎现实相矛盾的假设。

需要检查的具体情况：

1. **截止日期后 API 行为与训练数据假设不同**：如果某个 ADR 记录了与 LLM 默认假设不同的已验证 API 行为，检查所有引用相关系统的 GDD。寻找围绕旧（假设的）行为编写的设计规则。

2. **ADR 中记录的已知引擎限制**：如果某个 ADR 记录了已知的引擎限制（例如“Jolt 忽略 HingeJoint3D damp”、“D3D12 现在是默认后端”），检查围绕受影响功能设计机制的 GDD。

3. **已弃用 API 冲突**：如果阶段 5 标记了某个 ADR 中使用的已弃用 API，检查是否有任何 GDD 包含假设该已弃用 API 行为的机制。

对于发现的每个冲突，将其记录在 GDD 修订标记表中：

```
### GDD Revision Flags (Architecture → Design Feedback)
These GDD assumptions conflict with verified engine behaviour or accepted ADRs.
The GDD should be revised before its system enters implementation.

| GDD | Assumption | Reality (from ADR/engine-reference) | Action |
|-----|-----------|--------------------------------------|--------|
| combat.md | "Use HingeJoint3D damp for weapon recoil" | Jolt ignores damp — ADR-0003 | Revise GDD |
```

如果未发现修订标记，则写：“No GDD revision flags — all GDD assumptions are consistent with verified engine behaviour.”

在询问之前，内联显示拟议的更改——并排显示每个被标记 GDD 当前的 systems-index 行和拟议的更新行，以便用户确切看到将发生什么变化。

然后使用 `AskUserQuestion`：
- “我发现了 [N] 个 GDD 修订标记。我可以更新 systems index 吗？”
  - [A] 是——立即将所有 [N] 项更新应用到 systems index
  - [B] 先给我看完整的 diff，然后再问一次
  - [C] 否——暂时保持 systems index 不变

如果选 [A]：应用更新。Status 字段必须恰好为 `Needs Revision`——不能带括号说明（其他技能匹配该精确字符串，括号说明会破坏匹配）。
如果选 [B]：显示完整的拟议 systems-index 章节，然后使用 `AskUserQuestion` 再次询问。

---
