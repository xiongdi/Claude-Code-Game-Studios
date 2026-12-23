# 活动会话状态 — [项目或分支]

<!--
  本文件的工作方式。编辑前请先阅读。

  本文件有两个区域，二者不可互换：

    1. 下方的 CHECKPOINT 区域（STATUS + CHECKPOINT 块）是机器读取的部分。
       session-start.sh 会将其原样显示在上下文中，因此它在构造上是有界的：
       请保持在约 25 行以内。每次更新时它都会被覆盖，从不追加。

    2. `<!-- /CHECKPOINT -->` 之后的所有内容都是自由形式的叙述，供人类以及
       想要了解细节的回归代理阅读。没有任何 hook 会注入它，因此它可以增长——
       但请参见下方的轮换说明。

  为什么要拆分：一个只追加的文件同时承担这两项工作会无限增长，于是每个消费者
  读取的都是它不同的片段：顶部、底部，或者一个根本没人写入的块。它们彼此矛盾，
  因为没有可供达成一致的约定。有了具名区域后，每个消费者读取的都是同一部分。

  轮换。当下方叙述增长超过约 200 行时，将其移至
  `production/session-logs/` 并重新开始：
      bash .claude/scripts/rotate-session-state.sh
  不会丢失任何内容——而且提交历史已经记录了叙述中重复的大部分内容。
-->

<!-- STATUS -->
Epic:
Feature:
Task:
<!-- /STATUS -->

<!-- CHECKPOINT -->
**Updated:** [YYYY-MM-DD]
**Branch:** `[branch]`
**Current task:** [一行——当前正在积极处理的内容]
**Next step:** [一行——紧接着的下一步操作，具体到可以冷启动恢复]
**Blocked on:** [一行，或 `nothing`]
**Files in progress:** [路径，逗号分隔，或 `none`]
**Run result:** [`/dev-story` 会将其 `Run result:` 行原样写在这里，供 `/story-done` 读取；其他写入者不写这一行]
**Open questions:** [每行一条，或 `none`]
<!-- /CHECKPOINT -->

---

## 备注

[自由形式。决策及其理由、尝试过并被否决的方案、重建起来代价高昂的上下文。
非机器读取——为冷启动接手的人或代理而写。]

<!--
  字段说明

  STATUS 块
    驱动状态栏面包屑（`Combat System > Melee > Hitboxes`），且仅在
    Production / Polish / Release 阶段生效。三个字段都是可选的——
    字段不适用时留空，没有活动焦点时将三个字段全部留空。不要删除标记本身——
    `statusline.sh` 期望它们存在。

  CHECKPOINT 块
    恢复载荷。当上一个会话留下了状态时，`session-start.sh` 会显示它，
    在压缩之后也会再次显示（此时 SessionStart 也会运行）。
    它只读取本区域，不读取其他任何内容，这正是无论叙述变得多长，
    其开销都保持固定的原因。

    保持 `Branch` 为最新。本文件不会被提交，因此切换分支时它会留在原处；
    session-start.sh 会将 `Branch` 与你当前所在的分支进行比较，若不一致则
    增加一行提示。

    请写得让冷启动的读者无需阅读其他任何内容即可恢复。"Current task: fixing
    the thing" 毫无用处；"Current task: adding wall-jump to player_movement.gd"
    则不然。
-->
