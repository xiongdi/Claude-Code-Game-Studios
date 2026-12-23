# Studio Tests — Claude 指令

此文件夹是 Claude Code Game Studios 技能/智能体框架的质量保证层。它自成一体，与任何游戏项目分离。

## 关键文件

| 文件 | 用途 |
|------|---------|
| `catalog.yaml` | 所有 75 个技能和 49 个智能体的主注册表。包含类别、规范路径和上次测试跟踪字段。运行任何测试命令时始终先读取此文件。 |
| `quality-rubric.md` | 按类别划分的通过/失败指标。运行 `/skill-test category` 时，读取与技能类别匹配的 `###` 章节。 |
| `skills/[category]/[name].md` | 技能的行为规范——5 个或更多测试用例 + 协议合规性断言。 |
| `agents/[tier]/[name].md` | 智能体的行为规范——5 个或更多测试用例 + 协议合规性断言。 |
| `templates/skill-test-spec.md` | 用于编写新技能规范文件的模板。 |
| `templates/agent-test-spec.md` | 用于编写新智能体规范文件的模板。 |
| `results/` | 当保存结果时由 `/skill-test spec` 写入。未被 gitignore——将其添加到 `.gitignore` 以将结果排除在提交之外。 |

## 路径约定

- 技能规范：`studio-tests/skills/[category]/[name].md`
- 智能体规范：`studio-tests/agents/[tier]/[name].md`
- 目录：`studio-tests/catalog.yaml`
- 评分标准：`studio-tests/quality-rubric.md`

`catalog.yaml` 中的 `spec:` 字段是每个技能/智能体规范的权威路径。
始终读取它，而不是猜测路径。

## 技能类别

```
gate        → gate-check
review      → design-review, architecture-review, review-all-gdds
authoring   → design-system, quick-design, architecture-decision, art-bible,
              create-architecture, ux-design, ux-review
readiness   → story-readiness, story-done
pipeline    → create-epics, create-stories, dev-story, create-control-manifest,
              propagate-design-change, map-systems, vertical-slice
analysis    → consistency-check, balance-check, content-audit, code-review,
              tech-debt, scope-check, estimate, perf-profile, asset-audit,
              security-audit, test-evidence-review, test-flakiness
team        → team-combat, team-narrative, team-audio, team-level, team-ui,
              team-qa, team-release, team-polish, team-live-ops
sprint      → sprint-plan, sprint-status, milestone-review, retrospective,
              write-changelog, patch-notes
utility     → all remaining skills
```

## 智能体层级

```
directors      → creative-director, technical-director, producer, art-director
leads          → lead-programmer, narrative-director, audio-director, game-designer,
                 systems-designer, level-designer, qa-lead
specialists    → gameplay-programmer, engine-programmer, network-programmer,
                 ai-programmer, tools-programmer, ui-programmer, ux-designer,
                 technical-artist, sound-designer, performance-analyst, prototyper,
                 writer, world-builder
engine/godot   → godot-specialist, godot-gdscript-specialist, godot-csharp-specialist,
                 godot-shader-specialist, godot-gdextension-specialist
engine/unity   → unity-specialist, unity-ui-specialist, unity-shader-specialist,
                 unity-dots-specialist, unity-addressables-specialist
engine/unreal  → unreal-specialist, ue-gas-specialist, ue-replication-specialist,
                 ue-umg-specialist, ue-blueprint-specialist
operations     → devops-engineer, release-manager, live-ops-designer,
                 community-manager, analytics-engineer, economy-designer,
                 localization-lead
qa             → qa-tester, security-engineer, accessibility-specialist
```

层级是规范所在的目录。评分标准类别是智能体在 `catalog.yaml` 中的 `category:`，两者可能不同：`security-engineer` 和 `accessibility-specialist` 位于 `qa/` 中，但按 `specialist` 评级。

## 测试技能或智能体的工作流程

1. 读取 `catalog.yaml` 以获取 `spec:` 路径和 `category:`——技能从 `skills:` 条目获取，智能体从 `agents:` 条目获取
2. 读取位于 `.claude/skills/[name]/SKILL.md` 的技能及其 `references/` 文件夹中的每个文件，或读取位于 `.claude/agents/[name].md` 的智能体
3. 读取项目的 `CLAUDE.md` 及其通过 `@` 导入的文件：每个子智能体都会接收它们，因此其中陈述的规则（例如 `coordination-rules.md` 中的重定向）算作技能或智能体自身的规则
4. 读取位于 `spec:` 路径的规范
5. 评估规范的静态断言、每个用例的断言及其协议合规性列表
6. 提议将结果写入 `results/` 并更新 `catalog.yaml`

## 夹具默认值

每个技能规范在其用例上方都有一个 `## Fixture Defaults` 章节。用例的沙盒项目从以下 `project.yaml` 块开始：

```yaml
modes:
  rigor: minimal            # → workflow minimal, docs.density terse, qa.level minimal,
                            #   story_granularity coarse, review_mode solo, team.size individual
  automation: collaborative
```

- 用例的 Fixture 中指定的设置优先于该块，显式的子开关（`modes.workflow`、`modes.review_mode`、`qa.level`、……）优先于 `rigor` 预设（`.claude/docs/config-resolution.md` § Defaults）。
- 如果用例说明 `project.yaml` 未设置任何 `modes` 键，或者没有 `project.yaml`，则在不使用该块的情况下运行：它测试未设置的默认值。
- 除非用例指定，否则不存在 `project.local.yaml`。
- 如果用例的预期行为随某个设置而变化，则在其自己的 Fixture 中固定该设置并说明原因——例如 `modes.workflow: standard`（固定：未设置时解析为 minimal，后者建议进行下一次构建而不是冲刺）。

固定该块是为了使框架默认值的更改无法悄无声息地改变用例所测试的内容。当大多数用例需要某个默认值时，规范可以在其自己的章节中设置不同的默认值。

## 改进技能的工作流程

使用 `/skill-improve [name]`。它处理完整循环：
测试 → 诊断 → 提出修复 → 重写 → 重新测试 → 保留或回退。

## 规范有效性说明

此文件夹中的规范断言的是**正确**的行为，而不是技能或智能体当前所做的行为。失败的断言意味着技能或智能体是错误的，除非另有证明：修复它并重新运行，绝不要为了让断言通过而削弱它。
规范也可能出错——当规范断言的行为本身不正确时，应将规范修正为正确的行为，而不是修正为技能当前的行为。

## 此文件夹可删除

`.claude/` 中没有任何内容从此处导入，其他每个 Claude Code Game Studios 技能和智能体在没有它的情况下也能工作——但 `/skill-test` 和 `/skill-improve` 会按路径读取它。没有它时，`/skill-test static` 仍然有效，`/skill-test spec` 和 `/skill-test category` 停止工作，`/skill-test audit` 报告不存在目录，而 `/skill-improve` 跳过其类别检查（`README.md` 中的表格有详细信息）。
