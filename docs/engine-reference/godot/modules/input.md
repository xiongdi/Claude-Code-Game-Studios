# Godot 输入 — 快速参考

最后验证：2026-10-17（4.7 变更）；2026-02-12（其余部分） | 引擎：Godot 4.7

## 自 ~4.3 以来的变更（LLM 训练截止点）

### 4.7 变更
- **鼠标和键盘设备 ID**：`InputEvent.device` 为
  `InputEvent.DEVICE_ID_MOUSE` / `DEVICE_ID_KEYBOARD`（以前是 `0`，某些
  手柄也会使用该值）。请按事件类型识别事件，而不是用 `device == 0`（4.7 迁移指南：https://docs.godotengine.org/en/stable/tutorials/migrating/upgrading_to_godot_4.7.html）
- **`VirtualJoystick` 节点**：屏幕虚拟摇杆，支持固定、动态和
  跟随模式
- **手柄陀螺仪和加速度计**读数现已可用（4.7 发布说明：https://godotengine.org/releases/4.7/）

### 4.6 变更
- **双焦点系统**：鼠标/触摸焦点现在与键盘/手柄焦点分离
  - 视觉反馈因输入方式而异
  - 自定义焦点实现可能需要更新
- **选择模式按键绑定变更**：“选择模式”现在为 `v` 键；旧模式重命名为“变换模式”（`q` 键）

### 4.5 变更
- **SDL3 手柄驱动**：手柄处理委托给 SDL 库，以获得更好的跨平台支持
- **递归禁用 Control**：单个属性即可禁用整个节点层级的鼠标/焦点

### 4.3 变更（已包含在训练数据中）
- **InputEventShortcut**：用于菜单快捷键的专用事件类型（可选）

## 当前 API 模式

### 输入动作（未变更）
```gdscript
func _physics_process(delta: float) -> void:
    var input_dir: Vector2 = Input.get_vector(
        &"move_left", &"move_right", &"move_forward", &"move_back"
    )
    if Input.is_action_just_pressed(&"jump"):
        jump()
```

### 输入事件（未变更）
```gdscript
func _unhandled_input(event: InputEvent) -> void:
    if event is InputEventMouseButton:
        if event.button_index == MOUSE_BUTTON_LEFT and event.pressed:
            handle_click(event.position)
    elif event is InputEventKey:
        if event.keycode == KEY_ESCAPE and event.pressed:
            toggle_pause()
```

### 焦点管理（4.6 — 已变更）
```gdscript
# Mouse/touch and keyboard/gamepad focus are now SEPARATE
# Visual styles may differ depending on which input method is active
# If you have custom focus drawing, test with both input methods

# Standard approach still works:
func _ready() -> void:
    %StartButton.grab_focus()  # Keyboard/gamepad focus

# But be aware: mouse hover focus != keyboard focus in 4.6
```

### 手柄（4.5+ — SDL3 后端）
```gdscript
# API unchanged, but SDL3 provides:
# - Better device detection across platforms
# - Improved rumble support
# - More consistent button mapping

func _input(event: InputEvent) -> void:
    if event is InputEventJoypadButton:
        if event.button_index == JOY_BUTTON_A and event.pressed:
            confirm_selection()
```

## 常见错误
- 未同时测试鼠标和键盘焦点路径（4.6 中的双焦点）
- 误以为 `grab_focus()` 会影响鼠标焦点（在 4.6 中它只影响键盘/手柄焦点）
- 在热路径中为动作名称使用字符串字面量，而不是 `StringName`（`&"action"`）
