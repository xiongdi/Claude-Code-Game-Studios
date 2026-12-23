---
name: test-setup
description: "Sets up the test framework and CI: tests/ directory, engine runner, GitHub Actions workflow. Use once, before the first sprint."
argument-hint: "[force]"
user-invocable: true
allowed-tools: Read, Glob, Grep, Write, Bash(grep -q 'com.unity.test-framework' Packages/manifest.json), Bash(bash .claude/scripts/test-scaffold.sh web*), Bash(bash "*/.claude/skills/test-setup/../../hooks/yaml-helper.sh" resolve_config *)
model: sonnet
---

!`bash "${CLAUDE_SKILL_DIR}/../../hooks/yaml-helper.sh" resolve_config --keys automation,workflow,qa.level`

**自动化模式**：解析 `modes.automation`（`project.local.yaml` →
`project.yaml` → 默认 `collaborative`）。每个问题和
每次文件写入都遵循 `.claude/docs/automation-modes.md`
（collaborative 总是询问 · guided 仅重大事项询问 · autonomous 记录并继续；
`automation_always_ask` 类别始终提示）。

# 测试设置

此技能为项目搭建自动化测试基础设施。
它会检测已配置的引擎、生成相应的测试运行器
配置、创建标准目录结构，并接入 CI/CD，
使测试在每次推送时运行。

请在技术设置阶段、任何实现开始之前运行一次。
在冲刺开始时安装测试框架需要 30 分钟。
在第四个冲刺时安装测试框架需要 3 个冲刺。

**输出：** `tests/` 目录结构 + `.github/workflows/tests.yml`

---

## 阶段 1：检测引擎和现有状态

**立即阅读 `references/1-detect.md` 并遵循它** —— 此阶段的步骤在该文件中，而不在此处。如果对话在此阶段被压缩或恢复，请再次阅读它。

## 阶段 2：展示计划

**立即阅读 `references/2-plan.md` 并遵循它** —— 此阶段的步骤在该文件中，而不在此处。如果对话在此阶段被压缩或恢复，请再次阅读它。

## 阶段 3：创建目录结构

**立即阅读 `references/3-directories.md` 并遵循它** —— 此阶段的步骤在该文件中，而不在此处。如果对话在此阶段被压缩或恢复，请再次阅读它。

## 阶段 4：创建 CI/CD 工作流

**立即阅读 `references/4-ci.md` 并遵循它** —— 此阶段的步骤在该文件中，而不在此处。如果对话在此阶段被压缩或恢复，请再次阅读它。

## 阶段 5：创建冒烟测试种子

**立即阅读 `references/5-smoke-seed.md` 并遵循它** —— 此阶段的步骤在该文件中，而不在此处。如果对话在此阶段被压缩或恢复，请再次阅读它。

## 阶段 6：设置后总结

**立即阅读 `references/6-summary.md` 并遵循它** —— 此阶段的步骤在该文件中，而不在此处。如果对话在此阶段被压缩或恢复，请再次阅读它。

## 协作协议

- **绝不覆盖现有测试文件** —— 只创建缺失的文件。
  如果测试运行器文件已存在，请保持原样。
- **创建文件前始终询问** —— 阶段 2 需要明确批准。
- **引擎检测不可协商** —— 如果引擎未配置，
  请停止并重定向到 `/setup-engine`。不要猜测。
- **`force` 标志跳过“已存在”的提前退出，但绝不覆盖。**
  它的意思是“即使目录已存在，也创建任何缺失的文件。”
- 对于 Unity CI，请注意必须手动配置 `UNITY_LICENSE` 密钥。
  不要尝试自动化许可证管理。
