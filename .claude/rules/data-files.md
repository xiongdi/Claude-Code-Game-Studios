---
paths:
  - "assets/data/**/*.json"
  - "data/**/*.json"
  - "Assets/**/{Data,data}/**/*.json"
  - "Content/**/{Data,data}/**/*.json"
---

# 数据文件规则

- 所有 JSON 文件必须是有效的 JSON——损坏的 JSON 会阻塞整个构建流水线
- 文件命名（Godot 和 Web 数据）：仅使用小写字母和下划线，遵循 `[system]_[name].json` 模式。
  Unity 和 Unreal 数据保留引擎的 PascalCase；`validate-assets.sh` 仅在 `assets/` 中检查名称。
  在 Web 上，`data/config.json` 保留其名称：游戏及其调参面板会读取该文件，并且
  其中的每个调参值都是一个包含 `value`、`min`、`max` 和 `step` 的对象
- 每个数据文件都必须有文档化的 schema（可以是 JSON Schema，或在对应的设计文档中记录）
- 数值必须包含注释或配套文档，说明这些数字的含义
- 使用一致的键命名：**JSON 文件内的键使用 `snake_case`**，与上一行所述的
  `[system]_[name].json` 文件约定以及本仓库中其他所有标准所使用的
  引擎惯例保持一致。

  > **在 Unity 和 Unreal 上，这会让你付出一个映射层的代价——请为此预留预算，
  > 而不是更改键名。** `JsonUtility` 按*精确字段名*绑定，而 C#
  > 字段按 `naming.variables` 为 `camelCase`，因此 snake_case 文件无法
  > 直接绑定到消费它的类型。请使用一个私有嵌套 DTO，其字段
  > 即为传输格式，并一次性映射到你的真实类型；或者引入一个
  > 支持命名策略的依赖（Newtonsoft `SnakeCaseNamingStrategy`、
  > `System.Text.Json` `JsonNamingPolicy`）。**不要**为了
  > 避免 DTO 而将文件改为 camelCase：键是跨引擎的契约。编写该 DTO 并
  > 将其记录为传输格式边界——这才是预期的形态。
- 不允许存在孤立的数据条目——每个条目都必须被代码或其他数据文件引用
- 在进行破坏性 schema 变更时对数据文件进行版本化
- 为所有可选字段提供合理的默认值

## 示例

**正确**的命名与结构（`combat_enemies.json`）：

```json
{
  "goblin": {
    "base_health": 50,
    "base_damage": 8,
    "move_speed": 3.5,
    "loot_table": "loot_goblin_common"
  },
  "goblin_chief": {
    "base_health": 150,
    "base_damage": 20,
    "move_speed": 2.8,
    "loot_table": "loot_goblin_rare"
  }
}
```

**错误**（`EnemyData.json`）：

```json
{
  "Goblin": { "hp": 50 }
}
```

违规之处：文件名大写、键名大写、不符合 `[system]_[name]` 模式、缺少必需字段。
