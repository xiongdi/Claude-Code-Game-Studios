# Hook: pre-commit-code-quality

## 触发条件

在任何修改代码根目录下文件的提交之前运行——`src/`（Godot、Web）、`Assets/`（Unity）或 `Source/`（Unreal）；参见 `.claude/docs/code-root-resolution.md`。

## 目的

在代码进入版本控制之前强制执行编码规范。捕获风格违规、缺失的文档、过于复杂的方法，以及本应数据驱动的硬编码值。

## 实现

```bash
#!/bin/bash
# Pre-commit hook: Code quality checks
# Adapt the specific checks to your language and tooling

# The code root depends on the engine; resolve it the way the shipped commit
# check does. An unresolved root is reported, never guessed as src/.
. "$(git rev-parse --show-toplevel)/.claude/hooks/yaml-helper.sh"
_CR=$(resolve_code_root)
CODE_ROOT=$(printf '%s' "$_CR" | cut -f1)
if [ -z "$CODE_ROOT" ]; then
    # Field 3 holds the reason when engine.code_root is set but unusable.
    echo "SKIPPED: no code root $(printf '%s' "$_CR" | cut -f3) — code checks did not run. Set engine.name, or fix engine.code_root, in project.yaml."
    exit 0
fi

# code_root_filter, not grep "^$CODE_ROOT/": a root of `.` (a flat web game)
# would read as the regex ^./ and match the wrong files.
CODE_FILES=$(git diff --cached --name-only --diff-filter=ACM | code_root_filter "$CODE_ROOT")

EXIT_CODE=0

if [ -n "$CODE_FILES" ]; then
    for file in $CODE_FILES; do
        # Check for hardcoded magic numbers in gameplay code
        if [[ "$file" == */[Gg]ameplay/* ]]; then
            # Look for numeric literals that are likely balance values
            # Adjust the pattern for your language
            if grep -nE '(damage|health|speed|rate|chance|cost|duration)[[:space:]]*[:=][[:space:]]*[0-9]+' "$file"; then
                echo "WARNING: $file may contain hardcoded gameplay values. Use data files."
                # Warning only, not blocking
            fi
        fi

        # Check for TODO/FIXME without assignee
        if grep -nE '(TODO|FIXME|HACK)[^(]' "$file"; then
            echo "WARNING: $file has TODO/FIXME without owner tag. Use TODO(name) format."
        fi

        # Run language-specific linter (uncomment appropriate line)
        # For GDScript: gdlint "$file" || EXIT_CODE=1
        # For C#: dotnet format --check "$file" || EXIT_CODE=1
        # For C++: clang-format --dry-run -Werror "$file" || EXIT_CODE=1
    done

    # Run unit tests for modified systems
    # Uncomment and adapt for your test framework
    # python -m pytest tests/unit/ -x --quiet || EXIT_CODE=1
fi

exit $EXIT_CODE
```

## Agent 集成

当此 hook 失败时：
1. 对于风格违规：使用你的格式化工具自动修复，或调用 `lead-programmer`
2. 对于硬编码值：调用 `gameplay-programmer` 将值外部化
3. 对于测试失败：调用 `qa-tester` 进行诊断，并调用 `gameplay-programmer` 进行修复
