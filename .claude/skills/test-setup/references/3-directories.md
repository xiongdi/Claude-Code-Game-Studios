# /test-setup — 阶段 3：创建目录结构

> 属于 `/test-setup` 的一部分。`SKILL.md` 说明了何时读取本文件；它所解析的设置以及其后续标题下的规则在此仍然适用。

## 阶段 3：创建目录结构

**本文件包含：**

- `tests/README.md`
- `production/qa/evidence/.gitkeep`
- 引擎特定文件

获得批准后，创建以下文件：

### `tests/README.md`

````markdown
# 测试基础设施

**引擎**：[引擎名称 + 版本]
**测试框架**：[GdUnit4 | Unity Test Framework | UE Automation]
**CI**：`.github/workflows/tests.yml`
**搭建日期**：[日期]

## 目录布局

```
tests/
  unit/           # 隔离的单元测试（公式、状态机、逻辑）
  integration/    # 跨系统测试和存档/读档测试
  smoke/          # 供 /smoke-check 关卡使用的关键路径测试清单
```

[Unity/Unreal — 替换 unit/integration 这两行：单元测试和集成测试位于引擎的测试根目录下，即 `Assets/Tests/EditMode|PlayMode/[System]/` 或 `Source/<Module>/Private/Tests/[System]/`；`tests/` 保留本 README 和 `smoke/`。下文所有 `tests/unit/` 路径均指该测试根目录。]

```
production/qa/
  evidence/       # 截图日志和人工测试签核记录
```

> **人工证据位于 `production/qa/evidence/` 下，而非 `tests/` 下** —— 所有使用方都从那里读取。

## 运行测试

[引擎特定命令 —— 见下文]

## 测试命名

命名遵循引擎的语言（`.claude/rules/test-standards.md`）：
- **Godot**：文件 `[system]_[feature]_test.gd`，函数 `test_[scenario]_[expected]`
  —— `combat_damage_test.gd` → `test_base_attack_returns_expected_damage()`
- **Unity**：类 `[System]Tests` 位于 `[System]Tests.cs`，方法 `[Scenario]_[Expected]`
  —— `CombatTests.cs` → `BaseAttack_ReturnsExpectedDamage()`
- **Unreal**：类 `F[System][Scenario]Test`，测试名称 `<Project>.[System].[Scenario]`
  —— `FCombatBaseAttackTest` → `<Project>.Combat.BaseAttack`
  [`<Project>` 是 `commands.test` 中过滤器使用的根名称 —— 请写出来：
  项目名称，或 `/setup-engine` 选择的独特根名称]

## 故事类型 → 测试证据

| 故事类型 | 所需证据 | 位置 |
|---|---|---|
| 逻辑 | 自动化单元测试 —— 必须通过 | `tests/unit/[system]/` |
| 集成 | 集成测试或试玩文档 | `tests/integration/[system]/` |
| 视觉/手感 | 截图 + 负责人签核 | `production/qa/evidence/` |
| UI | 每个涉及界面的留存截图 | `production/qa/evidence/` |
| 配置/数据 | 冒烟检查通过 | `production/qa/smoke-*.md` |

## CI

每次推送到 `main` 以及每个拉取请求都会自动运行测试。
测试套件失败会阻止合并。
````

README 和本技能的完成摘要使用相同的证据路径 ——
`production/qa/evidence/` 是 `/smoke-check`、`/test-evidence-review`、
`/qa-plan` 以及 `.claude/docs/coding-standards.md` 中的证据表所读取的位置，
因此 `tests/evidence/` 会是一个无人读取的目录。

### `production/qa/evidence/.gitkeep`

将其创建为空文件。Git 不会保留空目录，而这里正是
`/story-done`、`/smoke-check` 和 `/test-evidence-review` 查找截图和
签核记录的位置 —— 完成摘要会列出它，因此它必须存在。

### 引擎特定文件

#### Godot 4（`Engine: Godot`）

**不要编写运行器脚本。** gdUnit4 自带命令行运行器，
`res://addons/gdUnit4/bin/GdUnitCmdTool.gd`。CI、`/smoke-check`
和 `commands.test` 使用的命令是：

```bash
godot --headless --path . --import
godot --headless -s -d --remote-debug tcp://127.0.0.1:0 res://addons/gdUnit4/bin/GdUnitCmdTool.gd -a res://tests --ignoreHeadlessMode
```

先运行导入。全新克隆没有 `.godot/` 类缓存，没有缓存的运行会以 **1** 退出 ——
`GdUnitCmdTool.gd` 未加载（`Failed to load
script`），因此没有测试运行。缓存比新的 `class_name` 更旧时，会让有效代码以 105 失败。CI action 会自行导入。

所有测试通过时退出码为 **0**，任一失败时为 **100** —— 已在
Godot 4.6.1 + gdUnit4 6.1.3 以及 Godot 4.7.2 + gdUnit4 6.2.2 上验证。
**101** 表示所有测试通过但某个测试
泄漏了节点：这是警告，不是失败。103 和 104 表示 gdUnit4 无法运行
（无头模式被拒绝、Godot 版本低于 4.3）；105 表示测试脚本无法解析。`-a res://tests` 运行 `tests/`
下的所有测试套件；`--ignoreHeadlessMode` 是必需的，因为 gdUnit4 否则
拒绝在无头模式下运行。`--remote-debug tcp://127.0.0.1:0` 也是必需的 ——
这是 gdUnit4 自己的 `runtest` 脚本所传入的参数。没有它，脚本错误会
打开 Godot 的交互式调试器，运行会永远停在 `debug>` 提示符处，
而不是以 105 退出。该标志会让每次运行打印两行关于远程端口的 `ERROR:`
（`127.0.0.1:0`）；它们是预期内的，不是失败。
未找到任何测试的运行会打印 `No test cases found` 并以 0 退出 —— 这
不是通过。文件夹是 `addons/gdUnit4/`，其中 **U 为大写**。

创建 `tests/unit/.gdignore_placeholder`，内容为：
`# Unit tests go here — one subdirectory per system (e.g., tests/unit/combat/)`

创建 `tests/integration/.gdignore_placeholder`，内容为：
`# Integration tests go here — one subdirectory per system`

在 README 中注明：**安装 GdUnit4**
```
1. Open Godot → Asset Store (AssetLib before Godot 4.7) → search "GdUnit4" → install it
2. Enable the plugin: Project → Project Settings → Plugins → GdUnit4 ✓
3. Restart the editor
4. Verify: res://addons/gdUnit4/bin/GdUnitCmdTool.gd exists (capital U)
```

#### Unity（`Engine: Unity`）

测试位于 **`Assets/Tests/`** 下 —— Unity 只编译 `Assets/` 和
`Packages/`。位于 `tests/` 下的测试永远不会被编译，运行随后会报告
**0 个测试、`Passed`、退出码 0**（已在 6000.3.23f1 上验证）：这是假通过。

首先检查 Test Framework 包：
`grep -q 'com.unity.test-framework' Packages/manifest.json`。没有它，
`-runTests` 不会失败 —— 它会挂起。如果缺失，请询问是否将
`"com.unity.test-framework"` 添加到 `dependencies`，版本使用你的编辑器
自带的版本。Unity 6 各版本自带不同版本 —— 6000.3.23f1 中是 1.6.0，6000.1.0f1 中是
1.5.1 —— 因此请读取它，而不是照抄一个数字：在 Windows 上，它是
`Unity.exe` 所在文件夹下的
`Data/Resources/PackageManager/BuiltInPackages/com.unity.test-framework/package.json`
中的 `version`。

创建 `Assets/Tests/EditMode/EditModeTests.asmdef` —— 单元测试，无 Play Mode：
```json
{
  "name": "EditModeTests",
  "references": ["UnityEngine.TestRunner", "UnityEditor.TestRunner"],
  "includePlatforms": ["Editor"],
  "overrideReferences": true,
  "precompiledReferences": ["nunit.framework.dll"],
  "autoReferenced": false,
  "defineConstraints": ["UNITY_INCLUDE_TESTS"]
}
```

创建 `Assets/Tests/PlayMode/PlayModeTests.asmdef` —— 在运行场景中的
集成测试：相同的 JSON，但 `"name": "PlayModeTests"` 且
`"includePlatforms": []`。

> **测试程序集无法看到默认 `Assembly-CSharp` 中的代码。** 一个
> `.asmdef` 只能引用其他 `.asmdef`。如果游戏的脚本没有自己的
> `.asmdef`，请在创建前询问（例如 `Assets/Scripts/Game.asmdef`）
> 并将 `"Game"` 添加到两个测试程序集的 `references` 中。没有它，第一个
> 引用游戏类的测试将无法编译。将脚本移入
> `.asmdef` 会改变它们能看到的内容，因此在创建之前：
>
> - **列出脚本使用的包。** `Assembly-CSharp` 会自动引用每个
>   包；而 `.asmdef` 只引用它列出的内容。读取
>   脚本的 `using` 行并添加匹配的程序集 —— 常见的有
>   `"Unity.InputSystem"`、`"Unity.TextMeshPro"`、`"UnityEngine.UI"`：
>   `{ "name": "Game", "references": ["Unity.InputSystem", "Unity.TextMeshPro"] }`。
>   只列出项目已安装的包。
> - **为其下的每个 `Editor/` 文件夹提供自己的 `.asmdef`**，并设置
>   `"includePlatforms": ["Editor"]` 和 `"references": ["Game"]`。否则
>   编辑器脚本会加入运行时程序集，而 `using UnityEditor;` 会破坏
>   播放器构建。

在 README 中注明：**运行 Unity 测试**（使用编辑器可执行文件 ——
`PATH` 上的 `Unity` 可能是 Unity 的独立 CLI，而不是编辑器）
```
"<Unity editor>" -batchmode -runTests -projectPath . -testPlatform EditMode -testResults test-results/editmode.xml
"<Unity editor>" -batchmode -runTests -projectPath . -testPlatform PlayMode -testResults test-results/playmode.xml
```
所有测试通过时退出码为 **0**，任一失败时为 **2**。退出码 1 或 3 也是失败：
1 是编译错误，不会写出结果文件；3 是运行失败。
4（未知的 `-testPlatform`）以及任何其他非零退出码同样如此。
每次运行前删除 `test-results/editmode.xml`，以免旧文件被当作
新结果读取。读取结果文件中的 `<test-run>`
元素：`testcasecount="0"` 表示没有编译或找到任何内容 —— 报告为未评估，绝不要报告为通过。不要添加 `-quit`；
`-runTests` 会自行退出。Play Mode 是第二行：单独运行，拥有自己的结果文件，
以相同方式读取，并在每次运行前以相同方式删除。Edit Mode 运行永远不会运行 `Assets/Tests/PlayMode/` 中的测试，因此
只要该文件夹中有测试，`/smoke-check` 就会运行两者。

#### Unreal Engine（`Engine: Unreal` 或 `Engine: UE5`）

测试位于**游戏模块内部**：`Source/<Module>/Private/Tests/`，其中
`<Module>` 是主游戏模块（对于 C++ 项目，即 `.uproject` 名称）。
UnrealBuildTool 只编译模块文件夹 —— 直接位于 `Source/` 下的测试文件夹
不是模块，因此其中的测试会被静默地永不构建，每次
运行都会报告 `No automation tests matched`。

创建 `Source/<Module>/Private/Tests/README.md`。其中的 `<Project>.` —— 以及
下文 CI 过滤器中的 `[ProjectName].` —— 是 `commands.test` 中过滤器使用的测试根名称：
项目名称，或当项目名称同时也是引擎区域时 `/setup-engine`
选择的独特根名称。请写出该根名称：
```markdown
# Unreal Automation Tests
Tests use the UE Automation Testing Framework and compile with this module.
Wrap each test file in `#if WITH_DEV_AUTOMATION_TESTS` … `#endif`.
Flags: `EAutomationTestFlags::EditorContext | EAutomationTestFlags::ProductFilter`
(there is no `GameFilter` flag).

Run via: Session Frontend → Automation → select "<Project>." tests
Or headlessly from the project root, after building the editor target — on a
fresh checkout the editor exits before any test runs:
"<UE root>/Engine/Binaries/DotNET/UnrealBuildTool/UnrealBuildTool.exe" <Project>Editor Win64 Development -Project="$(pwd -W 2>/dev/null || pwd)/<Project>.uproject"
"<UE root>/Engine/Binaries/Win64/UnrealEditor-Cmd.exe" "$(pwd -W 2>/dev/null || pwd)/<Project>.uproject" -ExecCmds="Automation RunTests <Project>.; Quit" -unattended -nullrhi -stdout -FullStdOutLogOutput
The project path must be absolute: UE does not find a relative one (exit 1,
"Project file not found"). Those two lines are Windows'. On Linux build with
`Engine/Build/BatchFiles/Linux/Build.sh <Project>Editor Linux Development -Project="$(pwd -W 2>/dev/null || pwd)/<Project>.uproject"` and run
the tests with `Engine/Binaries/Linux/UnrealEditor` and the same arguments; on
macOS build with `Engine/Build/BatchFiles/Mac/Build.sh <Project>Editor Mac Development -Project="$(pwd -W 2>/dev/null || pwd)/<Project>.uproject"`
— Epic documents no command-line editor inside `UnrealEditor.app` for the test
run (see `docs/engine-reference/unreal/current-best-practices.md`, "Command Line").

Read the output, not the exit code: a failing test and a run that matched nothing both exit 255.
`Result={Fail}` is a failure; `No automation tests matched` means no test was
built or named `<Project>.…`.

Test class naming: F[System][Scenario]Test — one class per test; a second
test reusing a class name fails to link
Test name: "<Project>.[System].[Scenario]"
```

#### Web（`Engine: Web`）

**运行辅助脚本；不要手动编写这些文件。** `/setup-engine web` 复制了
Web 脚手架，这里的 Playwright 配置必须是该脚手架的文件：

```bash
bash .claude/scripts/test-scaffold.sh web --dry-run   # Phase 2: the plan
bash .claude/scripts/test-scaffold.sh web             # after the approval
```

它会创建 `tests/README.md`、`production/qa/evidence/.gitkeep`、
`tests/unit/.gitkeep`、`tests/integration/.gitkeep`、`playwright.config.ts`（脚手架自带的）、`.github/workflows/tests.yml`（阶段 4）以及
`tests/smoke/critical-paths.md`（阶段 5），并保留所有已存在的文件
（`EXISTS`）：在 `/setup-engine web` 之后，Playwright 配置和示例
测试已经存在。报告每个 `NEEDS` 行：没有 `package.json` 表示
`/setup-engine web` 尚未运行；`npm_install` 表示 `npm ci` 尚未运行。

两种测试工具彼此分开。Vitest 运行 `tests/unit/**/*.test.ts`（
`src/game/` 中的规则，在 Node 中运行，不使用浏览器）；Playwright 针对
`dist-single/index.html` 运行 `tests/integration/`，从磁盘打开，使用
`.claude/scripts/page-shot.sh --which` 打印的浏览器。命令如下：

```bash
npm test              # Vitest, then Playwright
npm run smoke         # build:single, then the @boot test
bash .claude/scripts/test-run.sh web   # both halves, each run and read apart
```

每一半在所有测试通过时退出 0，任一失败时退出非零。没有测试文件的
一半会退出 1：Vitest 打印 `No test files found`，Playwright 打印
`No tests found`。这既不是测试失败，也不是通过：报告为未评估，未找到测试。

---
