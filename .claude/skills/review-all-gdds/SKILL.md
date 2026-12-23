---
name: review-all-gdds
description: "Holistic cross-GDD review — contradictions between systems, dominant strategies, economic imbalance, cognitive overload, pillar drift."
argument-hint: "[focus: full | consistency | design-theory | since-last-review]"
user-invocable: true
allowed-tools: Read, Glob, Grep, Write, Edit, AskUserQuestion, Agent, Bash(bash "*/.claude/skills/review-all-gdds/../../hooks/yaml-helper.sh" resolve_config *), Bash(bash .claude/scripts/review-scope.sh*)
model: opus
---

!`bash "${CLAUDE_SKILL_DIR}/../../hooks/yaml-helper.sh" resolve_config --keys automation,workflow,system_overrides`

# 审查所有 GDD

此技能同时读取所有系统 GDD，并执行两项无法在单个 GDD 内孤立完成的互补审查：

1. **跨 GDD 一致性** —— 文档之间的矛盾、过时引用和归属冲突
2. **游戏设计整体性** —— 只有将所有系统放在一起看才会浮现的问题：主导策略、失衡的经济、认知过载、支柱漂移、相互竞争的游戏进程循环

**这与 `/design-review` 不同**，后者审查单个 GDD 的内部完整性。此技能审查所有 GDD 之间的*关系*。

**何时运行：**
- 在所有 MVP 层级的 GDD 各自获批之后
- 在任何 GDD 于制作中期被大幅修订之后
- 在 `/create-architecture` 开始之前（建立在前后不一致的 GDD 之上的架构会继承这些不一致）

每次 `AskUserQuestion` 调用都遵循 `.claude/docs/automation-modes.md`（协作模式始终询问 · 引导模式仅重大事项询问 · 自主模式记录并继续；`automation_always_ask` 类别始终提示）。

**参数模式：**

**焦点：** `$ARGUMENTS`（留空 = `full`）

- **无参数 / `full`**：同时执行一致性与设计理论两轮检查
- **`consistency`**：仅执行跨 GDD 一致性检查（更快）
- **`design-theory`**：仅执行游戏设计整体性检查
- **`since-last-review`**：仅检查自上次审查报告以来被修改过的 GDD（基于 git）

---

**`workflow`** 按 GDD 生效（依据 `.claude/docs/workflow-modes.md`）：每个 GDD 按其有效层级进行校验——即项目级取值，当 `system_overrides` 块中列出了该系统时，则由该系统的对应行覆盖。在 `full` 下，校验所有 GDD 的全部 8 个章节。在 `standard` 下，校验 5 个必需章节；可选章节（Player Fantasy、Tuning Knobs、条件性 Formulas）仅作为建议性提示呈现。在 `minimal` 下，此技能不适用（没有 GDD）。

## 阶段 1：加载全部内容

**立即阅读 `references/1-load.md` 并遵循它** —— 本阶段的步骤在该文件中，而非此处。如果对话在本阶段被压缩或恢复，请重新阅读它。

### 并行执行

阶段 2（一致性）与阶段 3（设计理论）相互独立——它们读取相同的 GDD 输入，但产出各自的报告。同时将两者作为并行的 `Agent` 代理启动，而不是等阶段 2 完成后再开始阶段 3。在撰写合并报告之前收集两者的结果。

将两者都作为 `game-designer` 子代理启动（`subagent_type: game-designer`）——GDD 一致性与设计理论审查正是其领域。

**启动阶段 2 和阶段 3 的代理时，始终传入：**
- 各阶段所需的已加载 GDD **内容**——**而非文件路径**。粘贴相关章节；子代理拥有自己的上下文窗口，无法重新读取阶段 1 的结果，因此传入路径会迫使其完整重读（并且与下文“不要重读”的规则相矛盾）。只传入该阶段的切片：阶段 2（一致性）需要每个 GDD 的 Dependencies、Detailed Design/Rules、Formulas、Tuning Knobs 和 Acceptance Criteria；阶段 3（设计理论）需要 Player Fantasy、进程/奖励结构以及游戏支柱。
- 完整的实体注册表内容（`design/registry/entities.yaml`），若在阶段 1b 中已加载（粘贴注册表文本，而不仅仅是文件路径）
- 分配给该代理阶段的具体检查清单条目（阶段 2 获得 2a–2f；阶段 3 获得 3a–3g）
- 引擎名称与版本——来自 `project.yaml` 的 `engine.name` 和 `engine.version`，各自独立解析（若其键缺失或为空，则使用 `.claude/docs/technical-preferences.md`）——以及 `docs/engine-reference/[engine]/VERSION.md`

不要依赖子代理重新读取这些文件——它有自己的上下文窗口，除非在 `Agent` 提示中显式传入，否则无法访问阶段 1 的结果。

---

## 阶段 2：跨 GDD 一致性

**立即阅读 `references/2-consistency.md` 并遵循它** —— 本阶段的步骤在该文件中，而非此处。如果对话在本阶段被压缩或恢复，请重新阅读它。

## 阶段 3：游戏设计整体性

**立即阅读 `references/3-design-holism.md` 并遵循它** —— 本阶段的步骤在该文件中，而非此处。如果对话在本阶段被压缩或恢复，请重新阅读它。

## 阶段 4：跨系统场景走查

**立即阅读 `references/4-scenarios.md` 并遵循它** —— 本阶段的步骤在该文件中，而非此处。如果对话在本阶段被压缩或恢复，请重新阅读它。

## 阶段 5：输出审查报告

**立即阅读 `references/5-report.md` 并遵循它** —— 本阶段的步骤在该文件中，而非此处。如果对话在本阶段被压缩或恢复，请重新阅读它。

## 阶段 6：撰写报告并标记 GDD

**立即阅读 `references/6-write.md` 并遵循它** —— 本阶段的步骤在该文件中，而非此处。如果对话在本阶段被压缩或恢复，请重新阅读它。

## 阶段 7：交接

**立即阅读 `references/7-handoff.md` 并遵循它** —— 本阶段的步骤在该文件中，而非此处。如果对话在本阶段被压缩或恢复，请重新阅读它。

## 错误恢复协议

**首先，验证产物。** 如果返回契约指定了某个路径，在将该阶段视为完成之前先检查该路径是否存在——**一个指定了却不在磁盘上的产物就是失败的阶段，无论回复读起来多么流畅。** 代理可能耗尽整个阶段却只返回一段看似合理的开场白而什么都没写，这既不是 BLOCKED，也不是错误，也不属于“未能完成”，因此下方的触发条件永远不会被触发。请指明未满足的契约并恢复它；上下文通常仍然存在。

如果任何已启动的代理返回 BLOCKED、出错或未能完成：**立即将其暴露出来，不要越过它所阻塞的依赖继续推进，并且始终产出一份部分报告**（此处的重试范围 = 更少的 GDD / 单个系统）。完整流程见 `.claude/docs/error-recovery-protocol.md`。

---

## 协作协议

**在 `collaborative` 模式（默认）下。** 关于 `guided` 和 `autonomous` 模式，请参见 `.claude/docs/automation-modes.md`。在 `autonomous` 模式下，PASS/CONCERNS/FAIL 判定仍会被打印并记录——只是跳过结尾的交接组件。

1. **静默读取** —— 在呈现任何内容之前加载所有 GDD
2. **展示全部内容** —— 在请求任何操作之前，呈现完整的一致性与设计理论分析
3. **区分阻塞性与建议性** —— 并非每个问题都需要阻塞架构；要明确哪些会阻塞
4. **不要做设计决策** —— 标记矛盾与选项，但绝不单方面决定哪个 GDD 是“正确的”
5. **写入前先询问** —— 在撰写报告或更新系统索引之前先确认
6. **要具体** —— 每个问题都必须引用所涉及的确切 GDD、章节和文本；不要含糊的警告
