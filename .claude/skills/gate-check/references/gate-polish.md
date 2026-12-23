> 关卡定义，仅由 `/gate-check` 针对目标阶段加载。
> 切勿加载其他五个关卡——每次调用只适用一个关卡。


# 关卡：Production → Polish


**必需产物：**
- [ ] 代码根目录中的活跃代码已按子系统组织
- [ ] GDD 中的所有核心机制均已实现（将 `design/gdd/` 与代码根目录交叉核对）
- [ ] 主游戏流程可端到端游玩
- [ ] 引擎的测试根目录下存在测试文件——`tests/unit/` 和 `tests/integration/`（Godot、Web）、`Assets/Tests/EditMode/` 和 `Assets/Tests/PlayMode/`（Unity）、`Source/<Module>/Private/Tests/`（Unreal）——覆盖 Logic 和 Integration 故事
- [ ] 本冲刺的所有 Logic 故事在引擎的单元测试位置（`tests/unit/`、`Assets/Tests/EditMode/` 或 `Source/<Module>/Private/Tests/`）都有对应的单元测试文件
- [ ] 冒烟检查已运行，结论为 PASS 或 PASS WITH WARNINGS——报告存在于 `production/qa/`（`quick` 运行，标记为 `(quick — …)`，不计入：它跳过了覆盖率扫描）
- [ ] `production/qa/` 中至少存在一份 QA 计划（由 `/qa-plan` 生成），覆盖本冲刺、最终生产冲刺或本 Production 阶段——若缺失则运行 `/qa-plan`（CONCERNS——建议性，不阻塞）
- [ ] `production/qa/` 中存在 QA 签核报告（由 `/team-qa` 生成），结论为 APPROVED 或 APPROVED WITH CONDITIONS
- [ ] `production/qa/playtests/` 中记录了至少 3 次不同的试玩会话
- [ ] 试玩报告涵盖：新玩家体验、中期游戏系统和难度曲线
- [ ] 游戏概念中的乐趣假设已被明确验证或修订

**质量检查：**
- [ ] 测试通过（通过 Bash 运行测试套件）
- [ ] 任何缺陷跟踪器或已知问题中均无未关闭的 S1 Critical 缺陷
- [ ] 核心循环按设计运行（与 GDD 验收标准对比）
- [ ] 性能在预算内（检查 `project.yaml` 中的 `performance.*`，否则参考 technical-preferences.md 中的目标）
- [ ] 试玩发现已审查，关键乐趣问题已解决（而不仅仅是记录在案）
- [ ] 未发现“困惑循环”——游戏中不存在超过 50% 的试玩者卡住且不知原因的地方
- [ ] 难度曲线与难度曲线设计文档一致（若 `design/difficulty-curve.md` 存在）
- [ ] 所有已实现的界面都有对应的 UX 规格（不存在“在代码中设计”的界面）
- [ ] 交互模式库已更新，包含实现中使用的所有模式
- [ ] 无障碍合规性已对照 `design/accessibility-requirements.md` 中承诺的等级进行验证

## 工作流层级缩减

上述检查清单是 **`full` 基线**。在较低层级时，应用已解析层级的
缩减规则；未提及的条目保持上述状态。
缩减只会*放宽*要求——只有 `workflow_overrides` 才会增加要求。

- **`full`** —— 核心机制 + Logic/Integration 测试 + 冒烟检查（PASS 或 PASS WITH WARNINGS）+ QA 签核 + 3 次以上试玩，全部必需
- **`standard`** —— QA 签核 + 逐故事测试覆盖率 → 建议；
  **核心机制 + 冒烟检查 + 可端到端游玩 + 1 次以上有记录的
  试玩 + 无未关闭的 S1 Critical 缺陷** 必需
- **`minimal`** —— **冒烟检查 + 可端到端游玩 + 无未关闭的 S1 Critical
  缺陷** 必需；核心机制交叉核对 → 建议；其余全部**取消**。
  缩减放宽的是必须*存在*什么，而非必须*可用*什么——
  仅凭“能启动”就关闭生产阶段的关卡，并没有追问游戏是否好玩。
