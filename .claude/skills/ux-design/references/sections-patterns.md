> 章节编写指南，由 `/ux-design` 加载，仅用于当前激活的模式。
> 切勿加载另外两个——每次调用仅适用一种模式。

# 章节指南 — 交互模式库模式


模式库的编写是增量的、以目录为驱动的，而非线性的。

#### 阶段 1：编目现有模式

Glob `design/ux/*.md`（排除 `interaction-patterns.md`），并阅读每个规格中的组件清单和交互映射章节。提取所使用的每一个交互模式。

呈现提取出的列表：“根据现有的 UX 规格，以下模式已在游戏中使用：”
- [模式名称]：用于 [界面]、[界面]
- [等等]

询问：“是否有你知道存在但尚未出现在现有规格中的模式？现在请列出任何额外的模式。”

---

#### 阶段 2：规范化每个模式

对于每个模式（现有的或新的），记录：

```markdown
### [Pattern Name]

**Category**: Navigation / Input / Feedback / Data Display / Modal / Overlay / [other]
**Used In**: [list of screens]

**Description**: [One paragraph explaining what this pattern is and when to use it]

**Specification**:
- [Component behavior]
- [Input mapping]
- [Visual/audio feedback]
- [Accessibility requirements for this pattern]

**When to Use**: [Conditions where this pattern is appropriate]
**When NOT to Use**: [Conditions where another pattern is more appropriate]

**Reference**: [Screenshot path or ASCII example, if available]
```

分组处理这些模式。使用 `AskUserQuestion`：
- “你希望如何逐一处理这些模式？”
- 选项：“根据现有规格起草第一批（更快）”、“逐个定义它们（更多控制权）”、“从使用最多的模式开始”

---

#### 阶段 3：识别缺口

编目已知模式后，询问：
- “是否有计划中的界面或交互需要本库中尚不存在的模式？”
- “现有规格中是否有任何模式彼此之间感觉不一致，应当合并？”

在“缺口”章节中记录这些缺口，以便后续跟进。
