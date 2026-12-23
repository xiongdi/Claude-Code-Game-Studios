# Unreal Engine — 版本参考

| 字段 | 值 |
|-------|-------|
| **引擎版本** | Unreal Engine 5.8 |
| **固定版本时已安装的版本** | 未确定 — `/setup-engine` §3 会探测已安装的编辑器，并将结果记录在此处。 |
| **发布日期** | 2026 年 6 月（5.8.0）；最新热修复 5.8.3，2026 年 9 月 |
| **项目固定版本日期** | 2026-10-17 |
| **文档最后验证日期** | 2026-10-18（`modules/networking.md` 中的 Iris 状态，`modules/rendering.md` 中的 MegaLights）；2026-10-17（发布时间线、5.8 发行说明以及本目录中记录的 5.8 变更）；2026-02-13（本目录其余部分，基于 5.7 编写） |
| **LLM 知识截止日期** | 2025 年 5 月 |

## 知识缺口警告

2025 年 5 月是工作室所运行的每个模型的知识下限：更新的模型可能知道得更多，但请先查阅本文件夹。

LLM 的训练数据很可能只覆盖到 Unreal Engine ~5.3。5.4 到 5.8 版本引入了模型**并不**知晓的重大变更（5.4 和 5.5 早于截止日期，但并未得到可靠覆盖）。在建议任何 Unreal API 调用之前，务必先与本目录交叉核对。

## 已安装版本缺口警告

上述警告是单向的——它涵盖的是**模型**所知少于本固定版本的情况。反向缺口同样真实存在，且 `/setup-engine` §3 有意制造了它（“固定较新的版本，之后再升级”）：本参考可能**领先于已安装的编辑器**，而代理若正确地引用了它，就会生成在本地无法编译的 API。**在信任任何带版本限定的说法之前，请先检查上方的 `固定版本时已安装的版本`**——`未确定` 意味着缺口未知，而非不存在。

## 截止日期之后的版本时间线

| 版本 | 发布日期 | 风险等级 | 关键主题 |
|---------|---------|------------|-----------|
| 5.6 | 2025 年 6 月 | 中 | 60 Hz 下的大型开放世界（硬件光线追踪 Lumen 性能、Fast Geometry Streaming 插件，实验性）、引擎内置 MetaHuman Creator、编辑器内动画与绑定工具 |
| 5.7 | 2025 年 11 月 | 高 | PCG 达到生产就绪、Substrate 达到生产就绪（新项目默认启用）、MegaLights Beta、编辑器内 AI Assistant（实验性） |
| 5.8 | 2026 年 6 月 | 高 | MegaLights 达到生产就绪、Iris 复制达到生产就绪、Mesh Terrain（实验性）、Lumen Lite（Beta）、Enhanced Input 与 Common UI 统一、MCP Server 插件（实验性）、最低要求 C++20、Windows 上默认音频后端为 WASAPI、移动端默认启用多通道延迟渲染 |

## 截止日期之前的 Unreal Engine 5 版本

这两个版本早于 2025 年 5 月的截止日期，因此不属于截止日期之后的版本。上述知识缺口警告仍然适用于它们：在对照本目录检查之前，请将其 API 视为未经确认。

| 版本 | 发布日期 | 风险等级 | 关键主题 |
|---------|---------|------------|-----------|
| 5.4 | 2024 年 4 月 | 高 | Motion Matching 达到生产就绪、Choosers、动画创作（Modular Control Rig、Sequencer 重构）、Nanite Tessellation（实验性）、Motion Design 模式 |
| 5.5 | 2024 年 11 月 | 高 | 引入 MegaLights、Substrate 进入 Beta、Sequencer 动画创作、移动游戏开发、众多功能达到生产就绪 |

发布日期已于 2026-10-17 对照 Epic 的发布公告帖验证：
5.4（2024 年 4 月 23 日）https://forums.unrealengine.com/t/unreal-engine-5-4-released/1817064，
5.5（2024 年 11 月 12 日）https://forums.unrealengine.com/t/unreal-engine-5-5-released/2117936，
5.6（2025 年 6 月 3 日）https://forums.unrealengine.com/t/unreal-engine-5-6-released/2538952，
5.7（2025 年 11 月 12 日）https://forums.unrealengine.com/t/unreal-engine-5-7-released/2673913，
5.8（2026 年 6 17 日）https://forums.unrealengine.com/t/unreal-engine-5-8-released/2729274。
热修复 5.8.1（2026 年 7 月 28 日）、5.8.2（2026 年 8 月 25 日）和 5.8.3（2026 年 9 月 22 日）：
https://forums.unrealengine.com/t/5-8-3-hotfix-released/2833315。关键主题来自相同的帖子以及 5.7 和 5.8 的发行说明（见下方的已验证来源）。

## 从 UE 5.3 到 UE 5.8 的重大变更

### 破坏性变更
- **Substrate 材质系统**：新的材质框架（取代旧版材质）；在 5.7+ 中创建的新项目会自动启用它
- **PCG（程序化内容生成）**：达到生产就绪，API 有重大变更
- **MegaLights**：面向大量投射阴影的动态光源的新照明系统；在 5.8 中达到生产就绪
- **动画创作**：新的绑定与动画工具
- **最低要求 C++20（5.8）**：`CppStandardVersion.Cpp14` 和 `Cpp17` 已废弃，不再能编译
- **5.8 API 移除**：移除了 5.0-5.6 中已弃用的动画、Control Rig 和 Live Link 符号；Mover 中的 PhysicsMover 被移除，改用 ChaosMover — 参见 `breaking-changes.md`

### 新功能（截止日期之后）
- **MegaLights**：大规模动态照明（在 5.8 中达到生产就绪）
- **Substrate 材质**：生产就绪的模块化材质系统（5.7）
- **PCG 框架**：程序化世界生成（在 5.7 中达到生产就绪）
- **Iris**：复制系统，在 5.8 中达到生产就绪
- **Lumen Lite（5.8，Beta）**：中等质量的全局光照设置，是当前世代掌机上的默认选项
- **Mesh Terrain（5.8，实验性）**：超越高度场地形的基于网格的地形
- **增强的虚拟制片**：MetaHuman 集成、更深入的 VP 工作流
- **动画改进**：更好的绑定、混合、程序化动画
- **AI Assistant（5.7）**：编辑器内 AI 帮助（实验性）
- **MCP Server（5.8）**：让代理式 AI 系统连接到 Unreal Editor 的编辑器插件（实验性）

### 已弃用的系统
- **旧版材质系统**：新项目请迁移到 Substrate
- **旧 PCG API**：使用新的生产就绪 PCG API（5.7+）
- **Raw Input 插件（5.8）**：已弃用，改用 Game Input for Windows 插件
- **`UE_LOG`（5.8）**：仍受支持；Epic 表示它“最终将被弃用”，并要求使用 `UE_LOGF`

## 已验证来源

- 官方文档：https://dev.epicgames.com/documentation/en-us/unreal-engine/unreal-engine-5-8-documentation?application_version=5.8
- UE 5.8 发行说明：https://dev.epicgames.com/documentation/en-us/unreal-engine/unreal-engine-5-8-release-notes?application_version=5.8
- UE 5.8 发布帖：https://forums.unrealengine.com/t/unreal-engine-5-8-released/2729274
- UE 5.8.3 热修复：https://forums.unrealengine.com/t/5-8-3-hotfix-released/2833315
- UE 5.7 发行说明：https://dev.epicgames.com/documentation/en-us/unreal-engine/unreal-engine-5-7-release-notes
- 5.7 新功能：https://dev.epicgames.com/documentation/en-us/unreal-engine/whats-new
- UE 5.7 公告：https://www.unrealengine.com/en-US/news/unreal-engine-5-7-is-now-available
- UE 5.5 博客：https://www.unrealengine.com/en-US/blog/unreal-engine-5-5-is-now-available
- 迁移指南：https://dev.epicgames.com/documentation/en-us/unreal-engine/upgrading-projects-to-newer-versions-of-unreal-engine
- 引擎源码，于 2026-10-17 从 UE 5.8.1 安装中读取：`Engine/Source/Programs/UnrealBuildTool/System/CppCompileEnvironment.cs`（C++ 标准）、`Engine/Source/Runtime/RenderCore/Private/RenderUtils.cpp`（Substrate 默认值）
