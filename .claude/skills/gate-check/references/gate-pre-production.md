> 关卡定义，仅由 `/gate-check` 针对目标阶段加载。
> 切勿加载其余五个关卡——每次调用只适用一个关卡。


# 关卡：技术设置 → 预制作


**必需产物：**
- [ ] 已选定引擎（CLAUDE.md 技术栈不是 `[CHOOSE]`）
- [ ] 项目配置已填写（`project.yaml` 已设置引擎/命名/性能，或旧版 `.claude/docs/technical-preferences.md` 已填写）
- [ ] 美术圣经存在于 `design/art/art-bible.md`，至少包含第 1–4 节（视觉识别基础）
- [ ] `docs/architecture/` 中至少有 3 份架构决策记录，涵盖
      基础层系统（场景管理、事件架构、存档/读档）
- [ ] 引擎参考文档存在于 `docs/engine-reference/[engine]/`
- [ ] 测试框架已初始化：引擎的测试根目录存在——`tests/unit/` 和 `tests/integration/`（Godot、Web）、`Assets/Tests/EditMode/` 和 `Assets/Tests/PlayMode/`（Unity），或 `Source/<Module>/Private/Tests/`（Unreal）；参见 `.claude/docs/directory-structure.md`
- [ ] CI/CD 测试工作流存在于 `.github/workflows/tests.yml`（或等效文件）
- [ ] 至少存在一个示例测试文件，以确认框架可正常工作
- [ ] 主架构文档存在于 `docs/architecture/architecture.md`
- [ ] 架构可追溯性索引存在于 `docs/architecture/requirements-traceability.md`
- [ ] 已运行 `/architecture-review`（`docs/architecture/` 中存在评审报告文件）
- [ ] `design/accessibility-requirements.md` 存在，且已确定无障碍等级
- [ ] `design/ux/interaction-patterns.md` 存在（模式库已初始化，即使内容极少）

**哪些 `/architecture-review` 报告算数。** 读取每个
`docs/architecture/architecture-review-*.md` 的 `Mode:` 行，并对以下每一项使用
检查过该项的最新报告：

| 项目 | 检查该项的模式 |
|---|---|
| 已运行 `/architecture-review` | `full` |
| 可追溯性矩阵在基础层零缺口 | `full`、`coverage`、`rtm` |
| 引擎审计显示无已弃用 API 使用 | `full`、`engine` |

`single-gdd` 报告只查看了一个系统，而 `consistency` 报告只比较了
ADR，因此两者在此都不算数。当没有任何报告的模式检查过某一项时，
该项为未评估（NOT ASSESSED），绝不能凭更窄的报告判定通过：指出最新报告的
模式以及能关闭该项的运行（运行 `/architecture-review full`，或表中指定的模式）。
没有 `Mode:` 行的报告写于 1.2.0 之前，未说明其检查了什么，因此对这三项都不算数，
正如 `/architecture-review` 自身所规定的那样。

**质量检查：**
- [ ] 架构决策涵盖核心系统（渲染、输入、状态管理）
- [ ] 技术偏好已设置命名约定和性能预算
- [ ] 无障碍等级已定义并记录（即使“基础”也可接受——未定义则不可）
- [ ] 至少一个界面的 UX 规格已开始（通常在技术设置期间设计主菜单或核心 HUD）
- [ ] 所有 ADR 都有**引擎兼容性章节**，并标注引擎版本
- [ ] 所有 ADR 都有**所满足的 GDD 需求章节**，并明确关联 GDD
- [ ] 没有 ADR 引用 `docs/engine-reference/[engine]/deprecated-apis.md` 中列出的 API
- [ ] 所有高风险引擎领域（依据 VERSION.md）都已在架构文档中明确处理，
      或被标记为待解决问题
- [ ] 架构可追溯性矩阵在**基础层零缺口**
      （所有基础层需求在预制作前都必须有 ADR 覆盖）

**ADR 循环依赖检查**：运行确定性图构建器，而不是
逐份阅读 ADR 来手工追踪图——手工追踪十几份 ADR 最终会漏掉一条边；
脚本不会：
```
Bash: bash .claude/scripts/adr-dep-graph.sh
```
它会输出 `ADRS`、`EDGES`（每条 Depends-On 引用对应一行 `adr-A -> adr-B`）、
`NO_DEPS_SECTION`（没有 Depends On 的 ADR）、`UNFILLED_DEPS`（Depends On 行
仍是模板占位符）、每个处于依赖循环中的 ADR 一行 `CYCLE:` 及其进入该循环的边、
`BLOCKED_BY_CYCLE`（不在循环中但依赖于循环的 ADR）以及 `ORDER`（其余 ADR，依赖项在前）。
- **任何 `CYCLE:` 行 → 失败**：“循环 ADR 依赖：[`CYCLE:` 行上的节点]。只要循环存在，
  两者都无法达到 Accepted。移除 `CYCLE:` 行上显示的一条 'Depends On' 边以打破循环。”
  将 `BLOCKED_BY_CYCLE` 中的 ADR 列为等待该循环，而非循环的一部分：
  它们自身的边都不是应移除的那条。
- 没有 `CYCLE:` 行 → 此检查通过。但无环结果的可信度取决于依赖章节的完整程度：
  如果 `NO_DEPS_SECTION` 或 `UNFILLED_DEPS` 列出了许多 ADR，应将其作为 CONCERNS 备注提出，
  而不是干净通过，并将每个 `UNFILLED_DEPS` ADR 列为未填写（其依赖什么未知，而非没有）。

**引擎验证**（先读取 `docs/engine-reference/[engine]/VERSION.md`）：
- [ ] 涉及截止点之后引擎 API 的 ADR 已标记知识风险：HIGH/MEDIUM
- [ ] `/architecture-review` 引擎审计显示无已弃用 API 使用
- [ ] 所有 ADR 对同一引擎版本达成一致（无过时版本引用）

## 工作流层级缩减

上述检查清单是 **`full` 基线**。在较低层级，应用
已解析层级的缩减；未提及的项目保持上述状态。
缩减只会*放宽*要求——`workflow_overrides` 是
唯一会添加要求的东西。

- **`full`** — 引擎 + 美术圣经 §1–4+ + 3+ ADR + 架构 + UX 规格已开始 + 无障碍文档 + 可追溯性索引全部必需
- **`standard`** — 美术圣经**仅在存在视觉资产故事时**必需；ADR 缩减为**仅关键（基础层）**；UX 规格已开始、无障碍文档、交互模式、可追溯性索引 → 建议
- **`minimal`** — 仅**引擎已配置**必需（最低底线）；其余全部**取消**
