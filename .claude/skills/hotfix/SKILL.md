---
name: hotfix
description: "Emergency fix bypassing normal sprint process — hotfix branch, approvals tracked, backport verified, full audit trail."
argument-hint: "[bug-id or description]"
user-invocable: true
disable-model-invocation: true
allowed-tools: Read, Glob, Grep, Write, Edit, Agent, AskUserQuestion, Bash(git rev-parse *), Bash(git tag --list*), Bash(git branch --list *)
model: sonnet
---

# 热修复

> **仅限显式调用**：本技能只应在用户通过 `/hotfix` 明确请求时运行。不要基于上下文匹配自动调用。

## 阶段 1：评估严重程度

阅读缺陷描述或 ID。按照 `/bug-triage` 的等级标准评估严重程度：

- **S1（严重）**：崩溃、数据丢失或功能完全失效——游戏无法继续（按该影响程度评定安全问题）
- **S2（高）**：主要功能损坏，但游戏仍可游玩
- **S3 或更低**：功能降级但有变通方案，或仅影响外观——适用常规缺陷修复流程

使用 `AskUserQuestion` 确认：
- 提示："我已将其评估为 **[评估的严重程度]** —— [简要理由]。请确认严重程度以继续："
- 选项：
  - `[A] S1（严重）—— 崩溃、数据丢失或功能完全失效`
  - `[B] S2（高）—— 主要功能损坏，游戏仍可游玩`
  - `[C] S3 或更低 —— 转至常规缺陷修复流程`

若选择 [C]：停止。结论：**已转交** —— S3 及以下请使用常规缺陷修复流程。

---

## 阶段 2：创建热修复记录

起草热修复记录：

```markdown
## Hotfix: [Short Description]
Date: [Date]
Severity: [S1/S2]
Reporter: [Who found it]
Status: IN PROGRESS

### Problem
[Clear description of what is broken and the player impact]

### Root Cause
[To be filled during investigation]

### Fix
[To be filled during implementation]

### Testing
[What was tested and how]

### Approvals
- [ ] Fix reviewed by lead-programmer
- [ ] Regression test passed (qa-tester)
- [ ] Release approved (producer)

### Rollback Plan
[How to revert if the fix causes new issues]
```

询问："我可以将其写入 `production/hotfixes/hotfix-[date]-[short-name].md` 吗？"

若同意，则写入该文件，必要时创建目录。

---

## 阶段 3：创建热修复分支

检查这是否为 git 仓库：

`Bash: git rev-parse --is-inside-work-tree 2>/dev/null`

若该命令失败或返回空：注明"不是 git 仓库——请手动创建分支。"并跳过分支创建。

`[base-ref]` 是缺陷所在的发布版本。发布版本是 `main`（主干）上的标签，因此它就是该发布版本的标签（`git tag --list`；最新的通常就是线上构建）——或者，如果为稳定该发布版本切出了 `release/*` 分支，则是该分支（`git branch --list 'release/*'`）。绝不能是 `main` 的头部：它可能包含尚未发布的工作。

若检查通过，在创建分支前使用 `AskUserQuestion`：
- 提示："准备从 [base-ref] 创建热修复分支 'hotfix/[short-name]'？"
- 选项：
  - `[A] 是 —— 创建分支`
  - `[B] 使用其他基准引用 —— 我来指定`
  - `[C] 跳过 —— 我自己创建分支`

仅当用户选择 [A] 时才运行 `git checkout -b hotfix/[short-name] [base-ref]`。若选择 [B]：向用户询问基准引用，然后用该引用运行命令。若选择 [C]：跳过分支创建并继续阶段 4。

---

## 阶段 4：调查并提出方案

找出根本原因。起草最小修复方案：哪些文件会改动、改动做什么，以及刻意不改动什么。不要在热修复的同时进行重构、清理或添加功能。

呈现根本原因和拟议修复方案，然后询问："我可以实施此修复吗？"在此批准之前不要修改任何代码——紧急流程的审计轨迹靠的是在变更*存在之前*批准它，而不是之后。

---

## 阶段 4b：实施（仅在批准后）

实施已批准的最小变更。使用 `project.yaml` 中的 `commands.test` 运行针对受影响系统的定向测试来验证修复（在运行器允许的情况下缩小到受影响的测试套件）——绝不要凭记忆编写运行器命令行，那样会丢掉引擎所需的标志（gdUnit4 在没有 `--remote-debug tcp://127.0.0.1:0` 时会挂起）。检查相邻系统是否出现回归。若 `commands.test` 未设置，或没有测试覆盖受影响系统，请说明这一点，并在热修复记录的 Testing 部分记录 `Tests: NOT RUN — [reason]`；随后由阶段 5b 的 QA 关卡承担验证工作。

用根本原因、修复细节和测试结果更新热修复记录。

---

## 阶段 5：收集批准

使用 `Agent` 工具并行请求签核：

- `subagent_type: lead-programmer` —— 审查修复的正确性和副作用
- `subagent_type: qa-tester` —— 对受影响系统运行定向回归测试
- `subagent_type: producer` —— 批准部署时机和沟通计划

三者都必须返回 APPROVE 才能继续。若任何一方返回 CONCERNS 或 REJECT，则不要部署——先暴露问题并解决它。

---

## 阶段 5b：QA 重新进入关卡

批准之后，确定部署热修复前所需的 QA 范围。通过 `Agent` 启动 `qa-lead`，提供：
- 热修复描述和受影响系统
- 阶段 5 的回归测试结果
- 所有涉及已改动文件的系统列表（使用 Grep 查找调用方）

询问 qa-lead：**完整冒烟检查是否足够，还是此修复需要定向的 team-qa 检查？**

应用其结论：
- **冒烟检查足够** —— 对热修复构建运行 `/smoke-check`。若为 PASS 或 PASS WITH WARNINGS，则进入阶段 6（将警告带入热修复记录）。若为 **FAIL**，则不要部署：带着失败的检查返回阶段 4，在那里获得修订后修复的批准，实施它（阶段 4b），然后重新运行阶段 5 的批准——包括 qa-tester 的回归运行——以及本 QA 步骤。破坏冒烟测试套件的热修复是第二次事故，而不是修复。
- **需要定向 QA 检查** —— 运行 `/team-qa feature: [affected-system]`，范围仅限已改动的系统。若 QA 返回 APPROVED 或 APPROVED WITH CONDITIONS，则进入阶段 6；若为 NOT APPROVED 或 BLOCKED，则按上述冒烟检查 FAIL 处理。
- **需要完整 QA** —— 触及核心系统的 S1 修复可能需要完整的 `/team-qa sprint`。这会延迟部署，但能防止糟糕的补丁。

**若 QA 步骤返回 `NOT ASSESSED`，说明关卡并未运行——应视为未满足，而非已满足。** 当测试套件从未执行时 `/smoke-check` 会返回该结果，当某个周期未产生已执行的证据时 `/team-qa` 会返回该结果。**NOT ASSESSED 结果不是通过**——无论来自哪个技能——而且在时间压力下，宽松的解读恰恰会显得合理，这正是此处将其写明的原因。要么获取缺失的结果——结论中会说明怎样才能使其可运行——要么将决定明确提交给 producer，作为部署未验证热修复的决定，而不是作为悄然通过的关卡。将该决定——由谁做出、为何做出——记录在热修复记录的 Testing 部分。

不要跳过此关卡。破坏其他东西的热修复比原始缺陷更糟。

---

## 阶段 6：更新缺陷状态并部署

> **停止——部署无条件需要明确批准。** 合并热修复并给补丁发布打标签是本技能中唯一不可逆的操作，因此即使分支创建（可逆）已被设关卡，它同样被设关卡。在任何合并、打标签或部署之前，使用 `AskUserQuestion`：
>
> - 提示："热修复已验证并批准。合并到 [targets]，打标签 [patch tag] 并部署？"——`[targets]` 是 `main`，仅当该发布版本有 `release/*` 分支时才加上它
> - 选项：`[A] 是 —— 合并并部署` / `[B] 仅合并到 main —— 暂缓发布` / `[C] 到此为止`
>
> 无论 `modes.automation` 为何（包括 `autonomous`），此要求都成立。紧急流程恰恰是最可能出现未经审查的不可逆步骤、且最难恢复的地方。

选择 `[A]` 时：将热修复分支合并到 `main`，若该发布版本有 `release/*` 分支也合并到它；在修复后的构建上给补丁发布打标签（下一个补丁版本，例如 `v1.2.0` → `v1.2.1`）——若有 `release/*` 分支则打在该分支头部，否则打在热修复分支头部——并部署该标签，而不是 `main` 的头部。选择 `[B]` 时：仅合并到 `main`——不合并发布分支、不打标签、不部署。选择 `[C]` 时：停止——不合并、不打标签、不部署，也不更新缺陷文件；热修复记录的 Status 保持 IN PROGRESS，并说明这一点。

> **除非你验证过，否则回移植不算已验证。** frontmatter 中宣称"backport verified"。合并后，确认修复存在于 `main`（主干）上——以及该发布版本的 `release/*` 分支上（若有）——并说明结果。未回移植的热修复意味着该缺陷会在从 `main` 打标签的下一个发布版本中重现，这是最常见的单一热修复回归。

若存在原始缺陷文件，则更新它——像 `/bug-report verify` 那样，在 `production/qa/bugs/` 中按编号找到它。先询问："我可以将下面的修复记录更新到 `production/qa/bugs/[bug file]` 并将其 Status 设为 `Fixed — Pending Verification` 吗？"

```markdown
## Fix Record
**Fixed in**: hotfix/[branch-name] — [commit hash or description]
**Fixed date**: [date]
**Status**: Fixed — Pending Verification
```

在缺陷文件头部设置 `**Status**: Fixed — Pending Verification`。

输出部署摘要。其标题遵循阶段 6 的答案——选择 `[A]` 时为 `Hotfix Deployed: [short-name]`，选择 `[B]` 时为 `Hotfix Merged to main — release held: [short-name]`——并且在 `[B]` 情况下，结尾行省略 Tag，因为未创建标签：

```
## Hotfix Deployed: [short-name]

**Severity**: [S1/S2]
**Root cause**: [one line]
**Fix**: [one line]
**QA gate**: [Smoke check PASS / Team-QA APPROVED / NOT ASSESSED — [why, and whose
             explicit decision it was to deploy anyway]]
**Approvals**: lead-programmer ✓ / qa-tester ✓ / producer ✓
**Backport**: [verified present on `main` (and the `release/*` branch, if the
              release has one) — or NOT VERIFIED, with what was not checked]
**Rollback plan**: [from Phase 2 record]

Merge to: [targets] · Tag: [patch tag]
Next: /bug-report verify [BUG-ID] after deploy to confirm resolution
```

### 规则
- 热修复必须是修复问题的最小变更——不清理、不重构
- 每个热修复在部署前都必须有文档化的回滚计划
- 热修复分支从它所修复的发布版本开始——其标签，或其 `release/*` 分支（若存在）——并合并到 `main`（主干），仅当该 `release/*` 分支存在时才合并到它；补丁发布被打上标签
- 所有热修复都需要在 48 小时内进行事后复盘
- 若修复复杂到需要超过 4 小时，则上报给 `technical-director`

---

## 阶段 7：部署后验证

部署后，运行 `/bug-report verify [BUG-ID]` 以确认修复在已部署构建中解决了问题。

若为 VERIFIED FIXED：运行 `/bug-report close [BUG-ID]` 正式关闭它。
若为 STILL PRESENT：热修复失败——立即重新打开、评估回滚并上报。
若为 CANNOT VERIFY：修复未确认——不要关闭缺陷；在已部署构建中执行其复现步骤，然后再次运行 `/bug-report verify [BUG-ID]` 并回答其手动游玩问题以确定结果。

在 48 小时内安排事后复盘。`/retrospective` 复盘的是冲刺或里程碑，而不是事故：使用 `.claude/docs/templates/incident-response.md` 记录复盘，并在下一次 `/retrospective` 中提出其经验教训。

使用 `AskUserQuestion`：
- 提示："热修复完成。下一步是什么？"
- 选项：
  - `[A] 运行 /smoke-check 验证修复`
  - `[B] 运行 /patch-notes 记录本次热修复`
  - `[C] 到此为止`
