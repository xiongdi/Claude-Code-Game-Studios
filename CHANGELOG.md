# 更新日志

Claude Code Game Studios 的新变化，为使用它的人而写。

有关分步升级说明，请参阅 [UPGRADING.md](UPGRADING.md)；如果你有一个使用旧配置文件的现有项目，请参阅 [docs/migration-guide-v1.1.md](docs/migration-guide-v1.1.md)。

---

## [1.3.0] — 2026-11-09

**“给我做个游戏”是主路：`/prototype` 问几个问题，写一份一页纸的简报，据此构建一个浏览器游戏，对照简报检查它，并在交给你之前修复检查发现的问题。** 玩过之后，你通过提出要求来修改它；当你喜欢它时，把它成长为一个真正的 Web 项目，并一次一个功能地在其上构建。Web 是一种引擎，而代理、`team-*` 流水线和设计文档阶梯现在被称为工作室模式。这是一个次要版本。[UPGRADING.md](UPGRADING.md#v120--v130) 列出了新文件夹、`settings.json` 的变更以及三个重命名的技能规范。

**已展示的内容，以及尚未展示的内容。** 首次构建是经过测试的部分：在一次盲测对比中，根据 Claude Code Game Studios 的问题写出的简报在尝试过的全部三个游戏创意上都胜过手写的简报，而根据两种简报构建的全部六个游戏都是测试者愿意继续在其上构建的。成长过程在一个游戏上展示过：一个一次性游戏通过六个故事成长为一个测试者愿意继续构建的游戏。引擎路线以及在设计文档中深化一个系统已经构建，但尚未在类似这样的测试中展示。

### 给我做个游戏

**`/prototype` 问几个问题，写一份一页纸的简报，并构建一个你愿意在其上继续构建的首个可玩游戏。** 带着你的想法说“给我做个游戏”。它会根据类型挑选一轮问题（并显示通常的答案，所以“你来选”也行），并写出 `design/game-brief.md`，其中包含它的外观、第一分钟和挑战。你说“构建它”。游戏在你的会话中根据简报构建，作为 `prototypes/<name>/` 中的浏览器游戏，双击即可打开：不使用 emoji 美术，不复制其他游戏，保留你的原话，并且不会过于简单。在你拿到它之前会运行一个简短的脚本化检查。然后你通过提出要求来修改它，在你想要自己调参时添加一个调参面板，分享它，或把它成长为一个真正的项目。

- **问题。** 一轮最多约八个问题，来自该类型的问卷：塑造游戏的选择、它应该有什么感觉、它看起来如何、它有多难、目标，以及你想要游戏的一个切片还是对一个机制的快速测试（快速测试走 `/prototype --spike`）。一个模糊的想法（“一个赛车游戏”）会先得到两三个一句话的提案；“这些都不是”会得到新的提案，而你对旧提案所说的内容会保留为一条 Avoid 行。一个想法中的两个类型会逐系统组合，简报会说明每个系统由哪个类型主导。在线游玩、VR、手机或主机只会得到一行关于实际构建内容的平实说明。如果要求复制某个具名游戏，它会问一个问题（该类型的一个原创游戏，或那个游戏加上你自己的变化），并且绝不会构建复制品。
- **简报**（`.claude/docs/templates/game-brief.md`）有新的章节：In your words（完全按你输入的内容保留）、Look and references、First minute、Challenge、Your systems（你命名的每个系统，标记为在切片中、一个薄替身或稍后）、Keep、Avoid 和 Out of scope。它为你填写的每个字段都会标记为 guessed、inferred 或 provisional。由旧版本写出的简报仍然可用：它缺失的章节会被询问或补全。
- **你的参考。** 你放入项目根目录 `references/` 文件夹的图片、截图和声音，并在 `references/notes.md` 中为每个写一行（take、avoid 或 use），它们会塑造外观；你粘贴的图片会在“构建它”时保存到那里。没有该文件夹的项目保持不变。
- **构建**在你的会话中运行，没有额外的报告或测试。只有当你指定另一个工作量（“以中等工作量构建它”）时，构建代理才会运行它。每个调参值都进入 `config.js`，所以你可以用滑块调参。当被问及它已经构建了多久时，它会读取时钟而不是猜测。
- **在你拿到它之前会运行一个简短的检查。** 首次构建不写机器人玩家，也从不通过脚本调整难度：你的游玩就是检查。在无头浏览器中的几次脚本化按键显示游戏打开时没有错误并能响应，一张游玩截图会对照简报进行检查，四行检查它能否启动、是否保留你的原话，以及是否在不使用 emoji 的情况下绘制每个图形。太小、重叠或超出屏幕的文字以及冻结的屏幕会在一轮内修复；任何遗留问题都会列为仍然损坏。简报检查清单会根据截图和游戏代码，将简报的每一行标记为通过、缺失、损坏或未评估。交接卡片会显示所有这些内容、仍然损坏的部分、被猜测的部分以及真实工作量，并以“尚未由人游玩”结尾。
- **提交和打标签。** 首次构建会获得一次提交和标签 `one-shot/<name>`，这是之后每次更改都可以回到的点。
- **游玩后修改它。** 你要求的每次更改都会先对照简报的 Keep、Avoid 和 Out of scope 行进行检查。一个大的要求会一次性完成，只有当你要求时才会拆分成你可以在其间游玩的轮次。更改只做你所要求的：只有当你要求时才进行更大的重做。调参进入 `config.js`。在你接受之前，会运行一个轻量检查，而不是再次运行完整检查：几次脚本化按键游玩游戏一次，并截图更改所触及的内容（更改的文字或屏幕会在一个小窗口中再次截图）；平衡性更改由你的下一次游玩来检查。你接受的每次更改是一次提交，“iteration N: <what>”。“回到第 2 次迭代”或回到首次构建也是一个检查点。Keep 行可以固定一个值（`pins: <key> <value>`），检查会将其与 `config.js` 比较。游玩后讨厌它会提供对该游戏的修复、转向或终止选项。在新会话中表达的更改、喜爱或讨厌仍然会到达 `/prototype`。
- **太简单会得到一条新规则。** 游玩后说“太简单”或“每个部分都一样”，会在任何数字变动之前至少添加一条提高压力或提供新选择的规则（一个升级的威胁、一场追逐、一个新的危险或工具）。简报的 Out of scope 只列出你稍后可以做的事情（成长它、将其作为功能添加、游玩后修改它、需要服务器），而不是未测试的内容。
- **调参面板**在你要求调参时添加：`tune.js` 通过反引号键或地址中的 `?tune` 打开，`config.js` 中的每个值都有一个滑块。保存会复制一个短块；粘贴回 `/prototype` 后，它会由 `one-shot-tune.sh` 写入 `config.js`，并为每个值写一行手感日志。它适用于从你的计算机或 localhost 打开的页面。
- **分享它。** 当被要求分享或导出一个一次性游戏时，`/prototype` 会运行 `one-shot-share.sh`，它生成 `prototypes/<name>/dist/`，不包含调参面板和工作文件。`.claude/docs/share-link.md` 说明了如何将游戏放到隐藏的 itch.io 页面或 Web 链接上，而 `itch-zip.sh` 会为 itch.io 打包一个成长后游戏的构建，并对照 itch.io 的限制进行检查。
- **带入你自己的游戏。** `/prototype --from <path>`（或 `/start`，当它找到一个游戏时）会把你已有的浏览器游戏逐字节复制到 `prototypes/<name>/`，提交它，打上 `baseline/<name>` 标签，原样截图，并根据它显示的内容写出简报，这样它可以像一次性游戏一样被修改和成长。原始文件只被读取。`/reverse-document brief` 会根据任何游戏的代码写出简报，并将其已构建的功能标记为完成。

### 成长它

- **在 PROCEED 时，一次性游戏可以成长为一个 Web 项目**，位于项目根目录：Vite 和 TypeScript，其值放在数据文件中，一条规则处于测试之下，四个命令（`npm run dev`、`build`、`test`、`smoke`），以及一次同种子运行，证明它仍然以相同方式游玩。一个问题会询问继续迭代还是成长它。每一步都是自己的提交，结果打上 `grown/<name>` 标签；一次性游戏的文件夹只被复制，从不更改。它需要 Node.js，并从 npm 下载 Web 工具。
- **成长之后，每次一个功能。** 用你自己的话说明下一个功能：`/prototype` 构建它，运行冒烟脚本和同种子运行，并询问是否将其保留为一次提交。只有当你要求时，或在工作室模式下，才会有故事、史诗和关卡。
- **故事，当你要求时。** `/create-stories` 首先根据简报的 Your systems 列表构建骨架。当每个 Feature 都构建完成时，它会询问要添加什么，并在你同意后将其添加到简报中，而不是不写任何故事。`/dev-story` 在每个故事之后运行同种子运行和游戏自己的冒烟脚本，并在故事可以关闭之前显示任何变化。`/story-done` 列出 AI 在设计之外做出的决定供你保留或更改，勾选简报中故事的 Features 行，设置其在 `EPIC.md` 中的行，并询问是否提交故事自己的文件。当下一个故事深化一个没有设计文档的系统时，`/next-step` 首先指定 `/design-system`；当一个成长后的游戏通过约九个故事或 Feature 时，它会作为建议指定一次工作室模式。
- **`/cut`，一个新技能，** 根据简报和已构建的内容提出削减和一份打磨清单以完成游戏，由你挑选每个削减。一个用于销售、抢先体验或发行商的游戏还会得到一个目标日期和功能冻结。它的辅助脚本是 `cut-read.sh` 和 `cut-apply.sh`。

### 新增

- **类型问卷。** `.claude/genres/` 保存 `/prototype` 询问和构建所依据的内容：`chipsets.yaml` 以及 `chipsets/` 中 69 个类型各自的问卷，每个都包含塑造游戏的选择、其手感行、其卡片默认值以及稍后出现的内容。`mashups.md` 说明两个类型如何组合，`art-direction.md` 说明外观如何被书写和提供，`online-and-devices.md` 说明为在线、VR、手机或主机请求构建什么，而 `sources.md` 列出了问卷引用的公开来源。没有用户内容：该文件夹属于框架。
- **Web 是一种引擎。** `engine.name: Web` 是一个值，每个根据引擎切换的地方都读取一张表 `.claude/engines/engines.tsv`（每个引擎的代码、测试和资源文件夹以及默认命令），在 `.claude/engines/README.md` 中有说明。`/setup-engine` 会首先向未指定引擎的新项目提供 Web，并问一个问题，即起始模板：什么都不加、three.js、Phaser 或 PixiJS。现有的 Web 项目按原样记录，不更改其任何文件。Web 脚手架有构建、单文件构建、Vitest 和 Playwright 命令，`docs/engine-reference/web/` 有固定版本、工具链变更以及 three.js、Phaser 4 和 PixiJS 8 的页面。现有项目保留其引擎。
- **`engine.code_root` 和 `engine.test_root`**（可选，仅 `project.yaml`）在项目的代码和测试文件夹不是引擎的常规文件夹时命名它们；`.` 是项目根目录，用于扁平的 Web 游戏。一个无法使用的值会使每个代码检查报告 NOT ASSESSED 并给出原因（在会话开始时、在提交检查的 SKIPPED 行中、在 `project-state.sh` 的 `invalid` 行中，以及作为 `code-markers.sh` 退出码 3），并且绝不会回退到引擎的文件夹。
- **`project.goal`**：jam、learn、hobby、portfolio、sell、early_access、publisher、mobile 或 other。`/start` 根据你所说的内容猜测它，在其卡片上显示它，并且只在“保存它们”时写入；`config-set.sh` 拒绝其他值。一次性游戏卡片会显示它，`/cut` 会读取它。没有它的项目保持不变。
- **只读框架脚本在整个会话中无需询问即可运行。** Claude Code 只在启动技能的回合中应用技能的 `allowed-tools`，所以技能自己的脚本在其第一个问题之后会再次被询问。`settings.json` 添加了 28 条允许规则：只读取和打印的脚本和子命令（`Bash(bash .claude/scripts/<name>.sh *)`）以及 `yaml-helper.sh` 的七个读取函数。写入或运行你的代码的脚本保留其技能自己的授权，而拒绝列表保持不变。
- **`.claude/scripts/` 中的 19 个新辅助脚本**：一次性游戏的（`one-shot-new.sh`、`one-shot-check.sh`、带 `one-shot-driver.js` 的 `one-shot-run.sh`、`one-shot-tune.sh`、`one-shot-share.sh`、`one-shot-grow.sh`、`page-shot.sh`、`references-save.sh`、`vendor-three.sh`）、入口的（`door-in.sh`、`game-read.sh`）、Web 引擎的（`web-detect.sh`、`web-scaffold.sh`、`engine-row.awk`、`json-flat.awk`）、`/cut` 的两个以及 `itch-zip.sh`。每个都打印观察结果，而不是裁决，并且其中每个 shell 脚本都有 `--help`。它们只需要 bash 和 awk，除了：截图和游玩运行需要 Chrome、Edge 或 Chromium（没有的话，检查会说未评估），`one-shot-driver.js` 在该浏览器中运行，`vendor-three.sh` 和成长需要 Node.js 和 npm，而 `itch-zip.sh` 需要 `zip` 或 Python。`references-save.sh` 读取 Claude Code 的会话日志，所以在其他地方它会报告未评估，卡片会要求提供该文件。
- **一次性游戏的起始模板**，`.claude/docs/templates/one-shot-lean/`（`index.html` 和 `config.js`，旁边是调参面板的 `tune.js`，只有当你要求调参时才复制进来）。

### 变更

- **`/start` 和 `/next-step` 以制作游戏、游玩后修改它和成长它为首要内容；** 代理、`team-*` 流水线和设计文档阶梯被呈现为工作室模式，并说明何时适合。 “给我做个游戏”是 `/start` 的第一个答案，其想法路线可以在那里直接构建游戏。一个有设计文档但没有可玩内容的项目会首先被提供一个根据其概念文档构建的可玩版本，而在未设置引擎时，`/prototype` 排在 `/setup-engine` 之前。`/brainstorm` 将选定的概念直接交给 `/prototype`。`/start` 的卡片增加了一个“修改某些东西”的答案。
- **设置了引擎的 `/prototype`** 在其路径问题中将浏览器草图作为一个选项提供，但不推荐；引擎和纸面原型在其他方面与之前相同。在设置引擎之前制作的一次性游戏绝不会被提供迁移到引擎的选项。
- **三个技能重命名：** `/help` 是 `/next-step`，`/settings` 是 `/project-settings`，`/changelog` 是 `/write-changelog`，因为旧名称与其他 AI 工具为自己保留的命令冲突。旧名称仍然有效：每个都会说一次新名称，并以自己的模型和授权运行新技能。`release-manager` 现在预加载 `write-changelog`。命名旧技能的 `skillOverrides` 条目或权限规则需要新名称。
- **四个技能自己完成其专家的工作。** `/design-system` 在对话中根据每个专家的视角（`references/lens-*.md`）起草每个章节，而不是启动八个代理；`/art-bible` 做同样的事，除了第 1-4 节和第 9 节，它们仍然交给 `art-director`，其在那里的草稿得分更高；`/architecture-review` 自己采取引擎专家的视角；`/code-review` 保留一个引擎辅助脚本并自己检查可测试性。它们的模式、标题和裁决词保持不变，代理文件保留。
- **`settings.json` 中的每个钩子命令都有新形式，** 所以没有 Git Bash 的 Windows 机器会跳过钩子，而不是拒绝每次 Read、Write、Edit 和 shell 调用：会话开始会打印一条警告，提示安装 Git for Windows，而读取、写入和提交检查在那之前是关闭的。在 bash 上，钩子完全像以前一样运行。会话开始的超时是 20 秒（原为 10）。提交、推送、资源和技能更改钩子在不是它们的调用上会更早离开。
- **`CLAUDE.md` 在设置引擎之前不导入任何引擎参考。** `/setup-engine`、成长的记录步骤和 `/project-settings engine.name` 写入导入行，而会话开始在设置了引擎但没有导入任何内容时发出警告。
- **`notify.sh`** 在启动 PowerShell 之前打印其行，并将其分离。
- **`model-tiers.md`** 命名了这些固定项今天解析到的模型：Sonnet 5.5 和 Haiku 5.5。
- **代理和技能中的措辞，** 行为没有变化：规则说明其理由而不是大喊，技能命名自己的参考文件，以便每个只在需要时加载，以及 1.3.0 触及的技能中使用平实的词语。

### 修复

- **轮换会话状态不再可能丢失其笔记。** 当带日期的日志文件无法写入时（其位置是一个文件夹，或 `production/session-logs/` 的位置是一个文件），`rotate-session-state.sh` 仍然替换了 `active.md`，而叙述的唯一副本就消失了。现在日志会写入一个临时文件，经过检查，并在 `active.md` 更改之前移动到位置；否则脚本会停止并说明 `active.md` 未更改（#158，由 @rudycelekli 报告——感谢报告）。
- **`git commit -m "message" -a` 在没有 Python 的机器上会被检查。** 提交检查漏掉了引号消息之后的 `-a` 或 `--all`，所以每个更改的数据文件都未经检查地进入。它现在能找到它们，并且仍然忽略消息内部或后续命令中的 `-a`（#155，由 @rudycelekli 报告——感谢报告）。
- **Godot 参考说 Vulkan 是 Windows 的默认值，而 Compositor 是一种资源。** 它说 Direct3D 12 在 4.6 中成为默认值，并告诉代理将 Compositor 添加为子节点；Compositor 被分配给 WorldEnvironment 或 Camera3D 的 `compositor` 属性，渲染示例现在就是这样做的（#143，由 @mamonbleau 报告——感谢报告）。
- **五个就地更改文件的技能在 `allowed-tools` 中列出 `Edit`：** `/team-qa`、`/review-all-gdds`、`/write-changelog`、`/localize` 和 `/skill-test` 只授予了 Write，所以该步骤会停在权限提示上，或变成整个文件的重写（#156，由 @rudycelekli 报告——感谢报告）。
- **在未设置引擎的项目上运行 `/create-stories`** 会在故事的 Engine 字段中写入 Godot 4.7。它现在会说未设置引擎并指向 `/setup-engine`，并将未设置的代码或测试文件夹写为未设置。
- **`/create-stories` 在该级别对 Logic 或 Integration 故事说“Test: waived at qa.level minimal”，** 与 `/dev-story` 一样，而不是“Test required”。
- **下一个故事命令会打印出来供你输入。** `/create-stories` 和 `/story-done` 将“开始实现：/dev-story”作为一个选项提供，而这只能以“你必须输入它”结束。
- **`/dev-story` 的程序员简报将新的游戏玩法值发送到数据文件，** 而不是代码中的字面量。
- **在成长后的游戏上，`/story-done` 会计算运行截图清楚显示的内容，** 而你尚未游玩的行为检查可以等待：“我会在游玩时检查它”会将其标记为 DEFERRED 以供游玩测试，而不是阻止裁决。

---

## [1.2.0] — 2026-10-19

**故事技能围绕共享辅助脚本重建，读取守卫阻止对大型设计文档的整文件读取，引擎参考移至 Godot 4.7 和 Unreal Engine 5.8，并且不再有技能预先批准每个 shell 命令。** 这是一个次要版本。[UPGRADING.md](UPGRADING.md#v113--v120) 列出了 `settings.json` 的合并、新文件以及重命名的 `studio-tests/` 文件夹。

### 新增

- **会话开始会说明有新版本发布，** 一行包含发布页面以及如何停止通知；不会下载或更改任何内容。该钩子只读取项目外部的每用户缓存。一个后台任务通过最多每天一次向 GitHub 询问最新版本来刷新它，所以会话开始从不等待，也不会发送任何关于你项目的内容。用 `/settings --local updates.check=false` 关闭它，或在 `project.yaml` 中用 `updates.check: false` 为团队关闭；当设置了 `CI` 时它总是关闭的。
- **大型设计文档的读取守卫。** 新的 `validate-read.sh` 钩子拒绝对 `design/`、`docs/architecture/` 或 `production/session-state/` 下超过 40 KB 的文档进行整文件读取，并以带行号的标题作答，以便重试时读取一个章节；范围读取总是通过。协调规则 6 和大多数读取 GDD、ADR 或美术圣经的技能现在按章节读取。`features.read_guard: off`（或 `false`）关闭它，`features.read_guard_kb` 设置大小（#136、#140，由 @mamonbleau 建议）。
- **证据知道其代码何时更改。** `/dev-story` 在故事保留的截图旁边写入 `stamp.txt`，记录它们证明的文件。`/story-done` 和 `/test-evidence-review` 会指出其中每个自那以后更改的文件（“重新截图它”），或对较旧的证据说“没有戳记”。它们报告它，从不因此阻止（#135，由 @jiangshoujie 提出）。
- **故事列出它们的文件。** 新的故事模板 `.claude/docs/templates/story.md` 有一个 `## Files` 章节：`/create-stories` 列出计划中的文件，`/dev-story` 用它更改的文件替换它们，而 `/story-done` 对照该列表检查范围。它的范围检查过去会寻找一个没有故事拥有的列表，所以它无法运行。
- **辅助脚本回答技能过去手工计算的内容。** `.claude/scripts/` 中的新脚本读取故事事实、ADR 状态、一个 Markdown 章节直到下一个标题、项目的阶段、会话检查点和配置写入。重建的技能和 `/settings` 使用它们，所以同一个问题每次得到相同的答案，而长章节绝不会被固定大小的 grep 截断。还有更多随它们一起提供供你运行：缺陷计数、代码标记、冲刺算术、技术债务分数、不稳定测试率、资源检查、内容计数、测试运行和测试脚手架。每个都打印观察结果，而不是裁决，并且有 `--help`。除了需要 Python 3 的 `agent-check.sh` 和 `compat-inventory.sh` 之外，它们只需要 bash 和 awk。`resolve_config` 还为技能作者回答另外六个问题（`gate_level`、`engine_values`、`specialists`、`review_gate`、`input_methods`、`perf_budgets`）。
- **注册表检查。** `registry.sh` 列出、查找和验证三个注册表，并将下一个 ID 作为有史以来使用的最高值加一发放，所以退役的 ID 绝不会被重用。它读取 1.1.3 的 `/architecture-decision` 写出的未加引号的 `status: superseded_by:` 行，并指出每个需要加引号的行。新的 `validate-registry.sh` 钩子在对实体或 TR-ID 注册表的写入会删除或重新编号条目，或设置标题未列出的状态时发出警告，而写入注册表的技能之后会验证它。
- **发出警告但从不阻止的写入规则。** `validate-write.sh` 标记会替换技能从不覆盖的文件（现有的 `EPIC.md`、`project.godot`、引擎参考文档）、设置其列表之外的配置值、越过原型边界或破坏本地化冻结的写入。`validate-agent-artifact.sh` 会在子代理停止而没有写入其简报命名的文件时告诉你。
- **`/sprint-plan` 检查冲刺目标能否被展示。** 它列出展示目标所需的内容（它运行的场景、启动它的设置、被选中的故事命名但无人构建的任何内容），并在新的 Goal Prerequisites 章节和 Risks 中报告任何缺口，而不阻止（基于 #76 中 @FreedomPortal 的一个想法）。
- **引擎场景和资源文件的规则，** 糟糕的手工编辑可能损坏它们。新的路径范围 `.claude/rules/scene-files.md` 涵盖 `.tscn`、`.tres`、`.unity`、`.prefab` 和 `Assets/**/*.asset`：尽可能使用编辑器，绝不发明 Godot `uid://`，在编辑器可达时绝不手工编辑 Unity YAML。`settings.json` 拒绝 `Edit(**/*.uasset)` 和 `Edit(**/*.umap)`，这也涵盖写入。
- **代理绝不向上游提交。** 协调规则 7：没有代理会在引擎、插件或供应商仓库中提交、开启或评论 issue 或 pull request，即使被要求。它会写一份草稿供你提交，而 `/bug-report` 说明它只起草。
- **`/skill-test static` 检查代理和仅 Claude Code 的功能**：描述过于接近以至于会选错代理、被要求询问用户的代理、Claude Code 忽略的设置，以及技能、代理、钩子或设置依赖仅 Claude Code 提供的内容的每个地方。这些从不改变裁决。`/skill-test` 和 `/skill-improve` 现在说明通过证明了什么：它们读取文件，从不运行技能。
- **`.claude/docs/templates/` 中的新模板** 用于技能写入的布局，从缺陷报告和认证检查清单到 `/help` 输出和 `sprint-status.yaml`。`/create-stories` 从 `story.md` 写入；其他技能尚未使用新布局。GDD 模板现在正是 `/design-system` 写出的骨架，其指导移至 `guidance/game-design-document-guide.md`。

### 变更

- **六个技能按照 Anthropic 的技能编写指南重建。** `/create-stories`、`/story-readiness`、`/create-epics`、`/dev-story`、`/story-done` 和 `/start` 更短：主路径在 `SKILL.md` 中，罕见分支在 `references/` 中（`/start` 是单个 `SKILL.md`），固定步骤在辅助脚本中。`/dev-story` 和 `/story-done` 用更少、具名的文件替换了 1.1.3 的编号阶段文件，而 `/brainstorm` 只在 `standard` 和 `full` 时加载其完整概念流程。
  - `/start` 根据你描述的内容计算出严格程度，并将其与阶段一起显示在一张卡片上，只有一个“保存它们 / 不保存”的问题。
  - `/create-stories` 在起草前报告每个管辖 ADR 的状态，并阻止其 ADR 依赖于尚未 Accepted 的 ADR 的故事；`/create-epics` 标记其唯一 ADR 为 Proposed 的需求，所以该阻止仍然成立。
  - `/dev-story` 将每个代码故事更改的文件交给引擎专家，其简报排除一次性辅助函数、对不可能发生的错误的处理，以及为使测试通过而特殊处理的值。
  - `/story-done` 的报告带有一行从不空白的 **Reviewed by** 行：`lead-programmer`、`/code-review (you said you ran it; not verified here)` 或 `self, no independent review`（#135）。
- **引擎参考移至 Godot 4.7 和 Unreal Engine 5.8。** Godot 文档涵盖 4.7（最新补丁 4.7.2）：AreaLight3D、HDR 输出、Asset Store、VirtualJoystick、Jolt 变更和类型化返回覆盖。Unreal 5.8（最新热修复 5.8.3）记录在破坏性变更、弃用 API、模块和插件中。Unity 保持在 6.3 LTS，即最新的 LTS，并将 6.4 到 6.6 以及 6.7 beta 列为具有未确认 API 的较新版本。时间线带有供应商来源的日期；Unreal 的对象池示例和 GAS 标签调用已更正。当 5.8 编辑器与 Epic 的发布说明不一致时，Unreal 参考会说明：MegaLights 的工具提示仍称其为 Experimental，并说它需要硬件光线追踪且跳过方向光，而 Iris 插件仍带有 Beta 标志。仍在使用 Godot 4.6 或 Unreal 5.7？保留你当前的引擎文件夹。
- **CI 模板。** `/test-setup` 写入 `actions/checkout@v7` 和 `actions/upload-artifact@v7`（自托管运行器需要 2.327.1 或更新版本），并命名 Godot 4.7.2 和 gdUnit4 6.2。在 Godot 4.7 上，当新项目的首次导入以 139 退出时，`/setup-engine` 会再次运行它，这是导入完成后退出时的崩溃。
- **工作树从你当前的提交开始并获得你的本地配置。** `settings.json` 设置 `worktree.baseRef: "head"`，所以工作树（原型制作器的、隔离子代理的、`claude --worktree`）从你的提交开始，而不是远程的默认分支。新的 `.worktreeinclude` 将 `project.local.yaml`、`CLAUDE.local.md` 和 `.claude/settings.local.json` 复制到其中，而 `.gitignore` 忽略 `.claude/worktrees/`。原型制作器命名其工作树和分支，列出它看不到的未提交文件，并要求你提交它需要的文件，在项目使用 LFS 时拉取 Git LFS 文件，并说明它无法运行哪些检查。
- **什么也不做的钩子停止运行。** `post-compact.sh` 被移除：Claude Code 丢弃其输出，而 `session-start.sh` 已经恢复上下文。Stop 钩子在后台运行，所以它不再拖住一个回合，而 `notify.sh` 只对权限和空闲提示触发。
- **代理以问题结束其回合。** 49 个代理被告诉要“等待是”，而由技能启动的代理无法这样做；它们现在以草稿和问题结束回合，供调用者向你提出。`/balance-check`、`/tech-debt` 和 `/bug-report` 作为子代理运行时也这样做。
- **`/settings` 拒绝除 `true` 或 `false` 之外的裸 `testing.strict`** 而不是写入它，并建议最接近的已知键，在写入未知键之前询问（#135）。
- **`/prototype` 在所有地方都被限制为一天**；`/team-release` 可以启动 `/release-checklist`；`/launch-checklist` 只在你输入时运行。
- **技能和代理规范文件夹现在是 `studio-tests/`**，从 `CCGS Skill Testing Framework/` 重命名。每个技能规范固定其用例假设的设置，而 `/settings` 有一个规范。UPGRADING 说明了如何移动你自己的规范；`/skill-test` 和 `/skill-improve` 在旧文件夹仍然存在时会说明。
- **`/create-stories` 提出一个估算。** 每个故事得到一个大小（`S`、`M` 或 `L`），你可以在故事写入之前更改。`/story-readiness` 在 `standard` 和 `full` 时仍然使没有估算的故事失败，而新故事现在有一个。
- **`yaml-helper.sh` 直接回答六个只读查找**，从项目根目录运行（`bash .claude/hooks/yaml-helper.sh resolve_setting <key>` 以及另外五个）；`/settings` 和 `/perf-profile` 使用它们。
- **`.gitattributes` 在每次检出时保持 awk 程序和 `.worktreeinclude` 为 LF**，包括 Windows 上的 `core.autocrlf=true`。

### 修复

- **`project.yaml` 中重复的键会被合并并命名。** 第二个 `modes:` 块清除了第一个，而模式检查通过了。块现在被合并，会话开始、`/settings` 和 `resolve_config` 会命名重复的键。
- **保存的审查只有在它读取的内容都没有更改时才会被重用。** `/architecture-review` 在引擎升级或 TR 注册表、`architecture.md` 或预算更改后重用了其上次报告。它现在检查它读取的每个文件，命名被删除的 GDD 或 ADR，并且绝不依赖更窄的报告。`/design-review` 记录其模式和层级。
- **`/design-review` 检查注册表值出现的每个地方，** 所以在一个长 GDD 的表格中重述的值（敌人的生命值、掉落率）如果与注册表矛盾，就是一个带行号的阻止项。
- **`/story-readiness` 要求与 `story_granularity` 所写的一样多的验收标准**（coarse 3/2/1、balanced 2/2/1、fine 1），而不是对以 `fine` 或 `balanced` 写的 Logic 故事要求三个。
- **需求 ID 和 ADR。** `/create-architecture` 保留已注册的 TR-ID 并将新的标记为 provisional，所以重新运行不再重新编号故事引用的内容。`/architecture-review` 现在可以 Edit，所以它对 `tr-registry.yaml` 的追加不再重写整个文件。`/architecture-decision` 写入 ADR Layer 行；没有它，每个 ADR 都被计为关键，在 `standard` 时将建议项变成阻止项。被取代的状态按 YAML 要求加引号写入。
- **提交检查** 跳过 `design/gdd/` 子文件夹（如 `archive/`）中的 GDD 副本（#133），检查提交所取的副本，并读取带反斜杠的 PowerShell `git add` 路径。`gdd-structure-check.sh` 将只包含 `[To be designed]` 的章节命名为占位符。
- **会话开始。** 一个多余的 `.claude/.claude/` 不再使钩子写入 `.claude/production/`，指向 `.claude/` 本身的 `CLAUDE_PROJECT_DIR` 也不会。检查点预览会说明它是在另一个分支上写入的。“Open bugs”只计算未 Closed 或 Verified Fixed 的缺陷。稀疏设计文档通知只计算 `design/gdd/` 顶层的 GDD，与提交检查一样，并命名它跳过的子文件夹（如 `archive/`）中的副本。
- **轮换 `active.md` 保留实时检查点**；当文件来自模板时，它过去会将其移入会话日志。
- **缺失的先决条件命名创建它们的技能**：没有故事时，`/dev-story` 和 `/story-done` 指向 `/create-stories`，而 `/create-epics` 在 `standard` 和 `full` 时没有 `architecture.md` 就停止。
- **`/adopt` 的“帮我找到它们”选项有效**：它按标题搜索，显示每个文档应属于哪里，并在用 `git mv` 移动它之前询问。在 `workflow: minimal` 时，代码已经包含游戏的项目会被发送到 `/reverse-document design [code root]`，而不是 `/brainstorm`。
- **`/estimate` 测量它要求的大小和分支**，来自报告为近似值的 Grep 计数。
- **部分检查说明它跳过了什么。** 聚焦的 `/review-all-gdds` 标记其裁决（“仅一致性”），在 Technical Setup 关卡不计为完整审查；`/smoke-check quick` 说明未检查覆盖率，而 Polish 和 Release 关卡不计它。Pre-Production 关卡只按其模式检查的内容计算 `/architecture-review` 报告：`single-gdd` 或 `consistency` 报告不再通过 Foundation-gap 和引擎审计项，而 1.2.0 之前没有 `Mode:` 行的报告对它们都不计算。
- **阶段绝不会越过无法运行的检查。** 一个有顾虑且有一个未运行的必需检查的关卡返回 CONCERNS，而接受顾虑会移动阶段。`/gate-check` 现在在该检查运行之前不提供覆盖，其报告会命名它。
- **`/sprint-plan` 在写入计划之前询问**，即使对其 QA 计划问题说了“是的，继续”，它过去会将其视为写入的批准。
- **Godot 不再导入 `production/`。** 在 Godot 项目中，`production/qa/evidence/` 中的证据截图以及 Movie Maker 写在旁边的 `.wav` 被作为游戏资源导入并带有 `.import` 文件，而默认导出将它们打包进游戏。新的 `production/.gdignore` 使 Godot 跳过该文件夹。
- **游玩测试记录计为测试证据。** `/story-done`、`/test-evidence-review` 和 `/qa-plan` 在 `production/session-logs/` 中寻找它们，而该文件夹被 gitignore。它们现在读取 `production/qa/playtests/`，即 `/playtest-report` 写入它们的地方。
- **`/help` 和 `/gate-check` 能看到故事缺失。** 两个 `EPIC.md` 文件被计为 Create Stories 步骤需要的两个故事文件，所以该步骤在任何故事存在之前就被读为完成。
- **ADR 循环只命名循环上的 ADR。** `adr-dep-graph.sh` 还列出了每个依赖于循环的 ADR，所以建议是切断一个合法的依赖。它现在还会打印构建顺序，并命名仍持有模板文本的 Depends On 行，而不是将其读为无依赖。
- **`/architecture-review single-gdd` 只写入该系统。** 它的“写入全部三个文件”用单个系统的行替换了项目范围的可追溯性索引，并可能提议退役其他系统的需求。没有 ADR 的审查现在报告 NOT ASSESSED，而不是在没有报告的情况下停止，而参数提示列出了 `rtm`。
- **架构技能。** `/architecture-decision` 从 `architecture.md` 的 Required ADRs 读取仍需写入的 ADR，并将空注册表章节的第一个条目写为有效的 YAML。`/create-architecture` 说明没有系统进入 Platform 层，该层没有清单规则。
- **在新 Godot 项目上运行 `/setup-engine`** 会报告它在 `commands.test` 中命名的 gdUnit4 运行器在 `/test-setup` 安装它之前是预期的，而不是要求你解决它。它不再期望 `/brainstorm` 推荐引擎：`/brainstorm` 记录你的偏好，从不推荐一个。
- **在 Windows 上写的审查回执在 Linux 和 macOS 上正确读取。** 带 Windows 行尾的回执在那里将每个文件读为 CHANGED。
- **指向不再存在的章节的指针** 在 `/gate-check`、`/setup-engine`、`/create-architecture` 和 `/create-stories` 中命名正确的章节。
- **`project.yaml` 中的多行值被读为文本。** `|` 或 `>` 值下面的行被读为设置：一个包含 `review_mode: full` 的注释可能更改审查模式，而其中的 `stage:` 行被报告为无效阶段。每个读取器、阶段写入器和 `/settings` 现在跳过该文本；`/settings` 不会覆盖多行值。

### 安全

- **技能只预先批准它们运行的命令。** `allowed-tools` 中的裸 `Bash` 条目让 34 个技能在默认权限模式下无需询问即可运行任何 shell 命令。每个现在命名其文本运行的框架脚本和只读命令。其他任何内容，包括你的 `commands.test`，都会先询问：批准一次，或将 `Bash(<your command> *)` 添加到 `.claude/settings.local.json`。你保留自己副本的技能需要随附的 `allowed-tools:` 行。
- **打标签、合并和部署在运行前被标记。** 推送检查还会对 `git tag`、`git merge`、`gh release`、`butler push` 和 `steamcmd +run_app_build` 发出警告，`/hotfix` 和 `/team-release` 会先询问这些。
- **相同的 `.env` 保护，更少的规则。** 三条 Bash `.env` 拒绝规则被移除：`Read(**/.env*)` 和 `Edit(**/.env*)` 已经涵盖 Bash 文件命令和重定向。`settings-local-template.md` 不再建议 `Bash(git *)`，它也会批准 `git push`。

---

## [1.1.3] — 2026-10-08

**长技能在长会话中保留其后续步骤，无人回答的问题绝不会被当作答案，而随附的权限批准更少。** 这是 1.1.2 的修复版本。

### 修复

- **14 个最长的技能在压缩后保留其后续阶段。** Claude Code 在压缩后只重新附加被调用技能的第一部分，所以长技能的后续阶段可能在会话中途掉出。`/adopt`、`/architecture-decision`、`/architecture-review`、`/create-architecture`、`/design-system`、`/dev-story`、`/gate-check`、`/prototype`、`/review-all-gdds`、`/setup-engine`、`/smoke-check`、`/story-done`、`/test-setup` 和 `/ux-design` 现在将每个阶段保存在技能 `references/` 文件夹中自己的文件里，在阶段开始时读取，并在压缩后再次读取。步骤本身不变。文件相对于技能文件夹命名，所以无论技能安装在哪里都能找到，而每个超过 100 行的参考文件都以它包含的内容列表开头。`/skill-test` 和 `/skill-improve` 也读取这些文件，所以它们整体判断一个拆分的技能，并将修复放在持有该文本的文件中。
- **被跳过、被关闭或返回空的问题不是答案**，在任何模式下：不会对它写入、设置或选择任何内容，并且会用纯文本再次询问。引导模式不再自相矛盾：新文件等待“我可以写入吗？”，而对现有文件的更新在简短摘要后继续。
- **代理将其选项作为短列表返回，供技能询问。** 十四个代理被告诉要使用问题工具，而由技能启动的代理没有该工具。
- **从子文件夹读取的设置使用项目根目录。** 在 `src/` 中启动时，每系统覆盖被读为无，关于无效或锁定值的注释消失，而较旧的 `review-mode.txt` 和 `stage.txt` 从未被找到。`/settings` 和 `/perf-profile` 现在也能从子文件夹工作。
- **设置值。** 手工编辑的本地 `platform.cert_tier` 不再覆盖锁定值，而无效的 `cert_tier` 或 `testing.strict` 值被计为未设置而不是被使用。在 Windows 上，锁定键注释不再以多余的回车结束每个键，而包含逗号的总是询问项不再被分成两半。
- **提交检查能看到同一命令中 `git add` 暂存的文件**（`git add -A && git commit`），并且不再要求 `design/gdd/` 中的 `systems-index.md`、`game-concept.md` 和其他非系统文件具有 GDD 章节（#133）。
- **提交检查适用于位于更大仓库子文件夹中的项目。** 位于更大仓库 `game/` 中的游戏在提交时没有得到数据、GDD 或代码检查；暂存路径现在从项目文件夹读取。**用 Git LFS 存储的 JSON 数据文件** 通过其工作副本检查，而不是被阻止为无效，而没有工作副本的文件被命名为跳过。
- **`/smoke-check` 不再在 Unreal 上永远等待。** 版本检查运行 `UnrealEditor-Cmd -version`，它会打开编辑器且永不返回。它现在读取引擎的 `Build.version` 文件。
- **注册表查找。** `/design-system` 找到其他系统引用它的实体；`/create-stories`、`/dev-story` 和 `/story-done` 中的需求查找在要求 `combat` 时不再匹配 `combat-ai`；文档化的被取代状态是有效的 YAML；`/consistency-check` 和 `/architecture-review` 在写入注册表之前重新读取它。你自己的注册表文件不被更改。
- **`workflow: minimal` 时的下一步。** 十三个技能只提供冲刺作为下一步；在 minimal 时它们现在命名简报的构建顺序。`gameplay-programmer` 在那里不再要求 ADR，而五个模板在概念文档旁边命名 `design/game-brief.md`。
- **`team-polish` 和 `team-ui` 在 `lean` 审查模式下保留其核心成员。**
- **`/scope-check` 的裁决区间不再在恰好 10% 和 25% 处重叠。**
- **`/start` 写入单个 `modes:` 块。** 它的严格程度和自动化问题可能各自添加一个。如果你的 `project.yaml` 有两个 `modes:` 块，将它们合并为一个。
- **每个技能都以标题开头。** 39 个技能没有顶级标题，而在 `/architecture-decision` 中第一个是 ADR 模板的占位符（#83，由 @specterslient95-lgtm 报告）。
- **运行超过两分钟的设置行** 会作为任务通知而不是设置到达技能；`config-resolution.md` 现在说明该通知意味着什么以及改为在哪里读取设置。
- **三个不需要“我可以写入吗？”的写入**——代理记忆、对 `active.md` 的追加，以及代理在其技能命名的路径处的新文件——现在在 `CLAUDE.md` 中被命名，它过去一个都没命名，也在代理记忆规则中被命名，它过去命名了一个。
- **文档已更正**：设置、工作流和协议文档、README、设置要求，以及 1.1.0 和 1.1.2 关于默认权限模式涵盖内容的说明，还有 `/story-done`、工作流指南和 UPGRADING 中的三处夸大。

### 安全

- **随附的允许规则不再批准删除分支或无需询问地写入文件。** 四条允许规则在其 `*` 之前没有空格，所以它们匹配命令名之后的任何文本：`git branch -D` 和 `-m`、带 `--output=<file>` 的 `git log` 和 `git diff`，以及 `python -m json.tool <in> <out>` 无需提示即可运行，而在自动模式下允许规则也会跳过分类器。这些规则被移除；只读 git 命令如 `git status` 和 `git log` 仍然无需提示即可运行。如果你合并了 `settings.json` 或将这些规则复制到 `settings.local.json`，请参阅 [UPGRADING.md](UPGRADING.md#v112--v113)。
- **在项目根目录启动 Claude Code。** 它只从启动所在的文件夹加载 `.claude/settings.json`，所以在 `src/` 或 `design/` 中启动的会话运行时没有项目的钩子、拒绝规则和先询问模式。README 说明了这一点，而 Claude 现在会在从其他地方启动时发出警告。
- **`.env` 文件被拒绝 Edit。**

---

## [1.1.2] — 2026-09-29

**默认路径端到端工作，Unity 和 Unreal 得到与 Godot 相同的关照，而检查会告诉你它们发现了什么。** 这是 1.1.1 中缺陷的修复版本，每个缺陷在修复前都被重现。

### 默认路径（`rigor: minimal`）

- **`/help`、`/story-done` 和状态行遵循你所在的路径。** 在 minimal 时没有任何东西运行 `/gate-check`，所以阶段从不移动。`/help` 将其读为 Concept 阶段，并要求一个有简报和三个故事的项目提供概念文档、美术圣经和系统地图。它现在遵循 minimal 路线：引擎 → `design/game-brief.md` → 故事 → `/dev-story` ↔ `/story-done`。`/story-done` 命名下一个故事，而不是打印冲刺收尾，而状态行显示 `Minimal · 1/3 stories`。
- **不再有进入冲刺的死胡同。** `/sprint-status` 报告通过简报构建顺序的进度，而不是拒绝。`/create-stories`、`/dev-story`、`/qa-plan`、`/smoke-check`、`/team-qa`、`/retrospective`、`/test-evidence-review` 等提供 minimal 路线，而不是“运行 `/sprint-plan`”。minimal 时的生产关卡要求简报和故事，而不是冲刺计划。
- **默认值被正确陈述。** 大约 25 处将 `standard` 值命名为默认值。默认是 `minimal`，它给出 `coarse` 故事、`terse` 文档和 `solo` 审查。当没有任何东西指向任何一方时，`/start` 推荐 `minimal`。
- **读取概念文档的技能也读取简报。** 十个技能和四个总监关卡在有简报的 minimal 项目上警告“没有游戏概念”或失败。
- **`/story-done` 在 `qa.level: minimal` 时仍然检查截图。** 测试在那里被豁免；Visual/UI 截图不是，但跳过涵盖了二者。UI 故事现在以其保留的截图关闭，而 Visual/Feel 故事以截图加签核关闭，如 `coding-standards.md` 所说——每个 UI 故事过去还需要一份证据文档和签核。`/create-stories` 写出的故事不再说其视觉证据在 minimal 时被豁免。
- **你的位置被保存。** `/dev-story` 和 `/story-done` 更新 `production/session-state/active.md` 中的检查点，下一个会话会向你显示它，而不是追加无人读取的笔记。检查点携带 `/dev-story` 的运行结果，`/story-done` 会检查它。
- **状态行计算正确的故事。** 在另一个严格程度下显式的 `workflow: minimal` 显示 Concept；“Not Done”被计为完成；粗体和项目符号的 Status 行被跳过；而在 `cd` 之后它在错误的文件夹中寻找 `project.yaml`。它还在每次渲染时找到一次 Python，而不是为它读取的每个设置找到一次。
- **每个故事状态都被处理。** `/help`、`/story-done` 和 `/sprint-status` 路由 `In Review` 和 `Not Started` 故事，而 `/sprint-status` 在构建顺序完成时说明。三者对顺序一致：先关闭一个 `In Review` 故事，然后继续一个 `In Progress` 故事，然后按构建顺序处理下一个 `Ready` 或 `Not Started` 故事。新的 `.claude/scripts/story-status.sh` 在 `/help` 和 `/sprint-status` 运行之前按该顺序列出故事，而只有 `Complete` 和 `Done` 故事计为完成。`/project-stage-detect` 不再要求 minimal 项目提供冲刺计划，而 `/retrospective` 在 `qa.level: minimal` 时不再将没有测试就关闭的故事算作对你不利。`/create-stories` 添加到已完成的构建顺序，而不是从 `story-001` 重新开始，并且在没有简报时停止。`/brainstorm` 询问故事的验收标准所来自的玩家目标和失败状态，而生产关卡说明其哪些质量检查在 minimal 时适用。
- 指南（WORKFLOW-GUIDE、快速入门、技能流程图）描述了 minimal 路径，以及审查模式默认值：minimal 时没有总监审查。

### 引擎

- **Godot 测试运行。** `/setup-engine` 写的测试命令加载了一个 gdUnit4 从未发布的运行器，所以每次运行都失败，无论通过与否。它现在是 gdUnit4 自己的运行器，带有阻止脚本错误在 `debug>` 提示处挂起运行的标志。找不到测试的运行是 NOT ASSESSED，而不是通过。`/dev-story` 的解析检查在解析错误时退出 0；它现在用 `.claude/scripts/godot-parse-check.gd` 加载每个更改的脚本，它也接受使用 autoload 的代码。`/smoke-check` 在测试之前导入项目：在全新克隆上，没有类缓存，gdUnit4 的运行器不加载，运行以 1 退出而没有裁决。
- **Unity 测试编译。** 它们放在 `tests/` 下，Unity 从不编译该文件夹，所以运行报告“0 tests, Passed”。它们现在放在 `Assets/Tests/` 下。构建命令构建一个播放器，而冒烟命令不再调用无人创建的 `SmokeCheck.Run`。命令用完整路径命名编辑器：裸 `Unity` 可能是 Unity 的独立 CLI，它以失败测试的退出码失败。编译错误是 FAIL，而上一次运行的结果文件不再被读为本次运行的。项目一致性检查从 `commands.test` 找到编辑器，并将 `6000.3` 和 `6.3` 读为同一个 Unity，所以正确设置的项目不再报告其版本不同。
- **Unreal 测试编译并被找到。** `qa-tester` 模板使用了一个不存在的标志，而测试放在 `Source/Tests/` 中，该文件夹从不被构建。CI 和 `/smoke-check` 首先构建编辑器目标：全新检出没有编译的游戏模块，而编辑器在运行测试之前退出。CI 模板要求 Windows 自托管运行器；它要求任何自托管运行器，所以有 Linux 运行器的仓库可能将作业发送到那里。它的步骤在运行器文件夹有空格时也会运行，这之前使每个步骤失败。测试命令打印其结果——从 shell 运行时，编辑器什么都不打印，所以“没有匹配的测试”无法与失败区分。每个 Unreal 命令用完整路径命名编辑器，并将项目作为绝对路径给出：UE 5.7 找不到相对 `.uproject`，所以测试、运行和冒烟命令在做任何事之前以 1 退出。失败的测试和没有匹配任何内容的运行都以 255 退出，所以 `/smoke-check` 现在读取输出以区分它们。
- **`/smoke-check` 首先运行你的测试**，并在什么都没运行时报告 NOT ASSESSED 而不是通过。在 `qa.level: minimal` 时，测试被豁免，没有游戏测试的项目改为通过其构建、启动和关键路径检查，所以 Polish 和 Release 关卡可以在默认严格程度下通过。构建检查在设置时运行 `commands.smoke`（否则 `commands.build`），而本次会话中无人启动的构建是 NOT ASSESSED——它可能在什么都没运行的情况下通过。
- **Godot 命令命名编辑器。** `/setup-engine` 将裸 `godot` 写入 `commands.*`，即使它说 Godot 不在 `PATH` 上（Windows、macOS）；它现在写入编辑器的完整路径，加引号，并将其记录为 `engine.path`。`/smoke-check` 和 `/dev-story` 的解析检查从 `commands.test`、然后 `engine.path`、然后 `PATH` 找到编辑器，并在找不到时说明。`/smoke-check` 需要的标志或路径会为该次运行添加并报告，绝不写入 `commands.test`。项目一致性检查以相同方式找到 Godot 编辑器——它在正确项目上报告“没有 Godot 二进制”——并在 macOS 和 Linux 以及 Windows 上寻找 Unity Hub 的编辑器。[UPGRADING.md](UPGRADING.md#v111--v112) 说明了如何更新 1.1.x 项目。
- **引擎技能读取每个引擎自己的输出。** `/test-flakiness` 寻找 `Result: Success`，Unreal 从不打印它，并用 JUnit 模式读取 Unity 结果，所以每个测试都被读为一致；它现在读取 Unreal 的 `Result={…}`、Unity 的 NUnit `<test-case>` 结果和 gdUnit4 的 `reports/` 文件夹。`/test-helpers` 的 Godot 信号断言永远看不到信号；它们现在将其记录在 Dictionary 中。`/content-audit` 在 Unity 上扫描 `Assets/`，在那里它完全找不到内容。Godot 和 Unity 参考获得有来源的命令行章节（运行器标志和退出码）；Unity 参考说明 `RecordRenderGraph` 是 URP 的，并记录 HDRP 的 `CustomPass`，而 `unity-shader-specialist` 不再将 URP 的那个应用于 HDRP。`godot-csharp-specialist` 使用 `[Export(PropertyHint.Range, …)]`——没有 `[ExportRange]`——而 `ue-gas-specialist` 和 GAS 参考命名基础值钳制钩子。Unreal 测试名称遵循根 `commands.test` 过滤。
- **Unity 和 Unreal 得到 Godot 得到的规则和检查。** 游戏玩法、引擎、AI、网络、UI、着色器、数据和测试代码的编码规则现在在 `Assets/` 和 `Source/` 项目中加载。`Assets/**/Data/` 和 `Content/**/Data/` 中损坏的数据 JSON 被捕获，PascalCase 资源不再被标记，数据文件规则只适用于 JSON（不适用于 `Data/` 文件夹中的 C# 或 C++），测试规则以每个引擎的语言方式命名测试，`/tech-debt`、`/launch-checklist` 和 `/release-checklist` 停止报告“没有 `src/`”，状态行到达 Production，而会话开始不再读取每个纹理寻找 TODO。Unity 和 Unreal 代码规则只在代码文件上加载，而着色器、游戏玩法和引擎规则为所有三个引擎给出示例。技能示例、模板和规则参考命名每个引擎的代码文件夹，而不是只有 Godot 的 `src/`，而指南的 `/localize` 和 `/reverse-document` 示例是可运行的。
- **测试结果意味着它们所说的。** 每个 gdUnit4 退出码映射到一个裁决——101（每个测试通过，一个节点泄漏）是警告，不是失败。Godot CI 模板运行你仓库中的 gdUnit4，而不是用最新版本替换它，并要求完整的 Godot 版本。Unity 指导涵盖程序集定义需要的包引用和 `Editor/` 文件夹，`qa-tester` Unity 模板可编译，而测试输出被 gitignore。Godot CI 模板要求 `checks: write`：没有它，作业在每个新仓库上失败，即使每个测试都通过。如果你保护 `main`，要求作业的检查，而不是 `test-results`，后者即使测试失败也通过。`qa-tester` Unreal 模板按填写内容编译，并为每个测试给出自己的类——两个共享一个的测试无法链接——而 Godot 的模板释放其主体。
- **引擎参考更正。** Godot 的 `@abstract` 示例给抽象方法一个主体，这无法解析；4.4 的 `Texture2D` → `Texture` 注释现在命名它适用的 `Shader` 默认纹理方法，而不是着色语言。Unreal 的服务器 RPC 示例声明 `WithValidation`，其 `_Validate` 函数需要它。Unity Addressables 迁移示例保留其句柄并释放它。`godot-gdextension-specialist` 的兼容方向反了：为较旧 Godot 构建的扩展在较新的中加载，而不是反过来。
- **Linux 和 macOS 上的 Unreal。** Unreal 命令只命名 Windows 路径。`/setup-engine` 现在在 Linux 上写入 Linux 命令（`RunUAT.sh`、`Engine/Binaries/Linux/UnrealEditor`），而 `/smoke-check`、`/dev-story` 和 `/test-setup` 在那里用 `Build.sh` 构建编辑器目标；在 macOS 上它写入构建命令，并将测试、运行和冒烟留给你设置，因为 Epic 没有记录 `UnrealEditor.app` 内的命令行编辑器。`/smoke-check` 为其运行的机器选择命令，并在 macOS 上对 Unreal 测试报告 NOT ASSESSED，直到设置 `commands.test`。来源在 `docs/engine-reference/unreal/current-best-practices.md`。

### 检查和钩子

- **你能看到的警告。** 提交、推送、资源和技能编辑检查在既非你也非 Claude 能看到的地方打印其警告。它们现在显示在你的终端中并到达 Claude。它们绝不代表你批准任何东西。
- **提交检查涵盖链式命令。** `git add -A && git commit`、`git -C . commit`、`git -C "a path with spaces" commit`、`if git commit`、`{ git commit; }`、`/usr/bin/git`、`git.exe`、`env X=y git commit`、第二行的提交以及通过 PowerShell 工具的提交都跳过了它，而在 macOS 上每种链式形式都如此。`bash -c "git commit"`、`sudo` 和 `xargs git commit`、`git --git-dir .git commit`，以及由引号或 Windows 路径命名的 git（`& "C:\Program Files\Git\cmd\git.exe" commit`），还有未安装 `jq` 时任何包含 emoji 的命令也如此。在数据文件已暂存且没有 Python 检查它们时——包括 Windows Store 的 `python` 占位符，检查过去将其误认为 Python——它现在阻止并说明原因。当该占位符在 `PATH` 中排第一时，资源检查不再将有效 JSON 称为无效。
- **Here-doc 文本不是命令。** 通过 here-doc 写的提交消息提到 `git push` 不再触发推送警告，而通过 here-doc 写的文档提到 `git commit` 不再运行提交检查，后者可能阻止它。其他引号文本（`echo "git commit"`）仍然被检查。制表符缩进的 `<<-EOF`、CRLF here-doc 和 `/bin/bash <<EOF` 现在也被正确读取。
- **提交检查读取你提交的内容。** 它验证每个数据文件的暂存副本，而不是磁盘上的；检查 `git commit <path>` 取的文件，无论路径规范如何（`.`、一个文件夹、一个 glob、`:/`），并且不再将 `-F` 消息文件误认为一个；检查 `.JSON` 以及 `.json`；不再跳过具有非 ASCII 名称的数据文件；并以与资源检查相同的方式判断 UTF-8 BOM。推送警告也会在针对受保护分支的 refspec（`HEAD:main`、`+main`、`refs/heads/main`）上触发。在不提及 git 的命令上，提交和推送检查现在立即退出（约 116 ms 而不是约 350）。
- **危险命令在 PowerShell 中也被拒绝。** 强制推送、`reset --hard`、`clean -f`、递归删除和读取 `.env` 的拒绝规则只涵盖 Bash 工具。它们现在涵盖 PowerShell 工具，以及 `git push origin main --force` 和 `git push --force`——还有 `rm -fr`、`git clean -df`、`+main` refspec、`git -C . push --force` 和 `Remove-Item -r`，这些之前只是被提示。
- **会话开始在屏幕上保留重要内容。** 长检查点被截断为 25 行并附有注释，而警告在其之前打印，因为超过 10,000 字符的钩子输出只以 2,000 字符的预览到达 Claude。在 minimal 时它不再告诉你要运行 `/gate-check`，并且它从 `project.yaml` 读取阶段，它过去从未这样做。它不再在 `project.name` 是一个词的正确的项目上警告引擎参考不匹配：它将该行读为引擎。
- **计数在 macOS 上干净地打印。** BSD `wc` 填充其数字，所以会话开始显示 `Code health:        2 TODOs`，而压缩钩子显示 `(      35 lines)`。
- **章节审查绝不跳过被编辑的章节。** `/design-review` 和 `/architecture-review` 背后的更改检查只用 `git` 或 `sha1sum` 哈希。它现在也使用 `shasum`，每个 Mac 都有；而在完全没有哈希工具时，它报告每个章节都已更改并在 stderr 上说明原因，过去它会将被编辑的章节报告为未更改。
- 压缩钩子不再声称其输出到达 Claude；会话开始是在压缩后恢复你位置的东西。代理日志不再将 Claude Code 自己的内部代理（提示建议、`/btw`）记录为未知代理。
- **更少的 git 调用方式跳过提交检查。** 引号选项值（`git -c user.name="A B" commit`、`--git-dir=".git"`、`-C "$(pwd)"`）、git 前面的 `timeout` 和 `nice`、消息之后的 `-a`（`-m "x" -a`、`--all`）以及 `cd` 之后的相对路径（`cd assets && git commit -m x data/item.json`）各自让提交未经检查地通过。钩子无法解析的 `-C` 目录（`"$CLAUDE_PROJECT_DIR"`、`~/x`）现在被检查而不是跳过；只有不同仓库中的提交被放过。限于命名路径的提交（`git commit -m x src/player.gd`）不再被为稍后暂存的不相关损坏文件阻止，而重定向（`2>&1`、`> out.log`）不被读为路径。任何大小写的 `Git` 或 `GIT`、引号的 `"git"`、其前面的 `stdbuf`、`winpty` 或 `command -p`，以及反斜杠续行上的提交现在也被检查；链中较早的 `git -C <other repo> commit` 不再让本仓库的后续提交通过；而 PowerShell `@'…'@` here-string 内的文本不被读为命令。
- **推送警告命名你保护的分支。** 它对 `main`、`master` 和 `release/*` 发出警告——短命的发布分支是稳定发布的地方——而不再对 `develop` 发出警告，基于主干的开发没有它。它检查链中的每次推送，而不仅是第一次，并读取引号分支名或 refspec。
- **`PATH` 上的 Python 2 不再使有效数据文件失败**，而没有 Python 3 时 GDD 章节检查说它没有运行，而不是静默通过。
- **更多危险命令的拼写被拒绝**：带 `--recursive` 和 `--force` 的 `rm`，以及子命令之前带 git 选项的强制推送、`clean -f` 和 `reset --hard`。`git` 规则匹配 `git` 之后的任何地方，所以文本符合其中一条的 git 命令即使没有运行任何危险内容也会被拒绝——提到其中一条的提交消息，或诸如 `git commit -m "push + pull"` 的散文；改写消息。`git clean -fn` 也被拒绝；将试运行写为 `git clean -n`。
- **更小的修复。** 状态行将状态读为 `Done.` 或 `Complete, verified` 的故事计为完成，与 `/sprint-status` 一样。技能编辑提醒不再对项目外的技能触发，例如你自己的 `~/.claude/skills/`。`/help` 只在 `technical-preferences.md` 中找到设置的引擎。在 Windows 和 macOS 上，有 `src/` 和 `assets/` 的 Godot 项目能找到其代码根——Godot 的 `assets/` 被读为 Unity 的 `Assets/`。当没有 `project.yaml` 时，会话开始显示 `solo` 作为审查模式，这正是技能使用的。

### 技能和文档

- **技能读取整个参数。** `/scope-check inventory crafting system` 检查了 `inventory`，而 `/gate-check --review full` 将 `--review` 当作阶段。七个技能只读取第一个词；它们现在读取全部。
- **`/design-review --depth` 再次有效**——它在 1.1.0 中重命名为 `--review`，旧调用被静默忽略。
- **简报有一行 Reference game**——你的游戏最接近的随附游戏，以及你的 MVP 保留它的哪一部分。`/brainstorm` 询问它。
- **`/start` 发现仍连接到本仓库的克隆** 并建议重命名 `origin`，这样你的推送和 pull request 会到达你的游戏——在每条路径上，包括回访用户，但不包括你自己的 fork。
- **技能只预先批准它们运行的命令。** `/help`、`/scope-check`、`/asset-audit`、`/project-stage-detect` 和 `/reverse-document` 在活动时允许任何 shell 命令；每个现在命名其命令。`/prototype` 和 `/vertical-slice` 不再声称技能不可能有的工作树隔离，而 `/design-review` 说明同时给出 `--depth` 和 `--review` 时哪个标志胜出。`/help` 接受其一个脚本的引号形式，它过去约一半时间被拒绝，而该脚本在设置了 `MSYS_NO_PATHCONV` 时不再失败。
- **技能模型固定项按其行为记录。** 你输入为 `/skill-name` 的技能在其声明的模型上运行，除了自动模式忽略 Haiku 固定项。Claude 自行启动的技能在你的会话模型上运行。所以声明 Opus 的 `/gate-check`、`/architecture-review` 和 `/review-all-gdds` 在 Sonnet 会话中输入时花费更多。文档过去说固定项从不应用。
- **代理模型按其运行方式记录**，并有一行设置可修复固定代理溢出大上下文会话的问题（[#67](https://github.com/Donchitos/Claude-Code-Game-Studios/issues/67)）。
- **代理规范可以运行，并且与代理匹配。** `/skill-test spec` 和 `/skill-test category` 只在 `.claude/skills/` 中查找，所以测试框架中的每个代理规范都被拒绝为未找到；两者现在接受代理名称。规范声明了没有代理声明的模型（49 个中的 36 个——三个总监和 `lead-programmer` 命名了正确的层级，但作为完整模型 ID），并检查了 `allowed-tools:`，这是代理没有的技能字段。每个现在断言其代理自己的 `model:` 和 `tools:`。层级写为 `model:` 接受的别名——`opus`、`sonnet`、`haiku`、`inherit`——绝不是模型 ID，所以新的模型发布使它们保持正确；代理名册和关卡索引不再重复它们（[#131](https://github.com/Donchitos/Claude-Code-Game-Studios/issues/131)）。
- **`devops-engineer` 和 `community-manager` 在 Sonnet 上运行。** 它们是唯一固定到 Haiku 的代理，`model-tiers.md` 将该层级保留给只读查找和格式化。一个构建你的 CI 流水线，另一个写你的玩家阅读的内容——`/patch-notes` 在 Sonnet 上正是为了这种判断。
- **每个行为规范按技能或代理的现状描述它。** 完整的 `/skill-test spec` 运行使测试框架中的所有 121 个规范失败。大多数是针对较旧版本写的，期望技能和代理没有的裁决词、路径和功能——`/help` 的规范期望“HELP COMPLETE”，该技能从未使用过这个词。每个规范都按其当前技能或代理重写，而每个用例仍然测试一个特定行为。`/skill-test` 现在按代理实际看到的内容判断它：它自己的文件、`CLAUDE.md` 及其导入的文件、关卡用例的关卡定义，以及它预加载的任何技能。每个代理都收到的规则，例如将冲突升级到共享父级，不再被报告为每个代理都缺失。
- **总监用每个关卡自己的词语回答它。** 四个总监被告诉要对每个关卡回答 APPROVE / CONCERNS / REJECT（制作人是 REALISTIC / CONCERNS / UNREALISTIC），但八个关卡定义自己的——`PR-MILESTONE` 是 ON TRACK / AT RISK / OFF TRACK，`TD-FEASIBILITY` 是 VIABLE / CONCERNS / HIGH RISK，`PR-SCOPE` 是 REALISTIC / OPTIMISTIC / UNREALISTIC，`AD-CONCEPT-VISUAL` 是 CONCEPTS / STRONG / CONCERNS，每个阶段关卡是 READY / CONCERNS / NOT READY——而技能根据这些词行动，所以 `/milestone-review` 永远看不到 OFF TRACK 并拒绝 GO。每个总监现在从关卡的定义文件读取裁决词。`/map-systems` 和 `/brainstorm` 处理 PR-SCOPE 的 OPTIMISTIC，它们过去从未预期。
- **代理只预加载它们能运行的技能。** `game-designer` 和 `creative-director` 预加载了 `/design-review` 和 `/brainstorm`，它们需要这些代理没有的工具，而 `producer` 预加载了为关卡启动它的技能。这些预加载被移除。
- **Unity 和 Unreal 代理在建议 API 之前检查其引擎参考**，与 Godot 代理已经做的一样，而每个引擎代理在固定项说 `NOT DETERMINED` 时询问安装了哪个编辑器。`godot-specialist` 不再告诉自己要使用 WebSearch，一个它没有的工具。
- **不写代码的代理不再遵循程序员的工作流。** `qa-lead`、`sound-designer`、`writer`、`performance-analyst`、`community-manager`、`release-manager`、`analytics-engineer` 和 `localization-lead` 问“静态工具类还是场景节点？”并提供写测试；每个现在起草、提议并在写入之前询问。
- **`security-engineer` 按 `/security-audit` 的尺度评级发现**——CRITICAL / HIGH / MEDIUM / LOW，在多人游戏中 HIGH 计为 CRITICAL——当你直接询问它时，而不仅在审计内部。
- **代理在其工作相遇处互相命名**：`network-programmer` 和 `security-engineer`、`writer` 和 `world-builder`、`art-director` 和 `audio-director`、`ux-designer` 和 `accessibility-specialist` 等。`live-ops-designer` 将价格留给 `economy-designer`，与 `/team-live-ops` 已经做的一样；有内置预算（延迟、带宽）的代理在项目给出数字时使用项目的数字。
- **`devops-engineer` 遵循基于主干的开发。** 它规定了 GitFlow——一个长命的 `develop` 分支，功能分支从它切出——而 CLAUDE.md 设置基于主干。它现在描述 `/team-release` 和 `/hotfix` 现在也使用的干线流程：从 `main` 切出的短命分支，在 `main` 上打发布标签，发布分支只用于稳定一个发布。`release-manager` 和 `/hotfix` 将修复合并回 `main`，而不是“开发分支”，而 `hooks-reference/` 中的两个钩子示例不再假设 `develop`。
- **总监记忆留在项目中。** `creative-director`、`producer` 和 `technical-director` 将记忆保存在你的主文件夹中，由机器上的每个项目共享。与其他 14 个代理一样，它们现在将其保存在项目被 gitignore 的 `.claude/agent-memory/` 中。已在主文件夹中的笔记不被移动——[UPGRADING.md](UPGRADING.md#v111--v112) 说明了如何保留它们。
- **Python 3 和 Bash 被列为必需**——每个技能通过 Python 读取 `project.yaml`，而每个钩子在 Bash 中运行。安装步骤以 Claude Code 的原生安装程序开头，并命名 VS Code 扩展自己的权限设置；漂移的计数、链接和示例已更正。
- **引擎命令说明如何在 Mac 上运行。** `/smoke-check` 将每个引擎运行包裹在 `timeout` 中，macOS 没有它；它现在命名 `gtimeout`（Homebrew `coreutils`）和一个不需要安装任何东西的 `perl` 形式。`/setup-engine` 说明在 macOS 上也没有引擎在 `PATH` 上，并命名其应用包内的 Godot 二进制，所以 `commands.*` 得到一个可运行的路径。
- **参考文档匹配 Claude Code 2.1.282**：钩子模式（10,000 字符输出上限、SessionStart 的 `fork` 来源、每个退出码 2 的事件）、效果映射、上下文窗口、总监关卡模型层级，以及捆绑的审查命令（`/review`）。
- **Proposed ADR 再次阻止故事。** 在 1.1.0 中 `/dev-story` 停止读取 ADR 的状态，所以基于未接受决策的故事继续了。它现在停止并告诉你要用 `/architecture-decision accept` 接受 ADR。`/create-stories` 读取它标记故事为 Blocked 的状态，并在你命名的史诗不存在时停止；`/story-readiness` 在每个 `workflow` 层级将 Proposed 或缺失的 ADR 报告为 BLOCKED，与 `/dev-story` 在其上停止一样。接受 ADR 保留其 `## Date`：重写它使每个针对 Proposed ADR 起草的故事对 `/dev-story` 看起来过时。
- **`/architecture-review` 将可追溯性索引写在关卡读取它的地方**，`docs/architecture/requirements-traceability.md`。它过去没有命名路径，所以 Pre-Production 关卡在 `rtm` 模式之外找不到该文件。
- **一条证据规则，处处适用。** `/test-evidence-review`、`/qa-plan`、证据模板和效果映射现在与 `/story-done` 一致：UI 故事以其保留的截图关闭，Visual/Feel 故事以截图和签核关闭，而任何 `qa.level` 都不豁免其中任何一个。`/test-evidence-review` 在猜测之前检查故事命名的证据路径，在每个引擎的测试文件夹中查找，并且不再要求 UI 故事提供三个签核和一次走查。`/test-setup` 创建 `production/qa/evidence/`，而 `/smoke-check` 只计算你的引擎测试运行器能运行的文件。
- **一个缺陷严重程度尺度。** `/bug-report` 提交 S2-Major、S3-Minor 和 S4-Trivial，`/bug-triage` 不读取它们，而 `/hotfix` 将有变通方法的缺陷称为 S2，分诊称为 S3。`/bug-report`、`/hotfix`、`qa-lead`、发布和启动检查清单以及事件模板现在使用 S1 Critical / S2 High / S3 Medium / S4 Low。`/bug-report` 将新缺陷编号为现有最高 ID 加一，而 `/team-qa` 以相同方式提交缺陷——`BUG-0001.md`，它过去写 `BUG-001-[slug].md`——所以 `/bug-report verify` 和 `close` 按编号找到任何缺陷，包括较旧的。
- **总监审查发送到关卡命名的总监，并且只在运行它们的模式中。** `/art-bible` 将其审查发送到 `creative-director` 而不是 `art-director`，而 `/create-architecture` 在每个模式中审查自己的架构，而不是启动 `technical-director`。被拒绝的架构不再能被接受。`/create-control-manifest` 和 `/propagate-design-change` 读取它们分支所依据的审查模式；`/architecture-decision` 命名它实际启动的审查者；而 `/team-narrative` 在 `narrative-director` 在团队中时在每个审查模式中运行其叙述一致性审查，并在不在时说明。
- **`/gate-check` 可以在 `standard` 时通过。** 它在缩小面板后要求“所有四个总监”READY，而在进入 Systems Design 时它推荐 `/create-architecture` 而不是 `/map-systems`。`/map-systems` 在跳过审查时不再跳过其裁决和会话保存。
- **每个裁决都有一个表示“无法检查”的词。** `/release-checklist`、`/regression-suite`、`/consistency-check`（注册表为空、注册表没有的名称，或范围内没有 GDD）、`/content-audit`、`/story-readiness` 和 `/tech-debt`（没有登记册）报告 NOT ASSESSED 而不是通过，而 `/prototype` 对无人游玩过的原型推荐 NOT ASSESSED。在 `/team-qa` 中，一个开放的 S1 或 S2 缺陷意味着 NOT APPROVED，即使其他证据缺失；它过去被读为 NOT ASSESSED。`/security-audit` 的 FIX CRITICALS FIRST 现在是 **FIX BEFORE SHIPPING**——开放的 HIGH 发现，没有 CRITICAL——并有一条选择每个裁决的规则。`/qa-plan`、`/bug-triage`、`/perf-profile` 和 `/story-done`（对于延迟的标准）总是以裁决结束，而 `/code-review`、`/asset-audit` 和 `/review-all-gdds` 各自使用一个裁决尺度。
- **团队技能启动它们使用的每个代理。** `/team-audio`、`/team-level`、`/team-release` 和 `/team-live-ops` 中设置的每个 `team.size` 现在包括其自身步骤调用的代理，这些代理否则从未被启动。`/team-narrative` 在 `production/narrative/` 中起草，并在将最终稿写入 `design/narrative/` 之前询问一次。`/team-combat` 在未设置引擎时说明，而 `/team-level` 和 `/team-ui` 在没有参数时显示用法。在 `team.size: studio` 时，`/team-combat`、`/team-ui` 和 `/team-polish` 中的“对抗性审查轮”现在被定义——该阶段的审查者被告诉要找出工作如何被破坏，而报告说明该轮运行了——而没有步骤定义的额外项从 `/team-audio`、`/team-polish`、`/team-narrative` 和 `/team-live-ops` 中移除。`/team-narrative` 在 `small` 时只在 `review_mode: full` 时添加其传说和本地化代理。
- **技能在写入之前询问，并写入它们所说的。** `/dev-story`、`/sprint-plan`、`/patch-notes`、`/localize` 和 `/adopt` 未经询问就写入文件，或写入问题未命名的文件。`/create-architecture` 在最后写入一次。`/perf-profile` 可以保存它提供的报告，`/tech-debt` 不再追加已在登记册中的债务项，而 `/consistency-check` 不再提供保存它没有路径的报告。
- **`/skill-improve` 不再丢弃你未提交的编辑。** 它用 `git checkout` 还原被拒绝的更改，丢弃自你上次提交以来对技能的每次编辑；它现在恢复它保存的副本。
- **测试辅助在 Unity 和 Unreal 上编译。** `/test-helpers` 将它们放在 `tests/helpers/` 下，两个引擎都不构建该文件夹；它们现在放在每个引擎的测试文件夹中，而 Godot 场景辅助不再扩展测试套件。`/test-flakiness` 命名每个测试框架自己文档中的隔离机制，并说明 Unreal 的未被涵盖。
- **模板匹配技能写入的内容。** 反向文档 GDD 模板有全部八个标准章节。美术圣经模板的章节集与 `/art-bible` 写的九个不同；它现在有那九个，而 `/art-bible` 从它创建文件。`/ux-design` 的 HUD 规范有 `/ux-review` 检查的章节，所以 HUD 规范现在可以被批准，加上其模板一直有的 Information Hierarchy 和 Acceptance Criteria；UX 规范获得输入方法检查清单和 `/ux-review` 要求的 Platform Target 行。模板和技能使用相同的章节名，而 `/art-bible` 和 `/ux-design` 按它们列出现有文档的章节。
- **`/create-epics` 在 `minimal` 时工作**，从简报构建史诗，而不是为 GDD 停止。`/setup-engine` 询问 Unreal 项目的游戏玩法主要是在 C++ 还是 Blueprints 中，而其他技能修复更小的死胡同：没有角色的 `/onboard`、没有参数的 `/playtest-report`、`/hotfix` 中失败的冒烟测试，以及 `/retrospective` 指向只读的 `/sprint-status`。
- **总监可以说它们无法判断。** 总监关卡现在可以回答 NOT ASSESSED，命名它没有得到的输入，而不是选一个自信的词；每个启动它的技能将其视为“未批准”并说明缺失了什么。“修订标记项”现在意味着专家重新起草章节，而你在它写入之前再次批准它。
- **`/sprint-plan` 不再设置你的审查模式。** 在项目的第一个 `new` 冲刺上，它要求审查深度并将其写入 `project.yaml` 和 `production/review-mode.txt`，永久覆盖 `modes.rigor`。它现在使用解析后的模式；`/settings` 在你想要时更改它。它还将新冲刺编号在上一个之后，并结转未完成的故事。
- **可能在什么都没有的情况下通过的检查现在会说明。** `/asset-audit` 在扫描零个资源时说 COMPLIANT——而且在每个 Unreal 项目上，其资源位于 `Content/`；`/balance-check` 在没有目标可比较时说 HEALTHY；`/code-review` 在引擎审查从未运行时说 APPROVED。每个现在报告 NOT ASSESSED，`/launch-checklist`、`/team-polish`、`/localize qa` 和 `/project-stage-detect` 在无法检查的地方也如此。`/security-audit` 的 FIX BEFORE SHIPPING 现在优先于 NOT ASSESSED，所以开放的 HIGH 发现绝不会隐藏在一个它无法扫描的类别后面。
- **发布关卡检查安全和本地化。** `/gate-check release` 读取最新的 `/security-audit`（在 `standard` 和 `full` 时，开放的 CRITICAL 或 HIGH 阻止它）以及每个语言环境的 `/localize qa` 结果（在 `full` 时必需），并命名每个层级阻止的缺陷严重程度（`full` 时 S1–S3，以下 S1）。它是一个就绪关卡，在发布前运行：发布检查清单、更新日志、安全审计和本地化检查现在在 `/help` 和工作流指南中位于 Polish 阶段，而 `/team-release` 期望阶段已经读为 `Release`。
- **发布和热修复在所有地方都是基于主干的。** `/team-release` 在 `main` 上打标签，并只切一个发布分支来稳定一个发布；`/hotfix` 从发布标签开始并合并回 `main`。`/team-release` 让 `release-manager` 写补丁说明——`community-manager` 没有 shell 来运行 `/patch-notes`——而 `community-manager` 根据它们写公告。
- **指南命名正确的关卡。** 工作流指南将每个阶段关卡命名晚了一个阶段，并显示了一个不存在的 `/gate-check concept`；`/design-system`、`/map-systems` 和系统索引模板在你的 GDD 完成后将你发送到错误的关卡。`/gate-check` 的参数在所有地方都是你正在进入的阶段。
- **写入之前更多询问。** `/start` 在写入 `project.yaml` 之前询问；`/dev-story` 在将故事标记为 In Progress 之前询问；`/team-combat` 在询问后自己写 GDD；九个设计代理在创建骨架文件之前询问；`/create-architecture` 不再覆盖现有的架构文档，而其聚焦运行现在保存其章节。
- **默认路径，更多内容。** `/help` 在 `minimal` 时读取你的检查点，所以它在 `/dev-story` 之后推荐 `/story-done`，而不是再次 `/dev-story`；`/quick-design` 在没有 GDD 的系统上根据简报和故事工作；`/qa-plan`、`/story-readiness`、`/dev-story` 和 `/team-qa` 在 `qa.level: minimal` 时不再豁免 UI 故事的截图。
- **代理。** `accessibility-specialist` 起草发现，而不是遵循程序员的工作流；`security-engineer` 以 `/security-audit` 的格式报告；`godot-specialist`、`unity-specialist` 和 `unreal-specialist` 在请求针对另一个引擎时说明；而数十个代理陈述其规范期望但文件留为隐含的规则。一个用 `#` 注释的 `.gdextension` 示例吞掉了其 `[libraries]` 章节——ConfigFile 注释以 `;` 开头。
- **可能误导的裁决和记录。** `/security-audit` 让一个它无法扫描的类别用 NOT ASSESSED 替换 FIX BEFORE SHIPPING；已知的 HIGH 现在决定。它还说明 `security-engineer` 何时未被启动。`/team-qa` 不再记录测试者未给出的手动 QA 结果，而其 qa-lead 起草签核供你批准，而不是先写入。`/bug-report verify` 在相关测试未运行时说 CANNOT VERIFY，并且绝不在缺陷中放入电子邮件地址。`/consistency-check` 在 `standard` 时只比较必需章节。`/create-architecture` 在单章节更新后也运行其总监审查。`/dev-story` 和 `/create-stories` 即使每个标题下有空行也在一步中读取 ADR 的状态。随附的 `.gitignore` 不再丢弃 gdUnit4 的测试运行器（`addons/gdUnit4/bin/`），而 `/team-narrative` 在任何代理起草之前读取项目的正典。
- **团队技能在代理写代码之前询问。** `/team-combat`、`/team-audio`、`/team-ui` 和 `/team-polish` 让它们的代理像草稿一样写代码、着色器和音频文件，而不询问；每个代理现在列出它将创建或更改的文件，而技能为该集合询问一次。`security-engineer` 在 `/security-audit` 中评级自己的发现，而审计无法扫描的类别绝不被报告为已审查。在 `/gate-check` 中，对手动检查回答“否”会使该项失败，而不是留为未检查。`/skill-test` 的类别模式说明它何时给出哪个裁决，`/patch-notes` 将其类别映射到你的模板的章节，而 `/create-control-manifest` 命名每个命名和预算规则的来源。
- **交接命名下一个关卡读取的每个步骤。** `/create-architecture` 的交接现在列出 `/architecture-review`，`/gate-check pre-production` 要求它，以及 `/create-control-manifest`。`/team-combat` 按 `modes.workflow` 确定其设计文档的大小，与 `/design-system` 一样——只在 `full` 时全部八个章节，在 `minimal` 时可选——并从 GDD 模板开始，包括 `## Summary`。`/brainstorm` 在更改制作人称为不现实的范围之前询问，而被阻止的代理的报告命名缺失了什么以及它预期在哪里。`/create-architecture` 要求你像每个其他章节一样批准其 API 边界，`/review-all-gdds` 报告它审查了现有 GDD 中的多少个并命名它无法读取的任何 GDD，`/team-live-ops` 在你批准主题之前不再开始经济设计，并说明当伦理标志阻止计划时该做什么，而 `/team-release` 在发布后阶段保留其 48 小时观察。
- **`/gate-check` 通过一个就绪的项目。** 总监被告诉对后续阶段的工作说“无”——Pre-Production 之前的架构、Production 之前的冲刺计划——并将其读为缺失；它现在作为“在 [阶段] 之前不预期”传递。四个阶段关卡审查判断进入阶段的就绪性，对照该关卡在你层级要求的工件。在 CONCERNS 时，你可以通过接受列出的风险来推进，关卡报告将其记录在 Accepted Risks 下；FAIL 或 NOT ASSESSED 绝不移动阶段。在 `workflow: minimal` 时，生产关卡不再要求 Vertical Slice——对当前构建的两个检查替换它（核心循环有趣，它端到端运行）——而技术设置关卡以其“不适用”注释通过。未游玩的 Vertical Slice 读为 NOT ASSESSED，而不是 FAIL，而在 `lean` 和 `solo` 时跳过的美术圣经签核不计为缺失。发布关卡不再要求源语言的本地化 QA 报告，读取最新的全范围安全审计，所以之后更窄的审计不能清除开放的 HIGH，并只命名 `/release-checklist` 作为发布检查清单。`technical-director` 和 `creative-director` 在写下决策之前询问，与 `producer` 一样。
- **发布等待发布关卡。** `/team-release` 可能在项目仍处于 Polish 时打标签和部署，之后推荐 `/gate-check release`。它现在在启动任何人之前停止，除非阶段读为 `Release`；无论如何继续需要显式覆盖，写入 go/no-go 记录。其 QA 步骤使用发布关卡的缺陷阈值（S1；在 `workflow: full` 时 S1–S3），而其代理各自写自己的签核文件——两个写到一个并可能互相覆盖。`/release-checklist` 从里程碑文件读取开放缺陷，该文件不列出任何；它读取 `production/qa/bugs/`，并在没有缺陷记录时说 NOT ASSESSED。`/launch-checklist` 从不询问只有人能确认的内容（值班、EULA、媒体密钥），所以它只能以 NOT ASSESSED 结束；它现在每个章节询问一次（是 / 否 / 尚未 / 不适用），所以 READY 和 CONDITIONAL 可达，并且在你批准写入之前不再创建 `production/releases/`。`/day-one-patch` 在 `lead-programmer` 更改代码之前询问一次，并用 `commands.test` 运行测试。`/hotfix` 按 `/bug-triage` 的方式定义 S1，并在 `commands.test` 未设置时记录 `Tests: NOT RUN`。`/localize` 只在 `workflow: full` 时要求每个翻译语言环境的 QA PASS 或 PASS WITH CONDITIONS（在 `standard` 时推荐），与关卡一样。`release-manager` 自己运行 `/patch-notes`，`community-manager` 遵循你项目的语气指南而不是其默认值，而 `devops-engineer` 不再问游戏代码架构问题。
- **QA 在每个 `qa.level` 工作。** `/team-qa` 在 `minimal` 时通过走查其验收标准覆盖没有测试的 Logic 故事，那里每个签核都以 NOT ASSESSED 结束；它在 QA 开始之前读取已存档的缺陷，所以开放的 S1 或 S2 事先已知，处理说 NOT ASSESSED 的冒烟报告，并为 `/team-qa sprint-3` 找到 `sprint-003.md`。`/test-evidence-review` 遵循 `qa.level`（在 `minimal` 时缺失的测试是 WAIVED），并从 `testing.strict` 取每个故事类型的关卡级别。`/bug-report verify` 运行你的 `commands.test`，并可以通过询问你是否游玩了重现步骤来验证没有测试覆盖的缺陷；`close` 显示关闭记录并在更改缺陷文件之前询问——它过去先写入。`qa-tester` 以 `/bug-report` 的格式写缺陷，所以 `/bug-triage` 和 `/milestone-review` 计算它们。没有缺陷文件的 `/bug-triage` 以裁决结束，而 `/milestone-review` 将覆盖的 OFF TRACK 称为 CONDITIONAL GO。
- **故事、ADR 和冲刺一致。** `/dev-story` 将 `in_progress` 写入 `sprint-status.yaml`，没有其他东西读取它；它现在写入 `in-progress`，而在未完成的运行之后，检查点说恢复 `/dev-story`，而不是“下一步：/story-done”。在 `workflow: full` 时，带 `ADR: N/A` 的故事不再阻止 `/dev-story`；Deprecated 或 Superseded ADR 现在阻止故事，命名其后继。`/architecture-decision accept` 找到它应该解除阻止的被阻止故事——它搜索 `/create-stories` 从不写入的状态形式。`/story-done` 从与 `/help` 相同的列表中选择下一个故事，并询问你行为标准，而不是从代码读取它们。`/code-review` 可能批准其 ADR 无法读取的代码；那现在是 NOT ASSESSED。`/scope-check` 和 `/sprint-status` 读取 `/sprint-plan` 写的三位数冲刺名称，而 `/propagate-design-change` 说明它如何找到 Foundation 层 ADR。
- **团队技能说明它们做了什么。** `/team-polish` 让 `performance-analyst` 修复其自己的代理文件禁止它写的代码；其报告现在是优化列表，每项有一个所有者，`engine-programmer`（添加到 `small` 和 `studio` 集合）和 `tools-programmer` 在一次性询问整个集合后实现它，而在 `individual` 时列表交给 `/dev-story`。团队技能说总监“仍在阶段关卡启动”，但没有一个这样做；阶段关卡现在是流水线列出的决策点，在每个自动化模式中。`/team-audio`、`/team-level`、`/team-live-ops` 和 `/team-ui` 在它们说 `[path]` 的地方为每个代理命名一个工作文件。`/team-audio` 将声音圣经保存在 `design/audio/sound-bible.md`，在 GDD 检查之外。`/team-combat`、`/team-audio`、`/team-narrative` 和 `/team-ui` 在检查无法运行时不再以简单的 COMPLETE 结束：裁决命名它（`COMPLETE — engine validation NOT ASSESSED (…)`）。“ADR is Proposed”阻止项指向 `/architecture-decision accept`。
- **`/security-audit` 报告保留其发现。** 报告按范围命名（`security-audit-[date]-[scope].md`），所以同一天的 `quick` 运行不再覆盖完整审计。`security-engineer` 得到一个固定简报，说明每个发现都从其表格评级——它可能带着已评级的发现到达——而审计没有来源的类别（Unity 和 Unreal 上的常见情况）被命名并说明如何修复。凭据扫描还捕获 `ApiKey`、`sk_live_…` 和每个引擎的日志调用。
- **设计技能在你所在的路径上完成。** `/art-bible` 在美术圣经的标题中记录跳过的签核（`SKIPPED [date] — [mode] mode`），所以生产关卡找到它；在 `art-director` 和 `technical-artist` 对资源标准不一致时询问你，与它对 UX 已经做的一样；而在 `workflow: minimal` 时交给 `/create-stories` 和 `/dev-story`，而不是 GDD 和架构。`/prototype` 命名 minimal 路线，并对无人游玩过的构建报告 NOT ASSESSED。`/adopt` 在 `minimal` 时对照其模板审计简报，并说明 Concept 没有关卡可运行。`/tech-debt add` 在追加之前检查登记册是否有匹配条目。`/ux-review` 对 HUD 规范将 Pattern Library 标记为 N/A 而不是 NOT ASSESSED，而 UX 模板带有它选择检查清单所依据的 `Template` 行。`/ux-design`、`ux-designer` 和可访问性模板在谁设置可访问性层级上一致。
- **`/skill-test` 在每个模式中以相同方式判断。** 类别模式对 NOT ASSESSED 的排名与静态和规范模式不同，并从 `category all` 中丢弃目录中缺失的技能；无法解析的 frontmatter 现在是 NON-COMPLIANT，而代理从 `.claude/agents/` 列出。规范模板使用规范使用的标题。
- **技能流程图显示每个步骤在其阶段中。** 发布准备（`/security-audit`、`/localize qa`、`/release-checklist`、`/changelog`、`/patch-notes`）位于 Polish，在检查它的发布关卡之前，而测试框架和可访问性规范位于 Technical Setup，在 `full` 时要求它们的关卡之前。五个输出路径现在匹配技能写入的内容，而效果映射命名读取 `project.stage`、`commands.test`、`testing.strict` 和 `qa.level` 的技能，以及写入阶段的技能。
- **团队技能明确说明它们不运行总监关卡。** 所有九个中的 `review_mode` 注释仍说 `lean` 运行四个总监阶段关卡，尽管没有团队流水线有。
- **跳过代理的团队流水线以 BLOCKED 结束。** 选择“跳过此代理并记录缺口”让其他阶段运行，但裁决命名缺口，而不是读为 COMPLETE。
- **`/code-review` 不再读为将 `NO ADRS FOUND` 排在批准之上。** 该排名句子属于 NOT ASSESSED。
- **接受 ADR 只解除等待它的故事的阻止。** 仍在被取代 ADR 上的故事，该 ADR 命名新 ADR 为其后继，保持 Blocked。该故事的建议现在说编辑其 ADR 字段——`/create-stories` 从不重写现有故事——而效果映射将 `Deprecated` 和 `Superseded` ADR 列为阻止，与技能一样。
- **更小的缺口已关闭。** `/setup-engine` 在写入新的引擎 `VERSION.md` 之前询问；`/release-checklist` 的报告说明其 TODO/FIXME/HACK 计数覆盖多少个文件；`/team-combat` 定义 NEEDS WORK；`/team-live-ops` 在写入内容之前等待两个并行阶段；`/map-systems` 在被拒绝的边界审查后显示修订后的地图；`/review-all-gdds` 标记矛盾的两个 GDD，并在其 `Not read:` 行命名存在但为空的 GDD；拒绝 `/architecture-decision` 的改造不写入任何内容。
- **代理陈述它们过去留为隐含的内容。** performance-analyst 将代码质量权衡升级到 technical-director；release-manager 根据你给的日期安排；sound-designer 规范列出衰减细节；Godot GDExtension 专家重定向 GDScript 和着色器工作，并列出升级的重建步骤；GDScript 专家在将代码移到 GDExtension 之前要求分析器证据；network-programmer 只用网络侧契约回答托管问题；technical-artist 命名粒子特定的减少。

Windows 上的每个引擎命令在写下之前都在 Godot 4.6.1（gdUnit4 6.1.3）、Unity 6000.3.23f1 和 Unreal Engine 5.7 上运行过，而 Godot 和 Unreal CI 模板在 GitHub Actions 上运行过。Linux 和 macOS 的 Unreal 命令、Unity CI 模板和 Unity 程序集定义指导是按其文档检查的，没有运行。在 Claude Code 2.1.281 到 2.1.284 上检查，在 Windows、Linux（bash 5 和 3.2）和 macOS 上。**如果你在 1.1.0 或 1.1.1 上运行了 `/setup-engine`**，你的 `project.yaml` 仍持有旧的测试和构建命令——[UPGRADING.md](UPGRADING.md#v111--v112) 列出了要更改的内容。

---

## [1.1.1] — 2026-09-24

**技能和代理在自动模式之外再次工作。** 这是针对 [#128](https://github.com/Donchitos/Claude-Code-Game-Studios/issues/128) 的修复版本。

### 修复

- **技能不再在开始之前中止。** 在 1.1.0 中，每个读取你配置的技能都以一个 shell 命令开始，除非显式批准，Claude Code 拒绝运行它。在 Claude Code Game Studios 随附的权限模式（`default`）中，74 个技能中的 66 个在做任何事之前停止，从你项目的任何子目录，以及每当 Claude 自行调用技能时——在自动模式下也如此。每个技能现在将配置查找作为一条普通命令运行，并在其自己的 frontmatter 中预先批准恰好该命令。其他任何内容都不被批准。
- **`game-designer` 和 `creative-director` 再次启动。** 两者都预加载技能，所以中止的命令在启动时阻止它们，并显示 `Shell command permission check failed … Contains expansion`。它们保留预加载的技能，仍然没有 shell 访问权限。
- **技能从任何文件夹找到 `project.yaml`。** 在 `src/` 或 `design/` 内启动的会话中运行的技能现在读取项目的 `project.yaml`，而不是什么都不读。Claude Code 本身仍然只在项目根目录启动时加载项目的钩子、拒绝规则和权限模式。
- **`/changelog` 在还没有提交的仓库中工作。**

在 Claude Code 2.1.277 和 2.1.281 上检查，在每个权限模式中，从项目根目录和子目录。如果你写自己的，请参阅 `.claude/docs/config-resolution.md` 了解每个技能的配置行必须采取的形式。

---

## [1.1.0] — 2026-09-23

**一个配置文件，以及一个你选择的流程权重——一个你能看到并调整的权重，而不是你在设置时回答一次就忘记的问题。** 一个单人游戏 jam 和一个工作室制作不再必须承担相同的开销。

### 新增

- **会话以先询问后写入模式开始。** Claude Code Game Studios 在项目设置中将 Claude Code 的权限模式设置为 `default`，所以在项目根目录启动的终端会话在写入之前询问，即使你自己的 Claude Code 配置在自动接受模式下运行。它只设置起始模式：恢复会话、会话中途切换模式、VS Code 扩展和 Desktop 应用仍然可以让你处于另一个模式。`.claude/docs/setup-requirements.md` 列出了它们，以及如何更改起始模式。

- **`project.yaml`——你项目配置的一个地方。** 引擎、命名约定、专家和流程设置都在这里。它替换了过去在它们之间持有这些内容的三个单独文件。

- **`project.local.yaml`——你的个人设置，不是你的团队的。** Git 忽略它，所以你可以在自己的机器上运行更精简的审查或更少的确认，而不为其他任何人更改任何东西。

- **`modes.rigor`——一个问题而不是六个。** 设置 `minimal`、`standard` 或 `full`，它会一次配置六个底层设置。你仍然可以覆盖任何单个设置；其余保持在 rigor 放置它们的地方。
  - **`minimal`**——不要求设计文档，简洁写作，轻量测试证据。从设置到运行代码的最快路线。
  - **`standard`**——5 个必需设计章节，平衡深度。
  - **`full`**——全部 8 个设计章节，详尽文档，每个故事都有完整测试证据。

- **每系统例外。** 一个系统可以比项目其余部分被要求更高的标准——你的战斗系统可以要求完整处理，而其他一切保持轻量。例外只能使要求更严格，绝不更宽松。

- **一个真正的 jam 路径，而不是关闭开关的完整流水线。** `minimal` 现在基于一份有六个字段的一页纸游戏简报，替换 30 章节的概念文档、系统分解和每系统设计文档。到运行代码的四步：选择你的引擎 → 写简报 → `/create-stories` → `/dev-story`。在 Godot 上，`/setup-engine` 现在还会创建引擎打开这些步骤产生的内容所需的 `project.godot`——在它这样做之前，该路径交付了真实的源文件，但没有项目来加载它们，而上面的说法并不真实。**Unity 和 Unreal 项目仍然必须首先在它们自己的编辑器中创建**；Claude Code Game Studios 不会伪造一个，因为它无法获取那些文件应包含的内容。

- **`modes.review_mode`**——有多少总监代理审查你的工作。**在 `team-*` 编排器上，`full` 和 `lean` 目前行为相同。** 那九个技能只调用阶段关卡审查者，而 `lean` 被定义为“跳过不是阶段关卡的总监关卡”——所以它没有可跳过的。`solo` 确实不同：它完全关闭总监关卡。在其他地方（设计和架构审查），三个层级都如所述不同。
- **`modes.automation`**——在事情发生之前你被要求确认的频率。在 `autonomous` 模式下，决策被写入日志而不是打断你。你总是可以列出必须询问的类别。**四个技能故意忽略此设置并总是询问：** `/setup-engine`、`/gate-check`、`/hotfix` 和 `/day-one-patch`——引擎选择是一次性的不可逆决策，无人读取的关卡裁决使关卡失效，而两个发布技能需要显式签核。完整列表和原因见 `.claude/docs/automation-modes.md`。
- **`qa.level`**——故事完成之前需要多少测试证据。
- **`docs.density`**——书面章节的深度。
- **`team.size`**——默认参与哪些代理。只影响审查深度；它从不改变故事必须交付的内容。
- **`testing.strict` 按测试类型**——逻辑故事可以因失败的测试而阻止，而视觉故事保持建议性。

- **`/settings`**——查看你的有效配置、检查一个值或更改它。`/settings --local` 写入你的个人文件。当更改会被其他东西覆盖时它会警告你。

- **`/start` 重做**——事先询问它需要的一切，并一次写入完整配置，而不是将问题分散到后续步骤。

- **现有项目的迁移工具。** 一个转换器将 v1.0 项目移到 `project.yaml`。它默认预览，只有在证明每个值都存活后才删除旧文件，如果任何东西缺失就什么都不删除。`/adopt` 发现较旧的项目并为你运行它，而如果你有旧配置文件且没有 `project.yaml`，会话开始时会得到提醒。

- **关于你的项目需要多少流程的建议。** 描述你正在制作的游戏，Claude Code Game Studios 会建议一个级别，而不是要求你猜测“standard”对周末 jam 与两年制作意味着什么。

### 变更

- **Claude 不再自行启动四个有风险的命令。** `/hotfix`、`/day-one-patch`、`/dev-story` 和 `/story-done` 现在只在你输入时运行。它们绕过冲刺流程、修补已发布的构建、写游戏代码并关闭故事——这些都不应该因为对话漂移到主题附近而开始。其他一切仍然像以前一样被建议。
- **引擎专家只能将工作交给它们自己的子专家。** Godot、Unity 和 Unreal 专家现在被限制在各自下面的四个子专家。以前它们中的任何一个都可以调用工作室中的任何代理。这已经是文档化的规则；现在它被强制执行而不是被信任。
- **十五个从不委托的代理不再能。** 它们携带了启动其他代理的能力，但从未使用。

- **轻量现在是默认值，而不仅是推荐。** `modes.rigor` 默认为 `minimal` 而不是 `standard`，所以从不打开 `/settings` 的项目得到快速路径：一页纸简报而不是完整设计流水线、简洁写作、轻量测试证据、没有总监审查面板。我们改变这一点是因为我们测量了旧默认值。以两种方式构建，较重的层级到达运行代码的花费多几倍，没有产生更好的结果，而当别人接手项目时也没有回报。它不是在买更多；它在买我们无法检测到的任何东西。如果你的项目超出轻量路径，`/help` 和 `/gate-check` 会说明，而 `/settings modes.rigor=standard` 是一条命令。已经显式设置 `rigor` 的项目完全不受影响。
- **设置默认引导轻量。** `/start` 现在为新项目推荐 minimal、引导路径，所以你落在轻量的地方，并在需要时升级。
- **设置询问你的游戏，而不是框架。** 问题是“什么最能描述你正在构建的东西？”——一个游戏 jam、一个聚焦的项目、某个系统繁重的东西——而不是“你想要多少流程？”
- **你的流程级别总是可见。** 状态行在你的项目阶段旁边显示它，例如 `Concept · minimal`。
- **建议是双向的。** `/help` 可以建议随着项目成长而收紧，而不仅是在你听起来不堪重负时放松。
- **进入 Production 提供一次检查**，询问你在开始时选择的级别是否仍然适合。这是一个建议——它从不改变裁决。
- **`team.size: solo` 现在是 `team.size: individual`**，所以它不会与 `review_mode: solo` 混淆，后者意味着不同的东西。
- **你的会话中花在框架本身上的更少。** 每回合开销的大约 40% 被移除，为你的实际游戏留下更多空间。
- **在 `/clear` 或 `/compact` 之后接手更可靠。** 你的会话检查点现在是会话笔记的一个定义部分，而不是一个不断增长的文件，所以返回的内容每次都相同，并为实际工作留下更多空间。较旧的笔记可以被归档而不丢失任何东西。

### 修复

- **Unity 和 Unreal 项目在静默跳过三个提交和会话检查。** 寻找硬编码游戏玩法值、无主 TODO、未记录的游戏玩法系统和缺失架构文档的钩子都搜索 `src/`——这是 Godot 保存代码的地方。Unity 将其保存在 `Assets/`，Unreal 在 `Source/`，所以在那些引擎上搜索没有匹配任何东西，每个检查都安静地什么也不做，而结果与干净的通过无法区分。它们现在从你的引擎解析代码根，如果它们无法确定你的代码在哪里，它们会说明，而不是报告没有找到任何东西。

- **Godot C# 项目现在可以将 C# 工作交给 C# 专家。** Godot 专家只列出了其四个子专家中的三个，使 `godot-csharp-specialist` 不可达——即使设置将每个 `.cs` 文件路由到它。如果你选择了 C# 或 Both，你的游戏代码没有专家路径。
- **README 中的规则徽章说 11。有 13 个。**

- **`/hotfix` 现在在接触代码之前得到你的批准。** 它过去先实现修复，然后收集批准。
- **`/sprint-plan` 不再承诺你的设置跳过的审查步骤。** 它现在说明哪些审查在哪些级别运行。
- **`/story-done` 在自动模式下不再能关闭验收标准失败的故事。** 保障存在但无法到达。
- **`/settings` 不再将 rigor 派生的值显示为“锁定”**，这读为“你不能更改这个”，而你可以。
- **`/design-system` 在要求更少的级别不再坚持 8 个设计章节。**
- **`/localize`** 指向一个不存在的命令。
- **`/team-narrative`** 将两个阶段一起运行，它们之间没有检查点。
- **升级说明不再为与模板不共享历史的项目建议在每个文件上冲突的合并。**
- **升级说明现在告诉你要先检查你自己的自定义。** 替换框架会覆盖你对它也随附的任何文件的编辑——尤其是代理定义和钩子注册。步骤向你展示如何在开始之前找到它们，以及如何保留你想要的。
- **对未更改的工作重新运行审查现在提供跳过它**，而不是以完整成本重复整个事情。
- **几个文档化的设置安静地什么也不做。** 它们看起来正确，但没有匹配任何东西。
- **Jam 和原型项目不再被警告它们从未打算写的设计文档章节。** 检查现在尊重你选择的级别。
- **两个文件检查在 Windows 上安静地什么也不做。** 它们运行、什么也没找到并报告成功。它们现在工作。
- **通过阶段关卡可以实际推进你的项目阶段。** `/gate-check` 到达正确的裁决但无法记录它。
- **`/bug-report` 现在可以运行测试**，它一直说它会。
- **提交游戏玩法代码不再在警告旁边打印一墙原始搜索输出。**
- **状态行可以显示你正在做什么**——史诗、功能和任务的面包屑在文档中被描述，但从未实际出现。
- **修复了 Unity 参考文档中的损坏链接。**

### 移除

- **捆绑的示例游戏和示例会话记录。** 它们描述了一个与当前工作流不匹配的项目。如果你想要它们，两者都可以从 git 历史中恢复。

### 弃用

- `production/stage.txt`、`production/review-mode.txt` 和 `.claude/docs/technical-preferences.md` 被 `project.yaml` 取代。**保留它们不会破坏任何东西**——当 `project.yaml` 没有值时它们仍然被读取。当你准备好退役前两个时，用 `--finalize` 运行迁移脚本。第三个被故意保留：它仍然持有你的 Forbidden Patterns 和 Allowed Libraries，它们还没有 `project.yaml` 等价物。

### 已知限制

- **Windows 是已验证的平台。** 一切都在 Windows 上检查过。macOS 和 Linux 应该工作但尚未确认。
- **没有编译 Unity 或 Unreal 项目。** 两个引擎的配置、路由和文档都被验证，但这里没有任何东西在任一引擎中构建或启动真实项目。
- **一些引擎参考细节被标记为未验证而不是猜测。** 当版本号或 API 细节无法从真实来源确认时，它被就地标记，而不是用看似合理的东西填充。你会在重要的地方看到该标记。

### 还不做任何事情的设置

这六个被文档化并接受，但没有东西读取它们。**今天设置一个没有效果。** `/settings` 在你查看或更改一个时会说明，所以你不会配置某个东西并期望结果：

`accessibility.target` · `cadence.sprint_length` · `cadence.milestone_length` ·
`strict_gate_checks` · `project.kind` · `features.token_budget_warn_at`

---

## 更早的发布

对于 v1.0 及更早版本，请参阅 [UPGRADING.md](UPGRADING.md) 中的版本历史——每个发布都有其在发布时写的自己的“What Changed”章节。
