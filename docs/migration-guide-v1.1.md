# 迁移指南：v1.0 → v1.1 project.yaml

本指南涵盖如何将**现有项目的配置文件**转换为 `project.yaml`。它与 [UPGRADING.md](../UPGRADING.md) 中的模板差异说明不同——该文件告诉你各版本之间哪些*技能和代理文件*发生了变化，以及它们是否可以安全覆盖。本指南涵盖的是你*项目自身的数据*：你在 `production/stage.txt`、`production/review-mode.txt` 和 `.claude/docs/technical-preferences.md` 中配置的值。

如果你是在 v1.1 上搭建**全新**项目，则不需要本指南——`/start` 会直接写入 `project.yaml`，所有旧版文件都不适用。

---

## 你需要迁移吗？

如果你的仓库根目录下**不存在** `project.yaml`，且以下文件至少存在一个，那么你有一个需要迁移的 v1.0 项目：

- `production/stage.txt`
- `production/review-mode.txt`
- 含有真实值的 `.claude/docs/technical-preferences.md`（如果副本中仍然满是 `[TO BE CONFIGURED]` 占位符，那只是未改动的模板默认值，不是可迁移的数据，不算数）

运行 `/adopt`，它会自动检测到这种情况（阶段 2g）并引导你完成下面的步骤。你也可以直接运行转换器。

---

## 哪些内容会被保留

| 来源 | 目标（`project.yaml`） |
|---|---|
| `production/stage.txt` | `project.stage` |
| `production/review-mode.txt` | `modes.review_mode` |
| `technical-preferences.md` → 引擎与语言 | `engine.name`、`engine.version`、`engine.language`、`engine.rendering`、`engine.physics` |
| `technical-preferences.md` → 输入与平台 | `platform.targets`、`platform.primary_input`、`platform.gamepad_support`、`platform.touch_support` |
| `technical-preferences.md` → 命名约定 | `naming.classes`、`naming.variables`、`naming.constants`、`naming.signals`、`naming.files`、`naming.scenes` |
| `technical-preferences.md` → 性能预算 | `performance.target_framerate`、`performance.frame_budget_ms`、`performance.draw_call_limit`、`performance.memory_ceiling_mb` |
| `technical-preferences.md` → 测试 | `testing.framework`、`qa.coverage_minimum` |
| `technical-preferences.md` → 引擎专家 | `specialists.code`、`specialists.shader`、`specialists.ui`、`specialists.additional` |

在 v1.0 中完全不存在的设置（`modes.rigor`、`qa.level`、`docs.density`、`team.size`、`modes.story_granularity`，以及 v1.1 模式系统的其余部分）会采用硬编码的 v1.1 默认值——它们没有需要保留的内容。

**有一个值被重命名了：** v1.0 的 `review-mode.txt: none`（“无导演评审”）在 v1.1 中变为 `modes.review_mode: solo`，这是同一层级的新名称。转换器会映射它，并在迁移报告的“警告”中明确指出，因此你会看到这次重命名，而不是让它悄无声息地发生。

**有意不迁移：** `technical-preferences.md` 的“禁止模式”和“允许的库”部分在 `project.yaml` 中没有对应项。正因如此，转换器绝不会删除该文件——见下文“收尾”。

---

## 运行迁移

转换是一个经过测试的脚本，而不是由 AI 手工编辑的内容——v1.1 计划将迁移过程中的数据丢失列为最高严重级别的风险，而散文式迁移无法像脚本那样进行单元测试。`/adopt` 会为你驱动它，你也可以自己运行：

```bash
# 1. Preview — writes nothing, just reports what it would do
bash .claude/scripts/migrate-v1-config.sh --dry-run

# 2. Migrate — writes project.yaml + production/migration-report.md
#    Every legacy file is left in place, untouched.
bash .claude/scripts/migrate-v1-config.sh

# 3. Read the report before finalizing
cat production/migration-report.md

# 4. Finalize — deletes legacy files, ONLY after re-verifying each one's
#    value made it into project.yaml. Refuses (exit 4) and deletes nothing
#    on any mismatch.
bash .claude/scripts/migrate-v1-config.sh --finalize
```

第 4 步是可选的，并且有意单独分开。跳过它完全没问题——对于 `project.yaml` 中没有的任何键，每个技能和钩子都会回退到旧版文件，因此两者可以无限期共存。当你确信 `project.yaml` 正确，并希望用一个配置文件代替三个时，再运行它。

**`technical-preferences.md` 永远不会被删除**，即使使用 `--finalize` 也是如此——“禁止模式”和“允许的库”仍然存放在那里，而且将一直如此，因为 v1.1 目前还没有对应的结构。

### 阅读 `production/migration-report.md`

报告包含五个部分：

- **检测到的源文件**——转换器找到了哪些旧版文件
- **保留的值**——按源文件、按设置列出写入了 `project.yaml` 的内容
- **应用的默认值**——没有可迁移来源的新 v1.1 设置
- **警告**——转换器无法干净解析的任何内容（见下文）
- **手动审查**——它发现但拒绝猜测的内容（例如分叉的 `technical-preferences.md` 中的自定义部分）

---

## 可能出现的问题（以及脚本的处理方式）

| 情况 | 行为 |
|---|---|
| 旧版文件格式错误 / 无法解析 | 按文件发出警告，保持原样，继续迁移它*能够*解析的其他所有内容。`project.yaml` 会得到它能读取的值，其余部分使用默认值。 |
| 解析出的值不匹配 v1.1 枚举（例如自定义分叉中的 `stage: Alpha`） | 原样写入并附带警告注释，标记为需手动解决——转换器不会静默强制转换或丢弃它。 |
| `project.yaml` **和**旧版文件同时存在 | 拒绝运行（退出码 3）。两个事实来源且无法知道哪个是你最后编辑的，脚本不会对此进行猜测——请先自行解决（决定哪个是权威来源，删除或重命名另一个）。 |
| 分叉的 `technical-preferences.md` 中的自定义部分 | 记录到迁移报告中，标记为“未迁移——请手动整合”。不会有任何内容被静默丢弃。 |

如果你遇到脑裂情况（两者都存在），通常意味着你要么在一个还留有旧版文件的项目上运行了 `/start`，要么手动进行了部分迁移。选择包含你真实值的那个，删除或备份另一个，然后重新运行 `--dry-run`。

---

## 迁移之后

1. 对照你旧的 `technical-preferences.md` 抽查 `project.yaml`——尤其是引擎、命名和性能值。
2. 运行 `/project-settings`，以技能读取的方式查看生效配置。
3. 无论你是否运行过 `--finalize`，框架中的其他一切工作方式都完全相同——不必着急。

对于 v1.0 中不存在的新设置（尤其是 `modes.rigor`），请参阅 [README 的配置部分](../README.md#configuration) 以及 `.claude/docs/effects-map.md` 中的完整规范。
