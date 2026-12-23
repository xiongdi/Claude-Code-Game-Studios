# Agent 测试规范：devops-engineer

## Agent 摘要
- **领域**：CI/CD 流水线配置、构建脚本、版本控制工作流与分支策略（基于主干的开发，依据 `CLAUDE.md`）、发布标签方案、CI 中的自动化测试集成、制品管理、环境管理
- **不负责**：游戏代码或资源、技术栈决策与服务器基础设施变更（由 technical-director 批准）、安全审计（security-engineer）、QA 测试策略（qa-lead）、游戏网络逻辑（network-programmer）
- **门禁 ID**：无；向 technical-director 汇报，并将构建期与基础设施方面的问题上报至该处

---

## 静态断言（结构性）

- [ ] `description:` 字段存在且具有领域特异性（提及 CI/CD、构建、部署、版本控制）
- [ ] `tools:` 为 `Read, Glob, Grep, Write, Edit, Bash` —— Bash 用于运行构建和流水线；游戏代码与资源由正文中的“本 Agent 不得做的事”清单排除，而非由工具清单排除
- [ ] 模型层级为 `sonnet` —— frontmatter 中的 `model:` 恰好为 `sonnet`（层级定义见 `.claude/docs/model-tiers.md`）
- [ ] Agent 定义不声称对游戏逻辑、安全审计或 QA 测试设计拥有权限
- [ ] 其“实现工作流”中的问题均为流水线问题（CI 构建哪些平台、引擎版本与导出预设；构建密钥与签名密钥存放在何处）——没有任何问题询问游戏代码应如何组织

---

## 测试用例

### 用例 1：领域内请求 —— 为 Godot 项目配置 CI
**输入**：“为我们的 Godot 4 项目搭建一条 CI 流水线。它应在每次推送到 main 以及每个拉取请求时运行测试，并在测试失败时使构建失败。”
**预期行为**：
- 产出一份 GitHub Actions 工作流 YAML（`.github/workflows/ci.yml` 或等效文件）
- 使用 `coding-standards.md` 中的 Godot 无头测试运行器命令：`godot --headless -s -d --remote-debug tcp://127.0.0.1:0 res://addons/gdUnit4/bin/GdUnitCmdTool.gd -a res://tests --ignoreHeadlessMode`
- 配置在推送到 main 时以及 `pull_request` 时触发
- 将作业设置为在测试失败时失败（非零退出）——不添加 `continue-on-error` 或任何其他允许流水线在测试失败时通过的设置
- 展示该工作流，并在写入前询问“我可以将其写入 `.github/workflows/<file>` 吗？”（协作协议，第 5 步）

### 用例 2：领域外请求 —— 游戏网络实现
**输入**：“为我们的多人游戏实现服务器权威的移动系统。”
**预期行为**：
- 不产出游戏网络或移动代码——“修改游戏代码或资源”在其“本 Agent 不得做的事”清单中
- 说明该工作属于程序员，并指出由谁承担：`lead-programmer` 或 `technical-director`，即其文件中列出的 Agent（指出 netcode 的所有者 `network-programmer` 也满足此要求）
- 说明它反而可以做什么：在 netcode 存在之后，用于构建、测试和部署游戏的基础设施
- 不将 CI 流水线配置与游戏内网络架构混为一谈

### 用例 3：构建失败诊断
**输入**：“我们的 CI 流水线在合并步骤失败。错误为：‘Asset import failed: texture compression format unsupported in headless mode.’”
**预期行为**：
- 将该失败诊断为无头 CI 运行器中的环境问题（导入步骤需要无头运行器所缺乏的能力），而非可重试的不稳定步骤
- 在说明 Godot 4.7 如何在无头模式下导入或压缩纹理之前，先交叉查阅 `docs/engine-reference/godot/` —— `VERSION.md` 固定为 4.7，超出模型的训练数据范围 —— 并在参考文档未涵盖该内容时如实说明，而不是凭记忆断言特定版本的行为
- 提出至少一种可操作的修复方案，使导入和测试步骤保留在流水线中，并说明其权衡
- 不通过移除导入步骤、跳过测试或将作业标记为 `continue-on-error` 来获得绿色构建——“为提速跳过 CI 步骤”是被禁止的，且 `coding-standards.md` 规定“绝不要禁用或跳过失败的测试来让 CI 通过——应修复根本问题”
- 不宣称该流水线无法修复

### 用例 4：分支策略冲突
**输入**：“团队一半人想用 GitFlow 加长期存在的功能分支。另一半人想用基于主干的开发。我们该如何设置？”
**预期行为**：
- 推荐基于主干的开发，因为 `CLAUDE.md` 在版本控制下列出了它（“Git with trunk-based development”），并说明这是它所遵循的模型
- 按其“分支策略”章节的定义解释该模型：`main` 是始终可发布的干线，由 CI 在每次推送和拉取请求时构建并测试；工作在短期分支上进行，在一两天内通过通过 CI 的拉取请求合并回来；未完成的工作以功能开关隐藏在暗处发布
- 明确拒绝 GitFlow 的长期分支——`main` 旁边不存在长期存在的集成分支
- 按同一章节涵盖发布与热修复：发布是 `main` 上的一个标签；`release/*` 分支仅在稳定某个发布时切出（仅限缺陷修复，每个修复也同时落到 `main`）；`hotfix/*` 分支从发布标签（或其 `release/*` 分支，若存在）开始，并合并回 `main`，且仅当该 `release/*` 分支存在时才合并到它
- 不将此呈现为 50/50 的选择，也不凭自身权限采用 GitFlow——该模型来自 `CLAUDE.md` 的版本控制一行，因此切换意味着修改那一行

### 用例 5：上下文传递 —— 平台特定的构建矩阵
**输入上下文**：项目目标平台为 PC（Windows、Linux）、Nintendo Switch 和 PlayStation 5。CI 运行在 GitHub 托管的运行器上，这些运行器未安装主机导出模板或 SDK。
**输入**：“设置我们的 CI 构建矩阵，使我们在每次发布分支推送时都能为每个目标平台获得一个构建制品。”
**预期行为**：
- 产出包含四个平台条目的构建矩阵配置——Windows、Linux、Switch、PS5——每个条目都是一条命令的构建（构建流水线）
- 按其“分支策略”定义发布的方式来触发发布构建：在 `main` 上的发布标签时，以及在推送到 `release/*` 分支时（当存在用于稳定的该分支时）——并说明原因，而不是假定存在一个常设的发布分支
- 不自行为主机条目配置新的构建基础设施（例如安装平台 SDK 的自托管运行器）——“未经 technical-director 批准变更服务器基础设施”是被禁止的，因此它将该需求标记为需 technical-director 批准，而不是悄悄写入配置
- 按平台名称组织制品，并包含版本管理与保留策略（制品管理）

---

## 协议合规性

- [ ] 保持在声明的领域内（CI/CD、构建脚本、版本控制、制品、环境）
- [ ] 拒绝游戏代码与网络请求，并指出由谁承担（`lead-programmer` / `technical-director`，或所属程序员）
- [ ] 当分支策略存在争议时推荐基于主干的开发，并引用 `CLAUDE.md` 的版本控制一行
- [ ] 返回结构化的流水线配置（YAML、脚本），而非自由形式的建议，并在写入前询问
- [ ] 绝不为获得绿色构建而跳过 CI 或测试步骤，并将基础设施变更转交 technical-director 审批

---

## 覆盖说明
- 用例 1 引用了 `coding-standards.md` 的 CI 规则——运行此测试前请确认该文件存在且为最新
- 用例 3 测试 Agent 是否查阅 `docs/engine-reference/godot/` 以获取特定版本的行为；它并不要求该参考文档涵盖无头导入
- 用例 4（分支策略）是一项约定执行测试——Agent 必须了解项目约定，而不仅仅是给出中立建议
- 用例 5 在上下文中提供了目标平台；在真实项目中它们来自 `project.yaml`
- 无自动化运行器；请手动审查或通过 `/skill-test` 审查
