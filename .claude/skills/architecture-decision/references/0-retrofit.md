# /architecture-decision — 改造模式

> 属于 `/architecture-decision` 的一部分。`SKILL.md` 说明了何时读取本文件；它所解析的设置以及其后续标题下的规则在此同样适用。

**如果参数以 `retrofit` 开头，后跟一个文件路径**

（例如 `/architecture-decision retrofit docs/architecture/adr-0001-event-system.md`）：

进入**改造模式**：

1. 完整读取现有的 ADR 文件。此步骤需要读取整个 ADR：按标题分段读取（用 Grep 工具查找：模式 `^#`，内容模式），因为超过 40 KB 的整文件 Read 会被拒绝。
2. 通过扫描标题识别哪些模板章节已存在：
   - `## Status` — **缺失时为 BLOCKING**：没有它，`/story-readiness` 无法检查 ADR 的接受状态
   - `## ADR Dependencies` — 缺失时为 HIGH：依赖排序会失效
   - `## Engine Compatibility` — 缺失时为 HIGH：截止日期后的风险未知。已存在表格但没有 **Layer** 行同样为 HIGH：该 ADR 在任何被读取的地方都算作关键项，因此在 `standard` 级别下其建议性条目会变成阻塞项
   - `## GDD Requirements Addressed` — 缺失时为 MEDIUM：可追溯性丢失
   - `## Date` — 缺失时为 MEDIUM，且也没有 `## Last Verified`：`/create-stories` 会用它给故事打上时间戳，`/dev-story` 会拿它与当前时间比较，因此没有它，故事永远无法判断 ADR 是否发生了变化
3. 向用户展示：
   ```
   ## Retrofit: [ADR title]
   File: [path]

   Sections already present (will not be touched):
   ✓ Status: [current value, or "MISSING — will add"]
   ✓ [section]

   Missing sections to add:
   ✗ Status — BLOCKING (stories cannot validate ADR acceptance without this)
   ✗ ADR Dependencies — HIGH
   ✗ Engine Compatibility — HIGH
   ```
4. 询问：“我可以添加这 [N] 个缺失的章节吗？我不会修改任何现有内容。”
   如果回答否：不写入任何内容，并按名称报告缺失的章节。
5. 如果回答是：
   - 对于 **Status**：询问用户——“这个决策当前的状态是什么？”
     选项：“Proposed”、“Accepted”、“Deprecated”、“Superseded by ADR-XXXX”
     回答 `Accepted`——即一项已经生效的决策——不会按原样写入：写入 `Proposed`，添加其他缺失章节，然后对该 ADR 运行接受模式（见下文）。其依赖检查、确认和故事解除阻塞在此同样适用；它仍然是唯一能设置 `Accepted` 的路径。
   - 对于 **ADR Dependencies**：询问——“这个决策是否依赖任何其他 ADR？它是否启用或阻塞任何其他 ADR 或 epic？”每个字段都接受“None”。
   - 对于 **Engine Compatibility**：读取引擎参考文档（与下文第 1 步相同），并请用户确认领域。然后使用已验证的数据生成表格，包括其 Layer 行。
   - 对于已存在但没有 **Layer** 行的 Engine Compatibility 表格：按 `references/5-generate.md` 中“Always write the Layer row”所述找到该层，并在 **Domain** 下添加该行。它只添加一行，不修改任何内容。
   - 对于 **GDD Requirements Addressed**：询问——“哪些 GDD 系统促成了这个决策？这个 ADR 针对每个 GDD 中的哪项具体需求？”
   - 使用 Edit 工具将每个缺失章节追加到 ADR 文件中。
   - 对于 **Date**（仅当没有 `## Last Verified` 时才计入）：追加 `## Date` 并写入今天的日期——即使它是唯一缺失的章节，也就是 `/dev-story` 把你送到这里的情形——并说明它记录的是改造时间，而不是决策作出的时间。
   - **绝不修改任何现有章节。** 只追加或填充缺失的章节。
6. 建议：“运行 `/architecture-review`，在 ADR 已具备 Status 和 Dependencies 字段后重新验证覆盖情况。”
