# /setup-engine — 第 4 节：更新 CLAUDE.md 技术栈

> 属于 `/setup-engine` 的一部分。`SKILL.md` 说明了何时读取此文件；它解析出的设置以及其后续标题下的规则在此处仍然适用。

## 4. 更新 CLAUDE.md 技术栈

### 语言选择（仅限 Godot）

如果选择了 Godot，请在展示拟议的技术栈**之前**询问用户使用哪种语言：

> “Godot 支持两种主要语言：
>
>   **A) GDScript** — 类似 Python、Godot 原生、迭代最快。最适合初学者、独立开发者以及来自 Python 或 Lua 的团队。
>   **B) C#** — .NET 8+，Unity 开发者熟悉，IDE 工具链更强（Rider / Visual Studio），在重逻辑上有轻微性能优势。
>   **C) 两者兼用** — GDScript 用于游戏玩法/UI 脚本，C# 用于性能关键系统。高级配置 — 需要在 Godot 之外安装 .NET SDK。
>
> 本项目将主要使用哪一种？”

记录该选择。它决定了 CLAUDE.md 模板、命名约定、专家路由，以及整个项目中由哪个 agent 编写代码文件。

### 主要语言（Unreal）

如果选择了 Unreal，请询问：“大部分游戏玩法逻辑将放在 C++ 中还是 Blueprints 中？” — `[A] C++（Blueprints 用于调优和原型制作）` / `[B] 以 Blueprint 为主（仅在需要时使用 C++）`。如果用户没有偏好，默认选择 C++。该答案设置 `engine.language`（`"C++"` 或 `"Blueprint"`）。

---

读取 `CLAUDE.md`，向用户展示拟议的技术栈更改。
询问：“我可以将这些引擎设置写入 `CLAUDE.md` 吗？”

在做出任何编辑之前等待确认。

更新技术栈部分，将 `[CHOOSE]` 占位符替换为实际值：

**对于 Godot** — 使用与上面所选语言匹配的模板。参见 `references/godot-language-config.md`（**A1**）了解全部三种变体（GDScript、C#、两者兼用）。

**对于 Unity：**
```markdown
- **Engine**: Unity [version]
- **Language**: C#
- **Build System**: Unity Build Pipeline
- **Asset Pipeline**: Unity Asset Import Pipeline + Addressables
```

**对于 Web** — `references/web.md`（W3）中的四行。

**对于 Unreal：**
```markdown
- **Engine**: Unreal Engine [version]
- **Language**: [C++ (primary), Blueprint (gameplay prototyping) | Blueprint (primary), C++ where needed]
- **Build System**: Unreal Build Tool (UBT)
- **Asset Pipeline**: Unreal Content Pipeline
```
Language 行遵循上面的主要语言答案：`[A]`（`engine.language: "C++"`）使用第一种形式，`[B]`（`"Blueprint"`）使用第二种形式。

### 引擎参考导入

在同一次 CLAUDE.md 写入中，将**引擎版本参考**导入设置为所选引擎。找到 `ENGINE-REFERENCE-IMPORT` 注释。如果其下有一行 `@docs/engine-reference/<engine>/VERSION.md`，则编辑该行使其指向已配置的引擎；已经指向该处的行保持原样。如果没有（模板在设置引擎之前不附带任何导入），则在该注释的结束 `-->` 之后紧接着单独插入该行：
- Godot → `@docs/engine-reference/godot/VERSION.md`
- Unity → `@docs/engine-reference/unity/VERSION.md`
- Unreal → `@docs/engine-reference/unreal/VERSION.md`
- Web → `@docs/engine-reference/web/VERSION.md`

这样可以避免 Unity 或 Unreal 项目在每个会话中加载 Godot 参考，也避免未设置引擎的项目加载任何参考。此操作是幂等的 — 针对不同引擎重新运行 `/setup-engine` 会重写同一行。（目标 `docs/engine-reference/<engine>/` 目录如果尚不存在，将在第 7 节“填充引擎参考文档”中创建。）

---
