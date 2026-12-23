# /adopt — 阶段 4：构建迁移计划

> 属于 `/adopt` 的一部分。`SKILL.md` 说明了何时读取此文件；它解析出的设置以及其后续标题下的规则在此仍然适用。

## 阶段 4：构建迁移计划

编写一份带编号、有序的行动计划。排序规则：
1. BLOCKING 缺口优先（必须在任何流水线技能可靠运行之前修复）
2. HIGH 缺口其次，基础设施先于 GDD/ADR 内容（引导过程需要正确的格式）
3. MEDIUM 缺口的顺序：GDD 缺口先于 ADR 缺口，ADR 缺口先于故事缺口（故事依赖于 GDD 和 ADR）
4. LOW 缺口最后

对于每个缺口，生成一条计划条目，包含：
- 清晰的问题陈述（一句话，不使用术语）
- 如果某个技能可以处理，给出修复它的确切命令
- 如果需要直接编辑，给出手动步骤
- 时间估算（粗略：5 分钟 / 30 分钟 / 1 个会话）
- 用于跟踪的复选框 `- [ ]`

**特殊情况 — systems-index 括号中的状态值：**
如果存在，这始终是第一项。展示需要更改的确切值以及确切的替换文本。在编写计划之前，主动提出立即修复此问题。

**特殊情况 — ADR 缺少 Status 字段：**
对于每个受影响的 ADR，修复方法是：
`/architecture-decision retrofit docs/architecture/adr-[NNNN]-[slug].md`
将每个 ADR 列为单独的可勾选条目。

**特殊情况 — GDD 缺少章节：**
对于每个受影响的 GDD，列出缺少哪些章节以及修复方法：
`/design-system retrofit design/gdd/[filename].md`

**基础设施引导顺序** — 始终按此顺序呈现：
1. 先修复 ADR 格式（注册表依赖于读取 ADR 的 Status 字段）
2. 运行 `/architecture-review` → 引导生成 `tr-registry.yaml`
3. 运行 `/create-control-manifest` → 创建带版本戳的清单
4. 运行 `/sprint-plan update` → 创建 `sprint-status.yaml`
5. 运行 `/gate-check [phase]`（进入项目所处阶段的关卡；在 Concept 阶段没有关卡——Concept 是默认阶段，无需运行任何内容）→ 权威地写入 `project.yaml` 中的 `project.stage`（以及旧版 `stage.txt`）

**在 `workflow: minimal` 下，计划不规定上述任何顺序。** 这些都不在 minimal 路径上：不期望有 ADR，brief 的构建顺序就是计划（没有 `/sprint-plan`），并且那里没有任何内容运行 `/gate-check`。计划的第 3 步用一行说明这一点，并改为指出该路径的下一步——如果没有故事则运行 `/create-stories`，否则运行 `/dev-story`。

**现有故事** — 明确注明：
> “现有故事可继续与所有模板技能配合使用——当字段缺失时，所有新的格式检查都会自动通过。在重新生成之前，它们不会受益于 TR-ID 过期跟踪或清单版本检查。这是有意为之：不要重新生成已经在进行中的故事。”

---
