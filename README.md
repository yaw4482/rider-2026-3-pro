<h1 align="center">Rider 2026 3 Pro - .NET and Unity IDE for Windows 10/11</h1>

<p align="center"><i>Rider 2026 3 Pro is a full-featured .NET IDE for Windows 10/11 that builds, debugs, and tests .NET, ASP.NET, and Unity projects with solution-wide refactoring and integrated test runners. This page documents system requirements, configuration paths, keyboard shortcuts, CLI flags, and troubleshooting for administrators and power users.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-3fb950?style=flat" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1f6feb?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-4c9a2a?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026.1-dc2626?style=flat" alt="Version 2026.1"></p>

<p align="center"><img src="./assets/cover.png" alt="Rider 2026 3 Pro on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://yaw4482.github.io/rider-2026-3-pro/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

<p align="center"><a href="#overview">Overview</a> &nbsp;|&nbsp; <a href="#requirements">Requirements</a> &nbsp;|&nbsp; <a href="#key-features">Key Features</a> &nbsp;|&nbsp; <a href="#configuration">Configuration</a> &nbsp;|&nbsp; <a href="#backend-comparison">Backend Comparison</a> &nbsp;|&nbsp; <a href="#keyboard-shortcuts">Keyboard Shortcuts</a> &nbsp;|&nbsp; <a href="#command-line-options">Command-Line Options</a> &nbsp;|&nbsp; <a href="#troubleshooting">Troubleshooting</a> &nbsp;|&nbsp; <a href="#faq">FAQ</a> &nbsp;|&nbsp; <a href="#notes">Notes</a></p>

## Overview

Rider 2026 3 Pro is a Windows desktop IDE that combines ReSharper-style code analysis with a native .NET toolchain, Unity editor integration, and a bundled test runner for xUnit, NUnit, and MSTest projects.

### What It Does

Loads MSBuild and .slnx solutions, indexes C#, F#, VB.NET, and Razor sources solution-wide, and exposes refactorings (rename, extract, move, inline) that propagate across every project reference. Debugging attaches to .NET Core, .NET Framework, and Mono processes, including Unity players and Editor instances.

### Who It Is For

Backend and desktop developers working in large multi-project solutions, ASP.NET teams debugging under IIS Express or Kestrel, and Unity developers who need shader and asset debugging without leaving the editor. Power users script the IDE through its CLI and tune caches through config folders listed below.

### What Ships in the Build

Installer bundle includes the IDE executable, bundled .NET SDK and MSBuild targets, a standalone command-line launcher, the test runner host, and the Unity editor plugin. No separate ReSharper install is required.

## Requirements

| Spec | Minimum | Recommended |
| --- | --- | --- |
| OS | Windows 10 21H2 (x64) | Windows 11 23H2 (x64) |
| CPU | 4-core x64, 2.0 GHz | 8-core x64, 3.0 GHz or better |
| RAM | 8 GB | 32 GB |
| Display | 1920x1080, 100% scaling | 2560x1440 or dual-monitor |
| Storage | 12 GB free on SSD | 40 GB free NVMe |
| .NET SDK | .NET 8 SDK bundled | .NET 9 SDK with side-by-side installs |

## Key Features

* **Solution-wide refactoring**, renames symbols across C#, F#, Razor, and XAML references with preview and undo.
* **Integrated unit test runner**, discovers and runs xUnit, NUnit, and MSTest in-process or out-of-process with coverage output.
* **Run configurations**, persists launch profiles for Kestrel, IIS Express, docker-compose stacks, and Unity players under version control.
* **Unity editor integration**, inspects scene hierarchies, resolves `[SerializeField]` references, and debugs play-mode breakpoints.
* **Fast solution analysis**, caches symbol indexes per solution so 500+ project solutions reopen without a full reindex.
* **Source-linked debugging**, steps into NuGet packages using embedded PDBs and symbol server lookups.
* **Database and HTTP tooling**, opens SQL consoles, runs HTTP requests, and diffs response payloads inside the IDE.
* **Command-line launcher**, batches build and test runs from PowerShell without loading the UI.

## Configuration

| Path | Purpose |
| --- | --- |
| `%APPDATA%\JetBrains\Rider2026.3\` | Per-user settings, keymaps, and plugin profiles |
| `%LOCALAPPDATA%\JetBrains\Rider2026.3\caches\` | Symbol indexes and solution analysis caches |
| `%LOCALAPPDATA%\JetBrains\Rider2026.3\log\` | IDE logs (`idea.log`, `msbuild.log`) |
| `%APPDATA%\JetBrains\Rider2026.3\options\` | XML files for editor, run configuration, and tool settings |
| `%PROGRAMDATA%\JetBrains\Rider2026.3\` | Machine-wide license and toolchain registry entries |
| `.idea\.idea.rider\` (per solution) | Solution-scoped run configs and code style overrides |

| Setting | Default | Notes |
| --- | --- | --- |
| Update channel | Stable | Switch to EAP or Beta under Settings, Appearance, System Settings |
| Telemetry | Enabled (anonymous) | Disable under Settings, Appearance, System Settings, Data Sharing |
| Solution-wide analysis | On | Turn off for very large monorepos to cut RAM use |
| Default run configuration | Auto-detected | Pin a launch profile in the Run Configuration dropdown |
| Log level | INFO | Raise to DEBUG by editing `idea.properties` |
| Bundled MSBuild | Enabled | Disable to force system MSBuild or `dotnet build` |
| Startup shortcuts | On | Control desktop and Start menu entries during install |

## Backend Comparison

| Execution backend | Startup latency | Peak memory | Debugger support | When to pick |
| --- | --- | --- | --- | --- |
| Bundled MSBuild | ~1.2 s | ~1.8 GB | Full, native | Default for .NET Framework and mixed solutions |
| `dotnet build` | ~0.8 s | ~1.2 GB | Full for .NET Core | .NET 8/9 solution with SDK-style projects |
| Unity Editor bridge | ~4.0 s | ~3.4 GB | Play-mode and Edit-mode | Unity projects needing scene and shader stepping |
| IIS Express profile | ~2.5 s | ~2.1 GB | Attach to worker | ASP.NET apps bound to localhost ports |
| docker-compose stack | ~6.0 s | ~2.9 GB | Attach to container | Containerized services and integration tests |

## Keyboard Shortcuts

| Action | Shortcut |
| --- | --- |
| Go to file or symbol | `Ctrl+T` |
| Search everywhere | `Shift+Shift` |
| Run current configuration | `Shift+F10` |
| Debug current configuration | `Shift+F9` |
| Stop running process | `Ctrl+F2` |
| Build solution | `Ctrl+Shift+B` |
| Rename symbol | `Shift+F6` |
| Extract method | `Ctrl+Alt+M` |
| Run all tests in file | `Ctrl+U, Ctrl+R` |
| Toggle breakpoint | `Ctrl+F8` |

## Command-Line Options

| Flag | Argument | Purpose |
| --- | --- | --- |
| `--build` | solution path | Builds a `.sln` or `.slnx` using the bundled MSBuild |
| `--run` | configuration name | Launches a saved run configuration by name |
| `--test` | project or namespace | Executes test runner against a scope and emits results |
| `--inspect` | code pattern | Runs solution-wide code inspection and prints findings |
| `--wait` | none | Blocks the shell until the IDE command completes |
| `--no-splash` | none | Skips the splash screen for headless and CI runs |
| `--line` | integer | Opens a file at a specific line when paired with a path |
| `--log-level` | INFO, WARN, DEBUG | Overrides the log level for the invocation |

```bash
rider64.exe --build "C:\src\App\App.sln" --test "App.Tests" --wait --log-level WARN
```

| Exit Code | Meaning |
| --- | --- |
| 0 | Build, run, or test command succeeded |
| 1 | Build or test failure reported by MSBuild |
| 2 | Invalid CLI argument or missing solution file |
| 3 | License or activation failure |
| 4 | Timeout while waiting on a run configuration |

## Troubleshooting

### Solution opens but symbol navigation is slow

Navigation stalls after a fresh clone because caches have not been built for the solution.

1. Confirm `%LOCALAPPDATA%\JetBrains\Rider2026.3\caches\` is writable and not redirected to a network share.
2. Run `File, Invalidate Caches, Clear file system cache and Local History, then Restart`.
3. Disable solution-wide analysis for solutions over 500 projects under Settings, Editor, General.
4. Exclude `bin` and `obj` folders from indexing under Settings, Directories.

### Debugger fails to attach to a Unity player

The player process launches but breakpoints stay hollow and never bind.

1. Verify the Unity editor plugin version matches the installed Rider build under Settings, Unity Engine.
2. Check that the player was built with the Development Build and Script Debugging flags enabled.
3. Remove stale `.pdb` files under `Library\ScriptAssemblies` in the Unity project.
4. Restart the Unity Editor so the bridge reloads, then re-attach via `Attach to Unity Process`.

### Tests discover but fail with host crash on Windows 11

The test runner host exits with code 134 during discovery on machines with App Control policies.

1. Add an exclusion for `%LOCALAPPDATA%\JetBrains\Rider2026.3\tools\` in the App Control policy.
2. Switch the runner to out-of-process under Settings, Build, Execution, Deployment, Unit Testing.
3. Confirm the bundled .NET runtime matches the target framework of the test project.
4. Regenerate the test cache by deleting `%LOCALAPPDATA%\JetBrains\Rider2026.3\resharper-host\`.

### Builds succeed in CLI but fail inside the IDE

MSBuild resolves different SDKs or props files when invoked by the IDE versus `rider64.exe --build`.

1. Disable the bundled MSBuild under Settings, Build, Execution, Deployment, Toolset and Build.
2. Re-check the SDK pin in `global.json` at the solution root.
3. Compare `msbuild.log` under `%LOCALAPPDATA%\JetBrains\Rider2026.3\log\` against CLI output.
4. Clear MSBuild node reuse with `taskkill /f /im MSBuild.exe` before retrying.

## FAQ

### Can Rider 2026 3 Pro open both `.sln` and `.slnx` solutions?

Yes. Both formats load natively, and `.slnx` solutions skip the compatibility layer used for legacy `.sln` files. Mixed solutions containing both formats in the same tree are indexed separately.

### How does the bundled MSBuild differ from the system MSBuild?

The bundled toolset matches the version validated with this release, so SDK-style and legacy projects resolve deterministic targets. Disabling it forces resolution through `dotnet build` or the installed Visual Studio toolset, which may change behavior for `.NET Framework` targets.

### Does the Unity integration require a specific editor version?

The bridge plugin supports Unity 2022 LTS and later. Older editor versions still open in Rider, but scene hierarchy inspection and play-mode debugging are limited to the plugin session and may need manual process attach.

## Notes

Rider is a trademark of JetBrains s.r.o. Windows is a trademark of Microsoft Corporation. Unity is a trademark of Unity Technologies. Product names and version numbers referenced here belong to their respective owners; configuration paths and CLI behavior reflect the 2026.3 release channel.