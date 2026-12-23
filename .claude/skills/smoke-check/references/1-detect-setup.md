# /smoke-check — 阶段 1：检测测试设置

> 属于 `/smoke-check` 的一部分。`SKILL.md` 说明了何时读取本文件；它所解析的设置以及其后续标题下的规则在此仍然适用。

## 阶段 1：检测测试设置

在运行任何内容之前，先了解环境：

0. **配置一致性**：运行 `bash .claude/scripts/project-coherence.sh`。

   它会将 `project.yaml` 中声明的内容与真实的项目文件、已安装的引擎二进制文件以及 `commands.*` 所指定的文件进行比对。这一步最先运行，因为它的两项检查针对的是*本技能自身的输入*：`commands.test` 指定了一个不存在的运行器，或者 `commands.build` 指定了一个没有 `export_presets.cfg` 的导出预设，都会在这里失败，并被解读为构建损坏，而不是配置损坏。

   在报告的 Environment 部分报告任何 `[DIFFERS]` 行。它们本身并不决定最终结论——但针对一个所声明引擎与已安装引擎不一致的项目运行冒烟检查，值得明确说出来。

1. **测试框架检查**：验证**游戏**测试文件确实存在——而不仅仅是 `tests/` 目录存在。检查引擎的**测试根目录**（来自步骤 3；表格位于 `.claude/docs/directory-structure.md`——Godot 为 `tests/unit/` 和 `tests/integration/`，Unity 为 `Assets/Tests/`，Unreal 为 `Source/*/Private/Tests/`）以及 `tests/smoke/` 中是否存在实际的测试文件。**测试文件**是指引擎测试运行器会执行的文件——一个 `*_test.gd` 测试套件、一个 C# 测试类、一个 Unreal 自动化测试源文件。Markdown 清单不算数：`/test-setup` 总是会写入 `tests/smoke/critical-paths.md`，把它算进去会恰好掩盖本步骤旨在捕获的零测试状态。如果在 **`qa.level: minimal`** 下没有找到任何测试文件，则在此级别下测试被豁免：将自动化行记录为 `WAIVED — qa.level: minimal, no game tests`，跳过阶段 2 中的测试运行以及阶段 3 的全部内容（各用一行说明），运行阶段 2 的**构建检查**，然后继续阶段 4——在此级别下，构建检查以及启动和关键路径检查就是冒烟检查，因此没有测试的项目仍然可以达到 PASS，但绝不能在没有运行的情况下达到：如果 Batch 1 的回答表明本次会话未启动构建，则结论为 NOT ASSESSED。
   如果在 **`standard` 或 `full`** 下没有找到任何测试文件，**给出 NOT ASSESSED 结论——不要只是停下。**
   "Smoke check: **NOT ASSESSED — no game tests found** under [the test root] or `tests/smoke/`. Run `/test-setup` to scaffold the testing infrastructure, or point me at where tests live." 然后停止。

   > 在这里直接中止是错误的做法。
   > 这是关于构建健康状况信息**最少**的状态，因此它最不应该在没有结论的情况下退出：调用方得不到任何机器可读的结果，而"技能什么都没说"很容易被理解为"什么都没出问题"。用*没有*结论替换一个*错误*的结论也不是改进——诚实的结果应当明确指出哪些内容无法确定。

   > **不要以 `tests/` 是否存在作为门槛。** `/test-setup` 会创建 `tests/unit/` 和 `tests/integration/` 并放入占位文件，因此任何运行过设置的项目都会存在该目录树——无论是否真正编写过哪怕一个游戏测试。应当改为统计实际的测试文件；如果以目录作为门槛，一个没有构建且零游戏测试的项目也能通过此步骤。

2. **CI 检查**：检查 `.github/workflows/` 中是否包含引用测试的工作流文件。在报告中注明 CI 是否已配置。

3. **引擎检测**：从 `project.yaml` 读取 `engine.name`；如果该键缺失或为空（包括 `project.yaml` 没有 `engine:` 块的情况），则回退到 `.claude/docs/technical-preferences.md` 中的 `Engine:` 值（`[TO BE CONFIGURED]` 值表示未配置）。保存此值，用于阶段 2 的测试命令选择。

   然后查找**编辑器可执行文件**——这三种引擎在 Windows 或 macOS 上默认都不会安装到 `PATH` 中，因此一个无法解析的裸 `godot` 并不能说明引擎是否已安装。取第一个能解析到的（文件存在，或 `command -v` 能找到它）：`commands.test` 指定的可执行文件（其带引号的路径或第一个词；在 Godot 上，仅当其文件名表明是 godot 时，因为像 `bash run-tests.sh` 这样的包装脚本不是编辑器），否则取 `engine.path` 记录的编辑器，否则取引擎在 `PATH` 上的名称（`godot`）。在阶段 2 写入 `godot` 或 `"<Unity editor>"` 的任何地方都使用它，路径含空格时加引号；在 Unreal 上，`<UE root>` 即 `engine.path`。如果都无法解析，则测试运行器不可用（阶段 2）——在 Godot 上，`NOT ASSESSED — Godot executable not found (commands.test, engine.path, PATH)`。

4. **冒烟测试列表**：检查 `production/qa/smoke-tests.md` 或 `tests/smoke/` 是否存在。如果找到冒烟测试列表，则加载它以供阶段 4 使用。如果两者都不存在，冒烟测试将从当前 QA 计划中提取（阶段 4 回退方案）。

5. **QA 计划检查**：glob `production/qa/qa-plan-*.md` 并取最近修改的文件。如果找到，记录其路径——它将在阶段 3 和阶段 4 中使用。如果未找到，注明："No QA plan found. Run `/qa-plan sprint` before smoke-checking for best results."（在 `workflow: minimal` 下没有冲刺，QA 计划是可选的——应说明这一点，而不是推荐一个。）

在继续之前报告发现结果："Environment: [engine]. Editor: [the resolved executable / not found]. Test directory: [found / not found]. CI configured: [yes / no]. QA plan: [path / not found]."

---
