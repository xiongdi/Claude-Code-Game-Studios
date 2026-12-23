# Unreal Engine 5.8 — Gameplay Camera System

**最后验证时间：** 2026-10-17（UE 5.8 变更部分）；2026-02-13（文件其余部分，基于 5.7 编写）
**状态：** ⚠️ 实验性（UE 5.5 引入；在 5.8 中仍标记为实验性）
**插件：** `GameplayCameras`（内置，在 Plugins 中启用）

> **UE 5.8 变更：** 相机组件可以运行自己的相机系统（“独立”模式，默认），也可以仅作为相机求值上下文。玩家相机管理器现在将任何视图目标作为“黑盒”运行；对于混合或子导演，必须使用诸如“Activate Gameplay Camera”等专用新方法来激活程序化相机。Rig/修改器的激活以及震动的启动/停止方法已被移动；新增了“aim-at”相机动作和相机动作服务。`GameplayCameras.uplugin`（5.8.1）被标记为实验性并默认启用。来源：UE 5.8 发行说明，https://dev.epicgames.com/documentation/en-us/unreal-engine/unreal-engine-5-8-release-notes?application_version=5.8

---

## 概述

**Gameplay Camera System** 是 UE 5.5 引入的模块化相机管理框架。
它用灵活、基于节点的系统取代了传统的相机设置，该系统负责处理
相机模式、混合以及上下文感知的相机行为。

**在以下场景中使用 Gameplay Cameras：**
- 动态相机行为（第三人称、瞄准、载具、过场动画）
- 上下文感知的相机切换（战斗、探索、对话）
- 模式之间的平滑相机混合
- 程序化相机运动（相机震动、延迟、偏移）

**⚠️ 警告：** 该插件在 UE 5.5-5.8 中为实验性。未来版本中 API 可能会发生变化。

---

## 核心概念

### 1. **Camera Rig**
- 定义相机配置（位置、旋转、FOV 等）
- 模块化节点图（类似于材质编辑器）

### 2. **Camera Director**
- 管理哪个相机 rig 处于激活状态
- 处理相机 rig 之间的混合

### 3. **Camera Nodes**
- 相机行为的构建块：
  - **位置节点**：Orbit、Follow、Fixed Position
  - **旋转节点**：Look At、Match Actor Rotation
  - **修改器**：Camera Shake、Lag、Offset

---

## 设置

### 1. 启用插件

`Edit > Plugins > Gameplay Cameras > Enabled > Restart`

### 2. 添加相机组件

```cpp
#include "GameplayCameras/Public/GameplayCameraComponent.h"

UCLASS()
class AMyCharacter : public ACharacter {
    GENERATED_BODY()

public:
    AMyCharacter() {
        // Create camera component
        CameraComponent = CreateDefaultSubobject<UGameplayCameraComponent>(TEXT("GameplayCamera"));
        CameraComponent->SetupAttachment(RootComponent);
    }

protected:
    UPROPERTY(VisibleAnywhere, BlueprintReadOnly, Category = "Camera")
    TObjectPtr<UGameplayCameraComponent> CameraComponent;
};
```

---

## 创建相机 Rig

### 1. 创建相机 Rig 资产

1. Content Browser > Gameplay > Gameplay Camera Rig
2. 打开 Camera Rig Editor（基于节点的图）

### 2. 构建相机 Rig（示例：第三人称）

**节点设置：**
```
Actor Position (Character)
  ↓
Orbit Node (Orbit around character)
  ↓
Offset Node (Shoulder offset)
  ↓
Look At Node (Look at character)
  ↓
Camera Output
```

---

## 相机节点

### 位置节点

#### Orbit 节点（第三人称）
- 围绕目标 actor 旋转
- 配置：
  - **Orbit Distance**：与目标的距离（例如 300 单位）
  - **Pitch Range**：最小/最大俯仰角
  - **Yaw Range**：最小/最大偏航角

#### Follow 节点（平滑跟随）
- 带延迟地跟随目标
- 配置：
  - **Lag Speed**：相机追上目标的速度
  - **Offset**：相对于目标的固定偏移

#### Fixed Position 节点
- 世界空间中的静态相机位置

---

### 旋转节点

#### Look At 节点
- 将相机指向目标
- 配置：
  - **Target**：要注视的 actor 或组件
  - **Offset**：注视偏移（例如瞄准头部而非脚部）

#### Match Actor Rotation
- 匹配目标 actor 的旋转
- 适用于第一人称或载具相机

---

### 修改器节点

#### Camera Shake
- 添加程序化震动（例如脚步声、爆炸）
- 配置：
  - **Shake Pattern**：Perlin 噪声、正弦波、自定义
  - **Amplitude**：震动强度

#### Camera Lag
- 对相机运动进行平滑阻尼
- 配置：
  - **Lag Speed**：阻尼系数（0 = 即时，值越高 = 延迟越大）

#### Offset 节点
- 相对于计算位置的静态偏移
- 适用于肩部相机偏移

---

## Camera Director（在 Rig 之间切换）

### 指定相机 Rig

```cpp
#include "GameplayCameras/Public/GameplayCameraComponent.h"

void AMyCharacter::SetCameraMode(UGameplayCameraRig* NewRig) {
    if (CameraComponent) {
        CameraComponent->SetCameraRig(NewRig);
    }
}
```

### 在相机 Rig 之间混合

```cpp
// Blend to aiming camera over 0.5 seconds
CameraComponent->BlendToCameraRig(AimingCameraRig, 0.5f);
```

---

## 示例：第三人称 + 瞄准

### 1. 创建两个相机 Rig

**第三人称 Rig：**
```
Actor Position → Orbit (distance: 300) → Look At → Output
```

**瞄准 Rig：**
```
Actor Position → Orbit (distance: 150) → Offset (shoulder) → Look At → Output
```

### 2. 瞄准时切换

```cpp
UPROPERTY(EditAnywhere, Category = "Camera")
TObjectPtr<UGameplayCameraRig> ThirdPersonRig;

UPROPERTY(EditAnywhere, Category = "Camera")
TObjectPtr<UGameplayCameraRig> AimingRig;

void StartAiming() {
    CameraComponent->BlendToCameraRig(AimingRig, 0.3f); // Blend over 0.3s
}

void StopAiming() {
    CameraComponent->BlendToCameraRig(ThirdPersonRig, 0.3f);
}
```

---

## 常见模式

### 越肩相机

```
Actor Position
  ↓
Orbit Node (distance: 250, yaw offset: 30°)
  ↓
Offset Node (X: 0, Y: 50, Z: 50) // Shoulder offset
  ↓
Look At Node (target: Character head)
  ↓
Output
```

---

### 载具相机

```
Vehicle Position
  ↓
Follow Node (lag: 0.2)
  ↓
Offset Node (behind vehicle: X: -400, Z: 150)
  ↓
Look At Node (target: Vehicle)
  ↓
Output
```

---

### 第一人称相机

```
Character Head Socket
  ↓
Match Actor Rotation
  ↓
Output
```

---

## 相机震动

### 触发相机震动

```cpp
#include "GameplayCameras/Public/GameplayCameraShake.h"

void TriggerExplosionShake() {
    if (APlayerController* PC = GetWorld()->GetFirstPlayerController()) {
        if (UGameplayCameraComponent* CameraComp = PC->FindComponentByClass<UGameplayCameraComponent>()) {
            CameraComp->PlayCameraShake(ExplosionShakeClass, 1.0f);
        }
    }
}
```

---

## 性能提示

- 限制相机震动频率（不要每帧都触发）
- 谨慎使用相机延迟（高延迟值开销较大）
- 缓存相机 rig 引用（不要每帧搜索）

---

## 调试

### 相机调试可视化

```cpp
// Console commands:
// GameplayCameras.Debug 1 - Show active camera rig info
// showdebug camera - Show camera debug info
```

---

## 从旧版相机迁移

### 旧的 Spring Arm + Camera Component

```cpp
// ❌ OLD: Spring Arm Component
USpringArmComponent* SpringArm;
UCameraComponent* Camera;

// ✅ NEW: Gameplay Camera Component
UGameplayCameraComponent* CameraComponent;
// Build orbit + look-at rig in Camera Rig asset
```

---

## 限制（实验性状态）

- **API 不稳定**：后续版本中预计会有破坏性变更（5.8 已经重构了组件和激活 API）
- **文档有限**：官方文档仍在完善中
- **蓝图支持**：主要以 C++ 为主（蓝图支持正在改进）
- **生产风险**：发布前请充分测试

---

## 来源
- https://docs.unrealengine.com/5.7/en-US/gameplay-cameras-in-unreal-engine/
- UE 5.5+ Release Notes
- **注意：** 该系统为实验性。请始终查看最新的官方文档以了解 API 变更。
