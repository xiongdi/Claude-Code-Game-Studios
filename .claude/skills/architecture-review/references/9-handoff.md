# /architecture-review — 阶段 9：交接

> 属于 `/architecture-review` 的一部分。`SKILL.md` 说明了何时阅读本文件；它所解析的设置
> 以及其后续标题下的规则在此仍然适用。

## 阶段 9：交接

在完成评审并写入已批准的文件后，呈现以下内容：

1. **立即行动**：列出要创建的排名前 3 的 ADR（影响最大的缺口优先，
   基础层先于功能层）
2. **门禁前检查清单**：通过 Glob 检查以下内容是否存在，并将每项标记为 ✅ 或 ❌：
   - 引擎的测试根目录 — `tests/unit/` 和 `tests/integration/`（Godot、Web）、`Assets/Tests/EditMode/` 和 `Assets/Tests/PlayMode/`（Unity）、`Source/<Module>/Private/Tests/`（Unreal）— 若为 ❌：运行 `/test-setup`
   - `.github/workflows/tests.yml` — 若为 ❌：运行 `/test-setup`
   - `design/accessibility-requirements.md` — 若为 ❌：运行 `/ux-design`
   - `design/ux/interaction-patterns.md` — 若为 ❌：运行 `/ux-design`
   将 ❌ 项作为门禁检查前的必需步骤呈现。若任何一项为 ❌，不要将 `/gate-check`
   作为选项提供 — 而是提供要运行的缺失技能。
3. **重新运行触发条件**：“每写入一个新的 ADR 后重新运行 `/architecture-review`
   以验证覆盖率有所提升”

然后以根据门禁前检查清单状态定制的 `AskUserQuestion` 结束：
- 如果仍有 ADR 缺口或任何门禁前项为 ❌：
  - “架构评审已完成。您接下来想做什么？”
    - [A] 编写缺失的 ADR — 打开一个新会话并运行 `/architecture-decision [system]`
    - [B] 运行 `/test-setup` — 门禁检查前必需（仅在测试基础设施为 ❌ 时显示）
    - [C] 运行 `/ux-design` — 门禁检查前必需（仅在 UX/无障碍文件为 ❌ 时显示）
    - [D] 本次会话到此为止
- 如果所有门禁前检查清单项均为 ✅ 且没有阻塞性的 ADR 缺口：
  - “架构评审已完成。所有门禁前项均已确认。您接下来想做什么？”
    - [A] 运行 `/gate-check pre-production`
    - [B] 编写缺失的 ADR — 打开一个新会话并运行 `/architecture-decision [system]`
    - [C] 本次会话到此为止

---
