# 代码根目录解析

任何读取、扫描、统计或写入游戏源文件的技能所共用的流程。**代码根目录未解析意味着检查未运行。** 本文件给出解析顺序。

`.claude/docs/directory-structure.md` 是哪个目录存放代码的权威依据。本文件是应用该依据的流程。

## 根目录

| `engine.name` | 代码根目录 | 为什么不能是 `src/` |
|---|---|---|
| Godot | `src/` | 无约束；Godot 从项目根目录下任意位置的 `res://` 加载 |
| Unity | `Assets/` | Unity **仅**编译 `Assets/` 和 `Packages/` |
| Unreal | `Source/<Module>/` | UnrealBuildTool 在 `Source/` 下发现模块；内容位于 `Content/` |
| Web | `src/` | 无约束；Vite 根据 `index.html` 导入的内容进行构建 |

钩子和辅助脚本从引擎表 `.claude/engines/engines.tsv` 中读取这些值；技能通过 `resolve_config --keys engine_row` 读取对应行。

`src/` 是**该表中的 Godot 行，而不是通用路径。**

## 解析顺序

0. `project.yaml` 中的 `engine.code_root`（绝不读取 `project.local.yaml`）：项目自己的文件夹，例如某个把代码放在那里的 Godot 项目的 `scripts`，或某个 `index.html` 位于项目根目录的扁平 Web 游戏的 `.`。它的优先级高于引擎的文件夹。无法使用的值——不存在的文件夹、磁盘上大小写拼写不同的文件夹、`..`、绝对路径，或 `docs`、`.claude` 之类的框架文件夹——会使根目录**无效**：它**不会**回退到引擎的文件夹，因为一个悄悄读取 `src/` 的拼写错误会什么都扫描不到，看起来却一切正常。空值、`[...]` 占位符或 YAML 的 null（`~`、`null`）属于未设置，而非无效。
1. 先取 `project.local.yaml` 中的 `engine.name`，再取 `project.yaml` 中的。
2. 旧版镜像：`.claude/docs/technical-preferences.md` 中的 `Engine:` 行。值为 `[TO BE CONFIGURED]` 的不算数。
3. 从目录树推导，但**仅当推导结果无歧义时**。`src/`、`Assets/` 或 `Source/` 中恰好存在一个，则该目录即为根目录。存在两个或更多，则项目确实无法判定——不要猜测。按目录列表中的拼写精确比较名称：在 Windows 和默认 macOS 上，对 `Assets/` 的存在性测试在 Godot 自己的 `assets/` 上也会成功，这会让 `src/` + `assets/` 看起来有歧义，而单独的 `assets/` 看起来像 Unity。
4. 否则：**未解析。**

钩子已经在 `.claude/hooks/yaml-helper.sh` 中以 `resolve_code_root()` 精确实现了这一逻辑。技能必须与其语义保持一致，以便钩子和技能永远不会在代码所在位置上产生分歧。

## 未解析不会默认回退到 `src/`

这是整个文件存在的理由，也是 `.claude/rules/skill-authoring.md` 中的义务 2：缺失的值不得默认回退到宽松的那个值。

**对于读取或扫描：** 报告 `NOT ASSESSED — code root unresolved`，并说明哪项检查未运行。绝不要报告零命中。对于无效的 `engine.code_root`，报告 `NOT ASSESSED — code root invalid`，并附上 `resolve_code_root` 在其第三个字段中给出的原因。

**根目录为 `.`**（项目根目录本身）时，绝不扫描框架自己的文件夹：`.claude`、`.git`、`production`、`design`、`docs`、`tests`、`studio-tests`、`prototypes`、`tools`、`node_modules` 和 `dist`。钩子为此使用 `yaml-helper.sh` 中的 `code_root_filter` 和 `code_root_find`；对根目录执行 glob 的技能也应以同样方式排除这些文件夹。

锚定到项目未使用的根目录的扫描不会匹配任何内容，而**没有任何匹配与干净的结果无法区分。** 本地化检查找不到硬编码字符串；安全扫描找不到密钥；内容审计统计不到任何已实现的内容；阶段检测器统计不到任何源文件，并把已完成的项目称为全新项目。这些都会被读作通过。这在多个技能和钩子中反复出现，因此现在解析逻辑集中在一处。

**对于写入：** 不要写入。报告未解析的根目录并停止。

把游戏代码写到错误的根目录比误报通过更糟，因为它会产生一个无法构建的项目：在 Unity 上，放在 `Assets/` 之外的源代码永远不会被编译，也永远不会出现在编辑器中，因此这些工作会悄无声息地失效。解析引擎以选择专家代理与解析代码根目录**不是**一回事——技能可以正确地完成前者，却仍然写入错误的目录。

## 应用方式

当技能中写 `src/` 时，将其理解为*代码根目录*，并代入上表。当技能执行 grep 时，对解析出的根目录执行 glob。当技能执行写入时，写入解析出的根目录之下，并在其下使用引擎自身的约定（Unity 上为 `Assets/Scripts/<System>/`，Unreal 上为 `Source/<Module>/<System>/`）。
