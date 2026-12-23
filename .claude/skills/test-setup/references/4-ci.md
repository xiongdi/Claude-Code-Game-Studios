# /test-setup — 阶段 4：创建 CI/CD 工作流

> 属于 `/test-setup`。`SKILL.md` 说明了何时读取本文件；它解析出的设置以及其后续标题下的规则在此仍然适用。

## 阶段 4：创建 CI/CD 工作流

**本文件包含：**

- Godot 4
- Unity
- Unreal Engine
- Web

### Godot 4

创建 `.github/workflows/tests.yml`：

```yaml
name: Automated Tests

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  test:
    name: Run GdUnit4 Tests
    runs-on: ubuntu-latest
    # The action publishes its results as a check run. A new repository's
    # token is read-only, and without checks: write the job fails even when
    # every test passes. If you protect main, require the `Run GdUnit4 Tests` job
    # check, not `test-results`: that check run concludes success even when a
    # test fails.
    permissions:
      contents: read
      checks: write

    steps:
      - name: Checkout
        uses: actions/checkout@v7
        with:
          lfs: true

      # godot-version must be a full release such as 4.7.2 (`godot --version`
      # shows it); VERSION.md's "4.7" is not one. version: installed runs the
      # gdUnit4 committed in addons/ -- without it the action deletes that
      # copy and installs the latest release, which may not match your tests.
      - name: Run GdUnit4 Tests
        uses: godot-gdunit-labs/gdUnit4-action@v1
        with:
          godot-version: '[FULL GODOT VERSION, e.g. 4.7.2]'
          version: 'installed'
          paths: |
            tests/unit
            tests/integration
          report-name: test-results

      - name: Upload Test Results
        if: always()
        uses: actions/upload-artifact@v7
        with:
          name: test-results
          path: reports/
```

### Unity

创建 `.github/workflows/tests.yml`：

```yaml
name: Automated Tests

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  test:
    name: Run Unity Tests
    runs-on: ubuntu-latest

    steps:
      - name: Checkout
        uses: actions/checkout@v7
        with:
          lfs: true

      - name: Run Edit Mode Tests
        uses: game-ci/unity-test-runner@v4
        env:
          UNITY_LICENSE: ${{ secrets.UNITY_LICENSE }}
        with:
          testMode: editmode
          artifactsPath: test-results/editmode

      - name: Run Play Mode Tests
        uses: game-ci/unity-test-runner@v4
        env:
          UNITY_LICENSE: ${{ secrets.UNITY_LICENSE }}
        with:
          testMode: playmode
          artifactsPath: test-results/playmode

      - name: Upload Test Results
        if: always()
        uses: actions/upload-artifact@v7
        with:
          name: test-results
          path: test-results/
```

注意：Unity CI 需要一个 `UNITY_LICENSE` 密钥。请在首次 CI 运行前将其添加到 GitHub 仓库密钥中。

### Unreal Engine

创建 `.github/workflows/tests.yml`：

```yaml
name: Automated Tests

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  test:
    name: Run UE Automation Tests
    runs-on: [self-hosted, windows]  # UE requires a local runner with the editor installed

    # The quoted "{0}" in each `shell:` below: the Windows runner passes bash
    # its script path unquoted, so with plain `shell: bash` every step fails
    # ("No such file or directory") when the runner's folder has a space.
    steps:
      - name: Checkout
        uses: actions/checkout@v7
        with:
          lfs: true

      # Binaries/ is gitignored, so a fresh checkout has no compiled game
      # module: without this step the editor stops with "The game module could
      # not be found" before running any test. UnrealBuildTool.exe, not
      # Build.bat -- from bash, Build.bat fails on an engine path with spaces.
      - name: Build Editor Target
        run: |
          "$UE_ROOT/Engine/Binaries/DotNET/UnrealBuildTool/UnrealBuildTool.exe" [ProjectName]Editor Win64 Development \
            -Project="${{ github.workspace }}/[ProjectName].uproject"
        shell: bash --noprofile --norc -eo pipefail "{0}"

      # -stdout -FullStdOutLogOutput: without them the editor prints nothing
      # here, and the results are only in Saved/Logs/.
      - name: Run Automation Tests
        run: |
          "$UE_ROOT/Engine/Binaries/Win64/UnrealEditor-Cmd.exe" "${{ github.workspace }}/[ProjectName].uproject" \
            -nullrhi -nosound \
            -ExecCmds="Automation RunTests [ProjectName].; Quit" \
            -unattended -stdout -FullStdOutLogOutput
        shell: bash --noprofile --norc -eo pipefail "{0}"

      - name: Upload Logs
        if: always()
        uses: actions/upload-artifact@v7
        with:
          name: test-logs
          path: Saved/Logs/
```

注意：UE CI 需要一台已安装 Unreal Editor 的自托管 Windows 运行器。`windows` 标签可避免该任务被分配到仓库同时拥有的任何 Linux 自托管运行器上。请在运行器上将 `UE_ROOT` 环境变量设置为引擎文件夹（例如 `C:/Program Files/Epic Games/UE_5.8`）。`[ProjectName]Editor` 是 `Source/[ProjectName]Editor.Target.cs` 中的编辑器目标。`actions/checkout@v7` 和 `actions/upload-artifact@v7` 运行在 Node.js 24 上，这需要 Actions Runner 2.327.1 或更高版本：请在首次运行前更新自托管运行器（https://github.com/actions/checkout/blob/v7.0.1/README.md）。

### Web

`test-scaffold.sh web` 会写入该文件（阶段 3）；其内容如下：

```yaml
name: Automated Tests

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  test:
    name: Run Vitest and Playwright Tests
    runs-on: ubuntu-latest

    steps:
      - name: Checkout
        uses: actions/checkout@v7

      - name: Set up Node
        uses: actions/setup-node@v7
        with:
          node-version: 24

      # npm ci installs exactly what package-lock.json pins.
      - name: Install
        run: npm ci

      # Playwright launches the runner's Chrome, the browser
      # .claude/scripts/page-shot.sh finds, so no browser is downloaded.
      - name: Run Tests
        run: npm test

      - name: Upload Test Results
        if: always()
        uses: actions/upload-artifact@v7
        with:
          name: test-results
          path: test-results/
          if-no-files-found: ignore
```

当任一部分失败时，`npm test` 会以非零状态退出，因此该任务也会随之失败。GitHub 的 `ubuntu-latest` 镜像在 `PATH` 中包含 Google Chrome，这正是 `page-shot.sh --which` 在那里找到的浏览器；`.claude/` 必须位于仓库中，正如每个 Claude Code Game Studios 项目中的情况一样。`test-results/` 保存 Playwright 针对失败测试的跟踪记录和截图，当所有测试都通过时该目录为空。

---
