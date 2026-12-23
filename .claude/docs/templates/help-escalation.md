需要更多细节？
- `/project-stage-detect` — 完整的差距分析，列出所有缺失的产物
- `/gate-check` — 针对下一阶段的正式就绪检查
- `/start` — 从头重新定位
- `/project-settings` — 如果流程感觉与你的项目不匹配，调整
  `modes.rigor`。应用
  `.claude/docs/settings-guidance.md § 4` 中的变更触发条件：当用户听起来
  被流程压得喘不过气时（且 rigor 尚未是 `minimal`），采用**更低**的层级；或者当项目已经超出该层级时（系统众多，或在 Production 中
  使用 `workflow: minimal`），采用**更高**的层级
