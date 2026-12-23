# 项目阶段分析

**日期**：[date]
**阶段**：[Concept/Systems Design/Technical Setup/Pre-Production/Production/Polish/Release]
**阶段置信度**：[PASS — 明确检测到 / CONCERNS — 信号不明确 / NOT ASSESSED — 该阶段所依赖的某项检查未运行 / FAIL — 关键缺口阻碍进展]
**分析范围**：[完整项目 | 特定角色：programmer/designer/producer]

## 完整性概览
- 设计：[X%]（[N] 份文档，[gaps]）
- 代码：[X%]（[N] 个文件，[systems]）
- 架构：[X%]（[N] 份 ADR，[gaps]）
- 制作：[X%]（[status] — 在 `minimal` 级别下：故事按简报的构建顺序完成，绝不出现“没有冲刺计划”）
- 测试：[X%]（[coverage estimate]）

## 阶段分类依据
**配置阶段**：[`project.yaml` 中的 `project.stage`，否则 `production/stage.txt`，否则“未设置”]
**观察到的阶段**：[扫描到的产物所指示的阶段]
[为观察到的阶段找到的指标。当两个阶段不一致时，请说明：
配置的阶段可能已过时，或者工作存在于本仓库之外。在
`workflow: minimal` 下，配置的阶段不会推进，因此这种滞后是预期内的。]

## 已识别的缺口
1. [缺口描述 + 澄清问题]
2. [缺口描述 + 澄清问题]

## 建议的后续步骤
[基于阶段和角色的按优先级排序的列表]

## 角色特定建议

[仅在给出角色筛选时提供 — 该角色的关注领域]

## 后续要运行的技能

[仅针对项目工作流层级所暴露的缺口提供技能 — 例如
对没有系统索引的概念运行 `/map-systems`，对未记录的决定运行 `/architecture-decision`，
在缺少制作规划时运行 `/sprint-plan`
（在 `rigor: minimal` 下不适用）]

## 附录：按目录统计的文件数

```
design/
  gdd/           [N] files
  narrative/     [N] files
  levels/        [N] files

[code root]/     (src/, Assets/ or Source/<Module>/)
  core/          [N] files
  gameplay/      [N] files
  ai/            [N] files
  networking/    [N] files
  ui/            [N] files

docs/
  architecture/  [N] ADRs

production/
  sprints/       [N] plans
  milestones/    [N] definitions

tests/           [N] test files
prototypes/      [N] directories
```

*由 `/project-stage-detect` 生成*
