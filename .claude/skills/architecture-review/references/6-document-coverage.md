# /architecture-review — 阶段 6：架构文档覆盖

> 属于 `/architecture-review` 的一部分。`SKILL.md` 说明了何时读取此文件；它所解析的设置以及其后续标题下的规则在此仍然适用。

## 阶段 6：架构文档覆盖

**如果 `docs/architecture/architecture.md` 不存在，请在报告中说明** —
`Architecture document coverage: NOT ASSESSED — no docs/architecture/architecture.md`
— 并根据下方的触发条件列表将其带入阶段 7 的结论中。静默地不产生任何阶段 6 发现，会让人以为架构文档已经过检查且未发现问题，这与实际情况恰恰相反。

如果它存在，请对照 GDD 对其进行验证：

- `systems-index.md` 中的每个系统是否都出现在架构层中？
- 数据流部分是否涵盖了 GDD 中定义的所有跨系统通信？
- API 边界是否支持 GDD 中的所有集成需求？
- 架构文档中是否存在没有对应 GDD 的系统（孤立架构）？

---
