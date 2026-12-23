# 编码规范

- 所有游戏代码必须为公共 API 包含文档注释
- 架构决策以 ADR 形式记录在 `docs/architecture/` 中。**数量由 `modes.workflow` 决定**——在 `full` 模式下记录所有 ADR，在 `standard` 模式下仅记录*关键* ADR，在 `minimal` 模式下不要求任何 ADR，此时由决策日志和 `design/game-brief.md` 承载决策依据。参见 `.claude/docs/workflow-modes.md`。
- 游戏玩法数值必须由数据驱动（外部配置），绝不可硬编码
- 所有公共方法必须可进行单元测试（使用依赖注入而非单例）
- 提交必须引用相关的设计文档或任务 ID
- **提交信息**：使用 Conventional Commits 格式——`feat:`、`fix:`、`chore:`、`docs:`、`test:`、`refactor:`。在正文中引用故事或任务 ID（例如 `Story: EPIC-001-S02`）。
- **验证驱动开发**：添加游戏玩法系统时先编写测试。
  对于 UI 变更，使用截图进行验证。在将工作标记为完成之前，将预期输出与实际输出进行对比。每个实现都应有办法证明其有效。
- **解析检查不等于运行。** 每个改变玩家可观察内容的故事在关闭之前都必须启动并观察，且观察结果必须是保留在 `production/qa/evidence/` 中的截图。各引擎的操作流程见：`.claude/docs/run-and-observe.md`。在 `qa.level: minimal` 下也不豁免——测试可以豁免，外观不行。

# 设计文档规范

- 所有设计文档使用 Markdown
- 每个机制在 `design/gdd/` 中都有专门的文档
- **8 个章节中需要多少个取决于 `modes.workflow`**——在 `full` 模式下需要全部 8 个，在 `standard` 模式下需要 5 个（当系统定义了数值规则——速率、曲线、阈值、成本——时还需加上 Formulas；系统的 `Category` 只是提示，不是判断依据），在 `minimal` 模式下完全不需要 GDD，此时 `design/game-brief.md` 即为设计记录。参见 `.claude/docs/workflow-modes.md`。这 8 个章节为：
  1. **Overview**——一段话的摘要
  2. **Player Fantasy**——预期的感受与体验
  3. **Detailed Rules**——无歧义的机制
  4. **Formulas**——所有数学公式均以变量定义
  5. **Edge Cases**——已处理的异常情况
  6. **Dependencies**——列出的其他系统
  7. **Tuning Knobs**——已识别的可配置数值
  8. **Acceptance Criteria**——可测试的成功条件
- 平衡数值必须链接到其来源公式或依据

# 测试规范

## 按故事类型划分的测试证据

所有故事在标记为 Done 之前都必须具备适当的测试证据：

| 故事类型 | 所需证据 | 位置 | 默认门禁级别 |
|---|---|---|---|
| **逻辑**（公式、AI、状态机） | 自动化单元测试——必须通过 | `tests/unit/[system]/` | BLOCKING |
| **集成**（多系统） | 集成测试或已记录的试玩 | `tests/integration/[system]/` | BLOCKING |
| **视觉/手感**（动画、VFX、手感） | 保留的截图 + 负责人签字确认 | `production/qa/evidence/` | BLOCKING |
| **UI**（菜单、HUD、界面） | 每个涉及界面的保留截图 | `production/qa/evidence/` | BLOCKING |
| **配置/数据**（平衡调优） | 冒烟检查通过 | `production/qa/smoke-[date].md` | ADVISORY |

当 `project.yaml` 中未设置 `testing.strict` 时，适用**默认门禁级别**。项目可以按测试类型覆盖该设置：`testing.strict.logic`、`.integration`、`.visual`、`.ui` 和 `.config` 各自取 `true`（BLOCKING）或 `false`（ADVISORY）。`/story-done`、`/story-readiness`、`/dev-story`、`/gate-check` 和 `/smoke-check` 会从该设置解析出有效级别，当该设置缺失时回退到上述默认值。

> **为什么视觉和 UI 是阻塞项。** “保留”是关键——故事关闭时，截图必须仍然存在于磁盘上的 `production/qa/evidence/` 中。截图后即丢弃的只能算断言，不算证据。这两行之所以阻塞，是因为对于游戏而言，它的外观*就是*产品：建议性的视觉门禁会被推迟，以让位于任何阻塞项，结果就是一个测试完善但外观错误的游戏。

> **例外——`/smoke-check`。** 上述**配置/数据**的 ADVISORY 默认值适用于*按故事的证据*门禁。`/smoke-check` 是构建健康门禁，而非按故事的证据门禁，因此其自身在 `testing.strict.config` 未设置时的默认值为 **BLOCKING**。这两个默认值不同是有意为之。

## 自动化测试规则

- **命名**：按引擎而定——`.claude/rules/test-standards.md`
- **确定性**：测试每次运行必须产生相同结果——不使用随机种子，不做依赖时间的断言
- **隔离性**：每个测试自行设置和清理其状态；测试不得依赖执行顺序
- **无硬编码数据**：测试夹具使用常量文件或工厂函数，而非内联魔法数字
  （例外：边界值测试，其中确切的数字本身就是重点）
- **独立性**：单元测试不调用外部 API、数据库或文件 I/O——使用依赖注入

## 不应自动化的内容

- 视觉保真度（着色器输出、VFX 外观、动画曲线）
- “手感”特质（输入响应性、感知重量、时机）
- 平台特定的渲染（在目标硬件上测试，而非无头模式）
- 完整的游戏流程（由试玩覆盖，而非自动化）

## CI/CD 规则

- 自动化测试套件在每次推送到 main 和每个 PR 时运行
- 测试失败则不得合并——测试是 CI 中的阻塞门禁
- 绝不要为了通过 CI 而禁用或跳过失败的测试——修复根本问题
- 引擎特定的 CI 命令：
  - **Godot**：`godot --headless -s -d --remote-debug tcp://127.0.0.1:0 res://addons/gdUnit4/bin/GdUnitCmdTool.gd -a res://tests --ignoreHeadlessMode`
  - **Unity**：`game-ci/unity-test-runner@v4`（GitHub Actions）
  - **Unreal**：带 `-nullrhi` 标志的无头运行器
