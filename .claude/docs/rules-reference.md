# 路径特定规则

`.claude/rules/` 中的规则带有 `paths:` frontmatter。Claude Code 会在**读取到与其中某个 glob 匹配的文件时**加载路径作用域规则——而不是在每次工具调用时，也不是在创建文件时。

由此产生三个后果，其中没有一个是可选的阅读内容：

1. **是读取，而非编辑。** 作用域限定在某个玩法文件夹的规则，只有在打开该文件夹中的文件时才会到达模型。一个在该目录中写入全新文件、却没有打开任何现有文件的 agent 永远不会看到它。本框架中的大多数工作都是创建文件而非读取文件，因此这是常见情况，而不是边缘情况。
2. **是上下文，而非强制执行。** 已加载的规则是模型会权衡的指导，与 `CLAUDE.md` 相同。任何无论模型如何决定都必须成立的内容都应放在 hook 中——`.claude/hooks/` 已经以这种方式强制校验 JSON 有效性和提交格式。
3. **没有 `paths:` 的规则会在每个会话中加载**，优先级与 `.claude/CLAUDE.md` 相同。这是让规则始终生效的杠杆；它会在每个会话中消耗上下文，因此这是一种刻意的权衡，而不是默认做法。

当某条规则与某个 agent 定义中已有的指导重复时，两者必须一致。相互矛盾的指令会被任意地解决，因此规则和 agent 对同一标准给出不同版本，比其中任何一个单独存在都更糟。

要查看哪些规则实际被加载以及原因，请接入 `InstructionsLoaded` hook——`.claude/hooks/log-instructions.sh` 会将每个指令文件及其加载原因（`session_start`、`path_glob_match`、`nested_traversal`、`include`、`compact`）记录到 `production/session-logs/instructions-loaded.log`。

**Glob 匹配不区分大小写。** Claude Code 2.1.282 以 gitignore 风格且不区分大小写的方式匹配 `paths:`（此为观察所得；文档中并未说明），因此 `Assets/**/UI/**` 也会匹配 Godot 项目的 `assets/ui/` 美术资源。这就是为什么下面 Unity 和 Unreal 的代码 glob 会指明其文件类型。

路径按 Godot · Unity · Unreal 的顺序列出。文件夹名称只展示一种大小写形式；每条规则自身的 glob 会列出大小写变体（`{AI,Ai,ai}`）。

| 规则文件 | 路径模式 | 强制内容 |
| ---- | ---- | ---- |
| `gameplay-code.md` | `src/gameplay/**` · `Assets/**/Gameplay/**/*.cs` · `Source/**/Gameplay/**/*.{h,cpp}` | 数据驱动的数值、delta time、不引用 UI |
| `engine-code.md` | `src/core/**` · `Assets/**/Core/**/*.cs` · `Source/**/Core/**/*.{h,cpp}` | 热路径零分配、线程安全、API 稳定性 |
| `ai-code.md` | `src/ai/**` · `Assets/**/AI/**/*.cs` · `Source/**/AI/**/*.{h,cpp}` | 性能预算、可调试性、数据驱动参数 |
| `network-code.md` | `src/networking/**` · `Assets/**/Network(ing)/**/*.cs` · `Source/**/Network(ing)/**/*.{h,cpp}` | 服务器权威、带版本的消息、安全性 |
| `ui-code.md` | `src/ui/**` · `Assets/**/UI/**/*.cs` · `Source/**/UI/**/*.{h,cpp}` | 不拥有游戏状态、可本地化、无障碍 |
| `design-docs.md` | `design/gdd/**` | 按 `modes.workflow` 要求的章节（`full` 为 8 个，`standard` 为 5 个）、公式格式、边界情况 |
| `narrative.md` | `design/narrative/**` | 设定一致性、角色语气、正典层级 |
| `data-files.md` | `assets/data/**/*.json` · `Assets/**/Data/**/*.json` · `Content/**/Data/**/*.json` | JSON 有效性、命名约定、schema 规则 |
| `test-standards.md` | `tests/**` · `Assets/Tests/**/*.cs` · `Source/**/Tests/**/*.{h,cpp}` | 测试命名、覆盖率要求、fixture 模式 |
| `prototype-code.md` | `prototypes/**` | 一次性浏览器游戏（数值放在 `config.js` 中、带种子的随机性、可离线游玩）以及一次性的引擎原型或纸面原型（放宽的标准、README、记录假设） |
| `shader-code.md` | `assets/shaders/**`, `**/*.gdshader` · `Assets/**/*.{shader,hlsl,cginc,compute,shadergraph}` · `Shaders/**`, `**/*.{usf,ush}` | 命名约定、性能目标、跨平台规则 |
| `scene-files.md` | `**/*.tscn`, `**/*.tres` · `**/*.unity`, `**/*.prefab`, `Assets/**/*.asset` · — | 对编辑器写入的场景和资源文件的手动编辑限制；Unreal 的 `.uasset`/`.umap` 是二进制文件，`settings.json` 会拒绝编辑它们 |
| `agent-memory.md` | `.claude/agent-memory/**` | agent 唯一可以未经请求就写入的地方——以及为什么临时性的缺失绝不能被记录为持久事实 |
| `skill-authoring.md` | `.claude/skills/**`, `.claude/agents/**` | 检查必须能够报告它没有运行——关于判定、默认值、跳过、来源和派生覆盖率的五项义务 |

每条面向引擎的规则都会在三个引擎上加载：

- **代码规则**（`gameplay`、`engine`、`ai`、`network`、`ui`）匹配 `Assets/**/<System>/**/*.cs` 和 `Source/**/<System>/**/*.{h,cpp}`（其余规则对应 `Core`、`AI`、`Networking`/`Network`、`UI`）。
- **`data-files.md`** 匹配 `Assets/**/Data/**/*.json` 和 `Content/**/Data/**/*.json`——仅限 JSON，因此 `Data/` 文件夹中的 C# 或 C++ 不会套用其文件命名规则。
- **`shader-code.md`** 按类型匹配着色器文件：`.gdshader`、`.shader`、`.hlsl`、`.cginc`、`.compute`、`.shadergraph`、`.usf`、`.ush`，外加 `Shaders/**`。
- **`test-standards.md`** 匹配 `Assets/Tests/**/*.cs` 和 `Source/**/Tests/**/*.{h,cpp}`。
- **`scene-files.md`** 是例外：Godot 和 Unity 的场景与资源文件是文本，因此有相应规则；Unreal 的是二进制文件，因此用拒绝规则阻止编辑，而不是用规则来指导编辑。

> **`skill-authoring.md` 是那个异类，而且是有意为之。** 这里的其他每条规则都作用于某个*游戏*目录；而这一条作用于**框架自身**的编写路径。它之所以存在，是因为一种失败形态在互不相关的子系统之间反复出现——一个无法运行的步骤所产生的输出，与一个运行了却什么也没找到的步骤所产生的输出无法区分。同一个错误出现在九个地方，说明缺少的是一条设计规则，而不是九个错误。
