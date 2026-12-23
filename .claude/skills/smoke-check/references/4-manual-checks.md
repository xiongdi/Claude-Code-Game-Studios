# /smoke-check — 阶段 4：运行手动冒烟检查

> 属于 `/smoke-check` 的一部分。`SKILL.md` 规定了何时读取本文件；它解析出的设置以及其后续标题下的规则在此处仍然适用。

## 阶段 4：运行手动冒烟检查

**本文件内容：**

- 检查清单来源：在报告中注明
- 批次 1 — 核心稳定性
- 批次 2 — 冲刺变更与回归
- 批次 3 — 数据完整性与性能
- 平台批次：PC、主机、移动端

按以下优先级顺序获取冒烟测试检查清单（并在报告中注明所使用的那一个）：
1. QA 计划的“Smoke Test Scope”部分（如果在阶段 1 中找到了 QA 计划）
2. `production/qa/smoke-tests.md`（如果存在）
3. `tests/smoke/` 目录内容（如果存在）
4. 下方的标准后备清单（仅当以上内容均不存在时使用）

**在报告中单独一行注明所使用的来源**——*“检查清单来源：`production/qa/smoke-tests.md`”*，或*“检查清单来源：标准后备清单——没有 QA 计划范围，没有 `production/qa/smoke-tests.md`，没有 `tests/smoke/`。”* 后备清单确实是后备方案，因此这里不会悄悄跳过任何内容，但如果没有这一行，基于通用清单生成的报告读起来会与基于本项目自身冒烟定义生成的报告一模一样。`/gate-check` 会对照仓库验证冒烟报告中的声明，而如果不知道检查清单的来源，它就无法权衡这些声明。

根据从冲刺或 QA 计划中识别出的实际系统，调整批次 2 和批次 3。用当前冲刺故事中的真实机制名称替换方括号中的占位符。

使用提问工具进行批量验证。最多调用 3 次。

**批次 1 — 核心稳定性（始终运行）：** 一次调用，两个问题——除非有人启动过构建，否则空的失败列表毫无意义。
```
question: "Did you launch the current build this session?"
multiSelect: false
options:
  - "Yes — I launched it and checked the items below"
  - "No — I have not launched the current build this session"

question: "Core stability — select any items that FAILED (leave all unselected if everything passed):"
multiSelect: true
options:
  - "Game does not launch or crashes before reaching the main menu"
  - "New game / session fails to start"
  - "Main menu does not respond to inputs"
  - "Crash or hang observed during basic navigation"
```

对于任何被选中的项目，在生成报告之前请用户简要描述失败情况。

如果构建**未启动**，则批次 1 的检查无法执行：将其记录为 `NOT RUN — build not launched this session`，跳过批次 2 和批次 3 以及任何平台批次（并说明原因——它们需要运行中的构建），并忽略未选中的失败列表。此时结论为 NOT ASSESSED，除非有其他项目 FAILED。

**批次 2 — 冲刺变更与回归（始终运行）：**
```
question: "Sprint changes and regression — select any items that FAILED (leave all unselected if everything passed):"
multiSelect: true
options:
  - "[Primary mechanic this sprint] — FAILED"
  - "[Second notable change this sprint, if any] — FAILED"
  - "Regression in a previous sprint's feature — FAILED"
  - "Other unexpected breakage observed — FAILED"
```

对于任何被选中的项目，在生成报告之前请用户简要描述出了什么问题。

**批次 3 — 数据完整性与性能（除非有 `quick` 参数，否则运行）：**
```
question: "Data integrity and performance — select any items that FAILED or were skipped (leave all unselected if everything passed):"
multiSelect: true
options:
  - "Save / load — FAILED (data loss or corruption observed)"
  - "Save / load — N/A (save system not yet implemented)"
  - "Frame rate drops or hitches observed — FAILED"
  - "Performance not checked this session"
```

对于任何被选中的 FAILED 项目，在生成报告之前请用户描述出了什么问题。

逐字记录每个回答，用于阶段 5 的报告。

**平台批次** *（仅在提供了 `--platform` 参数时运行）*：

**PC 平台**（`--platform pc` 或 `--platform all`）：
```
question: "PC Platform — select any items that FAILED (leave all unselected if everything passed):"
multiSelect: true
options:
  - "Keyboard controls — FAILED (describe issue after)"
  - "Mouse input or cursor visibility — FAILED (describe issue after)"
  - "Windowed / fullscreen mode — FAILED (describe issue after)"
  - "Resolution change — FAILED (describe issue after)"
```

对于任何被选中的项目，在生成报告之前请用户简要描述失败情况。

**主机平台**（`--platform console` 或 `--platform all`）：
```
question: "Console Platform — select any items that FAILED (leave all unselected if everything passed):"
multiSelect: true
options:
  - "Gamepad input — FAILED (describe issue after)"
  - "UI outside TV safe zone / text clipped — FAILED (describe what is clipped after)"
  - "Keyboard/mouse fallback shown to gamepad user — FAILED (describe after)"
  - "Cold start (no prior save) — FAILED (describe issue after)"
```

对于任何被选中的项目，在生成报告之前请用户简要描述失败情况。

**移动平台**（`--platform mobile` 或 `--platform all`）：
```
question: "Mobile Platform — select any items that FAILED (leave all unselected if everything passed):"
multiSelect: true
options:
  - "Touch controls — FAILED (describe issue after)"
  - "Orientation change (portrait ↔ landscape) — FAILED (describe what breaks after)"
  - "Background / foreground transition (home button) — FAILED (describe issue after)"
  - "Performance / thermal throttling on target device — FAILED (describe after)"
```

对于任何被选中的项目，在生成报告之前请用户简要描述失败情况。

---
