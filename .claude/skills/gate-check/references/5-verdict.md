# /gate-check — 第 5 节和第 5a 节：判定与验证链

> 属于 `/gate-check` 的一部分。`SKILL.md` 说明了何时阅读本文件；它所解析的设置以及其后续标题下的规则在此仍然适用。

## 5. 输出判定

**本文件内容：**

- 5. 输出判定：报告、`NOT ASSESSED`、判定优先级
- 5a. 验证链：步骤 1-4

```
## Gate Check: [Current Phase] → [Target Phase]

**Date**: [date]
**Checked by**: gate-check skill

### Required Artifacts: [X/Y present]
- [x] design/gdd/game-concept.md (design/game-brief.md at `minimal`) — exists, 2.4KB
- [ ] docs/architecture/ — MISSING (no ADRs found)
- [x] production/sprints/ — exists, 1 sprint plan

### Quality Checks: [X/Y passing]
- [x] GDD has 8/8 required sections
- [ ] Tests — FAILED (3 failures in tests/unit/)
- [?] Core loop playtested — MANUAL CHECK NEEDED

### Blockers
1. **No Architecture Decision Records** — Run `/architecture-decision` to create one
   covering core system architecture before entering production.
2. **3 test failures** — Fix failing tests in tests/unit/ before advancing.

### Recommendations
- [Priority actions to resolve blockers]
- [Optional improvements that aren't blocking]

### Verdict: [PASS / NOT ASSESSED / CONCERNS / FAIL]
- **PASS**: All required artifacts present, all quality checks passing
- **CONCERNS**: Minor gaps exist but can be addressed during the next stage —
  the stage advances only if the user explicitly accepts them (Section 6)
- **FAIL**: Critical blockers must be resolved before advancing
- **NOT ASSESSED**: One or more required checks could not be run at all — name
  which, and why, in the Blockers section

### Accepted Risks (only when the user advanced on CONCERNS)
- [each concern, as listed above] — accepted by the user, [date]
```

**`NOT ASSESSED` — 当关卡无法检查时。** 排序：它**高于 PASS**（一个无法检查其部分范围的关卡，并未确立该阶段已就绪），且**低于 CONCERNS 和 FAIL**（已知的阻塞项比未知项更具可操作性，将其排在访问问题之后会把它埋没）。它不是更温和的 FAIL：“我检查了并发现了阻塞项”和“我无法检查”需要不同的修复方式——一个需要完成工作，另一个需要产出输入或使其可读。

**判定优先级——第一条匹配的规则胜出**，按以下顺序评估：**FAIL**，然后是 **CONCERNS**，然后是 **NOT ASSESSED**，然后是 **PASS**。一个同时存在真实阻塞项和无法评估检查的关卡是 FAIL：阻塞项才是可操作的发现。带有无法评估检查的 CONCERNS 判定仍须在 Blockers 下将该检查列为 NOT ASSESSED 并说明原因：正是它阻止了阶段推进（第 6 节），因此读者必须在关注项旁边看到它。

在以下任一情况发生时发出该判定：

- **必需产物存在但无法评估**——为空、不可读，或仍完全是 `[TO BE CONFIGURED]` / 模板占位符。存在但为空是最像“存在”的情况。
- **质量检查的输入不包含任何实测数据**。第 3 节将性能预算与“`tests/performance/` 中的性能分析数据或最近的 `/perf-profile` 输出”进行比较——而 `/perf-profile` 的报告模板预填了 `[16.67ms]` 作为预算，因此它可以在零性能分析数据的情况下渲染出“>99% 余量”。占位数字不是测量值：没人设定的预算不是被满足的预算。数据缺失已经会触发提示（第 4 节提供运行 `/perf-profile` 的选项）；这里涵盖的是*存在但空洞*的数据，即看起来像测量值的情况。
- **层级要求的测试检查无法执行**——未配置测试运行器，或运行器已配置但启动失败。第 3 节“如果配置了测试运行器”才运行测试套件，而未配置的运行器不会产生任何失败，因此测试检查对判定毫无贡献，关卡仍可能达到 PASS。与此同时，`testing.strict.logic` 和 `.integration` 都默认为 `true`，因此项目自身的配置将这些关卡称为 BLOCKING。一个从未运行的阻塞性关卡正是该判定所要指名的未知项。补救措施已列在第 8 节的后续操作下（`/test-setup`）；这里说明的是判定对此的处理。

  > **将此限定于要求测试的层级。** 在 `qa.level: minimal` 下完全不适用任何测试关卡（见上方配置块），因此那里缺少运行器是配置的姿态，而非漏洞——触发该条件会使每个 `minimal` 关卡永久处于 NOT ASSESSED 并阻止阶段推进，这与下方导演触发条件所警告的过度宽泛解读相同。仅在解析后的层级确实要求测试检查时才触发。
- **用户从未解决的 `MANUAL CHECK NEEDED` 项**。第 4 节已经拒绝对无法验证的项假定 PASS 并如此标记，未解决的项会落在这里，绝不会出现在 PASS、CONCERNS 或 FAIL 中。
- **解析后的层级本应生成的导演**未返回——它出错、未产生判定或被中断。

  > **将此严格限定，不要将其解读为“运行的导演少于四个”。** 第 4b 节*按设计*缩小了面板——`minimal` 下 1 个导演，`standard` 下 2 个，`full` 下 4 个，`solo` 下没有——这种缩小是有意且已宣布的缩减，而非评估失败。宽泛解读会使每个 `minimal`、`standard` 和 `solo` 关卡永久处于 NOT ASSESSED，这意味着判定永远不可能是 PASS，第 6 节也永远无法推进 `project.stage`。**这会破坏大多数项目的阶段推进，**因为这些是常见的层级。该触发条件仅在层级*确实*要求的导演未能返回时触发——是你预期面板中的漏洞，绝不是你刻意选择的面板。
- 被引用的上游判定本身是 `NOT ASSESSED`——它会向上传播，而不是解析为通过。

绝不要通过假定宽松解读来解决未知项。如果检查无法运行，这一事实本身就是发现。

---

## 5a. 验证链

在第 5 阶段起草判定后，在最终确定之前对其进行质疑。

**步骤 1 — 生成 5 个质疑问题**，旨在推翻该判定：

> **工具操作要求**：以下 5 个质疑问题中至少有 2 个必须通过重新阅读特定文件（Read 工具）或重新运行特定检查（Grep 工具）来回答——不能仅靠反思。用 [TOOL ACTION] 标记这些，以表明使用了工具。

对于 **PASS** 草稿：
- “哪些质量检查是我通过实际阅读文件验证的，哪些是推断其通过的？”
- “是否有我未经用户确认就标记为 PASS 的 MANUAL CHECK NEEDED 项？[TOOL ACTION] 重新扫描清单中任何 [?] 或 MANUAL CHECK 项。”
- “我是否确认了所有列出的产物都有真实内容，而不仅仅是空标题？[TOOL ACTION] 重新阅读文件并检查其是否包含非占位符内容。”
- “我视为次要而忽略的任何阻塞项，是否实际上会阻止该阶段成功？”
- “我最不确信的是哪一项检查，为什么？”

对于 **CONCERNS** 草稿：
- “鉴于项目当前状态，所列的任何 CONCERN 是否可能升级为阻塞项？”
- “该关注项能否在下一阶段内解决，还是会随时间累积？”
- “我是否为了回避更严厉的判定而将任何 FAIL 条件软化为 CONCERN？”
- “是否有我未检查的产物可能揭示额外的阻塞项？”
- “即使每个 CONCERNS 单独来看都很轻微，它们合在一起是否构成阻塞性问题？”

对于 **FAIL** 草稿：
- “我是否准确区分了硬性阻塞项与强烈建议？”
- “是否有任何 PASS 项我过于宽容？”
- “我是否遗漏了用户应当知道的任何额外阻塞项？”
- “我能否提供一条通往 PASS 的最小路径——必须改变的具体 3 件事？”
- “该失败条件是可解决的，还是表明存在更深层的设计问题？”

**步骤 2 — 独立回答每个问题。**
不要引用草稿判定文本——重新检查特定文件或询问用户。

**步骤 3 — 如有需要则修订：**
- 如果任何回答揭示了遗漏的阻塞项 → 升级判定（PASS→CONCERNS 或 CONCERNS→FAIL）
- 如果任何回答揭示某项检查是**无法运行**而非运行并通过 → PASS→NOT ASSESSED。上述前两个 PASS 草稿问题（“通过实际阅读文件验证，还是推断”、“我标记为 PASS 的 MANUAL CHECK NEEDED 项”）正是为了发现这一点，对其中任何一个回答“是”都会将判定移到这里
- 如果任何回答揭示了被夸大的阻塞项 → 仅在引用具体证据时才降级
- 绝不要通过重新推理缺失的输入来将 NOT ASSESSED 降级为 PASS。只有获得该输入才能清除它
- 如果回答一致 → 确认判定不变

**步骤 4 — 在最终报告输出中注明验证情况：**
`Chain-of-Verification: [N] questions checked — verdict [unchanged | revised from X to Y]`

---
