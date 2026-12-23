---
paths:
  - "prototypes/**"
---

# 原型代码规范

`prototypes/` 下存在两类原型，适用不同的规则。**一次性原型**（`prototypes/<name>/`，包含 `index.html` 和 `config.js`，由浏览器中的 `/prototype` 构建）是用户可能会保留的游戏起点。**引擎或纸面原型**（`prototypes/[name]-concept/`、`-spike-`、`-vertical-slice/`）是一次性代码，用于回答某一个具体问题。

## 所有原型
- 每个原型都位于自己的子目录中：`prototypes/[name]/`
- 每个可以包含注释的文件都以 PROTOTYPE - NOT FOR PRODUCTION 头部开头
- 任何生产代码都不得引用或导入 `prototypes/` 中的内容
- 引擎或纸面原型不得修改 `prototypes/` 之外的文件，且绝不会按原样部署或发布
- 一次性原型还可以写入 `design/game-brief.md`，并将粘贴的图片保存到 `references/`；它通过其 `dist/` 副本（`one-shot-share.sh`）共享，绝不从其工作文件夹共享

## 一次性原型
- 每个调参值都位于 `config.js`（`window.CONFIG`）中，每个值都带有 value、min、max 和 step，外加 `seed`；游戏实时读取这些值，绝不硬编码
- 游戏玩法中的随机性通过带种子的 `rng()` 产生，绝不使用 `Math.random`
- 它可离线运行：库位于 `vendor/`，运行时不会向网络发起请求
- `assets/` 和 `vendor/` 中的每个文件都在 `assets/provenance.yaml` 中有一条记录；占位符带有 `placeholder: true`，并在扩展名前带有 `_ph`
- `brief.md`（`design/game-brief.md` 的副本）代替 README
- 打磨属于它的一部分：标题、游戏结束与重新开始、以及简报要求的音效和静音功能
- 在 PROCEED 时，它可以通过 `/prototype` 的 grow 步骤成长为项目根目录；`prototypes/<name>/` 本身绝不会因 grow 而被编辑

## 引擎和纸面原型

这些标准有意放宽，以最大限度地提高迭代速度。目标是学习，而非生产质量。

### 允许的做法
- 硬编码值（无需数据驱动的配置）
- 极少或没有文档注释
- 简单的架构（无需依赖注入）
- 单例和全局状态
- 复制粘贴的代码（无需抽象）
- 保留调试输出
- 占位美术和音频
- 快速而粗糙的解决方案

### 仍然必需的内容
- 每个引擎或纸面原型都有一个 `README.md`，其中包含：
  - 正在测试的假设是什么
  - 如何运行该原型
  - 当前状态（进行中 / 已得出结论）
  - 发现（在原型得出结论时更新）

### 当引擎或纸面原型成功时
如果原型验证了某个概念，且该功能进入生产阶段：
1. 原型代码不会被直接迁移——而是按照生产标准重写
2. 原型 `README.md` 中的发现为生产设计文档提供依据
3. 原型目录保留以供参考，但绝不扩展

### 清理
已得出结论的原型应在记录发现后归档或删除。
绝不要让引擎或纸面原型代码通过渐进式的“清理”成长为生产代码。一次性原型只能通过 `/prototype` 的 grow 步骤成长，该步骤会将其复制到项目根目录，并保持 `prototypes/<name>/` 不变。
