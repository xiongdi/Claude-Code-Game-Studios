# /smoke-check — 阶段 6：写入与门禁

> 属于 `/smoke-check` 的一部分。`SKILL.md` 说明了何时读取本文件；它解析出的设置以及其后续标题下的规则在此仍然适用。

## 阶段 6：写入与门禁

**本文件内容：**

- 首先应用 `qa.level`
- 解析门禁执行级别
- 按判定结果处理：FAIL（阻断或建议性）、NOT ASSESSED、PASS WITH WARNINGS、PASS

在对话中呈现完整报告，然后询问：

"我可以将此冒烟检查报告写入 `production/qa/smoke-[date].md` 吗？"

仅在获得批准后写入。

**首先应用 `qa.level`（此前已解析）。** 在 `qa.level: minimal` 时，无论 `testing.strict.config` 如何，FAIL 都是**建议性**的——跳过下面的解析，直接给出建议性 FAIL 的结果（在 minimal 级别下冒烟检查是可选的，且从不阻断交接）。否则：

**解析门禁执行级别。** FAIL 判定要么*阻断* QA 交接，要么*被标记但交接继续进行*，由**本技能顶部已解析配置块中解析出的** `testing.strict` 块决定（该块将 `project.local.yaml` 合并到 `project.yaml` 之上——请读取该块，而不是文件，否则开发者的本地覆盖会被静默忽略）：

1. 从该已解析块中取 `testing.strict.config`。如果其值为 `true`（不区分大小写）→ 阻断；如果为 `false` → 建议性；`unset` → 继续下一步。
2. 否则将 `testing.strict` 作为普通布尔值读取（旧版单值形式）——如果其值为 `true` 或 `false`，则适用。
3. 否则默认为**阻断**——未设置的 `testing.strict.config` 会保持冒烟检查的 FAIL 门禁为阻断。冒烟检查是构建健康门禁，因此其未设置时的默认值是严格的，尽管 `config` 测试类型在其他地方默认为建议性。这一对等的例外记录在 `.claude/skills/story-done/SKILL.md` 和 `.claude/docs/coding-standards.md` 中，它们拥有按故事划分的证据表。

在第 1–2 步中，仅识别 `true` 和 `false`（不区分大小写）。存在但持有任何其他值的键——`maybe`、`1`、`yes` 等——被视为未设置：继续下一步，并向用户呈现该无法识别的值。

写入后，给出门禁判定：

**如果判定为 FAIL 且门禁为阻断：**

"冒烟检查失败。在这些失败解决之前，请勿交接给 QA：

[列出每个失败的自动化测试或冒烟检查，并附一行描述]

修复这些失败并再次运行 `/smoke-check`，以便在交接给 QA 之前重新通过门禁。"

**如果判定为 FAIL 且门禁为建议性**（`testing.strict.config: false`）：

"冒烟检查失败，但 `testing.strict.config` 设置为建议性——QA 交接未被阻断。请在发布前解决这些问题：

[列出每个失败的自动化测试或冒烟检查，并附一行描述]

QA 交接：将 `production/qa/qa-plan-[sprint].md` 分享给 qa-tester agent 以开始手动验证。修复失败后重新运行 `/smoke-check`。"

**如果判定为 NOT ASSESSED：**

"冒烟检查无法确定构建健康状况——它没有失败，它没有运行。请勿基于此结果交接给 QA：

[列出每个无法执行的检查及其原因：套件未确认 NOT RUN、`PlayMode: NOT RUN`、执行了零个测试、未安装运行器、未找到引擎可执行文件、无构建、本会话未启动构建、平台不可用]

[对于每一项，给出使其可运行所需的一件事——例如 '从你的 IDE 或 CI 确认套件结果'、'运行 `/setup-engine`'、'设置 `engine.path`'、'生成构建'、'启动构建并运行检查'。]

一旦上述任何一项得到解决，请重新运行 `/smoke-check`。"

此结果**不受 `testing.strict.config` 管辖**。该设置决定的是*失败*是否阻断交接；它对于从未产生结果的检查无话可说，而将未运行的检查解读为建议性因而没问题，正是此判定存在所要防止的那种替换。说明哪些内容无法检查，让用户自行决定——不要替他们将其解析为通过或 FAIL。

**如果判定为 PASS WITH WARNINGS：**

"冒烟检查通过，但有警告。构建已准备好进行手动 QA。

在对受影响的故事运行 `/story-done` 之前需要解决的建议性事项：
[列出 MISSING 测试证据条目，以及任何运行器警告——例如孤立项计数]

QA 交接：将 `production/qa/qa-plan-[sprint].md` 分享给 qa-tester agent 以开始手动验证。"

**如果判定为 PASS：**

"冒烟检查干净通过。构建已准备好进行手动 QA。

QA 交接：将 `production/qa/qa-plan-[sprint].md` 分享给 qa-tester agent 以开始手动验证。"

---
