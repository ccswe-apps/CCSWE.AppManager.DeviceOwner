# Contributing

Issues and pull requests are welcome. For anything bigger than a fix, please open an issue first to agree on the approach. The app does one thing on purpose: it makes App Manager the device owner.

## Build and test

You need the .NET SDK version in `global.json`.

```bash
dotnet build src/CCSWE.AppManager.DeviceOwner.slnx -c Release
dotnet test src/CCSWE.AppManager.DeviceOwner.slnx
dotnet test src/CCSWE.AppManager.DeviceOwner.slnx --filter "FullyQualifiedName~ClassName"   # one test class

dotnet run --project src/CCSWE.AppManager.DeviceOwner.Desktop
dotnet run --project src/CCSWE.AppManager.DeviceOwner.Console -- [--serial <serial>] [--yes]
```

The app lists the devices your own `adb` sees. Setting a device owner changes the device, so try it on an emulator or a spare device.

## Conventions

- [docs/dotnet-conventions.md](docs/dotnet-conventions.md): C# style and test layout.
- [README.md](README.md#development): projects, architecture and releasing.
- [CLAUDE.md](CLAUDE.md): this project's design rules. They apply to everyone, not only to AI tools.

## Pull requests

- One change per pull request, with a title and description that say what changes.
- Add or update tests for changed behavior.
- For a UI change, run the app and include a screenshot. A build doesn't catch a missing resource or a broken layout.
- CI builds and runs every test. On a first pull request it starts once the maintainer approves the run.
