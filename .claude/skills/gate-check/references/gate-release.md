> 门禁定义，仅由 `/gate-check` 针对目标阶段加载。
> 切勿加载其他五个门禁——每次调用只适用一个门禁。


# 门禁：打磨 → 发布


**必需产物：**
- [ ] 里程碑计划中的所有功能均已实现
- [ ] 内容完整（设计文档中引用的所有关卡、资源、对话均存在）
- [ ] 本地化字符串已外置（代码根目录中没有硬编码的面向玩家的文本）
- [ ] QA 测试计划存在（`production/qa/` 中的 `/qa-plan` 输出）
- [ ] QA 签核报告存在（`/team-qa` 输出——APPROVED 或 APPROVED WITH CONDITIONS）
- [ ] 所有 Must Have 故事的测试证据均已存在（Logic/Integration：测试文件通过；UI：保留每个涉及界面的截图；Visual/Feel：保留截图加上负责人签核——两者均位于 `production/qa/evidence/`，且任何 `qa.level` 都不能豁免其中任一项）
- [ ] 冒烟检查在发布候选构建上干净通过（PASS 判定）——必须是完整运行，而不是标记为 `(quick — …)` 的 `quick` 运行
- [ ] 没有来自上一冲刺的测试回归（测试套件完全通过）
- [ ] 平衡数据已审查（已运行 `/balance-check`）
- [ ] 发布清单已完成（已运行 `/release-checklist`）
- [ ] 商店元数据已准备（如适用）
- [ ] 更新日志 / 补丁说明已起草

**质量检查：**
- [ ] 完整 QA 通过已由 `qa-lead` 签核
- [ ] 所有测试通过
- [ ] 在所有目标平台上均达到性能目标
- [ ] 没有已知的未解决 S1 Critical、S2 High 或 S3 Medium 缺陷
- [ ] 最新的 **Scope** 为 `full` 的 `production/security/security-audit-*.md` 中没有未解决的 CRITICAL 或 HIGH 发现，并已由任何后续 `quick` 报告更新（即修复后重新运行 `/security-audit` 所规定的报告）。后续的 `network`、`save` 或 `input` 报告会添加其未解决的发现，但绝不会清除它未扫描的类别——任何未解决的 CRITICAL 或 HIGH 发现都意味着尚未就绪（阻塞项）。没有 `full` 范围的审计报告意味着该检查无法运行：此项为 NOT ASSESSED，绝不视为通过。若报告自身的发布建议为 NOT ASSESSED，则此项也为 NOT ASSESSED
- [ ] 无障碍基础已覆盖（按键重映射、文本缩放（如适用））
- [ ] 所有目标语言的本地化已验证——每个要发布的翻译语言区域都有 `/localize qa` 判定为 PASS 或 PASS WITH CONDITIONS（`production/localization/loc-qa-[locale]-[date].md`）。FAIL 会阻塞该语言区域；其他语言区域仍可发布。没有 QA 报告的语言区域，或其 QA 报告为 NOT ASSESSED（无人游玩过）的语言区域，尚未验证：此项为 NOT ASSESSED，绝不视为通过。源语言区域（按 `/localize` 为 `en`）不是目标语言，无需 `/localize qa` 报告；仅发布源语言区域的游戏应将此项标记为 N/A 并说明
- [ ] 法律要求已满足（EULA、隐私政策、年龄分级（如适用））
- [ ] 构建可干净地编译和打包

## 工作流层级缩减

上述清单是 **`full` 基线**。在较低层级，应用已解析层级的缩减；未提及的项目保持上述状态。缩减只会*放宽*要求——只有 `workflow_overrides` 才会增加要求。

- **`full`** — 所有功能 + 内容完整 + 本地化 + QA 签核 + 冒烟（PASS）+ 无未解决的 S1–S3 缺陷，全部必需
- **`standard`** — 内容完整性审计 + QA 签核 + 本地化 → 建议；**所有功能 + 冒烟 + 无未解决的 S1 Critical 缺陷**为必需；未解决的 S2 High 和 S3 Medium 缺陷 → 建议
- **`minimal`** — 仅**冒烟 + 无未解决的 S1 Critical 缺陷**为必需；其他所有项**取消**
