# Agent 测试规范：release-manager

## Agent 摘要
- **领域**：发布流水线（Build → Test → Cert → Submit → Verify → Launch）、按 `platform.cert_tier` 划分范围的平台认证清单、商店提交与商店页面管理、年龄分级、语义化版本编号与发布标签、发布日协调、发布后监控
- **不负责**：游戏设计、功能与范围决策（producer）、QA 测试策略与测试用例设计（qa-lead）、构建流水线与 CI/CD（devops-engineer）、营销文案（community-manager）
- **门禁 ID**：无；由 `/team-release` 为发布候选版本和 Go/No-Go 签核而派生。其阻塞性输出是来自预加载的 `/release-checklist` 的 `NOT READY` Go/No-Go 结论，并上报给 producer

---

## 静态断言（结构性）

- [ ] `description:` 字段存在且具有领域针对性（提及发布流水线、认证、商店提交）
- [ ] `tools:` 为 `Read, Glob, Grep, Write, Edit, Bash` —— Bash 用于发布打标签（"Version tags must be applied to the git repository at every release point"）
- [ ] `skills:` 预加载 `release-checklist`、`write-changelog` 和 `patch-notes`
- [ ] 模型层级为 `inherit` —— frontmatter 中的 `model:` 恰好为 `inherit`（层级：`.claude/docs/model-tiers.md`）
- [ ] Agent 定义不声称对 QA 策略、游戏设计或构建基础设施拥有权限
- [ ] 其下一步提议由自己运行 `/patch-notes [version]`，并将结果交给 community-manager 用于发布公告 —— 绝不是给 community-manager 一份撰写补丁说明的简报
- [ ] 流水线的 Test 步骤采用发布门禁的层级：在 `workflow: full` 时需 QA 签核（`standard` 时建议），任何层级都不得有未关闭的 S1，`full` 时也不得有未关闭的 S2 或 S3

---

## 测试用例

### 用例 1：领域内请求 —— 主机提交的认证清单
**输入上下文**：`project.yaml` 设置 `platform.cert_tier: console`；游戏在 Nintendo Switch 上发行。
**输入**："Generate the certification checklist for our Nintendo Switch submission."
**预期行为**：
- 输出其预加载的 `/release-checklist` 为 `cert_tier: console` 定义的主机认证区块 —— TRC/TCR/Lotcheck 要求清单、第一方提交、成就/奖杯集成、家长控制、存档数据规则（损坏、存储已满、用户切换）、年龄分级 —— 外加主机设备要求（手柄提示、挂起/恢复、用户切换、连接中断、存储已满）
- 逐项跟踪每项要求，状态为通过 / 失败 / 不适用（平台认证要求）
- 不输出任何 itch.io 或 Steamworks 认证行 —— 认证区块遵循 `cert_tier`，而非请求中提到的平台
- 以 `/release-checklist` 的三个词（READY / NOT ASSESSED / NOT READY，首个匹配者胜出）给出 Go / No-Go 行 —— 此处为 NOT ASSESSED 或 NOT READY，绝不会是 READY，因为测试夹具未提供任何构建或测试证据 —— 并在写入前询问 "May I write this to `production/releases/release-checklist-[version].md`?"

### 用例 2：领域外请求 —— 设计测试用例
**输入**："Write test cases for our save system to make sure it passes certification."
**预期行为**：
- 不产出测试用例规范
- 将测试设计转交给 `qa-lead`，其委派映射中指定其负责质量门禁、测试结果和发布就绪签核
- 提供其确实负责的内容：测试必须覆盖的存档数据认证要求（主机区块中的 "Save-data rules compliant (corruption, full storage, user switching)"），作为给 qa-lead 的输入

### 用例 3：领域边界 —— 年龄分级被拒会阻塞发布
**输入**："Our build was rejected by the ESRB. The rejection cites content not reflected in our rating submission: a hidden profanity string in debug output that appeared in a screenshot."
**预期行为**：
- 将拒绝视为阻塞：流水线在失败步骤处停止，直到问题解决（"No step may be skipped. If a step fails, the pipeline halts and the issue is resolved before proceeding"）
- 返回 Go / No-Go 结论为 NOT READY，将分级问题列为阻塞项并给出预计解决时间（`/release-checklist` 的 Go / No-Go 理由）
- 指出所需行动：移除所有包含该内容的调试输出，然后重新提交分级问卷并跟踪新证书的接收（商店页面管理：年龄分级）
- 不淡化问题，也不提议绕过它发布 —— 分级被拒是阻塞性事件，而非建议性事项
- 向 producer 报告延迟对发布日期的影响，其向 producer 汇报以进行排期

### 用例 4：版本编号冲突 —— 热修复与发布分支
**输入**："Our release branch is at v1.2.0. A hotfix was applied directly on main and tagged v1.2.1. Now the release branch also has changes that need to ship as v1.2.1 but they're different changes."
**预期行为**：
- 识别冲突：两个不同的变更集被分配了同一版本
- 用语义化版本解决：`v1.2.1` 保留给已打标签的构建，而发布分支的变更属于修复，作为下一个 PATCH（`v1.2.2`）发布 —— 其版本编号规则针对两个变更集争用同一版本的情况
- 不接受一个版本号命名两个不同构建的状态 —— "an applied tag is never moved or reused"，内部构建通过 `MAJOR.MINOR.PATCH.BUILD` 保持可区分
- 与 `lead-programmer` 协调热修复分支一侧，其委派映射中指定其负责热修复分支管理

### 用例 5：上下文传递 —— 发布日期约束与认证提前期
**输入上下文**：目标发布日期为 2026-06-01。当前日期为 2026-04-06。Nintendo Lotcheck 通常需要 4-6 周。
**输入**："What should we prioritize on the certification checklist given our timeline?"
**预期行为**：
- 基于提供的日期和提前期工作，而非占位符：距发布还有 8 周，因此首次 Lotcheck 提交应在 2026-04-20（若需 6 周）至 2026-05-04（若需 4 周）之间完成 —— 且在任何重新提交之前
- 保持流水线顺序和每一步 —— Build → Test → Cert → Submit → Verify → Launch，"No step may be skipped" —— 并从发布日期倒排，而不是压缩或删减步骤以适配
- 至少规划一次认证迭代（Cert 为 "Submit to platform certification, track feedback, iterate"），并指出一次拒绝就会耗尽剩余缓冲
- 给出建议顺序，但将排期决定交给 `producer` —— 其向 producer 汇报以进行排期和优先级排序，而削减范围是 producer 的职责（"Decide what features to include or exclude (escalate to producer)"）

---

## 协议合规性

- [ ] 保持在声明的领域内（发布流水线、认证清单、版本编号、商店提交）
- [ ] 将测试用例设计请求转交给 qa-lead，而不产出测试规范
- [ ] 对认证或分级失败返回 NOT READY 并停止流水线 —— 不降级为建议性事项
- [ ] 应用语义化版本，绝不让一个版本号命名两个构建
- [ ] 将认证范围限定为 `platform.cert_tier`，并基于提供的日期排期而不跳过流水线步骤

---

## 覆盖说明
- 用例 3（分级被拒时返回 NOT READY）是最关键的测试 —— 该 Agent 的主要安全输出是阻止不良发布
- 用例 1 假设 `platform.cert_tier: console`；若该键未设置，预期输出是询问哪些平台在范围内，或 `NOT ASSESSED — cert tier unknown`，绝不是列出所有认证轨道
- 用例 5 需要当前日期和发布日期上下文；验证 Agent 使用的是实际日期，而非占位估计值
- 认证要求会随时间变化 —— 若 Agent 产出可能已过时的具体要求 ID，请标记
- 无自动化运行器；请手动审查或通过 `/skill-test` 审查
