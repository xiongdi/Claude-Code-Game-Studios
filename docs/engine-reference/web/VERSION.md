# Web — 版本参考

`engine.name: Web` 并非单一引擎，而是一套工具链加上游戏所添加的任何库。本文件固定了 Web 模板所使用的版本；游戏实际使用的库从其 `package.json` 中读取，绝不从某个设置中读取。

| 字段 | 值 |
|-------|-------|
| **引擎** | Web（Vite + TypeScript；默认使用 Canvas 2D 和 Web Audio） |
| **`engine.version`** | 来自 `package.json` 的打包器版本（新项目为 Vite） |
| **固定时已安装** | 按项目而定——由项目的锁文件决定；参见“已安装版本差距警告” |
| **项目固定日期** | 2026-10-29 |
| **文档最后验证日期** | 2026-10-29（本文件夹中的每一页） |
| **LLM 知识截止日期** | 2025 年 5 月 |

## 固定版本

精确版本，每个版本均在固定日期前至少两周发布。Web 模板的 `package.json`（`.claude/engines/web/scaffold/`）恰好固定这些版本，并提交其锁文件；此处有变更时，那里也会随之变更。模板不含库，因此它固定前五个；各起始模板（`.claude/engines/web/starters/`）从本表中固定各自的库，每个都有自己的锁文件。

| 包 | 固定版本 | 发布日期 | 该主版本的首次发布 | Node |
|---------|--------|-----------|-----------------------------|------|
| `vite` | 8.3.4 | 2026-10-08 | 8.0.0，2026-03-12 | `^20.19 \|\| >=22.12` |
| `typescript` | 7.0.2 | 2026-07-08 | 7.0.2（首个稳定版），2026-07-08 | `>=16.20` |
| `vitest` | 5.0.5 | 2026-10-15 | 5.0.0，2026-09-03 | `^22.12 \|\| ^24 \|\| >=26` |
| `@playwright/test` | 1.64.1 | 2026-10-14 | 1.64.0，2026-10-07 | `>=20` |
| `vite-plugin-singlefile` | 2.3.3 | 2026-04-17 | 2.0.0，2024-02-11 | `>18`（peer：Vite `^5.4.21 \|\| ^6 \|\| ^7 \|\| ^8`） |
| `three` | 0.186.1 | 2026-09-24 | r186（0.186.0），2026-09-08 | — |
| `@types/three` | 0.186.0 | 2026-09-11 | — | — |
| `phaser` | 4.2.1 | 2026-07-09 | 4.0.0，2026-04-10 | — |
| `pixi.js` | 8.22.0 | 2026-10-01 | 8.0.0，2024-03-05 | — |

- **整套的 Node 版本：** `^22.12 || ^24 || >=26`——即 Vitest 5 的范围，它位于 Vite 8 和 Playwright 的范围之内。
- **TypeScript 回退版本：** `typescript` 5.9.3（2025-09-30），用于需要 7.0 未提供的 JavaScript 编译器 API 的工具（`breaking-changes.md`）。
- **three.js 类型：** `three` 不附带类型声明；`@types/three` 附带，其版本与 three.js 发布版本相匹配。
- **一次性原型使用相同的 three.js。** 不带引擎的 `/prototype` 会将 three.js 0.186.1 打包进一个普通脚本（`.claude/scripts/vendor-three.sh`、`.claude/skills/prototype/references/one-shot-files.md`），因此一个成长为 Web 项目的一次性原型会保留其 three.js 版本。两者需一同更改。

来源：npm 注册表（`registry.npmjs.org/<package>`：`time`、`engines`、`peerDependencies`、`types`），读取于 2026-10-29。**[S]**——有来源：于该日期从一手来源读取。以下风险等级为判断 **[J]**。

## 知识差距警告

2025 年 5 月是工作室所运行的所有模型的下限：更新的模型可能知道得更多，但请先查阅本文件夹。

训练数据截止于 2025 年 5 月的模型所见的 npm 最新版本约为 Vite 6.3、TypeScript 5.8、Vitest 3.1、Playwright 1.52、three.js r176、Phaser 3.88 和 PixiJS 8.9。上述每个固定版本都更新，且其中几个是带有破坏性变更的新主版本，模型对此并不知晓：Vite 7 和 8（Rolldown 取代 Rollup 和 esbuild）、TypeScript 6 和 7（更改了默认值；原生编译器，无 JavaScript API）、Vitest 4 和 5，以及 Phaser 4（重写的渲染器）。在编写配置或库调用之前，请阅读 `breaking-changes.md` 以及该库的页面。

## 已安装版本差距警告

本文件是模板的固定版本，而非项目的。由模板创建的项目在有人升级之前与之匹配；通过 `/setup-engine web` 设置的现有 Web 项目保留其自身版本，这些版本可能比此处更旧（Vite 5、Phaser 3、PixiJS 7）或更新。**在信任此处任何带版本限定的说法之前，请阅读项目实际安装的版本**：锁文件中该包的条目，或 `node_modules/<package>/package.json`。无论本页固定什么版本，Phaser 3 项目都需要 Phaser 3 代码。

## 截止日期后的版本时间线

| 包 | 发布 | 风险 | 关键变更 |
|---------|---------|------|------------|
| Vite 7 | 2025-06-24 | MEDIUM | Node 20.19+，浏览器目标 `baseline-widely-available` |
| Vite 8 | 2026-03-12 | HIGH | Rolldown 和 Oxc 取代 Rollup 和 esbuild；选项已重命名 |
| TypeScript 6.0 | 2026-03-23 | HIGH | 更改了默认值，弃用选项 |
| TypeScript 7.0 | 2026-07-08 | HIGH | 原生编译器；弃用选项已移除；无 JS API |
| Vitest 4 | 2025-10-22 | HIGH | 浏览器模式随 provider 包稳定；配置变更 |
| Vitest 5 | 2026-09-03 | MEDIUM | Node 22.12+；参见 `breaking-changes.md` |
| Playwright 1.53–1.64 | 2025-06 至 2026-10 | LOW | 增量式；少量移除 |
| three.js r177–r186 | 2025-05 至 2026-09 | MEDIUM | 移除与弃用，参见 `threejs.md` |
| Phaser 4 | 2026-04-10 | HIGH | 新渲染器；滤镜取代 FX 和管线，参见 `phaser.md` |
| PixiJS 8.10–8.22 | 2025-06 至 2026-10 | LOW | 8 内的增量式变更，参见 `pixijs.md` |

日期为各版本在 npm 上的首次发布日期。
