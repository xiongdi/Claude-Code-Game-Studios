# /create-architecture — 阶段 2：模块归属映射

> 属于 `/create-architecture` 的一部分。`SKILL.md` 指明了何时读取本文件；它所解析的设置以及其后续标题下的规则在此仍然适用。

## 阶段 2：模块归属映射

对于阶段 1 中定义的每个模块，定义其归属：

- **拥有**：该模块唯一负责的数据和状态
- **暴露**：其他模块可以读取或调用的内容
- **消费**：它从其他模块读取的内容
- **使用的引擎 API**：该模块直接调用的具体引擎类/节点/信号（并注明版本和风险等级）

按层以表格形式呈现，然后以 ASCII 依赖图呈现。

**引擎感知检查**：对于列出的每个引擎 API，对照相关的模块参考文档进行核实。如果某个 API 是截止日期之后新增的，则标记它：

```
⚠️  [ClassName.method()] — Godot 4.7 (post-cutoff, HIGH risk)
    Verified against: docs/engine-reference/godot/modules/[domain].md
    Behaviour confirmed: [yes / NEEDS VERIFICATION]
```

获取用户对归属映射的批准，然后将其记录到 `production/session-state/active.md`；该文件在阶段 7 写入。

---
