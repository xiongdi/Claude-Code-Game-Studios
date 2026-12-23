# /gate-check — 第 6 节：PASS 时更新阶段

> 属于 `/gate-check` 的一部分。`SKILL.md` 说明了何时阅读本文件；它所解析的设置以及其后续标题下的规则在此仍然适用。

## 6. 在 PASS 时更新阶段

当判定结果为 **PASS** 且用户确认希望推进时，将新阶段同时写入 `project.yaml` 和旧版 `production/stage.txt`。

**在 CONCERNS 情况下，用户可以覆盖——但必须明确。** 默认不要主动提供阶段写入。如果用户要求无论如何都推进，请列出每一项顾虑并询问：“门禁返回了 CONCERNS。接受这些风险——[列表]——我可以将 `project.yaml` 中的 `project.stage` 更新为 '[stage]'（以及旧版 `production/stage.txt`）吗？”只有在得到明确的“是”之后，才在门禁报告中添加 `### Accepted Risks` 部分（每项顾虑、由用户接受、附上日期），并按如下方式写入阶段。**FAIL 永远不会被覆盖为阶段变更，NOT ASSESSED 也一样**——必须先修复阻塞项，或补齐缺失的输入，然后重新运行门禁。这一点在 CONCERNS 判定内部同样成立：在判定结果中 CONCERNS 优先于 NOT ASSESSED，但只要有任何必需检查处于 NOT ASSESSED 状态，就不会提供覆盖选项。请指出每一项此类检查以及怎样才能让它运行。

### 6.1 写入阶段

在得到“是”之后，用一条命令写入两个阶段文件（两词阶段名需加引号）：

```bash
bash .claude/scripts/set-stage.sh "<new-stage>"
```

它会设置 `project.yaml` 中的 `project.stage`：编辑 `stage:` 行；当没有 `project:` 块时，在 `framework:` 之后添加一个 `project:` 块；当不存在 `project.yaml` 时，从最小模板创建该文件。它会保留注释、其他键和行尾符。它还会写入旧版 `production/stage.txt`，以便尚未迁移的钩子仍能工作，然后回读这两个文件。它从不预置 `modes.review_mode`：该值由 `modes.rigor` 提供，而显式值会无论项目的 rigor 如何都固定审查模式。

### 6.2 验证两次写入

显示其 `stage_yaml` 和 `stage_txt` 行。退出码 0 表示两个文件都保存了新阶段。退出码 4 表示写入后两者不一致：向用户报告该差异并停止，因为分裂的阶段指示会破坏未来的自动检测。退出码 5 表示 `project.yaml` 的布局是脚本不会编辑的（`project:` 为单行值）：没有写入任何内容，因此请说明这一点，并在用户同意后编辑 `project.yaml`。任何其他非零退出码：报告消息并停止。

**写入前始终询问**：“门禁已通过。我可以将 `project.yaml` 中的 `project.stage` 更新为 'Production'（以及旧版 `production/stage.txt`）吗？”——在已接受的 CONCERNS 覆盖情况下，上述明确的“是”就是这次询问。

### 6.3 Rigor 适配检查（建议性——绝不影响判定结果）

在确认阶段推进后，应用 `.claude/docs/settings-guidance.md § 4` 中的提升触发条件：如果新阶段是 **Production**（或更晚）而解析出的 `modes.workflow` 为 `minimal`（即上文配置块中的 `rigor: minimal` 姿态），则添加一行：

> “你正以 `rigor: minimal` 进入 [stage]——这种规模的大多数项目都使用 `standard`。是否用 `/project-settings modes.rigor=standard` 重新考虑？”

**仅提供一次**，就在此门禁处。引导至 `/project-settings`——绝不要自行更改该设置。

---
