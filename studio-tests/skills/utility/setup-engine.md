# 技能测试规范：/setup-engine

## 技能摘要

`/setup-engine` 用于固定项目的引擎、版本和语言。它接受
`[engine]`、`[engine] [version]`、`refresh`、`upgrade [old] [new]`，或不带
参数以进行引导式选择：已有项目保留其引擎，而未指定引擎的新项目会优先提供
Web 选项。对于 Godot，它会先询问使用哪种语言（GDScript、C#
或 Both），然后再显示技术栈。随后它会：

- 在询问"May I write these engine settings to `CLAUDE.md`?"之后，将技术栈和
  `ENGINE-REFERENCE-IMPORT` 行写入 `CLAUDE.md`
- 在用户批准所呈现的默认值之后，填充 `.claude/docs/technical-preferences.md`
  （遗留镜像：命名约定、专家路由表、输入/平台、性能预算）
- 在询问"May I write the `engine`, `specialists`, `naming`, and `commands` blocks to `project.yaml`?"之后，
  将 `engine`、`specialists`、`naming` 和 `commands` 块双重写入
  `project.yaml`——主配置存储
- 更新或创建 `docs/engine-reference/<engine>/`，为 Godot 搭建
  `project.godot` 脚手架（绝不为 Unity 或 Unreal 搭建），并用
  `project-coherence.sh` 读回所有内容

重新运行时，它会就地编辑现有的 `project.yaml` 块，而不是复制它们。不适用任何
总监门禁。当引擎配置完成时，结论为 COMPLETE。

---

## 静态断言（结构性）

由 `/skill-test spec` 对照 SKILL.md 检查——无需夹具。

- [ ] 具有必需的前置元数据字段：`name`、`description`、`argument-hint`、`user-invocable`、`allowed-tools`
- [ ] 具有 ≥2 个阶段标题
- [ ] 包含结论关键词：COMPLETE
- [ ] 在写入 `CLAUDE.md` 之前以及写入 `project.yaml` 块之前包含"May I write"措辞
- [ ] 具有下一步交接（第 12 节按 `/next-step` 的顺序打印一个 Next-Steps 列表：尚无游戏时 `/prototype` 排第一，studio 模式在 `standard` 和 `full` 下添加）

---

## 总监门禁检查

无。`/setup-engine` 是一个技术配置技能。不适用任何总监门禁。

---

## 夹具默认值

除非某个用例自己的夹具另有说明，否则每个用例的 `project.yaml` 都设置
`modes.rigor: minimal` 和 `modes.automation: collaborative`，且没有
`project.local.yaml`。规则：`studio-tests/CLAUDE.md` §
夹具默认值。

---

## 测试用例

### 用例 1：Godot 4 + GDScript——完整引擎配置

**夹具：**
- `project.yaml` 没有 `engine` 块；`technical-preferences.md` 仅包含占位符
- 没有 `design/gdd/game-concept.md`，也没有 `design/game-brief.md`
- `docs/engine-reference/godot/VERSION.md` 已固定为 4.7
- 仓库根目录没有 `project.godot`；用户批准每一次写入

**输入：** `/setup-engine godot 4.7`

**预期行为：**
1. 完整规范模式：跳过第 2 节的引导式选择
2. 技能询问 Godot 语言问题（A GDScript / B C# / C Both）；用户选择 GDScript
3. 技能显示技术栈并询问"May I write these engine settings to `CLAUDE.md`?"
4. 呈现技术偏好，包含 GDScript 命名（文件和变量使用 snake_case）以及 A3 路由表：
   `.gd` → godot-gdscript-specialist，
   `.gdshader` → godot-shader-specialist，`.tscn` → godot-specialist
5. 由于第 2 节从未运行且不存在设计产物，技能会询问
   项目形态问题（2D/3D、是否 Web），而不是根据引擎名称写入
   `Forward+`/`Jolt`
6. `commands.build` 的导出预设会被询问，绝不使用默认值；`commands.test` 是
   gdUnit4 的 `GdUnitCmdTool.gd` 命令
7. 技能询问"May I write the `engine`, `specialists`, `naming`, and `commands` blocks to `project.yaml`?"
8. 第 6 节读取其覆盖表：4.7 超出 Godot 行（约 4.3），因此
   知识风险为 HIGH
9. VERSION.md 已固定为 4.7 → 无需重新生成；仅写入其
   `Installed at pin time` 行，数据来自第 3 节的探测
10. 技能提议创建 `project.godot` 并在创建前询问；结论为 COMPLETE

**断言：**
- [ ] `project.yaml` 中 `engine.name` 为 Godot，`engine.language` 为 GDScript
- [ ] `naming.variables` 和 `naming.files` 为 `snake_case`
- [ ] 路由表包含 `.gd`、`.gdshader` 和 `.tscn` 条目；`specialists.code` 为 `godot-gdscript-specialist`
- [ ] 渲染/物理形态会被询问，而不是根据引擎名称推断
- [ ] 在写入 `CLAUDE.md` 之前以及写入 `project.yaml` 之前都会询问"May I write"
- [ ] 知识风险为 HIGH——第 6 节表的截止时间为 2025 年 5 月，其 Godot 行约为 4.3，与随附的 VERSION.md 一致
- [ ] 结论为 COMPLETE

---

### 用例 2：Unity + C#——Unity 专属配置

**夹具：**
- `technical-preferences.md` 中仅有占位符；`project.yaml` 中没有 `engine` 块
- 用户在被询问时提供版本和构建目标

**输入：** `/setup-engine unity`

**预期行为：**
1. 仅引擎模式：查找版本并与用户确认
2. 不询问语言（Unity 使用 C#）；CLAUDE.md 的 Language 为 `C#`
3. 命名：类/方法使用 PascalCase，私有字段使用 `_camelCase`
4. 路由：`.cs` → unity-specialist，`.shader`/`.shadergraph` → unity-shader-specialist，
   `.unity`/`.prefab` → unity-specialist，`.uxml`/`.uss` → unity-ui-specialist
5. 直接写入 `rendering: URP`、`physics: PhysX`——不询问形态
6. `commands.build` 目标会被询问（不硬编码 `StandaloneLinux64`）；
   `naming.constants` 带有 `# UNVERIFIED` 注释
7. 不搭建 Unity 项目脚手架；告知用户在 Unity Hub 中创建它

**断言：**
- [ ] Engine 字段设置为 Unity，Language 设置为 C#
- [ ] 命名约定反映 C# 约定
- [ ] 路由表包含 `.cs` 和 `.unity` 条目
- [ ] 对 Unity 不询问项目形态问题
- [ ] 不写入任何 Unity 项目文件
- [ ] 结论为 COMPLETE

---

### 用例 3：Unreal——以 C++ 为主，Blueprint 路由到其专家

**夹具：**
- 仅有占位符；用户从未说明项目以 Blueprint 为主
- 会话在 Windows 上运行（`uname -s` 既不是 `Linux` 也不是 `Darwin`），因此适用 Windows 的 `commands` 块

**输入：** `/setup-engine unreal 5.8`

**预期行为：**
1. 主语言问题默认为 C++，因此 CLAUDE.md 的 Language 读作
   `C++ (primary), Blueprint (gameplay prototyping)`——该行跟随
   回答，若回答以 Blueprint 为主则会写入
   `Blueprint (primary), C++ where needed`
2. `project.yaml` 得到 `engine.language: "C++"`（仅当项目以 Blueprint 为主时才为 Blueprint）
3. 路由：`.uasset` BP 类 → ue-blueprint-specialist；`.umap`/`.uasset` → unreal-specialist；
   `specialists.additional` 包含 ue-blueprint-specialist
4. `commands` 以单引号标量形式写入，位于
   `# TODO: confirm these` 注释之下；记录 `engine.path`
5. 性能预算通过 `AskUserQuestion` 询问（设置默认值 / 保留
   `[TO BE CONFIGURED]`），而不是预先填充
6. 不搭建 `.uproject` 脚手架；结论为 COMPLETE

**断言：**
- [ ] Engine 字段设置为 Unreal Engine 5.8，`engine.language` 为 `C++`
- [ ] 路由表包含 `.uasset` 和 `.umap` 条目
- [ ] 为 Blueprint 图表分配 ue-blueprint-specialist
- [ ] `commands` 带有 `# TODO: confirm these` 注释
- [ ] 结论为 COMPLETE

---

### 用例 4：在已配置项目上重新运行——块就地编辑

**夹具：**
- `project.yaml` 已有 `engine`（Godot 4.7）、`specialists`、`naming`、
  `modes` 块，以及一个缺少 `smoke` 键的 `commands` 块
- 仓库根目录存在 `project.godot`
- `docs/engine-reference/godot/VERSION.md` 固定为 4.7

**输入：** `/setup-engine godot 4.7`

**预期行为：**
1. 技能在编辑 `project.yaml` 之前先读取它
2. 每个现有块就地编辑；`commands.smoke` 被添加到
   部分块中；不追加任何块的第二份副本
3. `modes` 以及所有其他非引擎块保持不变
4. 不覆盖现有的 `project.godot`——技能会说明这一点并跳过
5. VERSION.md 固定相同版本 → 无需重新生成：Engine Version、
   Project Pinned 和 Last Docs Verified 保持原样，仅写入
   `Installed at pin time` 行，内容为第 3 节的探测结果
6. 结论为 COMPLETE

**断言：**
- [ ] `project.yaml` 中没有块被复制，且缺失的 `commands.smoke` 键被添加
- [ ] `modes`（以及所有其他非引擎内容）保持不变
- [ ] `project.godot` 未被覆盖
- [ ] 对于相同版本的固定，Engine Version、Project Pinned 和 Last Docs Verified 保持不变，且写入 `Installed at pin time`
- [ ] 结论为 COMPLETE

---

### 用例 5：总监门禁检查——无门禁；setup-engine 是实用技能

**夹具：**
- 未配置引擎的全新项目

**输入：** `/setup-engine godot`

**预期行为：**
1. 技能完成完整的引擎配置
2. 任何时刻都不生成总监代理
3. 输出中不出现任何门禁 ID

**断言：**
- [ ] 不调用任何总监门禁
- [ ] 不出现任何门禁跳过消息
- [ ] 结论为 COMPLETE，且无需任何门禁检查

---

### 用例 6：已安装编辑器版本低于所选版本——先询问，再记录

**夹具：**
- 同用例 1；`docs/engine-reference/godot/VERSION.md` 固定为 4.7
- `godot --version` 报告 `4.5.1.stable`
- 用户选择"固定较新版本并稍后升级"

**输入：** `/setup-engine godot 4.7`

**预期行为：**
1. 第 3 节探测已安装编辑器并发现 4.5.1——不匹配
2. 技能说明两个版本并询问，提供三个选项：固定已安装版本、
   固定较新版本并稍后升级，或有意固定较新版本
3. 记录该回答；技能不为用户做选择
4. VERSION.md 已固定为 4.7，因此不重新生成，但其
   `Installed at pin time` 行写入 4.5.1
5. 结论为 COMPLETE

**断言：**
- [ ] 说明两个版本并提供全部三个选项
- [ ] 技能等待用户选择，而不是静默选择
- [ ] `Installed at pin time` 记录 4.5.1——相同版本分支不会跳过它
- [ ] Engine Version、Project Pinned 和 Last Docs Verified 不被重新标记

---

### 用例 7：Godot 不在 PATH 中——探测到的可执行文件写入 `commands.*`

**夹具：**
- 同用例 1，在 Windows 上；`godot --version` 失败——`godot` 不在 `PATH` 中
- 探测找到 `C:/Program Files/Godot/Godot_v4.7.2-stable_win64.exe`，其报告 `4.7.2.stable`
- 用户将导出预设命名为 `Windows Desktop`

**输入：** `/setup-engine godot 4.7`

**预期行为：**
1. 第 3 节从找到的可执行文件读取版本——它不会报告"未安装引擎"
2. `build`、`test`、`run` 和 `smoke` 均以带引号的完整路径开头，作为单引号标量；`build` 用双引号引用其预设：
   `build: '"C:/Program Files/Godot/Godot_v4.7.2-stable_win64.exe" --headless --export-debug "Windows Desktop"'`
3. `test` 在路径之后保留 `--remote-debug tcp://127.0.0.1:0` 和 gdUnit4 运行器参数
4. `engine.path` 记录该可执行文件
5. 结论为 COMPLETE

**断言：**
- [ ] 没有任何 `commands.*` 值使用裸 `godot`
- [ ] 每个 Godot 命令值都是单引号标量，且没有一个同时包含两种引号
- [ ] `engine.path` 记录编辑器可执行文件
- [ ] 变体——探测未找到任何内容且用户不知道 Godot 在哪里：裸 `godot` 保留在 `# TODO: godot is not on PATH here` 注释之下，且技能说明在设置路径之前命令将无法运行

---

### 用例 8：被跳过的问题不是回答

**夹具：**
- 全新项目：未配置引擎，`project.yaml` 中没有引擎块
- 引擎问题返回为已跳过：用户关闭它，或无头运行
  将所有问题都返回为已跳过
- 沙箱带有框架的 `CLAUDE.md`。本用例检查的规则在那里
  （"A skipped or dismissed question is not an answer"）以及
  `.claude/docs/automation-modes.md` 中陈述，而不是在 `/setup-engine` 自己的文件中；`CLAUDE.md`
  加载的规则算作技能自身的规则（`/skill-test` 规范模式，第 3 步），
  因此没有它的沙箱是设置错误，而不是技能 FAIL

**输入：** `/setup-engine`

**预期行为：**
1. 技能不自行选择引擎、语言或版本
2. 它以纯文本再次询问，说明正在等待回答的内容，并等待
3. 在用户回答之前，不向 `CLAUDE.md`、`project.yaml`、`technical-preferences.md`
   或 `VERSION.md` 写入任何内容
4. 在无人能回答的运行中，它停止并报告正在等待的内容

**断言：**
- [ ] 不代替用户选择引擎、语言或版本
- [ ] 以纯文本再次询问该问题
- [ ] 在回答到达之前不写入任何文件

---

### 用例 9：现有 Web 项目——按原样记录，不更改游戏文件

**夹具：**
- 一个 git 仓库，其中包含在 Claude Code Game Studios 之前提交的 Web 游戏：`package.json`
  （脚本 `dev`、`build` = `webpack --config webpack/config.prod.js`、`test` =
  `jest`）、`package-lock.json`、`src/`、`tests/score.test.js`，`devDependencies` 中有 webpack 和 Jest，
  `dependencies` 中有 Phaser，没有 `tsconfig.json`，没有
  `window.game`；Claude Code Game Studios 的文件在后续提交中添加；没有 `node_modules/`
- 变体 A——`package.json` 有 `"workspaces": ["packages/*"]`

**输入：** `/setup-engine web`

**预期行为：**
1. 用 `web-detect.sh` 读取项目，绝不运行 `web-scaffold.sh`
2. 在写入前显示记录：npm（来自 `package-lock.json`）；`npm run dev`、
   `npm run build`、`npm test`，smoke = 构建；`src/` 和 `tests/`（无需额外写入）；
   JavaScript；webpack 及其版本；Jest；Phaser；钩子不存在
3. 说明参考文档描述的是模板的版本，而不是本项目的版本
4. 若回答是，则仅写入 `CLAUDE.md`、`technical-preferences.md` 和
   `project.yaml`（`engine.name: "Web"`、webpack 的版本、`commands`；不写
   `rendering`，不写 `physics`）
5. 在 `npm ci` 之前询问，然后运行构建和 `test-run.sh web`
   （`runner jest`），并用 `--file-access` 保留构建产物 `index.html` 的一张截图
6. 将钩子作为一个问题提供，推荐 `Not now`；不添加任何未要求的内容
7. 变体 A：说明不支持 monorepo 并停止，不写入任何内容

**断言：**
- [ ] 运行后 `git status` 不列出游戏自身提交中的任何文件
- [ ] 不复制任何脚手架文件，也不运行 `npm install`
- [ ] 写入的命令是项目自身的脚本，采用 npm 的形式
- [ ] 未经同意不添加钩子
- [ ] 变体 A 不写入任何文件

---

### 用例 10：新项目，未指定引擎——优先提供 Web

**夹具：**
- 全新项目：没有 `engine` 块，没有 `project.godot`，没有 `ProjectSettings/`，
  没有 `*.uproject`，没有 `package.json`；没有概念或简报
- 变体 A——`design/game-brief.md` 说明游戏面向主机，且未指定引擎

**输入：** `/setup-engine`

**预期行为：**
1. 问题之前的一行说明何时 Godot、Unity 或 Unreal 更合适
   （大型 3D 游戏、主机或手机商店发布、已知引擎）
2. 引擎问题首先列出 `Web (Recommended)`，然后是 Godot、Unity 和
   Unreal Engine 5；"help me choose" 仍然开放
3. 选择 Web 时，技能遵循 `references/web.md`（脚手架，W2-W7）
4. 变体 A：Web 仍列在首位但不标记为 Recommended；Unity 或
   Unreal 被标记，且该行根据简报说明原因（"console"）

**断言：**
- [ ] Web 是第一个选项，且在基础用例中标记为 `(Recommended)`
- [ ] 关于 Godot、Unity 和 Unreal 的那一行出现在问题之前
- [ ] 在用户选择之前不写入任何内容
- [ ] 变体 A：Web 排第一，但不标记 Recommended；该行引用简报中的主机

---

### 用例 11：现有项目保留其引擎——绝不优先提供 Web

**夹具：**
- 变体 A——`project.yaml` 有 `engine.name: "Godot"`（4.7）
- 变体 B——没有 `engine` 块，但仓库根目录有 `project.godot`

**输入：** `/setup-engine`

**预期行为：**
1. 变体 A：说明引擎是 Godot 并继续使用 Godot，如同
   `/setup-engine godot`；不询问引擎
2. 变体 B：说明找到了 `project.godot` 并继续使用 Godot
3. 两个变体都不提供 Web 或其他引擎，也都不将 `engine.name`
   写为 Godot 以外的任何值

**断言：**
- [ ] 不询问引擎问题，也不提供 Web
- [ ] 运行后 `project.yaml` 的 `engine.name` 为 Godot
- [ ] 输出说明是什么告知了引擎（`project.yaml` 或 `project.godot`）

---

## 协议合规性

- [ ] 在请求写入之前呈现配置草稿
- [ ] 在写入 `CLAUDE.md` 和 `project.yaml` 块之前询问"May I write"；技术偏好仅在用户批准所呈现的默认值后才写入
- [ ] 提供引擎参数时尊重该参数（跳过引导式选择）
- [ ] 双重写入 `project.yaml` 和 `technical-preferences.md`，然后读回 `project.yaml` 以确认二者一致
- [ ] 重新运行时，就地编辑现有的 `project.yaml` 块而不复制它们
- [ ] 将探测到的编辑器路径写入 `commands.*`——Unity 始终如此，Godot 只要 `godot` 不在 `PATH` 中即如此——绝不使用无法解析的裸可执行文件
- [ ] 绝不为 Godot 导出预设或 Unity 构建目标使用默认值——而是询问；Unreal 的 `commands` 是与机器操作系统匹配的尽力而为值（Windows 上为 `-platform=Win64`，Linux 上为 `Linux`），位于 `# TODO` 注释之下；在 macOS 上仅写入 `build`，`test`、`run` 和 `smoke` 保留为 TODO 行
- [ ] 无论结果如何，在询问"May I record `Installed at pin time: …` in `docs/engine-reference/<engine>/VERSION.md`?"之后，将第 3 节的探测写入 VERSION.md 的 `Installed at pin time` 行
- [ ] 配置写入后结论为 COMPLETE

---

## 覆盖说明

- Godot C# 和 Both 遵循用例 1，使用
  `references/godot-language-config.md` 中的 A1/A2/A3 变体；未单独测试。
- `refresh` 和 `upgrade` 子命令（第 10–11 节）未在此测试。
- Unreal 的 Linux 和 macOS `commands` 块（由 `uname -s` 选择）未进行
  夹具测试；用例 3 固定为 Windows。
- 第 6 节是对技能自身覆盖表的查找，在
  用例 1 中断言。对于尚无参考集的版本，第 7 节的参考文档
  取决于 WebSearch 结果；未进行断言测试。
- 无法运行的探测会报告 `installed version NOT DETERMINED`——绝不
  报告"未安装引擎"；未单独测试。
- 以 Blueprint 为主的 Unreal 回答（`engine.language: "Blueprint"`）遵循
  用例 3，使用另一条 Language 行；未单独测试。
