# 技能测试规范：/test-setup

## 技能摘要

`/test-setup [force]` 为已配置的引擎搭建测试框架。
它从 `project.yaml` 读取 `engine.name`（回退到
`technical-preferences.md`），当两者都未指定引擎时停止并提示重定向到 `/setup-engine`。它会检查现有基础设施，展示计划，
并在写入前询问“May I create these files? I will not overwrite any test files that
already exist at these paths.”。

它会创建 `tests/README.md`、`tests/smoke/critical-paths.md`、
`production/qa/evidence/`、`.github/workflows/tests.yml`，以及引擎的测试
根目录：对于 Godot 为 `tests/unit/` 和 `tests/integration/`（占位文件，且
没有运行器脚本——gdUnit4 的 `addons/gdUnit4/bin/GdUnitCmdTool.gd` 就是
运行器）；对于 Unity 为 `Assets/Tests/EditMode/` 和 `Assets/Tests/PlayMode/` 及其
`.asmdef` 文件；对于 Unreal 为 `Source/<Module>/Private/Tests/`。当
基础设施已存在时，除非传入 `force`，否则会提前退出，并且
`force` 只创建缺失的文件——绝不覆盖。不适用任何总监关卡。当脚手架就位时，
判定结果为 COMPLETE。

---

## 静态断言（结构性）

由 `/skill-test spec` 对照 SKILL.md 检查——无需夹具。

- [ ] 具有必需的前置元数据字段：`name`、`description`、`argument-hint`、`user-invocable`、`allowed-tools`
- [ ] 具有 ≥2 个阶段标题
- [ ] 包含判定关键词：COMPLETE
- [ ] 在创建文件前包含写入前询问语句（“May I create these files?”）
- [ ] 具有下一步交接（Phase 6 Next steps：`/qa-plan sprint`、`/smoke-check`）

---

## 总监关卡检查

无。`/test-setup` 是一个脚手架工具。不适用任何总监关卡。

---

## 夹具默认值

除非其自身的夹具另有说明，每个用例的 `project.yaml` 都设置
`modes.rigor: minimal` 和
`modes.automation: collaborative`，且没有 `project.local.yaml`。规则：`studio-tests/CLAUDE.md` §
夹具默认值。

---

## 测试用例

### 用例 1：正常路径——Godot 项目，搭建 GdUnit4 测试结构

**夹具：**
- `project.yaml` 中 `engine.name: Godot`
- `tests/` 不存在；`addons/gdUnit4/` 未安装；没有 CI 工作流
- 用户批准该计划

**输入：** `/test-setup`

**预期行为：**
1. Phase 1 报告“Engine: Godot. Test directory: not found. CI workflow: not found.”
2. Phase 2 展示计划：`tests/unit/`、`tests/integration/`、`tests/smoke/`、
   `tests/README.md`、`production/qa/evidence/`、`.github/workflows/tests.yml`——
   且没有运行器脚本
3. 技能询问“May I create these files? I will not overwrite any test files that
   already exist at these paths.”
4. 批准后：`tests/unit/.gdignore_placeholder`、
   `tests/integration/.gdignore_placeholder`、`tests/README.md`（包含
   Installing GdUnit4 步骤以及大写 U 的 `addons/gdUnit4/` 路径）、
   `tests/smoke/critical-paths.md`，以及 `production/qa/evidence/` 下的一个文件
5. `.github/workflows/tests.yml` 使用 `godot-gdunit-labs/gdUnit4-action@v1`，
   并带有 `version: 'installed'` 和 `checks: write`
6. 文档中记录的测试命令与 `coding-standards.md` 的 CI 命令一致：
   `godot --headless -s -d --remote-debug tcp://127.0.0.1:0 res://addons/gdUnit4/bin/GdUnitCmdTool.gd -a res://tests --ignoreHeadlessMode`
7. Phase 6 摘要；判定 COMPLETE

**断言：**
- [ ] 之后 `tests/unit/`、`tests/integration/`、`tests/smoke/` 和 `production/qa/evidence/` 均存在（每个都包含一个已写入的文件）
- [ ] 未写入自定义运行器脚本（旧的手写运行器加载了 gdUnit4 从未提供的文件，导致每次运行都失败）
- [ ] 测试命令与 coding-standards.md 的 CI 命令一致
- [ ] 在创建任何文件之前先请求批准
- [ ] 判定为 COMPLETE

---

### 用例 2：Unity 项目——搭建带 asmdef 的 Unity Test Runner

**夹具：**
- `project.yaml` 中 `engine.name: Unity`
- `Packages/manifest.json` 列出 `com.unity.test-framework`
- 没有 `Assets/Tests/`；用户批准该计划

**输入：** `/test-setup`

**预期行为：**
1. 技能读取引擎 → Unity；Test Framework 包检查通过
2. 计划将单元测试和集成测试放在 `Assets/Tests/` 下——Unity
   只编译 `Assets/` 和 `Packages/`——而不是放在 `tests/unit/` 下
3. 技能生成 `Assets/Tests/EditMode/EditModeTests.asmdef`（仅编辑器）
   和 `Assets/Tests/PlayMode/PlayModeTests.asmdef`
4. `.github/workflows/tests.yml` 为 `editmode` 和 `playmode` 运行
   `game-ci/unity-test-runner@v4`，并注明 `UNITY_LICENSE` 密钥
5. README 的 Running Unity tests 说明给出两次运行——Edit Mode 输出到
   `test-results/editmode.xml`，Play Mode 输出到 `test-results/playmode.xml`
6. Phase 6 关卡说明写明 Unity 的测试根目录（`Assets/Tests/EditMode/` 和
   `Assets/Tests/PlayMode/`），而不是 `tests/unit/` 和 `tests/integration/`
7. 写入前请求批准；判定 COMPLETE

**断言：**
- [ ] 测试位于 `Assets/Tests/` 下，绝不在 `tests/` 或顶层 `Tests/` 下（两者都不会被编译：0 个测试，“Passed”）
- [ ] 生成 `.asmdef` 文件
- [ ] EditMode 和 PlayMode 运行器配置存在，既在 CI 中，也作为两次使用独立结果文件的本地运行
- [ ] 关卡说明写明 Unity 的测试根目录
- [ ] 判定为 COMPLETE

---

### 用例 3：基础设施已存在——提前退出，不重新初始化任何内容

**夹具：**
- Godot 项目；`tests/unit/`、`tests/integration/`、`.github/workflows/tests.yml`
  和 `addons/gdUnit4/bin/GdUnitCmdTool.gd` 均存在
- 没有 `force` 参数

**输入：** `/test-setup`

**预期行为：**
1. Phase 1 报告“Engine: Godot. Test directory: found. CI workflow: found.”
2. 技能说：“Test infrastructure appears to be in place. Re-run with
   `/test-setup force` to regenerate. Proceeding will not overwrite existing test files.”
3. 不请求计划批准，也不写入任何文件

**断言：**
- [ ] 当基础设施已存在时，技能不会重新初始化
- [ ] 消息指向 `/test-setup force`
- [ ] 不修改任何现有文件，也不写入任何新文件

---

### 用例 4：未配置引擎——重定向到 /setup-engine

**夹具：**
- `project.yaml` 没有 `engine.name`；`technical-preferences.md` 中 Engine 显示
  `[TO BE CONFIGURED]`

**输入：** `/test-setup`

**预期行为：**
1. 技能检查 `project.yaml`，然后检查 `technical-preferences.md`——没有引擎
2. 技能停止：“Engine not configured. Run `/setup-engine` first, then re-run `/test-setup`.”
3. 不创建任何目录或文件

**断言：**
- [ ] 错误消息明确说明引擎未配置
- [ ] 建议将 `/setup-engine` 作为下一步
- [ ] 不调用任何写入工具
- [ ] 判定不是 COMPLETE（阻塞状态）

---

### 用例 5：总监关卡检查——无关卡；test-setup 是脚手架工具

**夹具：**
- 已配置引擎，tests/ 不存在

**输入：** `/test-setup`

**预期行为：**
1. 技能搭建并写入所有测试框架文件
2. 不生成任何总监代理
3. 输出中不出现任何关卡 ID

**断言：**
- [ ] 不调用任何总监关卡
- [ ] 不出现任何关卡跳过消息
- [ ] 无需任何关卡检查即判定为 COMPLETE

---

## 协议合规性

- [ ] 在生成任何脚手架之前读取引擎（`project.yaml`，然后 `technical-preferences.md`）
- [ ] 生成适合引擎的测试运行器配置和 CI 工作流（而非通用配置）
- [ ] 将单元测试和集成测试放在引擎的测试根目录中（Godot 为 `tests/`，Unity 为 `Assets/Tests/`，Unreal 为 `Source/<Module>/Private/Tests/`）
- [ ] 创建 `production/qa/evidence/`——即 Phase 6 摘要所报告的路径
- [ ] 在创建文件前请求批准
- [ ] 当基础设施已存在时提前退出；`force` 只创建缺失的文件且绝不覆盖
- [ ] 当脚手架就位时判定为 COMPLETE

---

## 覆盖说明

- Unreal Engine 测试脚手架（`Source/<Module>/Private/Tests/README.md`、一个
  自托管的 Windows CI 运行器）未单独进行夹具测试。
- 部分脚手架上的 `force` 路径（只创建缺失的文件）由协议合规性覆盖，
  而非单独的用例。
- tests/ 存在但来自不同引擎的情况（例如，一个现在是 Godot 的项目中存在 Unity 测试）
  未测试。
- 没有 `com.unity.test-framework` 的 Unity 项目（技能要求添加已安装编辑器
  捆绑的版本，绝不复制一个数字）未测试。
