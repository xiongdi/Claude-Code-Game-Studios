# /review-all-gdds — 阶段 6：撰写报告并标记 GDD

> 属于 `/review-all-gdds` 的一部分。`SKILL.md` 说明了何时读取本文件；它所解析的设置以及其后续标题下的规则在此仍然适用。

## 阶段 6：撰写报告并标记 GDD

使用 `AskUserQuestion` 获取写入权限：
- 提示："我可以将此评审写入 `design/gdd/gdd-cross-review-[date].md` 吗？"
- 选项：`[A] 是 — 写入报告` / `[B] 否 — 跳过`

> **此处的 `[date]` 指 ISO 8601 格式 — `YYYY-MM-DD`，例如
> `gdd-cross-review-2026-08-19.md`。这不是风格偏好。**
> `.claude/scripts/review-scope.sh` 使用
> `sort | tail -1` 选取上一次评审，因此只有在 ISO 日期格式下，字典序才等于时间顺序。
> 若写成 `aug-19-2026` 或 `19-08-2026`，就会选错基线文件，基于它计算变更集，
> 而自真正上一次评审以来修改过的 GDD 会悄无声息地逃过下一次评审。这正是该脚本
> 顶部记录的三项修复所要防止的同一种悄无声息逃逸的失败。

如果有任何 GDD 被标记为需要修订，使用第二个 `AskUserQuestion`：
- 提示："我应该更新系统索引，将这些 GDD 标记为需要修订吗？（[被标记的 GDD 列表]）"
- 选项：`[A] 是 — 更新系统索引` / `[B] 否 — 保持原样`
- 如果是：将 systems-index.md 中每个被标记 GDD 的 Status 字段更新为 "Needs Revision"。
  （不要在状态值后附加括号说明 — 其他技能会将 "Needs Revision" 作为精确字符串匹配，括号说明会破坏该匹配。）

### 会话状态更新

在写入报告之后（以及如果获得批准则更新系统索引之后），静默地
追加到 `production/session-state/active.md`：

    ## Session Extract — /review-all-gdds [date]
    - Verdict: [PASS / NOT ASSESSED / CONCERNS / FAIL]
    - GDDs reviewed: [N of M present]
    - Phases not run: [names, or "None"]
    - Flagged for revision: [comma-separated list, or "None"]
    - Blocking issues: [N — brief one-line descriptions, or "None"]
    - Recommended next: [the Phase 7 handoff action, condensed to one line]
    - Report: design/gdd/gdd-cross-review-[date].md   ← only if user approved the write
    - Report: (not written — user declined at [date])  ← only if user declined the write

根据用户在阶段 6 中对写入权限控件的响应，使用相应的行。

如果 `active.md` 不存在，则以此块作为初始内容创建它。
在对话中确认："会话状态已更新。"

---
