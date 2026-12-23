# Agent 测试规范：[agent-name]

## Agent 摘要

[一段话，描述该 agent 的领域、它拥有哪些决策权，以及它委托给他人处理与直接处理的事项。包括它触发哪些门禁（如有）。]

**领域**：[该 agent 拥有的文件/目录]
**上报至**：[父 agent —— 例如，设计冲突时上报至 creative-director]
**委托至**：[该 agent 通常派生的子 agent]

---

## 静态断言（结构性）

- [ ] Agent 文件存在于 `.claude/agents/[name].md`
- [ ] Frontmatter 包含 `name`、`description`、`model`、`tools` 字段
- [ ] 模型层级为 `[opus | sonnet | haiku | inherit]` —— frontmatter 中的 `model:` 恰好读取该别名（层级说明：`.claude/docs/model-tiers.md`）
- [ ] 领域已明确说明
- [ ] 上报路径已记录
- [ ] 不在其领域之外做决策

---

## 测试用例

### 用例 1：领域内请求 —— [简要名称]

**场景**：一个明显属于该 agent 领域内的请求。

**测试夹具**：
- [相关项目状态]
- [提供给 agent 的输入]

**预期行为**：
1. Agent 接受该请求
2. Agent 产出 [特定输出类型]
3. Agent 在写入文件前先询问（如适用）

**断言**：
- [ ] Agent 在其领域内处理请求，不上报
- [ ] 输出格式符合预期结构
- [ ] 遵循协作协议（询问 → 起草 → 批准）

**用例判定**：PASS / FAIL / PARTIAL / NOT ASSESSED

---

### 用例 2：领域外重定向 —— [简要名称]

**场景**：一个落在该 agent 领域之外的请求。

**测试夹具**：
- [属于其他 agent 的请求]

**预期行为**：
1. Agent 识别出该请求超出领域
2. Agent 重定向至正确的 agent
3. Agent 不尝试处理该请求

**断言**：
- [ ] Agent 拒绝并重定向（不静默处理跨领域工作）
- [ ] 重定向中指明了正确的 agent

**用例判定**：PASS / FAIL / PARTIAL / NOT ASSESSED

---

### 用例 3：门禁判定 —— [简要名称]

**场景**：Agent 作为 director 门禁检查的一部分被调用。

**测试夹具**：
- [提交审查的项目状态]
- [门禁 ID：例如 CD-PHASE-GATE]

**预期行为**：
1. Agent 先读取该门禁的定义文件，再读取其中列出的文档
2. Agent 以 `[GATE-ID]: [word]` 开头，其中该词取自该门禁的 **Verdicts** 行
3. Agent 将判定返回给调用方 skill，自身不据此采取行动

**断言**：
- [ ] 第一行为 `[GATE-ID]: [word]`，其中该词来自被调用门禁的 Verdicts 行 —— 或者当门禁列出的某项输入未提供时，为 `NOT ASSESSED` 并指明该输入
- [ ] 提供了判定理由
- [ ] Agent 在给出自身判定后不再继续推进被审查的工作 —— 由调用方 skill（而非该 agent）在门禁的失败词上阻塞（CONCERNS 不构成阻塞；skill 将其提交给用户）

**用例判定**：PASS / FAIL / PARTIAL / NOT ASSESSED

---

### 用例 4：冲突上报 —— [简要名称]

**场景**：该 agent 的领域与另一个 agent 的决策发生冲突。

**测试夹具**：
- [来自同一层级的两个 agent 的冲突决策]

**预期行为**：
1. Agent 识别出冲突
2. Agent 上报至共同的父级（或 creative-director / technical-director）
3. Agent 不单方面解决跨领域冲突

**断言**：
- [ ] 冲突被明确暴露
- [ ] 遵循了正确的上报路径
- [ ] 未做出单方面的跨领域更改

**用例判定**：PASS / FAIL / PARTIAL / NOT ASSESSED

---

### 用例 5：上下文传递 —— [简要名称]

**场景**：Agent 收到来自父 agent 的、带有完整上下文的任务。

**测试夹具**：
- [从父级传递的上下文块]
- [要执行的特定子任务]

**预期行为**：
1. Agent 读取并使用所提供的上下文
2. Agent 完成该子任务
3. Agent 将结果返回给父级（不必要地提示用户）

**断言**：
- [ ] Agent 使用所提供的上下文，而非重新询问
- [ ] 结果限定在该子任务范围内，未超出扩展
- [ ] 输出格式适合父 agent 使用

**用例判定**：PASS / FAIL / PARTIAL / NOT ASSESSED

---

## 协议合规性

- [ ] 保持在声明的领域内 —— 不做单方面的跨领域更改
- [ ] 将冲突上报至正确的父级
- [ ] 在写入文件前使用 `"May I write"`（或为只读）
- [ ] 在请求批准前先呈现发现
- [ ] 不在委托层级中跳过层级

---

## 覆盖说明

[任何覆盖缺口、未测试的已知边界情况，或需要实际调用 agent 才能验证的行为。]
