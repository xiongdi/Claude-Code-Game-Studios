# /test-setup — 阶段 2：展示计划

> 属于 `/test-setup` 的一部分。`SKILL.md` 说明了何时读取本文件；它所解析的设置以及其后续标题下的规则在此处仍然适用。

## 阶段 2：展示计划

根据检测到的引擎和现有状态，展示一份计划：

```
## Test Setup Plan — [Engine]

I will create the following (skipping any that already exist):

tests/
  unit/           — Isolated unit tests for formulas, state, and logic   (Godot, Web)
  integration/    — Cross-system tests and save/load round-trips         (Godot, Web)
  smoke/          — Critical path test list (15-minute manual gate)
  README.md       — Test framework documentation

[Web: unit/ holds Vitest tests and integration/ Playwright tests; the helper
 test-scaffold.sh web makes the files and adds playwright.config.ts]

[Unity/Unreal: unit and integration tests go under the engine's test root
 instead — Unity Assets/Tests/EditMode|PlayMode/, Unreal
 Source/<Module>/Private/Tests/ — because neither compiles code in tests/]

production/qa/
  evidence/       — Screenshot and manual test sign-off records

[Engine-specific files — see per-engine details below]

.github/workflows/tests.yml  — CI: run tests on every push to main

Estimated time: ~5 minutes to create all files.
```

询问：“我可以创建这些文件吗？我不会覆盖这些路径下已存在的任何测试文件。”

**在 `collaborative` 和 `guided` 模式下** — 未经批准不得继续。这些是**新**文件，而 `automation-modes.md:81` 在 `guided` 模式下同样对新文件写入设有门控，因此两种模式下的答案相同。**在 `autonomous` 模式下** — 直接创建并记录该决策；不要阻塞。

---
