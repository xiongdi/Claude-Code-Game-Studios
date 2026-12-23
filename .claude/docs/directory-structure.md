# 目录结构

```text
/
├── CLAUDE.md                    # 主配置
├── project.yaml                 # 机器可读的项目配置——引擎、模式、阶段（唯一事实来源）
├── .claude/                     # 智能体定义、技能、钩子、规则、文档
├── <code root>/                 # 游戏源代码——该路径因引擎而异，见下文
├── assets/                      # 游戏资源（美术、音频、特效、着色器、数据）
├── design/                      # 游戏设计文档（gdd、叙事、关卡、平衡性）
├── docs/                        # 技术文档（架构、api、复盘）
│   └── engine-reference/        # 精选的引擎 API 快照（锁定版本）
├── tests/                       # 游戏测试套件（单元、集成、性能、试玩）
├── tools/                       # 构建与流水线工具（ci、build、asset-pipeline）
├── prototypes/                  # 一次性游戏、丢弃式原型（位于代码根之外）
├── production/                  # 生产管理（冲刺、里程碑、发布）
│   ├── session-state/           # 临时会话状态（active.md——已被 gitignore）
│   └── session-logs/            # 会话审计记录（已被 gitignore）
└── studio-tests/                # 针对技能/智能体本身的 QA——/skill-test、/skill-improve
```

## 代码根因引擎而异

**四个受支持引擎中有两个无法构建代码位于 `src/` 的项目。** 这不是风格偏好——而是引擎自身工具链的硬性约束：

| `engine.name` | 代码根 | 为什么不能是 `src/` |
|---|---|---|
| **Godot** | `src/` | 无约束——Godot 可从项目根下任意位置的 `res://` 加载。 |
| **Unity** | `Assets/` | Unity **仅**编译 `Assets/` 和 `Packages/`。位于其外的代码对编译器不可见。 |
| **Unreal** | `Source/<Module>/` | UnrealBuildTool 在 `Source/` 下发现模块；内容位于 `Content/`。位于其他位置的模块不会被构建。 |
| **Web** | `src/` | 无约束——Vite 构建 `index.html` 所导入的内容。 |

**在编写任何源文件之前，先根据 `engine.name` 解析代码根。** 仅显示为 `src/…` 的路径是 Godot 示例：应将其读作*“代码根”*，并替换为上表中的对应行。`src/` 是表中的 Godot 行，而非通用路径。

**测试遵循同样的规则**——同样的编译器决定它们能看到什么：

| `engine.name` | 测试根 | 其他任何位置 |
|---|---|---|
| **Godot** | `tests/unit/`、`tests/integration/` | — |
| **Unity** | `Assets/Tests/EditMode/`、`Assets/Tests/PlayMode/` | 不会被编译：“0 tests, Passed” |
| **Unreal** | `Source/<Module>/Private/Tests/` | 不会被构建：“No automation tests matched” |
| **Web** | `tests/unit/`（Vitest）、`tests/integration/`（Playwright） | — |

这些行即引擎表 `.claude/engines/engines.tsv`；`engine.code_root` 和 `engine.test_root` 会覆盖它们。

任何位置的 `tests/unit/[system]/`（或 `integration/`）都应读作测试根加上 `[System]/`。
