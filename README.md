# Laser Equipment Monitor

Laser Equipment Monitor is a portfolio-quality Windows desktop application that will simulate an industrial laser workstation. It is being developed incrementally so each design decision can be understood, tested, and discussed in a software engineering interview.

## Current status

Milestone 1 provides the project foundation:

- .NET 8 WPF application
- xUnit test project
- Visual Studio solution
- Initial architecture folders
- Simple resizable application window
- Git ignore rules for generated and user-specific files

Equipment data, MVVM classes, simulation, alarms, logging, configuration, export, and diagnostics will be added in later milestones.

## Technologies

- C# 12
- .NET 8
- WPF
- xUnit
- Git
- Visual Studio 2022

## Prerequisites

- Windows 10 or Windows 11
- Visual Studio 2022 with the **.NET desktop development** workload, or the .NET 8 SDK

## Build and run

From the repository root:

```powershell
dotnet restore
dotnet build
dotnet run --project .\LaserEquipmentMonitor\LaserEquipmentMonitor.csproj
```

Or open `LaserEquipmentMonitor.sln` in Visual Studio, set `LaserEquipmentMonitor` as the startup project, and press `F5`.

## Run automated tests

```powershell
dotnet test
```

The starter test only verifies that the test infrastructure runs. Behavior-focused tests will be introduced with the features they verify.

## Planned architecture

The application will use Model-View-ViewModel (MVVM). Models will hold equipment data, services will isolate hardware simulation and file operations, view models will provide bindable application behavior, and XAML views will define the interface.

## Screenshots

Screenshots will be added as the dashboard is developed.

## License

This project is intended for educational and portfolio use.
