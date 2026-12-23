# /setup-engine — 第 12 节：输出摘要

> 属于 `/setup-engine` 的一部分。`SKILL.md` 指明了何时读取本文件；它所解析的设置以及其后续标题下的规则在此仍然适用。

## 12. 输出摘要

设置完成后，输出：

```
Engine Setup Complete
=====================
Engine:          [name] [version]
Language:        [GDScript | C# | GDScript + C# | C# | C++ + Blueprint | Blueprint + C++ | TypeScript]
Knowledge Risk:  [LOW/MEDIUM/HIGH]
Reference Docs:  [created/skipped]
CLAUDE.md:       [updated]
Tech Prefs:      [created/updated]
project.yaml:    [created/updated]
Agent Config:    [verified]

Next Steps:
1. Review docs/engine-reference/<engine>/VERSION.md
```

然后打印**一份**后续步骤列表：主路径，适用于所有层级，按 `/next-step` 的顺序排列（制作游戏、游玩后修改、扩展它）。依据 `/next-step` 的测试来选择：是否已有游戏（`prototypes/*/index.html`，或代码根目录中有 10 个或更多源文件）？

**尚无游戏：**
```
2. Make a game: run /prototype and say the game in one line. On Web it is
   playable; on an engine it is a quick test build.
3. Play it, then ask for changes in plain words ("make the jump higher").
4. Not sure what comes next? /next-step names the one next step.
```

**已有游戏：**
```
2. Play it, then ask for changes in plain words ("make the jump higher").
3. When it is worth keeping, /next-step names the one next step to grow it.
```

在 `standard` 或 `full` 层级下，在列表下方添加这一行：
```
Studio mode (design documents first): /brainstorm, then /map-systems and
/design-system, then /sprint-plan new.
```

---

结论：**COMPLETE** — 引擎已配置，参考文档已填充。
