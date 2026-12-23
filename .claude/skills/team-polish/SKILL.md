---
name: team-polish
description: "Orchestrate the polish team — performance-analyst, technical-artist, sound-designer, qa-tester — to optimize and harden a feature or area."
argument-hint: "[feature or area to polish] [--review full|lean|solo]"
user-invocable: true
allowed-tools: Read, Glob, Grep, Write, Edit, Agent, AskUserQuestion, TaskCreate, TaskGet, TaskList, TaskUpdate, Bash(bash "*/.claude/skills/team-polish/../../hooks/yaml-helper.sh" resolve_config *)
model: sonnet
---
# 团队打磨

如果未提供参数，则输出用法指引并退出，不启动任何代理：
> 用法：`/team-polish [要打磨的功能或区域] [--review full|lean|solo]` — 请指定要打磨的功能或区域（例如 `combat`、`main menu`、`inventory system`、`level-1`）。此处不要使用 `AskUserQuestion`；直接输出指引即可。

当本技能带参数被调用时，通过结构化流水线编排打磨团队。

**决策点：** 在每个阶段转换处，使用 `AskUserQuestion` 将子代理的提案作为可选项呈现给用户。在对话中写出代理的完整分析，然后用简洁的标签记录决策。
在 `collaborative` 模式下，用户必须批准后才能进入下一阶段。
在 `guided` 模式下，除非某个阶段处于 BLOCKED，否则流水线会自动推进；
在 `autonomous` 模式下，流水线端到端运行，并通过 `log_decision` 记录每个阶段的结果。属于 `automation_always_ask` 类别（`is_always_ask_category` 辅助函数）的决策无论何种模式都会始终提示。参见
`.claude/docs/automation-modes.md`。

## 阶段 0：解析配置

!`bash "${CLAUDE_SKILL_DIR}/../../hooks/yaml-helper.sh" resolve_config --keys review_mode,automation,team.size,workflow`

已在上方解析完成 — 直接使用；`--review` 会覆盖 `review_mode`。若无输出块 →
使用 `.claude/docs/config-resolution.md` 中的默认值。

`review_mode` 决定总监门禁的深度，而本流水线没有总监门禁：
无论 `review_mode` 为何，下方任何阶段都不会启动 CD-、TD-、PR- 或 AD-PHASE-GATE。它的
阶段门禁是流水线自身的决策点（定义于下方 `team.size` 之下），在这些决策点上工作的代理是团队成员，而非总监门禁。

`automation` 驱动上方的决策点说明。关于每种模式如何改变流水线行为，参见上方的决策点说明以及
`.claude/docs/automation-modes.md`。

**`team.size`**：哪些代理处于活跃状态（与 review_mode 的门禁深度和 workflow 文档相互正交）。
- **`individual`**（默认）：`performance-analyst` + `technical-artist`。其他代理通过这两个代理咨询，不单独启动。没有程序员处于活跃状态，因此优化清单中的程序员条目不会在本次运行中实现 — 报告会注明该清单已移交给 `/dev-story`（阶段 2）。
- **`small`**：+ `sound-designer` + `qa-tester` + `engine-programmer`，当阶段 1 将某个原因追溯到内容创作工具时再加 `tools-programmer`（即文档所述的完整流水线）。
- **`studio`**：`small` 集合（包含 `engine-programmer`）+ 一轮对抗性审查：阶段 5 的 qa-tester 会被告知“你的工作不是确认它能成立 — 而是找出它如何失效”，并且报告会说明该轮审查已执行。本流水线没有可扩展的引擎专家；引擎层面的工作仍由 `engine-programmer` 负责。
在 `individual` 下需要非核心代理时，会通过最近的核心代理转达并附上一条信息性说明。**“阶段门禁”指本流水线自身列出的、以 `AskUserQuestion` 决策点结尾的任何阶段** — 即上方决策点下的转换，或下方流水线中写明的 **Gate** 步骤 — **无论 `automation` 模式为何。** `guided` 和 `autonomous` 改变的是门禁如何通过（自动推进，或用 `log_decision` 记录），而不是它是否为门禁，因此下方的有界例外条件 (3) 在任何模式下都成立。被限定为“仅阶段门禁”的代理只会在这些点被启动，不会在其他点启动。这种活跃集合的范围限定贯穿下方整个流水线：任何阶段若点名了活跃集合之外的代理，都会通过最近的核心代理转达，而不是启动该代理。

**在阶段 1 之前宣布活跃集合 — 绝不要让这种收缩悄无声息。**
在启动任何代理之前，用一行说明本次运行实际会启动哪些代理，以及下方流水线点名但在解析出的
`team.size` 下**不会**启动哪些代理。例如：

> `Active set (team.size: <resolved>): <the agents listed for that size above>.`
> `Not spawned this run: <every other agent this pipeline names> — consulted`
> `through <nearest active core agent>. Raise team.size (or modes.rigor) to widen.`

请直接根据上方的 `team.size` 列表以及本文件自身流水线点名的代理来填写 — 不要照抄示例。两个集合因编排器而异。

下方流水线读起来像是多代理扇出，而在出厂默认配置下它只是一到两个代理 — `team-release` 点名十个却只运行一个，`team-narrative`
在五个阶段中点名六个却只运行 `writer` 一个。**这种收缩是正确的**：
`team.size` 以严谨度为先，而狭窄的默认值是节省 token 的杠杆。
如果不说明这一点，读者就无法
区分一次正确收缩的运行与一条损坏的流水线，而且上方那条“通过最近的核心代理转达并附上信息性说明”的逐代理规则
只在路由时触发，从不说明整次运行的形态。

这与本文件其他地方关于跳过检查的报告规则相同：**一个被强制执行却从未被呈现的约束，
对阅读输出的人而言，与一个从未被强制执行的约束无法区分。**

## 团队构成
- **performance-analyst** — 性能剖析、内存分析、帧预算以及优化清单 — 它不编写游戏代码
- **engine-programmer** — 实现优化清单中的引擎层面条目：渲染管线、内存、资源加载、热路径（当 performance-analyst 识别出底层根因时调用）
- **technical-artist** — VFX 打磨、着色器优化、视觉质量
- **sound-designer** — 音频打磨、混音、环境层、反馈音效
- **tools-programmer** — 内容管线工具验证、编辑器工具稳定性、自动化修复（阶段 2，当阶段 1 将某个原因追溯到内容创作工具时）
- **qa-tester** — 边界情况测试、回归测试、浸泡测试

## 如何委派

使用 `Agent` 工具将每位团队成员作为子代理启动：
- `subagent_type: performance-analyst` — 性能剖析、内存分析、优化清单
- `subagent_type: engine-programmer` — 优化清单中的引擎层面修复：渲染、内存、资源加载
- `subagent_type: technical-artist` — VFX 打磨、着色器优化、视觉质量
- `subagent_type: sound-designer` — 音频打磨、混音、环境层
- `subagent_type: tools-programmer` — 优化清单中的内容管线与编辑器工具修复
- `subagent_type: qa-tester` — 边界情况测试、回归测试、浸泡测试

**为每个代理提供简报 — 不要倾倒上下文。** 只读取一次共享输入，并以内联方式传递提炼后的简报：只包含每个代理实际需要的行，绝不要为你已经读过的文档传递文件路径（拿到路径的代理会重新读取整个文件）。只有当你尚未读过、且只有该代理需要的文档，才传递路径。

**在每个代理提示的末尾附上返回契约：**“将你的完整输出写入 `[path]` — 该指定路径即你在下方有界例外下的写入授权，因此无需另行请求批准即可写入。仅返回 (1) 写入的路径，(2) 不超过 5 条要点的决策摘要，(3) 任何 BLOCKED/CONCERNS 条目，每条一行。不要复述你读过的文档。”没有它，代理会把读过的所有内容都返回本会话。**实现文件是例外：**编写代码或资源的代理会先返回它将创建或更改的文件，只有在你就该集合询问过一次且用户同意后（文件写入协议），其返回契约才会点名这些文件 — 授权这些写入的是那个回答，而不是有界例外。

**用真实路径替换 `[path]` — 本技能的目标位置是
`production/polish/`。** 为每个代理各指定一个文件：

| 代理 | 写入位置 |
|---|---|
| performance-analyst | `production/polish/[area]-report-[date].md` |
| technical-artist | `production/polish/[area]-render-notes-[date].md` |
| engine-programmer | `production/polish/[area]-engine-fixes-[date].md` |
| tools-programmer | `production/polish/[area]-tool-fixes-[date].md` |
| sound-designer | `production/polish/[area]-audio-notes-[date].md` |
| qa-tester | `production/polish/[area]-verification-[date].md` |

> **为什么是 `production/` 而不是 `docs/`。** 这些是某一次运行带日期戳的测量结果，
> 与 `production/qa/smoke-[date].md` 形态相同 — 而不是像 `docs/architecture/` 那样的持久
> 规范。将它们与其他时间点过程产物放在一起，才能使后续比较成为可能。
>
> 上方的 `[path]` 契约有一个前提：该路径是*你*指定的，因此
> 必须在此处写明具体目标位置，否则每次运行都会自行发明一个。与
> `/team-qa` 和 `/team-narrative`（其目标位置由消费者固定）不同，此位置在仓库中没有读者，是刻意选择的。
> **目前没有任何东西读取 `production/polish/`** — 报告时要说明这一点，让用户
> 知道该报告是一份记录，而不是后续门禁的输入。

> **为什么这不违反协作协议。** `CLAUDE.md` 要求代理在 Write/Edit 之前询问“我可以将其写入 [filepath] 吗？”。在此启动的子代理会**不询问**地写入，这是刻意设定的有界例外，而非疏忽 — 与已为 `consistency-check` 追加到 `active.md` 所做的决定相同。该例外仅在以下三点全部成立时适用：(1) 路径是**你**在提示中指定的，因此用户在批准该阶段时也批准了目标位置；(2) 它是 `production/`、`docs/` 或 `tests/` 下的新产物，绝不是对现有源代码或配置的编辑；(3) 产生它的阶段本身在流水线推进前由 `AskUserQuestion` 门禁把关。超出这三点，代理必须询问。**不要通过为每个子代理逐一询问来“修复”这一点** — 每个代理每个阶段都提示一次会让编排器无法使用，这正是该例外存在的原因。

在流水线允许的地方并行启动相互独立的代理（例如阶段 3 和阶段 4 可以同时运行）。

## 流水线

### 阶段 1：评估
委派给 **performance-analyst**：
- 使用 `/perf-profile` 对目标功能/区域进行性能剖析
- 识别性能瓶颈和帧预算违规
- 测量内存使用并检查泄漏
- 对照目标硬件规格进行基准测试
- 输出：包含按优先级排序的**优化清单**的性能报告 — 对每个条目，给出变更内容、相对预算的预期收益，以及其负责人（渲染侧变更归 technical-artist，引擎系统和热路径归 engine-programmer，内容创作工具归 tools-programmer，否则归拥有该系统的程序员）

### 阶段 2：优化
performance-analyst 不编写游戏代码（其代理文件写明“建议并分配”），
因此阶段 2 通过活跃集合中的负责人来实现其阶段 1 清单：
- **engine-programmer** — 仅当阶段 1 识别出引擎层面的根因（渲染管线、资源加载、内存分配器、核心循环中的热路径）时启动：实现这些条目，修复分配压力，验证游戏行为未发生变化。输出：带前后指标和剖析器验证的引擎层面修复
- **tools-programmer** — 仅当阶段 1 将某个原因追溯到内容创作工具时：修复该工具。输出：带前后指标的工具修复
- **technical-artist** — 渲染侧条目（绘制调用、过度绘制、粒子、着色器、LOD）并入其阶段 3 简报

阶段 2–4 中的每个实现代理都会先返回它将创建或更改的文件，
然后你在任何文件被编辑之前就整个阶段 2–4 集合询问一次（文件写入协议）。

**负责人不在活跃集合中的条目不会在本次运行中实现。**
在 `team.size: individual` 下，那就是所有程序员条目，因为没有程序员处于活跃状态；在任何规模下，它还包括由本流水线未点名的程序员负责的条目（例如由 gameplay-programmer 负责的游戏脚本热点）。报告会在
“移交给 `/dev-story` 的优化清单：`production/polish/[area]-report-[date].md`”下列出这些条目及其负责人。
它们所针对的、超出预算的指标在阶段 6 仍是已知问题。

### 阶段 3：视觉打磨（与阶段 2 并行）
委派给 **technical-artist**：
- 审查 VFX 的质量及其与美术圣经的一致性
- 优化粒子系统和着色器效果
- 在适当处添加屏幕震动、镜头效果和视觉冲击感
- 确保效果在较低设置下优雅降级
- 输出：打磨后的视觉效果

### 阶段 4：音频打磨（与阶段 2 并行）
委派给 **sound-designer**：
- 审查音频事件的完整性（是否有任何动作缺少声音反馈？）
- 检查音频混音电平 — 相对于整体混音，没有任何声音过响或过轻
- 添加环境音频层以营造氛围
- 验证音频在空间定位下正确播放
- 输出：音频打磨清单和混音说明

### 阶段 5：加固
委派给 **qa-tester**：
- 测试所有边界情况：边界条件、快速输入、异常序列
- 浸泡测试：长时间运行该功能以检查性能退化
- 压力测试：最大实体数、最坏情况场景
- 回归测试：验证打磨变更未破坏现有功能 — 逐一按名称检查阶段 2–4 的每项变更，包括引擎层面修复
- 在最低规格硬件上测试（如果可用）
- 输出：测试结果及任何遗留问题

### 阶段 6：签核
- 收集所有团队成员的结果
- 将性能指标与预算进行比较
- 报告：READY FOR RELEASE / NOT ASSESSED / NEEDS MORE WORK
- 列出每个遗留问题及其严重级别（S1–S4）、有测量值时的差距（例如“9 ms 对 6 ms 预算 — 超出 3 ms”）以及建议；回归问题还要点名被破坏的行为以及导致它的打磨变更

**NOT ASSESSED 的排序高于 READY FOR RELEASE，低于 NEEDS MORE WORK。** 一个已知
问题 — 指标超出预算、未解决的回归 — 无论其他方面是否检查过，都会使其成为 NEEDS MORE
WORK。否则，如果范围的任何部分无法检查，结果就是 NOT ASSESSED，绝不是 READY FOR RELEASE，并且报告会点名每个缺口：
- 没有已提交预算的指标。`performance.target_framerate`、
  `performance.frame_budget_ms`、`performance.draw_call_limit` 和
  `performance.memory_ceiling_mb` 没有默认值，`/perf-profile` 会将未设置的值报告为
  NOT ASSESSED — 没有进行任何比较，因此没有满足任何预算。
- 未运行的阶段：BLOCKED、被跳过，或其代理不在活跃集合中。
  在 `team.size: individual` 下，sound-designer 的音频打磨和 qa-tester 的
  加固仅通过活跃代理咨询，并未运行，而阶段 2 的程序员条目则移交给 `/dev-story` 而非实现。

## 错误恢复协议

**首先，验证产物。** 如果返回契约点名了某个路径，在将该阶段视为完成之前检查
该路径是否存在 — **一个不在磁盘上的已命名产物就是失败的阶段，无论响应读起来多么流畅。** 代理可能
耗尽整个阶段却什么都没写，只返回一段看似合理的开场白，这既不是 BLOCKED，也不是错误，也不是“无法完成”，因此下方的触发条件
永远不会触发。请点名未满足的契约并恢复它；上下文通常仍在。

如果任何已启动的代理返回 BLOCKED、出错或无法完成：**立即呈现它，不要越过它所阻塞的依赖继续推进，并且始终产出一份部分报告。** 被跳过的代理的章节仍是一个已命名的缺口 — 绝不要用你自己的内容填充它。完整流程：`.claude/docs/error-recovery-protocol.md`。

常见阻塞：
- 输入文件缺失（未找到故事、GDD 缺失）→ 重定向到创建它的技能
- ADR 状态为 Proposed → 不要实现；一旦决定，用 `/architecture-decision accept ADR-NNNN` 接受它
- 范围过大 → 通过 `/create-stories` 拆分为两个故事
- ADR 与故事之间的指令冲突 → 呈现冲突，不要猜测

## 文件写入协议

所有文件写入（性能报告、测试结果、证据文档）都委派给通过 `Agent` 启动的
子代理。这些写入遵循上方“为什么这不违反协作协议”中记录的**有界例外** —
路径是你指定的，产物是 `production/`、`docs/` 或 `tests/` 下的新文件，
且该阶段由 `AskUserQuestion` 门禁把关。在这些边界内，子代理**不会**
在每次写入时提示；超出边界则必须询问。阶段 2–4 的优化和打磨变更会编辑现有代码、着色器、音频或资源，因此
它们超出这些边界：每个实现代理返回它将创建或更改的文件，你就整个阶段 2–4 集合询问一次（“我可以让 [agents]
更改这 [N] 个文件吗？”），每个代理仅在得到肯定答复后才编辑 — 对整个集合询问一次，
而不是每个阶段一次。本编排器不直接写入文件。

## 输出

一份总结报告，涵盖：性能前后指标、视觉打磨变更、音频打磨变更、测试结果、任何移交给 `/dev-story` 的优化清单，以及发布就绪评估。

## 后续步骤

- 如果为 READY FOR RELEASE：运行 `/release-checklist` 进行最终的发布前验证。
- 如果为 NEEDS MORE WORK：在 `/sprint-plan update` 中安排遗留问题（在 `workflow: minimal` 下没有冲刺，则将其加入简报的构建顺序），修复后重新运行 `/team-polish`。
- 如果为 NOT ASSESSED：补齐缺失内容 — 在 `project.yaml` 中提交未设置的 `performance.*` 预算（`/project-settings`），或运行未运行的阶段（提高 `team.size`）— 然后重新运行 `/team-polish`。不要将该区域视为可发布。
- 如果报告将优化清单移交给了 `/dev-story`：在那里实现这些条目，然后重新运行 `/team-polish` 以测量收益。
- 在移交给发布之前，运行 `/gate-check` 以获得正式的阶段门禁结论。
