# Blazor DataGrid - DataBinding with ObservableCollection

## Overview

This sample demonstrates how to bind a [Blazor DataGrid](https://www.syncfusion.com/blazor-components/blazor-datagrid) component to an `ObservableCollection` data source. The implementation shows how collection-level changes are automatically reflected in the grid when items are added to or removed from the underlying data source. This approach is useful for applications that need to keep the UI synchronized with dynamic in-memory data without manually rebinding or refreshing the DataGrid after every collection update.

## Features

- Uses the Syncfusion Blazor DataGrid as the primary data presentation component.
- Binds the grid data source to an `ObservableCollection`, enabling automatic UI updates when the collection changes.
- Demonstrates notification-based data updates for create and delete operations performed on the underlying collection.
- Uses strongly typed data models from the project's `Data` folder to populate grid records.

## Prerequisites

* [.NET SDK 10.0](https://dotnet.microsoft.com/en-us/download/dotnet/10.0) or later
* [Visual Studio 2026](https://visualstudio.microsoft.com/downloads/) or [Visual Studio Code](https://code.visualstudio.com/)

## How to run the project

**Visual Studio 2026**:

* Checkout this project to a location in your disk.
* Open the project (`BindWithObservableCollection.csproj`) file.
* Restore the NuGet packages.
* Run the project.

**Visual Studio Code**:

* Checkout this project to a location in your disk.
* Open the repository folder in Visual Studio Code.
* Open the integrated terminal.
* Navigate to the repository root.

```bash
cd Blazor-DataGrid-DataBinding-ObservableCollection
dotnet restore
dotnet run
```

Open the URL displayed in the terminal after the application starts.

## Support and feedback

- For general product questions, visit the [Syncfusion Community Forum](https://www.syncfusion.com/forums) or [Syncfusion Support](https://www.syncfusion.com/support).
- To report an issue specific to this sample, open a GitHub issue in this repository.
- For DataGrid data binding documentation, see: https://help.syncfusion.com/grid-sdk/blazor/data-grid/data-binding/local-data#observable-collection

## License

This is a Syncfusion sample project provided to demonstrate product usage. Review the [Syncfusion license terms](https://www.syncfusion.com/sales/pricing?category=ui-components) before using Syncfusion components in your own applications.
