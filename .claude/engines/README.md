# 引擎表

`engines.tsv` 为每个 `engine.name` 可以命名的引擎保存一行：Godot、Unity、Unreal 和 Web。各个 hook、辅助脚本和 skill 都读取它，而不是各自保留一份每个引擎的文件夹副本。

| 列 | 含义 | 读取方 |
|---|---|---|
| `engine` | `engine.name` 的值。匹配时不区分大小写；任何以 "unreal" 开头的名称都对应 Unreal 行 | 所有读取方 |
| `code_root` | 游戏代码所在位置，除非 `engine.code_root` 另有指定 | `resolve_code_root`（`yaml-helper.sh`）、`project-state.sh`、`write-guard.sh`、`content-count.sh` |
| `test_root` | 测试所在位置，除非 `engine.test_root` 另有指定 | `resolve_test_root`（`yaml-helper.sh`） |
| `asset_root` | 资源所在位置 | `asset-scan.sh`、`content-count.sh` |
| `run`、`build`、`test`、`smoke` | 默认命令。若命令需要只有 `/setup-engine` 才能询问到的信息（编辑器的路径、构建目标），则填 `-` | `test-run.sh`（当 `commands.test` 未设置时使用 `test`） |

Skill 通过 `resolve_config --keys engine_row` 读取一行。上面列出的文件通过同一个读取器 `.claude/scripts/engine-row.awk` 读取该表。`test-scaffold.sh` 不读取它：它自己写入了每个引擎测试路径的副本，因此此处对 `test_root` 的修改也必须同步到那里。

**格式。** 制表符分隔，LF 行尾，首行为表头。`-` 表示空单元格；没有单元格留空。请用 `awk -F'\t'` 读取：bash 的 `IFS` 读取会合并空字段。

## `web/`

新 Web 项目起始所用的文件。`scaffold/` 保存 `/setup-engine web` 通过 `.claude/scripts/web-scaffold.sh` 复制到项目根目录的每一个文件（该脚本从不覆盖已有文件）；其中的 `playwright.config.ts` 也是 `/test-setup` 写入的那一份（`test-scaffold.sh web`）。`web/README.md` 说明了每个文件的用途。
