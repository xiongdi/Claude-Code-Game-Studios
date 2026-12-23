# /create-architecture — 阶段 8：交接

> 属于 `/create-architecture` 的一部分。`SKILL.md` 指明了何时读取本文件；它所解析的设置以及其后续标题下的规则在此仍然适用。

## 阶段 8：交接

**步骤 1 — 更新会话状态**：向 `production/session-state/active.md` 写入一份摘要，涵盖：已写入的产物、TD/LP 签核结论、任何阻塞项、仍需完成的 ADR，以及下一步。

**步骤 2 — 输出交接内容**，严格使用以下模板（不得使用自由格式的散文，不得改写章节标题）：

---

## 架构已完成

`docs/architecture/architecture.md` v[N] — [TD-ARCHITECTURE: APPROVE / CONCERNS (accepted) / REVISED after CONCERNS / REVISED after REJECT / NOT ASSESSED / skipped — [mode] mode]。 [用一句话说明该架构涵盖的内容。]

---

## 接下来运行这些 ADR

**1. `/architecture-decision "[Title]"` → ADR-[XXXX]**
[一句话：它定义了哪些内容，以及它解除了哪些阻塞。]

**2. `/architecture-decision "[Title]"` → ADR-[XXXX]**
[一句话。]

**3. `/architecture-decision "[Title]"` → ADR-[XXXX]**
[一句话。]

**然后：** `/architecture-review`，并在其通过且这些 ADR 被接受后运行 `/create-control-manifest` —— 它会将这些 ADR 转换为层规则清单。

按优先级顺序列出阶段 6 中的前 3 项。如果剩余不足 3 项，则只列出尚未完成的事项。

---

## 门禁检查就绪情况

> **在运行 `/gate-check pre-production` 之前必须完成：**
> - [ ] 接受 ADR：[列出必须被接受的 Proposed ADR ID]
> - [ ] 编写 ADR：[列出仍需编写的 ADR ID]
> - [ ] 运行 `/architecture-review` —— 写入评审报告以及门禁所读取的可追溯性索引（`docs/architecture/requirements-traceability.md`）
> - [ ] 运行 `/test-setup` —— 搭建 `tests/unit/`、`tests/integration/`、CI 工作流以及一个示例测试文件
> - [ ] 运行 `/ux-design` —— 创建 `design/ux/interaction-patterns.md` 和 `design/accessibility-requirements.md`
>
> 当所有复选框都勾选后，运行 `/gate-check pre-production`。

如果没有任何阻塞项，则改为写入：
> 无阻塞项 —— 现在运行 `/gate-check pre-production`。

---

## 需要关注的问题

| ID | 摘要 | 优先级 | 解决路径 |
|----|---------|----------|-----------------|
| QQ-XX | [简短描述] | High / Medium / Low | [解决该问题的 ADR 或系统] |

如果没有未解决的 QQ，则完全省略本节。

---

（交接结束。不要在结束分隔线之后添加任何结尾评论。）

---
