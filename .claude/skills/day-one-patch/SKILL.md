---
name: day-one-patch
description: "Day-one launch patch — focused fix for known issues found after gold master. Mini-sprint with QA gate and rollback."
argument-hint: "[scope: known-bugs | cert-feedback | all]"
user-invocable: true
disable-model-invocation: true
allowed-tools: Read, Glob, Grep, Write, Edit, Agent, AskUserQuestion
model: sonnet
---

# 首日补丁

每一款已发售的游戏都有首日补丁。在发售日之前做好规划可以避免混乱。本技能将补丁范围限定在安全且必要的内容上，通过一次轻量级 QA 流程进行把关，并确保在任何内容发布之前都有回滚方案。这是一个迷你冲刺——既不是热修复，也不是完整冲刺。

**何时运行：**
- 在黄金母版构建锁定之后（认证通过或发布候选版本已打标签）
- 当存在风险过高、不宜在黄金母版中处理的已知缺陷时
- 当认证反馈要求在提交后进行小幅修复时
- 当发布前试玩在发布关卡通过后暴露出必须修复的问题时

**首日补丁范围规则：**
- 仅限可以快速安全修复的 P1/P2 缺陷
- 不添加新功能——仅做修复
- 不进行重构——采用最小可行改动
- 任何需要超过 4 小时开发时间的修复都应归入 1.1 补丁，而不是首日补丁

**输出：** `production/releases/day-one-patch-[version].md`

---

## 阶段 1：加载发布上下文

读取：
- `project.yaml` 中的 `project.stage`（回退为 `production/stage.txt`）——确认项目处于 Release 阶段
- `production/gate-checks/` 中最新的文件——读取发布关卡结论
- `production/qa/bugs/*.md`——加载所有 Status 为 Open 或 Fixed — Pending Verification 的缺陷
- `production/sprints/` 中最新的文件——了解已交付的内容
- `production/security/security-audit-*.md` 中最新的文件——检查是否有未解决的安全事项

如果解析出的阶段（project.yaml → stage.txt）不是 `Release` 或 `Polish`：
> "首日补丁准备适用于 Release 阶段的项目。当前阶段：[stage]。在接近发售之前，本技能并不适用。"

**检查前提，不要假设它成立。** 整个技能都建立在存在一个已经通过发布关卡的黄金母版之上——正是这个前提才使得它采用轻量级 QA 流程而非完整流程是合理的。因此要验证它，而不是从阶段值推断：

- **`production/gate-checks/` 中没有文件**，或没有任何文件记录发布关卡结论：报告 `Release gate: NOT ASSESSED — no gate-check record found`。不要静默继续。明确说明下面缩减的 QA 范围是由一个无人能找到的关卡所支撑的，并询问是先运行 `/gate-check`，还是改为执行完整 QA 流程。
- **最新记录为 FAIL、CONCERNS 或 NOT ASSESSED**：指出该记录并停止。在一个从未通过关卡的构建之上打首日补丁，就不是首日补丁；那是迟到的发布关卡，而且范围还落在了错误的改动上。
- 仅凭 `project.stage: Release` **不能**确立这一点。阶段只是关于项目所处位置的一种声明；关卡记录才是它赢得该位置的证据。

---

## 阶段 2：确定补丁范围

### 步骤 2a — 对未解决缺陷进行分类以决定是否纳入补丁

对每个未解决的缺陷进行评估：

| 标准 | 是否纳入首日补丁？ |
|-----------|-------------------|
| S1 或 S2 严重程度 | 是——如果可安全修复则必须纳入 |
| P1 优先级 | 是 |
| 修复预计 < 4 小时 | 是 |
| 修复需要架构变更 | 否——推迟到 1.1 |
| 修复引入新的代码路径 | 否——风险过高 |
| 修复仅涉及数据/配置（无代码改动） | 是——风险极低 |
| 认证反馈要求 | 是——平台批准所必需 |
| S3/S4 严重程度 | 仅当是简单的配置修复时纳入；否则推迟 |

### 步骤 2b — 向用户展示补丁范围

使用 `AskUserQuestion`：
- 提示："根据未解决的缺陷和认证反馈，以下是拟定的首日补丁范围。这样看起来对吗？"
- 展示：纳入的缺陷表格（ID、严重程度、描述、预计工作量）
- 展示：推迟的缺陷表格（ID、严重程度、推迟原因）
- 选项：`[A] 批准此范围` / `[B] 调整——我想添加或移除条目` / `[C] 不需要首日补丁`

如果选择 [C]：输出 "不需要首日补丁。继续执行 `/launch-checklist`。" 然后停止。

### 步骤 2c — 检查总范围

汇总预计工作量。如果总量超过 1 天的工作量：
> "⚠️ 补丁范围为 [N 小时]——这超出了安全的首日窗口。考虑将较低优先级的条目推迟到 1.1 补丁。臃肿的首日补丁引入的风险大于它消除的风险。"

使用 `AskUserQuestion` 确认继续或缩减范围。

---

## 阶段 3：回滚方案

在编写任何代码之前，先定义回滚流程。这一点不可协商。

通过 `Agent` 启动 `release-manager`。要求其产出一份回滚方案，涵盖：
- 如何在每个目标平台上回退到黄金母版构建
- 平台特定的回滚限制（某些平台无法回滚认证构建）
- 由谁负责触发回滚
- 如果发生回滚，需要向玩家传达什么

展示回滚方案。询问："我可以将此回滚方案写入 `production/releases/rollback-plan-[version].md` 吗？"

在回滚方案写入之前，不要进入阶段 4。

---

## 阶段 4：实施修复

对于已批准范围中的每个代码修复，启动一个聚焦的实施循环：

1. 通过 `Agent` 启动 `lead-programmer`，并提供：
   - 缺陷报告（确切的复现步骤以及已知的根因）
   - 约束条件：仅做最小可行修复，不做清理
   - 受影响的文件（来自缺陷报告的 Technical Context 部分）

   它针对每个缺陷返回最小修复方案以及将要改动的文件——不写入任何内容。

2. 一次性询问整个集合："我可以应用这些修复吗？[BUG-ID → 文件，每行一个]"。在此批准之前不做任何代码改动。

3. 若同意，将每个已批准的修复交回 `lead-programmer`（一次携带其方案的新 `Agent` 调用）来实施，并使用 `project.yaml` 中的 `commands.test` 运行针对性测试，在测试运行器允许的情况下缩小到受影响的测试套件——绝不凭记忆编写运行器命令行。如果 `commands.test` 未设置，请说明，并为该缺陷记录 `Tests: NOT RUN — commands.test unset`。

4. 通过 `Agent` 启动 `qa-tester` 进行验证：修复后该缺陷是否仍能复现？

对于仅涉及配置/数据的修复：直接进行改动（无需程序员代理）。先询问，并指明文件和改动内容："我可以编辑 `[config file]`——`[key]`：[旧值] → [新值] 吗？" 确认值已更改，并重新运行任何相关的冒烟测试。

---

## 阶段 5：补丁 QA 关卡

这是一次轻量级 QA 流程——不是完整的 `/team-qa`。该补丁已在发布关卡中获得 QA 批准；我们只是重新验证改动的区域。

通过 `Agent` 启动 `qa-lead`，并提供：
- 所有改动文件的列表
- 已修复缺陷的列表（含阶段 4 的验证状态）
- 受影响系统的冒烟检查范围

请 qa-lead 判断：**针对性的冒烟检查是否足够，还是某些修复触及了需要更广泛回归测试的系统？**

运行所需的 QA 范围：
- **针对性冒烟检查**——运行 `/smoke-check`（它不接受系统参数）
- **更广泛的回归测试**——在引擎的测试根目录（Godot 和 Web 为 `tests/unit/` 和 `tests/integration/`，Unity 为 `Assets/Tests/`，Unreal 为 `Source/<Module>/Private/Tests/`——见 `.claude/docs/directory-structure.md`）中运行受影响系统的测试，使用 `project.yaml` 中的 `commands.test`，在测试运行器允许的情况下缩小到受影响的测试套件——绝不凭记忆编写运行器命令行。如果 `commands.test` 未设置，则更广泛的回归测试为 NOT ASSESSED；请说明这一点。

在继续之前，QA 结论必须为 PASS 或 PASS WITH WARNINGS。如果为 FAIL：将失败的修复移出首日补丁范围并推迟到 1.1。

**如果 QA 结论为 `NOT ASSESSED`，那不算通过。** 当测试套件从未运行时，`/smoke-check` 会返回该结论——没有构建、没有运行器，或结果无人确认。不要据此继续，也不要将其重新解读为 PASS WITH WARNINGS：warnings 值意味着有人查看并发现了轻微问题，而这个值意味着无人查看。要么取得结果（该结论会指明怎样才能使其可运行），要么将该修复推迟到 1.1。首日补丁会发布给每一位在首日购买游戏的玩家，对于未经验证的改动来说，这是最糟糕的受众。

---

## 阶段 6：生成补丁记录

```markdown
# Day-One Patch: [Game Name] v[version]

**Date prepared**: [date]
**Target release**: [launch date or "day of launch"]
**Base build**: [gold master tag or commit]
**Patch build**: [patch tag or commit]

---

## Patch Notes (Internal)

### Bugs Fixed
| BUG-ID | Severity | Description | Fix summary |
|--------|----------|-------------|-------------|
| BUG-NNNN | S[1-4] | [description] | [one-line fix] |

### Deferred to 1.1
| BUG-ID | Severity | Description | Reason deferred |
|--------|----------|-------------|-----------------|
| BUG-NNNN | S[1-4] | [description] | [reason] |

---

## QA Sign-Off

**QA scope**: [Targeted smoke / Broader regression]
**Verdict**: [PASS / PASS WITH WARNINGS / NOT ASSESSED]
**QA lead**: qa-lead agent
**Date**: [date]
**Warnings (if any)**: [list or "None"]
**Not assessed (if any)**: [what could not be checked, and why — or "None"]

---

## Rollback Plan

See: `production/releases/rollback-plan-[version].md`

**Trigger condition**: If [N] or more S1 bugs are reported within [X] hours of launch, execute rollback.
**Rollback owner**: [user / producer]

---

## Approvals Required Before Deploy

- [ ] lead-programmer: all fixes reviewed
- [ ] qa-lead: QA gate PASS confirmed
- [ ] producer: deployment timing approved
- [ ] release-manager: platform submission confirmed

---

## Player-Facing Patch Notes

[Draft for community-manager to review before publishing]

[list player-facing changes in plain language]
```

询问："我可以将此补丁记录写入 `production/releases/day-one-patch-[version].md` 吗？"

---

## 阶段 7：后续步骤

补丁记录写入之后：

1. 运行 `/patch-notes` 生成面向玩家的补丁说明版本
2. 补丁上线后，对每个已修复的缺陷运行 `/bug-report verify [BUG-ID]`
3. 对每个已验证的修复运行 `/bug-report close [BUG-ID]`
4. 在发售 48–72 小时后，使用 `/retrospective [milestone-name]` 针对 `production/milestones/` 中的发售里程碑安排一次发售后的回顾

**如果补丁后仍有任何 S1 缺陷未解决：**
> "⚠️ S1 缺陷仍未解决且未被修补。这些是已接受的风险。请将它们记录在回滚方案的触发条件中——如果它们大规模出现，回滚可能比后续补丁更可取。"

使用 `AskUserQuestion`：
- 提示："首日补丁已完成。接下来做什么？"
- 选项：
  - `[A] 运行 /patch-notes——生成面向玩家的补丁说明`
  - `[B] 运行 /bug-report 记录部署后发现的任何问题`
  - `[C] 到此为止`

---

## 协作协议

- **范围纪律就是一切**——抵制范围蔓延；每一次添加都会增加风险
- **始终先制定回滚方案**——没有回滚方案的补丁是不负责任的
- **推迟不等于遗忘**——每个被推迟的缺陷都列在记录的 "Deferred to 1.1" 表格中；之后运行 `/bug-triage` 将它们排入 1.1 冲刺（如果项目没有冲刺计划，例如默认的最小工作流，则排入简报的构建顺序中）
- **玩家沟通是补丁的一部分**——`/patch-notes` 是必需输出，而非可选项
