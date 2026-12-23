# /architecture-decision — 第 4 步：协作式引导决策

> 属于 `/architecture-decision` 的一部分。`SKILL.md` 指明了何时读取本文件；它解析出的设置以及其后续标题下的规则在此处仍然适用。

## 4. 协作式引导决策

在提出任何问题之前，先从已收集的上下文中推导出该技能的最佳猜测（已读取的 GDD、已加载的引擎参考、已扫描的现有 ADR）。然后使用 `AskUserQuestion` 呈现一个**确认/调整**提示——而不是开放式问题。

**先推导假设：**
- **问题**：根据标题 + GDD 上下文推断需要做出什么决策
- **备选方案**：根据引擎参考 + GDD 需求提出 2-3 个具体选项
- **依赖关系**：扫描现有 ADR 以查找上游依赖。**如果扫描结果不确定，请呈现 `UNKNOWN — scan inconclusive, please confirm`，绝不要写 `None`。** 两者不可互换：`None` 断言没有任何上游内容约束此决策，而用户确认预填列表时无法区分断言与猜测。此字段至关重要——`/architecture-review` 会标记未被接受的依赖，`/dev-story` 会读取它，而第 0 阶段的接受路径**会拒绝接受依赖项本身未被 Accepted 的 ADR**。默认置空的依赖列表会让该检查通过，却什么也没检查。`UNKNOWN` 必须在确认/调整提示期间解决；它是一种提示状态，绝不是写入文件的值
- **GDD 关联**：提取标题直接关联的 GDD 系统
- **状态**：新 ADR 始终为 `Proposed`——绝不要询问用户状态是什么

**假设标签页的范围**：假设仅涵盖：问题界定、备选方案、上游依赖、GDD 关联和状态。模式设计问题（例如“生成时机应如何工作？”、“数据应内联还是外部化？”）不是假设——它们是属于假设确认之后单独步骤的设计决策。不要将模式设计问题包含在假设的 AskUserQuestion 控件中。

**假设确认之后**，如果该 ADR 涉及模式或数据设计选择，请使用单独的多标签 `AskUserQuestion` 在起草前独立询问每个设计问题。

**使用 `AskUserQuestion` 呈现假设：**

```
Here's what I'm assuming before drafting:

Problem: [one-sentence problem statement derived from context]
Alternatives I'll consider:
  A) [option derived from engine reference]
  B) [option derived from GDD requirements]
  C) [option from common patterns]
GDD systems driving this: [list derived from context]
Dependencies: [upstream ADRs if any, otherwise "None"]
Status: Proposed

[A] Proceed — draft with these assumptions
[B] Change the alternatives list
[C] Adjust the GDD linkage
[D] Add a performance budget constraint
[E] Something else needs changing first
```

在用户确认假设或提供更正之前，不要生成 ADR。

**在引擎专家和 TD 评审返回之后**（第 5.5/5.6 步），如果仍有未解决的决策，请将每个决策作为单独的 `AskUserQuestion` 呈现，以提议的选项作为选项，并附带自由文本逃生选项：

```
Decision: [specific unresolved point]
[A] [option from specialist review]
[B] [alternative option]
[C] Different approach — I'll describe it
```

**ADR 依赖关系**——从现有 ADR 推导，然后确认：
- 此决策是否依赖于任何尚未 Accepted 的其他 ADR？
- 它是否解锁或解除对任何其他 ADR 或 epic 的阻塞？
- 它是否阻塞任何特定 epic 的启动？

将答案记录在 **ADR Dependencies** 部分。如果没有任何约束适用，则每个字段写“None”。

---
