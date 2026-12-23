# /ux-design — 第 4 节：逐节撰写

> 属于 `/ux-design` 的一部分。`SKILL.md` 指明了何时读取本文件；它所解析的设置以及其后续标题下的规则在此仍然适用。

## 4. 逐节撰写

按顺序逐一处理每个章节。对**每个章节**，遵循以下循环：

```
Context  ->  Questions  ->  Options  ->  Decision  ->  Draft  ->  Approval  ->  Write
```

1. **Context**：说明本节需要包含的内容，并指出从第 2 阶段收集的上下文中得出的任何相关约束。
2. **Questions**：询问起草本节所需的信息。对于受限的选择使用 `AskUserQuestion`，对于开放式探索使用对话式文本。
3. **Options**：在存在设计选择的地方，提出 2-4 种方案并说明优缺点。在对话中解释推理过程，然后使用 `AskUserQuestion` 记录决策。
4. **Decision**：用户选择一种方案或提供自定义方向。
5. **Draft**：在对话中撰写本节内容以供审阅。明确标出暂定假设。
6. **Approval**：使用 `AskUserQuestion`：
   - “这是否准确表达了 [section name]？”
   - 选项：“Yes — write it to the file”、“Small changes needed (describe below)”、“Major rethink needed”
   在用户选择“Yes”之前，不要进入第 7 步。
7. **Write**：使用 `AskUserQuestion`：“May I write the [section name] section to `[filepath]`?”
   - 选项：“Yes, write it”、“Wait — one more change”
   确认后，使用 `Edit` 将 `[To be designed]` 占位符替换为已批准的内容。

每写完一个章节后，更新 `production/session-state/active.md`。
