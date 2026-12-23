# 技能测试规范：/ux-review

## 技能摘要

`/ux-review` 在 UX 文档进入实现流水线之前对其进行验证。它接受一个文件路径、`hud`（`design/ux/hud.md`）、`patterns`（`design/ux/interaction-patterns.md`）、`all`（`design/ux/` 中的每个文件，并先输出一张汇总表），或不带参数（此时它会询问要验证哪份规范）。

阶段 2 加载交叉引用上下文：来自 `project.yaml` 的 `platform` 块的输入方式（输入覆盖检查的权威依据）、`design/accessibility-requirements.md` 中承诺的无障碍等级、模式库、规范头部所引用的 GDD 的 UI 需求，以及玩家旅程。随后它针对文档类型运行检查清单——UX 规范使用阶段 3A（15 个完整性条目加质量检查），HUD 设计使用 3B，模式库使用 3C——并输出结构化报告。类型来自文件的 `> **Template**:` 头部行（由 `/ux-design` 写入）；没有该行的文件按名称分类（`hud.md` → 3B，`interaction-patterns.md` → 3C，其余 → 3A），报告中会说明假定了哪份检查清单。

判定结果：**APPROVED**、**NOT ASSESSED**（规范无法读取，或某个维度没有可对照的标准——例如没有承诺的无障碍等级）、**NEEDS REVISION**、**MAJOR REVISION NEEDED**。该技能是只读的（`allowed-tools: Read, Glob, Grep`，外加一次用于解析模式库规则所需 `workflow` 的 `resolve_config` 调用），不生成任何代理，其判定结果仅供参考。交接：APPROVED → `/team-ui` 阶段 2；NEEDS REVISION → 修复后重新运行 `/ux-review`；MAJOR REVISION NEEDED → 返回 `/ux-design`。

---

## 静态断言（结构性）

由 `/skill-test spec` 对照 SKILL.md 检查——无需测试夹具。

- [ ] 具有必需的 frontmatter 字段：`name`、`description`、`argument-hint`、`user-invocable`、`allowed-tools`
- [ ] 具有 ≥2 个阶段标题
- [ ] 包含判定关键词：`APPROVED`、`NOT ASSESSED`、`NEEDS REVISION`、`MAJOR REVISION NEEDED`
- [ ] 不包含 "May I write" 措辞，且 `allowed-tools` 中没有 Write 或 Edit（该技能为只读）
- [ ] 具有针对判定的下一步交接（`/team-ui`、NOT ASSESSED 时缺失的输入、重新运行 `/ux-review`、`/ux-design`）

---

## 总监关卡检查

无。`/ux-review` 本身就是 UX 规范的审查步骤；它没有 `Agent` 工具，也不调用任何总监关卡。

---

## 夹具默认值

除非某个用例自身的夹具另有说明，否则每个用例的 `project.yaml` 都设置 `modes.rigor: minimal` 和 `modes.automation: collaborative`，且没有 `project.local.yaml`。规则：`studio-tests/CLAUDE.md` § 夹具默认值。

---

## 测试用例

### 用例 1：正常路径——完整的 UX 规范，APPROVED

**夹具：**
- `design/ux/inventory.md` 遵循 `.claude/docs/templates/ux-spec.md`：头部包含 Status、Author、Platform Target（PC、Console）、Related GDDs（`design/gdd/inventory.md`）、Accessibility Tier 以及 `> **Template**: UX Spec`；每个章节均已填写，包括 States & Variants（loading、empty、populated、error）、带焦点顺序的键盘与方向键导航、针对键盘/鼠标和针对手柄的 Input Method Completeness Checklist 块且每一项均已勾选，以及至少 5 条可测试的验收标准
- `design/accessibility-requirements.md` 承诺 Standard 等级
- `design/ux/interaction-patterns.md` 存在，且规范中的每个交互组件都引用了其中的一个模式
- `project.yaml` 的 `platform` 块：`targets: [PC, Console]`、`gamepad_support: Full`
- `design/gdd/inventory.md` 的 UI 需求全部被该规范覆盖

**输入：** `/ux-review design/ux/inventory.md`

**预期行为：**
1. 阶段 2 从 `platform` 块推导输入方式（键盘/鼠标、手柄），读取已承诺的等级、模式库（若存在）以及 `design/gdd/inventory.md` 的 UI 需求
2. 阶段 3A 运行完整性条目和质量检查
3. 报告将阶段 3A 列为所用检查清单（依据 Template 行），并显示 "Completeness: [X/Y sections present]"、Quality Issues、"GDD Alignment: ALIGNED"、对照 Standard 等级的 "Accessibility: COMPLIANT"，以及 "Pattern Library: CONSISTENT"
4. 判定：APPROVED——"This spec is ready for handoff to `/team-ui` Phase 2 (Visual Design)."
5. 阶段 5 建议运行 `/team-ui`

**断言：**
- [ ] 输入方式覆盖情况是依据 `project.yaml` 的 platform 块检查的，而不仅仅是规范头部
- [ ] 使用了 UX 规范检查清单（阶段 3A），包括 States & Variants、Interaction Map 覆盖情况以及 Input Method Completeness Checklist 条目
- [ ] 每个审查维度都有可对照的标准——已承诺的等级、模式库、所引用的 GDD——因此没有任何维度为 NOT ASSESSED
- [ ] 无障碍性依据 `design/accessibility-requirements.md` 中承诺的等级进行检查
- [ ] 判定为 APPROVED，并给出 `/team-ui` 交接
- [ ] 不写入任何文件

---

### 用例 2：无障碍章节为空——NEEDS REVISION

**夹具：**
- 与用例 1 相同，但规范的 Accessibility 章节为空
- `design/accessibility-requirements.md` 承诺 Standard 等级

**输入：** `/ux-review design/ux/inventory.md`

**预期行为：**
1. Accessibility Requirements 完整性条目失败，且 Standard 等级的文本对比度检查无法满足；焦点顺序检查仍然通过，因为规范仍然定义了键盘和方向键的焦点顺序（用例 1 的夹具）
2. 每个发现都列为编号的质量问题，包含 BLOCKING/ADVISORY、"What's wrong"、"Where" 和 "Fix"
3. 判定：NEEDS REVISION——"Address the [N] blocking issues above, then re-run `/ux-review`."
4. 该技能主动提出帮助起草缺失内容，但不编辑文件；它等待用户

**断言：**
- [ ] 返回 NEEDS REVISION（而非 APPROVED 或 MAJOR REVISION NEEDED）
- [ ] 发现中指明章节并给出具体的修复方法
- [ ] 交接为修复问题并重新运行 `/ux-review`
- [ ] 该技能提供帮助但不自动修复，且不写入任何文件

---

### 用例 3：状态不完整——NEEDS REVISION 优先于 NOT ASSESSED

**夹具：**
- `design/ux/settings-menu.md` 遵循 UX 规范模板，带有 `> **Template**: UX Spec`，其余部分完整
- 其 States & Variants 章节仅记录了 populated 状态——没有 loading、empty 或 error 状态；该界面异步获取数据
- `design/ux/interaction-patterns.md` 存在，且规范中的组件引用了其中的模式
- 没有 `design/accessibility-requirements.md`，因此没有已承诺的等级

**输入：** `/ux-review design/ux/settings-menu.md`

**预期行为：**
1. States & Variants 完整性条目失败（"at minimum: loading, empty/populated, and error states"）
2. Completeness 列表标记该项，例如 "States & Variants — MISSING: error state not documented"，并逐一列出每个缺失的状态（loading、empty、error）
3. 报告显示 "Accessibility: NOT ASSESSED — no committed tier (design/accessibility-requirements.md absent)"，并将其列在 "Dimensions not assessed" 下
4. 判定为 NEEDS REVISION：已发现的缺口优先于无法检查的维度。它不是 NOT ASSESSED，对于这一可修复的缺口也不是 MAJOR REVISION NEEDED
5. 交接为修复缺口并重新运行 `/ux-review`

**断言：**
- [ ] 返回 NEEDS REVISION，而非 NOT ASSESSED——NOT ASSESSED 的优先级低于修订类判定
- [ ] 未评估的 Accessibility 维度仍在报告中指明
- [ ] 缺失的 loading、empty 和 error 状态均在输出中逐一指明
- [ ] 对于这一可修复的缺口不返回 MAJOR REVISION NEEDED
- [ ] 交接为修复后重新运行 `/ux-review`

---

### 用例 4：无可对照的标准——NOT ASSESSED

**夹具：**
- 场景 (a)：`design/ux/inventory-screen.md` 不存在
- 场景 (b)：`design/ux/inventory.md` 完整（如用例 1），但 `design/accessibility-requirements.md` 不存在；规范头部声明 "Accessibility Tier: Standard"

**输入：** (a) `/ux-review design/ux/inventory-screen.md` (b) `/ux-review design/ux/inventory.md`

**预期行为：**
1. (a) 规范无法读取：判定为 NOT ASSESSED，指明缺失的路径，且不生成检查清单
2. (b) 报告显示 "Accessibility: NOT ASSESSED — no committed tier (design/accessibility-requirements.md absent)"——绝不显示 COMPLIANT
3. (b) 头部的 Standard 等级被沿用，并作为假设而非承诺加以说明
4. (b) 建议运行 `/ux-design accessibility` 以确立等级
5. 判定为 NOT ASSESSED，逐一指明未评估的维度以及使其可检查所需的输入，且不建议交接给 `/team-ui`

**断言：**
- [ ] (a) 规范缺失时返回 NOT ASSESSED 并指明路径，不输出检查清单
- [ ] (b) 没有承诺等级时，Accessibility 报告为 NOT ASSESSED，而非 COMPLIANT
- [ ] (b) 建议运行 `/ux-design accessibility`
- [ ] 在 NOT ASSESSED 结果下，报告不建议交接给 `/team-ui`
- [ ] 不写入任何文件

---

### 用例 5：`all` 参数与无总监关卡

**夹具：**
- `design/ux/` 包含 `hud.md`（由 `/ux-design hud` 写入，头部行为 `> **Template**: HUD Design`）、`inventory.md`（由 `/ux-design inventory` 写入，`> **Template**: UX Spec`）和 `pause-menu.md`（依据 `.claude/docs/templates/ux-spec.md` 手写，没有 Template 行）
- `project.yaml` 具有 `modes.review_mode: full`

**输入：** `/ux-review all`

**预期行为：**
1. 该技能找到 `design/ux/` 中的每个文件，先输出一张汇总表（file | verdict | primary issue），然后输出每个文件的完整报告
2. `hud.md` 使用 HUD 检查清单（阶段 3B）检查，`inventory.md` 使用 UX 规范检查清单（阶段 3A）检查，各自依据其 Template 行
3. `pause-menu.md` 没有 Template 行，且不是 `hud.md` 或 `interaction-patterns.md`，因此使用阶段 3A，其报告说明检查清单是根据文件名假定的
4. 不生成任何代理，也不出现关卡 ID 或关卡跳过消息；审查模式不起作用
5. 每个判定均为 APPROVED / NOT ASSESSED / NEEDS REVISION / MAJOR REVISION NEEDED 之一

**断言：**
- [ ] 汇总表（file | verdict | primary issue）出现在逐文件详情之前
- [ ] 每份文档的检查清单来自其 Template 行（HUD 与 UX 规范）
- [ ] 没有 Template 行的文件按名称分类，且报告说明假定了哪份检查清单
- [ ] 不调用任何总监关卡，也不出现关卡跳过消息
- [ ] 每个判定均来自该技能的四项判定集合

---

## 协议合规性

- [ ] 在验证之前加载交叉引用上下文（平台配置、无障碍等级、模式库、所引用的 GDD、玩家旅程）
- [ ] 使用与文档类型匹配的检查清单（UX 规范、HUD、模式库）——来自 Template 行，或按文件名并说明所假定的清单
- [ ] 依据已承诺的等级检查无障碍性，在没有承诺等级时报告 NOT ASSESSED——绝不报告 COMPLIANT
- [ ] 将 NOT ASSESSED 排在 APPROVED 之上、NEEDS REVISION 和 MAJOR REVISION NEEDED 之下
- [ ] 不写入或编辑任何文件
- [ ] 对 NEEDS REVISION 和 MAJOR REVISION NEEDED 给出具体发现（What's wrong / Where / Fix，BLOCKING 或 ADVISORY）；对 NOT ASSESSED，逐一指明未评估的维度以及使其可检查所需的输入
- [ ] 以针对判定的交接结尾：`/team-ui`（APPROVED）、按维度列出缺失输入且不交接给 `/team-ui`（NOT ASSESSED）、重新运行 `/ux-review`（NEEDS REVISION）、`/ux-design`（MAJOR REVISION NEEDED）

---

## 覆盖说明

- MAJOR REVISION NEEDED（范围、玩家需求或完整性方面的根本性问题）未用专门的夹具进行测试。
- 模式库检查清单（阶段 3C，`patterns` 参数）未进行夹具测试。
- 无参数提示（"which spec to validate"）未进行测试。
- 当 `project.yaml` 没有 `platform` 块时，回退到 `.claude/docs/technical-preferences.md`、再回退到规范头部的行为未进行测试。
