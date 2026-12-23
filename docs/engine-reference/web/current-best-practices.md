# Web — 当前最佳实践

最后验证：2026-10-29 | 引擎：Web（Vite 8.3、TypeScript 7.0）

无论使用哪个库，每个浏览器游戏都必须做对的事情。模型知道这些 API 中的大部分；但它对围绕它们的规则理解有误。库页面：`threejs.md`、`phaser.md`、`pixijs.md`。

**等级：** **[S]** 有来源——在上述日期于所命名的原始来源中读到；**[M]** 在真实机器上实测；**[J]** 判断。

## 在每块屏幕上保持画布清晰

- 画布的绘图缓冲区大小是其 CSS 尺寸乘以 `devicePixelRatio`，否则在高密度屏幕上会模糊。根据 CSS 尺寸 × `devicePixelRatio` 设置 `canvas.width`/`height`，并按相同系数缩放绘制。**[S]** (1)
- 在画布上使用 `ResizeObserver` 在尺寸变化时重新测量。`devicePixelContentBoxSize` 在 Chrome、Edge 和 Firefox 中给出精确的设备像素，但**在 Safari 中不行**：回退到 `contentBoxSize` × `devicePixelRatio`。**[S]** (2)
- 像素艺术游戏渲染到一个小型固定缓冲区，并用画布上的 `image-rendering: pixelated` 将其放大（绘制时设置 `imageSmoothingEnabled = false`）。**[J]**

## 声音在用户手势之后才开始

- 在用户交互之前创建的 `AudioContext` 会以 `"suspended"` 状态启动；在输入处理程序中调用 `resume()`。**[S]** (3, 4)
- 只有这些事件授予激活：`keydown`（不含 Esc）、`mousedown`、**仅来自鼠标的** `pointerdown`、来自触摸或触控笔的 `pointerup`，以及 `touchend`。触摸的 `pointerdown` **不会**——在那里解锁音频在手机上会失败。`mousemove` 永远不会。**[S]** (5)
- 因此在 `pointerup`、`click` 或 `keydown` 中解锁一次，并显示一个“点击开始”屏幕，让第一次输入有地方可去。**[J]**

## 触摸、鼠标和触控笔

- 画布上的 `touch-action: none` 会阻止浏览器平移和缩放，从而让游戏获得指针事件。**[S]** (6)
- Pointer Events 在一个模型中覆盖鼠标、触摸和触控笔；使用它们而不是分开的鼠标和触摸处理程序。`setPointerCapture()` 在指针离开元素后仍将拖拽事件保留在该元素上。**[S]** (7, 8)

## 键盘

- `KeyboardEvent.code` 是物理按键（`KeyW` 在 AZERTY 键盘上是同一个键，即 Z 键），`key` 是产生的字符。移动读取 `code`；文本输入和显示的按键名称读取 `key`。**[S]** (9)

## 全屏和指针锁定

- `requestFullscreen()` 需要用户手势（瞬态激活）并返回一个 Promise。**[S]** (10)
- **iPhone Safari 无法让画布全屏**：该 API 仅在 iPad 上可用，带有一个无法隐藏的覆盖按钮，并且向下滑动会退出。请设计手机布局以适配可见视口。**[S]** (11)
- `requestPointerLock()` 需要用户手势。返回 Promise 是一项提议的规范变更，并非每个浏览器都实现：监听 `pointerlockchange` 和 `pointerlockerror`。`{ unadjustedMovement: true }`（原始鼠标输入）在 Chrome 和 Edge 88+（Linux 上不行）、Firefox 152+ 和 Safari 18.4+ 中可用。**[S]** (12, 11)

## 时间与隐藏的标签页

- `requestAnimationFrame` 在后台标签页和隐藏的 iframe 中暂停；其回调获得一个 `DOMHighResTimeStamp`。**[S]** (13)
- 隐藏期之后的第一帧具有巨大的增量。钳制增量（或运行固定步长并限制追赶），并在 `visibilitychange`（`document.visibilityState === 'hidden'`）时暂停。事件为 **[S]** (14)；钳制为 **[J]**。

## 游戏手柄

- `navigator.getGamepads()` 在用户按下手柄上的按钮之前返回空列表；监听 `gamepadconnected` 并在每一帧轮询手柄。**[S]** (15)

## 线程与共享内存

- `SharedArrayBuffer`（多线程 WebAssembly、某些物理和音频 worklet）需要安全且跨源隔离的页面：`Cross-Origin-Opener-Policy: same-origin` 和 `Cross-Origin-Embedder-Policy: require-corp`（或 `credentialless`）。检查 `window.crossOriginIsolated`。**[S]** (16, 17)
- itch.io 有一个可选的“SharedArrayBuffer support”复选框（Embed Options、Frame Options）。开启后，游戏 itch.io 页面内的 iframe（例如评论中的 YouTube 视频）将无法加载。**[S]** (18) —— 这是 itch.io 的公告，而非其 HTML5 文档。

## WebGPU

- `navigator.gpu` 仅存在于安全上下文中。默认随 Chrome 和 Edge 113+（Windows、macOS、ChromeOS）、Chrome Android 121+、Windows 上的 Firefox 141+ 以及 Safari 26 发布；Linux 仍在推进中。保留一条 WebGL 路径。**[S]** (19, 20)
- 未验证：无头 Chrome 中的 WebGPU。需要它的检查会报告 NOT ASSESSED。

## 从磁盘打开构建（`file://`）

- 从 `file://` 打开的页面会运行经典脚本和内联模块脚本，但 Chrome 拒绝从文件加载的模块脚本以及对本地文件的 `fetch()`。**[M]**（Chrome，2026-10-29）MDN：CORS 需要 `http`/`https`，并且浏览器给本地文件一个不透明源。**[S]** (21)
- 因此 Vite 的常规构建（一个模块脚本文件）无法从磁盘运行；单文件构建（`vite-plugin-singlefile`，全部内联）可以。检查会打开那一个。资源必须在代码中导入以便内联：该插件不会内联 `public/` 文件夹。**[S]** (22)
- `vite.config.ts` 中的 `base: './'` 使文件夹构建可从任意路径运行，包括 itch.io。**[J]**

## 来源

1. https://developer.mozilla.org/en-US/docs/Web/API/Window/devicePixelRatio（“Correcting resolution in a canvas”）
2. https://developer.mozilla.org/en-US/docs/Web/API/ResizeObserverEntry/devicePixelContentBoxSize ；兼容性：github.com/mdn/browser-compat-data `api/ResizeObserverEntry.json`
3. https://developer.chrome.com/blog/autoplay（Web Audio 说明）
4. https://developer.mozilla.org/en-US/docs/Web/Media/Guides/Autoplay
5. https://html.spec.whatwg.org/multipage/interaction.html（激活触发输入事件）
6. https://developer.mozilla.org/en-US/docs/Web/CSS/touch-action
7. https://developer.mozilla.org/en-US/docs/Web/API/Pointer_events
8. https://developer.mozilla.org/en-US/docs/Web/API/Element/setPointerCapture
9. https://developer.mozilla.org/en-US/docs/Web/API/KeyboardEvent/code
10. https://developer.mozilla.org/en-US/docs/Web/API/Element/requestFullscreen
11. github.com/mdn/browser-compat-data `api/Element.json`
12. https://developer.mozilla.org/en-US/docs/Web/API/Element/requestPointerLock
13. https://developer.mozilla.org/en-US/docs/Web/API/Window/requestAnimationFrame
14. https://developer.mozilla.org/en-US/docs/Web/API/Document/visibilitychange_event
15. https://w3c.github.io/gamepad/ ；https://developer.mozilla.org/en-US/docs/Web/API/Gamepad_API
16. https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/SharedArrayBuffer
17. https://developer.mozilla.org/en-US/docs/Web/API/Window/crossOriginIsolated
18. https://itch.io/t/2025776/experimental-sharedarraybuffer-support
19. https://developer.mozilla.org/en-US/docs/Web/API/WebGPU_API
20. https://web.dev/blog/webgpu-supported-major-browsers
21. https://developer.mozilla.org/en-US/docs/Web/HTTP/CORS/Errors/CORSRequestNotHttp
22. https://github.com/richardtallent/vite-plugin-singlefile（README、Caveats）
