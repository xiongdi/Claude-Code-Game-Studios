# Claude Code Game Studios -- 游戏工作室智能体架构

通过 49 个协同工作的 Claude Code 子智能体管理独立游戏开发。
每个智能体负责一个特定领域，确保关注点分离与质量。

## 技术栈

- **引擎**：[CHOOSE: Web / Godot 4 / Unity / Unreal Engine 5]
- **语言**：[CHOOSE: TypeScript / GDScript / C# / C++ / Blueprint]
- **版本控制**：Git，采用主干开发模式
- **构建系统**：[SPECIFY after choosing engine]
- **资源管线**：[SPECIFY after choosing engine]

> **注意**：针对 Godot、Unity 和 Unreal 均有引擎专家智能体，并配有
> 专门的子专家。请使用与你的引擎相匹配的那一组。

## 项目结构

@.claude/docs/directory-structure.md

## 引擎版本参考

<!-- ENGINE-REFERENCE-IMPORT: the line under this comment is engine-specific,
     and there is none until an engine is set. /setup-engine, the grow's record
     step and /project-settings (engine.name) write
     @docs/engine-reference/<engine>/VERSION.md here for the chosen engine. Skills
     that need the pinned version read that file on demand either way. -->


## 技术偏好

仓库根目录下的 `project.yaml` 是主要配置存储——引擎、专家、命名、平台、性能、模式。技能通过 `resolve_config` 解析它（参见 `.claude/docs/config-resolution.md`）。

`.claude/docs/technical-preferences.md` 是**旧版回退**，当某个键在 `project.yaml` 中缺失时按需读取。此处不导入它：在 `/setup-engine` 运行之前，它几乎全是 `[TO BE CONFIGURED]` 占位符；运行之后，`project.yaml` 中保存着真实值。

## 协作规则

@.claude/docs/coordination-rules.md

## 协作协议

**由用户驱动的协作，而非自主执行。**
每项任务都遵循：**提问 -> 选项 -> 决策 -> 草稿 -> 批准**

- 智能体在使用 Write/Edit 工具之前必须询问“我可以将其写入 [filepath] 吗？”
  （豁免：`active.md` 追加、智能体记忆、子智能体在其编排技能指定的路径上创建的新文件；参见 `.claude/rules/agent-memory.md`）
- 智能体在请求批准之前必须展示草稿或摘要
- 多文件更改需要针对整个变更集获得明确批准
- 未经用户指示不得提交
- 被跳过或忽略的问题不算回答：不要据此采取任何行动，用纯文本重新提问并等待
- 在此文件所在文件夹之外启动？请先警告：钩子、拒绝规则和先询问模式仅在 Claude Code 从此处启动时加载

完整协议和示例参见 `docs/COLLABORATIVE-DESIGN-PRINCIPLE.md`。

> **首次会话？** 说“make me a game”（`/prototype`），或运行 `/start` 开始
> 引导式入门流程。

## 编码规范

@.claude/docs/coding-standards.md

## 上下文管理

按需阅读 `.claude/docs/context-management.md`——它是参考资料，而非会话上下文。其中有两项约定是承重性的，并在仓库其他地方被按名称引用，因此在此重述以免丢失：

- **`production/session-state/active.md` 是会话检查点。** 文件才是记忆，而非对话。在任何压缩、崩溃或 `/clear` 之后，首先读取它。
- **`.claude/scripts/` 中的辅助脚本只输出观察结果，绝不输出裁决。** 一个打分或评判的脚本最终会与它看不到的模式或覆盖设置相矛盾。（被 `artifact-check.sh` 和 `adr-dep-graph.sh` 引用。）
