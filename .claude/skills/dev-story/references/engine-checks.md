# 阶段 6：在 Unity 和 Unreal 上进行解析检查与捕获

仅当引擎为 Unity 或 Unreal 时阅读。报告命令、其退出码以及任何错误行。无可执行文件时：`parse NOT VERIFIED — engine binary not available`。

## Unity

**解析检查：** `commands.smoke` 命令（`-batchmode -quit -projectPath . -logFile -`）。退出码为 1 且出现 `error CS…` 行，表示某个脚本无法编译。

**捕获**需要 `Assets/Scripts/ScreenshotOnArg.cs`，其内容在 `run-and-observe.md` 中逐字给出（在 `SKILL.md` 的阶段 6 中提及）。当项目中没有该文件时（查找 `Assets/**/ScreenshotOnArg.cs`），询问“我可以写入 `Assets/Scripts/ScreenshotOnArg.cs` 吗？”，并在启动前按给定内容原样写入。若被拒绝：无法进行任何捕获，因此报告 `Run result: NOT VERIFIED — ScreenshotOnArg.cs not written`。

## Unreal

**解析检查：** 构建编辑器目标。编译错误会导致其失败（`Result: Failed`，非零退出码）。

- Windows：`"<UE root>/Engine/Binaries/DotNET/UnrealBuildTool/UnrealBuildTool.exe" <Project>Editor Win64 Development -Project="<absolute path>/<Project>.uproject"`
- Linux：`"<UE root>/Engine/Build/BatchFiles/Linux/Build.sh" <Project>Editor Linux Development -Project=…`
- macOS：`"<UE root>/Engine/Build/BatchFiles/Mac/Build.sh" <Project>Editor Mac Development -Project=…`

这些命令来自 Epic 的文档，记录于 `docs/engine-reference/unreal/current-best-practices.md`（“Command Line”）。

**捕获：** 直接启动进入故事所涉及的地图，按 `run-and-observe.md` 中给出的方式执行。
