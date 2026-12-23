# /prototype — 第 9 阶段：总结与后续步骤

> 属于 `/prototype` 的一部分。`SKILL.md` 说明了何时阅读此文件；它解析的设置
> 以及其后续标题下的规则在此同样适用。

## 第 9 阶段：总结与后续步骤

输出一份总结：假设、结果以及最终建议。
链接到 `[folder]/REPORT.md`。

`[folder]` 是原型的文件夹，即 `prototypes/[concept-name]-concept/`。一次性原型的结论
采用 One-shot 3 的第 3 节。

**如果 PROCEED：**

你的概念原型验证了核心想法。现在，根据你刚刚学到的东西，对其进行妥善设计。

在 `workflow: minimal` 下：`/create-stories`（基于简报），然后对第一个故事运行 `/dev-story`
——此列表的其余部分是 `standard`/`full` 路径。

推荐路径（按顺序，`standard`/`full`）：
1. `/design-review design/gdd/game-concept.md` — 根据原型所揭示的内容验证概念文档
2. `/gate-check` — 确认已准备好进入系统设计阶段
3. `/art-bible` — 定义视觉识别（可选，但值得在编写 GDD 之前完成）
4. `/map-systems` — 将概念分解为所有游戏系统
5. `/design-system [mechanic]` — 为每个 MVP 系统编写 GDD；在调参旋钮和公式部分
   使用原型的经验教训
6. `/review-all-gdds` — 跨系统一致性检查

**如果 PIVOT：**

在转向下一个原型之前，记录结转说明。提出以下
两个问题（纯文本，一次一个）：

1. “这个原型中具体有哪些部分奏效，我们应该在下一个版本中保留？”
2. “最需要改变的一件事是什么？”

询问：“我可以将其写入 `[folder]/PIVOT-NOTE.md` 吗？”

如果同意，写入该文件，内容包括：原始假设、需要保留的内容、需要改变的内容，以及
下一个原型的修订假设。下一次 `/prototype` 运行会在第 1 阶段开始时读取它。

- 运行 `/prototype [revised-concept]` 来测试调整后的方向
- 或者，如果概念需要更根本的重新思考，运行 `/brainstorm [hint]`

**如果 KILL：**

在继续之前，运行此检查以确认结论是可靠的，而不是暂时的挫败感：

- [ ] 经过 2 次以上试玩后，测试者仍然不清楚核心机制？
- [ ] 在任何一次测试中都没有观察到“有趣时刻”（微笑、大笑或主动重试）？
- [ ] 对同一概念进行了 3 次以上 PIVOT 迭代，却没有明显改善？
- [ ] 概念只有在大量解释或开发者引导玩家时才奏效？
- [ ] 构建这个项目感觉像是义务，而不是兴奋？

如果 2 项以上适用 → KILL 结论是可靠的。如果 0–1 项适用 → 考虑在终止前再进行一次有针对性的 PIVOT。

**在 `prototypes/GRAVEYARD.md` 中记录终止**（如果不存在则创建）。
询问：“我可以将此概念追加到 `prototypes/GRAVEYARD.md` 吗？”如果同意，添加一条记录：

```
## [Concept Name] — YYYY-MM-DD
- **Kill reason:** [specific blocker — not "it was boring" but "players never understood the core action"]
- **What worked:** [2-3 things worth carrying forward to future concepts]
- **What failed:** [the specific mechanic, design decision, or scope issue]
- **Next time:** [one explicit action to try differently on a similar concept]
```

此文件的存在是为了避免在下一个概念上重犯同样的错误。

- 运行 `/brainstorm open` 或 `/brainstorm [new-hint]` 来探索不同的概念
- 原型报告就是交付物——无需进一步操作

**如果 NOT ASSESSED（还没有人玩过）：**

目前还没有关于乐趣的证据，因此 PROCEED、PIVOT 和 KILL 都无法达成——
报告 NOT ASSESSED 并在此停止，而不是猜测。

- 玩一下，然后回来告诉我们你已经玩过了：届时会进行复盘
- 在试玩发生之前，报告和概念索引行都显示 NOT ASSESSED

---
