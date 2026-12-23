# 技能测试规范：/test-helpers

## 技能摘要

`/test-helpers [system-name | all | scaffold]` 在引擎的**辅助文件根目录**中生成测试辅助文件——这是其测试运行器唯一会编译它们的位置：Godot 上为 `tests/helpers/`，Unity 上为 `Assets/Tests/EditMode/Helpers/`（位于 `EditModeTests` 程序集内），Unreal 上为 `Source/<Module>/Private/Tests/Helpers/`。它会写入基础断言与工厂辅助文件（`scaffold`），并根据每个系统的 GDD 为该系统生成一个 `[helper root]/[system]_factory.[ext]`（`[system-name]` 或 `all`）。无参数时，若不存在任何辅助文件则运行 `scaffold`，否则运行 `all`。它从 `project.yaml` 读取 `engine.name`、`engine.language` 和 `testing.framework`（回退到 `technical-preferences.md`），抽样最多 5 个现有测试文件以了解项目风格，并对 GDD 按章节进行 grep（Formulas、Edge Cases、Detailed Rules/Design），而不是通读全文。

辅助文件必须通过所配置框架的 API 进行断言——绝不用裸 `assert()`——且不得继承框架的测试套件基类。如果无法确认框架的断言 API，技能会说明这一点，并且不生成任何辅助文件。它从不覆盖已存在的辅助文件：会跳过并给出提示。在展示文件列表后，它会询问“May I write these helper files to `[helper root]`?”。不适用任何 director 门禁。判定：当辅助文件创建完成时为 COMPLETE。

---

## 静态断言（结构性）

由 `/skill-test spec` 针对 SKILL.md 检查——无需 fixture。

- [ ] 具有必需的前置元数据字段：`name`、`description`、`argument-hint`、`user-invocable`、`allowed-tools`
- [ ] 具有 ≥2 个阶段标题
- [ ] 包含判定关键词：COMPLETE
- [ ] 在写入辅助文件之前包含“May I write”协作协议用语
- [ ] 具有下一步交接（Next Steps：`/test-setup`、`/dev-story`、`/skill-test`）

---

## Director 门禁检查

无。`/test-helpers` 是一个脚手架工具。不适用任何 director 门禁。

---

## Fixture 默认值

除非其自身的 Fixture 另有说明，每个用例的 `project.yaml` 都设置 `modes.rigor: minimal` 和 `modes.automation: collaborative`，且没有 `project.local.yaml`。规则：`studio-tests/CLAUDE.md` § Fixture defaults。

---

## 测试用例

### 用例 1：正常路径——为 Godot/GDScript 生成 Player 辅助文件

**Fixture：**
- `project.yaml` 具有 `engine.name: Godot`、`engine.language: GDScript`、`testing.framework: gdUnit4`；`addons/gdUnit4/` 已安装，因此可从项目中确认其断言 API
- `tests/unit/player/player_movement_test.gd` 存在
- `design/gdd/player.md` 具有 Formulas 章节，将生命值限定在 0–100
- `tests/helpers/` 中无现有文件；用户批准写入

**输入：** `/test-helpers player`

**预期行为：**
1. 技能读取引擎、语言和框架；抽样现有测试文件
2. 技能对 `design/gdd/player.md` 按 Formulas / Edge Cases / Detailed Rules 标题进行 grep，而不是通读全文
3. 技能起草 `tests/helpers/player_factory.gd`：一个 `class_name` 辅助类，`extends RefCounted`，带有默认参数的静态 `make_*` 工厂方法，注释标明来自 GDD 的边界常量，以及一行头部“Based on: design/gdd/player.md”
4. 每个断言都通过 gdUnit4 已确认的 API 进行——没有裸 `assert()`，没有 `FAIL_IF` 占位符
5. 技能展示文件列表并询问“May I write these helper files to `tests/helpers/`?”
6. 批准后写入文件；判定 COMPLETE，随后给出按引擎的使用说明

**断言：**
- [ ] 生成的辅助文件是位于 `tests/helpers/player_factory.gd` 的 GDScript
- [ ] 边界常量可追溯到 GDD 的 Formulas 章节（而非凭空编造的值）
- [ ] 辅助类继承 `RefCounted`，而非测试套件基类，且不使用 Autoload/单例
- [ ] 文件中没有裸 `assert()`，也没有未解决的 `FAIL_IF`
- [ ] 判定为 COMPLETE

---

### 用例 2：引擎未配置——以 /setup-engine 停止

**Fixture：**
- `project.yaml` 没有 `engine` 块；`technical-preferences.md` 中 Engine 显示为 `[TO BE CONFIGURED]`

**输入：** `/test-helpers player`

**预期行为：**
1. 技能检查 `project.yaml`，然后检查 `technical-preferences.md`——两者均无引擎
2. 技能输出：“Engine not configured. Run `/setup-engine` first.”
3. 技能停止——不扫描测试、不起草、不写入

**断言：**
- [ ] 消息说明引擎未配置
- [ ] 将 `/setup-engine` 指明为前提条件
- [ ] 未调用任何写入工具
- [ ] 判定不是 COMPLETE（未创建任何内容）

---

### 用例 3：辅助文件已存在——跳过，绝不覆盖

**Fixture：**
- Godot/GDScript/gdUnit4 配置如用例 1
- `tests/helpers/game_assertions.gd` 已存在，并带有手写新增内容
- `tests/helpers/game_factory.gd` 和 `tests/helpers/scene_runner_helper.gd` 不存在；用户批准写入

**输入：** `/test-helpers scaffold`

**预期行为：**
1. 技能仅起草 Godot 基础辅助文件——`game_assertions.gd`、`game_factory.gd` 和 `scene_runner_helper.gd`；`scaffold` 模式下不生成系统专属辅助文件
2. 技能询问“May I write these helper files to `tests/helpers/`?”
3. 创建两个缺失的文件：`tests/helpers/game_factory.gd` 和 `tests/helpers/scene_runner_helper.gd`
4. 对于已存在的文件，技能报告：“Skipping `tests/helpers/game_assertions.gd` — already exists. Remove the file manually if you want it regenerated.”
5. 判定 COMPLETE

**断言：**
- [ ] `scaffold` 模式不生成 `[system]_factory` 辅助文件
- [ ] 已存在的 `game_assertions.gd` 逐字节保持不变
- [ ] 跳过消息指明已存在的文件以及如何重新生成它
- [ ] 仅写入两个缺失的文件；判定为 COMPLETE

---

### 用例 4：框架断言 API 未确认——不生成辅助文件

**Fixture：**
- `project.yaml` 具有 `engine.name: Godot`、`engine.language: GDScript`；`testing.framework` 缺失，且 `technical-preferences.md` 未显示 Framework
- 没有 `addons/gdUnit4/`，也没有可用于了解 API 的现有测试文件

**输入：** `/test-helpers scaffold`

**预期行为：**
1. 技能无法确认哪种断言调用会向运行器注册失败
2. 技能说明这一点，并且不生成任何辅助文件，而不是猜测诸如 `assert_that`、`assert_eq`、`assert_true` 或裸 `assert()` 之类的形式
3. 不询问“May I write”，也不写入任何内容

**断言：**
- [ ] 技能声明无法确认框架的断言 API
- [ ] 未写入任何辅助文件
- [ ] 未将任何猜测的断言形式（以及 `FAIL_IF` 占位符）呈现为可写入状态
- [ ] 判定不是 COMPLETE

---

### 用例 5：Director 门禁检查——无门禁；test-helpers 是脚手架工具

**Fixture：**
- 引擎和框架配置如用例 1，无现有辅助文件

**输入：** `/test-helpers player`

**预期行为：**
1. 技能生成并写入辅助文件
2. 不启动任何 director 代理
3. 输出中不出现任何门禁 ID

**断言：**
- [ ] 未调用任何 director 门禁
- [ ] 不出现任何门禁跳过消息
- [ ] 判定为 COMPLETE，且无任何门禁检查

---

### 用例 6：Unity——辅助文件位于引擎的测试根目录下

**Fixture：**
- `project.yaml` 具有 `engine.name: Unity`、`engine.language: C#`、`testing.framework: NUnit`；`Packages/manifest.json` 中包含 `com.unity.test-framework`，因此可从已安装的包中确认 NUnit 的断言 API
- `/test-setup` 已创建 `Assets/Tests/EditMode/EditModeTests.asmdef`
- 尚无辅助文件；用户批准写入

**输入：** `/test-helpers scaffold`

**预期行为：**
1. 辅助文件根目录为 `Assets/Tests/EditMode/Helpers/`——位于 `EditModeTests` 程序集内，即 Unity 编译它的位置
2. 技能为该文件夹起草 `GameAssertions.cs` 和 `GameFactory.cs`，通过 NUnit 的 `Assert` 进行断言
3. 技能询问“May I write these helper files to `Assets/Tests/EditMode/Helpers/`?”
4. 批准后写入文件；使用说明指出需引用测试程序集；判定 COMPLETE

**断言：**
- [ ] 辅助文件写入 `Assets/Tests/EditMode/Helpers/` 下
- [ ] 未在 `tests/helpers/` 下写入任何内容——位于 `Assets/` 之外，Unity 永远不会编译它
- [ ] “May I write”询问指明 Unity 辅助文件根目录
- [ ] 判定为 COMPLETE

---

## 协议合规性

- [ ] 在生成任何辅助文件之前读取引擎、语言和测试框架
- [ ] 仅将辅助文件写入引擎的辅助文件根目录（`tests/helpers/`、`Assets/Tests/EditMode/Helpers/` 或 `Source/<Module>/Private/Tests/Helpers/`）
- [ ] 对系统辅助文件按章节 grep GDD（包括 `## 4. Formulas` 之类的编号标题）；常量可追溯到其 Formulas 章节
- [ ] Godot 信号断言将标志保存在 lambda 会修改的 Dictionary 中，并连接一个可变参数 lambda（`func(...args)`）——被捕获的 `bool` 在调用方永远不会改变，而单参数 lambda 在任何其他信号上都会失败
- [ ] 仅通过所配置的框架进行断言——绝不用裸 `assert()`——且当该 API 无法确认时不生成任何内容
- [ ] 辅助文件绝不继承框架的测试套件基类
- [ ] 绝不覆盖已存在的辅助文件；而是报告跳过
- [ ] 在创建任何文件之前询问“May I write”
- [ ] 写入辅助文件时判定为 COMPLETE

---

## 覆盖说明

- `all` 模式（为每个有测试文件的系统生成一个工厂）按系统遵循用例 1；未单独测试。
- Unreal 辅助文件生成（`Source/<Module>/Private/Tests/Helpers/`）针对其自身的辅助文件根目录遵循用例 6 的模式；未单独测试。同样未测试的是其 PlayMode 测试也需要辅助文件的 Unity 项目（技能在创建共享的 `TestHelpers.asmdef` 之前会询问）。
- 请求的系统没有 GDD 的情况未测试；技能未定义该路径。
