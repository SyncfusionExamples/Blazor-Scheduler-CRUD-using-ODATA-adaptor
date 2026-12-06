# How to perform CRUD operations in Blazor Scheduler using OData Adaptor

This project demonstrates batch CRUD operations in the [Blazor Scheduler](https://www.syncfusion.com/scheduler-sdk/blazor-scheduler) using OData adaptor integration with .NET 10. It covers handling event data through Create, Read, Update, and Delete operations while leveraging the OData protocol for efficient data communication and synchronization. The sample serves as a practical reference for implementing scalable and enterprise-ready scheduling applications with Syncfusion Blazor components.

## Technologies

* **Blazor** - Modern web framework for building interactive web applications
* **.NET 10** - Latest .NET platform for building robust applications
* **Syncfusion Blazor Scheduler** - Enterprise-grade scheduling component
* **OData Adaptor** - Protocol for data access and manipulation

## Features

- **CRUD operations with OData adaptor** - Demonstrates how to perform Create, Read, Update, and Delete operations in the Scheduler using the Syncfusion DataManager OData Adaptor.
- **OData service integration** - Connects the Scheduler to OData-compliant services for efficient data retrieval and management.
- **Remote appointment management** - Loads and manages scheduling data directly from a remote OData data source.
- **Automatic data synchronization** - Synchronizes appointment changes between the Scheduler and the backend service in real time.
- **Event creation and editing** - Supports adding, updating, and deleting appointments through the Scheduler's built-in editing interface.
- **Query-based data operations** - Utilizes OData query capabilities for filtering, sorting, and processing scheduling data.
- **Scalable data handling** - Provides an efficient solution for managing large scheduling datasets in enterprise applications.
- **DataManager integration** - Leverages Syncfusion DataManager to simplify communication between the Scheduler and OData services.
- **Syncfusion Scheduler integration** - Showcases OData-based data binding and CRUD capabilities available in the Syncfusion Blazor Scheduler component.

## Prerequisites

* [.NET SDK 10.0](https://dotnet.microsoft.com/en-us/download/dotnet/10.0) or later
* [Visual Studio 2026](https://visualstudio.microsoft.com/downloads/) or [Visual Studio Code](https://code.visualstudio.com/)

## How to run the project

**Visual Studio 2026**:

* Checkout this project to a location in your disk.
* Open the project (`BlazorSchedulerCrud.csproj`) file.
* Restore the NuGet packages.
* Run the project.

**Visual Studio Code**:

* Clone or download this repository.
* Open the repository folder in Visual Studio Code.
* Open the integrated terminal.
* Ensure that you are in the repository root directory where the (`BlazorSchedulerCrud.csproj`) file is located.
* Restore the project dependencies:

```bash
dotnet restore
```

* Run the application:

```bash
dotnet run
```

Open the URL displayed in the terminal after the application starts.

## Configuration

Configure the OData service endpoint in your application settings to enable communication between the Blazor Scheduler and your backend data service. Ensure your OData service supports batch operations for optimal performance.

## Documentation

For more information on Syncfusion Blazor Scheduler and OData integration, refer to the following resources:

* [Blazor Introduction](https://blazor.syncfusion.com/documentation/introduction)
* [Blazor Scheduler Getting Started](https://help.syncfusion.com/scheduler-sdk/blazor/schedule/getting-started-with-server-app)
* [General Syncfusion Documentation](https://help.syncfusion.com)

## Support

For issues, questions, or feedback, please refer to the Syncfusion support portal or community forums.