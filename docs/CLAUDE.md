# 文档目录

在本目录中编写或编辑文件时，请遵循以下标准。

## 架构决策记录（`docs/architecture/`）

使用 ADR 模板：`.claude/docs/templates/architecture-decision-record.md`

**必需章节：** 标题、状态、背景、决策、后果、ADR 依赖关系、引擎兼容性、所满足的 GDD 需求

**状态生命周期：** `Proposed` → `Accepted` → `Superseded`
- 切勿跳过 `Accepted` —— 引用 `Proposed` 状态 ADR 的故事会被自动阻塞
- 使用 `/architecture-decision` 通过引导流程创建 ADR

**TR 注册表：** `docs/architecture/tr-registry.yaml`
- 稳定的需求 ID（例如 `TR-movement-001`），用于将 GDD 需求与故事关联起来
- 切勿对现有 ID 重新编号 —— 只能追加新 ID
- 由 `/architecture-review` 第 8 阶段更新

**控制清单：** `docs/architecture/control-manifest.md`
- 扁平化的程序员规则表：按层列出 必需 / 禁止 / 护栏
- 头部带有日期戳的 `Manifest Version:`
- 故事会嵌入此版本；`/story-done` 会检查其是否过期

**验证：** 完成一组 ADR 后运行 `/architecture-review`。

## 引擎参考（`docs/engine-reference/`）

版本固定的引擎 API 快照。**在使用任何引擎 API 之前，务必先在此处检查** —— LLM 的训练数据早于所固定的引擎版本。

当前引擎：参见 `docs/engine-reference/<engine>/VERSION.md`（`<engine>` 为 `godot`、`unity`、`unreal` 或 `web`，与 `project.yaml` 中的 `engine.name` 相匹配）
