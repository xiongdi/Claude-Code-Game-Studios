# /gate-check — 第 7 节和第 8 节：下一步与后续操作

> 属于 `/gate-check` 的一部分。`SKILL.md` 说明了何时阅读本文件；它解析出的设置以及其后续标题下的规则在此仍然适用。

## 7. 收尾的下一步组件

**本文件内容：**

- 7. 收尾的下一步组件：按关卡区分，以及 `workflow: minimal` 路线
- 8. 后续操作

在呈现判定结果并完成任何阶段更新（project.yaml + stage.txt）之后，以一个下一步问题收尾，使用 question 工具提问。

**根据刚刚运行的关卡调整选项。** 参数指明了即将进入的阶段，因此 `/gate-check systems-design` 是概念 → 系统设计关卡。

**在 `workflow: minimal` 下，跳过下面的菜单。** 它们沿着阶段阶梯推进，而 minimal 路线不是这个阶梯：改为提供 `paths.minimal` 的第一个未完成步骤（第 3 节中的 `--path minimal` 行）：`/setup-engine`，然后 `/brainstorm`（或者当代码根目录中已经包含游戏时使用 `/reverse-document design [code root]`：它会根据已构建的内容编写简报），然后 `/create-stories`，然后对下一个故事运行 `/dev-story`——即 `/next-step` 给出的路线。

对于 **概念 → 系统设计**（`/gate-check systems-design`）PASS——当 `design/gdd/systems-index.md` 尚不存在时，选项 [A] 是 `/map-systems`（许多项目在概念阶段就编写它，因为工作流目录将其排在那里），否则是 `/design-system [索引设计顺序中的第一个系统]`：
```
Gate passed. What would you like to do next?
[A] Run /map-systems — decompose the concept into systems and a design order (recommended next step)
    — or, when the systems index already exists: Run /design-system [first system] — author its GDD
[B] Revisit the concept first — return here when it is settled
[C] Stop here for this session
```

对于 **系统设计 → 技术设置**（`/gate-check technical-setup`）PASS：
```
Gate passed. What would you like to do next?
[A] Run /create-architecture — produce your master architecture blueprint and ADR work plan (recommended next step)
[B] Design more GDDs first — return here when all MVP systems are complete
[C] Stop here for this session
```

> **系统设计 → 技术设置 PASS 的说明**：在编写任何 ADR 之前，`/create-architecture` 是必需的下一步。它会生成主架构文档以及一份按优先级排列的待编写 ADR 清单。跳过这一步直接运行 `/architecture-decision` 意味着在没有蓝图的情况下编写 ADR——跳过它风险自负。

对于 **技术设置 → 预制作**（`/gate-check pre-production`）PASS：
```
Gate passed. What would you like to do next?
[A] Run /create-control-manifest — generate the layer rules manifest from your Accepted ADRs (first, if docs/architecture/control-manifest.md does not exist yet)
[B] Run /vertical-slice — build the Vertical Slice (do this before writing epics — validate fun first)
[C] Write more ADRs first — run /architecture-decision [next-system]
[D] Stop here for this session
```

> **技术设置 → 预制作 PASS 的说明**：预制作序列刻意如此排序，
> 以便在投入详细规划之前先验证乐趣：
>
> 1. `/create-control-manifest` — 从已接受的 ADR 中提取技术规则，如果尚未完成（在 `full` 下 `/create-epics` 需要它）
> 2. `/vertical-slice` — **首先**构建垂直切片，在编写史诗或故事之前
> 3. 试玩 → `/playtest-report` — 至少 1 次有记录的试玩，在投入完整团队之前 3 次以上更好。`/gate-check production` 将切片视为推荐项：跳过 → CONCERNS，未试玩 → NOT ASSESSED
> 4. `/ux-design [screen]` — 主菜单、核心 HUD、暂停菜单的 UX 规格（如果尚未完成）
> 5. `/create-epics layer:foundation` 然后 `/create-epics layer:core` — 在乐趣得到验证后再规划
> 6. 为每个史诗运行 `/create-stories [epic-slug]`
> 7. `/sprint-plan new`
>
> **为什么在史诗之前先做原型？** 如果原型揭示核心循环需要改变，
> 在该发现之前编写的史诗将部分错误。先以低成本验证乐趣，
> 然后再详细规划。这是 GDC 事后复盘数据中的头号教训。

对于所有其他关卡，提供该阶段最合乎逻辑的两个下一步，外加“在此停止”。

---

## 8. 后续操作

根据判定结果，建议具体的下一步：

- **没有美术圣经？** → `/art-bible` 创建视觉识别规范
- **美术圣经存在但没有资产规格？** → `/asset-spec system:[name]` 从已批准的 GDD 生成每个资产的视觉规格和生成提示
- **没有游戏概念？** → `/brainstorm` 创建一个
- **没有系统索引？** → `/map-systems` 将概念分解为系统
- **缺少设计文档？** → `/reverse-document`，或询问 `game-designer`
- **需要小的设计变更？** → `/quick-design` 用于约一周实现量以内的变更（绕过完整的 GDD 流程）
- **没有 UX 规格？** → `/ux-design [screen name]` 编写规格，或 `/team-ui [feature]` 走完整流程
- **UX 规格未审查？** → `/ux-review [file]` 或 `/ux-review all` 进行验证
- **没有无障碍需求文档？** → `/ux-design accessibility` 编写 `design/accessibility-requirements.md`
- **没有交互模式库？** → `/ux-design patterns` 初始化它
- **概念或某个 GDD 未审查？** → `/design-review [doc]`
- **GDD 未交叉审查？** → `/review-all-gdds`（在所有 MVP GDD 单独批准后运行）
- **跨 GDD 一致性问题？** → 修复被标记的 GDD，然后重新运行 `/review-all-gdds`
- **没有测试框架？** → `/test-setup` 为你的引擎搭建框架
- **当前冲刺没有 QA 计划？** → `/qa-plan sprint` 在实现开始前生成一个
- **缺少 ADR？** → `/architecture-decision` 针对单个决策
- **没有主架构文档？** → `/create-architecture` 获取完整蓝图
- **ADR 缺少引擎兼容性章节？** → 重新运行 `/architecture-decision`
  或手动为现有 ADR 添加引擎兼容性章节
- **缺少控制清单？** → `/create-control-manifest`（需要已接受的 ADR）
- **缺少史诗？** → `/create-epics layer: foundation` 然后 `/create-epics layer: core`（需要控制清单）
- **某个史诗缺少故事？** → `/create-stories [epic-slug]`（在每个史诗创建后运行）
- **故事未达到可实施状态？** → `/story-readiness` 在开发者领取之前验证故事
- **测试失败？** → 询问 `lead-programmer` 或 `qa-tester`
- **没有试玩数据？** → `/playtest-report`
- **试玩次数未超过最低要求？** → 额外的试玩会提供更可靠的信号。在投入完整团队之前建议总共 3 次以上。使用 `/playtest-report` 整理发现。
- **没有难度曲线文档？** → 根据 `.claude/docs/templates/difficulty-curve.md` 的模板手动编写 `design/difficulty-curve.md`。（`/quick-design` 是一个相关的会话，但写入 `design/quick-specs/`，而不是此路径——用它来理清曲线，然后将结果复制到这里。）
- **没有玩家旅程地图？** → 根据 `.claude/docs/templates/player-journey.md` 的模板手动编写 `design/player-journey.md`。

> **这两者都没有会写入它们的技能——不要点名任何技能。**
> “`/ux-design` Phase 2b”是*读取* `design/player-journey.md` 的步骤，
> 因此它会让用户回到刚刚失败的检查。`/quick-design`
> 写入 `design/quick-specs/[name]-[date].md`，并让此关卡仍然失败。
> 请明确说明这两份文档都是根据其模板手动编写的。
- **需要快速的冲刺检查？** → `/sprint-status` 获取当前冲刺进度快照
- **性能未知？** → `/perf-profile`
- **未本地化？** → `/localize`
- **没有安全审计，或有未解决的 CRITICAL/HIGH 发现？** → `/security-audit`（修复后，用 `/security-audit quick` 确认）
- **准备好发布？** → `/launch-checklist`

---
