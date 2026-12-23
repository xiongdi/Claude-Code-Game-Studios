# /prototype — 阶段 2：加载概念上下文

> 属于 `/prototype` 的一部分。`SKILL.md` 指明了何时读取本文件；它所解析的设置以及其后续标题下的规则在此仍然适用。

## 阶段 2：加载概念上下文

如果 `design/gdd/game-concept.md` 存在，则读取它；或者读取 `design/game-brief.md`——在 `rigor: minimal` 时替代前者的一页式简报——只要其中之一存在即可。按章节读取：使用 Grep 工具（模式 `^#`，内容模式）找到所需的标题，再用 offset 和 limit 读取这些范围。提取：
- 核心幻想（玩家应当感受到什么）
- 核心循环（正在被测试的逐刻动作）

确定所使用的引擎和语言：从 `project.yaml` 中读取 `engine.name` 和 `engine.language`。对于每个字段，如果其键缺失或为空（包括 `project.yaml` 中没有 `engine:` 块的情况），则回退到 `CLAUDE.md` 以及 `SKILL.md` 所指明的技术偏好文件。将 `[TO BE CONFIGURED]` 值视为未设置。

---
