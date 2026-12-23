# /architecture-decision — 接受模式

> 属于 `/architecture-decision` 的一部分。`SKILL.md` 说明了何时读取本文件；它所解析的设置以及其后续标题下的规则在此仍然适用。

**如果参数以 `accept` 开头，后跟一个 ADR id**

（例如 `/architecture-decision accept ADR-0005`）：

进入**接受模式**。这是框架中*唯一*将 ADR 从 `Proposed` 移至 `Accepted` 的路径。编写流程始终产出 `Proposed`（步骤 5），而 `/create-control-manifest`、`/create-epics`、`/create-stories` 和 `/gate-check` 都要求 `Accepted` —— 因此如果没有此模式，ADR 将进入一个永远无法离开的状态。

1. **将 id 解析为文件，然后读取它。** 针对给定的编号，用 Glob 匹配 `docs/architecture/adr-NNNN-*.md`。如果**没有**文件匹配，或**多于一个**文件匹配，停下来并说明是哪种情况 —— 不要自行挑选一个。如果该文件没有 `## Status` 部分，停下来并说明；缺少 Status 正是 retrofit 模式要处理的情况。
2. **检查当前状态。** 如果它已经是 `Accepted`，说明这一点并停止。如果它是 `Deprecated` 或 `Superseded`，拒绝：恢复一个已被取代的决策应当新建一个 ADR，而不是编辑状态。
3. **先检查其依赖项。** 读取 `## ADR Dependencies`。

   **如果该部分缺失、为空，或内容为 `UNKNOWN`，不要将其解读为“没有依赖项”——拒绝并说明是哪种情况：**
   > “ADR-0005 的依赖部分[缺失 / 为 UNKNOWN]，因此我无法判断这个决策建立在什么之上。空的依赖列表和未经检查的依赖列表在这里看起来完全相同，而其中只有一种是可安全接受的。运行 `/architecture-decision retrofit <path>` 来确立它。”

   依赖检查读取一个默认为空的字段，正是本关卡要防止的“空洞通过”形态 —— 该检查将什么也不检查却报告一切正常。

   如果它依赖于任何本身不是 `Accepted` 的 ADR，**拒绝并指出它们**：
   > “ADR-0005 依赖于 ADR-0002，后者仍为 Proposed。请先接受 ADR-0002 —— 一个建立在未被接受的决策之上的已接受决策不是决策，而是换了个标签的推迟。”
   这与 `/architecture-review` 已经标记的依赖规则相同；在这里它是被强制执行，而不是仅仅被报告。
4. **始终与用户确认。** 根据 `CONTRACT.md`，接受权限属于**用户，或在用户明确确认下的 `technical-director` —— 没有其他 agent，也绝不是本 skill 自行决定。** 使用 `AskUserQuestion`：
   - 提示：“接受 ADR-NNNN — [标题]？这正是解除依赖它的故事和史诗阻塞的关键。”
   - 选项：`[A] 是 — 接受它` / `[B] 暂不 — 保持 Proposed`
   **无论 `modes.automation` 如何设置，包括 `autonomous`，此提示都会触发。**
   接受是整个架构流水线所把关的决策；它不是可以推断出来的步骤。
5. **在步骤 4 的提示之前，找出这将解除阻塞的故事。** 用 Grep 在每个故事中搜索 Blocked Status 行 ——
   `Grep pattern="Status\**:\**\s*Blocked" path="production/epics" glob="**/story-*.md" output_mode="files_with_matches"`，
   它会匹配 `> **Status**: Blocked`（`/create-stories` 写入的形式）、`**Status:** Blocked` 和 `Status: Blocked` —— 并保留那些将本 ADR 的 id 列为被阻塞原因的文件。这种配对正是“因本 ADR 而阻塞”的含义 —— 因无关原因被阻塞的故事不会提到它。排除那些仅将本 ADR 作为后继指向对象提及的故事（`point the story at ADR-NNNN`，即 `Deprecated` 或 `Superseded` ADR 的注释）：它仍受旧 ADR 管辖，接受后继 ADR 并不会重新指向它。
   > **故事只存在于 `production/epics/` 下。** 不存在扁平的顶层 stories 目录，也没有任何 skill 会创建它 —— 绝不要写入或匹配 `production/epics/` 之外的路径。`/dev-story` 是*按文件路径*匹配条目的，因此记录在任何其他路径下的故事会静默匹配失败，永远不会被拾取。

   将数量填入步骤 4 的提示中，使其显示*“3 个故事变为 Ready”*，而不是泛泛的声明：**用户被要求授权一个效果，就应当看到该效果。** 如果没有匹配项，就说“没有故事在等待这个”—— 这是有用的信息，而不是可以省略的空结果。
6. 确认后，用 `Edit` 将 `## Status` 行改为 `Accepted`。保留现有的 `## Date` 不变：它记录 ADR 的编写时间，而 `/create-stories` 会用该日期（或 `## Last Verified`）给故事打时间戳，因此在接受时重写它会使所有针对 Proposed ADR 起草的故事在 `/dev-story` 看来都已过时。**如果该部分缺失，则用今天的日期添加它** —— retrofit 模式已经负责这种形态，接受流程不应因早于该字段的模板而失败。
7. 然后将步骤 5 中找到的每个故事从 `Blocked` 改为 `Ready`。解除阻塞是接受的后果，绝不是编写的后果 —— 见下方步骤 6 的注释。
8. 报告发生了什么变化：该 ADR（以及其 `## Date`，如果添加了的话），以及每个变为 Ready 的故事。
