> 门禁定义。生成技能会将此文件的路径传递给主管代理；由该代理读取它——父会话不应读取。

# QL-TEST-COVERAGE — QA 负责人测试覆盖率审查

代理：`qa-lead` | 模型层级：session（继承）

**触发时机**：在实现故事完成后——`/story-done` 会在将每个故事标记为 Complete 之前为其运行此检查

**需传递的上下文**：
- 已实现故事的列表及其故事类型（Logic / Integration / Visual / UI / Config）
- `tests/` 中的测试文件路径
- 该系统的 GDD 验收标准

**提示词**：
> “审查这些实现故事的测试覆盖率。所有 Logic 故事是否都由通过的单元测试覆盖？Integration 故事是否由集成测试或已记录的试玩测试覆盖？GDD 验收标准是否每一条都至少映射到一个测试？GDD 的 Edge Cases 部分中是否存在未测试的边界情况？返回 ADEQUATE（覆盖率符合标准）、GAPS [具体缺失的测试] 或 INADEQUATE [关键逻辑未经测试——不要推进]。”

**判定结果**：ADEQUATE / GAPS / INADEQUATE
