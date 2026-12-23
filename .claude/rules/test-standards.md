---
paths:
  - "tests/**"
  - "Assets/Tests/**/*.cs"
  - "Source/**/Tests/**/*.{h,cpp}"
---

# 测试规范

- 测试命名遵循引擎的语言习惯——每个名称都要说明场景和预期结果：
  - **Godot (gdUnit4)：** 文件 `[system]_[feature]_test.gd`，函数
    `test_[scenario]_[expected]`
  - **Unity (NUnit)：** 类 `[System]Tests` 位于同名文件中，方法
    `[Scenario]_[Expected]` 使用 PascalCase
  - **Unreal (Automation)：** 类 `F[System][Scenario]Test`——每个测试一个：
    每个 `IMPLEMENT_SIMPLE_AUTOMATION_TEST` 都会定义自己的类，因此第二个测试
    复用同一名称会导致链接失败——测试名称
    `<Project>.[System].[Scenario]`——项目的测试命令
    `Automation RunTests <Project>.` 会运行所有名称包含
    `<Project>.` 的测试（是子串匹配，不是前缀匹配）。`<Project>.` 是
    `commands.test` 中过滤器使用的根：项目名称，或者当项目名称同时也是引擎区域名
    （`Audio`、`Core`、`Input` 等）时，`/setup-engine` 所选择的独特根——无论哪种，
    都要按它来命名测试
  - **Web (Vitest, Playwright)：** 文件 `[module].test.ts` 位于 `tests/unit/`
    （Vitest）下，或 `[system].spec.ts` 位于 `tests/integration/`（Playwright）下，
    测试 `'[scenario] [expected]'` 用平实的语言描述——
    `it('keeps the square inside the field')`
- 每个测试都必须有清晰的 arrange/act/assert 结构
- 单元测试不得依赖外部状态（文件系统、网络、数据库）
- 集成测试必须自行清理
- 性能测试必须指定可接受的阈值，并在超出时失败
- 测试数据必须在测试中或专用 fixture 中定义，绝不能使用共享的可变状态
- 模拟外部依赖——测试应当快速且确定
- 每个 bug 修复都必须有一个本可以捕获原始 bug 的回归测试——
  并且**在信任它之前，你必须亲眼看到它失败。** 在未修复的代码上运行新测试，
  确认它失败，然后应用修复并确认它通过。一个只被看到通过过的回归测试，
  并不能证明它测试了任何东西。

  > 这就是 `.claude/rules/skill-authoring.md` 中“一个你没有亲眼看到失败的关卡
  > 就不是关卡”在测试上的应用。之所以在这里写明，是因为仅仅陈述
  > *目标* 是不够的。针对迭代顺序缺陷的回归测试可以使用一个
  > 没有任何单元格在每个 tick 中参与两次转移的 fixture——这样它就会
  > 在它本要捕获的那个 bug 上通过，而且看起来很有权威性。
  > 让它变得无用是 fixture，而不是断言，只有针对未修复的代码运行它
  > 才能暴露这一点。

## 示例

**正确**（恰当的命名 + Arrange/Act/Assert）——Godot，gdUnit4：

```gdscript
extends GdUnitTestSuite

func test_take_damage_reduces_health() -> void:
    # Arrange — auto_free: a Node left alive is an orphan (gdUnit4 exit 101)
    var health: HealthComponent = auto_free(HealthComponent.new())
    health.max_health = 100
    health.current_health = 100

    # Act
    health.take_damage(25)

    # Assert
    assert_int(health.current_health).is_equal(75)
```

Unity，NUnit（`Assets/Tests/EditMode/HealthTests.cs`）：

```csharp
using NUnit.Framework;

public class HealthTests
{
    [Test]
    public void TakeDamage_ReducesHealth()
    {
        // Arrange
        var health = new Health(maxHealth: 100);

        // Act
        health.TakeDamage(25);

        // Assert
        Assert.AreEqual(75, health.Current);
    }
}
```

Unreal，Automation（`Source/<Module>/Private/Tests/HealthTest.cpp`）：

```cpp
#include "Misc/AutomationTest.h"

#if WITH_DEV_AUTOMATION_TESTS

IMPLEMENT_SIMPLE_AUTOMATION_TEST(FHealthTakeDamageTest, "<Project>.Health.TakeDamageReducesHealth",
    EAutomationTestFlags::EditorContext | EAutomationTestFlags::ProductFilter)

bool FHealthTakeDamageTest::RunTest(const FString& Parameters)
{
    // Arrange
    FHealthPool Health(100);

    // Act
    Health.TakeDamage(25);

    // Assert
    TestEqual(TEXT("health after 25 damage"), Health.GetCurrent(), 75);
    return true;
}

#endif
```

**错误**：

```gdscript
func test1() -> void:  # VIOLATION: no descriptive name
    var h := HealthComponent.new()
    h.take_damage(25)  # VIOLATION: no arrange step, no clear assert
    assert_bool(h.current_health < 100).is_true()  # VIOLATION: imprecise assertion
```
