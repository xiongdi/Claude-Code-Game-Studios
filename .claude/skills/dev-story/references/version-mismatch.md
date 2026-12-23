# 阶段 2：故事编写完成后 ADR 或清单发生变更时

仅在阶段 2 发现版本不匹配时阅读。

## ADR

ADR 的 `version`（来自 `adr-status.sh`：取其 Last Verified 日期，否则取其 Date，否则为 `unversioned`）与故事的 `ADR Version` 不同，或者 ADR 为 `unversioned` 而故事指定了日期。其决策可能已经改变。

询问：“故事是针对 ADR v[故事日期] 编写的。ADR 现在是 v[当前版本]。你希望如何继续？”选项：

- **重新阅读已变更的 ADR 并刷新故事（推荐）。** 使用 `bash .claude/scripts/md-section.sh extract <adr> "Decision"` 阅读 ADR 的 Decision、Engine Compatibility 和 ADR Dependencies 部分，另外两个部分用同样的方式读取。然后编辑故事：`ADR Version` 变为 ADR 的 `version`（绝不要用今天的日期，否则下次运行又会不匹配），并且 ADR Decision Summary 和 `## Implementation Notes` 替换为你读到的指导内容。程序员的简报携带新的指导内容，绝不携带旧的摘要。
- **按故事的摘要实现——我接受这种偏差。** 简报携带该摘要，并告知 agent 它早于当前的 ADR。在 Deviations 下注明这一点。
- **停止——我想先审阅 ADR。** 不运行任何 agent。

## 控制清单

故事的 `Manifest Version` 与清单的版本不同。可能有新规则适用。

询问：“故事是针对清单 v[故事日期] 编写的。当前清单是 v[当前版本]。你希望如何继续？”选项：

- **更新故事的清单版本并使用当前规则（推荐）。** 将故事的 `Manifest Version` 设为当前日期，然后阅读该层的规则用于简报。
- **使用旧规则——我接受风险。** 将 `Manifest Version` 设为当前日期，并在故事头部添加 `Manifest-Note: Proceeded with old manifest rules on [date] — non-compliance risk accepted.`。在 Deviations 下注明这一点；`/story-done` 会将该注记带入其偏差记录中。
- **停止——我想先审阅清单。** 不运行任何 agent。

每个选项都指明了它将做出的故事编辑，因此选择它即是确认。
