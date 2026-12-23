---
name: project-settings
description: "Shows or changes a project setting and where its value comes from. Use to check or set one."
argument-hint: "[key | key=value | --local key=value]"
user-invocable: true
allowed-tools: Read, Glob, Grep, Write, Edit, AskUserQuestion, Bash(bash "*/.claude/skills/project-settings/../../hooks/yaml-helper.sh" resolve_setting *), Bash(bash "*/.claude/skills/project-settings/../../hooks/yaml-helper.sh" get_yaml_key *), Bash(bash "*/.claude/skills/project-settings/../../hooks/yaml-helper.sh" validate_yaml_enum *), Bash(bash "*/.claude/skills/project-settings/../../hooks/yaml-helper.sh" validate_enum_value *), Bash(bash "*/.claude/skills/project-settings/../../hooks/yaml-helper.sh" is_locally_overridable *), Bash(bash .claude/scripts/config-set.sh *), Bash(grep -B14 '^> ### RESERVED' .claude/docs/effects-map.md), Bash(grep -E '^## ')
model: sonnet
---

# /project-settings — 查看或更改项目配置

管理 `project.yaml`（团队级配置，已提交）和 `project.local.yaml`
（每位开发者的覆盖配置，已被 gitignore）。使用此技能来检查当前
设置或更改它们，而无需手动编辑 YAML。

**自动化模式**：解析 `modes.automation`（`project.local.yaml` →
`project.yaml` → 默认 `collaborative`）。第 4 阶段和第 5 阶段的审批门
遵循 `.claude/docs/automation-modes.md` 中的模式。**注意**：
写入 `project.yaml` 属于 `schema_changes` 决策（默认的
`automation_always_ask` 类别），因此即使在 `autonomous` 模式下，
`/project-settings` 也会确认配置写入，除非用户已将 `schema_changes` 从其
始终询问列表中移除。

## 第 0 阶段：解析参数

确定用户调用的是四种形式中的哪一种：

| 形式 | 模式 |
|------|------|
| `/project-settings`（无参数） | **查看全部**（第 2 阶段） |
| `/project-settings <key>`（单个参数，不含 `=`） | **查看单个**（第 3 阶段） |
| `/project-settings <key>=<value>`（单个参数，含 `=`） | **设置 yaml**（第 4 阶段） |
| `/project-settings --local <key>=<value>`（`--local` 前缀） | **设置本地**（第 5 阶段） |

对于设置 yaml 和设置本地，`<key>` 是点分 YAML 路径（例如
`modes.review_mode`、`testing.strict.logic`），`<value>` 是新值。

**空操作数校验：** 在按 `=` 拆分 `key=value` 操作数之后，如果
`<key>` 或 `<value>` 任一为空，则格式错误——应转到
第 6 阶段（用法），而不是尝试写入。该规则同时适用于
设置 yaml 和设置本地的路由：对于 `--local`，先去掉 `--local` 标记，
然后以相同方式检查剩余操作数（因此 `/project-settings --local =foo`
和 `/project-settings --local key=` 都会转到第 6 阶段）。

任何其他不匹配上述四种形式的内容 → 第 6 阶段（用法）。

## 第 1 阶段：加载辅助脚本

四个子命令都需要 `yaml-helper.sh`。将每次辅助调用作为单独的
普通命令运行：

```bash
bash "${CLAUDE_SKILL_DIR}/../../hooks/yaml-helper.sh" <helper call>
```

`<helper call>` 是下面各阶段所命名的函数，例如
`resolve_setting modes.review_mode` 或 `validate_yaml_enum project.yaml`。
辅助脚本会自行切换到项目根目录，因此当会话在子文件夹中启动时，
这些 `project.yaml` 和 `project.local.yaml` 参数也能正确解析，并且它会保留
函数的退出状态。`is_locally_overridable` 还会打印其 `0` 或 `1`。请完全按所示方式运行该调用：不要 `source` 该
文件，不要用 `cd ... &&` 包裹它，也不要追加 `; echo $?`。此技能仅预先批准
普通形式，复合命令每次都会询问用户。

如果 `.claude/hooks/yaml-helper.sh` 缺失，则这不是 Claude Code Game Studios 项目。
报告错误并退出。

## 第 1b 阶段：保留设置检测

有些设置已有完整文档且可设置，但**没有任何技能
或钩子读取它们**——设置它们不会改变任何东西。**此技能必须说明这一点。**
返回普通的成功会让用户合理地认为该设置所描述的行为现在已被强制执行——
无障碍等级正是促使加入此提示的案例。（此处故意不点名该键；见下方说明。）
该横幅仅存在于
`.claude/docs/effects-map.md` 中，而配置项目的人永远不会打开它。一个不起作用的设置绝不能看起来
与一个正常工作的设置完全一样——`.claude/rules/skill-authoring.md` 义务 3。

推导该集合；不要硬编码它（义务 5）：

```bash
grep -B14 '^> ### RESERVED' .claude/docs/effects-map.md | grep -E '^## '
```

**匹配横幅标题（`> ### RESERVED`），绝不要匹配单独的单词 "RESERVED"。**
`platform.cert_tier` 的章节在正文中*提到*该横幅，以记录它曾带有该横幅，
后来成为有效设置。更宽松的匹配会把一个正常工作的设置重新报告为失效——
这种方向会低估框架的功能，这也是失效设置门禁同时断言两个方向的原因。

一个标题可能命名**两个由 " and " 连接的键**——按该分隔符拆分，以便
两者都被捕获，否则第二个会悄悄逃出集合。令
`RESERVED_SET` 为结果。

> 故意不点名这些键。失效设置门禁断言
> 允许列表中的设置**没有**读取者，并且它会统计任何拼出该键的技能
> 文件。在这里点名它们以说明拆分方式，会使
> `/project-settings` 被登记为两个无人读取的设置的读取者，门禁
> 就会失败——这是正确的。在解释为何不要使用某个失效路径时把它拼写出来，也会触发同样的警报。请改写措辞，而不是添加豁免：
> 严格性正是重点，因此不要为了把示例说得更清楚而重新引入这些字面名称。

绝不要拒绝写入保留键。存储用户想要的值是
合理的；*静默地*存储它才是缺陷。

## 第 2 阶段：查看全部模式

（无参数时）

1. 确认 `project.yaml` 存在。如果缺失，报告：
   > "未找到 `project.yaml`——运行 `/start` 创建一个。"
   然后退出。

2. 检查 `project.local.yaml` 是否存在。

3. 运行 `validate_yaml_enum project.yaml` 并捕获任何错误。
   如果 `project.local.yaml` 存在，也运行 `validate_yaml_enum project.local.yaml`。
   为每个错误标记其来源文件，以便用户区分。

4. **枚举叶子节点。** 将两个 YAML 文件作为
   文本读取。遍历每个文件的结构，将每个叶子键收集到
   去重后的点分路径列表中。叶子是 `key: value`
   行，其值非空（标量或内联数组）——而不是引入嵌套映射的
   父块。按文件保持插入顺序；合并时追加 `project.local.yaml` 中
   尚未从 `project.yaml` 出现的叶子。结果列表就是
   要显示的叶子集合。

   **然后追加 rigor 系列**——`modes.rigor`、`modes.workflow`、
   `docs.density`、`qa.level`、`modes.story_granularity`、`modes.review_mode`、
   `team.size`——对于合并列表中尚未包含的这七个中的任何一个。这些通常不是两个文件中的叶子：`modes.rigor` 有
   终端默认值，其他六个由 rigor 展开提供
   （`modes.review_mode` 和 `team.size` 在本地设置时也可能作为文件叶子出现，
   但仍必须追加，以便显示它们的*派生*值）。仅枚举
   文件叶子会恰好隐藏用户刚刚选择的设置，而这是唯一旨在显示它们的
   视图。

5. **对于每个叶子**，执行三次读取和一次检查：
   - `resolve_setting <path>` → `<value>`、TAB、`<source>`。这会遍历
     整条链（`project.local.yaml` → `project.yaml` → 旧版文件 →
     `rigor` 展开 → 默认值），因此它是唯一能报告
     派生值或说明其来源的读取。
   - `get_yaml_key project.yaml <path>` → 仅 yaml 的值（仅在需要
     显示本地覆盖所遮蔽的内容时使用）
   - `is_locally_overridable <path>` → 0（可覆盖）或 1（锁定）

   根据 `<source>` 计算**来源注释**：

   | `<source>` | 注释 |
   |---|---|
   | `project.local.yaml`，仅 yaml 的值非空 | `(LOCAL OVERRIDE — yaml has: <yamlvalue>)` |
   | `project.local.yaml`，仅 yaml 的值为空 | `(project.local.yaml)` |
   | `project.yaml` | `(project.yaml)` |
   | 旧版文件路径（例如 `production/review-mode.txt`） | `(<path>, legacy)` |
   | `rigor:<level>` | `(derived from rigor: <level>)` |
   | `default` | `(default)` |
   | `unset` | 跳过该叶子（不打印未设置的键） |

   当 `is_locally_overridable` 返回 1 时，在注释后追加 `, locked`。

   **当叶子在 `RESERVED_SET`（第 1b 阶段）中时追加 `, reserved`**，并在
   块下方打印此行图例：

   ```
   reserved = stored, but nothing reads it. Setting it changes
   no behaviour today.
   ```

   > **所有四个阶段都必须带有保留标记——查看单个、查看全部，
   > 以及两条写入路径。** 标记查看单个和写入路径，却让
   > 查看全部——**此技能最常用的形式**——不加标记，意味着设置了保留键的用户
   > 会在大多数人实际运行的视图中，看到它与其他正常工作的设置并列，并带有普通的
   > `(project.yaml)` 注释。保护全部四个：查看单个和查看全部是孪生视图，
   > 正如两条写入路径一样。

6. **打印**，按顶层章节（`framework`、`modes`、
   `engine` 等）分组，顺序为叶子首次出现的顺序。分组由点分路径决定，
   而不是由叶子来自哪个文件决定——例如 `modes.automation` 归入 `modes:` 下，
   即使只有 `project.local.yaml` 定义了它。在每个章节内，将叶子缩进
   2 个空格；对子块进一步嵌套（例如 `testing.strict.*`）。
   示例输出：

```
project.yaml: present
project.local.yaml: present

Schema validation: ok

Effective config:

framework:
  version: 1.3.0            (project.yaml, locked)

modes:
  review_mode: lean         (project.yaml)
  automation: autonomous    (LOCAL OVERRIDE — yaml has: collaborative)
  rigor: full               (project.yaml, locked)
  workflow: full            (derived from rigor: full, locked)
  story_granularity: fine   (derived from rigor: full, locked)

docs:
  density: terse            (project.yaml, locked)

qa:
  level: full               (derived from rigor: full, locked)

engine:
  name: Godot               (project.yaml, locked)
  version: 4.7              (project.yaml, locked)

testing:
  strict:
    logic: false            (LOCAL OVERRIDE — yaml has: true)
    integration: true       (project.yaml)

locked = cannot be overridden in project.local.yaml (project-wide setting).
It does NOT mean fixed: a derived value can still be set explicitly with
/project-settings <key>=<value>, and an explicit value wins over rigor.
```

只要任何渲染行带有 `locked`，就在配置块之后打印这两行图例。
没有它，用户会把 `locked` 理解为“不可变”，并得出结论认为由 rigor 派生的旋钮
无法更改——这与第 3 阶段的查看单个对同一旋钮的说明（“显式值优先于
rigor”）相反。两个视图绝不能对同一旋钮的可变性留下相互矛盾的印象。

上面的 `docs.density` 行使优先级规则变得可见：显式的
`project.yaml` 值始终优先于 `rigor` 原本会派生的级别，因此
“全面但紧凑”仍然可以表达。

如果存在模式错误，请在有效配置块之前以这种形式打印它们：

```
Schema validation: ERRORS
  [project.yaml] modes.review_mode: 'chaotic' is not a valid value (expected: full|lean|solo)
  [project.local.yaml] engine.name: 'Pygame' is not a valid value (expected: Godot|Unity|Unreal|Web)
```

## 第 3 阶段：查看单个模式

（单个参数，不含 `=` 时）

**如果 `<key>` 在 `RESERVED_SET` 中，请在值块之前打印此内容**——在上方，
而不是下方。值下方的警告读起来像是对正常工作的设置的脚注：

> **`<key>` 是保留项——没有任何东西读取它。** 下面的值会被存储；它
> 今天不会改变任何行为。

令 `<key>` 为参数。执行四次读取：

1. `resolve_setting <key>` → `<value>`、TAB、`<source>`（有效值 + 来源）
2. `get_yaml_key project.yaml <key>` → 仅 yaml 的值
3. `get_yaml_key project.local.yaml <key>` → 仅本地的值（文件不存在时跳过）
4. `is_locally_overridable <key>` → 0（可覆盖）或 1（锁定）

根据 `<source>` 确定**来源**（与第 2 阶段步骤 5 相同的表）
以及**本地覆盖**状态：
- 如果仅本地的值非空，则为 `yes`
- 否则为 `no`

打印：

```
<key>

  Effective value: <effective-value or "(not set)" if <source> is unset>
  Source: <project.yaml | project.local.yaml | project.local.yaml (overrides project.yaml) | derived from rigor: <level> | default>
  Locally overridden: <yes | no>
  Whitelist: <"can be locally overridden" if is_locally_overridable returned 0, else "locked — project-wide">
```

当两个文件都设置了该键（LOCAL OVERRIDE 情况）时，在 Source 下再添加两行：

```
  project.yaml value: <yamlvalue>
  project.local.yaml value: <localvalue>
```

当 `<source>` 为 `rigor:<level>` 时，在 Source 下添加一行，以便用户
知道该值可设置以及如何设置：

```
  Set explicitly with: /project-settings <key>=<value>   (an explicit value wins over rigor)
```

当有效值为空（该键在任何地方都未设置）时，仅打印：

```
<key>

  Effective value: (not set)
  Locally overridden: no
  Whitelist: <"can be locally overridden" | "locked — project-wide">
```

## 第 4 阶段：设置 yaml 模式

（`<key>=<value>`，不含 `--local` 时）

1. **模式校验**：调用 `validate_enum_value <key> <value>`。如果
   它返回 1，则将 stderr 行原样显示给用户
   （`Invalid value '<value>' for '<key>'. Allowed: ...`），技能
   在不写入的情况下退出。如果它返回 0，则该值有效
   或该键没有枚举约束——继续。

1b. **已知键检查**：如第 1 阶段那样从项目根目录运行
   `bash .claude/scripts/config-set.sh <key> <value> --dry-run`，并读取其
   `known` 行。如果显示 `yes`，继续。如果显示 `no`，Claude Code Game Studios 中没有任何东西读取
   该键，因此写入它不会改变任何东西；这通常是拼写错误。先不要
   写入：说明这一点，并使用问题工具询问，选项为
   `Use <nearest> instead`（仅当该行以 `nearest: <key>` 结尾时）、
   `Write <key> anyway`、`Cancel`。仅在明确选择后继续；如果选择
   `Use <nearest> instead`，则用该键重新开始此阶段。跳过或
   空回答则取消。

2. **保留警告**：如果 `<key>` 在 `RESERVED_SET`（第 1b 阶段）中，请在
   审批提示之前打印：
   > "注意：`<key>` 是保留项——没有技能或钩子读取它，因此设置它不会
   > 改变任何行为。无论如何，你的值都会被存储。"

   然后照常继续到审批门。第 5 阶段带有相同的
   警告。只在一条写入路径上警告而不在另一条上警告，会留下通往同一结果的静默路径，
   而这正是此防护要防止的失败。

3. **遮蔽警告**：读取 `get_yaml_key project.local.yaml <key>`。如果
   它返回非空值，请在审批提示之前打印：
   > "注意：此设置当前在 `project.local.yaml` 中被本地覆盖（值：`<localvalue>`）。写入 `project.yaml` 不会改变你的有效值。"

4. **审批门**：使用问题工具询问：
   - 提示：``Set `<key>=<value>` in `project.yaml`?``
   - 选项：`[A] Yes, write` / `[B] No, cancel`

   当 `<key>` 为 `engine.name` 时，同一次写入会将 CLAUDE.md 的
   `ENGINE-REFERENCE-IMPORT` 行指向 `@docs/engine-reference/<engine>/VERSION.md`
   （该值的第一个单词，小写），当尚无标记时将其插入标记注释的结束 `-->` 之后，
   这样就不会有会话加载另一个引擎的参考：在提示中也提及 `CLAUDE.md`。引擎的其余部分（其
   版本、文件夹和 Technology Stack）属于 `/setup-engine`：用一行说明这一点。

5. **写入**：就地编辑 `project.yaml`。编辑策略取决于
   `project.yaml` 中已存在的内容：

   **情况 A——键存在**：读取 `project.yaml`。定位行
   `<lastsegment>: <oldvalue>` 以及紧邻其上方引入其父块的
   行（例如 `modes.review_mode` 的 `modes:`）。
   让编辑的旧文本包含父
   块行加上叶子行，这样即使
   `<lastsegment>: <oldvalue>` 出现在其他地方，匹配也是唯一的。例如对于
   `modes.review_mode=full`：
   ```
   old_string:
     modes:
       review_mode: lean
   new_string:
     modes:
       review_mode: full
   ```

   **情况 B——父块存在，叶子不存在**：找到父块的
   最后一行。以正确的缩进追加新的叶子行，
   使用最后一个现有叶子作为 `old_string`
   锚点。

   **情况 C——父块不存在**：在文件末尾追加新的顶层
   块（确定性——始终在文件末尾，绝不在
   块之间）。使用文件的最后一个非空行
   作为锚点，并在其后追加新块。

   **情况 D——文件结构异常**（存在同名注释掉的键、
   嵌套不明确、YAML 格式错误）：停止并使用问题工具询问：
   > "无法在 `project.yaml` 中为 `<key>` 找到干净的插入点。请告诉我该怎么做。"

6. 确认：``Set `<key>=<value>` in `project.yaml`.``

   **当 `<key>` 为 `modes.rigor` 时**，该写入还会移动其他六个
   旋钮，因此打印它们现在解析出的值——用
   `resolve_setting` 重新读取每一个，而不是背诵展开表，因为其中任何一个
   都可能带有仍然优先的显式值：

   ```
   Set modes.rigor=full in project.yaml. It now supplies:
     modes.workflow: full            (derived from rigor: full)
     docs.density: terse             (project.yaml — explicit, unchanged)
     qa.level: full                  (derived from rigor: full)
     modes.story_granularity: fine   (derived from rigor: full)
     modes.review_mode: full         (derived from rigor: full)
     team.size: studio               (derived from rigor: full)
   ```

## 第 5 阶段：设置本地模式

（`--local <key>=<value>` 时）

1. **白名单检查**：调用 `is_locally_overridable <key>`。
   - 如果它返回 1（锁定），打印一行：
     > ``<key> cannot be locally overridden — it's a project-wide setting. Use `/project-settings <key>=<value>` (no `--local`) to change it for the whole team.``
   - 不写入并退出。

2. **模式校验**：调用 `validate_enum_value <key> <value>`。如果
   它返回 1，原样显示 stderr 消息并在不写入的情况下
   退出。

2a. **已知键检查**：如第 4 阶段步骤 1b，在 `<key>` 之前加上 `--local`：
   如果 `known` 行显示 `no`，在写入前询问，当该行命名了 `nearest:` 键时
   提供该键。

2b. **保留警告**：如果 `<key>` 在 `RESERVED_SET`（第 1b 阶段）中，请在
   审批提示之前打印：
   > "注意：`<key>` 是保留项——没有技能或钩子读取它，因此设置它不会
   > 改变任何行为。无论如何，你的值都会被存储。"

   与第 4 阶段步骤 2 完全相同，且故意如此。两条写入路径都到达
   用户意图的同一记录文件；只警告一条会留下
   `--local` 作为静默路径。

3. **基础检查**：如果 `project.yaml` 不存在：
   > "无法创建 `project.local.yaml`——`project.yaml` 缺失。请先运行 `/start` 创建一个。"
   退出。（根据规范，本地覆盖需要基础文件。）

4. **审批门**：使用问题工具询问：
   - 提示：``Set `<key>=<value>` in `project.local.yaml` (your personal override, gitignored)?``
   - 选项：`[A] Yes, write` / `[B] No, cancel`

5. **写入**：
   - 如果 `project.local.yaml` 不存在，创建它，
     将新设置包裹在其父块中。对于 `--local modes.automation=autonomous` 的最小
     示例：
     ```yaml
     # project.local.yaml — per-developer overrides (gitignored)
     modes:
       automation: autonomous
     ```
   - 如果它存在，使用与第 4 阶段步骤 5 相同的
     情况 A/B/C 策略编辑它。

6. 确认：``Set `<key>=<value>` in `project.local.yaml` (your override).``

## 第 6 阶段：用法

当参数不匹配四种有效形式中的任何一种（或具有
空操作数）时，打印：

```
Usage:
  /project-settings                          — view all effective config
  /project-settings <key>                    — view a single setting
  /project-settings <key>=<value>            — change a setting (project.yaml)
  /project-settings --local <key>=<value>    — change a setting locally
                                       (project.local.yaml, gitignored)

Examples:
  /project-settings modes.review_mode
  /project-settings modes.review_mode=full
  /project-settings --local modes.automation=autonomous
```

## 说明

- 所有 YAML 写入都是就地编辑（现有键和块）或创建新
  文件。该技能不依赖 `yq` 或任何外部 YAML 库。
- 白名单在 `yaml-helper.sh` 中强制执行
  （`is_locally_overridable` 函数）。要扩展它，请编辑
  `_yaml_helper_locally_overridable` 常量——不要在此处复制该列表。
- **派生值不存储在任何地方。** `modes.workflow`、`docs.density`、
  `qa.level`、`modes.story_granularity`、`modes.review_mode` 和 `team.size` 没有
  终端默认值；当没有文件设置它们时，它们的值来自 `yaml-helper.sh` 中的 `modes.rigor`
  展开（`_yaml_helper_rigor_expansion`）。通过 `resolve_setting` 报告它们——
  `get_yaml_key` 读取会返回空，并会将它们渲染为 "(not set)"，而实际上每个
  技能都在基于真实值行动。
- 模式校验的枚举常量在 `yaml-helper.sh`
  （`_yaml_helper_enums`）中。`validate_enum_value` 是用于待写入的
  单键校验器；`validate_yaml_enum` 校验整个
  文件（由 `session-start.sh` 使用）。
- `project.local.yaml` 已被 gitignore。这些
  覆盖永远不会传播给队友。
- 关于针对给定游戏类型或情况**选择哪个值**——以及何时
  建议更改——请参阅 `.claude/docs/settings-guidance.md`（建议预设
  + 更改触发条件）。`effects-map.md` 说明每个设置的作用；该文档说明该选哪个。
