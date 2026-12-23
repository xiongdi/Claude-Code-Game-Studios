# /architecture-review — 阶段 4：跨 ADR 冲突检测

> `/architecture-review` 的一部分。`SKILL.md` 说明了何时读取本文件；它解析出的设置以及其后续标题下的规则在此仍然适用。

## 阶段 4：跨 ADR 冲突检测

将每个 ADR 与其他每个 ADR 进行比较，以检测矛盾。当出现以下情况时，即存在冲突：

- **数据所有权冲突**：两个 ADR 声称对同一数据拥有独占所有权
- **集成契约冲突**：ADR-A 假定系统 X 具有接口 Y，但 ADR-B 定义的系统 X 具有不同的接口
- **性能预算冲突**：ADR-A 为物理分配 N ms，ADR-B 为 AI 分配 N ms，两者合计超出总帧预算
- **依赖循环**：ADR-A 表示系统 X 在 Y 之前初始化；ADR-B 表示 Y 在 X 之前初始化
- **架构模式冲突**：ADR-A 对某个子系统使用事件驱动通信；ADR-B 对同一子系统使用直接函数调用
- **状态管理冲突**：两个 ADR 定义了对同一游戏状态的权威（例如，Combat ADR 和 Character ADR 都声称拥有生命值）

对于发现的每个冲突：

```
## Conflict: [ADR-NNNN] vs [ADR-MMMM]
Type: [Data ownership / Integration / Performance / Dependency / Pattern / State]
ADR-NNNN claims: [...]
ADR-MMMM claims: [...]
Impact: [What breaks if both are implemented as written]
Resolution options:
  1. [Option A]
  2. [Option B]
```

### ADR 依赖排序

在冲突检测之后，分析所有 ADR 之间的依赖图。

**以确定性方式构建图——不要手工追踪：**

```
Bash: bash .claude/scripts/adr-dep-graph.sh
```

它会收集每条 `Depends On` 边，找出循环和顺序，并输出 `ADRS:` / `EDGES:` / `NO_DEPS_SECTION:` / `UNFILLED_DEPS:` / `CYCLE:` / `BLOCKED_BY_CYCLE:` / `ORDER:`。模型在十几个 ADR 中追踪 A→B→C→A 时最终会漏掉一条边；算法不会。它报告的是观察结果，而不是结论——你负责应用下面的含义。

**`NO_DEPS_SECTION` 和 `UNFILLED_DEPS` 是关键信息**：它们使“没有循环是因为图是干净的”与“没有循环是因为一半的 ADR 未声明依赖，或在行中保留了模板占位符”可以区分开来。将第二种情况报告为结构性缺口，绝不要报告为干净的图，并将每个 `UNFILLED_DEPS` ADR 命名为未填写：它所依赖的内容是未知的，而不是没有。

然后进行解读：

1. **拓扑排序**：按输出的 `ORDER:` 行原样使用——没有依赖的 ADR 排在最前（Foundation），依赖它们的 ADR 排在后面，依此类推。不要手工重新排序。位于 `NO_DEPS_SECTION` 或 `UNFILLED_DEPS` 中的 ADR 会像不依赖任何内容一样出现在其中：请将其标记出来。
2. **标记未解决的依赖**：将 `EDGES:` 列表与阶段 1b 中已扫描的 `## Status` 值进行交叉核对。如果 ADR-A 依赖的 ADR 仍为 `Proposed` 或不存在，请标记出来：
   ```
   ⚠️  ADR-0005 depends on ADR-0002 — but ADR-0002 is still Proposed.
       ADR-0005 cannot be safely implemented until ADR-0002 is Accepted.
   ```
3. **循环检测**：脚本输出的每一行 `CYCLE:` 都是一个 `DEPENDENCY CYCLE`——报告每一个，并附上其行中显示的边（其中一条是需要切断的边）。`BLOCKED_BY_CYCLE:` ADR 不在任何循环上：它在等待某个循环被打破，因此将其列为被阻塞，绝不要列为循环的一部分，也绝不要建议切断它自己的边。不要手工重新推导它们：
   ```
   🔴 DEPENDENCY CYCLE: ADR-0003 → ADR-0006 → ADR-0003
      This cycle must be broken before either can be implemented.
   ```
4. **输出推荐的实现顺序**：
   ```
   ### Recommended ADR Implementation Order (topologically sorted)
   Foundation (no dependencies):
     1. ADR-0001: [title]
     2. ADR-0003: [title]
   Depends on Foundation:
     3. ADR-0002: [title] (requires ADR-0001)
     4. ADR-0005: [title] (requires ADR-0003)
   Feature layer:
     5. ADR-0004: [title] (requires ADR-0002, ADR-0005)
   ```

---
