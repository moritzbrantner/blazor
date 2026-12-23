# blazor

A small Blazor application kept as a .NET web reference. `.repository.toml` marks it as maintenance only: keep it building and current, and do not add features.

- Pages are in `Components/Pages`, the shell in `Components/Layout`, startup in `Program.cs`. Settings go in `appsettings.json`.
- `wwwroot/bootstrap` is vendored. Do not edit it.

## Checks

`dotnet restore blazor.sln`, `dotnet format blazor.sln --verify-no-changes --no-restore`, `dotnet build blazor.sln --configuration Release --no-restore -warnaserror`. The SDK version comes from `global.json`.
