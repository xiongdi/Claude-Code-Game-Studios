# /smoke-check — 阶段 3：检查测试覆盖率

> 属于 `/smoke-check` 的一部分。`SKILL.md` 指明了何时读取此文件；它所解析的设置以及其后续标题下的规则在此仍然适用。

## 阶段 3：检查测试覆盖率

按以下优先级顺序获取故事列表：
1. 阶段 1 中找到的 QA 计划（其 Test Summary 表格列出了每个故事预期的测试文件路径）
2. `production/sprints/` 中的当前冲刺计划（最近修改的文件）
3. 如果传入了 `quick` 参数，则完全跳过此阶段并注明：
   "覆盖率扫描已跳过 — 运行 `/smoke-check sprint` 以进行完整的覆盖率分析。"

对于范围内的每个故事：

1. 从故事的文件路径中提取系统 slug
   （例如，`production/epics/combat/story-001.md` → `combat`）
2. 在 `tests/unit/[system]/` 和 `tests/integration/[system]/` 中 Glob 查找文件名包含故事 slug 或密切相关术语的文件
3. 检查故事文件本身是否包含 `Test file:` 头部字段或 "Test Evidence" 部分

为每个故事分配一个覆盖率状态：

| 状态 | 含义 |
|--------|---------|
| **COVERED** | 找到了与该故事的系统及范围匹配的测试文件 |
| **MANUAL** | 故事类型为 Visual/Feel 或 UI；找到了测试证据文档 |
| **MISSING** | 逻辑或集成类故事，且没有匹配的测试文件 |
| **EXPECTED** | 配置/数据类故事 — 不需要测试文件；抽查即可 |
| **UNKNOWN** | 故事文件缺失或无法读取 |

MISSING 条目属于提示性缺口。它们不会导致 FAIL 判定，但必须在报告中显著呈现，并且必须在 `/story-done` 能够完全关闭这些故事之前得到解决。

---
