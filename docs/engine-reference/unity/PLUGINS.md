# Unity 6.3 LTS — 可选包与系统

**最后验证时间：** 2026-02-13

本文档索引了 Unity 6.3 LTS 中可用的**可选包与系统**。
这些内容不属于核心引擎，但通常用于特定类型的游戏。

---

## 如何使用本指南

**✅ 提供详细文档** - 参见 `plugins/` 目录获取全面指南
**🟡 仅提供简要概述** - 链接至官方文档，详情请使用 WebSearch
**⚠️ 预览版** - 未来版本中可能会有破坏性变更
**📦 需要安装包** - 通过 Package Manager 安装

---

## 生产就绪的包（提供详细文档）

### ✅ Cinemachine
- **用途：** 虚拟相机系统（动态相机、过场动画、相机混合）
- **何时使用：** 第三人称游戏、过场动画、复杂的相机行为
- **知识缺口：** Cinemachine 3.0+（Unity 6）相比 2.x 有重大 API 变更
- **状态：** 生产就绪
- **包：** `com.unity.cinemachine`（Package Manager）
- **详细文档：** [plugins/cinemachine.md](plugins/cinemachine.md)
- **官方文档：** https://docs.unity3d.com/Packages/com.unity.cinemachine@3.0/manual/index.html

---

### ✅ Addressables
- **用途：** 高级资源管理（异步加载、远程内容、内存控制）
- **何时使用：** 大型项目、DLC、远程内容分发
- **知识缺口：** Unity 6 的改进、更好的性能
- **状态：** 生产就绪
- **包：** `com.unity.addressables`（Package Manager）
- **详细文档：** [plugins/addressables.md](plugins/addressables.md)
- **官方文档：** https://docs.unity3d.com/Packages/com.unity.addressables@2.0/manual/index.html

---

### ✅ DOTS / Entities (ECS)
- **用途：** 面向数据的技术栈（用于大规模场景的高性能 ECS）
- **何时使用：** 拥有数千个实体的游戏、RTS、模拟类游戏
- **知识缺口：** Entities 1.3+（Unity 6）已生产就绪，相比 0.x 有重大重写
- **状态：** 生产就绪（自 Unity 6.3 LTS 起）
- **包：** `com.unity.entities`（Package Manager）
- **详细文档：** [plugins/dots-entities.md](plugins/dots-entities.md)
- **官方文档：** https://docs.unity3d.com/Packages/com.unity.entities@1.3/manual/index.html

---

## 其他生产就绪的包（简要概述）

### 🟡 Input System（已涵盖）
- **用途：** 现代输入处理（可重新绑定、跨平台）
- **状态：** 生产就绪（Unity 6 中为默认）
- **包：** `com.unity.inputsystem`
- **文档：** 参见 [modules/input.md](modules/input.md)
- **官方文档：** https://docs.unity3d.com/Packages/com.unity.inputsystem@1.11/manual/index.html

---

### 🟡 UI Toolkit（已涵盖）
- **用途：** 现代运行时 UI（类似 HTML/CSS、性能优异）
- **状态：** 生产就绪（Unity 6）
- **包：** 内置
- **文档：** 参见 [modules/ui.md](modules/ui.md)
- **官方文档：** https://docs.unity3d.com/Packages/com.unity.ui@2.0/manual/index.html

---

### 🟡 Visual Effect Graph (VFX Graph)
- **用途：** GPU 加速的粒子系统（数百万粒子）
- **何时使用：** 大规模视觉特效、火焰、烟雾、魔法、爆炸
- **状态：** 生产就绪
- **包：** `com.unity.visualeffectgraph`（仅限 URP/HDRP）
- **官方文档：** https://docs.unity3d.com/Packages/com.unity.visualeffectgraph@17.0/manual/index.html

---

### 🟡 Shader Graph
- **用途：** 可视化着色器编辑器（基于节点的着色器创建）
- **何时使用：** 无需编写 HLSL 代码即可创建自定义着色器
- **状态：** 生产就绪
- **包：** `com.unity.shadergraph`（URP/HDRP）
- **官方文档：** https://docs.unity3d.com/Packages/com.unity.shadergraph@17.0/manual/index.html

---

### 🟡 Timeline
- **用途：** 过场动画编排（过场动画、脚本化事件）
- **何时使用：** 剧情驱动型游戏、过场动画、脚本化序列
- **状态：** 生产就绪
- **包：** `com.unity.timeline`（内置）
- **官方文档：** https://docs.unity3d.com/Packages/com.unity.timeline@1.8/manual/index.html

---

### 🟡 Animation Rigging
- **用途：** 运行时 IK、程序化动画
- **何时使用：** 脚部 IK、瞄准偏移、程序化肢体放置
- **状态：** 生产就绪（Unity 6）
- **包：** `com.unity.animation.rigging`
- **官方文档：** https://docs.unity3d.com/Packages/com.unity.animation.rigging@1.3/manual/index.html

---

### 🟡 ProBuilder
- **用途：** 编辑器内 3D 建模（关卡原型制作、灰盒建模）
- **何时使用：** 快速原型制作、关卡布局
- **状态：** 生产就绪
- **包：** `com.unity.probuilder`
- **官方文档：** https://docs.unity3d.com/Packages/com.unity.probuilder@6.0/manual/index.html

---

### 🟡 Netcode for GameObjects
- **用途：** Unity 官方多人网络
- **何时使用：** 多人游戏（客户端-服务器架构）
- **状态：** 生产就绪
- **包：** `com.unity.netcode.gameobjects`
- **官方文档：** https://docs-multiplayer.unity3d.com/netcode/current/about/

---

### 🟡 Burst Compiler
- **用途：** 基于 LLVM 的 C# Jobs 编译器（大幅提升性能）
- **何时使用：** 性能关键型代码、DOTS、Jobs System
- **状态：** 生产就绪
- **包：** `com.unity.burst`（随 DOTS 自动安装）
- **官方文档：** https://docs.unity3d.com/Packages/com.unity.burst@1.8/manual/index.html

---

### 🟡 Jobs System
- **用途：** 多线程作业调度（CPU 并行）
- **何时使用：** 性能优化、并行处理
- **状态：** 生产就绪
- **包：** 内置
- **官方文档：** https://docs.unity3d.com/Manual/JobSystem.html

---

### 🟡 Mathematics
- **用途：** SIMD 数学库（针对 Burst 优化）
- **何时使用：** DOTS、高性能数学运算
- **状态：** 生产就绪
- **包：** `com.unity.mathematics`
- **官方文档：** https://docs.unity3d.com/Packages/com.unity.mathematics@1.3/manual/index.html

---

### 🟡 ML-Agents（机器学习）
- **用途：** 通过强化学习训练 AI
- **何时使用：** 高级 AI 训练、程序化行为
- **状态：** 生产就绪
- **包：** `com.unity.ml-agents`
- **官方文档：** https://github.com/Unity-Technologies/ml-agents

---

### 🟡 Recorder
- **用途：** 捕获游戏画面、截图、动画片段
- **何时使用：** 预告片、回放、调试录制
- **状态：** 生产就绪
- **包：** `com.unity.recorder`
- **官方文档：** https://docs.unity3d.com/Packages/com.unity.recorder@5.0/manual/index.html

---

## 预览/实验性包（谨慎使用）

### ⚠️ Splines
- **用途：** 运行时样条创建与编辑
- **何时使用：** 道路、路径、程序化内容
- **状态：** 生产就绪（Unity 6）
- **包：** `com.unity.splines`
- **官方文档：** https://docs.unity3d.com/Packages/com.unity.splines@2.6/manual/index.html

---

### ⚠️ Muse（AI 助手）
- **用途：** AI 驱动的资源创建（纹理、精灵、动画）
- **状态：** 预览版（Unity 6）
- **包：** `com.unity.muse.*`
- **官方文档：** https://unity.com/products/muse

---

### ⚠️ Sentis（神经网络推理）
- **用途：** 在 Unity 中运行神经网络（AI 推理）
- **状态：** 预览版
- **包：** `com.unity.sentis`
- **官方文档：** https://docs.unity3d.com/Packages/com.unity.sentis@2.0/manual/index.html

---

## 已弃用的包（新项目应避免使用）

### ❌ UGUI（Canvas UI）
- **已弃用：** 仍受支持，但推荐使用 UI Toolkit
- **替代方案：** UI Toolkit

---

### ❌ Legacy Particle System
- **已弃用：** 请使用 Visual Effect Graph (VFX Graph)
- **替代方案：** VFX Graph

---

### ❌ Legacy Animation
- **已弃用：** 请使用 Animator (Mecanim)
- **替代方案：** Animator Controller

---

## 按需 WebSearch 策略

对于上述未列出的包，当用户询问时请采用以下方法：

1. **WebSearch** 查找最新文档：`"Unity 6.3 [package name]"`
2. 验证该包是否：
   - 属于截止日期之后（超出 2025 年 5 月的训练数据）
   - 是预览版还是生产就绪
   - 在 Unity 6.3 LTS 中仍受支持
3. 可选：将发现结果缓存到 `plugins/[package-name].md` 以供将来参考

---

## 快速决策指南

**我需要虚拟相机** → **Cinemachine**
**我需要异步资源加载 / DLC** → **Addressables**
**我需要数千个实体（RTS、模拟）** → **DOTS/Entities**
**我需要现代输入** → **Input System**（参见 modules/input.md）
**我需要 GPU 粒子** → **Visual Effect Graph**
**我需要可视化着色器** → **Shader Graph**
**我需要过场动画** → **Timeline**
**我需要运行时 IK** → **Animation Rigging**
**我需要关卡原型制作** → **ProBuilder**
**我需要多人游戏** → **Netcode for GameObjects**

---

**最后更新：** 2026-02-13
**引擎版本：** Unity 6.3 LTS
**LLM 知识截止日期：** 2025 年 5 月
