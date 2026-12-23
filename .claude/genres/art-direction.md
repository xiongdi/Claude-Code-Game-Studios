# 美术方向：每款游戏各写一份

卡片每款游戏读取此文件一次；构建器从不加载它。这里没有外观菜单：
你只针对这款游戏写一份简短的美术方向，依据是此人的话语、他们的图片以及该类型当前最佳游戏的样子，绝不从清单中挑选一种风格。

## 规则

- **他们的话语和图片优先。** 他们点名的外观就按点名的方式构建，并在简报的 Look 行中用他们自己的话写明："2.5D" 是固定倾斜镜头下的 3D 世界，或带深度与视差的 2D 图层，绝不是平面俯视视角或自由 3D 镜头；"flat vector" 就是平面矢量；"like Manor Lords" 取其镜头、比例、调性氛围与光照（写实、泥土感、柔和日光、大世界中的小人物），绝不取其美术本身。需要美术代码才能画好的外观（手绘、手绘风、写实、hi-bit 像素）仍朝该方向构建，绝不换成另一种外观。
- **没有默认外观。** 绝不用带光秃形状的平坦米色背景：没人会要求这个。对美术只字未提，并不等于许可使用最朴素的外观：从下方该类型的清单中选一个方向，贴近钩子与此人的话语，并标记为*猜测*。绝不习惯性地给两款游戏相同的方向：为这款游戏做选择。
- **绝不用 emoji 或字体符号充当美术**，无论是角色、地块、图标还是 HUD。要画出来。只有当此人明确点名要求 emoji 时例外。
- **每种敌人和每个单位都有各自的剪影**，在游玩尺寸下可辨认：不同的轮廓，而不是同一形状换色或缩放。玩家要与它们全部区分开。
- **不是复制。** 点名的游戏用于指引方向；其角色、标志和确切美术仍归其所有者（简报中的 Avoid 行）。

## 形式

在简报的 Look 与 references 中各写一行：

- **Mood：** 用几个词概括卖点，以及画面给人的感受。
- **Camera and scale：** 视角、原生分辨率及其缩放规则（像素用整数倍）。
- **Shapes：** 玩家、危险物与世界的形状语言（圆润柔和、尖锐棱角、方块感）。
- **Values：** 玩家与危险物最亮或最暗，背景保持在较窄的明度范围内。
- **Palette：** 几种带角色的颜色（玩家、威胁、地面、点缀）与一种氛围，以及光与影的色相偏移（阴影偏冷、亮部偏暖，或此人自己的设定）。
- **Detail：** 细节放在哪里（面部、边缘、钩子），以及哪里不放（游玩区域后方）。
- **Rules：** 一种像素密度、一种描边规则、一种着色模型。
- **Signature：** 一个此处其他游戏都没有的细节：灯光辉光、纸张边缘、笔刷纹理。

## 要避免的失败

像素画仍开着平滑 · 镜头以亚像素移动 · 同一屏幕上有两种像素尺寸 · 描边跑在噪点网格上 · 未经筛选、没有角色分配的预设调色板。

## 各类型最受好评游戏中反复出现的做法

模型对每个类型约六款游戏（2022 至 2026）的解读，未经逐款核实：可供借鉴与组合的选项，绝不是展示给此人的菜单。

| 类型 | 反复出现的方向及示例 |
|---|---|
| 平台跳跃 | 有光照的 hi-bit 像素（*Animal Well*）；橡皮管卡通（*Pizza Tower*）；干净线条低多边形（*Neon White*）；正宗 NES 复古（*Shovel Knight*） |
| 动作 roguelite | 重墨神话绘画风（*Hades II*）；漫画矢量 2.5D（*Rogue Legacy 2*）；现代 16 位像素（*Dead Cells*）；明暗对照法（*Warm Snow*） |
| 幸存者类 | 哥特像素（*Vampire Survivors*）；高可读性矢量（*Brotato*）；2-bit 单色明暗对照（*20 Minutes Till Dawn*） |
| Roguelike 牌组构建 | 触感 CRT 抖动（*Balatro*）；诡异桌面游戏（*Inscryption*）；绘本纸艺（*Wildfrost*）；密集 GBA 像素（*Cobalt Core*） |
| 农场与休闲 | 90 年代动画像素（*Fields of Mistria*）；鲜艳热带低多边形（*Coral Island*）；柔和粉彩水粉 3D（*Slime Rancher 2*） |
| 钓鱼 | 哥特低多边形雾气（*DREDGE*）；3D 海面中的像素精灵（*Dave the Diver*）；lo-fi PS1（*WEBFISHING*） |
| 恐怖 | PS1 抖动软件渲染（*Signalis*、*Crow Country*）；脏旧 lo-fi VHS（*Lethal Company*、*Buckshot Roulette*）；幽闭极简（*Iron Lung*） |
| 解谜 | 正交极简（*Patrick's Parabox*）；清晰线条漫画（*Chants of Sennaar*）；手绘歪扭网格（*Baba Is You*） |
| 类银河战士恶魔城 | 手绘图像小说（*Nine Sols*）；巴洛克像素（*Blasphemous 2*）；明亮手绘 2D（*Hollow Knight*） |
| 塔防 | 干净低多边形立体模型（*Thronefall*）；高饱和 2.5D 卡通（*Kingdom Rush*、*Bloons TD 6*）；触感等距棋盘（*Isle of Arrows*） |
| 城市建造 | 写实历史感（*Manor Lords*）；柴油朋克木工（*Timberborn*、*Frostpunk*）；绘画风微缩立体模型（*Tiny Glade*） |
| 殖民地模拟 | 干净极简棋子（*RimWorld*）；手绘剖面（*Oxygen Not Included*）；低多边形中世纪木构（*Going Medieval*） |
| 射击 | 高对比 PS1 或 Quake（*ULTRAKILL*、*Dusk*）；厚实 2.5D 精灵（*Boltgun*）；体积感动态（*Helldivers 2*） |
| 竞速 | 等距风格化低多边形（*art of rally*）；高饱和 90 年代街机（*Horizon Chase 2*）；座舱写实（*Pacific Drive*） |
| 派对与社交 | 物理布娃娃可爱风（*Party Animals*）；平面矢量夸张漫画（*Among Us*）；混乱厨房纸艺（*Overcooked! 2*） |
| 叙事 | 石墨与木刻（*Slay the Princess*、*Pentiment*）；3D 立体模型上的漫画（*Citizen Sleeper*）；2.5D 体积像素（*Until Then*） |
| 放置 | 桌面伙伴（*Rusty's Retirement*）；高对比矢量舞台（*The Gnorp Apologue*）；逐步升级的拼贴（*Cookie Clicker*） |
| 自走棋 | 触感物品栏网格（*Backpack Battles*）；干净矢量动物（*Super Auto Pets*）；工业机甲立体模型（*Mechabellum*） |
| 战棋 | 光照 HD-2D（*Triangle Strategy*、*Songs of Conquest*）；赛璐璐漫画（*Tactical Breach Wizards*）；网格像素极简（*Into the Breach*） |
| 魂类 | 宏大黑暗奇幻（*Elden Ring*）；美好年代哥特（*Lies of P*）；高饱和卡通（*Another Crab's Treasure*） |
| 工厂 | 纯净几何虚空（*Shapez 2*）；脏旧 2D 柴油朋克（*Factorio*）；第一人称工业（*Satisfactory*） |
| 生存建造 | 带体积光的低多边形网格（*Valheim*）；体素砌体（*Enshrouded*） |
| 动作 RPG | 活的油画（*No Rest for the Wicked*）；哥特明暗对照（*Diablo IV*）；动画水彩赛璐璐（*Granblue Fantasy: Relink*） |
| 地牢爬行 | 火把照亮的砌体（*Dark and Darker*）；90 年代低多边形（*Lunacid*）；单色木刻（*Cryptmaster*） |
| 寻物与冒险 | 钢笔水墨涂鸦画布（*Hidden Folks*）；讽刺夸张漫画（*The Case of the Golden Idol*）；温馨粉彩平铺（*A Little to the Left*） |
| 怪物驯养 | 3D 场地上的高细节 2.5D 精灵（*Pokémon Black and White 2*）；优先采用此人点名的游戏 |

未列出的类型：取最接近的一行，加上此人的话语。
