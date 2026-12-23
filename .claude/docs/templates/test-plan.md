# QA 计划：[Sprint/Feature Name]

**日期**：[date]
**生成者**：/qa-plan
**范围**：[N stories across [N systems]]
**引擎**：[engine name — `engine.name` from project.yaml if present and non-empty, else the Engine field from .claude/docs/technical-preferences.md, else "Not configured"]
**Sprint 文件**：[path to sprint plan if applicable]

---

## 测试摘要

| 故事 | 类型 | 需要自动化测试 | 需要手动验证 |
|-------|------|------------------------|------------------------------|
| [story title] | Logic | 单元测试 — `tests/unit/[system]/` | 无 |
| [story title] | Integration | 集成测试 — `tests/integration/[system]/` | 冒烟检查 |
| [story title] | Visual/Feel | 无（不可自动化） | 截图 + 负责人签核 |
| [story title] | UI | 无（由其截图验证） | 保留每个涉及界面的截图 |
| [story title] | Config/Data | 数据验证测试 | 抽查游戏内数值 |

**总计**：[N] Logic、[N] Integration、[N] Visual/Feel、[N] UI、[N] Config/Data

---

## 需要的自动化测试

*（在 `qa.level: minimal` 时，省略整个此部分并将测试摘要的“需要自动化测试”列留空——该级别不要求自动化测试；仅列出手动/冒烟验证。）*

### [Story Title] — [Type]
**测试文件路径**：`tests/[unit|integration]/[system]/[story-slug]_test.[ext]`
**测试内容**：
- [Specific formula or rule from the GDD Formulas section]
- [Each named state transition or decision branch]
- [Each side effect that should or should not occur]

**需要覆盖的边界情况**：
- 零/最小输入值（例如 0 伤害、空库存）
- 最大/边界输入值（例如最高等级、属性上限）
- 无效或空输入（例如缺少目标、已死亡实体）
- [Any edge case explicitly called out in the GDD Edge Cases section]

**预计测试数量**：约 [N] 个单元测试

[如果未找到此故事对应的 GDD 公式引用，请注明：]
*在引用的 GDD 中未找到公式——测试用例必须直接根据验收标准推导。编写测试前请先查看 GDD 的公式部分。*

---

## 手动 QA 检查清单

### [Story Title] — [Type]
**验证方式**：[Screenshot + designer sign-off | Playtest session |
Manual step-through | Comparison against reference footage]
**必须签核者**：[designer / lead-programmer / qa-lead / art-director]
**需要采集的证据**：[screenshot of X | video clip of Y | written playtest
notes | side-by-side comparison]

检查清单：
- [ ] [Specific observable condition — concrete and falsifiable]
- [ ] [Another condition]
- [ ] [Every acceptance criterion translated into a manual check item]

*如果任何标准使用了主观表述（“感觉”、“看起来”、“似乎”），必须补充具体的基准或试玩协议说明。*

---

## 冒烟测试范围

本次 Sprint 在任何 QA 交接前需要验证的关键路径：

1. 游戏启动至主菜单且不崩溃
2. 可以开始新游戏 / 新会话
3. [Primary mechanic introduced or changed this sprint]
4. [Any system with a regression risk from this sprint's changes]
5. 保存 / 加载循环完成且无数据丢失（如果存在存档系统）
6. 在目标硬件上性能处于预算范围内（无新的帧率尖峰）

*冒烟测试由开发者通过 `/smoke-check` 验证。运行该技能时请参考此列表。*

---

## 试玩要求

| 故事 | 试玩目标 | 最少场次 | 目标玩家类型 |
|-------|--------------|--------------|-------------------|
| [story] | [What question must the session answer?] | [N] | [new player / experienced] |

**签核要求**：试玩记录必须使用 `/playtest-report` 写入
`production/qa/playtests/`（以故事命名），并由
[designer / qa-lead] 审核后，该故事才能标记为 COMPLETE。

如果没有任何故事需要试玩验证：*本次 Sprint 不需要试玩场次。*

---

## 完成定义 — 本次 Sprint

当以下所有条件均为真时，故事才算 DONE（在 `qa.level: minimal` 时，去掉下方的测试文件和冒烟行——该级别豁免测试；截图和签核行在所有级别都保留，因为外观不可豁免）：

- [ ] 所有验收标准均已验证——通过自动化测试结果或记录在案的手动证据（截图、视频或带签核的试玩记录）
- [ ] 所有 Logic 和 Integration 故事的测试文件存在于指定路径 *(qa.level standard/full)*
- [ ] 所有 Visual/Feel 和 UI 故事在 `production/qa/evidence/` 中保留每个涉及界面的截图 *(every qa.level)*
- [ ] 所有 Visual/Feel 故事在 `production/qa/evidence/[story-slug]-evidence.md` 中有已签核的证据文档 *(every qa.level)*
- [ ] 冒烟检查通过（在 QA 交接前运行 `/smoke-check sprint`） *(qa.level standard/full)*
- [ ] 未引入回归
- [ ] 代码已审查（通过 `/code-review` 或记录在案的同行评审）
- [ ] 故事文件已更新为 `Status: Complete`（通过 `/story-done`）

**关闭前需要试玩签核的故事**：[list, or "None"]

---

*结果和签核记录在由 `/team-qa` 生成的 QA 签核报告中——而非此计划文件中。*
