# Lazy load Syncfusion Blazor assemblies in Blazor WebAssembly application

This repository explains about how to use lazy load syncfusion assemblies in Blazor WebAssembly application.

* Syncfusion Blazor components can support Blazor's [lazy load assemblies](https://learn.microsoft.com/en-us/aspnet/core/blazor/webassembly-lazy-load-assemblies?view=aspnetcore-10.0) from Essential Studio Volume 4, 2020 (v18.4.0.30) release.

## Features

- **Lazy Loading Support** - Loads Syncfusion Blazor assemblies only when users navigate to specific pages.
- **Blazor WebAssembly Integration** - Demonstrates assembly lazy loading using the built-in Blazor WebAssembly framework features.
- **Reduced Initial Download Size** - Minimizes the application's startup payload by deferring the loading of unused assemblies.
- **Improved Startup Performance** - Enhances the initial page load experience by loading only required resources.
- **Route-Based Assembly Loading** - Loads feature-specific assemblies dynamically based on application navigation.
- **Syncfusion Component Integration** - Shows how individual Syncfusion Blazor NuGet packages can be configured for lazy loading.
- **Optimized Resource Management** - Prevents unnecessary assembly downloads and improves browser memory utilization.
- **Scalable Application Architecture** - Provides a foundation for building large Blazor WebAssembly applications with modular feature loading.
- **Performance-Oriented Design** - Demonstrates best practices for optimizing Syncfusion Blazor applications using lazy-loaded feature modules.

## Prerequisites

* [.NET SDK 10.0](https://dotnet.microsoft.com/en-us/download/dotnet/10.0) or later
* [Visual Studio 2026](https://visualstudio.microsoft.com/downloads/) or [Visual Studio Code](https://code.visualstudio.com/)

## How to run the project

**Visual Studio 2026**:

* Checkout this project to a location in your disk.
* Open the project (`LazyLoadingSample.csproj`) file.
* Restore the NuGet packages.
* Run the project.

**Visual Studio Code**:

* Clone or download this repository.
* Open the repository folder in Visual Studio Code.
* Open the integrated terminal.
* Ensure that you are in the repository root directory where the `LazyLoadingSample.csproj` file is located.
* Restore the project dependencies:

```bash
dotnet restore
```

* Run the application:

```bash
dotnet run
```

Open the URL displayed in the terminal after the application starts.

## See also

* [Syncfusion NuGet Packages](https://blazor.syncfusion.com/documentation/nuget-packages/)
* [Getting Started with Syncfusion Blazor DataGrid](https://help.syncfusion.com/grid-sdk/blazor/data-grid/getting-started?tabcontent=visual-studio-code)