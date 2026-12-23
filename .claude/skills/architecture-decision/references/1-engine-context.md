# /architecture-decision — 步骤 1：加载引擎上下文

> 属于 `/architecture-decision` 的一部分。`SKILL.md` 说明了何时读取此文件；它解析的设置以及其后续标题下的规则在此仍然适用。

## 1. 加载引擎上下文（始终首先执行）

在做任何其他事情之前，先建立引擎环境：

1. 读取 `docs/engine-reference/[engine]/VERSION.md` 以获取：
   - 引擎名称和版本
   - LLM 知识截止日期
   - 截止日期之后的版本风险等级（LOW / MEDIUM / HIGH）

2. 从标题或用户描述中识别此架构决策的**领域**。常见领域：Physics、Rendering、UI、Audio、Navigation、Animation、Networking、Core、Input、Scripting。

3. 如果存在对应的模块参考文档，则读取它：
   `docs/engine-reference/[engine]/modules/[domain].md`

4. 读取 `docs/engine-reference/[engine]/breaking-changes.md` — 标记相关领域中任何晚于 LLM 训练截止日期的变更。

5. 读取 `docs/engine-reference/[engine]/deprecated-apis.md` — 标记相关领域中任何不应使用的 API。

6. 如果该领域存在 MEDIUM 或 HIGH 风险，在继续之前**显示知识缺口警告**：

   ```
   ⚠️  ENGINE KNOWLEDGE GAP WARNING
   Engine: [name + version]
   Domain: [domain]
   Risk Level: HIGH — This version is post-LLM-cutoff.

   Key changes verified from engine-reference docs:
   - [Change 1 relevant to this domain]
   - [Change 2]

   This ADR will be cross-referenced against the engine reference library.
   Proceed with verified information only — do NOT rely solely on training data.
   ```

   如果尚未配置任何引擎，则提示：“尚未配置引擎。请先运行 `/setup-engine`，或者告诉我你正在使用哪个引擎。”

---
