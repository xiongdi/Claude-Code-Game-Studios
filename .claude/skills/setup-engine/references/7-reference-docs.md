# /setup-engine — 第 7 节：填充引擎参考文档

> 属于 `/setup-engine` 的一部分。`SKILL.md` 说明了何时读取本文件；它所解析的设置以及其后续标题下的规则在此处仍然适用。

## 7. 填充引擎参考文档

**本文件内容：**

- 首先：该引擎是否已存在参考文档集？
- 本节所写一切内容的来源规则
- 若在训练数据范围内（低风险）：
- 若超出训练数据范围（中风险或高风险）：

**Web：** 参考文档已完整随附；将其与脚手架进行对比，不写入任何内容（`references/web.md`，W4）。

### 首先：该引擎是否已存在参考文档集？

**在做任何其他事情之前先检查。** 模板随附的
`docs/engine-reference/godot/`、`unity/` 和 `unreal/` **已经填充完毕**，因此
“目录存在且固定了版本”是*每一个*全新项目的状态，
而不是边缘情况。下面两个分支都写着“创建”，若在已预填充的目录上照字面执行其中任何一个，要么会覆盖精心整理的内容，要么会让 `project.yaml` 与 CLAUDE.md 导入的参考文档相互矛盾。

读取 `docs/engine-reference/<engine>/VERSION.md`，并将其中的
**Engine Version** 与第 3 节所选的版本进行比较：

- **没有目录，或没有 `VERSION.md`** → 创建，使用下面的风险分支。
- **版本相同** → 无需重新生成。仅当你本次运行确实对照文档重新验证过时，才刷新 `Last Docs Verified`。不要为你没有检查过的日期重新盖章。仍然要写入的一行是 `Installed at pin time`，来自
  第 3 节——无论结果如何都会记录其探测结果，在此之前先询问
  “我可以在 `docs/engine-reference/<engine>/VERSION.md` 中记录 `Installed at pin time: [result]` 吗？”（这是一个受跟踪的文件）。
- **目录固定的版本比所选版本更旧** → **更新，而不是替换。** 这是常见情况。展示下面的变更，然后在编辑前询问“我可以为 [version] 更新 `docs/engine-reference/<engine>/` 下的文件吗？”
  1. 就地编辑 `VERSION.md`：新的 **Engine Version**、新的 **Project Pinned**
     和 **Last Docs Verified**、来自第 3 节的 `Installed at pin time` 行，
     以及为每个新增版本在截止后时间线中添加一行。
  2. 在 `breaking-changes.md`、`deprecated-apis.md` 和
     `current-best-practices.md` 中，以标明版本跨度的标题（`## 4.6 → 4.7`）**追加**内容。绝不要截断较早的跨度——跨两个版本迁移的项目仍然需要较早的那个。
  3. 如果截止点越过了较早的时间线行，则重新评定这些行。
- **目录固定的版本比所选版本更新** → 停止并询问。要么是有人刻意向前固定了版本，要么是版本选择有误。不要悄悄降级精心整理的参考文档。

### 本节所写一切内容的来源规则

**绝不要用训练数据填补空白。而是把空白写下来。**

这些文件的全部目的，就是成为智能体*代替*其训练数据去查阅的东西。此处一个自信但错误的条目比没有条目更糟：它会产生看起来已经验证、实则并非如此的工作成果。

- 每一条断言都必须来自你本次运行中抓取的页面。记录 URL。
- 如果官方文档没有说明模板所要求的内容——发布日期、某个子系统的行为、Web 导出的具体细节——就写
  **`NOT SOURCEABLE — <what>, not stated at <url>`** 然后继续。
- 一行 `NOT SOURCEABLE` 是成功的结果，而不是未能完成。
- 不要从一个相邻事实推断另一个事实。“迁移指南未列出物理方面的变更”不等于“物理默认值未变”；如果你记录了该推断，请将其标注为推断，并说明它依据什么。

### 若在训练数据范围内（低风险）：

询问：“我可以创建 `docs/engine-reference/<engine>/VERSION.md` 吗？”等待
确认，然后创建这个最小文件：

```markdown
# [Engine] — Version Reference

| Field | Value |
|-------|-------|
| **Engine Version** | [version] |
| **Project Pinned** | [today's date] |
| **Installed at pin time** | [Section 3 result — the installed version, or NOT DETERMINED] |
| **LLM Knowledge Cutoff** | [the cutoff from the Section 6 coverage table] |
| **Risk Level** | LOW — version is within LLM training data |

## Note

This engine version is within the LLM's training data. Engine reference
docs are optional but can be added later if agents suggest incorrect APIs.

Run `/setup-engine refresh` to populate full reference docs at any time.
```

不要创建 breaking-changes.md、deprecated-apis.md 等——它们会增加上下文成本，而价值极小。

### 若超出训练数据范围（中风险或高风险）：

通过搜索网络创建完整的参考文档集：

1. **搜索官方迁移/升级指南**：
   - `"[engine] [old version] to [new version] migration guide"`
   - `"[engine] [version] breaking changes"`
   - `"[engine] [version] changelog"`
   - `"[engine] [version] deprecated API"`

2. **从官方文档中抓取并提取**：
   - 从训练截止点到当前版本之间各版本间的破坏性变更
   - 已弃用的 API 及其替代方案
   - 新功能与最佳实践

询问：“我可以在 `docs/engine-reference/<engine>/` 下创建引擎参考文档吗？”

在写入任何文件之前等待确认。

3. **创建完整的参考目录**：
   ```
   docs/engine-reference/<engine>/
   ├── VERSION.md              # Version pin + knowledge gap analysis
   ├── breaking-changes.md     # Version-by-version breaking changes
   ├── deprecated-apis.md      # "Don't use X → Use Y" tables
   ├── current-best-practices.md  # New practices since training cutoff
   └── modules/                # Per-subsystem references (create as needed)
   ```

4. **填充每个文件**，使用来自网络搜索的真实数据，遵循
   现有参考文档中确立的格式。每个文件都必须有
   一个“Last verified: [date]”头部。

5. **对于模块文件**：只为发生了重大变更的子系统创建模块。不要创建空白的或内容极少的模块文件。

---
