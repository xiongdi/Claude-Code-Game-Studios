# /prototype — 阶段 8：创意总监评审

> 属于 `/prototype` 的一部分。`SKILL.md` 指明了何时阅读本文件；其中解析出的设置以及后续标题下的规则在此同样适用。

## 阶段 8：创意总监评审

`[folder]` 是原型的文件夹：一次性原型为 `prototypes/<name>/`，引擎原型或纸面原型为 `prototypes/[concept-name]-concept/`。

**评审模式检查：**
- `solo` → 跳过。注明：“CD-PLAYTEST 已跳过 — Solo 模式。”
- `lean` → 跳过。注明：“CD-PLAYTEST 已跳过 — Lean 模式。”
- `full` → 将评审交给 `creative-director` 代理，使用关卡 **CD-PLAYTEST**，前提是 `design/gdd/game-concept.md` 存在且已定义游戏支柱，或者 `design/game-brief.md` 存在（`rigor: minimal` 的简报没有支柱——其推介语和“他们的感受”一行可替代）。若两者均不可用，注明：“CD-PLAYTEST 已跳过 — 概念原型阶段尚未定义游戏支柱。”

传入：完整的 REPORT.md 内容、原始假设，以及来自 `design/gdd/game-concept.md` 的游戏支柱／核心幻想（或来自 `design/game-brief.md` 的简报推介语和“他们的感受”一行）。按章节阅读概念文档：用 Grep 工具（模式 `^#`，内容模式）找到所需标题，并用 offset 和 limit 读取相应范围。

创意总监依据游戏的创意愿景评估结果，并返回该关卡的一种裁决——APPROVE、CONCERNS 或 REJECT——或在无法判断时返回 NOT ASSESSED。将其应用于建议：

- **APPROVE** → 建议保持不变。
- **CONCERNS** → 在建议旁展示这些顾虑，然后用提问工具询问：`Revise the recommendation` / `Accept with noted concerns` / `Discuss further`。由用户决定；总监不做决定。
- **REJECT**（核心幻想不存在）→ PROCEED 建议不能成立。用提问工具请用户选择 `PIVOT` 或 `KILL`，并针对该选择运行阶段 9。PIVOT 或 KILL 建议保持不变。
- **NOT ASSESSED**（总监缺少某项输入；总监关卡文件 `SKILL.md` 中列出了这些输入）→ 不算批准。指出缺失的内容；补齐后重新运行关卡，或将评审记录为 NOT ASSESSED，让用户决定该建议是否在未经评审的情况下成立。

当总监返回 CONCERNS、REJECT 或 NOT ASSESSED 时，询问“我可以更新 `[folder]/REPORT.md` 及其 `prototypes/index.md` 行吗？”，然后在 REPORT.md 中记录总监的裁决和理由，若最终建议发生变化，则在两处都记录最终建议。

---
