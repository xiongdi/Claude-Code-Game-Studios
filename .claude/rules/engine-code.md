---
paths:
  - "src/core/**"
  - "Assets/**/{Core,core}/**/*.cs"
  - "Source/**/{Core,core}/**/*.{h,cpp}"
---

# 引擎代码规则

- 热路径（更新循环、渲染、物理）中零分配——预分配、对象池、复用
- 所有引擎 API 必须线程安全，或明确记录为仅限单线程使用
- 每次优化前后都要进行性能分析——记录实测数据
- 引擎代码绝不能依赖游戏玩法代码（严格的依赖方向：引擎 <- 游戏玩法）
- 每个公共 API 的文档注释中都必须包含使用示例
- 对公共接口的更改需要经过弃用期并提供迁移指南
- 对所有资源使用 RAII / 确定性清理
- 所有引擎系统都必须支持优雅降级
- 编写引擎 API 代码之前，请查阅 `docs/engine-reference/` 以获取当前引擎版本，并对照参考文档验证 API

## 示例

**正确**（零分配热路径）—— Godot：

```gdscript
# Pre-allocated array reused each frame
var _nearby_cache: Array[Node3D] = []

func _physics_process(delta: float) -> void:
    _nearby_cache.clear()  # Reuse, don't reallocate
    _spatial_grid.query_radius(position, radius, _nearby_cache)
```

Unity：

```csharp
private readonly Collider[] _nearbyCache = new Collider[64];  // allocated once

void FixedUpdate()
{
    int count = Physics.OverlapSphereNonAlloc(transform.position, radius, _nearbyCache);
}
```

Unreal：

```cpp
// TArray member, reserved once; Reset() keeps the allocation
void UProximityComponent::TickComponent(float DeltaTime, ELevelTick TickType,
                                        FActorComponentTickFunction* ThisTickFunction)
{
    NearbyCache.Reset();
    SpatialGrid->QueryRadius(GetComponentLocation(), Radius, NearbyCache);
}
```

**错误**（在热路径中分配）：

```gdscript
func _physics_process(delta: float) -> void:
    var nearby: Array[Node3D] = []  # VIOLATION: allocates every frame
    nearby = get_tree().get_nodes_in_group("enemies")  # VIOLATION: tree query every frame
```
