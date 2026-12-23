# 模型层级分配

> ### 技能的 `model:` 何时生效——仅适用于技能
>
> 在 Claude Code 2.1.287 上：当它生效时，技能的 `model:` 会在该技能运行所在的这一轮剩余时间内覆盖会话模型，而你的下一条提示词会回到会话模型。它是否生效取决于技能的启动方式：
>
> | 技能的启动方式 | `model:` 是否生效？ |
> |---|---|
> | 你在手动（`default`）模式下输入 `/skill-name` | 是 |
> | 你在自动模式下输入 `/skill-name` | `haiku`：否——自动模式不支持 Haiku，因此会话保持其模型。`sonnet` 和 `opus`：未在 2.1.287 上测试 |
> | Claude 通过 Skill 工具自行启动该技能 | 否——由会话模型运行它 |
> | 该技能带有 `context: fork` | 是，无论是手动输入还是通过 Skill 工具——它只移动 fork |
>
> 由此得出两点：
>
> - **在 Sonnet 会话中，`opus` 技能成本更高。** 在手动模式下输入 `/architecture-review`、`/gate-check` 或 `/review-all-gdds` 会把该轮切换到 Opus。
> - **`haiku` 技能在自动模式下不会节省任何成本**（本项目的设置会让终端会话以手动模式启动，但用户可以切换）——或者当 Claude 自行启动它时也是如此。绝不要告诉用户 `haiku` 层级在为他们省钱。
>
> 由于覆盖会在你的下一条提示词处结束，一个在聊天中停下来向你提问的技能，会在你回答后于会话模型上完成。
>
> **这不适用于代理。** `.claude/agents/*.md` 中的 `model:` 是另一种机制，它作为独立会话启动而非内联执行，并且 Claude Code 的文档说明它会被应用：它在子代理模型顺序中排第二，仅次于 Claude 为单次调用传入的 `model`。参见下文关于代理的部分。

技能和代理按任务复杂度分配层级。层级以 `model:` 所接受的别名书写，绝不写成模型 ID：Claude Code 会把每个别名解析为该系列中的当前模型，因此当新模型发布时，此表不会改变。

| 层级 | `model:` | 何时使用 |
|------|----------|-------------|
| **Haiku** | `haiku` | 只读状态检查、格式化、简单查找——不需要创造性判断 |
| **Sonnet** | `sonnet` | 实现、设计撰写、单个系统的分析——大多数工作的默认选择 |
| **Opus** | `opus` | 多文档综合、高风险的阶段门禁裁决、跨系统的整体审查 |
| **Session** | `inherit` | 仅限代理——在会话所使用的任何模型上运行 |

带有 `model: haiku` 的技能（6 个）：`/next-step`、`/onboard`、`/project-stage-detect`、`/scope-check`、`/sprint-status`，以及 `/help`（`/next-step` 的旧名称）

> `/help`、`/settings` 和 `/changelog` 分别是 `/next-step`、`/project-settings` 和 `/write-changelog` 的旧名称。每个都带有它所指向技能的 `model:`：以 `/help` 输入时，旧名称会按其自身的固定设置运行，然后在同一轮中启动新技能。
>
> `/patch-notes` 和 `/write-changelog` 是 `sonnet`，而不是 `haiku`：两者都产出**面向玩家**的文案，需要最便宜层级被定义为不做的判断。完整理由见各技能自身的头部说明。
>
> `/project-settings` 出于同样的原因从 `haiku` 移出。它不只是读取和格式化——它会解析每个叶子节点及其来源，然后将配置的严格程度与项目可观察到的工作实践进行比较。这属于综合，而 Haiku 这一行被定义为排除综合。

带有 `model: opus` 的技能（3 个）：`/architecture-review`、`/gate-check`、`/review-all-gdds`

所有其他技能都是 Sonnet。创建新技能时，如果它只读取和格式化，就分配 Haiku；如果它必须综合 5 个以上文档并产出高风险输出，就分配 Opus；否则显式写入 `model: sonnet`。除 `/prototype` 外，每个技能都声明了层级，`/prototype` 没有 `model:` 行，因此它在会话的模型上运行。层级是否生效取决于技能的启动方式（参见本文件顶部的表格）。

**代理模型层级。** 30 个代理使用 `model: inherit` 并在会话的模型上运行。19 个被固定：

- **opus（3 个）：** `creative-director`、`producer`、`technical-director`。在 Opus 会话下，`opus` 固定设置会在会话的确切模型上运行，包括 `[1m]`，因此它永远不会获得比其父级更小的窗口。
- **sonnet（16 个）：** `lead-programmer`、`prototyper`、`devops-engineer`、`community-manager` 以及 12 个引擎子专家：`godot-csharp-specialist`、`godot-gdextension-specialist`、`godot-gdscript-specialist`、`godot-shader-specialist`、`ue-blueprint-specialist`、`ue-gas-specialist`、`ue-replication-specialist`、`ue-umg-specialist`、`unity-addressables-specialist`、`unity-dots-specialist`、`unity-shader-specialist`、`unity-ui-specialist`。`/dev-story` 和 `/code-review` 会启动 `project.yaml` 的 `specialists` 块中指定的子专家（该块由 `/setup-engine` 写入）；`/team-ui` 会启动 `unity-ui-specialist` 和 `ue-umg-specialist`；`/team-release` 会启动 `devops-engineer` 和 `community-manager`，而 `/team-live-ops` 会启动 `community-manager`。
- **haiku（0 个）：** 没有代理。上文的 Haiku 行适用于只读查找和格式化；每个代理都会起草、编写或评判。构建 CI 管道和编写面向玩家的文本属于 Sonnet 工作，就像 `/patch-notes` 一样。

上文未提及的每个代理都是 `inherit`。运行的是代理自身文件中的 `model:` 行。

固定设置会获得该模型的上下文窗口，无论会话运行的是什么。在 Anthropic API 上，`sonnet` 目前解析为 Sonnet 5.5，`haiku` 解析为 Haiku 5.5，两者都有 1M 窗口（Claude Code 2.1.304，2026-10-21），因此在那里两者都不比 1M 会话更小；在 LLM 网关之后，固定设置可能解析为窗口更小的旧模型。子代理从给它的简报开始，而不是从父级的对话开始，因此这仅在简报非常大时才有影响。如果被固定的代理确实溢出，请在你的 `.claude/settings.local.json` 中用一行让每个子代理都在会话的模型上运行（Claude Code v2.1.257 或更高版本）：

```json
{ "env": { "CLAUDE_CODE_SUBAGENT_MODEL_FORCE": "1" } }
```

它适用于**每一个**固定设置，包括三位 `opus` 总监：在 Sonnet 会话下，它们也会在 Sonnet 上运行。仅靠 `CLAUDE_CODE_SUBAGENT_MODEL` 做不到这一点：它只适用于未自行设置模型的代理。
