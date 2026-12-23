# 运行与观察

任何关闭会改变玩家可见内容的故事的技能所共用的流程。由 `/dev-story`（阶段 6）和 `/story-done`（阶段 3）使用。
**解析检查不是运行，没人看过的故事不能关闭。**
本文件说明如何去看。

`.claude/docs/coding-standards.md` 是故事需要*什么*证据的权威依据。本文件是*产出*其中视觉部分证据的流程。

## 规则

每个改变了玩家可观察内容的故事都必须在**关闭前启动并观察**，且观察结果必须是保存在 `production/qa/evidence/` 中的**留存截图**。编译证明代码能加载。测试证明逻辑。两者都不能证明文字能放进框里。

智能体可以看图像：Claude Code 的 `Read` 工具能渲染 PNG。整个问题在于无人值守地从引擎中取出画面，而每个受支持的引擎都有原生的方式。

## 流程

1. **以窗口模式启动**，使用固定分辨率——除非项目另有说明，否则为 `1280x720`——使用 `project.yaml` 中的 `commands.run`。绝不要使用 headless / batch / null-RHI 标志：它们的存在是为了*跳过*渲染。唯一的例外是浏览器游戏：无头 Chrome 和 Edge 会渲染真实帧（见下方 Web 行）。
2. **直接启动到故事所触及的场景或地图。** 只能通过主菜单和三次点击才能到达的功能，是这次运行无法到达的功能。故事应当这样编写：其界面可通过启动参数（场景路径、地图 URL、`--scene` 标志）到达。
3. **等待、捕获、退出。** 让引擎渲染真实帧——60 帧是安全下限——捕获一帧，然后退出。各引擎的机制见下文。
4. **查看。** 用 `Read` 读取 PNG。将屏幕上的内容与验收标准进行对比。文字被裁剪、面板溢出、元素缺失、颜色错误——这些都是缺陷，而这是唯一能发现它们的步骤。
5. **留存。** 直接捕获到故事的证据文件夹，这样无需复制：`mkdir -p production/qa/evidence/[story-slug]`，然后将 `production/qa/evidence/[story-slug]/[NN]-[what-it-shows].png` 作为捕获路径传入（Godot 会在名称后加上帧号）。`[story-slug]` 是故事文件名去掉 `.md`：`production/epics/core/story-003-light-pickup.md` 对应 `story-003-light-pickup`。在证据文档中引用该图像。截图后丢弃的截图只是断言，不是证据。在它旁边，为它所证明的文件打上时间戳：
   `bash .claude/scripts/review-receipts.sh hash <each file the story changed> > production/qa/evidence/[story-slug]/stamp.txt`。
   之后对其中任一文件的编辑就会显示证据比代码更旧。
6. **报告**实现摘要中的一行 `Run result:`——词汇见下文。

## 各引擎

| `engine.name` | 启动 | 捕获 | 输出位置 | 绝不使用 | 需要的脚手架 |
|---|---|---|---|---|---|
| Godot 4 | `godot --path . --windowed --resolution 1280x720 <scene>.tscn` | `--write-movie <path>.png --quit-after <N>` | 给定路径旁边，`<name>00000000.png` … | `--headless` | **无** |
| Unity 6 | 构建好的播放器 `.exe -screen-width 1280 -screen-height 720 -screen-fullscreen 0 --scene <Name>` | 从引导脚本调用 `ScreenCapture.CaptureScreenshot(<abs path>)` | 你传入的绝对路径 | `-batchmode`、`-nographics` | 一个 MonoBehaviour |
| Unreal 5 | `MSYS_NO_PATHCONV=1 "<UE root>/Engine/Binaries/Win64/UnrealEditor.exe" "$(pwd -W 2>/dev/null || pwd)/<Game>.uproject" <MapURL> -game -windowed -ResX=1280 -ResY=720` | `HighResShot 1280x720 filename=<abs path>` 控制台命令 | 你传入的路径（否则为 `Saved/Screenshots/WindowsEditor/`） | `-nullrhi`、单独使用 `-unattended` | 一个 actor 或 `-ExecCmds` |
| Web（浏览器游戏） | `bash .claude/scripts/page-shot.sh <page>.html <path>.png --query <state>`；Web 项目的页面是 `dist-single/index.html`，在 `npm run build:single` 之后 | 同一条命令：无头 Chrome、Edge 或 Chromium | 你传入的路径 | `commands.run`（开发服务器） | **无** |

### Web——无头 Chrome 或 Edge

```
bash .claude/scripts/page-shot.sh index.html production/qa/evidence/shop-panel/01-shop-open.png --query scene=shop --wait 2000
```

**Web 项目（`engine.name: Web`）**从它的单文件构建中截图，绝不从开发服务器截图（`commands.run` 永不退出）：先 `npm run build:single`，然后 `page-shot.sh dist-single/index.html <path>.png --query <state>`。从磁盘打开的页面无法加载文件夹构建的模块脚本；单文件将所有内容内联。一次性项目按其原样从自己的 `index.html` 截图。没有 `build:single` 的现有项目（`/setup-engine web`，W1）从自己构建的 `index.html` 截图，并加上 `--file-access`，这样它的模块脚本以及自身的图像和数据加载都能从磁盘工作；如果构建要求从根目录获取文件（`/assets/…`，Vite 的默认 `base`），它仍然无法从磁盘运行，那种情况就是 `NOT VERIFIED`。

无头模式在这里允许，且仅在这里允许：无头浏览器用其真实渲染器绘制页面，而引擎的无头模式会换上一个虚拟渲染器。`--wait` 是截图前的页面时间，所以 2000 是两秒的游玩时间。脚本会在图片旁边打印页面的控制台输出和一个 `uncaught` 计数；找不到浏览器时它会打印 `not_assessed`，即 `NOT VERIFIED`。通过地址到达状态（`--query scene=shop`）。浏览器会在截图前一刻将窗口设置为最终尺寸：只绘制一次的页面必须在 `resize` 时再次绘制，否则图片是空白的。WebGL 使用机器的 GPU；`--software` 用软件（SwiftShader）绘制，无论有无 GPU 都一样，自检的运行使用的就是它。在软件模式下，每帧都绘制的 3D 页面大约慢四十倍。`--profile <dir>` 保留浏览器配置文件，这样第二次运行能找到页面保存的内容。一次性项目的小检查以这种方式播放几个脚本按键（`/prototype`），是几分钟的短运行；游戏玩起来如何是人的检查，不是无头模式的检查。

### Godot 4——零脚手架

```
godot --path . --windowed --resolution 1280x720 --write-movie shots/shop.png --quit-after 60 res://scenes/shop.tscn
```

`--write-movie` 是 Movie Maker 模式：以 `.png` 为目标时它会写出帧序列，`--quit-after` 设置帧数。文件名带有 **8** 位零填充数字——`shop00000000.png` 到 `shop00000059.png`——所以取最后一张；一个 `shop.wav` 会落在它们旁边。`--fixed-fps` 会自动应用。场景路径是位置参数；任何 `.tscn` 都可以直接启动，这就是满足步骤 2 的方式。帧按项目的视口尺寸（`display/window/size/viewport_width` 和 `_height`，未设置时为 1152x648）录制，而不是按 `--resolution`，后者只设置窗口大小；日志中的 `recording movie in <W>×<H>` 行会说明是哪一个。下面基于触发的捕获替代方案按窗口尺寸保存。

基于触发的捕获替代方案，用于场景启动无法到达的状态：一个 autoload，在所需条件满足时执行
`await RenderingServer.frame_post_draw`，然后
`get_viewport().get_texture().get_image().save_png(path)`，然后
`get_tree().quit()`。

### Unity 6——一个 MonoBehaviour

`-batchmode` 不显示任何内容，所以运行要么是**构建好的播放器**，要么是编辑器在播放模式下。播放器是稳健的路径：

```
Builds/Win64/Game.exe -screen-width 1280 -screen-height 720 -screen-fullscreen 0 --scene Shop --screenshot C:/abs/path/shop.png --after 60
```

`-screen-*` 是 Unity 自己的播放器参数。`--scene`、`--screenshot` 和 `--after` 是**你的**，由下面的脚本读取。模板不附带它：第一次有 Unity 故事需要截图时，`/dev-story` 会请求将其原样写入 `Assets/Scripts/ScreenshotOnArg.cs`。它不需要编辑场景——它会自行启动，并且除非播放器以 `--screenshot` 启动，否则什么也不做：

```csharp
using System.Collections;
using UnityEngine;
using UnityEngine.SceneManagement;

// Run-and-observe capture: Game.exe --scene Shop --screenshot C:/abs/shop.png --after 60
public class ScreenshotOnArg : MonoBehaviour
{
    [RuntimeInitializeOnLoadMethod(RuntimeInitializeLoadType.AfterSceneLoad)]
    static void Boot()
    {
        if (Arg("--screenshot") == null) return;
        var go = new GameObject(nameof(ScreenshotOnArg));
        DontDestroyOnLoad(go);
        go.AddComponent<ScreenshotOnArg>();
    }

    static string Arg(string name)
    {
        var args = System.Environment.GetCommandLineArgs();
        for (int i = 0; i < args.Length - 1; i++)
            if (args[i] == name) return args[i + 1];
        return null;
    }

    IEnumerator Start()
    {
        var scene = Arg("--scene");
        if (!string.IsNullOrEmpty(scene)) yield return SceneManager.LoadSceneAsync(scene);
        int after = int.TryParse(Arg("--after"), out var n) ? n : 60;
        for (int i = 0; i < after; i++) yield return null;
        yield return new WaitForEndOfFrame();
        ScreenCapture.CaptureScreenshot(Arg("--screenshot"));
        for (int i = 0; i < 3; i++) yield return null;   // the file is written after the frame
        Application.Quit();
    }
}
```

传入**绝对**路径——相对基准在编辑器和播放器之间不同。`--scene` 必须在构建设置中。先构建播放器在小项目上花费 1–3 分钟；这是查看你所发布的东西而不是编辑器的代价。

### Unreal 5——一个 actor，或 `-ExecCmds`

```
MSYS_NO_PATHCONV=1 timeout 60 "<UE root>/Engine/Binaries/Win64/UnrealEditor.exe" "$(pwd -W 2>/dev/null || pwd)/Game.uproject" /Game/Maps/Shop -game -windowed -ResX=1280 -ResY=720
```

那一行是 Windows 的。在 Linux 上，相同的参数传给
`"<UE root>/Engine/Binaries/Linux/UnrealEditor"`（不需要 `MSYS_NO_PATHCONV`）；在 macOS 上 Epic 只记录了 `UnrealEditor.app` 包，所以从编辑器或你已确认的命令运行地图（见 `docs/engine-reference/unreal/current-best-practices.md` 的 "Command Line"）。

`-game` 独立运行，不带编辑器 UI。地图是**紧跟在 `.uproject` 之后的位置 URL**——不是控制台命令。**在 Windows 上必须加 `MSYS_NO_PATHCONV=1` 前缀：** Claude Code 在 Git Bash 中运行命令，它会把任何以 `/` 开头的参数重写为 Windows 路径，所以 `/Game/Maps/Shop` 到达引擎时变成 `C:/Program Files/Git/Game/Maps/Shop`，游戏会停在一个没人能看到的 "map not found" 对话框上。或者通过 `-ExecCmds="open /Game/Maps/Shop"` 传入地图，它不会被转换。**项目路径必须是绝对路径**——设置了 `MSYS_NO_PATHCONV` 后，只有 `$(pwd -W 2>/dev/null || pwd)` 能给出绝对路径：相对的 `Game.uproject` 找不到，启动会永远等待一个错误对话框（在 5.7 上验证过）。这一行没有 `-unattended`，所以每个失败都是一个没人点击的对话框：始终在 `timeout` 下运行它。捕获是 `HighResShot` 控制台命令，可以由开发 actor 触发（在 BeginPlay 上短暂延迟后执行 `Execute Console Command`，然后 `quit`），也可以从启动行触发：

```
-ExecCmds="HighResShot 1280x720 filename=C:/abs/path/shop.png"
```

尺寸（或像 `2` 这样的倍数）在 `filename=` **之前**：单独使用 `HighResShot filename=…` 会被当作错误输入拒绝，什么也不保存。没有 `filename=` 时，文件落在 `Saved/Screenshots/WindowsEditor/`。**不要把 `Quit` 放在同一个 `-ExecCmds` 列表中**——它会在同一帧运行，在文件写入之前，磁盘上什么也不留。`-ExecCmds` 没有延迟，所以让 `timeout` 结束启动（退出码 124 是预期的），并检查文件是否存在；开发 actor 可以改为等待一秒，然后 `quit`。Blueprint 节点 `Take High Res Screenshot` 仅限编辑器，在 `-game` 启动中不起作用。

### 任何引擎——操作系统捕获回退

在 Windows 上，使用 `System.Drawing` 的 PowerShell 可以 `CopyFromScreen` 到位图并保存。它需要可见的桌面且游戏窗口在最上层，并且它捕获那里的一切——无法告诉它"商店面板"。当引擎原生路径不可用时使用它，并在运行结果中说明。没有显示器的 Linux CI 需要在启动前加 `xvfb-run`；`--headless` 不是替代品。在 Claude Code 的沙箱内 `xvfb-run` 也会失败：见下文。

### 在 Claude Code 的沙箱内（Linux、WSL2）

开启 Claude Code 的沙箱后，Linux 或 WSL2 上的 shell 命令无法打开 Unix socket，而游戏窗口需要它才能到达屏幕。Godot 会以 `Unable to create DisplayServer, all display drivers failed` 停止，引擎的窗口同样被拒绝，Chrome 会以 `socket() failed: Operation not permitted` 停止。那是沙箱，不是游戏。

- **引擎：** 在沙箱外重新运行那一次启动（Bash 工具的 `dangerouslyDisableSandbox`）。Claude Code 会先询问你，就像任何沙箱外的命令一样；其他一切仍留在沙箱内。被拒绝，或通过 `allowUnsandboxedCommands: false` 关闭：
  `Run result: NOT VERIFIED — the sandbox refused the game's window`。
- **网页：** `page-shot.sh` 会回退到无头 shell，它能在沙箱内运行。找不到时，它的 `not_assessed` 行会说明：在沙箱外安装一次，因为它会装到你的主文件夹：
  `npx playwright install chromium-headless-shell`。然后再次截图。

## `Run result:` 行

实现摘要中恰好是三种形式之一：

- **`Run result: OBSERVED — <what was on screen, one line>`** 并附上留存路径。*"商店面板渲染，全部 6 个槽位在画面内，720p 下价格清晰可读——`production/qa/evidence/shop-panel/01-shop-open.png`。"*
- **`Run result: NOT VERIFIED — <reason>`**。找不到引擎二进制文件、`commands.run` 未设置、启动崩溃、截图为空。在默认门禁级别下，对于 Visual/Feel 和 UI 故事，这是一个**阻塞项**，不是备注——没人看过的故事不能关闭。在显式的 `testing.strict.visual`/`.ui: false` 下，它会被记录，故事可以在 `## Completion Notes` 中留下缺口的情况下关闭。
- **`Run result: N/A — <reason>`**，仅用于确实没有任何可观察内容的故事——纯数据迁移、没有界面的存档格式变更。说明原因。"这是一个 Logic 故事"不是理由：伤害公式在屏幕某处有一个数字。

在 `qa.level: minimal` 下运行**不会被豁免**。测试在那里被豁免；查看不会。它是流水线中最便宜的验证，也是其缺失会导致一个测试充分但看起来错误的游戏的那一项。

## 静态图能显示和不能显示的内容

**能：** 布局、裁剪、溢出、存在性、对齐、颜色、可读性、正确的屏幕是否出现。已发布的视觉缺陷实际上就在这里。

**不能：** 时序、响应性、重量感、动画曲线、音频同步——Visual/Feel 的"手感"那一半。Godot 的 `--write-movie` 给出帧序列；其他引擎需要操作系统视频捕获。手感在 `/team-qa` 中仍由人检查。说明截图覆盖的是哪一半。

## 到达状态

标题画面的截图不能验证关于深度 2 的任何东西。要么直接启动场景/地图（Godot 场景参数、Unreal 地图 URL、Unity `--scene`），要么给引导程序一个设置状态的调试参数（`--gold=500 --depth=2`）。编写故事时使其界面能通过其中一种方式到达；不能到达的故事就是每次都会被标记为 `NOT VERIFIED` 的故事。

## 查找引擎

这三个引擎在 Windows 上都不会安装到 `PATH`。`project.yaml` 中的 `engine.path` 是编辑器所在的位置；在得出"这台机器上没有引擎"的结论之前先解析它。路径缺失不等于引擎缺失。

---

*上述命令在 Windows 上使用 Godot 4.6.1（gdUnit4 6.1.3）运行过，Godot 的那些又在 4.7.2（gdUnit4 6.2.2）上运行过，还有 Unity 6000.3.23f1 和 Unreal Engine 5.7；Unreal 的 Linux 和 macOS 说明来自 Epic 的文档。`docs/engine-reference/<engine>/` 是项目固定的权威依据；在信任这里任何带版本限定的说法之前先检查它。*
