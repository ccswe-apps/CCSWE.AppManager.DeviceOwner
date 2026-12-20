# Use the shared desktop helpers

Depends on: ccswe-apps/Remote.Adb `docs/tasks/shared-desktop-helpers.md` (the package and what moves into it).

Once that package is released:

1. Reference it in `src/Directory.Packages.props` and the Desktop project.
2. Delete the copies in `src/CCSWE.AppManager.DeviceOwner.Desktop/`: `Common/Notifications/`, `Common/Threading/`, `Theming/`, and the confirm dialog files if the package took them. Map `AppTheme` and `AppDensity` to the package's types where the appliers are called.
3. Delete the tests that moved with the code, keep the app's own, build and run the tests.
