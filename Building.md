# Building

Windows **x64** only. To use Emerde, download a [Release](https://github.com/qzj1472/Emerde/releases/latest). This page is for compiling from source.

中文：[构建与编译](构建与编译)

## Prerequisites

- Windows 10 / 11 x64
- [.NET 9 SDK](https://dotnet.microsoft.com/download/dotnet/9.0) with the **Windows Desktop** workload
- The app targets `net9.0-windows10.0.26100.0`, so install **Windows 10 SDK 10.0.26100**
- Optional: Visual Studio 2022 17.11+ and `Emerde.sln`
- Installer builds also need [7-Zip](https://www.7-zip.org/) (`7z.exe`), or set `SEVEN_ZIP` to that executable

## Clone

```powershell
git clone https://github.com/qzj1472/Emerde.git
cd Emerde
```

## Compile

```powershell
dotnet restore src\Emerde\Emerde.csproj -p:Platform=x64
dotnet build src\Emerde\Emerde.csproj --configuration Debug -p:Platform=x64 --no-restore
```

Output:

`src\Emerde\bin\x64\Debug\net9.0-windows10.0.26100.0\Emerde.exe`

This is a local developer build and needs .NET installed. In Visual Studio, open `Emerde.sln` and build **Debug | x64**. Use `Release` instead of `Debug` for a Release compile.

## Tests

```powershell
dotnet test Emerde.sln --configuration Release -p:Platform=x64
```

Pushes to `main` and GitHub Release creation run this compile/test job. They do not produce the installer.

## Runnable Debug build

For a machine without .NET, publish a **self-contained multi-file** build (not single-file):

```powershell
dotnet publish src\Emerde\Emerde.csproj --configuration Debug --runtime win-x64 --self-contained true -p:Platform=x64 --output .\publish\debug
```

Run `Emerde.exe` in that folder. `Emerde-*-win-Debug.zip` on GitHub is this kind of build and includes PDBs.

## Portable Release

The checked-in profile is self-contained single-file:

`src\Emerde\Properties\PublishProfiles\FolderProfile.pubxml`

```powershell
dotnet publish src\Emerde\Emerde.csproj -p:PublishProfile=FolderProfile
```

Default output:

`src\Emerde\bin\x64\Release\net9.0-windows10.0.26100.0\publish\win-x64\`

`Emerde-*-win-Portable.zip` is this Release output. Same app as the installer; unzip and run. Portable has no PDBs; the Debug zip does.

## Installer

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\build\Build-Installer.ps1 -Configuration Release
```

Or run `build\publish_win-x64.cmd`.

Default output:

`<parent-of-repo>\BYFBBB\Emerde-<version>.exe`

The version comes from `AssemblyVersion` in `src\Emerde\Emerde.csproj`. Override with `-OutputPath`.

The installer bundles the app, uninstaller/cleanup, and a .NET 9 Desktop runtime. The packaging machine still needs the .NET 9 SDK and 7-Zip.
