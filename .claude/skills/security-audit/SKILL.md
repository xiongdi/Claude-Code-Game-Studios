---
name: security-audit
description: "Security audit — save tampering, cheat vectors, network exploits, data exposure, input validation. Before public or multiplayer release."
argument-hint: "[full | network | save | input | quick]"
user-invocable: true
allowed-tools: Read, Glob, Grep, Write, Agent, Bash(bash "*/.claude/skills/security-audit/../../hooks/yaml-helper.sh" resolve_config *)
model: sonnet
---

!`bash "${CLAUDE_SKILL_DIR}/../../hooks/yaml-helper.sh" resolve_config --keys automation,workflow`

**自动化模式**：解析 `modes.automation`（`project.local.yaml` →
`project.yaml` → 默认 `collaborative`）。每次 `AskUserQuestion` 调用和
每次文件写入都遵循 `.claude/docs/automation-modes.md`
（collaborative 始终询问 · guided 仅重大事项询问 · autonomous 记录并继续；
`automation_always_ask` 类别始终提示）。

**`workflow`**（上文已解析）只决定第 7 阶段就发布门禁告诉你什么：在 `standard` 和 `full` 下它要求本报告；在 `minimal` 下不要求。审计本身在每个层级都以相同方式运行。

# 安全审计

对于任何已发布的游戏，安全都不是可选项。即使是单人游戏也存在存档篡改途径。多人游戏存在作弊面、数据暴露风险和拒绝服务可能性。本技能系统地审计代码库中最常见的游戏安全失效，并生成一份按优先级排序的修复计划。

**运行本技能的时机：**
- 在任何公开发布之前（在 `workflow: standard` 和 `full` 下，Polish → Release 门禁要求此项）
- 在启用任何在线/多人功能之前
- 在实现任何从磁盘或网络读取的系统之后
- 当报告了与安全相关的缺陷时

**输出：** `production/security/security-audit-[date]-[scope].md` —— 文件名中的 scope 可防止同一天的 `quick` 或 `save` 运行覆盖发布门禁所读取的 `full` 报告。

---

## 第 1 阶段：解析参数与范围

**模式：**
- `full` —— 所有类别（发布前推荐）
- `network` —— 仅网络/多人
- `save` —— 仅存档文件与序列化
- `input` —— 仅输入验证与注入
- `quick` —— 仅高严重性检查（最快，用于迭代使用）
- 无参数 —— 运行 `full`

读取 `project.yaml` 以确定以下内容，当某个键缺失或为空时回退到 `.claude/docs/technical-preferences.md` 获取引擎/语言/平台信息：
- `engine.name` 和 `engine.language` —— **关键：它们决定第 3 阶段的模式集，而某个引擎在某个类别上没有来源模式集时，该类别即为 `NOT ASSESSED`。** 如果 `engine.name` 缺失或为空，请在报告中说明，并将每个 grep 类别视为 `NOT ASSESSED`；不要回退到 Godot 列表，因为那些是完整写出的列表
- `platform.targets`（影响哪些攻击面适用）
- `platform.multiplayer` 和 `platform.online` —— 多人/联网是否在范围内。`technical-preferences.md` 没有等价字段，因此旧版回退无法提供它们。

  > **缺失并不意味着 `false`。** 这些键有一个读取者 ——
  > 本技能 —— 而**在设置流程中没有写入者**：`/setup-engine` 和 `/start` 都不生成 `platform:` 块，只有 `/project-settings` 会设置它们，且仅在有人运行它时，因此在大多数 Claude Code Game Studios 项目中这两个键都是缺失的。将它们默认为 `false` 会**在每个项目上跳过类别 2（网络与多人安全），包括真正的多人项目** —— 一个安全类别在一个无人设置的值上失效开放。
  >
  > 当任一键缺失或为空时：**不要假定为单人游戏，也不要跳过类别 2。** 询问用户游戏是否具有多人或在线功能。如果你无法询问，仍然运行类别 2 并将其标记为
  > `NOT ASSESSED — multiplayer scope unconfirmed (platform.multiplayer unset — set it with /project-settings)`，根据第 5 阶段这会使 `CLEAR TO SHIP` 不可达。
  > 在范围未确认期间，按多人游戏评定严重性 —— 此时一个未关闭的 HIGH 即为 DO NOT SHIP —— 并在报告中说明该评级假定为多人游戏，正如 `security-engineer` 所做的那样。
  > 对单人游戏过度扫描只花费几分钟；对多人游戏扫描不足则会发布一个未运行的类别。
  >
  > 使用 `/project-settings platform.multiplayer=true` 显式设置它们（它们是项目级的，因此 `--local` 会被拒绝）。在 `project.yaml` 中记录它是修复方法；本规则是在有人这样做之前的防护。

---

## 第 2 阶段：启动安全工程师

通过 `Agent` 启动 `security-engineer` —— 审计是它的职责，因此不要改为在本会话中运行这些类别。如果无法启动它，请说明原因，在此处运行扫描，并让报告的 **Audited by** 行说明这一点。

**发送此固定简报模板。** 只填写 `{…}` 槽位，来源为 `project.yaml`（否则为技术偏好）、按 `.claude/docs/code-root-resolution.md` 解析的代码根，以及按原文复制的第 3 阶段文本。不要添加任何其他内容：不要对游戏类型发表看法，不要给出预期严重性，不要对任何发现发表意见 —— 你自己的一句话就是预先评级混入的地方。

```text
Run a security audit of this project for /security-audit.

Scope: {full | network | save | input | quick}
Engine: {engine.name} {engine.version}, language {engine.language}
platform.multiplayer: {true | false | unset}    platform.online: {true | false | unset}    Phase 1 answer: {multiplayer | single-player | not asked}
Code root: {the resolved code root, or "unresolved"}
Also scan: {assets/data/ and the config files that exist, or "none"}
Categories to run, with their checks and grep patterns for this engine:
{each Phase 3 category this scope runs, copied as written, with the table's row for this engine}
NOT SOURCEABLE on this engine: {categories, or "none"} — report each NOT ASSESSED; never call it reviewed, verified safe or passed
Skipped, with reason: {e.g. "Category 2 — platform.multiplayer and platform.online are false", or "none"}
Report: production/security/security-audit-{date}-{scope}.md — return the report as text; /security-audit writes the file after asking

Severity (rate every finding yourself, against this table only):
- CRITICAL: Remote code execution, data breach, or trivially-exploitable cheat that breaks multiplayer integrity
- HIGH: Save tampering that bypasses progression, credential exposure, or server-side authority bypass
- MEDIUM: Client-side cheat enablement, information disclosure, or input validation gap with limited impact
- LOW: Defence-in-depth improvement — hardening that reduces attack surface but no direct exploit exists
Nothing in this brief sets or suggests a severity. The game's type never lowers a rating: a single-player game is rated on the same table. The one adjustment is upward — when the game is multiplayer, or its scope is unconfirmed (unset and not answered), a HIGH counts as CRITICAL; say so where it applies.
Report each finding as SEC-NNN with category, file:line, description, attack scenario, remediation and effort, grouped by severity.
```

该模板已包含评级规则，因此无需重述：表格已将绕过进度的存档篡改评为 HIGH，代理依据它评定每个发现，而第 5 阶段将多人规则应用于建议。

如果代码根未解析，不要传入猜测的代码根：每个扫描代码的类别都是 `NOT ASSESSED — code root unresolved`，报告也应如此说明。空的代码根是第 5 阶段中的实现不足情形，每个扫描代码的类别读作 `NOT ASSESSED — no source under <root>`，而不是零发现。两者都绝不能被报告为干净。

security-engineer 跨 6 个类别运行审计（见第 3 阶段）。在继续之前收集其完整发现。

---

## 第 3 阶段：审计类别

security-engineer 评估以下每一项。跳过不适用于项目范围的类别，并在执行摘要中说明每个被跳过的类别及其原因（`Category 2 — skipped: platform.multiplayer and platform.online are false`）。

### 引擎模式集 —— 在阅读以下任何类别之前先读此节

**类别 1–3 中的每个模式列表都是为 Godot 编写的。** 在 Unity 或 Unreal 项目上它们什么都匹配不到，而零命中扫描会使报告显得干净，这是“安全审计中最危险的失败”。使用第 1 阶段解析的 `engine.name` 对应的表格。

| 类别 | Godot | Unity | Unreal |
|---|---|---|---|
| 1 —— 存档 / 序列化 | 下方的 Godot 列表 | **NOT SOURCEABLE** | **NOT SOURCEABLE** |
| 2 —— 网络 / 多人 | 下方的 Godot 列表 | `ServerRpc`, `ClientRpc`, `NetworkVariable`, `NetworkObject`, `NetworkManager`, `NetworkBehaviour`, `IsServer`, `IsOwner` | `UFUNCTION`, `Server`, `Client`, `NetMulticast`, `Replicated`, `DOREPLIFETIME`, `GetLifetimeReplicatedProps`, `HasAuthority` |
| 3 —— 输入 | 下方的 Godot 列表 | `InputSystem`, `PlayerInput`, `ReadValue`, `InputValue` | `EnhancedInput`, `UInputAction`, `InputMappingContext`, `BindAction`, `FInputActionValue` |
| 4 —— 数据暴露 | 引擎无关 —— 下方列表适用于三者 | | |
| 5, 6 | 判断与清单，而非 grep —— 无需引擎集 | | |

上方的 Unity 和 Unreal 名称**来源于本仓库固定的参考文档**（`docs/engine-reference/unity/modules/{networking,input}.md`、`docs/engine-reference/unreal/modules/{networking,input}.md`），而非凭记忆。使用前请对照固定版本验证它们，并补充参考文档中记录但本表遗漏的内容 —— 本表是下限，不是完整集合。

> **`NOT SOURCEABLE` 是一个结论，不是凭记忆填补的缺口。** 两个参考树都不包含序列化/存档模块，因此 Unity 和 Unreal 的存档 API 名称无法在此确认。**不要凭训练数据写出它们。** 一个自信但错误的模式列表在本技能中比在任何其他地方都更糟：它产生一个看起来彻底、什么也找不到、并被读作通过的扫描。在表格标注 NOT SOURCEABLE 的地方，该类别对本引擎即为 **`NOT ASSESSED`** —— 见第 5 阶段。要正确关闭它，请向 `docs/engine-reference/<engine>/modules/` 添加一个像其他模块一样有来源的存档/序列化模块；当它存在时，从其中获取该类别的模式名称，在报告中引用它，该类别即可运行。


### 类别 1：存档文件与序列化安全
- 存档文件在加载前是否经过验证？（无盲目反序列化）
- 存档文件路径是否由用户输入构造？（路径遍历风险）
- 存档文件是否经过校验和或签名？（篡改检测）
- 游戏是否信任存档文件中的数值而不做边界检查？
- 存档加载附近是否存在任何 eval() 或动态代码执行调用？

Grep 模式 —— **在信任此列表之前检查固定的引擎参考文档**（见下方的 API 名称警告）：`FileAccess`、`File.open`、`open(`、`load`、`deserialize`、`parse`、`parse_string`、`from_json`、`read_file`、`get_var`、`bytes_to_var` —— 检查每个是否有验证。

> **API 名称是版本特定的，此列表是起点，不是完整集合。** `File.open` 是 **Godot 3.x**；Godot 4 将该类重命名为 `FileAccess`（`docs/engine-reference/godot/breaking-changes.md`）。在依赖这些模式之前，请阅读 `docs/engine-reference/<engine>/` 以了解本项目固定的版本，并添加其记录的 API 名称。对不再存在的类进行 grep 会返回零命中，而**本类别的零命中会使报告显得干净** —— 这是安全审计中最危险的失败。仅对 Godot 4 项目搜索 `File.open` 什么也找不到，并在一个无人检查的代码库上报告 CLEAR TO SHIP。如果你无法确认固定版本的正确名称，请在报告中说明，而不是将零命中扫描呈现为通过。

### 类别 2：网络与多人安全（仅单人游戏时跳过）
- 游戏状态是否在服务器上具有权威性，还是客户端决定结果？
- 传入的网络数据包是否经过大小、类型和值范围验证？
- 玩家位置和状态变化是否在服务器端验证？
- 任何网络调用是否有速率限制？
- 认证令牌是否被正确处理（绝不以明文发送）？
- 游戏是否在发布构建中暴露任何调试端点？

Grep：`recv`、`receive`、`PacketPeer`、`socket`、`MultiplayerPeer`、`ENetMultiplayerPeer`、`NetworkedMultiplayerPeer`、`rpc`、`rpc_id`、`@rpc` —— 检查每个调用点是否有验证。

> 与类别 1 相同的版本注意事项。`NetworkedMultiplayerPeer` 是 **Godot 3.x**；Godot 4 使用 `ENetMultiplayerPeer`（`docs/engine-reference/godot/modules/networking.md`）。裸子串 `MultiplayerPeer` 同时匹配两者，是更安全的探测方式。

### 类别 3：输入验证
- 是否有任何玩家提供的字符串用于文件路径？（路径遍历）
- 是否有任何玩家提供的字符串未经净化就被记录？（日志注入）
- 数值输入（例如物品数量、角色属性）在使用前是否经过边界检查？
- 成就/统计值在写入任何后端之前是否经过检查？

Grep：`get_input`、`Input.get_`、`input_map`、面向用户的文本字段 —— 检查验证。

### 类别 4：数据暴露
- 代码根或 `assets/` 中是否硬编码了任何 API 密钥、凭据或机密？
- 发布构建中是否包含调试符号或详细错误消息？
- 游戏是否将敏感玩家数据记录到磁盘或控制台？
- 是否有任何内部文件路径或系统信息暴露给玩家？

在面向发布的代码中不区分大小写地 grep：`api[_-]?key`、`secret`、`password`、`token`、`private[_-]?key`、`sk_live`、`BEGIN PRIVATE KEY`、`DEBUG`，以及引擎的打印调用（Godot 上的 `print(`、Unity 上的 `Debug.Log`、Unreal 上的 `UE_LOG`）。

### 类别 5：作弊与防篡改途径
- 游戏关键数值是否仅存储在内存中，而非易于编辑的文件中？
- 任何关键游戏进度标志（例如“已付费购买 DLC”）是否在服务器端验证？
- 对于多人游戏，是否有针对内存编辑工具（Cheat Engine 等）的任何保护？
- 排行榜/分数提交在接受前是否经过验证？

注意：客户端反作弊在很大程度上无法强制执行。对于任何竞争性或商业化的内容，重点关注服务器端验证。

### 类别 6：依赖与供应链
- 是否使用了任何第三方插件或库？列出它们。
- 所使用的版本中是否有任何插件存在已知 CVE？
- 插件来源是否经过验证（官方市场、经过审查的仓库）？

Glob：`addons/`、`plugins/`、`third_party/`、`vendor/` —— 列出所有外部依赖。

---

## 第 4 阶段：分类发现

对每个发现，分配：

**严重性：**
| 级别 | 定义 |
|-------|-----------|
| **CRITICAL** | 远程代码执行、数据泄露，或破坏多人完整性的可轻易利用的作弊 |
| **HIGH** | 绕过进度的存档篡改、凭据暴露，或服务器端权威绕过 |
| **MEDIUM** | 客户端作弊启用、信息泄露，或影响有限的输入验证缺口 |
| **LOW** | 纵深防御改进 —— 减少攻击面但不存在直接利用的加固 |

**状态：** Open / Accepted Risk / Out of Scope

---

## 第 5 阶段：生成报告

```markdown
# Security Audit Report

**Date**: [date]
**Scope**: [full | network | save | input | quick]
**Engine**: [engine + version]
**Audited by**: [security-engineer via /security-audit | this session — security-engineer not spawned: reason]
**Files scanned**: [N source files, N config files]

---

## Executive Summary

| Severity | Count | Must Fix Before Release |
|----------|-------|------------------------|
| CRITICAL | [N] | Yes — all |
| HIGH | [N] | Yes — all |
| MEDIUM | [N] | Recommended |
| LOW | [N] | Optional |

**Release recommendation**: [NOT ASSESSED — INSUFFICIENT IMPLEMENTATION / CLEAR TO SHIP / FIX BEFORE SHIPPING / DO NOT SHIP]

Choose it by the open findings, first match wins:
- **DO NOT SHIP** — any open CRITICAL finding (in a multiplayer game, any open HIGH
  counts as CRITICAL)
- **FIX BEFORE SHIPPING** — open HIGH findings and no CRITICAL; the Polish → Release
  gate needs zero open HIGH (at `standard` and `full`)
- **NOT ASSESSED** — per the rule below, when the scan could not cover the surface.
  It ranks below both failure values — a known finding is more actionable than an
  unscanned category, and still has to be fixed — and above CLEAR TO SHIP
- **CLEAR TO SHIP** — no open CRITICAL or HIGH (MEDIUM and LOW may remain)

> **`NOT ASSESSED` is required when there was not enough implemented surface to
> audit**, or when the API names for the pinned engine version could not be
> confirmed — **in place of CLEAR TO SHIP, never of a failure value.** An open
> CRITICAL or HIGH still decides the recommendation (first match above): a run
> with an unscanned category and an open HIGH is FIX BEFORE SHIPPING, and names
> the unscanned category beside it. A zero-finding scan over two files of source is not a clean bill of
> health, and `CLEAR TO SHIP` must never be reachable by having nothing to look
> at. Name what was missing and which skill produces it.
>
> **The engine axis is part of that rule, not a separate one.** If
> the Phase 3 table marks a category `NOT SOURCEABLE` for this project's
> `engine.name`, that category is `NOT ASSESSED` — state it by name in the
> Executive Summary, and **`CLEAR TO SHIP` is unreachable for the run**. The
> category reads `NOT ASSESSED — <category> has no sourced pattern set for
> <engine>`; the release recommendation is still the first match above, so it is
> NOT ASSESSED only where the run would otherwise have been CLEAR TO SHIP. Never
> report the category as reviewed by other means: files it covers may still be
> read for another category, and a finding that read turns up is reported, but
> the category stays NOT ASSESSED — never "reviewed", "verified safe" or passed.
> A scan that could not look is not a scan that found nothing, and only the
> report can tell the reader which of the two happened.

---

## CRITICAL Findings

### SEC-001: [Title]
**Category**: [Save / Network / Input / Data / Cheat / Dependency]
**File**: `[path]` line [N]
**Description**: [What the vulnerability is]
**Attack scenario**: [How a malicious user would exploit it]
**Remediation**: [Specific code change or pattern to apply]
**Effort**: [Low / Medium / High]

[repeat per finding]

---

## HIGH Findings

[same format]

---

## MEDIUM Findings

[same format]

---

## LOW Findings

[same format]

---

## Accepted Risk

[Any findings explicitly accepted by the team with rationale]

---

## Dependency Inventory

| Plugin / Library | Version | Source | Known CVEs |
|-----------------|---------|--------|------------|
| [name] | [version] | [source] | [none / CVE-XXXX-NNNN] |

---

## Remediation Priority Order

1. [SEC-NNN] — [1-line description] — Est. effort: [Low/Medium/High]
2. ...

---

## Re-Audit Trigger

Run `/security-audit` again after remediating any CRITICAL or HIGH findings.
At `workflow: standard` and `full`, the Polish → Release gate requires this report with no open CRITICAL or HIGH items.
```

---

## 第 6 阶段：写入报告

在对话中呈现报告摘要（仅执行摘要 + CRITICAL/HIGH 发现）。

询问：“我可以将完整的安全审计报告写入 `production/security/security-audit-[date]-[scope].md` 吗？”

仅在批准后写入。

---

## 第 7 阶段：门禁集成

本报告是 `workflow: standard` 和 `full` 下 **Polish → Release 门禁**的必需产物；`minimal` 门禁会将其与除冒烟测试和 S1 缺陷之外的一切一并舍弃。根据上文解析的 `workflow` 说明本项目适用哪种情况。

修复发现后，重新运行：`/security-audit quick` 以确认 CRITICAL/HIGH 项已解决，然后再运行 `/gate-check release`。

根据发布建议分支，而不仅仅根据发现数量：

如果它是 **DO NOT SHIP**（存在未关闭的 CRITICAL，或多人游戏中的未关闭 HIGH）：
> “⛔ 在任何公开发布之前必须解决 CRITICAL 安全发现。在解决这些问题之前，不要继续到 `/launch-checklist`。”

如果它是 **FIX BEFORE SHIPPING**（存在未关闭的 HIGH 发现、无 CRITICAL、单人游戏）：
> 在 `workflow: standard`/`full` 下：“⚠️ 有 [N] 个 HIGH 发现未关闭。Polish → Release 门禁的安全审计项要求为零 —— 修复它们并在 `/gate-check release` 之前重新运行 `/security-audit quick`。”
>
> 在 `minimal` 下：“⚠️ 有 [N] 个 HIGH 发现未关闭 —— 修复它们并在发布前重新运行 `/security-audit quick`。`minimal` 发布门禁不读取本报告；未关闭的 HIGH 仍使建议为 FIX BEFORE SHIPPING。”

如果它是 **NOT ASSESSED**：
> “安全审计 NOT ASSESSED —— [每个未评估的类别及其原因]。报告已写入。[在 `workflow: standard`/`full` 下：] `/gate-check release` 将报告其安全项为 NOT ASSESSED，直到提供 [缺失的输入] 并重新运行审计。[在 `minimal` 下：] `minimal` 发布门禁不读取本报告，但在提供 [缺失的输入] 之前这些类别仍未被扫描。”
>
> 为每个类别指明缺失的输入：`engine.name`、代码根、多人范围（`/project-settings platform.multiplayer=…`），或者 —— 对于第 3 阶段表格在本引擎上标记为 NOT SOURCEABLE 的类别，在 Unity 和 Unreal 上的常见原因 —— `docs/engine-reference/<engine>/modules/` 中的存档/序列化模块（第 3 阶段），并指明该类别。

如果它是 **CLEAR TO SHIP**：
> “✅ 没有阻塞性的安全发现。报告已写入 `production/security/`。在运行 `/gate-check release` 时包含此路径。”

---

## 协作协议

- **绝不假定某个模式是安全的** —— 标记它并让用户决定
- **接受风险是有效的结果** —— 某些 LOW 发现对于单人团队是可接受的权衡；记录该决定
- **多人游戏有更高的标准** —— 多人环境中的任何 HIGH 发现都应视为 CRITICAL
- **这不是渗透测试** —— 本审计覆盖常见模式；在任何竞争性或商业化的多人发布之前，建议由人类安全专业人员进行真正的渗透测试
