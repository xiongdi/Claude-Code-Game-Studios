---
name: patch-notes
description: "Player-facing patch notes from git history and changelogs. Translates developer language into player communication."
argument-hint: "[version] [--style brief|detailed|full]"
user-invocable: true
allowed-tools: Read, Glob, Grep, Write, Bash(bash "*/.claude/skills/patch-notes/../../hooks/yaml-helper.sh" resolve_config *), Bash(git log *)
model: sonnet
---

!`bash "${CLAUDE_SKILL_DIR}/../../hooks/yaml-helper.sh" resolve_config --keys automation`

**自动化模式**：解析 `modes.automation`（`project.local.yaml` →
`project.yaml` → 默认 `collaborative`）。每次 `AskUserQuestion` 调用和
每次文件写入都遵循 `.claude/docs/automation-modes.md`
（collaborative 始终询问 · guided 仅重大事项询问 · autonomous 记录并继续；
`automation_always_ask` 类别始终提示）。

# 补丁说明

## 来源检查——在读取任何历史记录之前

**确认你即将读取的历史记录属于本游戏。** 在阶段 2 之前运行此检查，若失败则停止。

1. 采样最近的日志：`git log --oneline -20`。**如果日志为空或 git 不可用，跳过此检查**——没有可分类的内容，阶段 2 的无变更日志数据分支是正确的停止点。
2. **逐一分类范围内的每个提交**，归入以下恰好一类：
   - **游戏**——改变玩家所玩的游戏：机制、内容、平衡、美术、音频、UI，或其中任何一项的缺陷。
   - **框架 / 维护**——改变 Claude Code Game Studios 本身或项目工具链：主题涉及技能、钩子、代理、测试计划、CI、框架自身的文档。**从面向玩家的说明中排除，但不是停止的理由。**
   - **不明确**——视为框架。无法确信归类的提交，不应作为撰写玩家文案的依据。
3. 然后根据计数决定：
   - **至少有一个游戏提交** → 继续，**仅**使用这些提交。说明你使用了多少个（共多少个），以便读者看到筛选确实执行了。
   - **零个游戏提交** → 使用下面的消息停止，并给出计数（共多少个中 0 个），以便读者看到筛选确实执行了。

> **逐个提交筛选；不要仅仅因为仓库包含维护工作就停止。**
> 每个基于此框架构建的项目都会积累涉及钩子、CI 和技能的提交——游戏仓库*就是*框架仓库，因此仓库级别的停止几乎会在每个真实项目上触发。危险不在于此类提交*存在*；而在于它们被**渲染成面向玩家的文案**。排除它们恰好解决了这个问题，而仓库级别的停止则不能。

在继续之前，以低成本方式加以佐证：游戏提交应提及出现在 `design/` 和代码根目录（`src/`、`Assets/` 或 `Source/`）中的系统。如果它们提及这些目录从未提到的产品，那才是真正的错误历史信号——停止。

如果范围内**没有**任何提交属于本游戏，请说明并停止：

> "此仓库中的 git 历史记录似乎不属于 [game]：最近的 [N] 个提交中有 0 个是游戏提交。最近的
> 提交描述的是 [它们实际描述的内容]。我无法据此生成发布说明——请指向正确的历史记录，或直接提供变更列表。"

结论：**BLOCKED**——在此停止，不生成说明。

**为什么这是硬性停止而非警告。** 框架内部的提交被渲染成玩家文案后，读起来就像真实的变更：一个会话钩子超时变成了*"修复了上次会话的进度可能在启动时丢失的问题"*，而该游戏**根本没有存档系统**。这段文案流畅、可信，却完全虚假。读者无法分辨；只有此检查可以。

---

## 阶段 1：解析参数

- `version`：要为其生成说明的发布版本（例如 `1.2.0`）
- `--style`：输出风格——`brief`（要点列表）、`detailed`（带上下文）、`full`（带开发者评论）。默认：`detailed`。

如果未提供版本，请在继续之前询问用户。

---

## 阶段 2：收集变更数据

- 读取 `docs/CHANGELOG.md` 中该版本的条目（即 `/write-changelog` 写入的变更日志），如果存在的话
- 作为后备，在上一发布标签与当前标签/HEAD 之间运行 `git log`
- 读取 `production/sprints/` 中的冲刺回顾以获取上下文
- 读取 `design/balance/` 中的任何平衡变更文档
- 读取 QA 的缺陷修复记录（如果可用）

**如果没有可用的变更日志数据**（`docs/CHANGELOG.md` 中没有该版本的条目，且 git log 为空或不可用）：

> "未找到 [version] 的变更日志数据。请先运行 `/write-changelog [version]` 生成
> 内部变更日志，然后重新运行 `/patch-notes [version]`。"

结论：**BLOCKED**——在此停止，不生成说明。

---

## 阶段 2b：检测语气指南和模板

**语气指南检测**——在起草说明之前，检查写作风格指导：

1. 检查 `.claude/docs/technical-preferences.md` 中是否有任何 "tone"、"voice" 或 "style"
   字段或章节。
2. 检查 `docs/PATCH-NOTES-STYLE.md`（如果存在）。
3. 检查 `design/community/tone-guide.md`（如果存在）。
4. 如果任何来源包含语气/声音/风格说明，提取它们并应用于
   所生成说明的语言和框架。
5. 如果任何地方都未找到语气指导，默认使用：
   对玩家友好、非技术性的语言；热情但不夸张；
   聚焦于玩家的体验，而非开发者的改动。

**模板检测**——检查是否存在补丁说明模板：

1. 用 Glob 查找 `docs/patch-notes-template.md` 和 `.claude/docs/templates/patch-notes-template.md`。
2. 如果在任一位置找到，读取它，并在阶段 4 中将其用作输出结构，
   而不是内置风格模板（Brief / Detailed / Full）。用分类后的数据填充
   模板的各个章节，将每个类别映射到含义相同的模板章节（新内容 → 其新功能章节，
   缺陷修复 → 其修复章节）；没有匹配章节的类别归入最接近的章节，
   绝不丢弃。保持模板的页眉和页脚文本原样。在输出中说明使用了哪个模板——
   并且，当传入 `--style` 时，说明模板替换了它。
3. 如果未找到，使用阶段 4 中定义的内置风格模板。

---

## 阶段 3：分类与翻译

将所有变更归入面向玩家的类别：

- **新内容**：新功能、地图、角色、物品、模式
- **玩法变更**：平衡调整、机制变更、进度变更
- **体验优化**：UI 改进、便利功能、无障碍
- **缺陷修复**：按系统分组（战斗、UI、网络等）
- **性能**：玩家可能注意到的优化改进
- **已知问题**：对未解决问题的透明说明

将开发者语言翻译为玩家语言：

- "Refactored damage calculation pipeline" → "Improved hit detection accuracy"
- "Fixed null reference in inventory manager" → "Fixed a crash when opening inventory"
- "Reduced GC allocations in combat loop" → "Improved combat performance"
- 移除不影响玩家的纯内部变更
- 保留平衡变更的具体数值（伤害：50 → 45）

---

## 阶段 4：生成补丁说明

### 简要风格
```markdown
# Patch [Version] — [Title]

**New**
- [Feature 1]
- [Feature 2]

**Changes**
- [Balance/mechanic change with before → after values]

**Fixes**
- [Bug fix 1]
- [Bug fix 2]

**Known Issues**
- [Issue 1]
```

### 详细风格
```markdown
# Patch [Version] — [Title]
*[Date]*

## Highlights
[1-2 sentence summary of the most exciting changes]

## New Content
### [Feature Name]
[2-3 sentences describing the feature and why players should be excited]

## Gameplay Changes
### Balance
| Change | Before | After | Reason |
| ---- | ---- | ---- | ---- |
| [Item/ability] | [old value] | [new value] | [brief rationale] |

### Mechanics
- **[Change]**: [explanation of what changed and why]

## Quality of Life
- [Improvement with context]

## Bug Fixes
### Combat
- Fixed [description of what players experienced]

### UI
- Fixed [description]

### Networking
- Fixed [description]

## Performance
- [Improvement players will notice]

## Known Issues
- [Issue and workaround if available]
```

### 完整风格
包含详细风格的所有内容，外加：
```markdown
## Developer Commentary
### [Topic]
> [Developer insight into a major change — why it was made, what was considered,
> what the team learned. Written in first-person team voice.]
```

---

## 阶段 5：审查输出

检查生成的说明是否存在以下问题：

- 没有内部术语（用玩家友好的语言替换技术术语）
- 没有对内部系统、工单或冲刺编号的引用
- 平衡变更包含变更前/后的数值
- 缺陷修复描述玩家的体验，而非技术原因
- 语气符合游戏的声音（根据游戏风格调整正式程度）

---

## 阶段 6：保存补丁说明

向用户呈现完成的补丁说明，并附上：按类别统计的变更数量，以及被排除的任何内部变更（供审查）。

询问："我可以将这些补丁说明写入 `docs/patch-notes/[version].md`，并将
存档副本写入 `production/releases/[version]/patch-notes.md` 吗？"

如果同意，写入两个文件，必要时创建目录。
如果不同意，不写入任何内容。

---

## 阶段 7：后续步骤

结论：**COMPLETE**——补丁说明已生成并保存。（如果写入被拒绝：结论：**COMPLETE**——补丁说明已生成并展示，未保存。）

- 运行 `/release-checklist` 以验证发布前满足所有其他发布关卡。
- 在公开发布之前，将补丁说明草稿分享给 community-manager 进行语气审查。
