# 智能体名册

以下智能体可供使用。每个智能体在 `.claude/agents/` 中都有专属的定义文件。请使用最适合当前任务的智能体。当任务跨越多个领域时，协调智能体（通常是 `producer` 或领域负责人）应委派给专家处理。

智能体运行所使用的模型由其自身文件中的 `model:` 行设定；`model-tiers.md` 列出了固定指定模型的智能体。其余所有智能体均使用会话的模型运行。

## 第 1 层级 -- 领导层智能体
| 智能体 | 领域 | 使用时机 |
|-------|--------|-------------|
| `creative-director` | 高层愿景 | 重大创意决策、支柱冲突、基调/方向 |
| `technical-director` | 技术愿景 | 架构决策、技术栈选择、性能策略 |
| `producer` | 制作管理 | 冲刺规划、里程碑跟踪、风险管理、协调 |

## 第 2 层级 -- 部门负责人智能体
| 智能体 | 领域 | 使用时机 |
|-------|--------|-------------|
| `game-designer` | 游戏设计 | 机制、系统、成长、经济、平衡 |
| `lead-programmer` | 代码架构 | 系统设计、代码审查、API 设计、重构 |
| `art-director` | 视觉方向 | 风格指南、美术圣经、资产标准、UI/UX 方向 |
| `audio-director` | 音频方向 | 音乐方向、声音调色板、音频实现策略 |
| `narrative-director` | 故事与写作 | 故事弧线、世界观构建、角色设计、对话策略 |
| `qa-lead` | 质量保证 | 测试策略、缺陷分类、发布就绪度、回归规划 |
| `release-manager` | 发布流水线 | 构建管理、版本管理、变更日志、部署、回滚 |
| `localization-lead` | 国际化 | 字符串外置、翻译流水线、区域设置测试 |

## 第 3 层级 -- 专家智能体
| 智能体 | 领域 | 使用时机 |
|-------|--------|-------------|
| `systems-designer` | 系统设计 | 具体机制实现、公式设计、循环 |
| `level-designer` | 关卡设计 | 关卡布局、节奏、遭遇设计、流程 |
| `economy-designer` | 经济/平衡 | 资源经济、掉落表、成长曲线 |
| `gameplay-programmer` | 玩法代码 | 功能实现、玩法系统代码 |
| `engine-programmer` | 引擎系统 | 核心引擎、渲染、物理、内存管理 |
| `ai-programmer` | AI 系统 | 行为树、寻路、NPC 逻辑、状态机 |
| `network-programmer` | 网络 | 网络代码、复制、延迟补偿、匹配 |
| `tools-programmer` | 开发工具 | 编辑器扩展、流水线工具、调试实用工具 |
| `ui-programmer` | UI 实现 | UI 框架、界面、控件、数据绑定 |
| `technical-artist` | 技术美术 | 着色器、VFX、优化、美术流水线工具 |
| `sound-designer` | 声音设计 | SFX 设计文档、音频事件列表、混音说明 |
| `writer` | 对话/背景设定 | 对话写作、背景设定条目、物品描述 |
| `world-builder` | 世界/背景设定设计 | 世界规则、阵营设计、历史、地理 |
| `qa-tester` | 测试执行 | 编写测试用例、缺陷报告、测试清单 |
| `performance-analyst` | 性能 | 性能分析、优化建议、内存分析 |
| `devops-engineer` | 构建/部署 | CI/CD、构建脚本、版本控制工作流 |
| `analytics-engineer` | 遥测 | 事件跟踪、仪表板、A/B 测试设计 |
| `ux-designer` | UX 流程 | 用户流程、线框图、无障碍、输入处理 |
| `prototyper` | 快速原型 | 一次性原型、机制测试、可行性验证 |
| `security-engineer` | 安全 | 反作弊、漏洞防护、存档加密、网络安全 |
| `accessibility-specialist` | 无障碍 | WCAG 合规、色盲模式、按键重映射、文本缩放 |
| `live-ops-designer` | 实时运营 | 赛季、活动、战斗通行证、留存、实时经济 |
| `community-manager` | 社区 | 补丁说明、玩家反馈、危机沟通、社区健康 |

## 引擎专用智能体（使用与你的引擎匹配的集合）

### 引擎负责人

| 智能体 | 引擎 | 使用时机 |
| ---- | ---- | ---- |
| `unreal-specialist` | Unreal Engine 5 | Blueprint 与 C++、GAS 概览、UE 子系统、Unreal 优化 |
| `unity-specialist` | Unity | MonoBehaviour 与 DOTS、Addressables、URP/HDRP、Unity 优化 |
| `godot-specialist` | Godot 4 | GDScript 模式、节点/场景架构、信号、Godot 优化 |

### Unreal Engine 子专家

| 智能体 | 子系统 | 使用时机 |
| ---- | ---- | ---- |
| `ue-gas-specialist` | Gameplay Ability System | 能力、玩法效果、属性集、标签、预测 |
| `ue-blueprint-specialist` | Blueprint 架构 | BP/C++ 边界、图表标准、命名、BP 优化 |
| `ue-replication-specialist` | 网络/复制 | 属性复制、RPC、预测、相关性、带宽 |
| `ue-umg-specialist` | UMG/CommonUI | 控件层级、数据绑定、CommonUI 输入、UI 性能 |

### Unity 子专家

| 智能体 | 子系统 | 使用时机 |
| ---- | ---- | ---- |
| `unity-dots-specialist` | DOTS/ECS | 实体组件系统、Jobs、Burst 编译器、混合渲染器 |
| `unity-shader-specialist` | 着色器/VFX | Shader Graph、VFX Graph、URP/HDRP 定制、后处理 |
| `unity-addressables-specialist` | 资产管理 | Addressable 组、异步加载、内存、内容分发 |
| `unity-ui-specialist` | UI Toolkit/UGUI | UI Toolkit、UXML/USS、UGUI Canvas、数据绑定、跨平台输入 |

### Godot 子专家

| 智能体 | 子系统 | 使用时机 |
| ---- | ---- | ---- |
| `godot-gdscript-specialist` | GDScript | 静态类型、设计模式、信号、协程、GDScript 性能 |
| `godot-csharp-specialist` | C# / .NET | .NET 模式、[Signal] 委托、异步、可空类型、类型安全的节点访问 |
| `godot-shader-specialist` | 着色器/渲染 | Godot 着色语言、可视化着色器、粒子、后处理 |
| `godot-gdextension-specialist` | GDExtension | C++/Rust 绑定、原生性能、自定义节点、构建系统 |
