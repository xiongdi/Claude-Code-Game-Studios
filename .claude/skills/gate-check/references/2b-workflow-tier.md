# /gate-check — 第 2b 节：工作流层级调整

> 属于 `/gate-check` 的一部分。`SKILL.md` 规定了何时读取本文件；它解析出的设置以及其后续标题下的规则在此仍然适用。

## 2b. 工作流层级调整

**本文件内容：**

- 如何应用门禁文件的层级削减
- `qa.level` 与测试项；冒烟检查是底线
- 没有剩余必需产物的门禁为 NOT ASSESSED，但有一个例外
- `performance.enforce`
- 按系统的覆盖（`workflow_overrides.system_overrides`），以及叠加式覆盖

每个门禁文件都带有自己的层级削减（见第 2 节）。以下两条规则适用于所有门禁文件：

> **如何应用：** 运行已加载门禁的检查清单，然后针对第 1 节解析出的层级应用该文件的层级削减。**drop** = 在该层级不检查；**→ recommended** = 缺失时表现为 CONCERNS，绝不会是 Blocker；未点名的项保持其基线状态。削减只会*放宽*要求——唯一会增加要求的是 `workflow_overrides`（见下文）。
>
> **`qa.level`（第 1 节）会独立于层级进一步放宽测试项：** 在 `qa.level: minimal` 时，测试证据 / 单元测试项在每个工作流层级都变为非必需（因此即使是 `workflow: full` 也不要求它们）；此时第 3 节的 `testing.strict` 检查成为空操作。
>
> **它放宽的是测试，不是外观。** 只要门禁文件要求故事证据，UI 故事保留的截图，以及 Visual/Feel 故事的截图加负责人签核，在每个 `qa.level` 下都是必需的（`.claude/docs/coding-standards.md`：在 `minimal` 下测试被豁免，外观不被豁免）。
>
> **冒烟检查被排除在该放宽之外，并且是底线。** `qa.level` 放宽的是*每个故事的测试证据*；冒烟检查是**构建健康**，不是故事证据，而 `.claude/docs/coding-standards.md` 正是基于这一点将两者区分开来（"`/smoke-check` 是构建健康门禁，不是每个故事的证据门禁……这一分歧是有意为之"）。因此，要求冒烟报告的门禁文件在每个 `qa.level` 下都继续要求它。
>
> 如果没有这一排除，Production → Polish 门禁在 `rigor: minimal` 下将**没有任何必需产物**，并且从构造上就无法因产物而失败：`minimal` 将门禁削减到只剩冒烟检查，`qa.level` 随后又会把冒烟检查也去掉，而一个 `modes.rigor` 设置会同时触发两者。

> **没有剩余必需产物的门禁必须说明这一点，且不得返回 PASS。** 在应用层级削减和 `qa.level` 放宽之后，统计还剩多少必需项。如果计数为零，则报告 **NOT ASSESSED**，并同时点名两个削减因素和该门禁——*"Production → Polish 在 `workflow: minimal` + `qa.level: minimal` 下没有剩余必需产物；该门禁未验证任何内容"*——而不是给出一个因无物可查而获得的 PASS。根据 `.claude/rules/skill-authoring.md` 的义务 1，一次无法评估其范围的运行并未确立该范围是好的，而义务 3 要求这种空无必须在输出中可见，而不是只能从静默的绿色中推断出来。
>
> **唯一的例外：其层级参考文件在本层级标记为"不适用"的门禁**（Systems Design → Technical Setup 在 `workflow: minimal` 下）。这不是一个无物可查的门禁，而是该层级不存在的一个转换：它以该文件的说明 PASS，并在报告中打印该说明。导演面板不会为它运行——注明"Director Panel skipped — gate not applicable at `workflow: [tier]`"——而第 6 节的阶段写入仍会先询问。
>
> **`performance.enforce` 同样独立于层级，层级削减绝不会抑制它。** 第 3 节的性能检查在每个工作流层级都会运行，而 `block` 会在每个工作流层级将违规变为 Blocker。**不要**把门禁文件中的*"其余全部 drop"*理解为将其 drop：`off` 是唯一让预算变为信息性的设置，而这是用户在同一键上做出的有意选择。
>
> 这在 `rigor: minimal` 项目上最为重要：Polish 门禁的 `minimal` 削减会去掉其底线之外的一切，而"Performance is within budget"正位于被去掉的剩余部分中。无论如何都要运行该检查。

### 按系统的覆盖（`workflow_overrides.system_overrides`）

独立于上述项目级层级，并且**仅**应用于验证 MVP GDD 的门禁（Systems Design → Technical Setup，以及 Pre-Production → Production 处的 GDD 完整性检查）。对每个系统，解析其有效层级：

1. 如果该块的 `system_overrides` 列出了 `<system>` → 使用该层级
2. 否则使用项目级 `workflow`

**在应用其中任何一个之前，反向检查该块：每个 KEY 是否都匹配一个系统？** `<system>` 是 GDD 文件名主干（`.claude/docs/workflow-modes.md`），因此对于 `system_overrides` 中的每个键，查找 `design/gdd/<key>.md`。任何没有匹配主干的键都应被报告，点名该键并列出确实存在的主干：

> `system_overrides key 'no-such-system' matches no GDD in design/gdd/. Available stems: combat, inventory, forge-heat-system. This override is doing nothing.`

将其作为 **CONCERNS** 级别的发现呈现，而不是 Blocker——项目仍然可以通过门禁，但用户以为生效而实际并未生效的覆盖，正是文档化的逃生通道悄无声息失效的方式。

这是 `.claude/docs/workflow-modes.md` 中的规则：不匹配任何系统的键是错误，而不是空操作。故事技能只按系统 → 覆盖的方向解析，因此孤立键对它们不可见；而解析整个块的 `/gate-check` 正是捕获它的地方。

按每个 GDD 自身的有效层级的章节数来验证它：

- 固定为**高于**项目层级的系统（例如在 `standard` 项目上设置 `system_overrides.combat: full`）会**阻止门禁**，直到该系统的 GDD 达到更高的标准（combat → 全部 8 个章节）。这是按系统设置使门禁比项目层级*更严格*的唯一情况。
- 固定为**较低**层级的系统（例如 `inventory: minimal`）只放宽该系统——其 GDD 按较低层级检查；其他所有系统保持在项目层级。固定为 **`minimal` 的系统完全不施加 GDD 章节要求**（`minimal` = "游戏简报取代 GDD"——`.claude/docs/workflow-modes.md`）：它绝不会因 GDD 缺失或不完整而阻止门禁。不要为它发明一个"仅验收标准"的底线——并不存在这样的底线。

> **叠加式覆盖（唯一会使门禁更严格的东西）。**
> - `workflow_overrides.art_bible_strict: true` 在 Technical Setup → Pre-Production 和 Pre-Production → Production 门禁处强制要求完整的（9 章节）美术圣经，无论层级如何，也无论是否存在视觉资产故事。
> - `workflow_overrides.edge_cases: true` 和 `workflow_overrides.tuning_knobs: true` 在验证 GDD 完整性时强制要求这些 GDD 章节，叠加在已解析的层级之上（例如在 `standard` 下，`tuning_knobs: true` 使原本可选的 Tuning Knobs 章节变为阻断项）。这些绝不会放宽——`false` 值是默认 / 空操作，绝不是去掉层级已要求章节的方式。

---
