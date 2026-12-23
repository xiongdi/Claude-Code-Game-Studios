# 配置解析

技能如何获知其生效设置。**一条命令，无散文式链条。**

## 规则

需要配置的技能将其放在**正文**（而非 frontmatter）靠顶部的位置：

````markdown
!`bash "${CLAUDE_SKILL_DIR}/../../hooks/yaml-helper.sh" resolve_config --keys a,b`
````

**并且**在其自身的 frontmatter 中预先批准恰好这条命令，路径中使用其自身的目录名：

````yaml
allowed-tools: Read, …, Bash(bash "*/.claude/skills/<skill-name>/../../hooks/yaml-helper.sh" resolve_config *)
````

该命令作为预处理在*模型看到技能之前*运行，其输出会就地替换占位符。随后技能读取解析后的值，**不再重新推导它们**。

解析按系统分层的技能会传入系统名：`resolve_config combat`。

## 为什么放在正文，而不是 `context:`

技能正文中的 `` !`cmd` `` 是文档记载的机制。Frontmatter 的 `context:` 只接受 `context: fork` —— 它**不会**运行 shell。包含 `!` 命令的 `context: |` 块**永远不会执行**；请把命令放在技能正文中。

## 为什么恰好是这条命令 —— 权限检查

Claude Code 会在技能渲染**之前**对每条注入的命令进行权限检查。在非自动模式下，任何未返回 "allow" 的命令 —— 包括通常只会弹出提示的命令 —— 都会**中止整个调用**，模型永远看不到该技能。像 `git status` 这样的只读命令，Claude Code 会自动批准，返回 "allow" 并在无授权的情况下运行。预加载的技能（agent 上的 `skills:`）在 agent 启动时也以同样方式检查，因此一条失败的引导行会阻止 agent 启动。在默认模式下，各种引导形式的表现如下：

| 引导形式 | 仓库根目录 | 子目录 | 无 Bash 的 agent 预加载它 |
|---|---|---|---|
| `source "${CLAUDE_PROJECT_DIR:-.}/…" && resolve_config` | 中止 | 中止 | 启动失败 |
| 同上，带裸 `Bash` 授权 | 中止 | — | — |
| `bash "${CLAUDE_PROJECT_DIR}/…"` + 授权 | 运行 | 中止 | — |
| **`bash "${CLAUDE_SKILL_DIR}/../../hooks/…"` + 按技能授权** | **运行** | **运行** | **启动** |

该表排除了以下做法：

- **不要使用 `${VAR:-x}` 展开。** 它会以 "Contains expansion" 失败，且没有任何授权能批准它。`${CLAUDE_SKILL_DIR}` 和 `${CLAUDE_PROJECT_DIR}` 没问题：Claude Code 会在检查前将它们作为文本替换。
- **路径中不要使用 `${CLAUDE_PROJECT_DIR}`。** 在技能中，它是 Claude Code 启动时所在的目录，而非仓库根目录，因此当 Claude Code 在子目录中启动时就会失效。`${CLAUDE_SKILL_DIR}` 始终指向技能自己的文件夹。
- **不要使用 `source … && …` 复合命令。** 每一部分都必须被批准；`bash <file> resolve_config` 是一条命令。`yaml-helper.sh` 在被执行时只分派 `resolve_config`，并从自身位置找到仓库根目录。
- **授权是必需的。** `allowed-tools` 才是预先批准注入命令的东西。模式必须包含路径后的字面 `"` —— 以 `…yaml-helper.sh *` 结尾的模式不会匹配。
- **任何非零退出也会中止。** 入口点始终以 0 退出；其他可能失败的注入命令以 `|| true` 结尾。

自动模式可以自行批准旧形式，v1.1.0 就是这样发布的。请在默认模式下、在没有 `settings.local.json` 的项目中测试引导改动。

`disableSkillShellExecution: true` 会把每条注入命令替换为占位消息。如果技能看不到配置块，它会回退到下面的默认值。

## 配置块

```
=== CCGS Resolved Config ===
review_mode: lean (production/review-mode.txt)
automation: guided (project.local.yaml)
workflow: standard (project.yaml)
docs.density: balanced (rigor:standard)
story_granularity: balanced (rigor:standard)
qa.level: standard (rigor:standard)
team.size: individual (rigor:standard)
project.stage: Systems Design (production/stage.txt)
automation_always_ask: scope_changes, file_deletions, schema_changes (default)
engine: Godot 4.7 (project.yaml)
testing.strict: logic=true integration=false visual=unset ui=unset config=unset (unset = each skill applies its own default)
system_overrides: combat=full inventory=minimal
notes: none
Values above are fully resolved (local -> yaml -> legacy -> default). Use as-is.
An inline --review flag, if passed, overrides review_mode.
=== end CCGS config ===
```

每个配置项行都以括号中的**来源**结尾。这正是让错误值可诊断的原因 —— 当 `project.yaml` 写着 `full` 时出现 `review_mode: solo (rigor:minimal)`，会直接指向问题所在。

## 解析链

| 步骤 | 来源 | 适用于 |
|---|---|---|
| 1 | `project.local.yaml` | `/project-settings --local` 白名单上的任何设置（15 个键 —— `modes.review_mode`、`modes.automation`、`modes.automation_always_ask`、`team.size`、全部五个 `testing.strict.*`、`performance.enforce`、`features.session_state`、`features.token_budget_warn_at`、`features.read_guard`、`features.read_guard_kb`、`updates.check`） |
| 2 | `project.yaml` | 所有键 |
| 3 | 旧版纯文本镜像 | `modes.review_mode` → `production/review-mode.txt`；`project.stage` → `production/stage.txt` |
| 4 | **`modes.rigor` 展开** | `rigor` 所前置的六个配置项 —— `modes.workflow`、`docs.density`、`qa.level`、`modes.story_granularity`、`modes.review_mode`、`team.size` |
| 5 | 文档化默认值 | 下表 |

**枚举无效的值不会胜出** —— 解析链会越过它继续，被拒绝的值会在 `notes:` 行中列出。拼写错误会降级为文档化默认值，而不是把无意义的模式传播到每个技能中。

> **步骤 4 位于所有显式来源之下、终端默认值之上，而这个顺序正是整个向后兼容保证。** 已经设置了 `docs.density: terse` 的 `project.yaml` 解析结果与 `rigor` 存在之前完全一致，因为步骤 2 先给出答案。把步骤 4 和 5 对调，`rigor` 就变成空操作；把步骤 4 提到步骤 2 之上，它会静默覆盖人们已有的设置。
>
> 派生值将其来源报告为 **`rigor:<level>`**，因此来源词汇表为 `{project.local.yaml, project.yaml, <legacy path>, rigor:<level>, default, unset}`。`docs.density: balanced (rigor:standard)` 表示该值从未在任何地方被写下来 —— 它跟随项目的 rigor 级别，并会在该级别变化时随之变化。

> **读取范围 == 写入白名单。** `/project-settings --local` 可以*写入*的任何内容在解析时也会被*读取*。如果读取范围曾经更窄，`/project-settings --local modes.review_mode=solo` 就会写入一个 `/project-settings` 接受并显示、但每个技能随后都忽略的值。测试套件断言这两个列表保持同步 —— 只向其中一个添加设置而不向另一个添加，就会重现该缺陷。
>
> 这与规范一致：`effects-map.md` § "Local Override Pattern" 一直声明该链适用于*每一个*设置。狭窄的读取范围是实现缺口，而非设计。

> **白名单之外、手写进 `project.local.yaml` 的键会被报告，而不是被吞掉。** `/project-settings --local` 拒绝写入这样的键，但该文件的存在就是为了手工编辑，因此这条路径需要自己的防护。写在那里的 `modes.rigor: full` 是一个合法值的真实键，所以 `validate_yaml_enum` 会通过它 —— 然后解析从不针对该路径查询本地文件，于是该设置消失，用户看到的是他们试图覆盖的默认值，而任何地方都没有报错。链中的每个检查都验证了**值**；没有任何检查验证**位置**。
>
> `validate_local_scope` 现在会在 `notes:` 中列出这类键。它**只警告、从不调和**，与阶段镜像检查的形式相同：它不编辑文件、不开始遵循该键、也不改变解析。被锁定的设置之所以被锁定，是因为它决定磁盘上存在哪些产物，因此一个悄悄应用它的辅助程序会让两位开发者的检出产生分歧 —— 这正是白名单所防止的。用户将该键移到 `project.yaml` 或删除它。
>
> `schema_version` 和 `framework.*` 被豁免：`effects-map.md` 将它们归类为文件元数据而非偏好，而携带 `schema_version: 1` 的 `project.local.yaml` 按原样就是正确的。

## 默认值

| 配置项 | 默认值 |
|---|---|
| `modes.automation` | `collaborative` |
| `modes.rigor` | `minimal` |
| `modes.automation_always_ask` | `scope_changes`、`file_deletions`、`schema_changes` |

**`rigor` 所前置的六个配置项完全没有终端默认值。** `modes.workflow`、`docs.density`、`qa.level`、`modes.story_granularity`、`modes.review_mode` 和 `team.size` 被有意排除在 `_yaml_helper_defaults` 之外：那里的默认值会在步骤 5 给出答案，早于步骤 4 的展开运行，从而使 `rigor` 对任何没有同时设置子配置项的人变成空操作。它们的生效值来自 rigor 级别：

| `modes.rigor` | `modes.workflow` | `docs.density` | `qa.level` | `modes.story_granularity` | `modes.review_mode` | `team.size` |
|---|---|---|---|---|---|---|
| `minimal`（默认） | `minimal` | `terse` | `minimal` | `coarse` | `solo` | `individual` |
| `standard` | `standard` | `balanced` | `standard` | `balanced` | `lean` | `individual` |
| `full` | `full` | `thorough` | `full` | `fine` | `full` | `studio` |

由于 `rigor` 本身默认为 `minimal`，未配置的项目会将这六项解析为精简行。该默认值曾是 `standard`；之所以改变，是因为较重的层级要花更多成本才能达到可工作的代码，却不会产生更好的结果。理由和顺序约束见 `.claude/hooks/yaml-helper.sh` 中 `_yaml_helper_defaults` 上方的理由块。提升层级只需在 `/start` 中回答一个问题或调用一次 `/project-settings`，而 `settings-guidance.md § 4` 中的向上触发条件正是为从这个起始状态触发而写的。（`team.size` 是这次翻转唯一不影响的配置项：`minimal` 和 `standard` 都产生 `individual`，只有 `full` 才选择 `studio` 名册。）

> **这次翻转确实会影响到现有项目。** 一个显式设置了六项中的某些项、但从未设置 `rigor` 的 `project.yaml` 会保留其显式值，其余项则采用新的 `minimal` 行 —— 因此过去解析为 `standard` 的未设置 `qa.level` 现在解析为 `minimal`。通过显式设置 `modes.rigor: standard` 来固定旧行为；参见 UPGRADING.md。

`modes.workflow` 是**被前置，而非被替换**：它保留 `workflow_overrides.system_overrides`，后者仍然胜过派生值。显式设置六项中的任何一项只会覆盖那一项，并让其兄弟项留在 rigor 级别上，这正是"全面但紧凑"（`rigor: full` + `docs.density: terse`）得以表达的方式。六项中的两项 —— `modes.review_mode` 和 `team.size` —— 是个人体验类配置项，也仍然可以从 `project.local.yaml` 覆盖（该来源位于展开之上），这与四个磁盘上的配置项不同，后者被锁定。

> **让此表与辅助程序保持同步。** 此处列出的每个配置项都必须携带 `_yaml_helper_defaults` 返回的值（通过 `get_yaml_default` 读取），并且六个被前置的配置项都不得出现在其中。

**`testing.strict.*` 有意没有中央默认值。** 其未设置时的默认值按技能设计而不同：`/smoke-check` 将未设置视为**阻断**（它是构建健康门禁），而 `/story-done` 和 `/dev-story` 应用 `.claude/docs/coding-standards.md` 中按故事类型的表。因此 `testing.strict` 行只报告*配置状态*（缺失处为 `unset`）。`gate_level` 行（见下文）应用该表，并在 `config` 旁列出 `/smoke-check` 自己的默认值。

**`engine` 行只从 `project.yaml` 报告。** `engine_values` 行（见下文）添加了逐字段回退到 `.claude/docs/technical-preferences.md`，后者也仍然是禁止模式和允许库的唯一来源 —— 那些从未迁移。

## 派生行（仅在指名时）

另外七行回答了技能否则需要手工推算的步骤。每一行**仅在 `--keys` 中指名时**才打印；完整块从不包含它们。每个值都在括号中携带其来源，YAML 的 `null` 或 `~` 读作未设置（读取器将它们作为字符串返回，而这些字符串并非空）。

| 标签 | 打印内容 |
|---|---|
| `gate_level` | 按故事类型的门禁级别：`testing.strict.<type>`（先 `project.local.yaml`，再 `project.yaml`），然后是普通的 `testing.strict: true\|false`，最后是 `coding-standards.md` 中的默认表。`gate_level: logic=blocking(default) integration=advisory(project.yaml) visual=blocking(default) ui=blocking(default) config=advisory(default; /smoke-check: blocking)` |
| `engine_values` | `engine.name`、`.version` 和 `.language`，各自回退到 `technical-preferences.md`（其 Engine 行将名称和版本放在一起）。`engine_values: name=Godot(project.yaml) version=4.7(project.yaml) language=GDScript(project.yaml)` |
| `specialists` | 引擎专家：`primary` 来自引擎（Web 没有专家，为 `lead-programmer`），其余来自 `specialists` 块，其中 `null` 表示未设置，绝不是 agent 名称；仅当该块缺失时才使用 `technical-preferences.md`。`specialists: primary=godot-specialist(engine.name) code=godot-gdscript-specialist shader=unset ui=godot-specialist additional=none (project.yaml; unset = skip that specialist)` |
| `review_gate` | 技能自身的 director 门禁和 PHASE-GATE 是否在解析后的 `review_mode` 下运行（`director-gates.md`）：`solo` 无，`lean` 仅 PHASE-GATE，`full` 全部。`review_gate: skill-gates=skip phase-gates=run (review_mode lean, rigor:standard; a --review flag overrides)` |
| `input_methods` | 来自 `platform` 块的输入方式，每种只列一次：当 `PC` 或 `Web` 是目标时列出 keyboard/mouse，当 gamepad 和 touch 的支持为 Full 或 Partial 时列出它们，再加上主输入方式，其中 `Keyboard`、`Controller` 或 `Touchscreen` 这样的主输入方式分别读作 keyboard/mouse、gamepad 或 touch；否则使用 `technical-preferences.md` 的 Input Methods 行。`input_methods: keyboard/mouse, gamepad (project.yaml platform; primary: Gamepad)` |
| `perf_budgets` | 四个 `performance.*` 预算（`target_framerate`、`frame_budget_ms`、`draw_call_limit`、`memory_ceiling_mb`），仅来自 `project.yaml`：它们不可在本地覆盖。`perf_budgets: target_framerate=60 frame_budget_ms=16.67 draw_call_limit=unset memory_ceiling_mb=unset (project.yaml)` |
| `engine_row` | `.claude/engines/engines.tsv` 中该引擎的行：解析后的代码根和测试根（`engine.code_root` 和 `engine.test_root` 胜过该行；坏值为 `invalid(<why>)`）、资源根和四个默认命令，表中没有处为 `-`。表中未命名的引擎，或没有引擎时，不从该表读取任何内容。在技能运行命令时，项目自己的 `commands.*` 仍然胜出。`engine_row: engine=Web(project.yaml) code_root=src(engine.name) test_root=tests(engine.name) asset_root=assets run="npm run dev" build="npm run build" test="npm test" smoke="npm run smoke" (.claude/engines/engines.tsv; - = not in the table)` |

## 失败模式

`resolve_config` **始终以 0 退出，并始终输出完整块。** 以下每种情况都会降级为默认值，并在 `notes:` 中列出：

| 情况 | 行为 |
|---|---|
| `project.yaml` 缺失 | 旧版 → 默认值；`notes: project.yaml absent` |
| `project.yaml` **为空** | 默认值；`notes: project.yaml is EMPTY`。有意与缺失区分 —— 截断的写入或中断的 `/setup-engine` 看起来就是这样 |
| 格式错误的 YAML | 无法解析的键解析为空并继续向下传递 |
| 制表符缩进的行 | 被拒绝，且**行号会在 `notes:` 中列出** |
| CRLF 行尾 | 正确解析（Windows 默认） |
| UTF-8 BOM | 正确解析；BOM 不会污染第一个键 |
| 3 空格缩进 | 正确解析；解析器对缩进宽容 |
| 键存在，值为空 | 视为**未设置**；继续向下传递到下一个来源，绝不落到 `""` |
| 枚举无效的值 | 链继续；被拒绝的值在 `notes:` 中列出 |
| 重复键（两个 `modes:` 块，或同一块中两次 `rigor:`） | 重复块会被**合并**，因此两个块中的每个键都会被读取；被设置两次的键取**最后**的值。在 `notes:` 中连同其行号列出 —— ``duplicate key `modes` (lines 2, 9): read here as one merged block, …`` |
| `project.local.yaml` 没有基础文件 | `validate_local_yaml_base` 消息出现在 `notes:` 中 |
| `project.local.yaml` 中的锁定键 | 一如既往被忽略，但现在会在 `notes:` 中**列出** —— `local: not locally overridable, ignored — modes.rigor (move to project.yaml or delete)` |
| 没有 Python 解释器 | 仅旧版文件和默认值；在 `notes:` 中**明确注明** |
| 完全没有块 | shell 预处理被禁用（`disableSkillShellExecution`）—— 使用上面的默认值表 |
| 本应是块的位置出现任务通知（"Command did not complete within its 120s timeout and was moved to the background"） | 设置行超出了 Claude Code 对技能 `!` 行的 120 秒限制，因为每次进程启动都被拖慢 —— 通常是杀毒软件对项目文件夹的实时扫描。设置是存在的：自行从 `project.local.yaml`、然后 `project.yaml`、然后上面的默认值表读取每个键 |
| 引导行未被批准，或以非零退出 | **不是降级状态 —— 技能根本不会渲染。** 参见上文"为什么恰好是这条命令" |

技能绝不能把缺失的块当作"配置以某种有趣的方式未设置"。它意味着块没有渲染；默认值适用。例外是那条任务通知：超时的是设置行，而不是设置，因此按该行所述读取文件，而不是采用默认值。如果持续发生，请将项目文件夹排除在实时扫描之外。

### 解析时不产生提示的输入

此处 `resolve_config` 遵循固定规则且不发出提示，因此它不会告诉你你写的某些内容未被使用。

| 输入 | 发生什么 | 发出的提示 |
|---|---|---|
| **形状错误** —— 标量位置出现列表（`rigor:` 后跟 `- standard`） | 键解析为空，向下传递到默认值 | **无** |

枚举*无效*的值会被通告（`modes.workflow: 'medium' is not a valid value … — ignored, chain continued`），重复键也会。形状错误则不会：键存在但解析为空，这与值为空的键有意为之的行为相同（上文"键存在，值为空"行），而 `resolve_config` 不区分两者。当某个设置似乎被忽略时，检查文件中其键的结构：键所在行上是一个标量，其下没有列表。`/project-settings` 显示实际生效的值。

合并重复块并取重复键的最后值是此处的固定规则，但大多数其他 YAML 工具只保留最后一个块。请合并重复块，而不是依赖合并行为。

## 为什么不在会话开始时注入

`resolve_config` 也可以安全地从 hook 调用，但会话开始**不会**调用它。该块会在每个会话中消耗 token，无论是否有任何技能需要配置，而且随着 `/project-settings` 的写入落地，它会在会话中途变得过时。按技能正文调用更新鲜，且只在用到的地方加载。会话开始仍会打印解析后的 review mode 和任何 schema 错误，这是人类会读的部分。

## 测试

解析链、旧版读取器、枚举向下传递、块形状以及上述每种失败模式都由 `tests/` 下框架自身的测试套件覆盖，同时还包括 `modes.rigor` 展开及其在两个方向上的优先级。断言了两个容易丢失的属性：

- 本地**读取**范围与 `/project-settings --local` **写入**白名单保持同步。如果它们漂移，`/project-settings` 会接受并显示一个随后被每个技能忽略的值。
- 展开是*可达的*（`/start` 会询问它）且*可读的*（`/project-settings` 报告派生值而非 "(not set)"）。一个正确但无人被询问、也无任何视图显示的展开将毫无价值。
