# Web — 破坏性变更

最后验证：2026-10-29 | 工具链：Vite 8.3、TypeScript 7.0、Vitest 5.0、Playwright 1.64

模型训练之后（大约 Vite 6、TypeScript 5.8、Vitest 3.1、Playwright 1.52）Web 工具链发生了哪些变化。各库有各自的页面：`threejs.md`、`phaser.md`、`pixijs.md`。

**等级：** **[S]** 有来源——在上述日期于所注明的原始来源中读到；**[M]** 在真实机器上实测；**[J]** 判断，并非来源所述。

## Vite 6 → 7（2025-06-24）

- Node 20.19+ 或 22.12+；Node 18 已不再支持。**[S]** (1)
- 默认 `build.target` 为 `'baseline-widely-available'`（原为 `'modules'`），每个大版本都会提高。**[S]** (1)
- Sass 旧版 API 支持与 `splitVendorChunkPlugin` 已移除。**[S]** (1)

## Vite 7 → 8（2026-03-12 — 高风险）

Vite 8 使用 **Rolldown** 打包，使用 **Oxc** 进行转换和压缩，取代了 Rollup 和 esbuild。Node 范围与 Vite 7 相同。**[S]** (2, 3)

| 领域 | 旧 | Vite 8 | |
|------|-----|--------|---|
| 构建选项 | `build.rollupOptions`、`worker.rollupOptions` | `build.rolldownOptions`、`worker.rolldownOptions` | **[S]** |
| JS 转换 | `esbuild: {…}` | `oxc: {…}`（`esbuild` 已弃用，会自动转换；`esbuild.supported` 在 Oxc 中没有对应项） | **[S]** |
| 依赖优化器 | `optimizeDeps.esbuildOptions` | `optimizeDeps.rolldownOptions`（旧项已弃用，会自动转换） | **[S]** |
| JS 压缩 | esbuild | Oxc；`build.minify: 'esbuild'` 已弃用且需要安装 `esbuild`。`esbuild.drop` → `build.rolldownOptions.output.minify.compress.drop*`；不支持属性混淆 | **[S]** |
| CSS 压缩 | esbuild | Lightning CSS；`build.cssMinify: 'esbuild'` 可切回 | **[S]** |
| 分块 | `output.manualChunks` | 对象形式已移除；函数形式已弃用；改用 Rolldown 的 `codeSplitting` | **[S]** |
| CJS `default` 导入 | 不一致 | 统一规则；`legacy.inconsistentCjsInterop: true` 暂时恢复旧行为 | **[S]** |
| UMD/IIFE 中的 `import.meta.url` | 有 polyfill | `undefined` | **[S]** |
| 输出格式 | `system`、`amd` | Rolldown 不支持 | **[S]** |
| 插件 | `transformWithEsbuild` | `transformWithOxc`（esbuild 现在是可选依赖） | **[S]** |
| 错误 | — | `build()` 抛出 `BundleError`；读取其 `.errors` | **[S]** |
| 原生装饰器 | 由 esbuild 降级 | Oxc 尚未降级它们 | **[S]** |

- 默认浏览器目标提高：Chrome 和 Edge 107 → 111，Firefox 104 → 114，Safari 16.0 → 16.4。**[S]** (3)
- `rolldown-vite` 是 Vite 7 基于 Rolldown 的预览版；使用它的项目直接升级到 `vite@^8`。**[S]** (3)
- Vite 8.1–8.3 的变更日志中没有列出破坏性变更。8.1 将 `server.hmr` 的 WebSocket 选项（`protocol`、`host`、`port`、`path`、`clientPort`、`timeout`、`server`）移至 `server.ws`；旧选项已弃用但仍会同步。`server.hmr` 保留 `overlay`。**[S]** (4, 11)
- `vite-plugin-singlefile` 2.3 支持 Vite 8（peer 为 `^8.0.0`；其 `rollup` peer 为可选）。**[S]** (npm)

## TypeScript 5.x → 6.0（2026-03-23）与 7.0（2026-07-08 — 高风险）

**7.0 是原生编译器**（移植到 Go）：`typescript` 包现在提供各平台二进制文件和 `tsc` 可执行文件，且**没有 `tsserver`，也没有 JavaScript API**。在 6.0 上能干净编译的代码（不使用 `ignoreDeprecations`）在 7.0 上编译结果相同；6.0 中弃用的内容，7.0 会作为硬错误拒绝。**[S]** (5, npm)

新默认值（6.0 引入，7.0 保留）：**[S]** (5, 6)

- `strict: true`；`module: esnext`；`target` = 最新的稳定 ES 版本。
- `types: []` — 不再自动引入全局 `@types` 包。请显式列出：`"types": ["node"]`，或 `["*"]` 以恢复旧行为。Vite 的客户端类型需要 `"types": ["vite/client"]`。默认值 **[S]**，Vite 那一行 **[J]**。
- `rootDir: ./`（tsconfig 所在文件夹）——代码位于 `src/` 且需要输出的项目应设置 `"rootDir": "./src"`。
- `noUncheckedSideEffectImports: true` — 裸 `import './style.css'` 必须能解析。`libReplacement: false`。`stableTypeOrdering` 始终开启。

7.0 中的错误（6.0 中已弃用）：**[S]** (5)

- `target: es5`；`downlevelIteration`；`moduleResolution: node`/`node10`/`classic`（改用 `bundler` 或 `nodenext`）；`module: amd`/`umd`/`system`/`none`（改用 `esnext` 或 `preserve`）；`outFile`；`baseUrl`（让 `paths` 相对于项目根目录）；`esModuleInterop` 或 `allowSyntheticDefaultImports` 设为 `false`；`alwaysStrict: false`。
- 用于命名空间的 `module Foo {}`；`import … asserts {…}`（改用 `with`）。
- 在含有 `tsconfig.json` 的文件夹中运行 `tsc file.ts`，除非使用 `--ignoreConfig`。
- 在通过 JSDoc 检查的 `.js` 文件中：`@enum`、`@class` 构造函数、Closure 函数类型（`function(string): void`）、后缀 `!` 和裸 `?` 类型不再被理解。

当工具需要 JavaScript API 时（typescript-eslint、Vue/Svelte/Astro/MDX 工具链、Angular 模板）：留在 6.0，或两者都安装 — **[S]** (5)

```json
"devDependencies": {
  "@typescript/native": "npm:typescript@^7.0.2",
  "typescript": "npm:@typescript/typescript6@^6.0.2"
}
```

这样 `npx tsc` 运行 7.0，其他工具导入 6.0（`tsc6` 是它的 CLI）。Vite 本身从不做类型检查：它只剥离类型，因此 `tsc --noEmit` 才是类型检查。**[J]** TypeScript 7.0.2 的 `tsc --noEmit`，配合 Web 模板的 `tsconfig.json`（`moduleResolution: bundler`、`types: ["vite/client"]`），在干净代码上退出码为 0，在类型错误或语法错误时退出码为 1，并指出文件名和行号（`error TS2322`、`error TS1109`）。**[M]**（Windows，2026-10-29）

## Vitest 3 → 4（2025-10-22）与 4 → 5（2026-09-03 — 高风险）

Vitest 5 需要 **Node 22.12+** 和 Vite 6.4+。**[S]** (7)

Vitest 4：**[S]** (8)

- `workspace` → `projects`，写在 `vitest.config.ts` 中（不再使用单独文件）。
- 浏览器模式已稳定。provider 是单独的包且为对象：来自 `@vitest/browser-playwright` 的 `provider: playwright({…})`（原为字符串 `'playwright'`）；不再直接安装 `@vitest/browser`。
- `coverage.all` 和 `coverage.extensions` 已移除：只报告测试加载的文件；设置 `coverage.include` 以报告其余文件。
- 默认 `exclude` 仅为 `node_modules` 和 `.git`（不再包含 `dist/`），因此请设置 `include` 或 `test.dir`。
- `maxThreads`/`maxForks` → `maxWorkers`；`poolOptions` 已移除（选项位于顶层）；`singleThread` → `maxWorkers: 1, isolate: false`。
- 作为第三个参数的测试选项已移除：`test(name, { retry: 2 }, fn)`。
- `poolMatchGlobs`、`environmentMatchGlobs` → `projects`；`deps.inline` 等 → `server.deps.*`；`basic` reporter 已移除。

Vitest 5：**[S]** (7, 9)

- `clearMocks` 默认为 `true`：每个测试前都会清除 mock 调用历史。
- 未 await 的 `expect(p).resolves` / `.rejects` 会使测试失败。
- `expect.poll` 超时时失败。
- 在函数或 `describe` 内使用 `vi.mock`、`vi.unmock`、`vi.hoisted` 会抛出异常；请放在顶层。
- 不再在父文件夹中查找配置；请传入 `--config`。
- 报告和附件写入项目根目录下的单个 `.vitest/` 文件夹（请将其加入 gitignore）；JSON 和 JUnit reporter 将文件写入该处而非 stdout，HTML reporter 接受 `outputDir`。
- `test.sequential`、`describe.sequential` 已移除；`bench` 是测试上下文 fixture，而非导入。
- `vite` 是 peer 依赖：Yarn 用户需自行添加。
- 已移除的入口点：`vitest/coverage`、`vitest/reporters`（→ `vitest/node`）、`vitest/environments`、`vitest/snapshot`（→ `vitest/runtime`）、`vitest/runners`、`vitest/suite`。
- 浏览器 locator 默认严格；`browser.api` → 顶层 `api`。

## Playwright 1.53 → 1.64

大多是新增功能。测试作者容易踩到的点：**[S]** (10)

- **1.53：** `page.route()` 及类似方法中的 URL glob 不再支持 `?` 和 `[]`（改用 RegExp）；`route.continue()` 忽略 `Cookie` 头。
- **1.54：** 移除 Node 16，弃用 Node 18；移除 `-gv` CLI 选项（`--grep-invert`）。
- **1.57：** 捆绑的浏览器是 Chrome for Testing 构建：有界面模式使用 `chrome`，无头模式使用 `chrome-headless-shell`。`page.accessibility` 已移除（改用 Axe）。
- **1.58：** `_react` 和 `_vue` 选择器、`:light` 后缀以及 `devtools` 启动选项已移除（`args: ['--auto-open-devtools-for-tabs']`）。
- **1.60：** `videosPath`/`videoSize` 已移除（改用 `recordVideo`）；`Locator.ariaRef()` 已移除。
- **1.62：** 无头模式下剪贴板与操作系统隔离；移除 Debian 11。
- **1.63：** 移除 Ubuntu 20.04。
- **1.64：** 设备描述符会设置 `screen`（媒体查询看到的是模拟屏幕；设置 `screen: undefined` 可退出）；隐藏 iframe 中的元素被视为隐藏；`updateSnapshots` 的未设置模式现在称为 `'default'`。
- WebKit 移除了 macOS 13（1.58）和 macOS 14（1.59）。

## 来源

1. https://vite.dev/blog/announcing-vite7（来源：github.com/vitejs/vite `docs/blog/announcing-vite7.md`）
2. https://vite.dev/blog/announcing-vite8
3. https://vite.dev/guide/migration（从 v7 迁移）
4. https://github.com/vitejs/vite/blob/main/packages/vite/CHANGELOG.md
5. https://devblogs.microsoft.com/typescript/announcing-typescript-7-0/
6. https://devblogs.microsoft.com/typescript/announcing-typescript-6-0/
7. https://vitest.dev/guide/migration（迁移到 Vitest 5.0）
8. https://v4.vitest.dev/guide/migration（迁移到 Vitest 4.0）
9. https://vitest.dev/blog/vitest-5
10. https://playwright.dev/docs/release-notes（来源：github.com/microsoft/playwright `docs/src/release-notes-js.md`）
11. https://vite.dev/config/server-options（`server.hmr`、`server.ws`）

npm：`registry.npmjs.org/<package>`（版本、日期、`bin`、`engines`、peer）。
