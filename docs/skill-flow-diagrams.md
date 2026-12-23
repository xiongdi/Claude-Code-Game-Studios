# 技能流程图

展示技能如何在 7 个开发阶段之间串联的可视化地图。
这些图展示了每个技能之前和之后运行什么，以及它们之间流转哪些产物。

---

## 默认路径：最小严谨度（先做一个游戏）

`modes.rigor: minimal` 是默认值。主路径从一个可玩的游戏开始，而不是一个
引擎。一页纸的简报就是设计记录，其构建顺序就是计划，因此
没有史诗规划、冲刺或阶段门禁需要运行。下面的每个技能在任何层级仍然可以运行；
严谨度改变的是要求什么，而不是允许什么。`/next-step` 在
`minimal` 下遵循这条路线。

```
最小路径（modes.rigor: minimal — 默认值；无 /gate-check，阶段保持为 Concept）
  /prototype（"make me a game"）───────────────────────────────► design/game-brief.md（一页纸）
        │                                                          + prototypes/[name]/（可玩的浏览器游戏）
        ▼
  试玩 · 用平实的语言提出修改 ───────────────────────────────► 每项修改都会被检查、接受或撤销
        │
        ▼（你喜欢它）
  /prototype，说 "grow it" ───────────────────────────────────► 项目根目录下的 web 项目（engine: Web）
        │
        ▼（每次一个功能）
  向 /prototype 说出下一个功能 ──────────────────────────────► 构建完成，其涉及的部分被检查，
        │                                                        保留为一次提交或撤销
        │
        └── 下一个功能重复此过程；接近完成时使用 /cut

  仅在你要求时，或在 studio 模式下才创建故事：
  /create-stories → /dev-story ↔ /story-done（简报的构建顺序就是计划）

  支线：/setup-engine 用于 web 以外的引擎，或稍后使用 · /prototype --spike
  用于快速测试单个机制 · /brainstorm 用于尚无想法时
```

下面的概览是 `standard`/`full` 流水线。

---

## 完整流水线概览（从零到发布）

```
阶段 1：概念
  /start ──────────────────────────────────────────────────────► 路由到 A/B/C/D
  /brainstorm ──────────────────────────────────────────────────► design/gdd/game-concept.md
  /setup-engine ────────────────────────────────────────────────► project.yaml + CLAUDE.md
  /prototype [core-mechanic] ───────────────────────────────────► prototypes/[name]-concept/REPORT.md
        │ PROCEED                                                  （在编写 GDD 之前验证想法）
        ▼
  /design-review [game-concept.md] ────────────────────────────► 概念已验证
  /art-bible ──────────────────────────────────────────────────► design/art/art-bible.md
  /map-systems ────────────────────────────────────────────────► design/gdd/systems-index.md
  /gate-check ─────────────────────────────────────────────────► PASS → 进入 systems-design
        │
        ▼
阶段 2：系统设计
  /map-systems next ───────────────────────────────────────────► 选择下一个要设计的系统
        │
        ▼（对每个系统，按依赖顺序）
  /design-system [name] ──────────────────────────────────────► design/gdd/[system].md
  /design-review [system].md ─────────────────────────────────► 每个 GDD 的评审意见
        │
        ▼（所有 MVP GDD 完成后）
  /review-all-gdds ────────────────────────────────────────────► design/gdd/gdd-cross-review-[date].md
  /gate-check ─────────────────────────────────────────────────► PASS → 进入 technical-setup
        │
        ▼
阶段 3：技术设置
  /create-architecture ────────────────────────────────────────► docs/architecture/architecture.md
  /architecture-decision（×N）─────────────────────────────────► docs/architecture/[adr-nnn].md
  /architecture-review ────────────────────────────────────────► 评审报告 + docs/architecture/tr-registry.yaml
  /create-control-manifest ────────────────────────────────────► docs/architecture/control-manifest.md
  /test-setup ─────────────────────────────────────────────────► 测试框架 + CI/CD 流水线
  /test-helpers ───────────────────────────────────────────────► tests/helpers/（引擎专用库）
  /ux-design accessibility ─────────────────────────────────────► design/accessibility-requirements.md
  /ux-design patterns ──────────────────────────────────────────► design/ux/interaction-patterns.md
  /gate-check ─────────────────────────────────────────────────► PASS → 进入 pre-production
        │
        ▼
阶段 4：预制作
  [UX — 在史诗之前，以便编写故事时规格已存在]
  /ux-design [screen/hud] ──────────────────────────────────────► design/ux/*.md
  /ux-review ──────────────────────────────────────────────────► UX 规格已批准（/team-ui 的硬性门禁）

  [垂直切片 — 在史诗之前，验证完整游戏循环]
  /vertical-slice ─────────────────────────────────────────────► prototypes/[name]-vertical-slice/REPORT.md
  /playtest-report ────────────────────────────────────────────► production/qa/playtests/

  [故事 + 冲刺计划 — 仅在垂直切片 PROCEEDS 之后]
  /create-epics [layer] ───────────────────────────────────────► production/epics/*/EPIC.md
  /create-stories [epic-slug] ─────────────────────────────────► production/epics/*/story-*.md
  /sprint-plan new ────────────────────────────────────────────► production/sprints/sprint-001.md
  /gate-check ─────────────────────────────────────────────────► PASS → 进入 production
        │
        ▼
阶段 5：制作（重复的冲刺循环）
  /sprint-status ──────────────────────────────────────────────► 冲刺快照
  /story-readiness [story] ────────────────────────────────────► 故事验证为 READY
        │
        ▼（领取并实现）
  /dev-story [story] ──────────────────────────────────────────► 路由到正确的程序员代理
        │
        ▼（实现期间，按需）
  /code-review ────────────────────────────────────────────────► 代码评审报告
  /scope-check ────────────────────────────────────────────────► 检测到范围蔓延 / 无问题
  /content-audit ──────────────────────────────────────────────► 识别出 GDD 内容缺口
  /bug-report ─────────────────────────────────────────────────► production/qa/bugs/BUG-NNNN.md
  /bug-triage ─────────────────────────────────────────────────► 缺陷重新排定优先级 + 分配

  [功能领域的团队技能 — 处理完整功能时启动]
  /team-combat / /team-narrative / /team-ui / /team-level / /team-audio

  [每个冲刺的 QA 循环]
  /qa-plan ────────────────────────────────────────────────────► production/qa/qa-plan-[sprint-slug]-[date].md
  /smoke-check ────────────────────────────────────────────────► 冒烟测试门禁（PASS/FAIL）
  /regression-suite ───────────────────────────────────────────► 覆盖缺口 + 缺失的回归测试
  /test-evidence-review ───────────────────────────────────────► 证据质量报告
  /test-flakiness ─────────────────────────────────────────────► 不稳定测试报告
        │
        ▼
  /story-done [story] ─────────────────────────────────────────► 故事关闭 + 呈现下一个
  /sprint-plan [next] ─────────────────────────────────────────► 下一个冲刺
        │
        ▼（制作里程碑之后）
  /milestone-review ───────────────────────────────────────────► 里程碑报告
  /gate-check ─────────────────────────────────────────────────► PASS → 进入 polish
        │
        ▼
阶段 6：打磨
  /perf-profile ───────────────────────────────────────────────► 性能报告 + 修复
  /balance-check ──────────────────────────────────────────────► 平衡性报告 + 修复
  /asset-audit ────────────────────────────────────────────────► 资产合规报告
  /tech-debt ──────────────────────────────────────────────────► docs/tech-debt-register.md
  /soak-test ──────────────────────────────────────────────────► 浸泡测试协议 + 结果
  /team-polish ────────────────────────────────────────────────► 打磨冲刺已编排
  /team-qa ────────────────────────────────────────────────────► 完整 QA 循环签核
  /security-audit ─────────────────────────────────────────────► production/security/security-audit-[date]-[scope].md
  /localize qa ────────────────────────────────────────────────► production/localization/loc-qa-[locale]-[date].md
  /release-checklist ──────────────────────────────────────────► production/releases/release-checklist-[version].md
  /write-changelog ──────────────────────────────────────────────────► docs/CHANGELOG.md
  /patch-notes ────────────────────────────────────────────────► docs/patch-notes/[version].md（草稿）
  /gate-check ─────────────────────────────────────────────────► PASS → 进入 release
        │
        ▼
阶段 7：发布
  /launch-checklist ───────────────────────────────────────────► 发布就绪报告
  /team-release ───────────────────────────────────────────────► 发布流水线已编排
        │
        ▼（发布后，持续进行）
  /hotfix ─────────────────────────────────────────────────────► 带审计追踪的紧急修复
  /team-live-ops ──────────────────────────────────────────────► 运营内容计划
```

---

## 技能链：/design-system 详解

单个 GDD 如何被编写、评审并移交给架构：

```
systems-index.md（输入）
game-concept.md（输入）
上游 GDD（输入，如有）
        │
        ▼
/design-system [name]
        │
        ├── 预检查：可行性表 + 引擎风险标记
        │
        ├── 章节循环 × 8：
        │     提问 → 选项 → 决策 → 草稿 → 批准 → WRITE
        │     [每个章节在批准后立即写入文件]
        │
        └── 输出：design/gdd/[system].md（完整，全部 8 个章节）
                │
                ▼
        /design-review design/gdd/[system].md
                │
                ├── APPROVED → 在 systems-index 中标记 DONE，继续下一个系统
                ├── NEEDS REVISION → 代理展示具体问题，重新进入章节循环
                └── MAJOR REVISION → 在下一个系统之前需要重大重新设计
                        │
                        ▼（所有 MVP GDD + 交叉评审之后）
                /review-all-gdds
                        │
                        └── 输出：gdd-cross-review-[date].md
```

---

## 技能链：UX / UI 流水线详解

屏幕和 HUD 规格在阶段 4（预制作）编写，在史诗编写之前，
以便故事验收标准可以引用具体的 UX 产物。
无障碍和交互模式规格更早编写，在阶段 3
（技术设置），因为在 `full` 下，技术设置 → 预制作门禁
要求它们（在 `standard` 下它们是推荐的；在 `minimal` 下它们被省略）。

```
design/gdd/*.md（提取的 UI/UX 需求）
design/player-journey.md（情感弧线，如已编写）
        │
        ▼
/ux-design hud              → design/ux/hud.md
/ux-design screen [name]    → design/ux/screens/[name].md
/ux-design patterns         → design/ux/interaction-patterns.md
        │
        ▼
/ux-review design/ux/
        │
        ├── APPROVED → UX 规格就绪，继续 /create-epics
        ├── NEEDS REVISION → 列出阻塞问题 → 修复 → 重新运行评审
        └── MAJOR REVISION → 根本性 UX 问题 → 在史诗之前重新设计
                │
                ▼（APPROVED 之后 — 在阶段 5 实现 UI 功能时）
        /team-ui
                │
                ├── 阶段 1：/ux-design（如有规格仍缺失）+ /ux-review
                ├── 阶段 2：视觉设计（art-director）
                ├── 阶段 3：布局实现（ui-programmer）
                ├── 阶段 4：无障碍审计（accessibility-specialist）
                └── 阶段 5：最终评审

注意：/ux-design accessibility 和 /ux-design patterns 属于阶段 3
      （技术设置）；/ux-design screen/hud 和 /ux-review 属于阶段 4
      （预制作）。/team-ui 属于阶段 5（制作），在构建 UI
      功能时使用。
```

---

## 技能链：开发故事流程详解

故事如何从待办列表走向关闭：

```
/story-readiness [story]
        │
        ├── READY → 状态：ready-for-dev → 领取以实现
        ├── NEEDS WORK → 代理展示具体缺口 → 解决 → 重新运行就绪检查
        └── BLOCKED → ADR 仍为 Proposed，或上游故事未完成
                │
                ▼（READY 之后）
        /dev-story [story]
                │
                ├── 读取：故事文件、关联的 GDD 需求、ADR 决策、控制清单
                ├── 路由到：gameplay-programmer / engine-programmer / ui-programmer / 等
                │
                └── 实现开始
                        │
                        ▼（可选，在实现期间/之后）
                /code-review          → 变更集的架构评审
                /scope-check          → 验证相对于原始故事标准没有范围蔓延
                /test-evidence-review → 验证测试文件和手动证据的质量
                        │
                        ▼
                /story-done [story]
                        │
                        ├── COMPLETE → 状态：Complete，sprint-status.yaml 已更新，呈现下一个故事
                        ├── COMPLETE WITH NOTES → 完成但部分标准被推迟（已记录）
                        └── BLOCKED → 验收标准无法验证 → 调查阻塞项
```

---

## 技能链：故事生命周期（从待办到关闭）

故事如何从待办列表走向关闭（摘要视图）：

```
/create-epics [layer]
        │
        └── 输出：production/epics/[slug]/EPIC.md
                │
                ▼
        /create-stories [epic-slug]
                │
                └── 输出：production/epics/[slug]/story-NNN-[slug].md
                            （状态：Ready，或若 ADR 为 Proposed 则为 Blocked）
                │
                ▼
        /story-readiness [story]
                │
                ├── READY → /dev-story → 实现 → /story-done
                ├── NEEDS WORK → 解决缺口 → 重新运行
                └── BLOCKED → 先修复上游依赖
```

---

## 技能链：QA 流水线详解

```
[阶段 3 — 一次性基础设施设置]
/test-setup ────────────────────────────────────────────────────► 测试框架已搭建 + CI/CD 已接入
/test-helpers ──────────────────────────────────────────────────► tests/helpers/（GDUnit4、NUnit 等）

[阶段 5 — 每个冲刺的 QA 循环]
/qa-plan [sprint or feature]
        │
        ├── 读取：故事文件、GDD、验收标准
        ├── 按测试类型对每个故事分类：
        │     Logic → 自动化单元测试（默认 BLOCKING）
        │     Integration → 集成测试或记录在案的试玩（默认 BLOCKING）
        │     Visual/Feel → 保留的截图 + 负责人签核（默认 BLOCKING）
        │     UI → 每个屏幕保留的截图（默认 BLOCKING）
        │     Config/Data → 冒烟检查（默认 ADVISORY）
        │     （门禁级别可通过 project.yaml 中的 testing.strict 按类型覆盖）
        └── 输出：production/qa/qa-plan-[sprint-slug]-[date].md
                │
                ▼
        /smoke-check
                │
                ├── PASS → QA 交接已通过
                └── FAIL → 阻止冲刺关闭 → 先修复关键路径
                        │
                        ▼
                /regression-suite
                        │
                        └── 覆盖缺口 + 没有回归测试的已修复缺陷列表
                                │
                                ▼
                        /test-evidence-review
                                │
                                └── 验证证据质量，而不仅仅是存在性
                                        │
                                        ▼（如果有 CI 运行历史）
                        /test-flakiness
                                │
                                └── 不稳定测试报告 + 修复建议

[阶段 6 — 扩展稳定性测试]
/soak-test ─────────────────────────────────────────────────────► 浸泡测试协议 + 观察结果
/team-qa ───────────────────────────────────────────────────────► 发布门禁的完整 QA 循环签核

[持续进行 — 缺陷管理]
/bug-report ────────────────────────────────────────────────────► production/qa/bugs/BUG-NNNN.md
/bug-triage ────────────────────────────────────────────────────► 未关闭缺陷重新排定优先级 + 分配

[元 — 测试框架验证]
/skill-test [static|spec|category|audit] ───────────────────────► 技能文件结构 + 行为检查
```

---

## 棕地项目接入流程

适用于已有工作的项目（使用 `/start` 选项 D 或直接运行）：

```
/project-stage-detect    → 阶段检测报告
        │
        ▼
/adopt
        │
        ├── 阶段 1：检测已存在的内容
        ├── 阶段 2：FORMAT 审计（不仅仅是存在性）
        ├── 阶段 3：对缺口分类（BLOCKING / HIGH / MEDIUM / LOW）
        ├── 阶段 4：有序的迁移计划
        ├── 阶段 5：写入 docs/adoption-plan-[date].md
        └── 阶段 6：就地修复最紧急的缺口（可选）
                │
                ▼
        /design-system retrofit [path]    → 填补缺失的 GDD 章节
        /architecture-decision retrofit [path] → 填补缺失的 ADR 章节
        /gate-check                       → 你在流水线的哪个位置？
```

---

## 如何阅读这些图

| 符号 | 含义 |
|--------|---------|
| `──►` | 产出此产物 |
| `│ ▼` | 流入下一步 |
| `├──` | 分支（多种可能结果） |
| `×N` | 运行 N 次（每个系统、故事等一次） |
| `(input)` | 由技能读取但非此处产出 |
| `[optional]` | 门禁通过所不要求的 |
| `WRITE`（大写） | 文件立即写入磁盘 |

---

## 常见入口点

| 你所在的位置 | 运行此命令 |
|---------------|---------|
| 全新项目，没有想法 | `/start` → `/brainstorm` |
| 有概念，没有引擎 | `/setup-engine` |
| 有概念 + 引擎 | `/map-systems` |
| 系统设计进行中 | `/design-system [next system]` 或 `/map-systems next` |
| 所有 GDD 已完成 | `/review-all-gdds` → `/gate-check` |
| 在技术设置中 | `/create-architecture` → `/architecture-decision` |
| 开始 UX 设计 | `/ux-design screen [name]` 或 `/ux-design hud` |
| 搭建测试 | `/test-setup` → `/test-helpers` |
| 有故事，准备编码 | `/story-readiness [story]` → `/dev-story [story]` |
| 故事完成 | `/story-done [story]` |
| 为冲刺运行 QA | `/qa-plan` → `/smoke-check` → `/regression-suite` |
| 缺陷积压需要整理 | `/bug-triage` |
| 扩展稳定性测试 | `/soak-test` |
| 不确定 | `/next-step` |
| 已有项目 | `/adopt` |
