---
name: perf-profile
description: "Performance profiling — find bottlenecks, measure against budgets, produce ranked optimization recommendations."
argument-hint: "[system-name or 'full']"
user-invocable: true
allowed-tools: Read, Glob, Grep, Write, Bash(bash "*/.claude/skills/perf-profile/../../hooks/yaml-helper.sh" resolve_config *), Bash(bash "*/.claude/skills/perf-profile/../../hooks/yaml-helper.sh" get_effective_yaml_key *)
model: sonnet
---

!`bash "${CLAUDE_SKILL_DIR}/../../hooks/yaml-helper.sh" resolve_config --keys performance.enforce,automation,workflow`

以上为解析结果——直接使用。若无输出块 → 使用
`.claude/docs/config-resolution.md` 中的默认值。

# 性能剖析

每次 `AskUserQuestion` 调用都遵循 `.claude/docs/automation-modes.md`
（协作模式始终询问 · 引导模式仅重大事项询问 · 自主模式记录并继续；
`automation_always_ask` 类别始终提示）。

## 输入不足——在生成任何报告之前先检查此项

**如果本技能所需的输入不存在，答案就是"无法运行"——而不是一份填好的报告。**
先检查，若检查失败则停止。

1. 列出本技能读取的输入（数据文件、先前报告、剖析器输出、
   测试结果、注册表、源代码）。
2. 对每一项记录 `FOUND` 或 `ABSENT`——而不是"假定存在"。
3. 如果某个章节所需的任何输入为 ABSENT，该章节即为
   **`NOT ASSESSED — NO DATA`**。不要估算它，不要从相邻产物推断它，
   也不要留下一个必填单元格等着下一个读模板的人来填。
4. 如果**所有**必需输入均为 ABSENT，则停止，并将
   **`NOT ASSESSED — NO DATA`** 作为整个结论报告，同时说明缺失了什么以及
   由哪个技能产出。

**`NOT ASSESSED` 的结论是一种成功。** 当没有数据时，它是对
"数据说明了什么？"这一问题的正确且有用的回答。它防止的失败模式很具体：
一份结论枚举中没有"无法运行"状态的报告会产生
**虚假的通过结论**——例如资产审计在一个既无资产又无标准的项目上返回 COMPLIANT，
或者性能剖析在零剖析器数据、从未设定预算的情况下报告"相对 16.67ms 预算有 >99% 余量"。

**证据的缺失永远不是缺失的证据。** 一次扫描因为没有文件可扫描而找不到匹配项，
并没有验证任何东西。要说明发生了这两种情况中的哪一种——读者无法从一个绿色的结果中分辨出来。

---

## 阶段 0：解析预算执行策略

`performance.enforce` 决定预算违规在本次运行中*意味着*什么。它
不改变测量哪些预算——`performance.target_framerate`、
`frame_budget_ms`、`draw_call_limit` 和 `memory_ceiling_mb` 在每个级别下
都以相同方式剖析：

| 值 | 对本剖析发现的影响 |
|-------|-----------------------------------|
| `warn`（默认） | 违规作为发现项报告。它们不阻塞；CI 记录它们但不失败。 |
| `block` | 违规是**阻塞项**。在报告中明确说明——`block` 项目将超预算系统视为阻止发布的问题，`/gate-check` 会因此使 Polish 关卡 FAIL。 |
| `off` | 预算仅供参考。仍然报告测量值，但不要将违规作为发现项或修复建议提出。 |

仅识别 `warn`、`block` 和 `off`。若出现其他值，向用户说明并回退到 `warn`，
而不是猜测。

> 该值可在本地覆盖（`/project-settings --local performance.enforce=block`），
> 因此请使用上方解析出的块，而不是读取 `project.yaml`——队友更严格的本地设置
> 只应在其自己的机器上生效。

## 阶段 1：确定范围

读取参数：

- 系统名称 → 将剖析聚焦于该特定系统
- `full` → 对所有系统运行全面剖析

---

## 阶段 2：加载性能预算

**首先从配置中读取已提交的预算**——它们是项目对自身所承诺内容的
记录，设计文档是后备来源，而不是主要来源：

```bash
bash "${CLAUDE_SKILL_DIR}/../../hooks/yaml-helper.sh" get_effective_yaml_key performance.target_framerate
bash "${CLAUDE_SKILL_DIR}/../../hooks/yaml-helper.sh" get_effective_yaml_key performance.frame_budget_ms
bash "${CLAUDE_SKILL_DIR}/../../hooks/yaml-helper.sh" get_effective_yaml_key performance.draw_call_limit
bash "${CLAUDE_SKILL_DIR}/../../hooks/yaml-helper.sh" get_effective_yaml_key performance.memory_ceiling_mb
```

将每一行作为独立的普通命令运行，每次调用一个键：该辅助脚本会自行切换到
项目根目录，因此即使会话是在子文件夹中启动的也能工作，并且本技能仅预批准
这种形式（`source` 或 `cd ... &&` 包装每次都会询问用户）。输出为空表示
该预算未设定。

> **从 `project.yaml` 解析这些预算，而不是从文字描述中解析。** 上文阶段 0
> 声明这四个预算"在每个级别下都以相同方式剖析"。如果用户已在 `project.yaml`
> 中设置 `performance.target_framerate: 60`，而预算却从设计文档或 CLAUDE.md
> 读取，那么该设置会被忽略。

然后对配置未携带的任何内容回退到设计文档或 CLAUDE.md：

- 目标 FPS（例如 60fps = 16.67ms 帧预算）
- 内存预算（总计及每系统）
- 加载时间目标
- Draw call 预算
- 网络带宽限制（若为多人游戏）

**没有已提交预算的指标是 `NOT ASSESSED`，而不是通过。** 不要对照模板中的
`[16.67ms]` 占位符进行测量——未设定的预算不是已满足的预算，而报告相对于
一个没人选择过的数字的余量，正是本技能自身头部所警告的那种编造。

---

## 阶段 3：分析代码库

**CPU 剖析目标：**
- `_process()` / `Update()` / `Tick()` 函数——列出全部并估算开销
- 对大型集合的嵌套循环
- 热路径中的字符串操作
- 每帧代码中的分配模式
- 对游戏实体的未优化搜索/排序
- 每帧执行的昂贵物理查询（射线检测、重叠检测）

**内存剖析目标：**
- 大型数据结构及其增长模式
- 纹理/资产内存占用估算
- 对象池 vs 实例化/销毁模式
- 泄漏的引用（本应释放但未释放的对象）
- 缓存大小与淘汰策略

**渲染目标（如适用）：**
- Draw call 估算
- 重叠透明对象造成的过度绘制
- 着色器复杂度
- 未优化的粒子系统
- 缺失的 LOD 或遮挡剔除

**I/O 目标：**
- 存档/读档性能
- 资产加载模式（同步 vs 异步）
- 网络消息频率与大小

---

## 阶段 4：生成剖析报告

**将报告写入 `production/polish/[scope]-report-[date].md`**，先按协作协议询问：
*"我可以将此剖析报告写入 `production/polish/[scope]-report-[date].md` 吗？"*
若目录不存在则创建。

> **指明目标位置——不要只是把模板渲染到对话中。** 只存在于对话记录中的
> 剖析在会话结束的那一刻就消失了，而且两次运行无法比较。`production/polish/`
> 与 `/team-polish` 写入的位置相同，这是有意为之：无论通过哪条途径取得的剖析
> 都应放在同一处，否则本技能存在的意义——实现比较——就无法达成。
>
> 如果某个 `NOT ASSESSED` 章节保留到了报告中，请将其保留在写入的文件中。
> 一份在写入磁盘途中被删去缺口的剖析，日后读起来会像是一次完整的测量。


```markdown
## Performance Profile: [System or Full]
Generated: [Date]

### Performance Budgets
| Metric | Budget | Estimated Current | Status |
|--------|--------|-------------------|--------|
| Frame time | [16.67ms] | [estimate] | [OK/WARNING/OVER/NOT ASSESSED] |
| Memory | [target] | [estimate] | [OK/WARNING/OVER/NOT ASSESSED] |
| Load time | [target] | [estimate] | [OK/WARNING/OVER/NOT ASSESSED] |
| Draw calls | [target] | [estimate] | [OK/WARNING/OVER/NOT ASSESSED] |

### Hotspots Identified
| # | Location | Issue | Estimated Impact | Fix Effort |
|---|----------|-------|------------------|------------|

### Optimization Recommendations (Priority Order)
1. **[Title]** — [Description]
   - Location: [file:line]
   - Expected gain: [estimate]
   - Risk: [Low/Med/High]
   - Approach: [How to implement]

### Quick Wins (< 1 hour each)
- [Simple optimization 1]

### Requires Investigation
- [Area that needs actual runtime profiling to confirm impact]
```

输出报告并附上摘要：前 3 个热点、针对每个已设定预算的估算余量——对于没有
预算的指标，写 `no budget set — headroom not assessed`——以及建议的下一步行动。

---

## 阶段 5：范围与时间线决策

仅当任何热点的 Fix Effort 评级为 M 或 L 时激活此阶段。

呈现需要大量工作的事项，并请用户为每一项选择：

- **A) 实施该优化**（立即进行修复或安排时间——在 `workflow: minimal` 下没有冲刺，将其加入简报的构建顺序）
- **B) 缩减功能范围**（运行 `/scope-check [feature]` 分析权衡）
- **C) 接受性能损失并推迟到 Polish 阶段**（记录为已知问题）
- **D) 上报给 technical-director 做架构决策**（运行 `/architecture-decision`）

如果有多项被推迟到 Polish（选项 C），将它们记录在 `### Deferred to Polish` 下。

---

## 结论

每次产生了报告的运行——无论阶段 5 是否执行——都以以下内容结束：
Verdict: **COMPLETE** — 已生成性能剖析（若写入获批，已保存至
`production/polish/[scope]-report-[date].md`）。唯一其他结果是上文所述的
`NOT ASSESSED — NO DATA` 路径。

---

## 阶段 6：后续步骤

- 如果瓶颈需要架构变更：运行 `/architecture-decision`。
- 如果需要缩减范围：运行 `/scope-check [feature]`。
- 如需安排优化：运行 `/sprint-plan update`（在 `workflow: minimal` 下没有冲刺，改为将其加入简报的构建顺序）。

### 规则
- 未经测量绝不优化——对性能的直觉不可靠
- 建议必须包含估算影响——"让它更快"不可执行
- 在目标硬件上剖析，而不仅仅在开发机上
- 静态分析（本技能）识别候选对象；运行时剖析确认结果
