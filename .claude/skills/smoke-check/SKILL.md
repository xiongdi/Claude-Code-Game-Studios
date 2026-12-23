---
name: smoke-check
description: "Critical-path smoke gate before QA hand-off — runs the automated suite. A failed check means the build is not QA-ready."
argument-hint: "[sprint | quick | --platform pc|console|mobile|all]"
user-invocable: true
allowed-tools: Read, Glob, Grep, Write, AskUserQuestion, Bash(bash "*/.claude/skills/smoke-check/../../hooks/yaml-helper.sh" resolve_config *), Bash(bash .claude/scripts/project-coherence.sh*), Bash(command -v *), Bash(uname -s), Bash(godot --headless --path . --import), Bash(timeout 900 godot --headless *), Bash(timeout 1800 godot --headless *), Bash(grep -q 'com.unity.test-framework' Packages/manifest.json), Bash(echo present), Bash(echo ABSENT), Bash(bash .claude/scripts/test-run.sh web*), Bash(timeout 900 npm test), Bash(timeout 900 npm run smoke)
model: sonnet
---

!`bash "${CLAUDE_SKILL_DIR}/../../hooks/yaml-helper.sh" resolve_config --keys automation,workflow,qa.level,testing.strict`

# 冒烟检查

此技能是"实现完成"与"准备好移交 QA"之间的关卡。它会运行自动化测试套件、检查测试覆盖缺口、与相关人员批量验证关键路径，并生成 PASS/FAIL 报告。

规则很简单：**未通过冒烟检查的构建不得移交 QA。** 把有问题的构建交给 QA 会浪费他们的时间，也会打击团队士气。

**输出：** `production/qa/smoke-[date].md`

---

每个问题都遵循 `.claude/docs/automation-modes.md`
（协作模式始终询问 · 引导模式仅重大事项询问 · 自主模式记录并继续；
`automation_always_ask` 类别始终提示）。

**`qa.level`**：在 `minimal` 级别下，冒烟检查是**可选的**——如果运行，FAIL 仅为建议性结果，绝不阻止移交；没有游戏测试的项目仅通过其构建、启动和关键路径进行检查（阶段 1 步骤 1）；在 `standard` 级别下，它是阶段转换前的必需项；在 `full` 级别下，每次提交前都必须执行。这位于阶段 6 的 `testing.strict.config` 解析之前（后者仅在冒烟运行构成关卡时才起作用）。它与 `workflow` 是相互独立的维度。

## 解析参数

参数可以组合使用：`/smoke-check sprint --platform console`

**基础模式**（第一个参数，默认：`sprint`）：
- `sprint` — 针对当前冲刺的故事执行完整冒烟检查
- `quick` — 跳过覆盖扫描（阶段 3）和批次 3；用于快速复查

**平台标志**（`--platform`，默认：无）：
- `--platform pc` — 添加 PC 专属检查（键盘、鼠标、窗口模式）
- `--platform console` — 添加主机专属检查（手柄、电视安全区、
  平台认证要求）
- `--platform mobile` — 添加移动端专属检查（触摸、竖屏/横屏、
  电池/发热行为）
- `--platform all` — 添加所有平台变体；输出按平台的判定表

如果提供了 `--platform`，阶段 4 会添加平台专属批次，阶段 5 会在总体判定之外输出按平台的判定表。

---

## 阶段 1：检测测试设置

**立即阅读 `references/1-detect-setup.md` 并遵循它**——本阶段的步骤在该文件中，不在此处。如果对话在本阶段期间被压缩或恢复，请重新阅读该文件。

## 阶段 2：运行自动化测试

**立即阅读 `references/2-run-tests.md` 并遵循它**——本阶段的步骤在该文件中，不在此处。如果对话在本阶段期间被压缩或恢复，请重新阅读该文件。

## 阶段 3：检查测试覆盖

**立即阅读 `references/3-coverage.md` 并遵循它**——本阶段的步骤在该文件中，不在此处。如果对话在本阶段期间被压缩或恢复，请重新阅读该文件。

## 阶段 4：运行手动冒烟检查

**立即阅读 `references/4-manual-checks.md` 并遵循它**——本阶段的步骤在该文件中，不在此处。如果对话在本阶段期间被压缩或恢复，请重新阅读该文件。

## 阶段 5：生成报告

**立即阅读 `references/5-report.md` 并遵循它**——本阶段的步骤在该文件中，不在此处。如果对话在本阶段期间被压缩或恢复，请重新阅读该文件。

## 阶段 6：写入并设关卡

**立即阅读 `references/6-write-gate.md` 并遵循它**——本阶段的步骤在该文件中，不在此处。如果对话在本阶段期间被压缩或恢复，请重新阅读该文件。

## 协作协议

**适用于 `collaborative` 模式（默认）。** 对于 `guided` 和
`autonomous` 模式，请参阅 `.claude/docs/automation-modes.md`——以下规则描述的是协作模式的要求，而非通用行为。

- **绝不将 NOT RUN 视为自动 FAIL**——将其记录为 NOT RUN，并让相关人员手动确认状态。未经确认的 NOT RUN 结果为 **NOT ASSESSED**，而非 FAIL——也不是通过判定。
- **绝不自动修复失败**——报告失败并说明必须解决什么。不要尝试编辑源代码或测试文件。
- **PASS WITH WARNINGS 不阻止 QA 移交**——它会记录建议性缺口，供 `/story-done` 后续跟进。
- **`quick` 参数**跳过阶段 3（覆盖扫描）和阶段 4 批次 3。用于修复特定失败后的快速复查。
- 所有手动冒烟检查验证都使用提问工具进行询问。
- **未经询问绝不写入报告**——阶段 6 在创建任何文件之前需要明确批准。
