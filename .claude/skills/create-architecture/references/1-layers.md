# /create-architecture — 阶段 1：系统分层映射

> 属于 `/create-architecture` 的一部分。`SKILL.md` 指明了何时阅读此文件；它所解析的设置以及其后续标题下的规则在此仍然适用。

## 阶段 1：系统分层映射

将 `systems-index.md` 中的每个系统映射到一个架构层。标准的游戏架构层如下：

```
┌─────────────────────────────────────────────┐
│  PRESENTATION LAYER                         │  ← UI, HUD, menus, VFX, audio
├─────────────────────────────────────────────┤
│  FEATURE LAYER                              │  ← gameplay systems, AI, quests
├─────────────────────────────────────────────┤
│  CORE LAYER                                 │  ← physics, input, combat, movement
├─────────────────────────────────────────────┤
│  FOUNDATION LAYER                           │  ← engine integration, save/load,
│                                             │    scene management, event bus
├─────────────────────────────────────────────┤
│  PLATFORM LAYER                             │  ← OS, hardware, engine API surface
└─────────────────────────────────────────────┘
```

平台层是游戏运行所依赖的引擎和操作系统，而不是项目编写的代码。没有任何 GDD 系统会归入其中，因此它没有史诗、故事或控制清单规则：封装平台或引擎 API 的系统应归入基础层。

对于每个 GDD 系统，请询问：
- 它属于哪一层？
- 它的模块边界是什么？
- 它独占拥有什么？（数据、状态、行为）

展示拟定的分层分配方案，并在继续下一节之前请求批准。将已批准的分层映射记录到 `production/session-state/active.md`；它将在阶段 7 写入文档。

**引擎感知检查**：对于分配到核心层和基础层的每个系统，如果它涉及 HIGH 或 MEDIUM 风险的引擎领域，请予以标记。内联展示相关的引擎参考摘录。

---
