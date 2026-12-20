# CLAUDE.md

Guidance for working in this repository. Before changing code, read [CONTRIBUTING.md](CONTRIBUTING.md) (building, running the app, pull requests) and [docs/dotnet-conventions.md](docs/dotnet-conventions.md) (C# and tests). Projects and architecture: [README.md](README.md#development).

# Project

A small cross-platform helper that makes the **App Manager** Android app the **device owner** on a connected
device. It does exactly one thing: list the online `adb` devices, let you pick one, and run
`adb -s <serial> shell dpm set-device-owner com.ccswe.appmanager.deviceowner/com.ccswe.appmanager.receivers.DeviceAdminReceiver`,
then report success or failure. The device-owner component is **fixed** to App Manager's — this is not a general
`dpm`/shell command runner.

It re-writes a much older Windows-only WinForms utility (which bundled its own `adb.exe`) as a modern .NET /
Avalonia app that finds `adb` the normal way (and offers to download Google's Platform Tools when it can't). It
also runs read-only pre-flight checks before `dpm set-device-owner` and turns dpm failures into friendly,
actionable messages. All functionality lives in a shared
**`CCSWE.AppManager.DeviceOwner.Core`** library exposed through two front-ends: a desktop GUI
(**`CCSWE.AppManager.DeviceOwner.Desktop`**, **Avalonia** + **MVVM** via CommunityToolkit.Mvvm) and a CLI
(**`CCSWE.AppManager.DeviceOwner.Console`**). The architecture mirrors the sibling **Remote.Adb** project.

## Git Commits

Do not include co-author trailers or any mention of Claude in commit messages.

## Target framework

The SDK is pinned to .NET 10 in the root `global.json` (`rollForward: latestMinor`, so a .NET 11 SDK on the machine isn't used), and Dependabot ignores major updates of `Microsoft.Extensions.*`, which follow the .NET major. Lift both together when the app moves to .NET 11.

## Folders

- **`CCSWE.AppManager.DeviceOwner.Core`** — class library holding all domain logic and the
  `AddDeviceOwnerCore()` DI registration. No UI dependency. Feature-first folders:
  - `Common/` — process execution (`IProcessRunner`/`ProcessRunner`, run-to-completion only), `adb` location
    (`IAdbLocator`/`AdbLocator`, with `IsAvailable` for the missing-adb path), `ExecutableLocator`/`IExecutableFinder`,
    `IEnvironment` (mockable env-var/known-folder lookups), `ProcessResult`/`ProcessLaunchException`.
  - `Adb/` — `AdbDevice`/`AdbOwner`, `AdbOutputParser` (span-based parsing of `adb devices -l`, `dpm list-owners`,
    `pm list users`, `dumpsys account`), `IDeviceService`/`DeviceService`.
  - `DeviceOwner/` — `IDeviceOwnerService`/`DeviceOwnerService` (the one command, with a timeout, mapping failures
    to friendly copy), `IDeviceOwnerPreflight`/`DeviceOwnerPreflight` (read-only readiness checks before running),
    `DeviceOwnerError`/`DeviceOwnerMessages` (failure-string → user copy, mirrored from the ccswe.com guidance),
    `DeviceOwnerResult`/`DeviceOwnerReadiness`/`PreflightBlocker`.
  - `PlatformTools/` — `IPlatformToolsInstaller`/`PlatformToolsInstaller` (downloads & extracts Google's SDK
    Platform Tools when `adb` is missing, via `IHttpClientFactory`), `DownloadProgress`/`DownloadError`.
  - `Settings/` — persisted settings (`adb` path override, theme/density) under the app-data folder.
- **`CCSWE.AppManager.DeviceOwner.Desktop`** — the Avalonia desktop GUI (`WinExe`), a **single window** (no
  navigation). `Shell/MainWindow` composes small cards from `DeviceOwner/` (`DevicePickerCard`,
  `SetDeviceOwnerCard`) bound to one `MainWindowViewModel`. `Common/` holds the modal-dialog infrastructure
  (`DialogHost`/`IDialogViewModel`, `ConfirmDialog` for Try-anyway, `MessageDialog` for long failure text),
  notifications, the `ITimerFactory`/`IDispatcherTimer` auto-refresh seam, and `ObservableCollectionMergeExtensions`
  (in-place list reconcile so the selection survives a refresh); `PlatformTools/` holds the download-progress dialog.
- **`CCSWE.AppManager.DeviceOwner.Console`** — the CLI; interactive prompts by default, with `--serial`/`--yes`
  for scripting.

## Design rules

- **Logic lives in Core.** The GUI and CLI are thin shells that call `AddDeviceOwnerCore()`; Desktop adds `AddDeviceOwnerDesktop()`.
- **One window, no view locator.** The cards are plain `UserControl`s that inherit the window's `MainWindowViewModel` as their `DataContext`.
- **View models and services stay UI-free.** Anything that would touch an Avalonia control or threading primitive goes behind an interface in `Common/`, with a UI-side adapter that owns the Avalonia type and the UI-thread marshaling. `NotificationService` writes to an `INotificationSink`, which `WindowNotificationManagerSink` implements over `WindowNotificationManager`; `ITimerFactory`/`IDispatcherTimer` wrap `DispatcherTimer`. View models stay testable with plain NUnit and Moq.
- **Bindings are compiled:** XAML declares `x:DataType`, so a binding error fails the build.
- **Cards.** The elevated card's outline is one style in `App.axaml`; don't set a border on a card.
- **Failure text** comes from `DeviceOwnerMessages`, which mirrors the guidance on ccswe.com. Change both together.
- **Parsing.** `AdbOutputParser` shows the span style: `source.AsSpan()`, `EnumerateLines()`, and `ToString()` only on values that are kept.
- **Comments.** None by default. A comment is a short note on something non-obvious: a workaround or a gotcha.
