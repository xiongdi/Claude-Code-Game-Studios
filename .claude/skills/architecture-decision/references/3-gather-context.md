# /architecture-decision — 步骤 3a 和 3b：收集上下文

> `/architecture-decision` 的一部分。`SKILL.md` 说明了何时读取此文件；它所解析的设置以及其后续标题下的规则在此仍然适用。

## 3. 收集上下文

### 3a：架构注册表检查（阻塞性关卡）——首先执行此步骤

读取 `docs/registry/architecture.yaml`。提取与此 ADR 的领域和决策相关的条目（按系统名称、领域关键词或所涉及的状态进行 grep）。在读取任何现有 ADR 之前先执行此步骤——注册表的存在正是为了让新 ADR 的作者无需打开先前的 ADR 就能了解其具有约束力的事实（状态归属、接口契约、禁止模式）。

在协作设计开始**之前**，将任何相关的立场作为锁定约束呈现给用户：

```
## Existing Architectural Stances (must not contradict)

State Ownership:
  player_health → owned by health-system (ADR-0001)
  Interface: HealthComponent.current_health (read-only float)
  → If this ADR reads or writes player health, it must use this interface.

Interface Contracts:
  damage_delivery → signal pattern (ADR-0003)
  Signal: damage_dealt(amount, target, is_crit)
  → If this ADR delivers or receives damage events, it must use this signal.

Forbidden Patterns:
  ✗ autoload_singleton_coupling (ADR-0001)
  ✗ direct_cross_system_state_write (ADR-0000)
  → The proposed approach must not use these patterns.
```

如果用户提议的决策会与任何已注册的立场相矛盾，立即指出该冲突：

> "⚠️ 冲突：本 ADR 提议 [X]，但 ADR-[NNNN] 已确立 [Y] 是此用途的公认模式。若不解决此问题而继续推进，将产生相互矛盾的 ADR 和不一致的故事。
> 选项：(1) 与现有立场保持一致，(2) 以明确的替代方案取代 ADR-[NNNN]，(3) 解释为何此情况属于例外。"

在任何冲突得到解决或被明确接受为有意例外之前，不要进入步骤 4（协作设计）。

### 3b：现有 ADR 和相关 GDD——以注册表为范围，绝不无界读取

注册表（3a）涵盖的是先前决策约束了*什么*——并不总是涵盖*为什么*。如果注册表浮现出一个直接相关的 ADR，且其推理在此处很重要（而不仅仅是其陈述的事实），则读取该特定 ADR——绝不要对 `docs/architecture/` 中的每个 ADR 进行 glob 并全部读取，寄希望于其中某个可能相关。按章节读取：使用 Grep 工具（模式 `^#`，内容模式）找到所需的标题，然后用 offset 和 limit 读取这些范围。

1. **先映射其标题**（成本低）：
   ```
   Grep pattern="^## " path="docs/architecture/[adr-file].md" output_mode="content" -n
   ```
2. **约 40KB 以下**（`Bash: wc -c "docs/architecture/[adr-file].md"`）——一次完整的 `Read` 即可；在此大小下，每次调用的开销超过了有界读取所节省的开销。
3. **约 40KB 或更大**——仅通过 `Read(offset, limit)` 从标题映射中有界读取 `## Context`、`## Decision` 和 `## Consequences`（承载推理而不仅仅是事实的章节）。

以 `/design-system` 步骤 2b 的相同方式读取 GDD：仅读取注册表或 ADR 列为直接相关的 GDD，且仅读取其 `## Dependencies`、`## Formulas` 和 `## Edge Cases` 章节（`Grep pattern="^## (Dependencies|Formulas|Edge Cases)" ... -A 40`）——绝不要为了寻找任何可能相关的内容而对 `design/gdd/*.md` 进行推测性的完整读取。

如果注册表已经回答了此决策所需的一切，则完全跳过 3b——大多数 ADR 都会如此。

---
