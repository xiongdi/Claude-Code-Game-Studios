---
name: brainstorm
description: "Guides the user through finding and choosing a game concept. Use when the user wants game ideas, a new concept, a game jam idea, or to explore other directions, including dropping the current idea and starting over."
argument-hint: "[genre or theme hint, or 'open'] [--review full|lean|solo]"
user-invocable: true
allowed-tools: Read, Glob, Grep, Write, WebSearch, Agent, AskUserQuestion, Bash(bash "*/.claude/skills/brainstorm/../../hooks/yaml-helper.sh" resolve_config *)
model: sonnet
---

!`bash "${CLAUDE_SKILL_DIR}/../../hooks/yaml-helper.sh" resolve_config --keys review_mode,automation,docs.density,workflow`

以上为解析结果；直接使用。若无输出块 → 使用 `.claude/docs/config-resolution.md` 中的默认值
（`workflow: minimal`、`review_mode: solo`、`automation: collaborative`、`docs.density: terse`），并
说明未能读取这些设置。

# 头脑风暴

把没有想法或只有粗略想法的状态，转化为一份书面设计，供下一步在此基础上构建。写多少内容
取决于 `workflow`：

- **`minimal`：** 执行下方的精简简报流程：写一份一页的 `design/game-brief.md`，然后停止。不做
  发现式提问、支柱、总监关卡或 `game-concept.md`，也不要加载
  `references/full-concept.md`。
- **`standard` 或 `full`：** 阅读 `references/full-concept.md` 并照做。它依据
  `.claude/docs/templates/game-concept.md` 写出 `design/gdd/game-concept.md`。其关卡遵循
  `.claude/docs/director-gates.md`；每个总监 agent 会拿到各自的关卡文件，
  `.claude/docs/director-gates/<gate-id in lower case>.md`（`cd-pillars.md`、
  `ad-concept-visual.md`、`td-feasibility.md`、`pr-scope.md`），而你自己不阅读这些文件。

技能名之后输入的文本中的 `--review` 会在本次运行中覆盖 `review_mode`。
`docs.density` 决定各章节的深度：`terse` = 要点；`balanced` = 附简要理由；
`thorough` = 理由与备选方案。提问遵循 `.claude/docs/automation-modes.md`
（collaborative 会提问，guided 仅对重大决策提问，autonomous 会记录并继续；始终要问的类别
始终会问）。

使用提问工具提问。若没有该工具，则把选项编号列出并结束本轮以等待回答。问题必须是回复中的
最后一项：其后不要附带建议或倾向。被跳过或关闭的问题不算回答：请用纯文本再次提问。

## 精简简报流程（`workflow: minimal`）

几轮交流即可，不必十五轮：把支撑这款游戏的想法浓缩到一页，然后去做一个可玩的游戏。依据模板
`.claude/docs/templates/game-brief.md` 撰写（六个必填字段，其余各一行）。若
`design/game-brief.md` 已存在，则阅读并完善它，而不是从头开始；其中的“用你的话来说”部分
永不重写，只能追加。

1. **概念。** 根据技能名之后输入的提示（若没有，则问一个简短的开放式问题），提出 **2 或 3 个
   一句话概念**（以动词开头，或类型与主题的混搭），而不是完整的概念卡。请用户挑选或组合它们。
   这是每次运行都会问的唯一一个创意问题。

   **此层级未设置引擎：** 挑选就是唯一的问题。（`project.yaml` 中的 `engine.name` 缺失、为空
   或为 `web`。）在用户挑选后，什么都不写，并说（方括号中填入所选概念和他们的提示）：
   “输入 `/prototype <所选概念，用他们的话>` 来构建它：它会问一轮问题，根据该类型的表格写出
   一页简报，并构建一个可玩的浏览器游戏。”以 `Verdict: COMPLETE — concept picked; /prototype writes
   the brief.` 结尾。仅当他们要求先在这里写简报时（“写下来”、“正式化它”，或 `/start` 的
   `Formalize it first`），才继续第 2 步。
2. **填写简报**，在对话中完成，每轮交流填几个字段：
   - **用你的话来说：** 用户关于这款游戏所写的一切，逐字记录：提示、他们的描述、他们的修改。
     绝不写入你的概念行；当他们只是挑选了一个时，这里保留他们的提示以及他们挑选了哪个概念。
   - **暂定标题：** 简报的标题行。根据所选概念提供一个，并让用户修改；`/create-stories` 会以它
     命名 epic 文件夹。
   - **一句话推介：** 那句令人兴奋的一句话。
   - **类型**、**操作**（如何游玩）和**外观**（外观与声音，用他们的话，写在“外观与参考”下）：
     各一行。
   - **问题**（首个可玩版本必须回答什么）和**钩子**（是什么让它成为这款游戏而非其类型）：根据
     概念提出；由用户修改。
   - **核心循环：** 玩家重复的 2 到 4 个步骤。
   - **目标与失败状态**：玩家试图做什么，以及如何失败。`/create-stories` 会把它转化为验收标准。
   - **功能：** 让它成为这款游戏的简短清单，每项为 `[ ]`（尚未构建）；每项都会成为一个 story。
     **超过 7 项：提出反对。** 说明这对 MVP 来说太长，提出要删减哪些项（核心循环不需要的那些），
     并把简报控制在 7 项或更少。
   - **范围之外：** 他们刻意不构建的内容（删减的项放在这里）。
   - **避免：** 他们用自己话说的每一处移除（“不要战斗”、“不要等待”），以及他们拒绝的任何内容。
   - **构建顺序：** 风险最高或最未经验证的部分优先。
   - **意图：** 仅来自他们的话或他们点名的某款游戏（“没有游戏结束”、“一个玩具，没有目标”）；
     通常为空。
   - **终止条件**（何时放弃它）、**面向谁 / 他们感受什么**、**你喜欢的 / 不喜欢的游戏**（任意数量，
     各用一句话说明原因）：各一行；提供即可，不要强求。

   把用户未给出的每个字段标记为 *(guessed)*，或当他们说“你来选”时标记为 *(provisional)*。
   **保留**保持为空：它会在他们游玩后填写。
3. **完整展示填好的简报。** 然后作为单独的问题询问：“简报已就绪。我可以把它写入
   `design/game-brief.md` 吗？” `Yes — write it` / `Revise a field first`。只有对这个问题的明确
   肯定才写入；同意某项删减或说“继续”并不等于同意写入。若要修改，则修改所指字段，展示修改前后，
   并再次询问。然后写入 `design/game-brief.md`，按需创建文件夹。此层级绝不写入
   `design/gdd/game-concept.md`。
4. **后续步骤。** 读取 `project.yaml` 中的 `engine.name`：
   - **缺失、为空或为 `web`：** 一步，`/prototype`：它会在展示一张说明将构建什么的卡片后，把简报
     构建为可玩的浏览器游戏。说“输入 `/prototype` 来构建它。”并且不要自己启动它：手动输入的
     `/brainstorm` 会在本技能的模型上运行其回合，而构建必须在会话的模型上运行。
   - **已设置引擎：**
     1. `/create-stories`：把功能清单转化为 story。在 `minimal` 下没有单独的
        `/create-epics` 或 `/sprint-plan`；构建顺序就是计划。
     2. `/dev-story`：第一行游戏代码。

     然后一行：“`/prototype --path html` 会先做一个浏览器草图；不推荐，因为游戏会在 [engine] 中
     重建。”

   然后一行总结：一句话推介、功能数量，以及 `design/game-brief.md`。以这一行结尾：
   `Verdict: COMPLETE — game brief written; next stop is code.`

如果用户在写入之前停止，请说明简报未被写入，因此它只存在于本次对话中。
