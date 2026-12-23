# /gate-check — 第 3 节：运行门禁检查

> 属于 `/gate-check` 的一部分。`SKILL.md` 说明了何时阅读本文件；它所解析的设置以及其后续标题下的规则在此仍然适用。

## 3. 运行门禁检查

**本文件内容：**

- 产物检查
- 质量检查
- 交叉引用检查

**在运行产物检查之前**，如果 `docs/consistency-failures.md` 存在，请阅读它。
提取 Domain 与目标阶段匹配的条目（例如，如果检查的是
系统设计 → 技术搭建，则提取 Economy、Combat 或任何 GDD 领域中的条目；
如果检查的是技术搭建 → 预制作，则提取 Architecture、Engine 中的条目）。
将这些作为上下文携带——目标领域中反复出现的冲突模式值得对
这些特定检查提高警惕。

对于目标门禁中的每一项：

### 产物检查

**确定性地解析存在性与数量——不要打开文件来判断
哪些内容存在：**

```
Bash: bash .claude/scripts/artifact-check.sh --phase [source-phase]
```

传入正在*从*其推进的阶段（其步骤即必须完成的工作）：系统设计 → 技术搭建门禁传入 `systems-design`，
预制作 → 制作传入 `pre-production`，依此类推。

在 `workflow: minimal` 下，还要运行
`bash .claude/scripts/artifact-check.sh --path minimal`：brief 和 stories
位于该路径上，而不属于任何阶段，其 `game-brief` 和 `create-stories`
行是该层级的下限。

它读取 `workflow-catalog.yaml`——其中已编码每个步骤的 `glob`、
`pattern`、`min_count` 和 `any_of`——并按步骤报告：

| 状态 | 含义 |
|---|---|
| `PRESENT` | glob 匹配，满足 `min_count`，在指定位置找到 `pattern` |
| `ABSENT` | 无任何匹配 |
| `SHORT` | 有匹配但少于 `min_count`（给出 `count=` 和 `min=`） |
| `PATTERN_MISS` | 文件存在但均不包含所需标记 |
| `NO_CHECK` | 该步骤未声明产物——**无法从磁盘检测** |

它只输出观察结果，从不给出裁决：**你**根据第 2 节应用工作流层级以及
必需/可选划分。`ABSENT` 的必需产物在 `full` 下是阻塞项，在 `minimal` 下
通常不是；脚本并不知道这一点，也不做此决定。

**`NO_CHECK` 不等于 `PRESENT`。** 头部在任何行之前打印 `NO_CHECK:` 计数，
正是为了防止这一点被略过。这些步骤是被*扫描*了，而不是被*满足*了——
将每一项带入第 4 节（协作评估）并询问，或标记为需要人工检查。一个门禁
因为其检查清单的大部分无法检测而报告 PASS，正是这个计数旨在防止的失败模式。

**存在不等于充分。** 脚本无法区分真实文档与模板骨架。因此：对于裁决
实际依赖的任何产物，抽查阅读并确认其具有真实内容——与下文
`gdd-structure-check.sh` 步骤使用的升级规则相同。不要抽查裁决不依赖的产物。

> **冒烟报告始终是裁决所依赖的产物——抽查阅读它是强制性的，而非可选的。**
> 在 `minimal` 下，它常常是*唯一*的必需产物，因此整个门禁都依赖于一个
> 没有任何东西生成、也没有任何东西验证的文件。对照仓库检查其声明，并
> 提出任何与目录树相矛盾的声明：
>
> - 它报告自动化测试套件通过 → 引擎的测试根目录必须实际包含测试文件，
>   且项目必须有运行器。在一个该根目录下没有测试文件的仓库中报告
>   "24 passed, 0 failed"——Godot 上的 `tests/unit/` 和 `tests/integration/`，
>   Unity 上的 `Assets/Tests/`，Unreal 上的 `Source/<Module>/Private/Tests/`——
>   且没有运行器，这是一个发现，而不是证据。
> - 它将某条关键路径标记为 PASS → 该路径的代码必须存在于代码根目录中。
>   在没有任何 banking 代码的情况下对 "banking ends the run" 给出 PASS 是一个发现。
> - 它没有日期，或早于最近一次触及代码根目录的提交 → 说明这一点；
>   过时的冒烟报告描述的是一个已不存在的构建。
>
> 在与该产物被要求时相同的级别报告矛盾：在冒烟检查为必需时作为阻塞项，
> 在仅为推荐时作为 CONCERNS。仅凭存在性加上对裁决行的 grep 就能让一份
> 伪造的报告通过。

对于代码检查，验证目录结构和文件数量。

**系统设计 → 技术搭建门禁——跨 GDD 评审检查**：
使用 `Glob('design/gdd/gdd-cross-review-*.md')` 查找 `/review-all-gdds` 报告。
如果没有文件匹配：在 `full` 下将 "cross-GDD review report exists" 产物标记为
**FAIL** 并突出显示（"在 `design/gdd/` 中未找到 `/review-all-gdds` 报告。
在推进到技术搭建之前运行 `/review-all-gdds`。"）；在 `standard` 下该报告是
推荐的，因此标记为 **CONCERNS**，而非阻塞项；在 `minimal` 下此门禁不适用
（见门禁文件）。如果找到文件，阅读它并检查裁决行：FAIL 裁决意味着跨 GDD
一致性检查失败，必须在推进前解决。NOT ASSESSED 裁决意味着该评审无法比较
GDD，因此在此不满足任何要求：将此项目标记为 NOT ASSESSED，绝不可标记为通过。
其 `Focus:` 行仅指明一次 pass（`consistency` 或 `design-theory` 运行）的报告
同样处理：另一次 pass 从未运行。

### 质量检查
- 对于测试检查：如果配置了测试运行器，则运行测试套件。
  **如果未配置运行器，那是 `NOT ASSESSED`，而不是静默跳过**——见
  裁决部分中的触发条件。一个未运行任何测试的门禁没有发现测试失败，
  这与通过并不相同。
  测试失败对裁决的影响取决于**在第 1 阶段解析的** `testing.strict` 块
  （`resolve_config` 将 `project.local.yaml` 合并到 `project.yaml` 之上；
  直接读取文件会丢弃本地覆盖），按测试类型区分：
  - **逻辑**——单元级失败（Godot 上的 `tests/unit/`，Unity 上的 Edit Mode），
    由 `testing.strict.logic` 控制。
  - **集成**——Godot 上 `tests/integration/` 中的失败，Unity 上的 Play Mode，
    由 `testing.strict.integration` 控制。在 Unreal 上，一个根目录
    （`Source/<Module>/Private/Tests/`）同时容纳两者，按失败所属 story 的
    Type 分类，或在未知时应用两者中更严格的级别。
  - 对于每种类型：从该块中取 `testing.strict.<type>`；仅当其值为 `true` 或
    `false`（不区分大小写）时使用它。如果该键缺失、为空或持有任何其他值，
    则将 `testing.strict` 作为普通布尔值读取（旧式单值形式）；如果那也缺失
    或无效，则默认为 `true`（逻辑和集成默认都是严格的——行为与此设置存在
    之前保持不变）。向用户呈现任何无法识别的值。
  - 在严格（`true`）门禁级别下，该类型的失败是**阻塞项**（裁决 FAIL）。
    在建议性（`false`）级别下，它们是**关注项**（裁决最低为 CONCERNS，
    而非 FAIL）——将它们列在 Recommendations 下，而不是 Blockers 下。
- 对于设计评审检查，**确定性地**收集章节存在性——不要
  阅读 GDD 来统计标题：

  ```
  Bash: bash .claude/scripts/gdd-structure-check.sh
  ```

  它为每个 GDD 打印一对 `PRESENT:` / `ABSENT:`，外加一行 `PLACEHOLDER:`，
  列出仅包含 `[To be designed]` 的已存在章节（存在但未撰写：`5-verdict.md`
  关于模板占位符的规则适用），并且已经接受
  `## Detailed Design` 满足 `Detailed Rules` 要求。它只报告存在性，
  不做 REQUIRED/ADVISORY 判断。

  然后对每个 GDD 的**有效层级**（见下文按系统解析）应用这些列表——
  在 `full` 下为全部 8 个章节，在 `standard` 下为 5 个标准章节（+ 条件性
  Formulas）。缺失的*必需*章节会阻塞；在有效层级下为可选的缺失章节是
  建议性的。报告为 PRESENT 的章节如果只是空标题，仍可能在评审中失败——
  抽查裁决实际依赖的任何章节。按章节阅读 GDD：用 Grep 工具（模式 `^#`，
  内容模式）查找标题，并用 offset 和 limit 读取这些范围。
- 对于性能检查：从 `project.yaml`（否则 technical-preferences.md）读取预算
  （`performance.target_framerate`、`frame_budget_ms`、`draw_call_limit`、
  `memory_ceiling_mb`），并与 `tests/performance/` 中的任何性能分析数据或
  最近的 `/perf-profile` 输出进行比较。违规*意味着*什么由
  `performance.enforce` 设定，取自第 1 阶段解析的块（它可被本地覆盖，
  因此不要为此读取文件）：
  - `warn`（默认）——违规是**关注项**，绝不是阻塞项。
  - `block`——从 Polish 门禁起，违规是**阻塞项**。
  - `off`——预算仅供参考；不要在裁决中呈现违规。

  仅识别这三个值。向用户呈现任何其他值，并回退到 `warn`，而不是猜测。
- 对于本地化检查：在**代码根目录**中搜索硬编码字符串（按
  `.claude/docs/code-root-resolution.md` 解析）。**如果代码根目录未解析，
  报告 `NOT ASSESSED — code root unresolved`，而不是零命中。**

### 交叉引用检查
- 将 `design/gdd/` 文档与**代码根目录**中的实现进行比较
- 检查架构文档中引用的每个系统都有对应的代码
- 验证 sprint 计划引用了真实的工作项

---
