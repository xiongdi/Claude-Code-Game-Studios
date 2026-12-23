# /setup-engine — 第 8 节与第 8.5 节：验证与回读

> 属于 `/setup-engine` 的一部分。`SKILL.md` 指明了何时阅读本文件；它解析出的设置以及其后续标题下的规则在此仍然适用。

## 8. 验证 CLAUDE.md 导入

**此导入已在第 4 节中写入——不要再次编辑它，也不要再次询问。** 第 4 节将其作为同一次 CLAUDE.md 写入的一部分进行设置，并锚定到 `ENGINE-REFERENCE-IMPORT` 标记。此步骤仅确认结果。

读取 `CLAUDE.md`，确认该标记下方的一行内容为：

```markdown
@docs/engine-reference/<engine>/VERSION.md
```

其中 `<engine>` 是刚刚配置的引擎。如果没有这样一行，或者它仍指向其他引擎，说明第 4 节未完成——请返回并完成它，而不是在此处修补该行。

> **为什么这是一项检查而不是第二次写入。** 在此处重复该编辑并附带其自身的批准提示，会就同一处更改向用户询问两次，而第二次询问针对的是已经完成的工作。请通过其标记定位该行，绝不要通过 `## Engine Version Reference` 标题定位——标记的存在正是为了在标题移动或被改写时仍能找到该行。

---

## 8.5 回读你刚刚写入的内容

第 5.5.1 节的渲染/物理表格警告了此处最常犯的两个错误，而**同时**犯下这两个错误仍然很容易，例如为一个 2D 浏览器游戏写入 `Forward+` 和 `Jolt`。第 3 节的 `Installed at pin time` 行同样容易被悄悄遗漏，因为缺失的行不会留下任何痕迹。通过在写入后验证文件来同时捕获这两类问题：

```bash
bash .claude/scripts/project-coherence.sh
```

它将 `project.yaml` 与 `docs/engine-reference/<engine>/VERSION.md`、`project.godot` 以及 PATH 上实际存在的引擎二进制文件进行比对，并检查 `commands.build` 和 `commands.test` 所指定的文件是否存在。

**向用户报告每一条 `[DIFFERS]` 行，并在完成前解决它。** 每一条都意味着本技能刚刚写入的两个文件彼此不一致，或者描述了并不存在的东西。

在新 Godot 项目中有一条是预期内的：`commands.test` 指定了 `addons/gdUnit4/` 下的 gdUnit4 运行器，而该运行器由 `/test-setup` 稍后安装。请将该行作为预期情况报告，指明 `/test-setup` 是清除它的步骤，并且绝不要为了让它消失而编辑 `commands.test`。其他所有 `[DIFFERS]` 行都在此处解决。

**`[NOT CHECKED]` 不是通过。** 每一条这样的行都指明了无法进行比对的原因——缺少二进制文件、缺少 `project.godot`。请说明哪些情况适用。未能运行的比对并未确立一致性。

按照 CLAUDE.md 中的约定，该脚本只输出观察结果，从不给出结论。判断由你和用户作出。

---
