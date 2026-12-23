# /test-setup — 阶段 1：检测引擎与现有状态

> 属于 `/test-setup` 的一部分。`SKILL.md` 指明了何时读取本文件；它所解析的设置以及其后续标题下的规则在此仍然适用。

## 阶段 1：检测引擎与现有状态

1. **读取引擎配置**：
   - 从 `project.yaml` 读取 `engine.name`；如果该键缺失或为空
     （包括 `project.yaml` 中没有 `engine:` 块的情况），则回退到
     `.claude/docs/technical-preferences.md` 中的 `Engine:` 值。
   - 如果两个来源都未给出已配置的引擎（project.yaml 的 `engine.name`
     缺失/为空，且 technical-preferences.md 显示 `[TO BE CONFIGURED]` 或
     不存在），则停止：
     "Engine not configured. Run `/setup-engine` first, then re-run `/test-setup`."

2. **检查现有测试基础设施**：
   - Glob `tests/` — 该目录是否存在？
   - Glob `tests/unit/` 和 `tests/integration/` — 子目录是否存在？
   - Glob `.github/workflows/` — 是否存在 CI 工作流文件？
   - Glob `addons/gdUnit4/bin/GdUnitCmdTool.gd`（Godot — 注意大写的 U）或
     `Assets/Tests/EditMode/`（Unity）或 `Source/*/Private/Tests/`（Unreal）或
     `package.json` 和 `playwright.config.ts`（Web），以查找
     引擎特定的产物。这些是 `.claude/docs/directory-structure.md` 中的**测试根目录**；
     放在其他任何位置的测试在 Unity 或 Unreal 上永远不会被编译。

3. **报告发现**：
   - "Engine: [engine]. Test directory: [found / not found]. CI workflow: [found / not found]."
   - 如果一切均已存在且未传入 `force` 参数：
     "Test infrastructure appears to be in place. Re-run with `/test-setup force`
     to regenerate. Proceeding will not overwrite existing test files."

如果传入了 `force` 参数，则跳过“已存在”的提前退出并继续执行——但仍不得覆盖给定路径下已存在的文件。
只创建缺失的文件。

---
