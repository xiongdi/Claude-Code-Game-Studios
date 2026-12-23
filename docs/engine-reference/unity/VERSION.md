# Unity 引擎 — 版本参考

| 字段 | 值 |
|-------|-------|
| **引擎版本** | Unity 6.3 LTS |
| **固定版本时已安装的版本** | 未确定 — `/setup-engine` §3 会探测已安装的编辑器并将结果记录在此处。 |
| **发布日期** | 2025 年 12 月 |
| **固定版本线上的最新编辑器** | 6000.3.26f1（2026 年 10 月 8 日） |
| **项目固定版本日期** | 2026-02-13 |
| **文档最后验证日期** | 2026-10-17（发布时间线、更新的版本、最新的 6.3 LTS 编辑器）；2026-02-13（目录其余部分） |
| **LLM 知识截止日期** | 2025 年 5 月 |

## 知识缺口警告

2025 年 5 月是工作室所运行的所有模型的下限：更新的模型可能知道得更多，但请先查阅此文件夹。

LLM 的训练数据可能只覆盖到 Unity 约 2022 LTS（2022.3）。整个 Unity 6 发布系列（原 Unity 2023 Tech Stream）引入了模型并不知晓的重大变更。在建议任何 Unity API 调用之前，请务必交叉核对本目录。

## 已安装版本缺口警告

上述警告是单向的——它涵盖的是**模型**所知少于本固定版本的情况。反向缺口是真实存在的，且 `/setup-engine` §3 有意制造了它（“固定较新的版本，之后再升级”）：本参考可能**领先于已安装的编辑器**，此时代理若正确引用本参考，就会给出在本地无法编译的 API。**在信任任何带版本限定的说法之前，请先检查上方的 `固定版本时已安装的版本`**——`未确定` 意味着缺口未知，而非不存在。

## 截止日期之后的版本时间线

| 版本 | 发布 | 风险等级 | 关键主题 |
|---------|---------|------------|-----------|
| 6.2 | 2025 年 8 月 | 中 | 受支持的更新版本：编辑器中的 Unity AI（beta）、Mesh LOD、UI Toolkit 的 World Space UI、Graph Toolkit、Android XR 手部网格 |
| 6.3 LTS | 2025 年 12 月 | 高 | 自 6.0 以来的首个 LTS（两年支持期）：Platform Toolkit、Nintendo Switch 2 支持、Android XR、桌面屏幕阅读器支持、Shader Build Settings |

## 固定版本之后的新版本（6.4 至 6.7）

**固定版本不变：仍为 Unity 6.3 LTS，即最新的 LTS。** 以下是其后发布的受支持的更新版本。本目录中没有其他内容涵盖它们的 API，因此在对照 Unity 对应版本的文档核实之前，请将任何 6.4+ 的 API 视为未确认。6.0 LTS 的支持已于 2026 年 10 月结束。

| 版本 | 发布 | 状态（2026-10-17） | 关键主题 |
|---------|---------|---------------------|-----------|
| 6.4 | 2026 年 3 月 | 已停止支持 | ECS（Entities、Collections、Mathematics、Entities Graphics）作为 Core 包发布、Project Auditor 内置于编辑器、Windows 上的 DirectStorage、`EntityId` 取代 `InstanceID`、URP 兼容模式被移除，改用 Render Graph |
| 6.5 | 2026 年 6 月 | 已停止支持 | 实体统一（`InstanceID` 到 `EntityId`）、面向 CoreCLR 编辑器的 Editor Lifecycle API、2D（自定义光照与阴影、`RenderSprite` API、Physics Core 2D）、移动端的片上后处理、内置渲染管线被弃用 |
| 6.6 | 2026 年 9 月 | 支持至 6.7 发布 | Unity 6 系列的最后一个受支持版本：新项目的 Play Mode 默认跳过域重载、Content Directories、Build Analysis 窗口、WebGPU 作为生产级 Web 选项 |
| 6.7 | Beta | 未发布 | 6000.7.0b1 于 2026 年 9 月 17 日发布，最新的 6000.7.0b5 于 2026 年 10 月 15 日发布；Unity 的 6.6 公告称其为 6.7 LTS |

日期与状态，验证于 2026-10-17：6.4（2026 年 3 月 17 日公布；编辑器 6000.4.0f1 于 3 月 18 日发布）https://discussions.unity.com/t/unity-6-4-is-now-available/1713245 以及 https://docs.unity.com/en-us/engine/6000.6/manual/whats-new/unity64；6.5（2026 年 6 月 15 日）https://discussions.unity.com/t/unity-6-5-is-now-available/1723176 以及 https://docs.unity.com/en-us/engine/6000.5/manual/whats-new/unity65；6.6（编辑器 6000.6.0f1 于 8 月 31 日发布，2026 年 9 月 1 日公布，最新的 6000.6.6f1 于 10 月 15 日发布）https://discussions.unity.com/t/unity-6-6-is-now-available/1735357。6.4 和 6.5 的帖子带有横幅“This supported release has reached end of life”（6.4 指向 6.5 或更高版本，6.5 指向 6.6 或更高版本）；6.6 的帖子称其受支持“until the next release - in this case 6.7 - arrives”，并且“brings you one step closer to the 6.7 LTS”。编辑器版本与发布日期来自 Unity 的发布 API https://services.api.unity.com/unity/editor/release/v1/releases（6.3 LTS 首个编辑器 6000.3.0f1 于 2025 年 12 月 3 日发布；最新的 6000.3.26f1 于 2026 年 10 月 8 日发布）。升级固定版本是待 6.7 LTS 发布并由 `/setup-engine` 重新固定版本时的决定；在此之前，新项目仍使用 6.3 LTS。

## 截止日期之前的 Unity 6 版本

这两个版本早于 2025 年 5 月的截止日期，因此不属于截止日期之后的版本。上述知识缺口警告仍然适用于它们：在对照本目录核实之前，请将其 API 视为未确认。

| 版本 | 发布 | 风险等级 | 关键主题 |
|---------|---------|------------|-----------|
| 6.0 LTS | 2024 年 10 月 | 高 | Unity 6 发布：GPU Resident Drawer、URP 的 Render Graph、多人游戏工作流、移动 Web、新的更新版本类型 |
| 6.1 | 2025 年 4 月 | 中 | 首个受支持的更新版本：URP Deferred+ 路径、可变速率着色、Project Auditor、Unity Web 的 WebGPU、可折叠/大屏 Android |

发布日期验证于 2026-10-17，对照 Unity 的公告：6.0（2024 年 10 月 17 日）https://unity.com/blog/introducing-unity-6-launch，6.1（2025 年 4 月 24 日）https://unity.com/blog/unity-6-1-is-now-available，6.2（2025 年 8 月 12 日）https://discussions.unity.com/t/6-2-is-now-available/1677060，6.3 LTS（2025 年 12 月 4 日）https://unity.com/blog/unity-6-3-lts-is-now-available。支持窗口：https://unity.com/releases/unity-6/support（6.0 LTS 支持至 2026 年 10 月，6.3 LTS 支持至 2027 年 12 月）。

## 从 2022 LTS 到 Unity 6.3 LTS 的重大变更

### 破坏性变更
- **Entities/DOTS**：Entities 1.0+ 中的重大 API 重构，ECS 模式的彻底重新设计
- **Input System**：旧版 Input Manager 被弃用，新的 Input System 成为默认
- **渲染**：URP/HDRP 重大升级，SRP Batcher 改进
- **Addressables**：资产管理工作流变更
- **脚本**：支持 C# 9，新的 API 模式

### 新功能（截止日期之后）
- **DOTS**：可用于生产的实体组件系统（Entities 1.3+）
- **图形**：增强的 URP/HDRP 管线、GPU Resident Drawer
- **多人游戏**：Netcode for GameObjects 改进
- **UI Toolkit**：可用于运行时 UI（新项目中取代 UGUI）
- **异步资源加载**：改进的 Addressables 性能
- **Web**：WebGPU 支持

### 已弃用的系统
- **旧版 Input Manager**：使用新的 Input System 包
- **旧版粒子系统**：使用 Visual Effect Graph
- **UGUI**：仍受支持，但新项目推荐使用 UI Toolkit
- **旧 ECS（GameObjectEntity）**：已被现代 DOTS/Entities 取代

## 已验证来源

- 官方文档：https://docs.unity3d.com/6000.0/Documentation/Manual/index.html
- Unity 6 发布：https://unity.com/releases/unity-6
- Unity 6.0 发布：https://unity.com/blog/introducing-unity-6-launch
- Unity 6.1 公告：https://unity.com/blog/unity-6-1-is-now-available
- Unity 6.2 公告：https://discussions.unity.com/t/6-2-is-now-available/1677060
- Unity 6.3 LTS 公告：https://unity.com/blog/unity-6-3-lts-is-now-available
- 迁移指南：https://docs.unity3d.com/6000.0/Documentation/Manual/upgrade-guides.html
- Unity 6 支持：https://unity.com/releases/unity-6/support
- Unity 6.4 公告：https://discussions.unity.com/t/unity-6-4-is-now-available/1713245
- Unity 6.5 公告：https://discussions.unity.com/t/unity-6-5-is-now-available/1723176
- Unity 6.6 公告：https://discussions.unity.com/t/unity-6-6-is-now-available/1735357
- 编辑器发布 API：https://services.api.unity.com/unity/editor/release/v1/releases
- C# API 参考：https://docs.unity3d.com/6000.0/Documentation/ScriptReference/index.html
