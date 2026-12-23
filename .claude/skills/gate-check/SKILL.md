---
name: gate-check
description: "Ready to advance between development stages? PASS/CONCERNS/NOT ASSESSED/FAIL with blockers and required artifacts. 'Can we move to production?'"
argument-hint: "[target-phase: systems-design | technical-setup | pre-production | production | polish | release] [--review full|lean|solo]"
user-invocable: true
allowed-tools: Read, Glob, Grep, Write, Edit, Agent, AskUserQuestion, Bash(bash "*/.claude/skills/gate-check/../../hooks/yaml-helper.sh" resolve_config *), Bash(bash .claude/scripts/artifact-check.sh *), Bash(bash .claude/scripts/gdd-structure-check.sh*), Bash(bash .claude/scripts/adr-dep-graph.sh*), Bash(bash .claude/scripts/set-stage.sh *)
model: opus
---

!`bash "${CLAUDE_SKILL_DIR}/../../hooks/yaml-helper.sh" resolve_config --keys review_mode,workflow,qa.level,testing.strict,performance.enforce,team.size,project.stage,system_overrides`

以上已解析——按原样使用；`--review` 会覆盖 `review_mode`。若无输出块 →
使用 `.claude/docs/config-resolution.md` 中的默认值。

# 阶段门禁校验

此技能校验项目是否已准备好推进到下一个开发阶段。它会检查必需的产物、质量标准以及阻塞项。

**与 `/project-stage-detect` 的区别**：该技能是诊断性的（“我们在哪里？”）。
此技能是规定性的（“我们准备好推进了吗？”并给出正式结论）。

## 生产阶段（7 个）

项目按以下阶段推进：

1. **概念** — 头脑风暴、游戏概念文档
2. **系统设计** — 梳理系统、编写 GDD
3. **技术搭建** — 引擎配置、架构决策
4. **预制作** — 原型制作、垂直切片验证
5. **制作** — 功能开发（Epic/Feature/Task 跟踪已启用）
6. **打磨** — 性能、试玩测试、缺陷修复
7. **发布** — 上线准备、认证

**当门禁通过时**（或用户明确接受 CONCERNS 结论中的风险——第 6 节），需同时更新 `project.yaml` 中的阶段（设置 `project.stage: <new-stage>`）并将新阶段名称写入 `production/stage.txt`（单行，例如 `Production`）。双写可保持与尚未迁移的钩子的向后兼容性。这会立即更新状态行。

---

## 1. 解析参数

**目标阶段：** `$ARGUMENTS`，移除其中的任何 `--review <mode>` 对（留空 = 自动检测当前阶段，然后校验下一次转换）。`/gate-check --review full` 未指定阶段。

注意：在 `solo` 模式下，会跳过导演代理的启动（CD-PHASE-GATE、TD-PHASE-GATE、PR-PHASE-GATE、AD-PHASE-GATE）——gate-check 变为仅检查产物是否存在。在 `lean` 模式下，阶段门禁导演仍会运行（阶段门禁正是 lean 模式的目的）；运行多少个由下方的 `workflow` 决定。

**`workflow`**（依据 `.claude/docs/workflow-modes.md`）：

`gate-check` 在整个项目范围内运行，因此它使用项目级的 `workflow` 来确定门禁的整体产物清单（即所加载的门禁文件），并在校验 MVP GDD 时按系统查阅 `workflow_overrides.system_overrides.<system>`——被固定到更高层级的系统必须满足该层级的章节数量要求，门禁才能通过，无论项目级 workflow 如何（见第 2b 节“按系统覆盖”）。

> **gate-check 遵循 `workflow`，但不受 `automation` 约束。** 产物清单随层级而变化；协作式提示协议（协作协议一节）始终适用——阶段门禁是刻意设置的人工检查点，绝不自动运行。

**`qa.level`**：控制阶段门禁中的测试强制程度，而 `workflow` 控制哪些产物是必需的。`modes.rigor` 会同时设置两者；单独设置 `qa.level` 可仅改变强制程度。在 `minimal` 下，不适用任何测试门禁——测试证据和单元测试产物项变为非必需，且第 3 节的 `testing.strict` 检查为空操作；冒烟检查不会放宽（第 2b 节）——但在此级别下 `/smoke-check` 会在没有游戏测试的情况下运行（其自动化行显示为 WAIVED），因此构建检查（`commands.smoke`，否则 `commands.build`，若已设置）以及启动和关键路径检查是底线——一个从未启动过的构建为 NOT ASSESSED——没有测试的项目仍可通过。在 `standard` 下，逻辑 + 集成测试必须通过。在 `full` 下，需要完整的覆盖率检查 + 回归测试套件（若已设置，覆盖率最低值来自 `qa.coverage_minimum`）。保留的截图 UI 和 Visual/Feel 故事需求不属于测试项：任何 `qa.level` 都不会放宽它们（第 2b 节）。

**`team.size`**：不会改变阶段门禁启动的导演数量——评审面板宽度是 `workflow` 的维度（第 4b 节）。此值仅影响**每个导演评审中的专家深度**。
`individual` 使用核心专家集；`small` 使用标准集；`studio` 增加引擎子专家。它绝不会跳过导演——跳过导演是 `review_mode` 的职责。`review_mode` 和 `team.size` 均由 `modes.rigor` 设置——一次严格度选择会同时设置两者——并且当显式设置时，各自仍会覆盖该维度（完全严格的项目获得 `studio` 集；较轻层级获得 `individual`）。

- **带参数**：`/gate-check production` — 校验该项目特定阶段的就绪情况
- **无参数**：使用与 `/project-stage-detect` 相同的启发式方法自动检测当前阶段，然后**在运行前与用户确认**：

  使用提问工具询问：
  - 提示：“检测到的阶段：**[当前阶段]**。正在为 [当前] → [下一] 转换运行门禁。是否正确？”
  - 选项：
    - `[A] 是——运行此门禁`
    - `[B] 否——选择其他门禁`（若选择，显示第二个控件，列出所有门禁选项：概念 → 系统设计、系统设计 → 技术搭建、技术搭建 → 预制作、预制作 → 制作、制作 → 打磨、打磨 → 发布）
  
  未提供参数时，不要跳过此确认步骤。

---

## 2. 阶段门禁定义

每个门禁的清单——必需产物、质量检查及其 workflow 层级缩减——都存放在各自的文件中。**只读取目标阶段转换对应的那一行；绝不要加载其他行。**

| 门禁 | 定义文件 |
|------|-----------------|
| 概念 → 系统设计 | `references/gate-systems-design.md` |
| 系统设计 → 技术搭建 | `references/gate-technical-setup.md` |
| 技术搭建 → 预制作 | `references/gate-pre-production.md` |
| 预制作 → 制作 | `references/gate-production.md` |
| 制作 → 打磨 | `references/gate-polish.md` |
| 打磨 → 发布 | `references/gate-release.md` |

每个文件先说明 `full` 基线，然后说明该门禁的 `standard` 和 `minimal` 缩减。应用第 1 节中解析出的层级。

## 2b. Workflow 层级调整

**现在读取 `references/2b-workflow-tier.md` 并遵循它**——此阶段的步骤在该文件中，不在此处。如果对话在此阶段被压缩或恢复，请再次读取。

## 3. 运行门禁检查

**现在读取 `references/3-run-gate-check.md` 并遵循它**——此阶段的步骤在该文件中，不在此处。如果对话在此阶段被压缩或恢复，请再次读取。

## 4. 协作式评估

**现在读取 `references/4-assessment.md` 并遵循它**——此阶段的步骤在该文件中，不在此处。如果对话在此阶段被压缩或恢复，请再次读取。

## 5. 输出结论

**现在读取 `references/5-verdict.md` 并遵循它**——此阶段的步骤在该文件中，不在此处。如果对话在此阶段被压缩或恢复，请再次读取。

## 6. 在 PASS 时更新阶段

**现在读取 `references/6-update-stage.md` 并遵循它**——此阶段的步骤在该文件中，不在此处。如果对话在此阶段被压缩或恢复，请再次读取。

## 7. 收尾的下一步控件

**现在读取 `references/7-next-steps.md` 并遵循它**——此阶段的步骤在该文件中，不在此处。如果对话在此阶段被压缩或恢复，请再次读取。

## 协作协议

此技能遵循协作式设计原则：

1. **先扫描**：检查所有产物和质量门禁
2. **询问未知项**：对于无法验证的事项，不要假定为 PASS
3. **呈现发现**：展示带状态的完整清单
4. **用户决定**：结论只是建议——由用户对下一步做什么做出最终决定；只有阶段写入受其约束（第 6 节）
5. **获取批准**：“我可以将此门禁检查报告写入 production/gate-checks/ 吗？”
6. **绝不自动修复**：如果缺少必需产物，报告 FAIL 结论并指明要运行的技能（例如“运行 `/test-setup`”）。不要创建缺失文件或自动重新运行门禁。为制造 PASS 而创建文件会破坏门禁的目的。

**绝不**阻止用户工作——结论只决定此技能是否写入新阶段。在 CONCERNS 下，用户可通过明确接受所列风险来推进，报告会记录这一点（第 6 节）；在 FAIL 或 NOT ASSESSED 下，阶段保持不变，直到重新运行通过为止，同时没有任何东西阻止用户在此期间处理阻塞项。
