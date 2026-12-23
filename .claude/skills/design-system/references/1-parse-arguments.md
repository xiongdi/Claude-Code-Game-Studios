# /design-system — 阶段 1：解析参数并验证

> 属于 `/design-system` 的一部分。`SKILL.md` 说明了何时读取本文件；它解析出的设置以及其后续标题下的规则在此仍然适用。

## 1. 解析参数并验证

**本文件内容：**

- `docs.density`
- 未给出系统名称：由系统索引挑选下一个
- 检测改造模式
- 本系统的 `workflow`，以及每个层级都必须有的 `## Summary`

本技能自行运行其唯一的关卡 CD-GDD-ALIGN（步骤 5a-bis），不启动任何主管，并读取 `.claude/docs/director-gates/cd-gdd-align.md` 作为其检查清单。


每次 `AskUserQuestion` 调用都遵循 `.claude/docs/automation-modes.md`
（协作模式始终询问 · 引导模式仅询问重大事项 · 自主模式记录并继续；
`automation_always_ask` 类别始终提示）。

**`docs.density`** — 它控制每个小节的*深度*，而 `workflow` 控制存在哪些小节。`modes.rigor` 同时设置两者；显式设置 `docs.density` 可单独调整深度：`terse`（默认，通过 `rigor: minimal`）= 要点列表，每节 2–5 行，跳过理由说明和前言；`balanced` = 带少量理由说明的段落（`rigor: standard`）；`thorough` = 完整散文，包含理由说明、示例和所考虑的备选方案。将其应用于你撰写的每个小节。强制结构（Formulas 变量表、Given-When-Then 验收标准）在任何密度下都是正确性要求——`terse` 会精简周围的散文，但绝不会精简所要求的结构本身。

系统名称或改造路径是**必需的**。如果缺失：

1. 检查 `design/gdd/systems-index.md` 是否存在。
2. 如果存在：读取它，找到状态为 "Not Started" 或同等状态且优先级最高的系统，并使用 `AskUserQuestion`：
   - 提示："你设计顺序中的下一个系统是 **[system-name]**（[priority] | [layer]）。开始设计它吗？"
   - 选项：`[A] 是 — 设计 [system-name]` / `[B] 选择其他系统` / `[C] 在此停止`
   - 如果选 [A]：以该系统名称继续。如果选 [B]：询问要设计哪个系统（纯文本）。如果选 [C]：退出。
3. 如果不存在系统索引，则以如下内容失败：
   > "用法：`/design-system <system-name>` — 例如 `/design-system movement`
   > 或者要填补现有 GDD 中的空缺：`/design-system retrofit design/gdd/[system-name].md`
   > 未找到系统索引。请先运行 `/map-systems` 来梳理你的系统并获取设计顺序。"

**检测改造模式：**
如果参数以 `retrofit` 开头，或者参数是 `design/gdd/` 中现有 `.md` 文件的文件路径，则进入**改造模式**：

1. 读取现有的 GDD 文件。按小节读取：使用 Grep 工具（模式 `^#`，内容模式）找到标题，并用 offset 和 limit 读取这些范围。
2. 确定 8 个**可能**的小节中哪些已存在（扫描小节标题）：Overview、Player Fantasy、Detailed Design/Rules、Formulas、Edge Cases、Dependencies、Tuning Knobs、Acceptance Criteria。
   **其中哪些是*必需*的取决于生效层级**（§1）——在 `standard` 下只有 5 个是必需的，另外数学类别还需要 Formulas，而 Player Fantasy 和 Tuning Knobs 是**按设计跳过**的。仅当层级要求时，才将缺失的小节报告为缺口；否则将其列为可添加。在此处把全部 8 个都称为必需，会在每个 `standard` 项目上把两个按设计缺席的小节报告为缺口。
3. 确定哪些小节仅包含占位文本（`[To be designed]` 或同等内容——空白、单行或明显不完整）。
4. 在做任何事之前先向用户呈现：
   ```
   ## Retrofit: [System Name]
   File: design/gdd/[filename].md

   Sections already written (will not be touched):
   ✓ [section name]
   ✓ [section name]

   Missing or incomplete sections (will be authored):
   ✗ [section name] — missing
   ✗ [section name] — placeholder only
   ```
5. 询问："要我填补这 [N] 个缺失的小节吗？我不会修改任何现有内容。"
6. 如果是：照常进入**阶段 2（收集上下文）**，但在**阶段 3** 跳过创建骨架（文件已存在），并在**阶段 4** 跳过已经完整的小节。仅对缺失/不完整的小节运行小节循环。
7. **绝不覆盖现有小节内容。** 使用 Edit 工具仅替换 `[To be designed]` 占位符或空的小节正文。

如果不在改造模式，则将系统名称规范化为 kebab-case 以用于文件名（例如，"combat system" 变为 `combat-system`）。

本系统的 **`workflow`**（依据 `.claude/docs/workflow-modes.md`）——如果该块列出了本系统的 `system_overrides` 行，则使用它，否则使用项目值。

解析出的层级决定了哪些 GDD 小节是**必需的**（在 §4 中应用）。
**`## Summary` 在每个层级都是必需的，且不属于这 8 个之一**——§5-pre 无条件撰写它（*"这在每个层级都会运行"*）。下面的各层级列表不会重复它，而仅对照层级列表检查的 GDD 会在没有 Summary 的情况下通过，而 Summary 正是 `/review-all-gdds` 和分层加载读取器所依赖的那一节。请将下面每个列表都读作"`## Summary`，外加："。
- `full` — 全部 8 个小节
- `standard` — Overview、Detailed Design、Edge Cases、Dependencies、Acceptance Criteria（5 个必需）；**Formulas 为条件必需**——当系统**定义了数值规则**时必需：速率、曲线、阈值、成本、伤害、掉落权重，或任何平衡调整会调校的值。仅当系统未定义此类值时可选。**`systems-index.md` 中的 `Category` 只是提示，不是判断标准**——`Gameplay`、`Economy` 和 `Progression` 系统几乎总是符合条件，而定义了数值规则的 `Core`、`UI` 或 `Persistence` 系统也符合条件。如果 Detailed Design 陈述了一个不是引擎常量的数量，则 Formulas 是必需的。**Player Fantasy 和 Tuning Knobs 跳过**，除非 `workflow_overrides` 强制要求它们（`tuning_knobs: true` 强制要求 Tuning Knobs）

  > **不要以类别标记作为此判断的门槛。** 诸如"类别是 combat / economy / progression / AI"这样的测试匹配的是 `/map-systems` 不会写入的标记——`templates/systems-index.md` 将类别定义为 `Core · Gameplay · Progression · Economy · Persistence · UI · Audio · Narrative · Meta`，并将**combat 和 AI 列为 `Gameplay` 下的示例系统**。一个完全按模板指示分类的 combat 系统不会匹配这四个中的任何一个，而 Formulas 就会从最可能需要它的系统上被丢弃。
- `minimal` — 不要求 GDD（游戏简报取代它）。如果在 minimal 下自愿调用，则恰好撰写 5 个标准小节（Overview、Detailed Design、Edge Cases、Dependencies、Acceptance Criteria）——条件性 Formulas 规则在 minimal 下**不**重新适用——并告知用户 GDD 在此工作流层级是可选的。

改造模式不受影响——无论层级如何，它都会填补任何缺失的小节。

---
