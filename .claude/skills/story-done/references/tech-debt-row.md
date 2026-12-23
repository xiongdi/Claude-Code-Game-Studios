# 阶段 7：将建议性偏差记录为技术债务

仅当用户选择“关闭并将建议性偏差记录为技术债务”时阅读。

为每个建议性偏差向 `docs/tech-debt-register.md` 添加一行，放入 `/tech-debt` 所维护的表格中，以便 `/tech-debt report` 能根据其 `Added` 列确定日期：

```
| TD-[next free NNN] | [category] | [deviation] — from [story path] | [files] | [S/M/L/XL] | [Low/Med/High/Critical] | — | Open | [YYYY-MM-DD] | Backlog |
```

- **ID：** 比文件中已有的最高 TD 编号大一，三位数；新文件中为 `TD-001`。
- **类别：** Architecture、Code Quality、Test、Documentation、Dependency、Performance 之一。
- **工作量和影响：** 你根据该偏差做出的估算。
- **优先级：** 在 `/tech-debt prioritize` 为其评分之前为 `—`。
- **添加日期：** 今天。

该文件以 `## Technical Debt Register` 标题、一行 `Last updated: [date]`、一行 `Total items: [N] | Estimated total effort: [sizes summed]` 以及表头开头：

```
| ID | Category | Description | Files | Effort | Impact | Priority | Status | Added | Sprint |
|----|----------|-------------|-------|--------|--------|----------|--------|-------|--------|
```

当文件不存在时，按此方式创建。当文件存在时，更新那两行，并且如果它没有表头，则先添加表头。
