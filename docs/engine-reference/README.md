# 引擎参考文档

本目录包含本项目所用游戏引擎的精选、固定版本的文档快照。这些文件之所以存在，是因为**LLM 的知识存在截止日期**，而游戏引擎更新频繁。

## 为什么需要这些文件

Claude 的训练数据存在知识截止日期（2025 年 5 月是下限；更新的模型可能知道得更多）。Godot、Unity 和 Unreal 等游戏引擎，以及 Web 工具链（Vite、TypeScript 和游戏库）发布的更新会引入破坏性的 API 变更、新功能和已弃用的模式。如果没有这些参考文件，智能体就会建议过时的代码。

## 结构

每个引擎都有自己的目录：`godot/`、`unity/`、`unreal/` 和 `web/`，以小写的 `engine.name` 命名。web 文件夹固定的是一个工具链而非单个引擎，并且每个库对应一个页面，而不是使用 `modules/`：

```
<engine>/
├── VERSION.md              # Pinned version, verification date, knowledge gap window
├── breaking-changes.md     # API changes between versions, organized by risk level
├── deprecated-apis.md      # "Don't use X → Use Y" lookup tables
├── current-best-practices.md  # New practices not in model training data
├── PLUGINS.md              # Unity and Unreal only: index of the plugin pages
├── plugins/                # Unity and Unreal only: one page per plugin
│   └── ...
└── modules/                # Per-subsystem quick references, one subsystem per file
    ├── rendering.md
    ├── physics.md
    └── ...
```

## 智能体如何使用这些文件

引擎专家智能体被指示执行以下操作：

1. 阅读 `VERSION.md` 以确认当前引擎版本
2. 在建议任何引擎 API 之前检查 `deprecated-apis.md`
3. 查阅 `breaking-changes.md` 以了解特定版本的相关问题
4. 阅读相关的 `modules/*.md` 以进行子系统特定的工作

## 维护

### 何时更新

- 升级引擎版本之后
- LLM 模型更新时（新的知识截止日期）
- 运行 `/setup-engine refresh` 之后
- 当你发现模型理解错误的 API 时

### 如何更新

1. 用新的引擎版本和日期更新 `VERSION.md`
2. 为版本过渡向 `breaking-changes.md` 添加新条目
3. 将新弃用的 API 移入 `deprecated-apis.md`
4. 用新模式更新 `current-best-practices.md`
5. 用 API 变更更新相关的 `modules/*.md`
6. 在所有修改过的文件上设置“最后验证”日期

### 质量规则

- 每个文件都必须有“最后验证：YYYY-MM-DD”日期
- 每个模块文件对应一个子系统；没有固定长度
- 包含展示正确/错误模式的代码示例
- 链接到官方文档 URL 以供验证
- 只记录与模型训练数据不同的内容
