# Bearer (ASP.NET Core)

A new, cross-platform **ASP.NET Core MVC** codebase for the Bearer application,
replacing the legacy ASP.NET MVC 5 / .NET Framework 4.5 project (which was
Windows/IIS/LocalDB-bound).

## Stack

- .NET 10 (LTS)
- ASP.NET Core MVC
- Runs on Linux, macOS, and Windows

## Layout

```
aspnetcore/
  Bearer.slnx            # solution
  src/
    Bearer.Web/          # ASP.NET Core MVC web app
```

## Prerequisites

- [.NET SDK 10.0+](https://dotnet.microsoft.com/download)

## Build

```bash
cd aspnetcore
dotnet build Bearer.slnx -c Release
```

## Run

```bash
cd aspnetcore
dotnet run --project src/Bearer.Web
```

By default Kestrel binds to the URLs in `src/Bearer.Web/Properties/launchSettings.json`.
To bind to a specific address:

```bash
dotnet run --project src/Bearer.Web --urls "http://0.0.0.0:5000"
```

## Health check

The app exposes a liveness endpoint:

```bash
curl http://localhost:5000/health   # -> Healthy
```
