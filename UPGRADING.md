# 升级 Claude Code Game Studios

本指南介绍如何将现有的游戏项目仓库从模板的一个版本升级到下一个版本。

**查找你当前的版本** — 使用以下第一条适用的方法：

- **克隆了模板，或合并了模板：** `git describe --tags --abbrev=0` 会打印你历史记录中最新的发布标签，例如 `v1.1.2`。
- **`project.yaml` 中的 `framework.version`：** 该文件最后一次被打上版本戳时的版本。如果某次升级保留了你自己的 `project.yaml`，它可能会滞后；而 1.1 之前的项目根本没有 `project.yaml`。
- **`CHANGELOG.md`：** `grep -m1 '^## \[' CHANGELOG.md` 会打印它列出的最新发布版本；只要该文件仍是模板自带的，这就是你的版本。

---

## 目录

- [升级策略](#升级策略)
- [v1.2.0 → v1.3.0](#v120--v130)
- [v1.1.3 → v1.2.0](#v113--v120)
- [v1.1.2 → v1.1.3](#v112--v113)
- [v1.1.1 → v1.1.2](#v111--v112)
- [v1.1.0 → v1.1.1](#v110--v111)
- [v1.0 → v1.1](#v10--v11)
- [v1.0.0-beta → v1.0](#v100-beta--v10)
- [v0.4.x → v1.0](#v04x--v10)
- [v0.4.0 → v0.4.1](#v040--v041)
- [v0.3.0 → v0.4.0](#v030--v040)
- [v0.2.0 → v0.3.0](#v020--v030)
- [v0.1.0 → v0.2.0](#v010--v020)

---

## 升级策略

有四种方式可以引入模板更新。请根据你的仓库设置方式选择。

### 策略 A — Git 远程合并（推荐）

适用场景：你克隆了模板，并在其上添加了自己的提交 — 你的仓库与模板共享历史记录。

```bash
# Add the template as a remote (one-time setup; skip this if `git remote -v` already lists template)
git remote add template https://github.com/Donchitos/Claude-Code-Game-Studios.git

# Fetch the new version and its release tag
git fetch --tags template main

# Merge into your branch
git merge template/main
```

Git 只会在模板*和*你都修改过的文件中标记冲突。逐一解决 — 你的游戏内容保留，结构性改进随之而来。然后提交合并。

**提示：** 最可能发生冲突的文件是 `CLAUDE.md`、`project.yaml` 和 `.claude/docs/technical-preferences.md`，因为你已经用你的引擎和项目设置填写了它们。保留你的内容；接受结构性变更。

**如果 git 拒绝并报错 `fatal: refusing to merge unrelated histories`**，说明你的仓库并非以克隆模板的方式开始（zip 下载、从头 `git init`）。**不要**用 `--allow-unrelated-histories` 强行合并 — 没有共同祖先时，git 会把*每一个*模板文件都标记为冲突，你将不得不手动解决数百个文件。请改用策略 A2。

### 策略 A2 — 选择性检出（无共享历史）

适用场景：你的仓库与模板没有共同历史，但你确实使用 git。

> **首先，检查你是否编辑过任何框架文件。** 下面的检出会**替换** `.claude/` 下的所有内容。*你添加的*文件会保留，但你对框架同样提供的文件所做的编辑会被覆盖 — 代理定义和导演关卡是人们最常自定义的部分。
>
> ```bash
> git log --oneline -- .claude    # commits here mean you have customisations
> ```
>
> 如果它列出了初始导入之外的任何内容，请执行下面的恢复步骤，而不是跳过它。

```bash
# One-time setup; skip it if `git remote -v` already lists template
git remote add template https://github.com/Donchitos/Claude-Code-Game-Studios.git
git fetch template main

# Take the framework-owned paths wholesale from the new version.
# This overwrites/adds template files but never deletes files you added.
git checkout template/main -- .claude UPGRADING.md CHANGELOG.md docs/migration-guide-v1.1.md

# The checkout is STAGED, not committed — so nothing is lost yet, and this
# lists every framework file it changed:
git diff --cached --stat -- .claude

# Restore any file whose local edits you want to keep. This is one command per
# file, deliberately: each is a decision between your version and the new one.
git checkout HEAD -- .claude/docs/technical-preferences.md   # v1.0 config; v1.1 keeps config in project.yaml
git checkout HEAD -- <any other file you customised>

git status   # review what changed before committing
```

> **恢复文件会完整保留你的版本 — 包括新版本在那里所做的任何更改。** 对于你只做了轻微编辑的文件，通常更好的做法是采用新版本，然后在其上重新应用你的更改，而不是整体保留旧版本。`git diff HEAD template/main -- <file>` 会显示你将放弃什么。

对于 `CLAUDE.md`，不要检出 — 手动比较差异并合并，保留你的引擎/项目内容：

```bash
git diff HEAD template/main -- CLAUDE.md
```

`project.yaml` 取决于你从哪里升级，两种情况需要相反的操作：

- **从 v1.0 升级**（本节讨论的情况）：你没有 `project.yaml` — 它在 v1.0 中不存在。没有需要手动合并的内容，上面的检出也故意不获取它。请改为从你的旧文件构建它，这正是转换器的用途：

  ```bash
  bash .claude/scripts/migrate-v1-config.sh --dry-run   # preview
  bash .claude/scripts/migrate-v1-config.sh             # writes project.yaml
  ```

  如果你跳过这一步，`detect-gaps.sh` 会在下次会话开始时提醒你 — 但最好在这里完成，而不是以后才发现。

- **从 v1.1 或更高版本升级：** 你已经有保存设置的 `project.yaml`。像对待 `CLAUDE.md` 一样对待它 — 手动比较差异并合并，绝不要检出，否则会覆盖你自己的配置：

  ```bash
  git diff HEAD template/main -- project.yaml
  ```

---

### 策略 B — Cherry-pick 特定提交

适用场景：你只想要某个特定功能（例如，只要新技能，不要完整更新）。

```bash
# One-time setup; skip it if `git remote -v` already lists template
git remote add template https://github.com/Donchitos/Claude-Code-Game-Studios.git
git fetch template main

# Cherry-pick the specific commit(s) you want
git cherry-pick <commit-sha>
```

每个版本的提交 SHA 列在下面的版本章节中。

---

### 策略 C — 手动复制文件

适用场景：你没有使用 git 来设置模板（只是下载了 zip）。

1. 在你的仓库旁边下载或克隆新版本。
2. 直接复制 **"可安全覆盖"** 下列出的文件 — 除了列表标记为属于你的任何文件，例如 `.claude/docs/technical-preferences.md`。
3. 对于 **"谨慎合并"** 下的文件，并排打开两个版本，手动合并结构性变更，同时保留你的内容。

---

## v1.2.0 → v1.3.0

**发布日期：** 2026-11-09
**提交范围：** `v1.2.0..v1.3.0`
**关键主题：** "给我做个游戏"：几个问题、一页简报，以及据此构建的浏览器游戏，然后在试玩后修改它、扩展它，并用 `/cut` 完成它；Web 作为一种引擎；工作室的代理和文档阶梯被称为工作室模式；三个技能被重命名；在 Windows 上没有 Git Bash 时也能不碍事的钩子

### 变更内容

| 类别 | 变更 |
|----------|---------|
| **给我做个游戏** | `/prototype` 从该类型的表单中问一轮问题，写出 `design/game-brief.md`，并在 Build 时在你的会话中于 `prototypes/<name>/` 构建一个浏览器游戏。交接前用几次脚本化按键检查它：小检查（能打开、有响应、保留你的文字、绘制每个图形）和简报清单（简报的每一行都已构建并可用，或标记为未评估）。它不写报告：交接卡片就是记录。首次构建会提供一次提交和标签 `one-shot/<name>` |
| **简报** | `.claude/docs/templates/game-brief.md` 增加了 In your words、Look and references、First minute、Challenge、Your systems、Keep、Avoid 和 Out of scope。由 1.2.0 写出的简报仍然可用：one-shot 会请求或填充它缺少的内容 |
| **你的参考** | 项目根目录下可选的 `references/` 文件夹（图片、截图、声音，以及包含 take、avoid 或 use 行的 `references/notes.md`）会影响外观；粘贴的图片会在 Build it 时保存到那里。没有该文件夹则一切不变 |
| **试玩后修改** | 你请求的每项修改都会对照 Keep、Avoid 和 Out of scope 进行检查，写入游戏，由轻量检查验证（一次简短的脚本化运行和修改所触及内容的截图，包括一个小窗口），并在你确认后提交为 "iteration N: <what>"。你可以回到任何迭代或首次构建 |
| **调整面板** | 一个附加组件，不在首次构建中：当要求调优时，`/prototype` 会添加 `tune.js`（反引号键或 `?tune`，每个 `config.js` 值一个滑块），并通过 `one-shot-tune.sh` 将保存的值粘贴回去 |
| **分享** | `one-shot-share.sh` 生成不含面板和工作文件的 `prototypes/<name>/dist/`；`itch-zip.sh` 将已扩展游戏的构建打包为 zip 以供 itch.io 使用；`.claude/docs/share-link.md` 说明如何分享它 |
| **引入游戏** | `/prototype --from <path>` 将你已有的浏览器游戏原样复制到 `prototypes/<name>/`，并打上标签 `baseline/<name>`；`/reverse-document brief` 从游戏的代码写出简报 |
| **扩展** | 在 PROCEED 时，one-shot 可以扩展为项目根目录下的 Vite 和 TypeScript Web 项目，通过同种子运行验证并打上标签 `grown/<name>`。然后 `/create-stories`（先从 Your systems 生成骨架；每个 Feature 构建完成后询问要添加什么）、`/dev-story`（每个故事后进行同种子运行和冒烟脚本）和 `/story-done`（你对 AI 自身决定的保留或更改、勾选简报的 Features、提交故事自己的文件） |
| **新技能** | `/cut` 提出删减和打磨清单以完成游戏；要出售的游戏会获得一个日期和功能冻结。共 75 个技能 |
| **类型数据** | 新的 `.claude/genres/`：`chipsets.yaml` 和 69 个类型表单、`mashups.md`、`art-direction.md`、`online-and-devices.md` 和 `sources.md`，这是 `/prototype` 读取的框架数据 |
| **Web 引擎** | `engine.name: Web` 是一个值。新的 `.claude/engines/`：`engines.tsv`，每个引擎切换都会读取的唯一表格（代码、测试和资源文件夹，默认命令），其 README 和 Web 起始文件。`/setup-engine` 会首先向未指定引擎的新项目提供 web；现有项目保留其引擎。`docs/engine-reference/web/` 是新增的 |
| **新设置** | 可选，仅在 `project.yaml` 中：`engine.code_root` 和 `engine.test_root`（你自己的代码和测试文件夹；`.` 表示扁平的 Web 游戏）以及 `project.goal`（九个值；`/start` 在 Save them 时写入它）。没有这些设置的项目照常工作 |
| **工作室模式** | `/start` 和 `/next-step` 以制作游戏、试玩后修改和扩展它为先导；代理、`team-*` 流水线和设计文档以工作室模式呈现。有设计文档但无可玩内容的项目会首先被提供从其概念文档生成可玩内容 |
| **重命名的技能** | `/help` 是 `/next-step`，`/settings` 是 `/project-settings`，`/changelog` 是 `/write-changelog`。旧名称仍然可用，作为运行新技能并带有其自身模型和授权的垫片。`release-manager` 预加载 `write-changelog` |
| **技能折叠** | `/design-system` 在对话中按每位专家的视角起草，而不是启动代理，`/art-bible` 也是如此，除了第 1-4 节和第 9 节（仍为 `art-director`）；`/architecture-review` 自己采用引擎专家的视角；`/code-review` 保留一个引擎助手。模式和裁决词不变 |
| **钩子** | `settings.json` 中的每个钩子命令都有新形式：在 Windows 上没有 Git Bash 时，每个钩子退出 0 而不运行，会话开始会打印警告，而不是每次 Read、Write、Edit 和 shell 调用都被拒绝。在 bash 上没有任何变化。会话开始的超时为 20 秒。`notify.sh` 在启动 PowerShell 之前打印。11 个钩子变更，无新增 |
| **权限** | `settings.json` 允许另外 28 条规则：只读框架脚本和 `yaml-helper.sh` 的七个读取函数，这样技能自己的脚本在第一次提问后不再反复询问。`deny` 不变 |
| **引擎导入** | 模板的 `CLAUDE.md` 在设置引擎之前不导入任何引擎参考；`/setup-engine`、扩展和 `/project-settings engine.name` 会写入该行，当设置了引擎但未导入任何内容时，会话开始会发出警告 |
| **文档** | `model-tiers.md` 列出 Sonnet 5.5 和 Haiku 5.5。Godot 参考说明 Vulkan 是 Windows 默认值，Compositor 是一种资源。每个引擎的 `VERSION.md` 说明 2025 年 5 月的截止日期是下限：更新的模型可能知道更多。代理和技能的措辞有变化，行为无变化 |

---

### 文件：可安全覆盖

**要覆盖的现有文件（无用户内容），以及要添加的新文件：**
```
.claude/hooks/*.sh                           ← take the whole folder: 11 hooks
                                               changed, none new. Take
                                               .claude/scripts/ in the same
                                               step: the hooks call its helpers
.claude/scripts/**                           ← 19 new helper scripts, 19 changed
.claude/statusline.sh
.claude/skills/**                            ← 4 new skill folders (cut,
                                               next-step, project-settings,
                                               write-changelog) and new
                                               references/ files; if you edited
                                               a skill, see Merge Carefully
.claude/agents/*.md                          ← 38 changed; if you edited one,
                                               see Merge Carefully
.claude/docs/**                              ← EXCEPT technical-preferences.md,
                                               which is yours and unchanged in
                                               1.3.0. Includes the new
                                               templates/one-shot-lean/ starter
.claude/rules/prototype-code.md             ← a one-shot's rules beside the
                                               engine and paper prototype's
.claude/rules/test-standards.md              ← Web's test naming added
.claude/genres/**                            ← new: the genre data /prototype
                                               reads to make a game (the genre
                                               sheets, mashups, art direction
                                               and their sources). No user content;
                                               take the whole folder
.claude/engines/**                           ← new: the engine table
                                               (engines.tsv: each engine's code,
                                               test and asset folders and
                                               default commands) and the Web
                                               engine's starter files. No user
                                               content; your own folders go in
                                               project.yaml (engine.code_root,
                                               engine.test_root)
docs/WORKFLOW-GUIDE.md
docs/CLAUDE.md
docs/skill-flow-diagrams.md
docs/migration-guide-v1.1.md
docs/engine-reference/README.md
docs/engine-reference/web/                   ← new
docs/engine-reference/godot/                 ← the Vulkan and Compositor fixes;
                                               keep your VERSION.md if you
                                               edited it
docs/engine-reference/unity/VERSION.md       ← the knowledge-cutoff line; keep
docs/engine-reference/unreal/VERSION.md        yours if you edited it
SECURITY.md                                  ← which 1.x releases get fixes
README.md, CHANGELOG.md, UPGRADING.md        ← keep your README if it is your
                                               game's
studio-tests/                                ← three specs renamed with their
                                               skills and one new (cut); if you
                                               wrote specs there, see Merge
                                               Carefully
```

使用策略 A2 时，还要检出此版本在 `.claude` 之外更改的内容（你的 README 除外）：`git checkout template/main -- studio-tests docs/WORKFLOW-GUIDE.md docs/CLAUDE.md docs/skill-flow-diagrams.md docs/migration-guide-v1.1.md docs/engine-reference/README.md docs/engine-reference/web docs/engine-reference/godot docs/engine-reference/unity/VERSION.md docs/engine-reference/unreal/VERSION.md SECURITY.md`。

将 `.claude/hooks/` 和 `.claude/scripts/` 一起获取，并在下面的 `settings.json` 步骤之前进行：新的允许规则和 1.3.0 技能会引用 1.2.0 没有的脚本。

---

### 文件：谨慎合并

**策略 A：** 只要 git 能做到，合并已经完成了这些更改，也就是你从未编辑过的每个文件。请检查每一项，而不是重新做一遍。这些步骤适用于发生冲突的文件，以及策略 A2 和 C。

**`.claude/settings.json`** — 如果你没有编辑过它，用随附文件覆盖它。如果你编辑过：

- 先获取 `.claude/hooks/` 和 `.claude/scripts/`（可安全覆盖）：指向缺失脚本的条目每次触发都会失败。
- 将 `hooks` 下的每个 `"command"` 行替换为随附的版本。每个更改后的形式，从 `bash "$CLAUDE_PROJECT_DIR/.claude/hooks/<name>.sh"` 到 `` echo `# <#` >/dev/null; bash "$CLAUDE_PROJECT_DIR/.claude/hooks/<name>.sh"; exit $? #> ; exit 0 ``，并且会话开始的条目还会打印无 Git Bash 的警告。Bash 像以前一样运行钩子；PowerShell（Claude Code 在 Windows 上找不到 Git Bash 时使用）将 bash 部分视为注释并退出 0。你自己的钩子需要相同的形式，才能在没有 Git Bash 的机器上保持安全：使用普通的 `bash "..."` 命令时，其匹配器覆盖的每次调用在那里都会被拒绝。
- 在 `"SessionStart"` 下，将 `session-start.sh` 的 `"timeout"` 从 `10` 改为 `20`。
- 将 28 条新行添加到 `allow`：随附文件中每个以 `Bash(bash .claude/scripts/` 或 `Bash(bash .claude/hooks/yaml-helper.sh` 开头的行。它们是只读脚本和子命令；写入或运行你代码的脚本不在其中。
- `deny` 下没有任何变化。

**`project.yaml`** — 可选地设置 `framework.version: 1.3.0`；更新警报会与 `.claude/hooks/update-check.sh` 中的版本戳进行比较，该文件随钩子文件夹一起到达。三个新键是可选的，没有它们的项目照常工作：

- `engine.code_root` 和 `engine.test_root`：仅当你的代码或测试不在引擎的常规文件夹（`.claude/engines/engines.tsv`）中时才设置它们。无法使用的值（没有该文件夹、大小写不同、`..`、绝对路径、框架文件夹）会使每个代码检查在会话开始和提交检查中报告 NOT ASSESSED 并附上原因；它绝不会回退到引擎的文件夹。修复或移除该键。
- `project.goal`：`/start` 在你保存其卡片时写入它；`/project-settings project.goal=<value>` 设置它。只接受列出的九个值。

`engine.name: Web` 是一个新的引擎值。随附的 `project.yaml` 的注释现在提到 `/project-settings`。

**`CLAUDE.md`** — Engine Version Reference 注释已更改，模板随附时其下没有导入行。如果你的项目设置了引擎，保留你的 `@docs/engine-reference/<engine>/VERSION.md` 行。如果没有设置，你可以移除模板过去随附的 Godot 行，这样没有引擎的项目就不再加载 Godot 的参考。当设置了引擎但未导入任何内容时，会话开始会发出警告；`/setup-engine` 或 `/project-settings engine.name=<engine>` 会写入该行。

**`.gitignore`** — 在 1.3.0 中未更改。它已经忽略 `dist/` 和 `node_modules/`，这是共享的 one-shot 和已扩展游戏会生成的。

**`.claude/skills/` 和重命名的技能** — `help/`、`settings/` 和 `changelog/` 现在是运行 `/next-step`、`/project-settings` 和 `/write-changelog` 的垫片。如果你编辑过其中一个旧技能，请在新技能的文件夹中重新进行你的编辑，然后获取垫片：编辑过的旧 `SKILL.md` 会与它冲突。引用 `/help`、`/settings` 或 `/changelog` 的 `skillOverrides` 条目、权限规则或你自己的技能需要新名称。整体获取 `/prototype`：它的 one-shot 文件是新的，并且它调用新脚本。如果你编辑过 `/art-bible`、`/design-system`、`/architecture-review` 或 `/code-review`，请在新文本上重新进行你的编辑：启动代理的步骤现在读取 `references/lens-*.md` 文件。如果你保留任何其他技能的自有副本，请将随附的 `allowed-tools:` 行纳入其中。

**`.claude/agents/`** — 38 个代理文件的措辞有变化，行为无变化；`release-manager` 现在预加载 `write-changelog` 而不是 `changelog`。获取该文件夹；如果你编辑过某个代理，请在新文本上重新进行你的编辑，并在编辑过的 `release-manager.md` 中将其技能列表里的 `changelog` 改为 `write-changelog`。

**`studio-tests/`** — 三个重命名技能的规范随它们移动（见文件：删除），`catalog.yaml` 列出新路径并添加 `cut`。如果你编写了自己的规范，保留它们并将新的目录条目纳入你的规范。

**你的游戏简报** — 由 1.2.0 写出的 `design/game-brief.md` 无需更改。`/prototype` 将 MVP 读取为 Features，将 Label 和 Art direction 读取为 Look and references，将 Reference game 读取为 Games you love / don't，并且只询问它仍然缺少的内容。

**在 Windows 上** — 如果你还没有安装 Git for Windows，请安装：没有 Git Bash 时，钩子现在会跳过自身而不是拒绝每次调用，因此它们的检查会关闭，直到它存在。

---

### 文件：删除

```
studio-tests/skills/sprint/changelog.md    → renamed studio-tests/skills/sprint/write-changelog.md
studio-tests/skills/utility/help.md        → renamed studio-tests/skills/utility/next-step.md
studio-tests/skills/utility/settings.md    → renamed studio-tests/skills/utility/project-settings.md
```

1.2.0 随附的其他内容均未移除。保留 `.claude/skills/help/`、`settings/` 和 `changelog/`：它们是上面的垫片。

---

## v1.1.3 → v1.2.0

**发布日期：** 2026-10-19
**提交范围：** `v1.1.3..v1.2.0`
**关键主题：** 围绕共享辅助脚本重建的故事技能；针对大型设计文档的读取守卫；Godot 4.7 和 Unreal Engine 5.8 参考；技能只预批准它们运行的命令

### 变更内容

| 类别 | 变更 |
|----------|---------|
| **配置助手** | `yaml-helper.sh` 从项目根目录直接运行六个只读查找（`bash .claude/hooks/yaml-helper.sh resolve_setting <key>` 以及另外五个）；`/settings` 和 `/perf-profile` 以这种方式调用它 |
| **钩子** | 移除 `post-compact.sh`：其输出从未到达 Claude。`pre-compact.sh` 只记录压缩。`session-stop.sh` 在后台运行且不打印任何内容。`notify.sh` 仅对权限和空闲提示触发 |
| **新钩子** | `validate-read.sh` 拒绝整文件读取超过 40 KB 的设计文档，并以标题作答，以便重试时读取一个章节（`features.read_guard: off` 关闭它，`features.read_guard_kb` 设置大小）。`validate-write.sh` 和 `validate-registry.sh` 在写入会破坏技能所述规则时发出警告，绝不阻止（技能从不覆盖的文件、原型边界、仅追加的注册表）。`validate-agent-artifact.sh` 在子代理停止而未写入其简报指定的文件时发出警告 |
| **更新警报** | 当有新版本发布时，会话开始打印一行。它每天最多在后台询问 GitHub 一次，且从不等待；`project.yaml` 或 `project.local.yaml` 中的 `updates.check: false` 关闭它，CI 运行从不询问 |
| **工作树** | `settings.json` 将 `worktree.baseRef` 设置为 `"head"`，因此工作树（原型制作器的、隔离子代理的、`claude --worktree`）从你当前的提交开始，而不是远程的默认分支。新的 `.worktreeinclude` 将 `project.local.yaml`、`CLAUDE.local.md` 和 `.claude/settings.local.json` 复制到每个工作树中。原型制作器会指出其工作树看不到的未提交文件，并说明它无法运行哪些检查 |
| **规则** | 新的 `.claude/rules/scene-files.md`：引擎场景和资源文件（`.tscn`、`.tres`、`.unity`、`.prefab`、`Assets/**/*.asset`）尽可能在编辑器中更改 |
| **模板** | `.claude/docs/templates/` 中的新布局：缺陷报告、发布和认证清单、补丁说明、起始路径等。`/create-stories` 从 `story.md` 写出故事；其他技能尚未使用新布局 |
| **权限** | `settings.json`：移除三条 Bash `.env` 拒绝规则；`Read(**/.env*)` 和 `Edit(**/.env*)` 已经覆盖它们。没有技能再预批准裸 `Bash`：34 个技能现在只预批准其文本运行的命令（框架脚本、`git log` 等）。技能未命名的命令，例如你的 `commands.test`，会先询问；批准一次，或将 `Bash(<your command> *)` 添加到 `.claude/settings.local.json` |
| **Git** | `.gitignore` 忽略 `.claude/worktrees/` |
| **文档** | `settings-local-template.md` 使用当前的权限模式名称和更窄的示例规则 |
| **技能测试** | `CCGS Skill Testing Framework/` 重命名为 `studio-tests/`。`/skill-test`、`/skill-improve` 及其 `catalog.yaml` 中的 `spec:` 路径使用新名称；当旧文件夹仍然存在时，这两个技能会说明这一点 |
| **技能** | `/create-stories`、`/story-readiness`、`/create-epics`、`/dev-story`、`/story-done` 和 `/start` 被重建：更短，很少使用的分支移到每个技能的 `references/` 文件夹（`/start` 保持一个 `SKILL.md`），固定步骤交给 `.claude/scripts/` 中的脚本。`/dev-story` 和 `/story-done` 用更少、有名称的文件替换 1.1.3 的编号阶段文件。`/start` 根据你的描述推断严格程度，并在一张卡片上显示它，只有一个保存问题，而不是询问它。`/brainstorm` 的完整概念路径移到 `references/full-concept.md` |
| **故事** | 新的故事模板 `.claude/docs/templates/story.md` 带有 `## Files` 部分：`/create-stories` 列出计划文件，`/dev-story` 用它更改的文件替换列表，`/story-done` 对照它检查范围。`/create-stories` 为每个故事提出估算（`S`、`M` 或 `L`），你可以在它写出它们之前更改 |
| **证据** | `/dev-story` 在故事的截图旁边写入 `stamp.txt`。`/story-done` 指出故事中在证据捕获后发生更改的任何文件；它报告这一点，绝不因此阻止 |
| **关卡** | Technical Setup → Pre-Production 关卡读取每个 `/architecture-review` 报告的 `Mode:` 行，并且只按该模式检查的内容计入报告。由 1.1.3 写出的报告没有 `Mode:` 行，不计入任何内容，因此在升级后、该关卡之前运行一次 `/architecture-review` |
| **引擎参考** | `docs/engine-reference/` 现在涵盖 Godot 4.7（原为 4.6）和 Unreal Engine 5.8（原为 5.7）。Unity 保持在 6.3 LTS，最新的 LTS，并记录 6.4 到 6.6 以及 6.7 beta。发布时间线带有来自供应商的日期 |
| **CI 模板** | `/test-setup` 写入 `actions/checkout@v7` 和 `actions/upload-artifact@v7`（原为 `@v4`），指定 Godot 4.7.2 和 gdUnit4 6.2，并且 `game-ci/unity-test-runner@v4` 现在解析为 v4.4.0 |

---

### 文件：可安全覆盖

**要覆盖的现有文件（无用户内容），以及要添加的新文件：**
```
.claude/hooks/*.sh                           ← take the whole folder: 13 hooks
                                               changed, yaml-helper.sh among
                                               them, and 5 are new. Take
                                               .claude/scripts/ in the same
                                               step: the hooks call its helpers
.claude/scripts/**                           ← 25 new helper scripts, 7 changed
.claude/statusline.sh
.claude/skills/**                            ← if you edited a skill, see
                                               Merge Carefully
.claude/agents/*.md                          ← all 49 changed; if you edited
                                               one, see Merge Carefully
.claude/docs/**                              ← EXCEPT technical-preferences.md,
                                               which is yours and unchanged in
                                               1.2.0
.claude/rules/scene-files.md                 ← new
docs/WORKFLOW-GUIDE.md
docs/engine-reference/<engine>/              ← unless your project stays on
                                               Godot 4.6 or Unreal 5.7; see
                                               Merge Carefully
README.md, CHANGELOG.md, UPGRADING.md        ← keep your README if it is your
                                               game's
studio-tests/                                ← renamed from CCGS Skill Testing
                                               Framework/; if you wrote specs
                                               there, see Merge Carefully
production/.gdignore                         ← new: Godot skips production/
```

在 Godot 项目中，添加 `production/.gdignore` 后，删除 Godot 在 `production/` 下生成的 .import 文件（`find production -name '*.import' -delete`）：Godot 将那里的证据截图作为游戏资源导入，默认导出会将它们打包进游戏。

使用策略 A2 时，还要检出此版本在 `.claude` 之外更改的内容（你的 README 除外）：`git checkout template/main -- studio-tests production/.gdignore .worktreeinclude docs/WORKFLOW-GUIDE.md`。

整体获取 `.claude/hooks/`，而不仅仅是它的新文件：1.1.3 的 `yaml-helper.sh` 会用其用法行回答新的查找（`resolve_setting modes.rigor` 等），因此 `/settings`、`/perf-profile` 和更新通知打印的命令会停止工作，重建的技能会失去其审查和关卡行。

---

### 文件：谨慎合并

**策略 A：** 只要 git 能做到，合并已经完成了这些更改，也就是你从未编辑过的每个文件。请检查每一项，而不是重新做一遍（添加两次的钩子条目会运行两次）。这些步骤适用于发生冲突的文件，以及策略 A2 和 C。

**`.claude/settings.json`** — 如果你没有编辑过它，用随附文件覆盖它。如果你编辑过：

- 删除 `hooks` 下的 `"PostCompact"` 条目，并删除 `.claude/hooks/post-compact.sh`。两者都做：指向已删除脚本的条目会在每次压缩时失败。
- 在 `"Stop"` 下，为 `session-stop.sh` 钩子添加 `"async": true`。
- 在 `"Notification"` 下，将 `"matcher": ""` 改为 `"matcher": "permission_prompt|idle_prompt"`。
- 从 `deny` 中移除 `Bash(*>.env*)`、`Bash(cat *.env*)` 和 `Bash(type *.env*)`。保留 `Read(**/.env*)` 和 `Edit(**/.env*)`，它们覆盖 Bash 文件命令和重定向到 `.env` 文件，并保留两条 PowerShell `.env` 规则。
- 将 `Edit(**/*.uasset)` 和 `Edit(**/*.umap)` 添加到 `deny`。它们阻止 Unreal 的二进制资源被作为文本编辑或覆盖，这会损坏它们；`Edit(...)` 规则也覆盖写入。
- 添加四个新钩子，从随附文件中复制每个条目：在 `"PreToolUse"` 下，一个运行 `validate-registry.sh` 和 `validate-write.sh` 的 `"Write|Edit"` 条目，以及一个运行 `validate-read.sh` 的 `"Read"` 条目；在 `"SubagentStop"` 下，`validate-agent-artifact.sh` 位于 `log-agent-stop.sh` 之后。先获取 `.claude/hooks/` 和 `.claude/scripts/`（可安全覆盖）：指向缺失脚本的条目每次触发都会失败，并且这四个钩子调用 `.claude/scripts/` 中的助手，因此没有它们，每次 Read 和 Write 都会打印 "guard skipped"。
- 在顶层添加 `"worktree": { "baseRef": "head" }`。没有它，Claude Code 会从远程的默认分支创建每个工作树，因此原型或隔离子代理会在没有你本地提交的代码上工作。

**`.gitignore`** — 添加 `.claude/worktrees/`。没有它，由原型制作器、隔离子代理或 `claude --worktree` 创建的工作树会显示为未跟踪文件，并且 `git add -A` 会将其作为嵌入式仓库暂存。

**`.worktreeinclude`**（新增，位于根目录）— 获取它。它列出 Claude Code 复制到每个新工作树的被 gitignore 的本地配置。如果你添加行，只添加本地配置，绝不要添加 `.env` 或密钥等机密。

**`.gitattributes`** — 添加 `*.awk text eol=lf` 和 `.worktreeinclude text eol=lf`。它们确保两者在每次检出时都保持 LF，包括 Windows 上的 `core.autocrlf=true`：mawk 和 BWK awk 可能误读带有回车符的 awk 程序，而 CRLF 的 `.worktreeinclude` 会使每个模式都以一个结尾，因此不会复制任何内容。

**`project.yaml`** — 可选地设置 `framework.version: 1.2.0`。此版本没有任何内容读取它：更新警报会与 `.claude/hooks/update-check.sh` 中的版本戳进行比较，该文件随钩子文件夹一起到达。保持 `updates.check` 和 `features.read_guard` 未设置以保留其默认值（开启）。

**`CLAUDE.md`** — Technical Preferences 段落中的一处措辞更改；如果你编辑过该文件则无需操作。

**`.claude/settings.local.json`** — 如果你从旧的 `settings-local-template.md` 复制了 `Bash(git *)`，它会批准每个 git 命令，包括 `git push`。将其缩小到你想要的命令，例如 `Bash(git add *)` 和 `Bash(git commit *)`。

**`studio-tests/`** — 重命名的 `CCGS Skill Testing Framework/`，布局相同。如果你从未更改旧文件夹中的任何内容，获取新文件夹并删除旧文件夹。如果你在那里编写或编辑了规范，将它们移动到 `studio-tests/` 下的相同路径，并在 `studio-tests/catalog.yaml` 中将其 `spec:` 路径从 `CCGS Skill Testing Framework/` 改为 `studio-tests/`。然后删除旧文件夹：`/skill-test` 和 `/skill-improve` 只读取新文件夹。

**`.claude/skills/` 和 `.claude/scripts/`** — 整体获取重建的技能文件夹（`create-stories`、`story-readiness`、`create-epics`、`dev-story`、`story-done`、`start`、`brainstorm`），并随之获取 `.claude/scripts/`：它们调用 1.1.3 没有的脚本（`adr-status.sh`、`story-facts.sh`、`md-section.sh`、`session-state.sh`、`write-guard.sh`、`project-state.sh`、`set-stage.sh`、`config-set.sh`）。如果你编辑过其中一个技能，请在新文本上重新进行你的编辑；它更改的步骤现在可能在技能的 `references/` 文件夹中。

如果你保留任何其他技能的自有副本，请将随附的 `allowed-tools:` 行纳入其中：34 个技能在那里替换了裸 `Bash` 授权，而保留的副本在运行时仍会预批准每个 shell 命令。

**`docs/engine-reference/<engine>/`** — 如果你的项目使用较新的引擎（Godot 4.7、Unreal 5.8）或尚未固定引擎，获取该文件夹。如果你的项目保持在 Godot 4.6 或 Unreal 5.7，保留该引擎的当前文件夹：新文件夹描述你的编辑器没有的 API。使用策略 A 时，合并会不经询问地获取新文件夹；只有你编辑过的文件（通常是 `VERSION.md`）会冲突。要保留你的版本，在提交合并之前运行 `git checkout HEAD -- docs/engine-reference/<engine>/`。无论哪种方式，之后再次运行 `/setup-engine`，以便 `Installed at pin time` 记录你的编辑器。

**`.github/workflows/`** — `/test-setup` 已经写出的工作流不会更改。要将其移到当前的 actions，将 `actions/checkout@v4` 和 `actions/upload-artifact@v4` 改为 `@v7`。在自托管运行器（Unreal 模板）上，先将运行器更新到 2.327.1 或更新版本：v7 在 Node.js 24 上运行。

**`.claude/agents/`** — 所有 49 个代理文件都更改了：代理以其问题结束回合，而不是等待它无法收到的肯定答复，GDScript、Unity、Unreal 和 Blueprint 专家将场景和资源文件留给编辑器，引擎代理遵循新的引擎版本，原型制作器检查其工作树看不到的内容。获取该文件夹；如果你编辑过某个代理，请在新文本上重新进行你的编辑。

**你的注册表**（`design/registry/entities.yaml`、`docs/architecture/tr-registry.yaml`、`docs/registry/architecture.yaml`）— 保留你的：它们保存你项目的条目。随附文件在其头部增加了 `# LAYOUT:` 注释行，描述 `.claude/scripts/registry.sh` 读取的形状；如果你愿意，将它们复制到你的头部。没有任何内容读取该注释。1.1.3 的 `/architecture-decision` 将 `docs/registry/architecture.yaml` 中被替换的条目写为 `status: superseded_by: ADR-NNNN`，没有引号。为每个加上引号：`status: "superseded_by: ADR-NNNN"`。不加引号时，第二个冒号会使文件成为无效 YAML。`registry.sh` 仍然读取旧形式，并打印一行 `UNQUOTED` 指出要更改的每一行。

**`.claude/docs/templates/sprint-plan.md`** — 获取它。它增加了 `/sprint-plan` 填充的 `## Goal Prerequisites` 部分；你已经写出的冲刺计划无需更改。

**你现有的故事和证据**无需更改。在 1.2.0 之前写出的故事没有 `## Files` 部分，因此 `/story-done` 对照会话检查点中正在进行的文件检查其范围，或将范围报告为 NOT ASSESSED。手动添加该部分（每行一个更改的文件）以获得检查。在 1.2.0 之前捕获的证据没有 `stamp.txt`，`/story-done` 会说 "no stamp"，而不是说明代码之后是否更改。

---

### 文件：删除

```
.claude/hooks/post-compact.sh      → removed; delete its PostCompact entry in settings.json too
CCGS Skill Testing Framework/      → renamed studio-tests/; move any specs you wrote first (above)
.claude/skills/dev-story/references/2-load-context.md, 3-route.md, 4-implement.md,
  5-test-evidence.md, 6-collect.md, 7-session-state.md
                                   → replaced by engine-checks.md and version-mismatch.md
.claude/skills/story-done/references/1-find-story.md, 2-read-story.md, 3-verify-criteria.md,
  4-deviations.md, 5-code-review-gate.md, 6-completion-report.md, 7-update-status.md,
  8-next-story.md                  → replaced by review-gates.md, sprint-next.md and tech-debt-row.md
```

---

## v1.1.2 → v1.1.3

**发布日期：** 2026-10-08
**提交范围：** `v1.1.2..v1.1.3`
**关键主题：** 长技能在压缩后保留其后续阶段；无人回答的问题永远不是答案；随附的允许规则批准更少；从子文件夹读取设置结果相同

### 变更内容

| 类别 | 变更 |
|----------|---------|
| **长技能（14 个）** | `/adopt`、`/architecture-decision`、`/architecture-review`、`/create-architecture`、`/design-system`、`/dev-story`、`/gate-check`、`/prototype`、`/review-all-gdds`、`/setup-engine`、`/smoke-check`、`/story-done`、`/test-setup` 和 `/ux-design` 将每个阶段保留在 `references/<phase>.md` 中；它们的步骤不变。`/skill-test` 和 `/skill-improve` 也读取技能的 `references/` 文件 |
| **问题** | `automation-modes.md` 和 `effects-map.md`：跳过、关闭或空白的回答永远不是答案；14 个代理将选项作为列表返回供技能询问；`CLAUDE.md` 和 `agent-memory.md` 指出三种不需要 "May I write?" 的写入 |
| **设置** | 从子文件夹启动时，`yaml-helper.sh` 在项目根目录下读取每个设置；本地 `platform.cert_tier` 不能覆盖锁定；无效的 `cert_tier` 和 `testing.strict` 值视为未设置 |
| **钩子和脚本** | `validate-commit.sh` 检查同一命令中 `git add` 暂存的文件，跳过 `design/gdd/` 中的非系统文件，检查位于更大仓库子文件夹中的项目，并通过其工作副本读取 Git LFS 存储的 JSON；`project-coherence.sh` 读取 Unreal 的 `Build.version` |
| **权限** | `settings.json`：移除七条允许规则，缩小两条 pytest 规则，拒绝 `Edit(**/.env*)` |
| **其他技能** | 十三个技能将最小路线列为下一步；`/design-system`、`/create-stories`、`/dev-story`、`/story-done`、`/consistency-check`、`/architecture-review` 中的注册表查找；`team-polish`、`team-ui`、`/scope-check`；`/start` 写入一个 `modes:` 块；每个技能以标题开头 |

没有设置改变含义，也没有任何内容被自动迁移。

---

### 文件：可安全覆盖

**要覆盖的现有文件（无用户内容）：**
```
.claude/skills/**                            ← 14 skills gain a references/
                                               folder; if you edited one of
                                               them, see Merge Carefully. 39
                                               skills gain a title line
.claude/hooks/validate-commit.sh, validate-push.sh, yaml-helper.sh,
pre-compact.sh, session-stop.sh
.claude/scripts/project-coherence.sh
.claude/agents/*.md                          ← 15 agents changed; merge any
                                               you edited
.claude/docs/**                              ← EXCEPT technical-preferences.md,
                                               which is yours and unchanged in
                                               1.1.3
docs/WORKFLOW-GUIDE.md, docs/CLAUDE.md, docs/COLLABORATIVE-DESIGN-PRINCIPLE.md,
docs/engine-reference/unreal/plugins/gameplay-ability-system.md
README.md, CHANGELOG.md, UPGRADING.md        ← keep your README if it is your
                                               game's
CCGS Skill Testing Framework/
```

---

### 文件：谨慎合并

**`.claude/settings.json`** — 如果你没有编辑过它，用随附文件覆盖它。如果你编辑过，从 `allow` 中移除这些：`Bash(git status*)`、`Bash(git diff*)`、`Bash(git log*)`、`Bash(git branch*)`、`Bash(git rev-parse*)`、`Bash(ls *)` 和 `Bash(python -m json.tool*)`；将 `Bash(python -m pytest*)` 和 `Bash(py -m pytest*)` 改为 `Bash(python -m pytest *)` 和 `Bash(py -m pytest *)`；并将 `Edit(**/.env*)` 添加到 `deny`。更改后，只读 git 命令仍然无需提示即可运行。**如果你将任何被移除的规则复制到了 `.claude/settings.local.json`，也请在那里移除它们：** 副本会继续不经询问地批准 `git branch -D`、`--output` 文件和 `json.tool` 写入。

**`CLAUDE.md`** — 如果你没有在 Technology Stack 之外编辑过它，获取随附的 Collaboration Protocol 部分。如果你编辑过，复制它的三条新行："May I write" 下的豁免、"A skipped or dismissed question is not an answer" 和 "Started outside this file's folder? Warn first"。

**`.claude/rules/agent-memory.md`、`.claude/rules/skill-authoring.md`** — 如果你没有编辑过它们，用随附文件覆盖它们。

**14 个长技能之一，如果你编辑过它** — 它的 `SKILL.md` 现在包含设置行、始终适用的规则和每个阶段一个标题；每个阶段的步骤逐字移到 `references/<phase>.md`。获取随附技能，然后在现在包含该文本的阶段文件中重新进行你的更改。

**`design/registry/entities.yaml`、`docs/architecture/tr-registry.yaml`** — 这些是你项目的数据；保留你的。只有头部注释更改了。如果你的 TR 注册表有未加引号的 `status: superseded-by: TR-...`，为值加上引号（`status: "superseded-by: TR-combat-001"`）：不加引号时，第二个冒号会使文件成为无效 YAML。`/story-readiness` 读取任一形式。

**`project.yaml`** — 可选地设置 `framework.version: 1.1.3`。此版本没有任何内容读取它。如果它有两个 `modes:` 块 — `/start` 可能写入第二个 — 将它们合并为一个。

---

## v1.1.1 → v1.1.2

**发布日期：** 2026-09-29
**提交范围：** `v1.1.1..v1.1.2`
**关键主题：** 端到端的默认最小路径；报告正确结果的引擎测试、构建和解析命令；Unity 和 Unreal 像 Godot 一样对待；你能看到的钩子警告；读取整个参数的技能

### 变更内容

| 类别 | 变更 |
|----------|---------|
| **最小路径** | `/help`、`/story-done`、`/sprint-status` 和状态行遵循最小路线；约 25 个默认标签被更正；10 个技能和 4 个导演关卡在没有概念文档时读取 `design/game-brief.md`；`/dev-story` 和 `/story-done` 写入会话检查点 |
| **引擎命令** | `/setup-engine`、`/test-setup`、`/dev-story`、`/smoke-check`、`qa-tester` 代理和 `run-and-observe.md` 使用在 Windows 上以 Godot 4.6.1、Unity 6000.3.23f1 和 Unreal 5.7 运行过的命令；Unreal 的 Linux 和 macOS 命令来自 Epic 的文档 |
| **Unity / Unreal** | 八条规则增加 Unity（`Assets/`）和 Unreal（`Source/`、`Content/`、`.usf`/`.ush`）通配符；提交和资源钩子检查每个引擎的数据文件夹；状态行和三个清单找到代码根目录 |
| **钩子** | 警告以钩子 JSON 形式到达（`yaml-helper.sh` 中的 `hook_warn`）；提交和推送检查在命令中的任何位置找到 `git`，跳过引用的 here-doc 文本，并为 PowerShell 工具运行；提交检查验证每个数据文件的暂存副本；会话开始限制它打印的检查点 |
| **技能（7 个）** | `/adopt`、`/balance-check`、`/gate-check`、`/review-all-gdds`、`/scope-check`、`/sprint-status`、`/story-readiness` 读取 `$ARGUMENTS`，而不是其第一个词 |
| **代理** | 几乎每个代理文件都更改了：导演用其定义文件给出的裁决词回答每个关卡；`creative-director`、`producer` 和 `technical-director` 将记忆保存在项目中；`devops-engineer` 基于主干，并与 `community-manager` 一起在 Sonnet 上运行；`qa-tester` 的 Unity 和 Unreal 模板可编译；Unity 和 Unreal 代理检查其引擎参考；不写代码的代理先起草并在写入前询问 |

没有设置改变含义，也没有任何内容被自动迁移。

---

### 文件：可安全覆盖

**要覆盖的现有文件（无用户内容）：**
```
.claude/skills/**                            ← nearly every skill changed, including
                                               gate-check/references/gate-production.md
.claude/hooks/*.sh                           ← validate-commit, validate-push,
                                               validate-assets, validate-skill-change,
                                               session-start, detect-gaps, pre-compact,
                                               post-compact, log-agent, log-agent-stop,
                                               log-instructions, yaml-helper
.claude/statusline.sh
.claude/scripts/artifact-check.sh, project-coherence.sh, migrate-v1-config.sh,
                                               gdd-structure-check.sh, review-scope.sh
.claude/scripts/review-receipts.sh           ← falls back to shasum, which every Mac has
.claude/scripts/godot-parse-check.gd         ← new: /dev-story's Godot parse check
.claude/scripts/story-status.sh              ← new: the story list /help and
                                               /sprint-status route from
.claude/agents/*.md                          ← nearly every agent changed (see Agents
                                               above); merge any you edited, and see
                                               Director agents' memory below
.claude/docs/**                              ← EXCEPT technical-preferences.md, which
                                               is yours and unchanged in 1.1.2.
                                               Includes templates/game-brief.md
                                               (new Reference game line)
docs/WORKFLOW-GUIDE.md, docs/skill-flow-diagrams.md,
docs/COLLABORATIVE-DESIGN-PRINCIPLE.md, docs/engine-reference/README.md
docs/engine-reference/godot/current-best-practices.md, breaking-changes.md,
deprecated-apis.md, modules/rendering.md;
docs/engine-reference/unity/current-best-practices.md,
plugins/addressables.md;
docs/engine-reference/unreal/modules/networking.md,
docs/engine-reference/unreal/current-best-practices.md,
plugins/gameplay-ability-system.md
                                             ← corrected examples; the Godot, Unity
                                               and Unreal references gain Command Line
                                               sections (build and test commands per
                                               platform, with sources). If /setup-engine
                                               has updated your copy of one, merge
                                               that file instead
README.md, CHANGELOG.md, UPGRADING.md        ← keep your README if it is your game's
CCGS Skill Testing Framework/
```

---

### 文件：谨慎合并

**`.claude/settings.json`** — 如果你没有编辑过它，用随附文件覆盖它。如果你编辑过，将运行 `validate-commit.sh` 和 `validate-push.sh` 的 `PreToolUse` 条目的 `matcher` 从 `"Bash"` 改为 `"Bash|PowerShell"`，并复制新的 `deny` 规则：`PowerShell(…)` 规则、`Bash(git push *--force*)` / `Bash(git push * -f*)`，以及递归删除、`git clean`、`git reset --hard` 和强制推送的变体（`rm -fr`、无空格的 `rm -rf*`、`--recursive` / `--force` 拼写如 `rm -r --force`、`git clean* -f*`、`git clean* -df*` 以及其他 `git clean` 强制形式、`git *clean* …`、`git *push* -f*` / `-uf*` / `+*` 和 `git *reset *--hard*` 形式，它们也捕获子命令之前的 git 选项（`git -C x clean -f`）、`git push * +*`、`git * push *--force*`、`Remove-Item * -r*`）。`git clean` 规则命名常见的强制形式，而不是 `git clean -*f*`，后者也会拒绝像 `git clean -n config/` 这样的试运行，并且没有允许规则可以撤销拒绝。`git` 规则匹配 `git` 之后的任何位置，因此文本符合其中之一的 git 命令即使没有运行任何危险内容也会被拒绝：提到这些命令之一的提交消息，或像 `git commit -m "push + pull"` 这样的普通文本（`push` 然后 ` +`）— 请改写消息。以 `-f` 开头的试运行 `git clean -fn` 也会被拒绝；请写为 `git clean -n`。1.1.1 的 `Bash(git clean -f*)` 已被新规则覆盖，可以移除。

**`.claude/rules/*.md`** — 如果你没有编辑过某条规则，用随附文件覆盖它。如果你编辑过，保留你的文本，从随附文件复制每个 `paths:` 行 — 它们在八条规则中更改了 — 并合并下面命名的五个更改的主体。没有 Unity（`Assets/**`）和 Unreal（`Source/**`、`Content/**`）通配符，规则在这些引擎上永远不会加载。将每个通配符保留在双引号中 — 未加引号的 `*` 会破坏 frontmatter，而 frontmatter 无法解析的规则会在每个文件上加载。代码规则通配符现在命名其文件类型（`*.cs`、`*.{h,cpp}`），`data-files.md` 的以 `*.json` 结尾，五个规则主体更改了：`test-standards.md` 按引擎命名测试，`shader-code.md`、`gameplay-code.md` 和 `engine-code.md` 给出 Unity 和 Unreal 示例，`agent-memory.md` 命名每个引擎的代码根目录。

**`src/CLAUDE.md`** — 如果你没有编辑过它，用随附文件覆盖它。如果你编辑过，合并：它的 File Routing 部分现在指向 `project.yaml` 的 `specialists` 块，而不是 `CLAUDE.md`。

**`.gitignore`** — 添加 `/reports/` 和 `/test-results/`（gdUnit4 和 Unity 测试输出），并在 `bin/` 之后的下一行添加 `!addons/gdUnit4/bin/`：没有它，`bin/` 规则会使 gdUnit4 的测试运行器无法进入你的提交，而全新克隆或 CI 没有运行器。

**你的 `project.yaml` `commands:` 块** — `/setup-engine` 将这些写入你的项目，因此更新模板不会更改它们。如果你在 1.1.0 或 1.1.1 上设置了引擎：

| 引擎 | 键 | 旧（1.1.1） | 新 |
|---|---|---|---|
| Godot | `test` | `godot --headless --script tests/gdunit4_runner.gd` | `godot --headless -s -d --remote-debug tcp://127.0.0.1:0 res://addons/gdUnit4/bin/GdUnitCmdTool.gd -a res://tests --ignoreHeadlessMode` |
| Unity | `build` | `Unity -batchmode -quit -projectPath . -buildTarget <TARGET>` | `"<Unity editor>" -batchmode -quit -projectPath . -buildTarget <TARGET> -build<PLATFORM>Player Builds/<Target>/<Game>.exe`（例如 `-buildWindows64Player`） |
| Unity | `test` | `Unity -runTests -projectPath . -testPlatform PlayMode` | `"<Unity editor>" -batchmode -runTests -projectPath . -testPlatform EditMode -testResults test-results/editmode.xml` |
| Unity | `smoke` | `Unity -batchmode -quit -projectPath . -executeMethod SmokeCheck.Run` | `"<Unity editor>" -batchmode -quit -projectPath . -logFile -` |
| Unreal | `build` | `RunUAT.bat BuildCookRun -project=<project>.uproject -platform=Win64 -build -cook` | `"<UE root>/Engine/Binaries/DotNET/AutomationTool/AutomationTool.exe" BuildCookRun -project="$(pwd -W 2>/dev/null || pwd)/<project>.uproject" -platform=Win64 -build -cook` |
| Unreal | `test` | `UnrealEditor-Cmd.exe <project>.uproject -ExecCmds="Automation RunTests <project>; Quit" -unattended -nullrhi` | `"<UE root>/Engine/Binaries/Win64/UnrealEditor-Cmd.exe" "$(pwd -W 2>/dev/null || pwd)/<project>.uproject" -ExecCmds="Automation RunTests <project>.; Quit" -unattended -nullrhi -stdout -FullStdOutLogOutput` |
| Unreal | `smoke` | `UnrealEditor-Cmd.exe <project>.uproject -game -nullrhi -unattended -ExecCmds="Quit"` | `"<UE root>/Engine/Binaries/Win64/UnrealEditor-Cmd.exe" "$(pwd -W 2>/dev/null || pwd)/<project>.uproject" -game -nullrhi -unattended -stdout -ExecCmds="Quit"` |
| Unreal | `run` | `UnrealEditor.exe <project>.uproject -game -windowed -ResX=1280 -ResY=720` | `"<UE root>/Engine/Binaries/Win64/UnrealEditor.exe" "$(pwd -W 2>/dev/null || pwd)/<project>.uproject" -game -windowed -ResX=1280 -ResY=720` |

Godot 还需要在 `addons/gdUnit4/` 下安装 gdUnit4。如果 `godot` 不在你的 `PATH` 上（Windows 和 macOS 上的默认情况），`/setup-engine` 现在会写入编辑器的完整路径：将其加双引号放在每个 Godot `commands.*` 值的开头，使该值成为单引号 YAML 标量，并将相同路径记录为 `engine.path` —
`build: '"C:/Program Files/Godot/Godot_v4.6.1-stable_win64.exe" --headless --export-debug "Windows Desktop"'`。
对于 Unity，`<Unity editor>` 是编辑器的完整路径，加引号 — 裸 `Unity` 可能解析为 Unity 的独立 CLI，它以退出码 2 拒绝 `-batchmode`，与测试失败相同的代码。带引号的路径需要单引号 YAML 值：
`test: '"C:/Program Files/Unity/Hub/Editor/<version>/Editor/Unity.exe" -batchmode …'`。

Unreal 行是 Windows 命令。在 Linux 上，`build` 是
`"<UE root>/Engine/Build/BatchFiles/RunUAT.sh" BuildCookRun … -platform=Linux -build -cook`，
`test`、`run` 和 `smoke` 使用 `"<UE root>/Engine/Binaries/Linux/UnrealEditor"` 及相同参数。在 macOS 上只保留 `build`（`RunUAT.sh … -platform=Mac`），并自行设置其他三个：Epic 没有记录 `UnrealEditor.app` 内的命令行编辑器。`/setup-engine` 的 Unreal 部分有确切的行。

对于 Unreal，`<UE root>` 是引擎文件夹（`engine.path`）— `PATH` 上没有编辑器二进制文件 — 并且项目路径必须是绝对路径：UE 5.7 找不到相对路径的 `<project>.uproject`，并在运行任何内容之前退出 1。`$(pwd -W 2>/dev/null || pwd)` 在 Git Bash 中给出 `C:/…` 形式，即使设置了 `MSYS_NO_PATHCONV`。这些值包含双引号，因此它们也采用单引号 YAML 标量。

**`.github/workflows/tests.yml`（Godot）** — 如果 `/test-setup` 写出了它，将 `permissions:` 及 `contents: read` 和 `checks: write` 添加到 `test` 作业，正如随附模板现在所做的那样。gdUnit4 action 发布检查运行，而新仓库的令牌是只读的，因此没有它，即使每个测试都通过，作业也会失败。在测试步骤中，复制随附的 `uses:` 行（`godot-gdunit-labs/gdUnit4-action@v1`），将 `godot-version` 设置为 `godot --version` 打印的完整发布版本（例如 `4.6.1`；1.1.1 填写了 VERSION.md 的 `4.6`，那不是发布版本），并添加 `version: 'installed'`：没有它，action 会删除你在 `addons/` 下提交的 gdUnit4 并安装最新发布版本。如果你保护 `main`，要求 `Run GdUnit4 Tests` 作业的检查，而不是 `test-results`，后者即使测试失败也会通过。

**`.github/workflows/tests.yml`（Unreal）** — 如果 `/test-setup` 写出了它，在测试步骤之前添加随附 `/test-setup` 中的 `Build Editor Target` 步骤，在运行器上设置 `UE_ROOT`，并将 `-log` 替换为 `-stdout -FullStdOutLogOutput`，以便结果到达 CI 日志。1.1.1 模板运行 `Automation RunTests MyGame.`；将过滤器改为你项目的测试根目录（`<Project>.`，如 `commands.test` 中），否则没有测试匹配。全新检出没有编译的游戏模块，因此没有构建，编辑器会在运行测试之前退出。将 `runs-on: self-hosted` 改为 `runs-on: [self-hosted, windows]`：使用裸标签时，GitHub 可以将作业分配给仓库拥有的任何自托管运行器，包括没有 Unreal 的 Linux 运行器。将每个 `shell: bash` 改为 `shell: bash --noprofile --norc -eo pipefail "{0}"`：Windows 运行器将脚本路径不加引号地传递给 bash，因此当运行器的文件夹名称中有空格时，每个步骤都会失败。

**在 1.1.x 上编写的测试** — Unity 从未编译 `tests/` 下的测试：将它们移到 `Assets/Tests/EditMode/` 或 `Assets/Tests/PlayMode/`，每个都带有程序集定义（`/test-setup` 显示布局）。Unreal 从未构建 `Source/Tests/`：将测试移到 `Source/<Module>/Private/Tests/`，并将 `EAutomationTestFlags::GameFilter` 替换为 `EAutomationTestFlags::EditorContext | EAutomationTestFlags::ProductFilter`。

**导演代理的记忆** — `creative-director`、`producer` 和 `technical-director` 现在声明 `memory: project`，因此它们在此项目中读取和写入 `.claude/agent-memory/<agent>/`。它们之前保存的笔记在 `~/.claude/agent-memory/<agent>/` 中，不再被读取；将属于此项目的笔记复制过来。如果你编辑过那些代理文件，请在其 frontmatter 中将 `memory: user` 改为 `memory: project`。

**`production/session-state/active.md`** — 无需操作。第一次 `/dev-story` 或 `/story-done` 会在旧文件顶部添加 STATUS 和 CHECKPOINT 块，其余部分保持不变。

**`design/game-brief.md`** — 可选：添加 `**Reference game:**` 行（见模板）。

**Python 3** — 现在列为必需。如果你在没有它的情况下运行，每个设置都会静默地处于默认值；安装它，你的 `project.yaml` 就会生效。

**`modes.review_mode` / `production/review-mode.txt`** — 1.1.x 的 `/sprint-plan` 在第一次运行时将审查模式写入 `project.yaml` 和 `production/review-mode.txt`，这会永久地将其固定在 `modes.rigor` 之上。如果你没有自己选择该值，请移除两者，以便 `modes.rigor` 再次适用（`/settings` 显示每个值的来源）。

**`project.yaml`** — 可选地设置 `framework.version: 1.1.2`。此版本没有任何内容读取它。

---

## v1.1.0 → v1.1.1

**发布日期：** 2026-09-24
**提交范围：** `d056997..v1.1.1`
**关键主题：** 修复技能和代理在自动模式之外无法启动的问题（[#128](https://github.com/Donchitos/Claude-Code-Game-Studios/issues/128)）

### 变更内容

| 类别 | 变更 |
|----------|---------|
| **技能修复（66 个技能）** | 每个技能顶部的配置行现在是一条普通的 `bash` 命令，在该技能自己的 `allowed-tools` 中预批准。1.1.0 的行在自动模式之外会中止技能 |
| **助手** | `.claude/hooks/yaml-helper.sh` 可以直接作为 `bash yaml-helper.sh resolve_config …` 运行，并从自身位置找到项目根目录 |
| **文档** | `.claude/docs/config-resolution.md` 记录了所需形式及原因 |

没有设置、配置文件或代理更改。除了版本戳之外，你的 `project.yaml` 和 `project.local.yaml` 未被触及。

---

### 文件：可安全覆盖

**要覆盖的现有文件（无用户内容）：**
```
.claude/skills/*/SKILL.md                 ← all skills with a config line (66)
.claude/hooks/yaml-helper.sh              ← direct-execution entry point
.claude/docs/config-resolution.md         ← corrected "why this command" section
.claude/docs/director-gates.md            ← example line updated
```

---

### 文件：谨慎合并

**你自己编辑过的技能。** 如果你自定义了某个技能，保留你的版本并更改其中的两行 — 配置行和 `allowed-tools` 条目 — 改为以下形式，用你的技能文件夹名称替换 `<name>`：

```markdown
allowed-tools: …, Bash(bash "*/.claude/skills/<name>/../../hooks/yaml-helper.sh" resolve_config *)
```
```markdown
!`bash "${CLAUDE_SKILL_DIR}/../../hooks/yaml-helper.sh" resolve_config --keys <same keys as before>`
```

两部分都需要：没有授权的行仍然会中止。这同样适用于你自己编写的、复制了 1.1.0 行的任何技能。

**`project.yaml`** — 可选地设置 `framework.version: 1.1.1`。此版本没有任何内容读取它。

---

## v1.0 → v1.1

**发布日期：** 2026-09-23
**关键主题：** `project.yaml` 作为单一事实来源，模式系统（`modes.rigor` 位于 `workflow`/`docs.density`/`qa.level`/`story_granularity` 之前，加上 `review_mode` 和 `automation`），`/settings`，`project.local.yaml` 每位开发者的覆盖，迁移工具，令牌效率削减。

这是自模板的 `production/stage.txt` / `production/review-mode.txt` 时代以来最大的配置更改。阅读 [CHANGELOG.md](CHANGELOG.md#110--2026-09-23) 获取完整的新增列表 — 本节涵盖如何应对。

### 变更内容

完整列表见 [CHANGELOG.md](CHANGELOG.md#110--2026-09-23)。简而言之：`project.yaml` 取代 `production/stage.txt`、`production/review-mode.txt` 和 `.claude/docs/technical-preferences.md` 成为主要配置存储（三者仍然作为回退工作 — 没有任何内容被强制删除），新的 `modes` 块控制项目承载多少流程（`modes.rigor: minimal | standard | full`），新的 `/settings` 技能查看和编辑其中任何内容，包括被 gitignore 的 `project.local.yaml`，用于应因开发者而异的设置。

### 注意：你默认获得的流程级别已更改

`modes.rigor` 现在默认为 **`minimal`**，而不是 `standard`。如果你的 `project.yaml` 显式设置了 `modes.rigor`，对你来说没有任何变化，你可以跳过本节。

如果没有，升级是可见的：`rigor` 位于其前的六个旋钮中你从未设置的任何一个都会从 `standard` 行移到 `minimal` 行。实际上这意味着更少的必需 GDD 章节、更简洁的写作、更粗的故事、没有导演审查小组，以及 `qa.level` 从 `standard` 降到 `minimal`。你*确实*显式设置的旋钮不受影响。

**要保留旧行为，用一行固定它：**

```yaml
modes:
  rigor: standard
```

我们更改默认值是因为 `standard` 在达到可工作代码方面花费更多，却没有产生更好的结果，并且当新人接手项目时没有任何回报。大多数项目都在为没有回报的流程付费。如果你的项目是确实有回报的那种 — 多个交互系统，或需要别人实现的设计 — `standard` 和 `full` 只需一次 `/settings` 调用，`/help` 和 `/gate-check` 会在你的项目增长时建议提高它。

### 文件：可安全覆盖

**整体获取 `.claude/`。不要复制子集。** v1.1 在该目录下增加了约 73 个新文件 — `automation-modes.md`、`workflow-modes.md`、`config-resolution.md`、`effects-map.md`、28 个导演关卡、游戏简报模板、7 个指导模板、8 个脚本、6 个 gate-check 参考、10 个 `CONTRACT.md` 文件 — 并且技能在所有这些文件之间相互引用。部分复制会使技能指向你没有的文档，这会在你运行它们时失败，而不是在你复制时失败。这就是这里没有简短文件列表的原因。

```
.claude/          (the whole directory — new and changed files alike)
                  EXCEPT .claude/docs/technical-preferences.md — see the note below.
                  The template ships a placeholder copy of that file; overwriting
                  yours silently discards your Forbidden Patterns and Allowed
                  Libraries, which have no project.yaml equivalent. Back it up
                  before you copy and restore it afterwards.
README.md
CHANGELOG.md
UPGRADING.md
.gitignore        (adds project.local.yaml)
```

> **策略 A（git 合并）在这里自动保护你** — git 将该文件标记为冲突，因为你们都更改了它。手动复制策略则不会：递归复制会一声不响地覆盖它。

你在 `tests/` 下的自有测试和 `tools/` 下的任何工具都是你的；模板不会向两者中的任何一个提供任何内容，因此那里没有任何风险。

复制是增量的：*你*在 `.claude/` 下添加的文件会保留，因为没有任何内容被删除。只有模板也提供的文件会被替换。

所有 74 个 `SKILL.md` 文件在 v1.1 中更改，其中 66 个现在通过 `resolve_config` 解析配置。如果你没有手动编辑过任何技能文件，全部获取是安全的。

> **`.claude/` 下的两样东西属于你 — 复制前检查它们。**
>
> - `.claude/docs/technical-preferences.md` 仍然保存你的 Forbidden Patterns 和 Allowed Libraries，它们没有 `project.yaml` 等价物。保留你的副本；见下面的 [谨慎合并](#claudedocstechnical-preferencesmd)。
> - 你自定义的任何其他内容 — 代理定义和导演关卡是常见的。如果你的项目在 git 中，`git log --oneline -- .claude` 会列出你是否有任何自定义。在新版本之上重新应用你的编辑，而不是整体保留旧文件；新版本几乎肯定也在那里更改了。

（`project.yaml` 本身不会从模板复制 — `/start` 为新项目生成它，`.claude/scripts/migrate-v1-config.sh` 为现有项目从你的旧配置文件构建它。）

### 文件：谨慎合并

#### `project.yaml`（新增 — 这是你的数据，不是模板基础设施）

此文件在 v1.0 中不存在。如果你有包含 `production/stage.txt`、`production/review-mode.txt` 或已填写的 `.claude/docs/technical-preferences.md` 的现有项目，**不要手动编写 `project.yaml`** — 那些文件保存你项目的实际配置，手动迁移它们有转录错误的风险，而工具正是为避免这种错误而构建的。请改为遵循专门的[迁移指南](docs/migration-guide-v1.1.md)，它端到端地引导 `.claude/scripts/migrate-v1-config.sh`。

如果你从头开始（没有带真实值的旧文件），只需运行 `/start` — 它会为你写出完整的 `project.yaml`。

#### `.claude/docs/technical-preferences.md`

保留在原处。它的大部分内容（引擎、命名、性能预算、测试框架、专家）现在有 `project.yaml` 等价物，并首先从那里读取。两个部分 — Forbidden Patterns 和 Allowed Libraries — 没有 `project.yaml` 等价物，此文件永久是它们的家；`--finalize` 迁移从不删除它。

### 升级后

1. 如果你有现有项目（不是从头开始），阅读 [docs/migration-guide-v1.1.md](docs/migration-guide-v1.1.md) 并运行 `.claude/scripts/migrate-v1-config.sh --dry-run`，在提交之前查看迁移会做什么。
2. 一旦 `project.yaml` 存在，运行 `/settings` 查看你的有效配置 — 它显示值、来源，以及每个设置是否可在本地覆盖。
3. 如果你的项目不符合 `minimal` 默认值，考虑显式设置 `modes.rigor` — `/settings modes.rigor=standard` 保留 v1.0 的流程级别，`modes.rigor=full` 用于想要每个关卡的项目。迁移报告也会说明这一点。
4. 如果你自定义了任何技能，在依赖它之前对照新版本重新阅读 — 与框架其余部分以不同方式解析配置的技能会静默失败，通过采用默认分支而不是报错。

---

## v0.4.1

**发布日期：** 2026-04-02
**关键主题：** 艺术方向集成、资源规范流水线

### 变更内容

| 类别 | 变更 |
|----------|---------|
| **新技能** | `/art-bible` — 引导式逐节视觉标识编写（9 节）。每节强制生成 art-director Task。AD-ART-BIBLE 签核关卡。在 Technical Setup 阶段必需。 |
| **新技能** | `/asset-spec` — 逐资源视觉规范和 AI 生成提示生成器。读取艺术圣经 + GDD/关卡/角色文档。写入 `design/assets/specs/` 文件和 `design/assets/asset-manifest.md`。Full/lean/solo 模式。 |
| **新导演关卡（3 个）** | `AD-CONCEPT-VISUAL`（brainstorm 第 4 阶段）、`AD-ART-BIBLE`（艺术圣经签核）、`AD-PHASE-GATE`（gate-check 小组） |
| **`/brainstorm` 更新** | 将 `Task` 添加到 allowed-tools（之前缺失 — 阻止了所有导演生成）。art-director 现在在支柱锁定后与 creative-director 并行生成。Visual Identity Anchor 写入 game-concept.md。 |
| **`/gate-check` 更新** | art-director 添加为第 4 个并行导演（AD-PHASE-GATE）。视觉产物检查：Visual Identity Anchor（Concept 关卡）、艺术圣经（Technical Setup 关卡）、AD-ART-BIBLE 签核 + 角色视觉档案（Pre-Production 关卡）。 |
| **`/team-level` 更新** | art-director 添加到步骤 1 并行生成（布局之前的视觉方向）。level-designer 现在接收 art-director 目标作为显式约束。步骤 4 的 art-director 角色更正为仅 production-concepts。 |
| **`/team-narrative` 更新** | art-director 添加到第 2 阶段并行生成（角色视觉设计、环境叙事、电影基调）。 |
| **`/design-system` 更新** | 路由表扩展了 art-director + technical-artist，用于 Combat、UI、Dialogue、Animation/VFX、Character 类别。Visual/Audio 部分现在对 7 个系统类别是必需的（带有 art-director Task 生成）。 |
| **`workflow-catalog.yaml`** | `/art-bible` 添加到 Technical Setup（必需）。`/asset-spec` 添加到 Pre-Production（可选，可重复）。 |

### 文件：可安全覆盖

**要添加的新文件：**
```
.claude/skills/art-bible/SKILL.md
.claude/skills/asset-spec/SKILL.md
.claude/docs/director-gates.md
```

**要覆盖的现有文件（无用户内容）：**
```
.claude/skills/brainstorm/SKILL.md
.claude/skills/gate-check/SKILL.md
.claude/skills/team-level/SKILL.md
.claude/skills/team-narrative/SKILL.md
.claude/skills/design-system/SKILL.md
.claude/docs/workflow-catalog.yaml
README.md
UPGRADING.md
```

### 文件：谨慎合并

无 — 所有更改都是对无用户内容的基础设施文件的更改。

---

## v1.0.0-beta → v1.0

**发布日期：** 2026-05-13
**提交范围：** `49d1e45..HEAD`
**关键主题：** 新的 `/vertical-slice` 关卡、技能打磨和缺陷修复、贡献者文档

### 变更内容

| 类别 | 变更 |
|----------|---------|
| **新技能** | `/vertical-slice` — Pre-Production 关卡，在 Production 之前用生产质量的端到端构建验证完整游戏循环。与全面改造的 `/prototype`（紧接 `/brainstorm` 之后的概念验证）配对。 |
| **新流程** | `/map-systems` 中的实体清单步骤 — 预先呈现所有命名实体，以便更干净地进行下游 GDD 编写。 |
| **UX 打磨** | 为 7 个技能添加缺失的 `AskUserQuestion` 控件；全面的技能审计，检查一致性、提示和流程缺口；为所有 `team-*` 技能在 `argument-hints` 中暴露 `--review` 标志。 |
| **缺陷修复** | log-agent 钩子记录 "unknown" `agent_type`；`/architecture-decision` 和 `/story-done` 中缺少 `allowed-tools`；`rg --type gdscript` 无效（现在使用 `--glob *.gd`）；session-start 预览显示最旧状态而不是最新状态；`/architecture-decision` 中重复的 `## 0.` 标题和损坏的步骤编号。 |
| **项目文档** | 添加 `CONTRIBUTING.md`（框架贡献指南）和 `SECURITY.md`（协调披露政策）。 |
| **计数/引用** | 在 `WORKFLOW-GUIDE.md`、`README.md` 和代理名册之间同步代理/技能/钩子计数；修复过时的代理名称和技能模型层级字段。 |

---

### 文件：可安全覆盖

**要添加的新文件：**
```
.claude/skills/vertical-slice/SKILL.md
CONTRIBUTING.md
SECURITY.md
```

**要覆盖的现有文件（无用户内容）：**
- 提交范围内修改的 `.claude/skills/` 下的所有文件（技能审计 + AskUserQuestion 控件 + `--review` argument-hints）
- `.claude/hooks/log-agent.sh`（`agent_type` 日志修复）
- `README.md`、`docs/WORKFLOW-GUIDE.md`、`docs/skill-flow-diagrams.md`
- `UPGRADING.md`

---

### 文件：谨慎合并

无 — 所有更改都是对无用户内容的基础设施文件的更改。

---

## v0.4.x → v1.0

**发布日期：** 2026-03-29
**提交范围：** `6c041ac..HEAD`
**关键主题：** 导演关卡系统、关卡强度模式、Godot C# 专家

### 变更内容

| 类别 | 变更 |
|----------|---------|
| **新系统** | 导演关卡 — 在所有工作流技能之间共享的命名审查检查点。定义在 `.claude/docs/director-gates.md` |
| **新功能** | 关卡强度模式：`full`（所有导演关卡）、`lean`（仅阶段关卡）、`solo`（无导演）。在 `/start` 期间通过 `production/review-mode.txt` 全局设置，或在任何使用关卡的技能上用 `--review [mode]` 每次运行覆盖 |
| **新代理** | `godot-csharp-specialist` — Godot 4 项目中的 C# 代码质量 |
| **技能更新（13 个）** | 所有使用关卡的技能现在解析 `--review [full\|lean\|solo]` 并将其包含在 argument-hint 中：`brainstorm`、`map-systems`、`design-system`、`architecture-decision`、`create-architecture`、`create-epics`、`create-stories`、`sprint-plan`、`milestone-review`、`playtest-report`、`prototype`、`story-done`、`gate-check` |
| **`/start` 更新** | 添加第 3b 阶段 — 在入职期间设置审查模式，写入 `production/review-mode.txt` |
| **`/setup-engine` 更新** | Godot 的语言选择步骤（GDScript 与 C#） |
| **文档** | `director-gates.md` — 完整关卡目录；`WORKFLOW-GUIDE.md` — Director Review Modes 部分；`README.md` — 审查强度自定义 |

---

### 文件：可安全覆盖

**要添加的新文件：**
```
.claude/agents/godot-csharp-specialist.md
.claude/docs/director-gates.md
```

**要覆盖的现有文件（无用户内容）：**
```
.claude/skills/brainstorm/SKILL.md
.claude/skills/map-systems/SKILL.md
.claude/skills/design-system/SKILL.md
.claude/skills/architecture-decision/SKILL.md
.claude/skills/create-architecture/SKILL.md
.claude/skills/create-epics/SKILL.md
.claude/skills/create-stories/SKILL.md
.claude/skills/sprint-plan/SKILL.md
.claude/skills/milestone-review/SKILL.md
.claude/skills/playtest-report/SKILL.md
.claude/skills/prototype/SKILL.md
.claude/skills/story-done/SKILL.md
.claude/skills/gate-check/SKILL.md
.claude/skills/start/SKILL.md
.claude/skills/quick-design/SKILL.md
.claude/skills/setup-engine/SKILL.md
README.md
docs/WORKFLOW-GUIDE.md
UPGRADING.md
```

---

### 文件：谨慎合并

此版本中没有文件需要手动合并。所有更改都是对无用户内容的基础设施文件的更改。

---

### 新功能

#### 导演关卡系统

所有主要工作流技能现在引用 `.claude/docs/director-gates.md` 中定义的命名关卡检查点。关卡通过域前缀和名称标识（例如 `CD-CONCEPT`、`TD-ARCHITECTURE`、`LP-CODE-REVIEW`）。每个关卡定义要生成哪个导演、传递什么输入、裁决意味着什么，以及 lean/solo 模式如何影响它。

技能使用 `Task` 及关卡 ID 和文档化的输入生成关卡，而不是内联嵌入导演提示。这使技能主体保持干净，并使关卡行为在所有工作流阶段保持一致。

#### 关卡强度模式

三种模式让你控制获得多少导演审查：

- **`full`**（默认）— 每个审查检查点运行所有导演关卡
- **`lean`** — 跳过每个技能的导演审查；`/gate-check` 的阶段关卡仍然运行
- **`solo`** — 任何地方都没有导演关卡；`/gate-check` 只检查产物是否存在

在 `/start` 期间全局设置（写入 `production/review-mode.txt`）。在任何使用关卡的技能上用 `--review [mode]` 覆盖任何单次运行：

```
/design-system combat --review lean
/gate-check systems-design --review full
/brainstorm my-game-idea --review solo
```

---

### 升级后

1. 运行一次 `/start` 设置你偏好的审查模式 — 或手动创建 `production/review-mode.txt`，内容为 `full`、`lean` 或 `solo`。
2. 如果你在项目中途，查看 `.claude/docs/director-gates.md` 了解哪些关卡适用于你当前的阶段。
3. 运行 `/skill-test static all` 验证所有技能通过结构检查。

---

## v0.4.0 → v0.4.1

**发布日期：** 2026-03-26
**提交范围：** `04ed5d5..HEAD`
**关键主题：** 类型无关的代理、新技能、技能修复

### 变更内容

| 类别 | 变更 |
|----------|---------|
| **新技能（1 个）** | `/consistency-check` — 跨 GDD 实体一致性扫描器 |
| **技能修复（所有 team-*）** | 添加无参数守卫、正式的 `Verdict: COMPLETE / BLOCKED` 关键词、每步 AskUserQuestion 关卡、相邻区域依赖检查（team-level）、伦理执行（team-live-ops）、带阶段跳过的 NO-GO 路径（team-release） |
| **代理修复（4 个）** | game-designer、systems-designer、economy-designer、live-ops-designer 中的类型无关语言 — 移除 RPG 特定术语 |

---

### 文件：可安全覆盖

**要添加的新文件：**
```
.claude/skills/consistency-check/SKILL.md
```

**要覆盖的现有文件（无用户内容）：**
```
.claude/skills/team-combat/SKILL.md      ← no-arg guard, verdict keywords, gate improvements
.claude/skills/team-narrative/SKILL.md   ← no-arg guard, verdict keywords, gate improvements
.claude/skills/team-ui/SKILL.md          ← no-arg guard, verdict keywords, gate improvements
.claude/skills/team-release/SKILL.md     ← no-arg guard, verdict keywords, NO-GO path
.claude/skills/team-polish/SKILL.md      ← no-arg guard, verdict keywords, gate improvements
.claude/skills/team-audio/SKILL.md       ← no-arg guard, verdict keywords, gate improvements
.claude/skills/team-level/SKILL.md       ← no-arg guard, verdict keywords, adjacent area checks
.claude/skills/team-live-ops/SKILL.md    ← no-arg guard, verdict keywords, ethics enforcement
.claude/skills/team-qa/SKILL.md          ← no-arg guard, verdict keywords, gate improvements
.claude/skills/map-systems/SKILL.md      ← verdict keywords
.claude/skills/create-epics/SKILL.md     ← "May I write" protocol fix, verdict keywords
.claude/skills/create-stories/SKILL.md   ← verdict keywords
.claude/agents/game-designer.md          ← genre-agnostic language
.claude/agents/systems-designer.md       ← genre-agnostic language
.claude/agents/economy-designer.md       ← genre-agnostic language
.claude/agents/live-ops-designer.md      ← genre-agnostic language
```

---

### 文件：谨慎合并

此版本中没有文件需要手动合并。所有更改都是对无用户内容的基础设施文件的更改。

---

### 升级后

1. 运行 `/skill-test catalog` 验证所有技能都已索引。
2. 在任何技能编辑后运行 `/skill-test lint [skill-name]` 检查结构合规性。
3. 如果你自定义了任何 team-* 技能，查看更新版本 — 无参数守卫和 `Verdict:` 关键词现在对所有 team-* 技能都是必需的。

---

## v0.3.0 → v0.4.0

**发布日期：** 2026-03-21
**提交范围：** `b1cad29..HEAD`
**关键主题：** 完整 UX/UI 流水线、完整故事生命周期、棕地采用、全面的 QA/测试框架、流水线完整性、29 个新技能

### 变更内容

| 类别 | 变更 |
|----------|---------|
| **新技能（17 个）** | `/ux-design`、`/ux-review`、`/help`、`/quick-design`、`/review-all-gdds`、`/story-readiness`、`/story-done`、`/sprint-status`、`/adopt`、`/create-architecture`、`/create-control-manifest`、`/create-epics`、`/create-stories`、`/dev-story`、`/propagate-design-change`、`/content-audit`、`/architecture-review` |
| **新 QA 技能（12 个）** | `/qa-plan`、`/smoke-check`、`/soak-test`、`/regression-suite`、`/test-setup`、`/test-helpers`、`/test-evidence-review`、`/test-flakiness`、`/skill-test`、`/bug-triage`、`/team-live-ops`、`/team-qa` |
| **新钩子（4 个）** | `log-agent-stop.sh` — 代理审计追踪停止；`notify.sh` — Windows 吐司通知；`post-compact.sh` — 压缩后的会话恢复提醒；`validate-skill-change.sh` — 技能编辑后建议 `/skill-test` |
| **新模板（8 个）** | `ux-spec.md`、`hud-design.md`、`accessibility-requirements.md`、`interaction-pattern-library.md`、`player-journey.md`、`difficulty-curve.md`，以及 2 个采用计划模板 |
| **新基础设施** | `workflow-catalog.yaml`（7 阶段流水线，由 `/help` 读取）、`docs/architecture/tr-registry.yaml`（稳定的 TR-ID）、`production/sprint-status.yaml` 模式 |
| **技能更新** | `/gate-check` — 3 个关卡现在需要 UX 产物；Pre-Production 关卡需要垂直切片（HARD 关卡） |
| **技能更新** | `/sprint-plan` — 写入 `sprint-status.yaml`；`/sprint-status` 读取它 |
| **技能更新** | `/story-done` — 8 阶段完成审查，更新故事文件，呈现下一个就绪故事 |
| **技能更新** | `/design-review` — 移除架构缺口检查（阶段错误） |
| **技能更新** | `/team-ui` — 完整 UX 流水线（ux-design → ux-review → team 阶段） |
| **代理更新** | 14 个专家代理 — 添加 `memory: project` |
| **代理更新** | `prototyper` — `isolation: worktree`（在隔离的 git 分支中进行一次性工作） |
| **模型路由** | Haiku/Sonnet/Opus 层级分配记录在协调规则中；技能在 frontmatter 中声明其层级 |
| **目录 CLAUDE.md** | 搭建 `design/CLAUDE.md`、`src/CLAUDE.md`、`docs/CLAUDE.md` — 每个目录的路径范围指令 |
| **流水线完整性** | TR-ID 稳定性、清单版本控制、ADR 状态关卡、TR-ID 引用而非引用 |
| **GDD 模板** | 添加 `## Game Feel` 部分（输入响应性、动画目标、冲击时刻） |

---

### 文件：可安全覆盖

**要添加的新文件：**
```
.claude/skills/ux-design/SKILL.md
.claude/skills/ux-review/SKILL.md
.claude/skills/help/SKILL.md
.claude/skills/quick-design/SKILL.md
.claude/skills/review-all-gdds/SKILL.md
.claude/skills/story-readiness/SKILL.md
.claude/skills/story-done/SKILL.md
.claude/skills/sprint-status/SKILL.md
.claude/skills/adopt/SKILL.md
.claude/skills/create-architecture/SKILL.md
.claude/skills/create-control-manifest/SKILL.md
.claude/skills/create-epics/SKILL.md
.claude/skills/create-stories/SKILL.md
.claude/skills/dev-story/SKILL.md
.claude/skills/propagate-design-change/SKILL.md
.claude/skills/content-audit/SKILL.md
.claude/skills/architecture-review/SKILL.md
.claude/skills/qa-plan/SKILL.md
.claude/skills/smoke-check/SKILL.md
.claude/skills/soak-test/SKILL.md
.claude/skills/regression-suite/SKILL.md
.claude/skills/test-setup/SKILL.md
.claude/skills/test-helpers/SKILL.md
.claude/skills/test-evidence-review/SKILL.md
.claude/skills/test-flakiness/SKILL.md
.claude/skills/skill-test/SKILL.md
.claude/skills/bug-triage/SKILL.md
.claude/skills/team-live-ops/SKILL.md
.claude/skills/team-qa/SKILL.md
.claude/hooks/log-agent-stop.sh
.claude/hooks/notify.sh
.claude/hooks/post-compact.sh
.claude/hooks/validate-skill-change.sh
.claude/docs/workflow-catalog.yaml
.claude/docs/templates/ux-spec.md
.claude/docs/templates/hud-design.md
.claude/docs/templates/accessibility-requirements.md
.claude/docs/templates/interaction-pattern-library.md
.claude/docs/templates/player-journey.md
.claude/docs/templates/difficulty-curve.md
design/CLAUDE.md
src/CLAUDE.md
docs/CLAUDE.md
```

**要覆盖的现有文件（无用户内容）：**
```
.claude/skills/gate-check/SKILL.md
.claude/skills/sprint-plan/SKILL.md
.claude/skills/sprint-status/SKILL.md
.claude/skills/design-review/SKILL.md
.claude/skills/team-ui/SKILL.md
.claude/skills/story-readiness/SKILL.md
.claude/skills/story-done/SKILL.md
.claude/docs/templates/game-design-document.md    ← adds Game Feel section
README.md
docs/WORKFLOW-GUIDE.md
UPGRADING.md
```

**要覆盖的代理文件**（如果你没有向其中写入自定义提示）：
```
.claude/agents/prototyper.md         ← adds isolation: worktree
.claude/agents/art-director.md       ← adds memory: project
.claude/agents/audio-director.md     ← adds memory: project
.claude/agents/economy-designer.md   ← adds memory: project
.claude/agents/game-designer.md      ← adds memory: project
.claude/agents/gameplay-programmer.md ← adds memory: project
.claude/agents/lead-programmer.md    ← adds memory: project
.claude/agents/level-designer.md     ← adds memory: project
.claude/agents/narrative-director.md ← adds memory: project
.claude/agents/systems-designer.md   ← adds memory: project
.claude/agents/technical-artist.md   ← adds memory: project
.claude/agents/ui-programmer.md      ← adds memory: project
.claude/agents/ux-designer.md        ← adds memory: project
.claude/agents/world-builder.md      ← adds memory: project
```

---

### 文件：谨慎合并

#### `.claude/settings.json`

此版本注册了四个新钩子。如果你没有自定义 `settings.json`，覆盖是安全的。否则，手动添加以下钩子条目：

- `log-agent-stop.sh` — `SubagentStop` 事件（代理审计追踪停止）
- `notify.sh` — `Notification` 事件（Windows 吐司通知）
- `post-compact.sh` — `PostCompact` 事件（会话恢复提醒）
- `validate-skill-change.sh` — 过滤到 `.claude/skills/` 写入的 `PostToolUse` 事件

#### 自定义的代理文件

如果你向代理 `.md` 文件添加了项目特定知识，请进行差异比较，并在适当的地方手动将 `memory: project` 行添加到 YAML frontmatter。创意和技术导演代理有意保留 `memory: user` — 只有专家代理获得 `memory: project`。

---

### 新功能

#### 完整故事生命周期

故事现在有由两个技能强制执行的正式生命周期：

- **`/story-readiness`** — 在开发者接手之前验证故事已准备好实现。检查 Design（链接了 GDD 需求）、Architecture（ADR 已接受）、Scope（标准可测试）和 DoD（清单版本当前）。裁决：READY / NEEDS WORK / BLOCKED。
- **`/story-done`** — 实现后的 8 阶段完成审查。验证每个验收标准，检查 GDD/ADR 偏差，提示代码审查，将故事文件更新为 `Status: Complete`，并呈现下一个就绪故事。

流程：`/story-readiness` → 实现 → `/story-done` → 下一个故事

#### 完整 UX/UI 流水线

- **`/ux-design`** — 引导式逐节 UX 规范编写。三种模式：屏幕/流程、HUD 或交互模式库。读取 GDD UI 需求和玩家旅程。输出到 `design/ux/`。
- **`/ux-review`** — 对照 GDD 对齐、无障碍层级和模式库验证 UX 规范。裁决：APPROVED / NEEDS REVISION / MAJOR REVISION。
- **`/team-ui`** 更新：第 1 阶段现在在视觉设计开始之前运行 `/ux-design` + `/ux-review` 作为硬关卡。

#### 棕地采用

**`/adopt`** 将现有项目接入模板格式。审计 GDD、ADR、故事、systems-index 和基础设施的内部结构。分类缺口（BLOCKING/HIGH/MEDIUM/LOW）。构建有序的迁移计划。从不重新生成现有产物 — 只填补缺口。

参数模式：`full | gdds | adrs | stories | infra`

另外：`/design-system retrofit [path]` 和 `/architecture-decision retrofit [path]` 检测现有文件并只添加缺失的章节。

#### 冲刺跟踪 YAML

`production/sprint-status.yaml` 现在是权威的故事跟踪格式：
- 由 `/sprint-plan`（初始化所有故事）和 `/story-done`（将状态设置为 `done`）写入
- 由 `/sprint-status`（快速快照）和 `/help`（生产阶段中的逐故事状态）读取
- 状态值：`backlog | ready-for-dev | in-progress | review | done | blocked`
- 如果文件不存在，优雅地回退到 markdown 扫描

#### `/help` — 上下文感知的下一步

`/help` 读取你当前的阶段和进行中的工作，检查哪些产物已完成，并准确告诉你下一步做什么 — 一个主要的必需步骤，加上可选的机会。区别于 `/start`（仅首次）和 `/project-stage-detect`（完整审计）。

#### 全面的 QA 和测试框架

九个新 QA/测试技能覆盖完整测试生命周期：

- **`/test-setup`** — 为你的引擎搭建测试框架和 CI/CD 流水线
- **`/test-helpers`** — 生成引擎特定的测试助手库（GDUnit4、NUnit 等）
- **`/qa-plan`** — 为冲刺或功能生成 QA 测试计划，按测试类型分类故事
- **`/smoke-check`** — 在 QA 交接前运行关键路径冒烟测试关卡
- **`/soak-test`** — 为延长游戏会话生成浸泡测试协议（稳定性、内存泄漏）
- **`/regression-suite`** — 将测试覆盖映射到 GDD 关键路径，识别缺少回归测试的已修复缺陷
- **`/test-evidence-review`** — 测试文件和手动证据文档的质量审查
- **`/test-flakiness`** — 通过读取 CI 运行日志检测非确定性测试
- **`/skill-test`** — 验证技能文件的结构合规性和行为正确性（三种模式：lint、spec、catalog）

另外新增：**`/bug-triage`** 重新评估所有未关闭缺陷的优先级、严重性和归属。

#### 技能验证器（`/skill-test`）

`/skill-test` 是用于验证 harness 本身的元技能。在编辑任何技能文件后运行它。三种模式：
- `lint` — 验证 YAML frontmatter 和必需字段
- `spec [skill-name]` — 针对特定技能运行行为规范测试
- `catalog` — 检查 `.claude/skills/` 中的所有技能是否在目录中索引

新的 `validate-skill-change.sh` 钩子在技能文件被修改时自动提醒你运行 `/skill-test`。

#### Team Live-Ops 和 Team QA 编排

- **`/team-live-ops`** — 协调 live-ops-designer + economy-designer + community-manager + analytics-engineer 进行发布后内容规划（季节性活动、战斗通行证、留存）
- **`/team-qa`** — 编排 qa-lead + qa-tester + gameplay-programmer + producer 完成完整 QA 周期：策略、执行、覆盖和签核

#### 模型层级路由

技能现在根据任务复杂度明确分配到 Haiku、Sonnet 或 Opus 层级。只读状态检查使用 Haiku；复杂的多文档综合使用 Opus；其他一切默认为 Sonnet。层级分配记录在 `.claude/docs/coordination-rules.md` 中。

#### 目录 CLAUDE.md 文件

三个新的目录范围 CLAUDE.md 文件（`design/`、`src/`、`docs/`）为在这些目录中工作的代理提供路径特定指令。当 Claude Code 读取该目录中的文件时，这些文件会自动加载。

---

### 升级后

1. **验证新钩子**已在 `.claude/settings.json` 中注册 — 检查全部四个：`log-agent-stop.sh`、`notify.sh`、`post-compact.sh`、`validate-skill-change.sh`。

2. **测试审计追踪**，生成任何子代理 — 开始和停止事件都应出现在 `production/session-logs/` 中。

3. **生成 sprint-status.yaml**，如果你处于活跃生产阶段：
   ```
   /sprint-plan status
   ```

4. **运行 `/adopt`**，如果你有早于此模板版本的现有 GDD 或 ADR — 它会识别需要添加哪些章节，而不覆盖你的内容。

5. **验证你的技能**，在任何技能编辑后用 `/skill-test` — 新的 `validate-skill-change.sh` 钩子会自动提醒你这样做。

---

## v0.2.0 → v0.3.0

**发布日期：** 2026-03-09
**提交范围：** `e289ce9..HEAD`
**关键主题：** `/design-system` GDD 编写、`/map-systems` 重命名、自定义状态行

### 破坏性变更

#### `/design-systems` 重命名为 `/map-systems`

`/design-systems` 技能被重命名为 `/map-systems` 以更清晰（分解 = *映射*，而不是*设计*）。

**需要采取的行动：** 更新任何调用 `/design-systems` 的文档、笔记或脚本。新的调用是 `/map-systems`。

### 变更内容

| 类别 | 变更 |
|----------|---------|
| **新技能** | `/design-system`（引导式 GDD 编写，逐节） |
| **重命名的技能** | `/design-systems` → `/map-systems`（破坏性重命名） |
| **新文件** | `.claude/statusline.sh`、`.claude/settings.json` 状态行配置 |
| **技能更新** | `/gate-check` — 在 PASS 时写入 `production/stage.txt`，新的阶段定义 |
| **技能更新** | `brainstorm`、`start`、`design-review`、`project-stage-detect`、`setup-engine` — 交叉引用修复 |
| **缺陷修复** | `log-agent.sh`、`validate-commit.sh` — 钩子执行修复 |
| **文档** | 添加 `UPGRADING.md`，更新 `README.md`，更新 `WORKFLOW-GUIDE.md` |

---

### 文件：可安全覆盖

**要添加的新文件：**
```
.claude/skills/design-system/SKILL.md
.claude/statusline.sh
```

**要覆盖的现有文件（无用户内容）：**
```
.claude/skills/map-systems/SKILL.md      ← was design-systems/SKILL.md
.claude/skills/gate-check/SKILL.md
.claude/skills/brainstorm/SKILL.md
.claude/skills/start/SKILL.md
.claude/skills/design-review/SKILL.md
.claude/skills/project-stage-detect/SKILL.md
.claude/skills/setup-engine/SKILL.md
.claude/hooks/log-agent.sh
.claude/hooks/validate-commit.sh
README.md
docs/WORKFLOW-GUIDE.md
UPGRADING.md
```

**删除（被重命名替换）：**
```
.claude/skills/design-systems/   ← entire directory; replaced by map-systems/
```

---

### 文件：谨慎合并

#### `.claude/settings.json`

新版本添加了一个指向 `.claude/statusline.sh` 的 `statusLine` 配置块。如果你没有自定义 `settings.json`，覆盖是安全的。否则，手动添加此块：

```json
"statusLine": {
  "script": ".claude/statusline.sh"
}
```

---

### 新功能

#### 自定义状态行

`.claude/statusline.sh` 在终端状态行中显示 7 阶段生产流水线面包屑：

```
ctx: 42% | claude-sonnet-5 | Systems Design
```

在 Production/Polish/Release 阶段，如果存在 `<!-- STATUS -->` 块，它还会显示 `production/session-state/active.md` 中的活动 Epic/Feature/Task：

```
ctx: 42% | claude-sonnet-5 | Production | Combat System > Melee Combat > Hitboxes
```

当前阶段从项目产物自动检测，或可以通过将阶段名称写入 `production/stage.txt` 来固定。

#### `/gate-check` 阶段推进

当确认关卡 PASS 裁决时，`/gate-check` 现在将新阶段名称写入 `production/stage.txt`。这会立即更新所有未来会话的状态行，无需手动编辑文件。

---

### 升级后

1. **删除旧技能目录：**
   ```bash
   rm -rf .claude/skills/design-systems/
   ```

2. **测试状态行**，启动 Claude Code 会话 — 你应该在终端页脚看到阶段面包屑。

3. **验证钩子执行**仍然有效：
   ```bash
   bash .claude/hooks/log-agent.sh '{}' '{}'
   bash .claude/hooks/validate-commit.sh '{}' '{}'
   ```

---

## v0.1.0 → v0.2.0

**发布日期：** 2026-02-21
**提交范围：** `ad540fe..e289ce9`
**关键主题：** 上下文弹性、AskUserQuestion 集成、`/map-systems` 技能

### 变更内容

| 类别 | 变更 |
|----------|---------|
| **新技能** | `/start`（入职）、`/map-systems`（系统分解）、`/design-system`（引导式 GDD 编写） |
| **新钩子** | `session-start.sh`（恢复）、`detect-gaps.sh`（缺口检测） |
| **新模板** | `systems-index.md`、3 个协作协议模板 |
| **上下文管理** | 重大重写 — 添加基于文件的状态策略 |
| **代理更新** | 14 个设计/创意代理 — AskUserQuestion 集成 |
| **技能更新** | 所有 7 个 `team-*` 技能 + `brainstorm` — 阶段转换时的 AskUserQuestion |
| **CLAUDE.md** | 从约 159 行精简到约 60 行；5 个文档导入而不是 10 个 |
| **钩子更新** | 所有 8 个钩子 — Windows 兼容性修复、新功能 |
| **移除的文档** | `docs/IMPROVEMENTS-PROPOSAL.md`、`docs/MULTI-STAGE-DOCUMENT-WORKFLOW.md` |

---

### 文件：可安全覆盖

这些是纯基础设施 — 你没有自定义它们。直接复制新版本，对你的项目内容没有风险。

**要添加的新文件：**
```
.claude/skills/start/SKILL.md
.claude/skills/map-systems/SKILL.md
.claude/skills/design-system/SKILL.md
.claude/docs/templates/systems-index.md
.claude/hooks/detect-gaps.sh
.claude/hooks/session-start.sh
production/session-state/.gitkeep
docs/examples/README.md
.github/ISSUE_TEMPLATE/bug_report.md
.github/ISSUE_TEMPLATE/feature_request.md
.github/PULL_REQUEST_TEMPLATE.md
```

**要覆盖的现有文件（无用户内容）：**
```
.claude/skills/brainstorm/SKILL.md
.claude/skills/design-review/SKILL.md
.claude/skills/gate-check/SKILL.md
.claude/skills/project-stage-detect/SKILL.md
.claude/skills/setup-engine/SKILL.md
.claude/skills/team-audio/SKILL.md
.claude/skills/team-combat/SKILL.md
.claude/skills/team-level/SKILL.md
.claude/skills/team-narrative/SKILL.md
.claude/skills/team-polish/SKILL.md
.claude/skills/team-release/SKILL.md
.claude/skills/team-ui/SKILL.md
.claude/hooks/log-agent.sh
.claude/hooks/pre-compact.sh
.claude/hooks/session-stop.sh
.claude/hooks/validate-assets.sh
.claude/hooks/validate-commit.sh
.claude/hooks/validate-push.sh
.claude/rules/design-docs.md
.claude/docs/hooks-reference.md
.claude/docs/skills-reference.md
.claude/docs/quick-start.md
.claude/docs/directory-structure.md
.claude/docs/context-management.md
docs/COLLABORATIVE-DESIGN-PRINCIPLE.md
docs/WORKFLOW-GUIDE.md
README.md
```

**要覆盖的代理文件**（如果你没有向其中写入自定义提示）：
```
.claude/agents/art-director.md
.claude/agents/audio-director.md
.claude/agents/creative-director.md
.claude/agents/economy-designer.md
.claude/agents/game-designer.md
.claude/agents/level-designer.md
.claude/agents/live-ops-designer.md
.claude/agents/narrative-director.md
.claude/agents/producer.md
.claude/agents/systems-designer.md
.claude/agents/technical-director.md
.claude/agents/ux-designer.md
.claude/agents/world-builder.md
.claude/agents/writer.md
```

如果你*确实*自定义了代理提示，请参见下面的 "谨慎合并"。

---

### 文件：谨慎合并

这些文件同时包含模板结构和你的项目特定内容。**不要**覆盖它们 — 手动合并更改。

#### `CLAUDE.md`

模板版本从约 159 行精简到约 60 行。关键结构变化：移除了 5 个文档导入，因为 Claude Code 无论如何都会自动加载它们（agent-roster、skills-reference、hooks-reference、rules-reference、review-workflow）。

**从你的版本中保留：**
- `## Technology Stack` 部分（你的引擎/语言选择）
- 你做的任何项目特定添加

**从新版本中采用：**
- 更精简的导入列表（如果存在，删除 5 个冗余的 `@` 导入）
- 更新的协作协议措辞

#### `.claude/docs/technical-preferences.md`

如果你运行了 `/setup-engine`，此文件包含你的引擎配置、命名约定和性能预算。保留全部。模板版本只是空占位符。

#### `.claude/docs/templates/game-concept.md`

轻微结构更新 — 添加了指向 `/map-systems` 的 `## Next Steps` 部分。如果你想要更新的指导，将该部分添加到你的副本，但不是必需的。

#### `.claude/settings.json`

检查新版本是否添加了你想要的任何权限规则。更改很小（模式更新）。如果你没有自定义 `settings.json`，覆盖是安全的。

#### 自定义的代理文件

如果你向任何代理 `.md` 文件添加了项目特定知识或自定义行为，请进行差异比较，并手动添加新的 AskUserQuestion 集成部分，而不是覆盖。每个代理中的更改是系统提示末尾的标准化协作协议块。

---

### 文件：删除

这些文件在 v0.2.0 中被移除。如果存在于你的仓库中，你可以安全地删除它们 — 它们被组织更好的替代品取代。

```
docs/IMPROVEMENTS-PROPOSAL.md      → superseded by WORKFLOW-GUIDE.md
docs/MULTI-STAGE-DOCUMENT-WORKFLOW.md → content merged into context-management.md
```

---

### 升级后

1. **运行 `/project-stage-detect`** 验证系统用新的检测逻辑正确读取你的项目。

2. **运行一次 `/start`**，如果你还没有使用过它 — 它现在能正确识别你的阶段，并跳过你已经完成的入职步骤。

3. **检查 `production/session-state/`** 存在且被 gitignore：
   ```bash
   ls production/session-state/
   cat .gitignore | grep session-state
   ```

4. **测试钩子执行** — 如果你在 Windows 上，验证新钩子在 Git Bash 中运行无错误：
   ```bash
   bash .claude/hooks/detect-gaps.sh '{}' '{}'
   bash .claude/hooks/session-start.sh '{}' '{}'
   ```

---

*每个未来版本都将在此文件中拥有自己的章节。*
