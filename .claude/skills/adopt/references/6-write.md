# /adopt — 阶段 6 与 6b：编写采用计划与报告审查模式

> 属于 `/adopt` 的一部分。`SKILL.md` 指明了何时阅读本文件；它所解析的设置以及其后续标题下的规则在此同样适用。

## 阶段 6：编写采用计划

**本文件内容：**

- 阶段 6：采用计划模板，然后写入
- 阶段 6b：报告审查模式

如果获得批准，请按以下结构写入 `docs/adoption-plan-[date].md`：

```markdown
# Adoption Plan

> **Generated**: [date]
> **Project phase**: [phase]
> **Engine**: [name + version, or "Not configured"]
> **Template version**: v1.0+

Work through these steps in order. Check off each item as you complete it.
Re-run `/adopt` anytime to check remaining gaps.

---

## Step 1: Fix Blocking Gaps

[One sub-section per blocking gap with problem, fix command, time estimate, checkbox]

---

## Step 2: Fix High-Priority Gaps

[One sub-section per high gap]

---

## Step 3: Bootstrap Infrastructure

[At `workflow: minimal`, replace 3a–3d with one line: "Not on the minimal path —
the brief's build order is the plan. Next: `/create-stories` (or `/dev-story`
once stories exist)."]

### 3a. Register existing requirements (creates tr-registry.yaml)
Run `/architecture-review` — even if ADRs already exist, this run bootstraps
the TR registry from your existing GDDs and ADRs.
**Time**: 1 session (review can be long for large codebases)
- [ ] tr-registry.yaml created

### 3b. Create control manifest
Run `/create-control-manifest`
**Time**: 30 min
- [ ] docs/architecture/control-manifest.md created

### 3c. Create sprint tracking file
Run `/sprint-plan update`
**Time**: 5 min (if sprint plan already exists as markdown)
- [ ] production/sprint-status.yaml created

### 3d. Set authoritative project stage
Run `/gate-check [current-phase]` (the gate into the phase the project is in;
at Concept there is none — Concept is the default stage, nothing to run)
**Time**: 5 min
- [ ] `project.stage` in `project.yaml` written (legacy `production/stage.txt` also updated)

---

## Step 4: Medium-Priority Gaps

[One sub-section per medium gap]

---

## Step 5: Optional Improvements

[One sub-section per low gap]

---

## What to Expect from Existing Stories

Existing stories continue to work with all template skills. New format checks
(TR-ID validation, manifest version staleness) auto-pass when the fields are
absent — so nothing breaks. They won't benefit from staleness tracking until
regenerated. Do not regenerate stories that are in progress or done.

---

## Re-run

Run `/adopt` again after completing Step 3 to verify all blocking and high gaps
are resolved. The new run will reflect the current state of the project.
```

---

## 阶段 6b：报告审查模式

**不要写入审查模式。** `modes.review_mode` 是 `modes.rigor` 所面向的六个旋钮之一：在 `project.yaml` 中固定它会遮蔽 rigor 展开，而遗留的 `production/review-mode.txt` 在解析顺序中位于该展开*之上*，因此无论写入哪一个，都会永久冻结 director-review 深度——`/start` 和 `project.yaml` 的头部注释都说明了这条规则。

改为报告上述引导过程所解析出的值：“审查模式解析为 `[value]`——来自 `modes.rigor`，除非有东西将其固定。”如果用户想要不同的深度，请指引他们修改 `modes.rigor`，或者有意地通过 `/project-settings --local modes.review_mode=<full|lean|solo>` 将其固定（在 `project.local.yaml` 中的个人覆盖）。

---
