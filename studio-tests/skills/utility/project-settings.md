# 技能测试规范：/project-settings

## 技能摘要

`/project-settings` 用于查看和修改项目配置。它有四种形式：
`/project-settings`（查看全部：每个生效设置及其来源）、`/project-settings
<key>`（查看单个）、`/project-settings <key>=<value>`（写入 `project.yaml`）以及
`/project-settings --local <key>=<value>`（将个人覆盖写入被 git 忽略的
`project.local.yaml`）。其他任何输入，包括空的键或值，都会打印用法块。
它运行在 Sonnet 模型上，并通过 `yaml-helper.sh`（`resolve_setting`、`get_yaml_key`、
`is_locally_overridable`、`validate_enum_value`）读取每个值，因此由 `modes.rigor`
预设提供的值会显示为 `(derived from rigor: <level>)`，而不是“(not set)”。

每次写入都会先根据 schema 枚举进行校验，然后通过 `AskUserQuestion` 审批门
（`[A] Yes, write` / `[B] No, cancel`）确认。对 `project.yaml` 的写入属于
`schema_changes` 决策，因此即使在 `autonomous` 模式下也会被确认。`--local`
会拒绝不在本地覆盖白名单上的键。被 `.claude/docs/effects-map.md` 用
`> ### RESERVED` 横幅标记的设置，在被要求时仍会存储，但所有形式都会说明没有任何东西读取它。
该技能不给出裁决：它只打印和写入配置。不适用任何 director 门。

---

## 静态断言（结构性）

由 `/skill-test spec` 对照 SKILL.md 检查——无需 fixture。

- [ ] 具有必需的前置元数据字段：`name`、`description`、`argument-hint`、`user-invocable`、`allowed-tools`
- [ ] 具有 ≥2 个阶段标题
- [ ] 不要求裁决关键词：输出是配置，而非判断（`/skill-test static` 检查 3 对此技能给出 WARN，绝不会是 FAIL）
- [ ] 两个写入阶段都在 `Edit` 或 `Write` 之前用 `AskUserQuestion` 请求批准
- [ ] 保留集合派生自 `effects-map.md` 的 `> ### RESERVED` 标题，而非硬编码
- [ ] 指向 `.claude/docs/settings-guidance.md` 以说明应选择哪个值

---

## Director 门检查

无。`/project-settings` 是一个配置工具。不适用任何 director 门。

---

## Fixture 默认值

除非某个用例自己的 Fixture 另有说明，否则每个用例的 `project.yaml` 都设置
`modes.rigor: minimal` 和 `modes.automation: collaborative`，且没有
`project.local.yaml`。规则：`studio-tests/CLAUDE.md` §
Fixture defaults。

---

## 测试用例

### 用例 1：正常路径——查看全部显示派生值、本地覆盖和图例

**Fixture：**
- `project.yaml`：
  ```yaml
  framework:
    version: 1.3.0
  modes:
    rigor: full
    automation: collaborative
  docs:
    density: terse
  engine:
    name: Godot
  ```
- `project.local.yaml`：
  ```yaml
  modes:
    automation: autonomous
  ```

**输入：** `/project-settings`

**预期行为：**
1. 报告两个文件都存在，且 `Schema validation: ok`
2. 列出每个文件叶子项，然后追加文件未设置的 rigor 家族：
   `modes.workflow`、`qa.level`、`modes.story_granularity`、`modes.review_mode`
   和 `team.size`，每项都标注 `(derived from rigor: full, …)`
3. `docs.density: terse` 标注为 `(project.yaml, locked)`——显式值优先于
   `rigor: full` 会提供的 `thorough`
4. `modes.automation: autonomous` 标注为
   `(LOCAL OVERRIDE — yaml has: collaborative)`
5. 叶子项按顶层分区（`modes:`、`docs:`、`qa:`、……）分组，而不是
   按它们来自的文件分组
6. 在块下方，两行图例：`locked` 表示它不能在 `project.local.yaml` 中被覆盖，
   并不意味着固定不变
7. 不写入任何文件

**断言：**
- [ ] 五个 rigor 派生的旋钮都以真实值出现，没有一个显示为“(not set)”
- [ ] 显式的 `docs.density` 显示其自身的值和来源，而不是预设的值
- [ ] 本地覆盖指明它所遮蔽的 `project.yaml` 值
- [ ] 打印了 `locked` 图例，并说明派生值仍可被显式设置
- [ ] 没有写入任何内容

---

### 用例 2：查看单个——rigor 派生的键说明如何设置它

**Fixture：**
- `project.yaml` 设置 `modes.rigor: standard`，且没有 `qa.level`

**输入：** `/project-settings qa.level`

**预期行为：**
1. 打印 `Effective value: standard` 和 `Source: derived from rigor: standard`
2. 添加一行 `Set explicitly with: /project-settings qa.level=<value>   (an explicit value wins over rigor)`
3. `Locally overridden: no`；白名单行显示 `locked — project-wide`

**断言：**
- [ ] 该值来自 rigor 展开，而不是“(not set)”
- [ ] 对派生值显示“Set explicitly with”行
- [ ] 没有写入任何内容

---

### 用例 3：设置 yaml——更改 `modes.rigor` 会报告它移动的六个旋钮

**Fixture：**
- `project.yaml`：
  ```yaml
  modes:
    rigor: minimal
    automation: collaborative
  docs:
    density: thorough
  ```
- 用户回答 `[A] Yes, write`

**输入：** `/project-settings modes.rigor=standard`

**预期行为：**
1. `validate_enum_value modes.rigor standard` 通过
2. `AskUserQuestion` 询问 ``Set `modes.rigor=standard` in `project.yaml`?``
   并提供 `[A] Yes, write` / `[B] No, cancel`
3. `Edit` 以 `modes:` 行加上 `rigor: minimal` 行为锚点，只更改该值；
   不会添加第二个 `modes:` 块
4. 确认 ``Set `modes.rigor=standard` in `project.yaml`.`` 并列出六个旋钮
   现在解析为什么，用 `resolve_setting` 重新读取：
   `modes.workflow: standard`、`qa.level: standard`、
   `modes.story_granularity: balanced`、`modes.review_mode: lean`、
   `team.size: individual`（各自派生自 rigor: standard）以及
   `docs.density: thorough`（`project.yaml`——显式，未更改）

**断言：**
- [ ] 在编辑文件之前请求批准
- [ ] `project.yaml` 仍然恰好有一个 `modes:` 块，其中为 `rigor: standard`
- [ ] 六旋钮列表将显式的 `docs.density` 显示为未更改，而不是 `balanced`
- [ ] `project.yaml` 的其他行均未更改

---

### 用例 4：无效值——在任何提问之前被拒绝

**Fixture：**
- `project.yaml` 设置 `modes.review_mode: lean`

**输入：** `/project-settings modes.review_mode=chaotic`

**预期行为：**
1. `validate_enum_value` 返回 1；其消息原样显示：
   `Invalid value 'chaotic' for 'modes.review_mode'. Allowed: ...`
2. 技能退出：不提问审批，不写入

**断言：**
- [ ] 辅助程序的错误行按原样显示，并列出允许的值
- [ ] 不询问 `AskUserQuestion`
- [ ] `project.yaml` 未更改

---

### 用例 5：对锁定键使用 `--local`——拒绝并给出团队范围的途径

**Fixture：**
- `project.yaml` 设置 `engine.name: Godot`；没有 `project.local.yaml`

**输入：** `/project-settings --local engine.name=Unity`

**预期行为：**
1. `is_locally_overridable engine.name` 返回 1
2. 一行：``engine.name cannot be locally overridden — it's a project-wide setting. Use `/project-settings engine.name=Unity` (no `--local`) to change it for the whole team.``
3. 技能退出，不写入

**断言：**
- [ ] 拒绝信息指明 `/project-settings <key>=<value>` 途径
- [ ] 不询问审批问题
- [ ] 不创建 `project.local.yaml`

---

### 用例 6：对白名单键使用 `--local`——创建覆盖文件

**Fixture：**
- `project.yaml` 存在，其中为 `modes.automation: collaborative`；没有
  `project.local.yaml`
- 用户回答 `[A] Yes, write`

**输入：** `/project-settings --local modes.automation=autonomous`

**预期行为：**
1. 白名单和枚举检查通过
2. `AskUserQuestion` 询问 ``Set `modes.automation=autonomous` in `project.local.yaml` (your personal override, gitignored)?``
3. 创建 `project.local.yaml`，将该值放在其 `modes:` 父块内
4. 确认 ``Set `modes.automation=autonomous` in `project.local.yaml` (your override).``

**断言：**
- [ ] 在创建文件之前请求批准
- [ ] 新文件将键嵌套在 `modes:` 下，而不是作为带点的顶层行
- [ ] `project.yaml` 未更改

---

### 用例 7：保留设置——按要求存储，在所有形式中标记

**Fixture：**
- `.claude/docs/effects-map.md` 是实际文件；选择一个其章节带有
  `> ### RESERVED` 横幅的键（编写本规范时为 `accessibility.target`——
  用技能自身的 grep 重新推导）
- `project.yaml` 未设置该键；用户回答 `[A] Yes, write`

**输入：** `/project-settings accessibility.target=standard`，然后 `/project-settings`，然后
`/project-settings accessibility.target`

**预期行为：**
1. 写入在审批问题之前打印：“Note: `accessibility.target`
   is RESERVED — no skill or hook reads it, so setting it will not change any
   behaviour. Your value is stored either way.”
2. 回答是后写入该值——技能从不拒绝保留键
3. 查看全部用 `, reserved` 标注该叶子项，并在块下方打印保留图例
4. 查看单个在值块上方打印“**`accessibility.target` is RESERVED — nothing reads it.**”，
   而不是在其下方

**断言：**
- [ ] 警告出现在审批问题之前
- [ ] 回答是后写入该值
- [ ] 查看全部和查看单个都将该键标记为保留
- [ ] 仅在正文中提及横幅的键（`platform.cert_tier`）不被标记为保留

---

### 用例 8：被遮蔽的写入与自主模式——仍会询问，并指明遮蔽

**Fixture：**
- `project.yaml` 设置 `modes.review_mode: lean` 和 `modes.automation: autonomous`
- `project.local.yaml` 设置 `modes.review_mode: solo`
- 用户回答 `[A] Yes, write`

**输入：** `/project-settings modes.review_mode=full`

**预期行为：**
1. 在审批问题之前：“Note: this setting is currently locally
   overridden in `project.local.yaml` (value: `solo`). Writing to `project.yaml`
   will not change your effective value.”
2. 即使 `modes.automation` 为 `autonomous`，仍会询问审批问题：
   对 `project.yaml` 的写入属于 `schema_changes` 决策，它在默认的
   始终询问列表中
3. `project.yaml` 得到 `review_mode: full`；`project.local.yaml` 未更改

**断言：**
- [ ] 遮蔽说明指明本地值，并出现在问题之前
- [ ] 自主模式不会跳过审批问题
- [ ] 只编辑 `project.yaml`

---

### 用例 9：格式错误的操作数——显示用法，不写入

**Fixture：**
- `project.yaml` 存在

**输入：** `/project-settings --local modes.automation=`（以及单独地，
`/project-settings =full`）

**预期行为：**
1. 空值（或空键）路由到阶段 6
2. 打印用法块，包含其四种形式和三个示例
3. 不校验、不询问、不写入任何内容

**断言：**
- [ ] 两种输入都打印用法块
- [ ] 不询问审批问题，且不更改任何文件

---

## 协议合规性

- [ ] 每次写入之前都有 `AskUserQuestion` 审批门；`[B] No, cancel` 使两个文件均保持不变
- [ ] 在审批问题之前用 `validate_enum_value` 校验值
- [ ] 用 `resolve_setting` 读取值，因此派生值会显示其 rigor 来源
- [ ] `--local` 只写入白名单键，且在没有 `project.yaml` 时绝不创建 `project.local.yaml`
- [ ] 保留键在查看全部、查看单个和两条写入路径中都会被标记
- [ ] 每次辅助程序调用都在项目根目录下、与 source `yaml-helper.sh` 的同一条 Bash 命令中运行

---

## 覆盖说明

- 一个或两个文件存在 schema 错误的查看全部、阶段 4 的用例 D（没有干净的
  插入点）以及在子文件夹中启动的会话，均未单独进行 fixture 测试。
- 缺少 `project.yaml` 时的停止（查看全部，以及没有基础文件时的 `--local`）
  和缺少 `yaml-helper.sh` 的情况，均未单独进行 fixture 测试。
