---
name: setup-engine
description: "Sets up and pins the engine version: web for a new project unless Godot, Unity or Unreal is named. Use to choose or upgrade it."
argument-hint: "[engine] | [engine version] | refresh | upgrade [old-version] [new-version] | no args for guided selection"
user-invocable: true
allowed-tools: Read, Glob, Grep, Write, Edit, WebSearch, WebFetch, Agent, AskUserQuestion, Bash(bash "*/.claude/skills/setup-engine/../../hooks/yaml-helper.sh" resolve_config *), Bash(godot --version), Bash(godot --headless --path . --import), Bash(command -v godot), Bash(uname -s), Bash(bash .claude/scripts/project-coherence.sh*), Bash(node --version), Bash(npm ci*), Bash(npm run build*), Bash(bash .claude/scripts/web-scaffold.sh*), Bash(bash .claude/scripts/web-detect.sh*), Bash(pnpm install --frozen-lockfile*), Bash(yarn install --frozen-lockfile*), Bash(yarn install --immutable*), Bash(bun install --frozen-lockfile*), Bash(pnpm run build*), Bash(yarn run build*), Bash(bun run build*), Bash(bash .claude/scripts/test-run.sh web*), Bash(bash .claude/scripts/page-shot.sh *)
model: sonnet
---

# 引擎设置

当此技能被调用时：

!`bash "${CLAUDE_SKILL_DIR}/../../hooks/yaml-helper.sh" resolve_config --keys workflow`

**层级感知。** 上面解析出的 `workflow` 层级决定了此技能期望的设计产物，以及它在 §12 中推荐的完成路径：
- **`minimal`** —— 设计产物是单页的 `design/game-brief.md`（此层级没有 GDD、系统分解或逐系统设计）。
  在 minimal 路径中，`/setup-engine` 会*最先*运行，因此此处缺少 brief 是正常的，并非缺口。完成路径是 4 步底线流程。
- **`standard` / `full`** —— 设计产物是 `design/gdd/game-concept.md`，完成路径是完整流水线。

如果该块未渲染（shell 预处理被禁用），则假定为 `minimal`（默认值）。

使用提问工具提问。如果没有提问工具，则列出带编号的选项并结束本轮以等待回答。被跳过或关闭的提问不算回答：请用纯文本再次提问。

## 1. 解析参数

模式：

- **完整指定**：`/setup-engine godot 4.7` —— 已提供引擎和版本
- **仅引擎**：`/setup-engine unity` —— 已提供引擎，版本将被查询
- **Web**：`/setup-engine web` —— 使用 Vite 和 TypeScript 的浏览器游戏，版本为 web 脚手架所固定的版本；或现有的 web 项目（存在 `package.json`），按其现状记录。**现在阅读 `references/web.md` 并遵循它**：
  它替代 Web 的第 3、6、7 和 7.5 节，并给出第 4、5 和 5.5 节要写入的值
- **无参数**：`/setup-engine` —— 引导模式：现有项目保留其引擎；新项目优先提供 web（第 2 节）
- **刷新**：`/setup-engine refresh` —— 更新参考文档（见第 10 节）
- **升级**：`/setup-engine upgrade [old-version] [new-version]` —— 迁移到新的引擎版本（见第 11 节）

---

## 2. 引导模式（无参数）

**现在阅读 `references/2-guided-mode.md` 并遵循它** —— 此阶段的步骤在该文件中，而不在此处。如果对话在此阶段被压缩或恢复，请再次阅读它。

## 3. 查询当前版本

**现在阅读 `references/3-version.md` 并遵循它** —— 此阶段的步骤在该文件中，而不在此处。如果对话在此阶段被压缩或恢复，请再次阅读它。

## 4. 更新 CLAUDE.md 技术栈

**现在阅读 `references/4-claude-md-stack.md` 并遵循它** —— 此阶段的步骤在该文件中，而不在此处。如果对话在此阶段被压缩或恢复，请再次阅读它。

## 5. 填充技术偏好

**现在阅读 `references/5-technical-preferences.md` 并遵循它** —— 此阶段的步骤在该文件中，而不在此处。如果对话在此阶段被压缩或恢复，请再次阅读它。

## 5.5 填充 `project.yaml`（主配置存储）

**现在阅读 `references/5.5-project-yaml.md` 并遵循它** —— 此阶段的步骤在该文件中，而不在此处。如果对话在此阶段被压缩或恢复，请再次阅读它。

## 6. 确定知识缺口

**现在阅读 `references/6-knowledge-gap.md` 并遵循它** —— 此阶段的步骤在该文件中，而不在此处。如果对话在此阶段被压缩或恢复，请再次阅读它。

## 7. 填充引擎参考文档

**现在阅读 `references/7-reference-docs.md` 并遵循它** —— 此阶段的步骤在该文件中，而不在此处。如果对话在此阶段被压缩或恢复，请再次阅读它。

## 7.5 搭建引擎项目脚手架

**现在阅读 `references/7.5-scaffold.md` 并遵循它** —— 此阶段的步骤在该文件中，而不在此处。如果对话在此阶段被压缩或恢复，请再次阅读它。

## 8. 验证 CLAUDE.md 导入

**现在阅读 `references/8-verify.md` 并遵循它** —— 此阶段的步骤在该文件中，而不在此处。如果对话在此阶段被压缩或恢复，请再次阅读它。

## 9. 更新代理指令

在 Web 上没有引擎专家代理：跳过本节并说明这一点
（`references/web.md`，W7）。

在进行任何编辑之前询问："我可以向引擎专家代理文件添加一个版本感知（Version Awareness）章节吗？"

对于所选引擎的专家代理，验证它们是否具有"Version Awareness"章节。如果没有，则按照现有 Godot 专家代理中的模式添加一个。

该章节应指示代理：
1. 阅读 `docs/engine-reference/<engine>/VERSION.md`
2. 在建议代码之前检查已弃用的 API
3. 检查相关版本过渡中的破坏性变更
4. 搜索网络以验证不确定的 API

---

## 10. 刷新子命令

如果以 `/setup-engine refresh` 调用：

1. 阅读现有的 `docs/engine-reference/<engine>/VERSION.md` 以获取
   当前引擎和版本
2. 搜索网络以查找：
   - 自上次验证以来的新引擎发布
   - 更新的迁移指南
   - 新弃用的 API
3. 用新发现更新所有参考文档
4. 更新所有已修改文件上的"Last verified"日期
5. 报告变更内容

---

## 11. 升级子命令

**现在阅读 `references/11-upgrade.md` 并遵循它** —— 此阶段的步骤在该文件中，而不在此处。如果对话在此阶段被压缩或恢复，请再次阅读它。

## 12. 输出摘要

**现在阅读 `references/12-output-summary.md` 并遵循它** —— 此阶段的步骤在该文件中，而不在此处。如果对话在此阶段被压缩或恢复，请再次阅读它。

## 护栏

- 检查引擎版本（网络搜索或用户所述）：猜测的固定版本会破坏 API
- `project.yaml` 是主配置存储。始终将引擎配置双重写入
  `project.yaml`（主）和 `technical-preferences.md`（旧版镜像）两者。
  如果两者出现分歧，以 `project.yaml` 为准。
- 在覆盖参考文档之前询问（它们包含已核实的笔记）；追加或更新
- 如果已存在针对不同引擎的参考文档，在替换前询问
- 在编辑 CLAUDE.md 之前，始终向用户展示你将要更改的内容
- 如果网络搜索返回模糊结果，向用户展示并让他们决定
- 当用户选择 **GDScript** 时：从 `references/godot-language-config.md` 中的 **A1** 原样复制 GDScript CLAUDE.md 模板。不要在 Language 字段中添加"C++ via GDExtension"。GDScript 项目可以使用 GDExtension，但它不是项目的主要语言。路由表中的 `godot-gdextension-specialist` 在需要原生扩展时可用 —— 这并不使 C++ 成为项目语言。

---

## 附录 A —— Godot 语言配置

已从此文件移出，以便在非 Godot 运行时零成本。

**当所选引擎为 Godot 时，阅读**
`references/godot-language-config.md`
并使用所选语言对应的小节：

- **A1** —— CLAUDE.md 技术栈模板（GDScript / C# / Both）
- **A2** —— 命名约定
- **A3** —— 引擎专家路由和文件扩展名表

**加载纪律。** 对于 Godot 以外的任何引擎，**绝不加载它** —— 第 4、5 或 5.5 节中没有任何内容需要它，而读取它反而会消耗拆分本意要节省的 token。在 Godot 上，首次到达第 4 节时阅读一次，并在第 5 和 5.5 节继续使用；不要在每个引用处重新阅读。
