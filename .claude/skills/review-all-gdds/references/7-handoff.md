# /review-all-gdds — 阶段 7：交接

> 属于 `/review-all-gdds` 的一部分。`SKILL.md` 说明了何时读取本文件；它所解析的设置以及其后续标题下的规则在此仍然适用。

## 阶段 7：交接

在所有文件写入完成后，使用 `AskUserQuestion` 呈现一个收尾控件。

在构建选项之前，检查项目状态：
- 是否存在任何 Warning 级别的、属于简单编辑的条目（标记为“30-second edit”、“brief addition”或类似表述）？→ 提供内联快速修复选项
- 是否有任何 GDD 位于“Flagged for Revision”表中？→ 为每个 GDD 提供 /design-review 选项
- 读取 systems-index.md，找到下一个 Status: Not Started 的系统 → 提供 /design-system 选项
- 对于同时运行了两轮检查的评审，其结论是否为 PASS 或 CONCERNS？→ 提供 /gate-check 或 /create-architecture。聚焦运行（`consistency` 或 `design-theory`）只检查了一轮，因此永远不会提供这两者中的任何一个

动态构建选项列表——只包含适用的选项：

**选项池：**
- `[_] Apply quick fix: [W-XX description] in [gdd-name].md — [effort estimate]`（每个简单编辑警告一个选项；仅限 Warning 级别，不包括 Blocking）
- `[_] Run /design-review [flagged-gdd-path] — address flagged warnings`（每个被标记的 GDD 一个，如有）
- `[_] Run /design-system [next-system] — next in design order`（始终包含，并写明实际的系统名称）
- `[_] Run /create-architecture — begin architecture (verdict is PASS/CONCERNS)`（仅当同时运行了两轮检查的评审结论为 PASS 或 CONCERNS 时包含——绝不在 FAIL、NOT ASSESSED 或聚焦运行时包含）
- `[_] Run /gate-check — validate Systems Design phase gate`（当同时运行了两轮检查的评审结论为 PASS 时包含）
- `[_] Stop here`

仅对已包含的选项依次分配字母 A、B、C……。将最有助于推进流程的选项标记为 `(recommended)`。

在协作模式和引导模式下，绝不要以纯文本结束该技能——始终以该控件收尾。在自主模式下，打印结论和建议的下一步，然后通过 `log_decision` 记录（不使用控件）。

---
