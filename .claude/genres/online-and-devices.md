# 在线游玩及其他设备：一次性构建能做什么

仅在制作卡片时阅读，且仅当用户的表述中要求在线游玩、VR、手机或主机时才阅读。一次性构建是在一台机器上的一个浏览器中运行的：这里没有任何内容通过网络或在设备本身上游玩，卡片会在开始构建任何内容之前用直白的语言说明这一点。

## 在线游玩：指明级别

在线游玩分为五个级别。在卡片的 Online 行中，用直白的语言写出用户表述所要求的级别，并写明本次一次性构建改为构建什么。当该类型的表格中有 Online 行时，其替代方案就是该类型的替代方案；本表指明级别。

| 级别 | 用户要求的内容 | 一次性构建改为构建的内容 |
|---|---|---|
| 单屏 | 朋友在同一块屏幕或键盘前一起玩 | 按用户要求构建：这根本不算在线游玩 |
| 异步 | 排行榜、幽灵回放、每日挑战、跨天轮流进行的回合 | 根据日期生成的每日种子及用于分享的代码、本地排行榜、自己最佳成绩的幽灵回放 |
| 会话 | 与朋友在各自机器上进行的对局或合作 | 同一屏幕上的玩家，以及空座位上的机器人（明确标注为机器人） |
| 专用服务器 | 与陌生人进行的排位或竞技对局 | 座位上的机器人（明确标注为机器人），延迟仅以滑块形式呈现 |
| 持久世界 | 许多玩家同时共享的世界，即 MMO | 此浏览器中的机器人玩家（明确标注为机器人），以及保存在此处的角色 |

- **卡片上的行：** `Online: <the level>: needs a server, so not built; built instead: <the stand-in>`。单屏没有 Online 行：按用户要求构建。
- **不止一个级别**（带排行榜的合作游戏）：只写一行 Online，指明最高级别，并在其后列出每个替代方案。
- **明确要求局域网游玩**（在用户自己的家庭网络上进行的游戏）：构建可以创建所需的小型服务器，该行写明 `Online: LAN on your own network, as you asked: not checked (the self-check plays one browser)`。
- **替代方案永远不能证明在线游戏可行。** 机器人不是人，滑块也不是真实延迟：替代方案只能说明这个想法是否有趣，不能说明它能否在网络环境下经受考验。

## VR

`Platform: VR: Claude Code Game Studios has no route for VR: no checks and no proof that a VR game works. Build it makes a flat-screen game for the browser instead.`

只有在 Build it 时才会以平面形式构建，并在卡片上写明这一行；Change something 会询问用户希望改用什么。如果无人回应，则以平面形式构建，且该行为*暂定*。

## 手机

`Platform: phone: it runs in a phone's browser, with no touch kit yet: touch controls are built from your words, and no check plays them.`

用户明确提到的点击或滑动会被构建；自检仍然使用按键进行游玩。

## 主机

`Platform: console: a console port goes through a licensed partner or a porting house (the console makers' kits are private, so Claude Code Game Studios cannot build or check one); this web game is where it starts.`

用户的目标保持其所述不变；网页游戏则按其他任何游戏的方式构建。
