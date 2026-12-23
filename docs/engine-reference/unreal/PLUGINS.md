# Unreal Engine 5.8 — 可选插件与系统

**最后验证：** 2026-10-17（5.8 状态标记、Mover、Iris、AI Assistant、MCP Server、Raw Input）；2026-02-13（文件其余部分，基于 5.7 编写）

本文档索引了 Unreal Engine 5.8 中可用的**可选插件与系统**。
这些内容不属于核心引擎，但常用于特定类型的游戏。

---

## 如何使用本指南

**✅ 有详细文档** - 参见 `plugins/` 目录中的全面指南
**🟡 仅有简要概述** - 链接到官方文档，使用 WebSearch 获取详细信息
**⚠️ 实验性** - 未来版本中可能会有破坏性变更
**📦 需要插件** - 必须在 `Edit > Plugins` 中启用

### UE 5.8 安装中的状态标记

Epic 自己的 `.uplugin` 标记决定了插件窗口将插件显示为 Beta 还是 Experimental。以下内容读取自 UE 5.8.1 安装（`Engine/Plugins/...`），时间为 2026-10-17；如果下文的某条状态行与此表不一致，以该表为准，因为这是引擎自身的说法。

| 插件 | `.uplugin` | 5.8 标记 |
|--------|-----------|----------|
| Gameplay Abilities | `Runtime/GameplayAbilities/GameplayAbilities.uplugin` | 无（非 Beta/Experimental） |
| CommonUI | `Runtime/CommonUI/CommonUI.uplugin` | 无 |
| PCG | `PCG/PCG.uplugin` | 无；默认启用 |
| Gameplay Cameras | `Cameras/GameplayCameras/GameplayCameras.uplugin` | Experimental；默认启用 |
| Mass Gameplay / Mass Crowd | `Runtime/MassGameplay/MassGameplay.uplugin`, `AI/MassCrowd/MassCrowd.uplugin` | Experimental（MassEntity 本身是引擎代码，`Engine/Source/Runtime/MassEntity`） |
| Niagara Fluids | `FX/NiagaraFluids/NiagaraFluids.uplugin` | Beta |
| Water | `Experimental/Water/Water.uplugin` | Experimental |
| Landmass | `Experimental/Landmass/Landmass.uplugin` | Beta |
| Chaos Destruction (Geometry Collection) | `Experimental/GeometryCollectionPlugin/GeometryCollectionPlugin.uplugin` | Beta |
| Chaos Vehicles | `Experimental/ChaosVehiclesPlugin/ChaosVehiclesPlugin.uplugin` | Experimental |
| Geometry Scripting | `Runtime/GeometryScripting/GeometryScripting.uplugin` | 无 |
| Mover / ChaosMover | `Experimental/Mover/Mover.uplugin`, `Experimental/ChaosMover/ChaosMover.uplugin` | Experimental |
| Iris | `Experimental/Iris/Iris.uplugin` | Beta（5.8 发行说明称 Iris“已可供被许可方用于生产环境”） |
| Replication Graph | `Runtime/ReplicationGraph/ReplicationGraph.uplugin` | Beta（无弃用标记） |
| AI Assistant | `Experimental/AIAssistant/AIAssistant.uplugin` | Experimental |
| Raw Input | `Experimental/RawInput/RawInput.uplugin` | `"DeprecatedEngineVersion": "5.8"` |
| Game Input (Windows) | `GameInputWindows/GameInputWindows.uplugin` | Beta |
| OpenXR | `Runtime/OpenXR/OpenXR.uplugin` | 无 |
| Enhanced Input, MetaSound | `EnhancedInput/EnhancedInput.uplugin`, `Runtime/Metasound/Metasound.uplugin` | 无；默认启用 |

---

## 生产就绪系统（有详细文档）

### ✅ Gameplay Ability System (GAS)
- **用途：** 模块化能力系统（能力、属性、效果、冷却、消耗）
- **何时使用：** RPG、MOBA、带能力的射击游戏，以及任何基于能力的玩法
- **知识缺口：** GAS 自 UE4 起已稳定，UE5 的改进在训练截止之后
- **状态：** 生产就绪
- **插件：** `GameplayAbilities`（内置，在 Plugins 中启用）
- **详细文档：** [plugins/gameplay-ability-system.md](plugins/gameplay-ability-system.md)
- **官方：** https://docs.unrealengine.com/5.7/en-US/gameplay-ability-system-for-unreal-engine/

---

### ✅ CommonUI
- **用途：** 跨平台 UI 框架（自动路由游戏手柄/鼠标/触摸输入）
- **何时使用：** 多平台游戏（主机 + PC）、与输入方式无关的 UI
- **知识缺口：** 在 UE5+ 中已生产就绪，重大改进在训练截止之后
- **状态：** 生产就绪
- **插件：** `CommonUI`（内置，在 Plugins 中启用）
- **详细文档：** [plugins/common-ui.md](plugins/common-ui.md)
- **官方：** https://docs.unrealengine.com/5.7/en-US/commonui-plugin-for-advanced-user-interfaces-in-unreal-engine/

---

### ✅ Gameplay Camera System
- **用途：** 模块化相机管理（相机模式、混合、上下文感知相机）
- **何时使用：** 需要动态相机行为的游戏（第三人称、瞄准、载具）
- **知识缺口：** UE 5.5 新增，完全在训练截止之后
- **状态：** ⚠️ Experimental（UE 5.5-5.8；在 5.8 中仍标记为 Experimental）
- **插件：** `GameplayCameras`（内置，在 Plugins 中启用）
- **详细文档：** [plugins/gameplay-camera-system.md](plugins/gameplay-camera-system.md)
- **官方：** https://docs.unrealengine.com/5.7/en-US/gameplay-cameras-in-unreal-engine/

---

### ✅ PCG（程序化内容生成）
- **用途：** 基于节点的程序化世界生成（植被、道具、地形细节）
- **何时使用：** 开放世界、程序化关卡、大规模环境填充
- **知识缺口：** 在 UE 5.0-5.6 中为实验性，5.7 中生产就绪；5.8 增加了手动编辑、复杂属性和嵌入式子图
- **状态：** 生产就绪（自 UE 5.7 起）
- **插件：** `PCG`（内置，在 Plugins 中启用）
- **详细文档：** [plugins/pcg.md](plugins/pcg.md)
- **官方：** https://docs.unrealengine.com/5.7/en-US/procedural-content-generation-in-unreal-engine/

---

## 其他插件（简要概述）

### 🟡 Mass Entity
- **用途：** 用于大规模 AI/人群的高性能 ECS（10,000+ 实体）
- **何时使用：** RTS、城市模拟器、大规模人群、大规模 AI
- **状态：** `MassGameplay` 和 `MassCrowd` 在 5.8 中标记为 Experimental。5.8 对 Mass 进行了全面改造：Mass Signals 移入核心引擎，实体可以在游戏线程之外创建，并且新的 MassCore 模块将核心实体系统与 MassGameplay 分离
- **插件：** `MassGameplay`、`MassCrowd`（在 5.8 中 MassEntity 是引擎代码，不是插件）
- **官方：** https://docs.unrealengine.com/5.7/en-US/mass-entity-in-unreal-engine/

---

### 🟡 Niagara Fluids
- **用途：** GPU 流体模拟（烟雾、火焰、液体）
- **何时使用：** 逼真的火焰/烟雾效果、水体模拟
- **状态：** Beta（5.8 标记）
- **插件：** `NiagaraFluids`（内置）
- **官方：** https://docs.unrealengine.com/5.7/en-US/niagara-fluids-in-unreal-engine/

---

### 🟡 Water Plugin
- **用途：** 海洋、河流、湖泊渲染及浮力
- **何时使用：** 包含水体的游戏、船只、游泳
- **状态：** Experimental（5.8 标记）
- **插件：** `Water`（内置）
- **官方：** https://docs.unrealengine.com/5.7/en-US/water-system-in-unreal-engine/

---

### 🟡 Landmass Plugin
- **用途：** 地形雕刻与景观编辑
- **何时使用：** 大规模地形修改、程序化景观
- **状态：** Beta（5.8 标记）
- **插件：** `Landmass`（内置）
- **官方：** https://docs.unrealengine.com/5.7/en-US/landmass-plugin-in-unreal-engine/

---

### 🟡 Chaos Destruction
- **用途：** 实时破碎与破坏
- **何时使用：** 可破坏环境（墙壁、建筑、物体）
- **状态：** Beta（5.8 中 `GeometryCollectionPlugin` 的标记）
- **插件：** `GeometryCollectionPlugin`（内置）
- **官方：** https://docs.unrealengine.com/5.7/en-US/destruction-in-unreal-engine/

---

### 🟡 Chaos Vehicle
- **用途：** 高级载具物理（轮式载具、悬挂）
- **何时使用：** 赛车游戏、载具密集型玩法
- **状态：** Experimental（5.8 标记；取代 PhysX Vehicles）
- **插件：** `ChaosVehiclesPlugin`（内置）
- **官方：** https://docs.unrealengine.com/5.7/en-US/chaos-vehicles-overview-in-unreal-engine/

---

### 🟡 Geometry Scripting
- **用途：** 运行时程序化网格生成与编辑
- **何时使用：** 动态网格创建、程序化建模
- **状态：** 生产就绪（UE 5.1+）
- **插件：** `GeometryScripting`（内置）
- **官方：** https://docs.unrealengine.com/5.7/en-US/geometry-scripting-in-unreal-engine/

---

### 🟡 Motion Design Tools
- **用途：** 动态图形、程序化动画、关键帧动画
- **何时使用：** UI 动画、程序化运动、关键帧序列
- **状态：** Experimental → 生产就绪（UE 5.4+）
- **插件：** `MotionDesign`（内置）
- **官方：** https://docs.unrealengine.com/5.7/en-US/motion-design-mode-in-unreal-engine/

---

## 实验性插件（谨慎使用）

### ⚠️ AI Assistant（UE 5.7+）
- **用途：** 编辑器内的 AI 指导与帮助
- **状态：** Experimental
- **插件：** `AIAssistant`（Experimental，在 5.8 中默认关闭）
- **官方：** 在 UE 5.7 发行说明中公布

---

### ⚠️ MCP Server（UE 5.8+）
- **用途：** 让智能体 AI 系统连接到 Unreal Editor，以理解引擎和项目，并帮助构建资产或系统
- **状态：** Experimental
- **官方：** UE 5.8 发行说明，*MCP Server (Experimental)*

---

### ⚠️ Mover / ChaosMover
- **用途：** 带回滚和预测的角色与物体移动框架
- **状态：** Experimental（5.8 标记）。5.8 继续“为将 Mover 移出 Experimental 状态而进行的架构工作”
- **5.8 变更：** PhysicsMover / NetworkPhysicsLiaison 代码已从 Mover 插件中移除；请使用 `ChaosMover`

---

### ⚠️ OpenXR（VR/AR）
- **用途：** 跨平台 VR/AR 支持
- **何时使用：** VR/AR 游戏
- **状态：** VR 生产就绪，AR 为 Experimental
- **插件：** `OpenXR`（内置）
- **官方：** https://docs.unrealengine.com/5.7/en-US/openxr-in-unreal-engine/

---

### ⚠️ Online Subsystem（EOS、Steam 等）
- **用途：** 平台无关的在线服务（匹配、好友、成就）
- **何时使用：** 具有在线功能的多玩家游戏
- **状态：** 生产就绪
- **插件：** `OnlineSubsystem`、`OnlineSubsystemEOS`、`OnlineSubsystemSteam`
- **官方：** https://docs.unrealengine.com/5.7/en-US/online-subsystem-in-unreal-engine/

---

## 已弃用插件（新项目应避免使用）

### ❌ PhysX Vehicles
- **已弃用：** 请改用 Chaos Vehicles
- **状态：** 遗留，不推荐

---

### ❌ Old Replication Graph
- **已弃用：** 由 Iris 取代（UE 5.1+）
- **状态：** 现代网络功能请使用 Iris。注意：在 5.8 中，`ReplicationGraph` 插件带有 Beta 标记且没有弃用标记，因此这只是建议，并非引擎层面的弃用

---

### ❌ Raw Input
- **已弃用：** 在 UE 5.8 中（`"DeprecatedEngineVersion": "5.8"`）
- **状态：** 请使用 Game Input for Windows 插件（`GameInputWindows`，Beta）

---

## 按需 WebSearch 策略

对于上文未列出的插件，当用户提问时，请采用以下方法：

1. **WebSearch** 查找最新文档：`"Unreal Engine 5.8 [plugin name]"`
2. 验证该插件是否：
   - 在训练截止之后（超出 2025 年 5 月的训练数据）
   - 是 Experimental 还是生产就绪
   - 在 UE 5.8 中仍受支持
3. 可选：将发现缓存到 `plugins/[plugin-name].md` 以供将来参考

---

## 快速决策指南

**我需要能力/技能/增益效果** → **Gameplay Ability System (GAS)**
**我需要跨平台 UI（主机 + PC）** → **CommonUI**
**我需要动态相机** → **Gameplay Camera System**
**我需要程序化世界** → **PCG**
**我需要大规模人群（数千个 AI）** → **Mass Entity**
**我需要可破坏环境** → **Chaos Destruction**
**我需要载具** → **Chaos Vehicles**
**我需要水体/海洋** → **Water Plugin**
**我需要 VR/AR** → **OpenXR**

---

**最后更新：** 2026-10-17
**引擎版本：** Unreal Engine 5.8
**来源（5.8）：** UE 5.8 发行说明 https://dev.epicgames.com/documentation/en-us/unreal-engine/unreal-engine-5-8-release-notes?application_version=5.8（Mass、Iris、Mover、MCP Server、Raw Input 升级说明）；UE 5.8.1 安装中的 `.uplugin` 文件，路径见上方状态表
**LLM 知识截止：** 2025 年 5 月
