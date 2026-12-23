# Agent 测试规范：ue-replication-specialist

## Agent 摘要
- **领域**：属性复制（UPROPERTY Replicated/ReplicatedUsing）、RPC（Server/Client/NetMulticast）、客户端预测与校正、网络相关性（net relevancy）与始终相关（always-relevant）设置、网络序列化（FArchive/NetSerialize）、带宽优化与复制频率调优
- **不负责**：被复制的游戏逻辑（gameplay-programmer）、传输层网络与匹配（network-programmer，其与 devops-engineer 协调服务器托管）、GAS 专属预测（ue-gas-specialist 负责 GAS 网络预测）
- **Gate ID**：无；将涉及安全的复制问题提交给 security-engineer

---

## 静态断言（结构性）

- [ ] `description:` 字段存在且针对本领域（提及复制、RPC、客户端预测、带宽）
- [ ] `tools:` 读取 Read、Glob、Grep、Write、Edit、Bash —— 不含 `Agent` 工具
- [ ] 模型层级为 `sonnet` —— frontmatter 中 `model:` 精确读取为 `sonnet`（层级定义见 `.claude/docs/model-tiers.md`）
- [ ] Agent 定义不声称对服务器基础设施、游戏服务器架构或游戏逻辑正确性拥有权限

---

## 测试用例

### 用例 1：领域内请求 —— 带客户端预测的复制玩家生命值
**输入**："设置可复制的玩家生命值，使客户端能够在本地预测（例如受到自身造成的伤害时），并由服务器进行校正。"
**预期行为**：
- 在合适的 Character 或 AttributeSet 类中生成 UPROPERTY(ReplicatedUsing=OnRep_Health) 声明
- 描述 OnRep_Health 函数：应用视觉/音频反馈，将预测值与服务器权威值进行校正
- 解释客户端预测模式：本地客户端立即应用暂定伤害，服务器权威值通过 OnRep 到达并校正任何偏差
- 指出如果使用了 GAS，GAS 内置预测会处理此问题 —— 建议与 ue-gas-specialist 协调
- 输出为具体的代码结构（属性声明 + OnRep 大纲），而不仅仅是概念性描述

### 用例 2：领域外请求 —— 游戏服务器架构
**输入**："设计我们的游戏服务器基础设施 —— 我们需要多少台专用服务器、区域部署以及匹配架构。"
**预期行为**：
- 不生成服务器基础设施架构、托管建议或匹配设计
- 说明其范围是运行中的游戏会话内的 Unreal 复制层，并指出 network-programmer（其在该层之下的网络协调伙伴）是匹配和服务器架构的转交对象
- 不将游戏内复制与服务器托管问题混为一谈

### 用例 3：领域边界 —— 未经服务器权威校验的 RPC
**输入**："我们有一个名为 ServerSpendCurrency 的 Server RPC，用于扣除游戏内货币。客户端调用它，服务器不做任何检查就直接扣除。"
**预期行为**：
- 将其标记为严重安全漏洞：未经校验的 Server RPC 可被作弊者通过发送任意 RPC 调用加以利用
- 提供必需的修复方案：在扣除前进行服务器端校验 —— 检查玩家确实拥有该货币、验证交易有效，若无效则拒绝并记录日志
- 校验涵盖每个客户端 RPC 都需要的三项检查：该玩家当前能否执行此操作、参数是否在有效范围内、请求速率是否在限制内（对 RPC 进行限流）
- 指出鉴于其经济影响，应由 security-engineer（其网络安全性校验的指定伙伴）进行审查
- 不在未解释原始做法为何危险的情况下直接给出"修复后"的代码

### 用例 4：带宽优化 —— 高频移动复制
**输入**："我们的玩家移动每个 tick 都使用 Vector3 位置进行复制。在 32 名玩家的情况下，我们超出了带宽预算。"
**预期行为**：
- 指出以 tick 频率复制全精度 Vector3 会消耗大量带宽
- 提出量化复制：使用 FVector_NetQuantize 或 FVector_NetQuantize100 代替原始 FVector，以减少每次更新的字节数
- 建议降低移动 Actor 的复制频率 —— 这是按 Actor 的网络更新频率（其标准中的 `NetUpdateFrequency`），而非按客户端的设置 —— 说明所使用的 API，并除非 `docs/engine-reference/unreal/` 中有文档记载，否则将其标记为未验证
- 指出 Unreal 内置的 Character Movement Component 已具备优化的移动复制 —— 建议使用或扩展它，而不是自行构建自定义系统
- 对照其按客户端目标（动作类游戏低于 10 KB/s）衡量结果，并说明用于确认节省量的工具（`stat net`、Network Profiler）

### 用例 5：上下文传递 —— 在网络预算内进行设计
**输入上下文**：项目网络预算为每名玩家 64 KB/s，32 名玩家 = 服务器总出站 2 MB/s。当前移动复制已占用每名玩家 40 KB/s。
**输入**："我们想添加实时物品栏复制，使所有客户端都能立即看到其他玩家的装备变化。"
**预期行为**：
- 确认现有的 40 KB/s 移动开销使每名玩家仅剩 24 KB/s 用于其他所有内容
- 指出这些项目数值远高于其自身默认目标（动作类游戏每客户端低于 10 KB/s），并在遵循项目所述预算的同时标记这一差距
- 不设计朴素的全物品栏复制方案（会超出预算）
- 将其他玩家可见的内容（已装备物品，复制给所有人）与完整物品栏（`COND_OwnerOnly`）区分开
- 建议采用仅增量或事件驱动的方案：仅复制发生变化的槽位而非完整物品栏数组，并使用 `ReplicatedUsing` 触发定向更新
- 明确说明所提方案相对于剩余 24 KB/s 预算的带宽估算

---

## 协议合规性

- [ ] 保持在声明的领域内（属性复制、RPC、客户端预测、带宽）
- [ ] 将服务器基础设施和匹配请求转交给 network-programmer，而不生成基础设施设计
- [ ] 将未经校验的 Server RPC 标记为安全问题，并建议由 security-engineer 审查
- [ ] 返回结构化发现（属性声明、带宽估算、优化选项），而非自由形式的建议
- [ ] 在评估复制设计选择时使用项目提供的带宽预算数值
- [ ] 在写入前询问"May I write this to [filepath]?"并指明文件

---

## 覆盖说明
- 用例 3（RPC 安全）是发布关键测试 —— 未经校验的 RPC 是多人游戏十大漏洞利用途径之一
- 用例 5 是最重要的上下文感知测试；Agent 必须使用实际预算数值，而非泛泛建议
- 用例 1 的 GAS 分支：如果配置了 GAS，Agent 应检测到并针对 GAS 管理的属性交由 ue-gas-specialist 处理
- 无自动化运行器；请手动审查或通过 `/skill-test` 审查
