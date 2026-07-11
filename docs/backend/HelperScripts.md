# Helper Scripts

The helper scripts in the WasteWise backend directory provide convenient shortcuts for developers to build and run the application locally.

## build.ps1

This PowerShell script (backend/build.ps1) automates the build process by:
- Cleaning previous build artifacts
- Publishing the application using `dotnet publish`
- Opening the output directory in Windows Explorer

The artifacts are generated at: `backend/src/WasteWise.Api/bin/Release/net8.0/win-x64/publish/`

## run.ps1

This PowerShell script (backend/run.ps1) executes the application using:
- `dotnet run --project ./src/WasteWise.Api/WasteWise.Api.csproj`

This runs the application in development mode directly from source code.

## Directory.Build.props

The configuration file (backend/Directory.Build.props) modifies the default C# behavior by setting:
- `<UseArtifactsOutput>true</UseArtifactsOutput>

This property changes the output directory structure to use artifacts output instead of the standard bin/obj directories, which is a common pattern for .NET projects using MSBuild's artifact system.

## Output Location

The build script generates artifacts in the `publish` subdirectory under:
`backend/src/WasteWise.Api/bin/Release/net8.0/win-x64/publish/`

This location is specific to the Windows x64 platform and .NET 8.0 runtime.
