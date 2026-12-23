---
name: write-changelog
description: "Writes a changelog from git commits and sprint data. Use for an internal or player-facing one."
argument-hint: "[version|sprint-number]"
user-invocable: true
allowed-tools: Read, Glob, Grep, Write, Edit, Bash(bash "*/.claude/skills/write-changelog/../../hooks/yaml-helper.sh" resolve_config *), Bash(git log *), Bash(git tag --list*), Bash(git rev-parse *)
model: sonnet
---

!`bash "${CLAUDE_SKILL_DIR}/../../hooks/yaml-helper.sh" resolve_config --keys automation`

**自动化模式**：解析 `modes.automation`（`project.local.yaml` →
`project.yaml` → 默认 `collaborative`）。每个问题和
每次文件写入都遵循 `.claude/docs/automation-modes.md`
（collaborative 始终询问 · guided 仅重大事项询问 · autonomous 记录并继续；
`automation_always_ask` 类别始终提示）。

# 更新日志

## 近期历史

近期提交：

!`git log --oneline -30 2>/dev/null || true`

近期标签（最新在前）：

!`git tag --list --sort=-v:refname 2>/dev/null | head -5`

## 来源检查——在信任上述历史之前

**上述提交可能并不属于本游戏。** 本技能的历史区块会在正文运行*之前*自动解析，
因此读取已经发生——这项检查决定的是该输出是否可用，而不是是否去获取它。

1. 读取上方注入的提交主题。**如果一条都没有——日志为空或 git 不可用——跳过此检查**：
   没有需要分类的内容，Phase 1 的无历史分支就是正确的停止点。
2. **将每一条分类**为 **Game**（机制、内容、平衡、美术、音频、
   UI，或这些方面的缺陷）、**Framework / maintenance**（主题涉及技能、
   钩子、代理、测试计划、CI 或框架自身的文档），或 **Unclear**
   ——并将 Unclear 视为 Framework。
3. 根据数量决定：
   - **至少有一条 Game 提交** → 仅使用这些提交继续，并说明你使用了
     多少条（共多少条）。
   - **零条 Game 提交** → 停止，使用下面的消息。

> **逐条提交过滤；包含维护工作的仓库并不是错误的仓库。**
> 本框架上的每个项目都会积累涉及钩子、CI 和
> 技能的提交——游戏仓库*就是*框架仓库，因此因这些提交而停止会在几乎每个真实项目上触发。
> 真正的危害是这些提交变成发布文案，
> 排除它们恰好能防止这一点。
>
> 此规则有意与 `/patch-notes` 的规则保持一致——两者为不同受众读取
> 同一份历史，它们绝不能对这份历史属于谁产生分歧。请同时修改两者。

真正的错误历史信号有所不同：Game 提交中提到的产品名称，
`design/` 和代码根目录（`src/`、`Assets/` 或 `Source/`）从未提及。如果
看到这种情况，请停止。

如果该范围内**没有**任何提交属于本游戏，请说明并停止：

> "此仓库中的 git 历史似乎不属于 [game]：[N] 条近期提交中有 0 条
> 是 Game 提交。近期
> 提交描述的是 [它们实际描述的内容]。我无法据此生成更新日志
> ——请指向正确的历史，或直接提供变更列表。"

结论：**BLOCKED** —— 在此停止，不生成更新日志。

**为什么这是硬性停止而非警告。** 将框架内部提交渲染为玩家文案会读起来像真实变更：
会话钩子超时变成*"修复了上次会话的进度可能在启动时丢失的问题"*，而该游戏
**没有存档系统**。那段文案流畅、可信，却完全虚假。读者无法分辨；
只有这项检查能分辨。

**不要把前导内容的存在当作证据。** 注入的输出意味着命令运行了，
绝不意味着其主题属于你的游戏。

---

两个区块都在本技能运行前解析完成。请将它们作为 Phase 2 的起点，
而不是重新运行相同的命令。

---

## Phase 1：解析参数

读取参数以获取目标版本或冲刺编号。如果给出了版本，则使用对应的 git 标签。如果给出了冲刺编号，则使用该冲刺的日期范围。

验证仓库已初始化：运行 `git rev-parse --is-inside-work-tree` 以确认 git 可用。如果不是 git 仓库，请告知用户并优雅中止。

**如果没有可读取的历史**——不是 git 仓库，或尚无提交：

> "未找到 git 历史。更新日志由提交构建——请先提交工作，
> 或直接提供变更列表。"

结论：**BLOCKED** —— 在此停止，不生成更新日志。

---

## Phase 2：收集变更数据

读取自上一个标签或发布以来的 git 日志：

```
git log --oneline [last-tag]..HEAD
```

如果不存在标签，请显式限定范围——`git log --oneline -n 100`。不要
回退到完整日志：在成熟的仓库上，那会有数千行，而更新日志只覆盖一个发布，
其中最旧的提交相关性最低。
如果 100 条提交回溯得不够远，请说明并请求起始引用，
而不是盲目扩大范围。

读取 `production/sprints/` 中相关时期的冲刺报告，以了解计划工作和变更背后的背景。

读取 `design/gdd/` 中在此期间实现的新功能的已完成设计文档。按章节读取：使用 Grep 工具（模式 `^#`，内容模式）找到所需标题，并用 offset 和 limit 读取这些范围。

---

## Phase 3：对变更分类

将每项变更归入以下类别之一：

- **New Features**：全新的游戏系统、模式或内容
- **Improvements**：对现有功能的增强、UX 改进、性能提升
- **Bug Fixes**：对损坏行为的修正
- **Balance Changes**：游戏数值、难度、经济系统的调整
- **Technical Debt / Refactoring**：对游戏代码的重构和清理，玩家看不到任何变化——提交说明称其重构、清理或整理，且未指明任何修复、功能或调优。仅用于内部更新日志；绝不出现在面向玩家的更新日志中
- **Known Issues**：团队已知但尚未解决的问题
- **Miscellaneous**：不符合上述类别的变更，或提交信息过于模糊而无法自信分类的提交

对每条提交，检查其信息是否包含任务 ID 或故事引用
（例如 `[STORY-123]`、`TR-`、`#NNN` 或类似内容）。统计缺少任何任务引用的提交数量，
并在 Phase 4 的 Metrics 部分以如下形式包含该数量：`Commits without task reference: [N]`。

---

## Phase 4：生成内部更新日志

```markdown
# Internal Changelog: [Version]
Date: [Date]
Sprint(s): [Sprint numbers covered]
Commits: [Count] ([first-hash]..[last-hash])

## New Features
- [Feature Name] -- [Technical description, affected systems]
  - Commits: [hash1], [hash2]
  - Owner: [who implemented it]
  - Design doc: [link if applicable]

## Improvements
- [Improvement] -- [What changed technically and why]
  - Commits: [hashes]
  - Owner: [who]

## Bug Fixes
- [BUG-ID] [Description of bug and root cause]
  - Fix: [What was changed]
  - Commits: [hashes]
  - Owner: [who]

## Balance Changes
- [What was tuned] -- [Old value -> New value] -- [Design intent]
  - Owner: [who]

## Technical Debt / Refactoring
- [What was cleaned up and why]
  - Commits: [hashes]

## Miscellaneous
- [Change that didn't fit other categories, or vague commit message]
  - Commits: [hashes]

## Known Issues
- [Issue description] -- [Severity] -- [ETA for fix if known]

## Metrics
- Total commits: [N]
- Files changed: [N]
- Lines added: [N]
- Lines removed: [N]
- Commits without task reference: [N]
```

---

## Phase 5：生成面向玩家的更新日志

```markdown
# What is New in [Version]

## New Features
- **[Feature Name]**: [Player-friendly description of what they can now do
  and why it is exciting. Focus on the experience, not the implementation.]

## Improvements
- **[What improved]**: [How this makes the game better for the player.
  Be specific but avoid jargon.]

## Bug Fixes
- Fixed an issue where [describe what the player experienced, not what was
  wrong in the code]
- Fixed [player-visible symptom]

## Balance Changes
- [What changed in player-understandable terms and the design intent.
  Example: "Healing potions now restore 50 HP (up from 30) -- we felt
  players needed more recovery options in late-game encounters."]

## Known Issues
- We are aware of [issue description in player terms] and are working on a
  fix. [Workaround if one exists.]

---
Thank you for playing! Your feedback helps us make the game better.
Report issues at [link].
```

---

## Phase 6：输出

向用户输出两份更新日志。内部更新日志是主要工作文档。面向玩家的更新日志在审核后即可发布到社区。

---

## Phase 7：提供文件写入

展示更新日志后，询问用户：

> "我可以将此更新日志写入 `docs/CHANGELOG.md` 吗？
> [A] 是，追加此条目（如果文件已存在，推荐此项）
> [B] 是，完全覆盖该文件
> [C] 否——我会手动复制"

- 询问前检查 `docs/CHANGELOG.md` 是否存在。如果存在，将推荐默认设为 **[A] 追加**。
- 如果用户选择 [A]：将新的内部更新日志条目追加到现有文件顶部
  （最新条目在前）。
- 如果用户选择 [B]：用新的更新日志覆盖该文件。
- 如果用户选择 [C]：在此停止，不写入。

写入成功后：结论：**CHANGELOG WRITTEN** —— 更新日志已保存到 `docs/CHANGELOG.md`。
如果用户拒绝：结论：**COMPLETE** —— 更新日志已生成。

---

## Phase 7：后续步骤

- 使用 `/patch-notes [version]` 生成用于公开发布的带样式、已保存版本。
- 在对外发布更新日志之前使用 `/release-checklist`。

### 指南

- 绝不在面向玩家的更新日志中暴露内部代码引用、文件路径或开发者姓名
- 将相关变更分组，而不是逐条列出单个提交
- 如果提交信息不清晰，请检查相关文件和冲刺数据以获取上下文
- 平衡变更应始终包含设计理由，而不仅仅是数值
- 已知问题应诚实——玩家欣赏透明度
- 如果 git 历史杂乱（合并提交、回滚、fixup 提交），请整理叙述，而不是逐条照搬每个提交
