# /smoke-check — 阶段 2：运行自动化测试

> 属于 `/smoke-check` 的一部分。`SKILL.md` 说明了何时读取本文件；它解析出的设置以及其后续标题下的规则在此仍然适用。

## 阶段 2：运行自动化测试

**本文件内容：**

- 优先使用 `commands.test`
- Godot 4
- Unity：先 Edit Mode，再以第二次运行执行 Play Mode
- Unreal Engine：先构建，按操作系统选择命令，macOS
- Web：两半，分开读取
- 未知引擎 / 未配置
- 此处测试运行器不可用
- 构建检查（仅 WAIVED 路径）

**当 `project.yaml` 中设置了 `commands.test` 时，运行它**——这是项目自己的测试命令，即 `/setup-engine` 写入并由 CI 运行的那一条。仅当 `commands.test` 缺失时才使用下面的按引擎默认命令，并在报告中说明你运行的是两者中的哪一个。用超时包裹它（`timeout 900 …`）：**超时（退出码 124）是门禁 FAILURE，绝不是通过**——运行从未完成，也没有任何内容得到验证。macOS 没有 `timeout`：使用 Homebrew `coreutils` 提供的 `gtimeout 900 …`（同样退出码 124），或者，在什么都没安装的情况下，使用 `perl -e 'alarm shift; exec @ARGV' 900 …`，它在时间耗尽时退出 142——同样算 FAILURE。然后按引擎读取结果。在每个引擎上，都有一种结果看起来像成功但并非如此；下面逐一列出。

**Godot 4** — 首先检查 `addons/gdUnit4/bin/GdUnitCmdTool.gd` 是否存在——该文件夹中的 **U 是大写**。如果不存在，报告 `NOT ASSESSED — gdUnit4 not installed at addons/gdUnit4/`，而不是运行任何东西。然后执行导入，无论你运行的是 `commands.test` 还是默认命令。全新克隆没有 `.godot/` 类缓存，没有它 gdUnit4 的运行器无法加载；早于新 `class_name` 的缓存会让有效代码以 105 失败。没有变化时导入只需几秒（下面的 `godot` 是阶段 1 第 3 步解析出的可执行文件）：
```bash
godot --headless --path . --import
godot --headless -s -d --remote-debug tcp://127.0.0.1:0 res://addons/gdUnit4/bin/GdUnitCmdTool.gd -a res://tests --ignoreHeadlessMode 2>&1
```
gdUnit4 的退出码给出判定（在 6.1.3 和 6.2.2 上运行）：
- **0** — 所有测试通过：PASS。**但零个测试时退出 0 不是通过：** gdUnit4 会中止并且仍然退出 0，因此如果输出显示 `No test cases found`，判定为 `NOT ASSESSED — no tests found`。
- **101** — 所有测试通过，但有测试泄漏了节点（孤儿节点）：PASS WITH WARNINGS，并注明输出中的孤儿节点数量。不是失败。
- **100** — 有测试失败：FAIL。**105** — 测试脚本无法解析：FAIL。
- **103** — gdUnit4 拒绝以无头模式运行（缺少 `--ignoreHeadlessMode`）；**104** — Godot 版本低于 4.3：`NOT ASSESSED`，并附上该原因。
- **1** — Godot 自身的错误：`GdUnitCmdTool.gd` 未加载（`Failed to load script`），因此没有测试运行。通常是因为跳过了上面的导入；导入之后，退出 1 即为 FAIL。

每次运行开头都会出现两行关于远程端口（`127.0.0.1:0`）的 `ERROR:`——那是 `--remote-debug` 标志在起作用，不是失败。绝不要去掉该标志：没有它，脚本错误会打开 Godot 的交互式调试器，运行会卡在 `debug>` 提示符处直到超时。

**Unity：**
Unity **可以**通过 shell 无头运行测试。不要跳过这一步直接去读取产物。

首先确认已安装 Unity Test Framework。没有它的项目不会干净地失败——它会**挂起**直到被某个东西杀掉：
```bash
grep -q 'com.unity.test-framework' Packages/manifest.json && echo present || echo ABSENT
```
如果为 ABSENT，报告 `NOT ASSESSED — Unity Test Framework not installed`，并给出一行修复方法（将 `com.unity.test-framework` 添加到 `Packages/manifest.json`）。**不要转而读取过期的产物**——把一份时间不明的 XML 报告为通过，比没有门禁更糟。

如果存在，默认命令为（使用**编辑器**可执行文件——`PATH` 上的 `Unity` 可能是 Unity 单独的 CLI）。无论你运行 `commands.test` 还是此默认命令，都先删除旧的结果文件：
```bash
rm -f test-results/editmode.xml
timeout 900 "<Unity editor>" -batchmode -runTests -projectPath . -testPlatform EditMode -testResults test-results/editmode.xml
```
所有测试通过时退出 0，失败时退出 2。**退出 1 或 3 是 FAIL**：1 表示项目未编译通过（编辑器日志中有 `error CS…` 行），3 表示运行本身失败；4（未知的 `-testPlatform`）或任何其他非零退出也是 FAIL。编译错误不会写出结果文件——这就是要先删除旧文件的原因：如果留在原处，上一次运行的通过结果会被当作本次运行的。任何退出之后，如果没有结果文件，即为 FAIL。解析结果文件中的 `<test-run>` 元素，获取 `testcasecount`、`passed` 和 `failed`。**`testcasecount="0"` 是 NOT ASSESSED，绝不是通过**：`Assets/` 之外的测试永远不会被编译，Unity 随后会在零个测试的情况下报告 `result="Passed"` 并退出 0。

**Play Mode 是第二次运行。** `-testPlatform EditMode`——此默认命令，以及 `/setup-engine` 写入的 `commands.test`——永远不会运行 `/test-setup` 在 `Assets/Tests/PlayMode/` 下搭建的集成测试。当该文件夹中存有测试文件，且你运行的命令尚未传入 `-testPlatform PlayMode` 时，以同样的方式运行 Play Mode，写入它自己的结果文件，并按相同规则读取：
```bash
rm -f test-results/playmode.xml
timeout 900 "<Unity editor>" -batchmode -runTests -projectPath . -testPlatform PlayMode -testResults test-results/playmode.xml
```
每个平台单独一行报告——`EditMode: PASS (12/12)`、`PlayMode: FAIL (1 failure)`。无法执行的 Play Mode 运行按名称报告，`PlayMode: NOT RUN — [reason]`：Edit Mode 的结果不覆盖那些测试，因此它无法让自动化测试这一行成为 PASS。

**Unreal Engine** — 无论你随后运行 `commands.test` 还是默认命令，都先构建编辑器目标。`Binaries/` 不会被提交，没有构建好的游戏模块，编辑器会在运行任何测试之前以 "The game module could not be found" 停止，退出 1。构建是增量的——没有变化时只需几秒；构建失败即为 FAIL。

**用 `uname -s` 为本机选择命令**：`Linux` → Linux，`Darwin` → macOS，其他任何值（`MINGW*`、`MSYS*`、`CYGWIN*`）→ Windows。下面的 Windows 形式已在 UE 5.7 上运行过；Linux 和 macOS 形式来自 Epic 的文档——`docs/engine-reference/unreal/current-best-practices.md` 的 "Command Line" 一节中有它们及其来源。在 Windows 上使用 `UnrealBuildTool.exe`，而不是 `Build.bat`：从 bash 运行时，`Build.bat` 在引擎路径含空格时会失败。
```bash
# Windows
timeout 1800 "<UE root>/Engine/Binaries/DotNET/UnrealBuildTool/UnrealBuildTool.exe" <Project>Editor Win64 Development -Project="$(pwd -W 2>/dev/null || pwd)/<Project>.uproject" 2>&1
# Linux
timeout 1800 "<UE root>/Engine/Build/BatchFiles/Linux/Build.sh" <Project>Editor Linux Development -Project="$(pwd -W 2>/dev/null || pwd)/<Project>.uproject" 2>&1
# macOS (timeout: see the macOS note above)
gtimeout 1800 "<UE root>/Engine/Build/BatchFiles/Mac/Build.sh" <Project>Editor Mac Development -Project="$(pwd -W 2>/dev/null || pwd)/<Project>.uproject" 2>&1
```
然后是默认命令。保留 `-stdout -FullStdOutLogOutput`；当 `commands.test` 缺少它们时，仅为本次运行将其添加到命令中：没有它们，编辑器什么都不打印，而下面的行只存在于 `Saved/Logs/<Project>.log` 中。将项目作为**绝对**路径传入——当 `commands.test` 传入相对路径时，改用绝对路径运行它：UE 5.7 找不到相对的 `<Project>.uproject` 并以 1 退出（`Project file not found`）。`$(pwd -W 2>/dev/null || pwd)` 在 Git Bash 中给出 `C:/…` 形式，在其他地方给出普通路径；仅用 `$PWD` 在设置了 `MSYS_NO_PATHCONV` 时会失败。无论哪种方式，都要在报告中说明你改了什么，并告诉用户去修复 `project.yaml` 中的 `commands.test`——绝不要在未询问的情况下编辑 `project.yaml`。过滤器中的 `<Project>.` 是测试命名所在的根：项目名，或者当项目名同时也是引擎区域时 `/setup-engine` 选择的独特根——如果不确定，读取 `Source/*/Private/Tests/` 下一个测试的名称字符串。
```bash
# Windows
timeout 1800 "<UE root>/Engine/Binaries/Win64/UnrealEditor-Cmd.exe" "$(pwd -W 2>/dev/null || pwd)/<Project>.uproject" -ExecCmds="Automation RunTests <Project>.; Quit" -unattended -nullrhi -stdout -FullStdOutLogOutput 2>&1
# Linux
timeout 1800 "<UE root>/Engine/Binaries/Linux/UnrealEditor" "$(pwd -W 2>/dev/null || pwd)/<Project>.uproject" -ExecCmds="Automation RunTests <Project>.; Quit" -unattended -nullrhi -stdout -FullStdOutLogOutput 2>&1
```
**macOS 没有有来源的测试命令。** Epic 只记录了 `UnrealEditor.app` 包，而不是其中的命令行编辑器。运行用户已设置并确认过的 `commands.test`；如果没有，报告 `NOT ASSESSED — Unreal test command on macOS not sourced; set commands.test to the editor command you use`，而不是猜测路径。
读取输出，而不是退出码：失败的测试和什么都没匹配到的运行都会退出 255。
- 任何行出现 `Result={Fail}` → FAIL。
- `No automation tests matched` → `NOT ASSESSED — no tests found`（`Source/<Module>/` 之外的测试永远不会被构建），不是 FAIL。
- 退出 0 且有 `Result={Success}` 行 → PASS。
- 任何其他非零退出（`Project file not found`、`The game module … could not be found`）→ FAIL：没有测试运行。例外：编辑器从未启动（退出 126 或 127，`command not found`）——那是运行器不可用，见下文，判定为 `NOT ASSESSED`。

**Web** — `commands.test` 是 `npm test`：先 Vitest，再对单文件构建运行 Playwright。通过辅助脚本运行它，该脚本依次运行两半并分别读取：
```bash
bash .claude/scripts/test-run.sh web
```
其 `rule` 行给出判定：
- **`web:pass`** — 运行过的每一半都退出 0：PASS，并附上 `tests` 行的计数。
- **`web:failed`** — 它所指的那一半中有测试失败：FAIL，并附上 `failed` 行。
- **`web:build-failed`** — `build:single` 失败（`evidence` 行中的 `error TS` 行），因此 Playwright 什么都没运行：FAIL。
- **`web:zero-tests`** — 某一半没有找到测试（Vitest `No test files found`，Playwright `No tests found`；两者都退出 1）：`NOT ASSESSED — no tests found`。
- **`web:no-browser`** — 浏览器未启动，因此没有浏览器测试运行：`NOT ASSESSED — no browser`，并注明该行。浏览器是 `page-shot.sh --which` 打印的那个（`browser` 行；`-` 表示未找到）。
- **`web:nonzero`** — 其他非零退出：FAIL。没有 `node_modules/`：在 `npm ci` 运行之前，运行器在此处不可用（见下文）。

另一个 `commands.test`（现有项目自己的命令，由 `/setup-engine web` 记录）通过同一个辅助脚本运行。其 `runner` 行指明它调用的运行器：Vitest、Jest 和 Playwright 按其输出读取，适用上述规则（`web:pass`、`web:failed`、`web:zero-tests`、`web:nonzero`）；`runner other` 仅按退出码读取。`web:0`（即上述情况，或未读到摘要行）是无法区分零测试运行与完整运行的 PASS，因此要在报告中说明；`web:nonzero` 是 FAIL。
`web:no-test-script`（package.json 没有 test 脚本，或 npm 的占位脚本）：`NOT ASSESSED — no tests found`。

**未知引擎 / 未配置：**
"Engine not configured in `project.yaml` or
`.claude/docs/technical-preferences.md`. Run `/setup-engine` to specify the
engine, then re-run `/smoke-check`."

**如果测试运行器在此环境中不可用**（阶段 1 第 3 步未解析出编辑器可执行文件、未找到运行器脚本等），明确报告：

"Automated tests could not be executed — engine executable not found (checked
`commands.test`, `engine.path` and `PATH`; set `engine.path`, or put the
editor's full path in `commands.test`). Status will be recorded as NOT RUN.
Confirm test results from your local IDE
or CI pipeline. Until you do, the verdict is NOT ASSESSED — not FAIL, and not
a pass either: nothing has been observed about this build yet."

不要把 NOT RUN 当作自动 FAIL。记录它，并让阶段 4 中的人工确认来解决它。在该确认到来之前，判定为 **NOT ASSESSED**（见阶段 5 的判定规则），它排在两个通过值之上、FAIL 之下。未运行的测试套件不是健康的构建；它是未知的构建，两者需要不同的后续处理。

解析运行器输出并提取：
- 运行的测试总数
- 通过数
- 失败数
- 任何失败测试的名称（最多 10 个；如果更多，注明数量）
- 运行器自身的任何崩溃或错误输出

**构建检查——仅 WAIVED 路径**（`qa.level: minimal`，无游戏测试；阶段 1 第 1 步）。没有可运行的测试套件时，运行项目自己的启动检查：设置了 `commands.smoke` 就用它，否则设置了 `commands.build` 就用它，使用阶段 1 第 3 步解析出的可执行文件，遵循相同的超时规则（`timeout 900`，或对 `commands.build` 使用 `timeout 1800`；超时即为 FAIL）。在 Godot 上，先运行上面的导入行。按 `/setup-engine` 记录的方式读取结果：Godot 的 `smoke` 即使在解析错误时也退出 0，因此其输出中的 `SCRIPT ERROR` 行是 FAIL，`Can't run project: no main scene defined` 也是——游戏无法启动；Unity 的 `smoke` 在编译错误时退出 1；任何其他非零退出都是 FAIL。记录 `Build check: PASS — [command] exit 0`、`FAIL — [reason]` 或 `NOT RUN — [commands.smoke and commands.build unset | executable not found]`。未运行的构建检查会在报告中注明，并让批次 1 中的启动来承载判定；它本身永远不会通过。

---
