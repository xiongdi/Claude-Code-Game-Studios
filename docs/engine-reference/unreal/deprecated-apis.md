# Unreal Engine 5.8 — 已弃用的 API

**最后验证：** 2026-10-17（UE 5.8 中弃用、Gameplay Ability System 行、摘要）；2026-02-13（文件其余部分，基于 5.7 编写）

已弃用 API 及其替代方案的快速查询表。
格式：**不要使用 X** → **改用 Y**

---

## 在 UE 5.8 中弃用

来自 5.8 发行说明的升级说明以及 5.8 引擎头文件（来源见本文件末尾）。除非“备注”列另有说明，否则已弃用的项目仍可编译，但会产生警告。

| 已弃用 | 替代方案 | 备注 |
|------------|-------------|-------|
| `UE_LOG(...)` | `UE_LOGF(Category, Verbosity, "fmt", ...)` | 尚未弃用：Epic 表示 UE_LOG“最终将被弃用”，并要求使用 `UE_LOGF`。头文件将格式说明为以 `"..."` 或 `UTF8TEXT("...")` 形式给出的 printf 风格字面量。5.8 附带 `ConvertUELog.py` 用于大多数用途 |
| `#if PLATFORM_IOS`（以及其他 `PLATFORM_*`） | `#if UE_PLATFORM_IOS`（`UE_PLATFORM_*`） | 可选迁移；`PLATFORM_IOS` 可能被 Apple 框架头文件覆盖 |
| `CppStandardVersion.Cpp17` / `Cpp14` | `CppStandardVersion.Default`（C++20） | 在 5.8 中已过时：代码不再能使用它们编译 |
| Raw Input 插件（`RawInput`） | Game Input for Windows 插件（`GameInputWindows`，Beta） | `RawInput.uplugin` 中的 `"DeprecatedEngineVersion": "5.8"` |
| PhysicsMover（Mover 插件） | ChaosMover 插件 | 在 5.8 中已移除，而不仅仅是弃用 |
| `FActiveGameplayEffectHandle(int32)` | `FActiveGameplayEffectHandle::GenerateNewHandle` 或 `GetInstantExecutedHandle()` | `UE_DEPRECATED(5.8, ...)` |
| `FSmartName`、`FSmartNameMapping`、`FSmartNameContainer` | 无：移除其使用 | `UE_DEPRECATED(5.8, "Smart names and their mappings are no longer used")` |
| `UFadeFunction`、`FFadeFunctionData`、`EWaveEditorFadeMode` | `UTransformationFadeFunction`、`UWaveformTransformationFade` | Waveform Editor |
| 蓝图中的 `URigHierarchy::FindBone` / `FindControl` / `FindNull` | `Contains(Key)`、`GetBoneType(Key)`、`GetControlSettings(Key)`、`IsSelected(Key)`、`GetIndex(Key)` | Control Rig；现有图表仍可工作，但会产生警告 |
| 插件中的 `PluginName.ini` / `BasePluginName.ini` | `DefaultPluginName.ini` | 插件配置文件 |
| `r.Water.SingleLayer.ForceVelocity` | `r.Water.SingleLayer.VelocityOutputPass`（或项目设置） | 渲染 CVar |
| `EWindowType::GameWindow` | `EWindowType::Normal` | Slate |

---

## 输入

| 已弃用 | 替代方案 | 备注 |
|------------|-------------|-------|
| `InputComponent->BindAction()` | Enhanced Input `BindAction()` | 新输入系统 |
| `InputComponent->BindAxis()` | Enhanced Input `BindAxis()` | 新输入系统 |
| `PlayerController->GetInputAxisValue()` | Enhanced Input Action Values | 新输入系统 |

**迁移：** 安装 Enhanced Input 插件，创建 Input Actions 和 Input Mapping Contexts。

---

## 渲染

| 已弃用 | 替代方案 | 备注 |
|------------|-------------|-------|
| 旧版材质节点 | Substrate 材质节点 | Substrate 在 5.7 中已可用于生产，并且对新项目默认启用 |
| 前向着色（默认） | 延迟渲染 + Lumen | Lumen 是 UE5 中的默认选项 |
| 旧光照工作流 | Lumen 全局光照 | 实时光照 |

---

## 世界构建

| 已弃用 | 替代方案 | 备注 |
|------------|-------------|-------|
| UE4 World Composition | World Partition（UE5） | 大型世界流送 |
| Level Streaming Volumes | World Partition Data Layers | 更好的关卡流送 |

---

## 动画

| 已弃用 | 替代方案 | 备注 |
|------------|-------------|-------|
| 旧动画重定向 | IK Rig + IK Retargeter | UE5 重定向系统 |
| 旧版 Control Rig | Control Rig 2.0 | 可用于生产的绑定 |

---

## 玩法

| 已弃用 | 替代方案 | 备注 |
|------------|-------------|-------|
| `UGameplayStatics::LoadStreamLevel()` | World Partition 流送 | 使用 Data Layers |
| 硬编码输入绑定 | Enhanced Input 系统 | 可重新绑定、模块化的输入 |

---

## Gameplay Ability System

| 已弃用 | 替代方案 | 备注 |
|------------|-------------|-------|
| `UGameplayAbility::AbilityTags`（直接访问） | 使用 `GetAssetTags()` 读取；在构造函数中使用 `SetAssetTags()` 设置 | 5.8 头文件中的 `UE_DEPRECATED_FORGAME(5.5, ...)`：“This is being made non-mutable, private and renamed to AssetTags in the future” |
| `FActiveGameplayEffectHandle(int32)` | `GenerateNewHandle` / `GetInstantExecutedHandle()` | 在 5.8 中弃用 |

---

## Niagara（VFX）

| 已弃用 | 替代方案 | 备注 |
|------------|-------------|-------|
| Cascade 粒子系统 | Niagara | Cascade 已完全弃用 |

---

## 音频

| 已弃用 | 替代方案 | 备注 |
|------------|-------------|-------|
| 旧音频混音器 | MetaSounds | 程序化音频系统 |
| Sound Cue（用于复杂逻辑） | MetaSounds | 更强大、基于节点 |

---

## 网络

| 已弃用 | 替代方案 | 备注 |
|------------|-------------|-------|
| `DOREPLIFETIME()`（基础） | `DOREPLIFETIME_CONDITION()` | 用于优化的条件复制 |

---

## C++ 脚本

| 已弃用 | 替代方案 | 备注 |
|------------|-------------|-------|
| 用于 UObject 的 `TSharedPtr<T>` | `TObjectPtr<T>` | UE5 类型安全指针 |
| 手动 RTTI 检查 | `Cast<T>()` / `IsA<T>()` | 类型安全转换 |

---

## 快速迁移模式

### 输入示例
```cpp
// ❌ Deprecated
void AMyCharacter::SetupPlayerInputComponent(UInputComponent* PlayerInputComponent) {
    PlayerInputComponent->BindAction("Jump", IE_Pressed, this, &ACharacter::Jump);
}

// ✅ Enhanced Input
#include "EnhancedInputComponent.h"

void AMyCharacter::SetupPlayerInputComponent(UInputComponent* PlayerInputComponent) {
    UEnhancedInputComponent* EIC = Cast<UEnhancedInputComponent>(PlayerInputComponent);
    if (EIC) {
        EIC->BindAction(JumpAction, ETriggerEvent::Started, this, &ACharacter::Jump);
    }
}
```

### 材质示例
```cpp
// ❌ Deprecated: Legacy material
// Use standard material graph (still works but not recommended)

// ✅ Substrate Material
// Enable: Project Settings > Engine > Substrate > Enable Substrate
// Use Substrate nodes in material editor
```

### World Partition 示例
```cpp
// ❌ Deprecated: Level streaming volumes
// Load/unload levels manually

// ✅ World Partition
// Enable: World Settings > Enable World Partition
// Use Data Layers for streaming
```

### 粒子系统示例
```cpp
// ❌ Deprecated: Cascade
UParticleSystemComponent* PSC = CreateDefaultSubobject<UParticleSystemComponent>(TEXT("Particles"));

// ✅ Niagara
UNiagaraComponent* NiagaraComp = CreateDefaultSubobject<UNiagaraComponent>(TEXT("Niagara"));
```

### 音频示例
```cpp
// ❌ Deprecated: Sound Cue for complex logic
// Use Sound Cue editor nodes

// ✅ MetaSounds
// Create MetaSound Source asset, use node-based audio
```

---

## 摘要：UE 5.8 技术栈

| 功能 | 使用此方案（2026） | 避免此方案（旧版） |
|---------|------------------|----------------------|
| **输入** | Enhanced Input | 旧版输入绑定 |
| **材质** | Substrate | 旧版材质系统 |
| **光照** | Lumen + MegaLights | 光照贴图 + 有限光源 |
| **粒子** | Niagara | Cascade |
| **音频** | MetaSounds | Sound Cue（用于逻辑） |
| **世界流送** | World Partition | World Composition |
| **动画重定向** | IK Rig + Retargeter | 旧重定向 |
| **几何体** | Nanite（高模） | 标准静态网格体 LOD |
| **日志** | `UE_LOGF`（5.8） | `UE_LOG`（仍受支持） |
| **Windows 设备输入** | Game Input for Windows | Raw Input 插件（5.8 中弃用） |

---

**来源：**
- UE 5.8 发行说明，升级说明和 API 变更条目：https://dev.epicgames.com/documentation/en-us/unreal-engine/unreal-engine-5-8-release-notes?application_version=5.8
- 5.8 引擎头文件，于 2026-10-17 从 UE 5.8.1 安装中读取：`Engine/Source/Runtime/Core/Public/Logging/LogMacros.h`（`UE_LOGF`）；`Engine/Source/Runtime/Core/Public/HAL/Platform.h`（`UE_PLATFORM_*`）；`Engine/Source/Programs/UnrealBuildTool/System/CppCompileEnvironment.cs`；`Engine/Plugins/Experimental/RawInput/RawInput.uplugin` 和 `Engine/Plugins/GameInputWindows/GameInputWindows.uplugin`；`Engine/Plugins/Runtime/GameplayAbilities/Source/GameplayAbilities/Public/ActiveGameplayEffectHandle.h` 和 `.../Public/Abilities/GameplayAbility.h`；`Engine/Source/Runtime/Engine/Classes/Animation/SmartName.h`
- https://docs.unrealengine.com/5.7/en-US/deprecated-and-removed-features/
- https://dev.epicgames.com/documentation/en-us/unreal-engine/unreal-engine-5-7-release-notes
