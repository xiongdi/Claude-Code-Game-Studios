# 活动钩子

钩子在 `.claude/settings.json` 中配置并自动触发：

| 钩子 | 事件 | 触发条件 | 动作 |
| ---- | ----- | ------- | ------ |
| `validate-commit.sh` | PreToolUse (Bash, PowerShell) | `git commit` 命令 | 校验设计文档章节、JSON 数据文件、硬编码值、TODO 格式 |
| `validate-push.sh` | PreToolUse (Bash, PowerShell) | `git push`、`git tag`、`git merge` 及发布命令 | 对推送到受保护分支（`main`、`master` 和 `release/*`）发出警告，并对会先询问的步骤发出警告：`git tag`（非列表操作）、`git merge`（非 `--abort`）、`gh release`、`butler push` 以及带 `+run_app_build` 的 `steamcmd`。哪些命令计入由 `bash .claude/scripts/write-guard.sh git` 决定 |
| `validate-registry.sh` | PreToolUse (Write/Edit) | 对 `design/registry/entities.yaml` 和 `docs/architecture/tr-registry.yaml` 的写入与编辑 | 当变更会删除或重新编号某个条目，或将状态设为该文件头部所列值之外的值时发出警告，且从不阻止。它在写入之前运行，此时旧文件仍可比较；检查本身是 `bash .claude/scripts/registry.sh compare`。写入注册表的技能在写入后也会运行 `registry.sh validate`，因为钩子并非在所有工具中都会运行 |
| `validate-write.sh` | PreToolUse (Write/Edit) | 对下文所列规则的写入与编辑 | 当写入会替换技能从不覆盖的文件（已存在的 `EPIC.md`、`project.godot`、`tests/helpers/*`、技术债登记表、引擎参考文档、`/test-setup` 创建的文件）、将配置值设为列表之外的值或设为 `project.local.yaml` 无法容纳的键、设置评审模式、让原型文件缺少其 `PROTOTYPE` 或 `VERTICAL SLICE` 头部、在 `prototypes/` 与代码根目录之间越界、在冻结生效期间更改字符串表，或由子代理写入 `production/`、`docs/` 或 `tests/` 之外的非新文件时发出警告，且从不阻止。检查是 `bash .claude/scripts/write-guard.sh check`，写入这些文件的技能也会自行运行它 |
| `validate-read.sh` | PreToolUse (Read) | 对 `design/`、`docs/architecture/` 或 `production/session-state/` 下无 offset 且无 limit 的 Read | 阻止对超过 40 KB 的文档进行整文件读取（`features.read_guard_kb`），并返回该文档按行标注的标题，以便重试时只读取一个章节；带范围的读取始终通过。`features.read_guard: off` 可将其关闭。检查是 `bash .claude/scripts/read-guard.sh check` |
| `validate-agent-artifact.sh` | SubagentStop | 子代理停止 | 当子代理返回契约中指定的文件（“Write your full output to `<path>`”）不在磁盘上时向你发出警告，且从不阻止，无论其回复内容如何，该阶段都算失败。仅向你显示：在此事件上，发给 Claude 的文本会让子代理继续运行 |
| `validate-assets.sh` | PostToolUse (Write/Edit) | 资源文件变更 | 检查 `assets/`、`Assets/` 或 `Content/` 下的数据文件 JSON，以及仅限 Godot 的 `assets/` 中的资源命名 |
| `session-start.sh` | SessionStart | 会话开始 | 加载冲刺上下文、里程碑、git 活动；检测并预览活动会话状态文件以便恢复，当其检查点指向与你当前所在分支不同的分支时显示一行；当有新版本发布时显示一行，来自 `update-check.sh` 在后台每天最多刷新一次的缓存（`effects-map.md` 中的 `updates.check`） |
| `detect-gaps.sh` | SessionStart | 会话开始 | 检测新项目（建议 /start）以及代码/原型存在时缺失的文档，建议 /reverse-document 或 /project-stage-detect |
| `pre-compact.sh` | PreCompact | 上下文压缩 | 向 `production/session-logs/compaction-log.txt` 追加一行且不打印任何内容：Claude Code 不会将 PreCompact 的输出加入对话。每次压缩后都会再次运行的 `session-start.sh` 才是恢复上下文的部分 |
| `notify.sh` | Notification（`permission_prompt`、`idle_prompt`） | Claude 正在等待权限提示，或已空闲约一分钟 | 通过 PowerShell 显示 Windows 通知 |
| `session-stop.sh` | Stop，异步 | **每次响应结束**——而非每个会话一次 | 更新会话日志，并将子代理生成计数写入 `production/session-logs/session-cost.md`；不打印任何内容。仅当其内容哈希发生变化时才归档 `active.md`；若无此保护，长会话会在每一轮追加整个文件。它在后台运行，因此该轮不会等待它；在 `claude -p` 下，若会话结束时它仍在运行则会被取消 |
| `log-agent.sh` | SubagentStart | 代理被生成、恢复，或队友处理新消息 | 审计跟踪开始——记录子代理调用，包含时间戳和会话 ID。SubagentStart 在恢复时以及每条代理团队消息时也会触发，因此生成计数会包含这些 |
| `log-agent-stop.sh` | SubagentStop | 代理停止 | 审计跟踪结束——补全子代理记录。跳过 Claude Code 的内部代理（提示建议、`/btw`），它们到达时 `agent_type` 为空 |
| `validate-skill-change.sh` | PostToolUse (Write/Edit) | 技能文件变更 | 在写入或编辑任何 `.claude/skills/` 文件后建议运行 `/skill-test` |

来自 `validate-*` 钩子的警告会显示给你并传递给 Claude（来自 `validate-agent-artifact.sh` 的警告仅显示给你），形式为钩子 JSON（`yaml-helper.sh` 中的 `hook_warn`）；只有必须立即修复的问题才会以退出码 2 退出，以及读取守卫的拒绝。关于为何 stderr 不够，请参见 `hooks-reference/hook-input-schemas.md`。

### 子代理成本可见性

上述三个钩子构成一条链。`log-agent.sh` 为每次生成写入一条记录到 `production/session-logs/agent-audit.log`，采用固定的三字段格式：

```
YYYYMMDD_HHMMSS | <session_id> | Agent invoked: <agent_type>
```

`session-stop.sh` 用字面字符串 `" | $SESSION_ID | Agent invoked: "` 进行 grep 以统计当前会话，然后将计数及按代理分类的明细写入 `production/session-logs/session-cost.md`。

该记录的字段顺序是固定的。`session-stop.sh` 按字面匹配它，因此不同的顺序会静默地将生成计数归零，而不是抛出错误。

当钩子输入没有会话 ID 时，`session-stop.sh` 不写入总计。跨越日志中所有会话的总计看起来合理但会是错误的，这比没有更糟。

携带代理名称的字段是 `agent_type`——而非 `agent_name`。参见 `hooks-reference/hook-input-schemas.md`。

## 已考虑但有意未添加的事件

Claude Code 提供的钩子事件远多于上述钩子使用的八个。以下事件经过评估但未采用，原因如下。

| 事件 | 未采用的原因 |
| ---- | ---- |
| `UserPromptSubmit` | 会在**每个提示**上重新注入会话状态。`.claude/docs/config-resolution.md` 已经拒绝了这一做法的较弱版本——在会话开始时注入配置——因为它“会在每个会话上消耗 token，无论是否有任何技能需要配置，而且随着 `/project-settings` 的写入落地，它会在会话中途过期”。按提示触发是同样的论点，只是被放大了。 |
| `ConfigChange` | 仅对 Claude Code 自身的设置文件触发——用户、项目、本地、策略和技能。它**不会**对 `project.yaml` 触发，因此在此处监视框架配置的钩子永远不会运行。`FileChanged` 才是监视任意文件的事件。 |
| 对 `project.yaml` 使用 `FileChanged` | 配置在每次技能调用时于技能主体内解析，正是为了让每次运行都读取最新值。唯一残留的过期是已注入到较早调用中的文本，这是 `config-resolution.md` 中已接受的权衡。 |
| `PreToolUse` `updatedInput` | 可以改写不符合约定的提交消息，而不是阻止它。静默编辑用户的输入违背协作协议：本项目会阻止并解释，而不是未经请求就行动。 |
| `PostToolUseFailure` | 会再增加一个没有读者的日志。 |
| `SessionEnd` | `session-stop.sh` 保持在 `Stop` 上。`SessionEnd` 在终止时触发，崩溃可能永远无法到达该事件，而内容哈希保护已经使按响应触发变得廉价。 |
| `PostCompact` | 其输出和 `systemMessage` 永远不会到达 Claude，而 `session-start.sh` 已经在压缩后恢复上下文。在此处设置钩子只会为每次压缩增加一次进程启动开销。 |
| `InstructionsLoaded` | 对于调试实际加载了哪些 CLAUDE.md 和规则文件很有用，但它是诊断工具，而非项目需求。需要时在你自己的 `.claude/settings.local.json` 中接入它，而不是在每次加载时都付出代价。 |

钩子参考文档：`.claude/docs/hooks-reference/`
钩子输入模式文档：`.claude/docs/hooks-reference/hook-input-schemas.md`
