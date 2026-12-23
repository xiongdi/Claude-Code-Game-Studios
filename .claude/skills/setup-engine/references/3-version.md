# /setup-engine — 第 3 节：查找当前版本

> 属于 `/setup-engine` 的一部分。`SKILL.md` 指明了何时阅读本文件；它解析出的设置以及其后续标题下的规则在此处仍然适用。

## 3. 查找当前版本

**Web：** 不进行查找，也不探测编辑器：`references/web.md`，W2（Node 与固定版本）。

一旦选定引擎：

- 如果已提供版本，则使用该版本
- 如果未提供版本，则在网络上搜索最新稳定版：
  - 搜索：`"[engine] latest stable version [current year]"`
  - 与用户确认：“最新的稳定版 [engine] 是 [version]。使用这个版本吗？”

### 将所选版本与实际安装的版本进行核对

通过网络搜索找到的版本是存在的版本，而不是用户实际拥有的版本。固定一个用户无法运行的版本，意味着后续每一条指令——构建、测试、冒烟测试、引擎参考文档——都指向一个不在本机上的引擎。

探测二进制文件（Bash），并将探测失败视为未知，绝不视为不存在：

| 引擎 | 探测方式 |
|--------|-------|
| Godot | `godot --version`，否则在 PATH 中或平台的常规安装位置查找 `godot`/`Godot_v*`（macOS：bundle 内的二进制文件，`Godot.app/Contents/MacOS/Godot`） |
| Unity | Hub 的编辑器目录，然后运行该编辑器的 `-version`——Windows 上为 `C:/Program Files/Unity/Hub/Editor/<version>/Editor/Unity.exe`，macOS 上为 `/Applications/Unity/Hub/Editor/<version>/Unity.app/Contents/MacOS/Unity`，Linux 上为 `/home/<user>/Unity/Hub/Editor/<version>/Editor/Unity`。不要使用裸 `Unity`：在 `PATH` 上它可能是 Unity 独立的 CLI，而该 CLI 会拒绝 `-version` |
| Unreal | 启动器的安装目录（Windows 上 `C:/Program Files/Epic Games/` 下的 `UE_<version>` 文件夹）；在其他平台上，询问引擎是在何处构建或安装的。编辑器默认不在 `PATH` 上 |

保留探测找到的可执行文件（对于 Godot，即裸 `godot --version` 是否成功运行——也就是说，`godot` 是否在 `PATH` 上）：第 5.5.1 节会将其写入 `commands.*` 和 `engine.path`。

然后：
- **匹配**——用一行说明并继续。
- **不匹配**——说明两个版本并询问，提供三个选项：固定已安装的版本、固定较新的版本并稍后升级，或有意固定较新的版本。记录答案；不要静默选择。
- **未找到 / 探测失败**——报告 `installed version NOT DETERMINED` 并使用所选版本继续。**不要**将其报告为“未安装引擎”：无法运行的探测并未证明其不存在。

无论结果如何，都将其作为 `Installed at pin time` 行写入第 7 节的 `VERSION.md`，以便后续读者能够区分有意提前固定版本与意外情况。

---
