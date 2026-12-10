# Site Action Trace

Site Action Trace is a construction site issue and corrective-action tracking application built with C# and ASP.NET Core MVC.

It connects construction projects, customers, site issues, technicians, and work orders to help manage reported problems and track corrective work through completion.

## Application Demonstration

[Download the demonstration video](https://github.com/LilliaParenteau/SiteActionTrace/releases/latest/download/SiteActionTrace-Demo.mp4)

The video provides a short walkthrough of the application using synthetic demonstration records. No development tools are required to view it.

[View the latest release](https://github.com/LilliaParenteau/SiteActionTrace/releases/latest)

## Quick Start

### Requirements

- .NET 10 SDK
- A web browser

Visual Studio is optional when using the .NET CLI.

### Run with Demonstration Data

1. Clone the repository or select **Code → Download ZIP** on GitHub and extract the files.
2. Open a terminal in the project directory containing `SiteActionTrace.csproj`.
3. Initialize the database with demonstration records:

```bash
dotnet run --project SiteActionTrace.csproj --no-launch-profile -- --seed-demo
```

4. Start the application:

```bash
dotnet run --project SiteActionTrace.csproj --launch-profile http
```

5. Open http://localhost:5091 in your browser.

The initialization command applies database migrations and populates an empty database with two customers, three projects, three technicians, four site issues, and three work orders.

Demonstration records are only inserted when all application tables are empty. Running the initializer again will not overwrite or duplicate existing records.

Press Ctrl+C in the terminal to stop the application.

## Project Motivation

This project was inspired by my experience working for a construction and engineering company, where I worked with databases and assisted with cloud migration. I wanted to apply that experience to developing an application that connects construction projects, reported site issues, and corrective work through a relational database.

## Screenshots

### Dashboard

![Dashboard](Screenshots/dashboard.png)

### Project Issue Summary

![Project Issue Summary](Screenshots/dashboard-summary.png)

### Construction Projects

![Construction Projects](Screenshots/projects.png)

### Site Issues

![Site Issues](Screenshots/site-issues.png)

### Work Orders

![Work Orders](Screenshots/work-orders.png)

## Features

- **Customer Management:** Create, view, edit, search, and manage customer records.
- **Construction Projects:** Associate projects with customers, manage job site details, and track project statuses.
- **Site Issue Tracking:** Report issues with categories, priorities, site locations, and descriptions.
- **Search and Filtering:** Search site issues and work orders, with status filters and additional priority and category filters for site issues.
- **Work Orders:** Schedule corrective work, assign technicians, and track progress.
- **Completion Tracking:** Require resolution notes, record completion dates, and synchronize work-order and site-issue statuses.
- **Technician Management:** Manage technician information and assigned work orders.
- **Dashboard:** Monitor active projects, unresolved issues, upcoming work orders, overdue work, and project summaries.
- **Data Validation:** Protect related records, validate assignments, and prevent duplicate work orders.
- **Demonstration Data:** Optionally initialize an empty database with synthetic records.

## Technologies

- C# and .NET 10
- ASP.NET Core MVC
- Razor Views
- Entity Framework Core 10
- SQLite
- LINQ
- Bootstrap
- HTML and CSS
- xUnit

## Visual Studio Setup

To start with an empty database instead of demonstration records:

1. Install Visual Studio with ASP.NET and web development support and the .NET 10 SDK.
2. Open `SiteActionTrace.slnx` in Visual Studio.
3. Restore NuGet packages if prompted.
4. Open **Tools → NuGet Package Manager → Package Manager Console**.
5. Select `SiteActionTrace` as the default project.
6. Run:

```powershell
Update-Database
```

7. Set `SiteActionTrace` as the startup project.
8. Run the application using the HTTPS launch profile.

The application uses a local SQLite database named `siteactiontrace.db`, which is excluded from Git. When initialized without demonstration data, a new database starts empty and records can be added through the application. Existing records are preserved.

## Automated Tests

The project includes 26 automated tests covering data relationships, validation, site issue creation, technician assignments, work-order status changes, and demonstration-data initialization.

Run the tests through Visual Studio Test Explorer or from the project directory:

```bash
dotnet test SiteActionTrace.slnx
```

## Example Workflow

1. Create a customer and construction project.
2. Report a site issue for the project.
3. Assign a technician through a work order.
4. Schedule and track the corrective work.
5. Record resolution notes and complete the work order.
6. Review the updated issue status and dashboard.

## Project Structure

- `Controllers/` — Application workflows and request handling
- `Models/` — Data models and view models
- `Data/` — Entity Framework Core database context and demonstration-data initialization
- `Migrations/` — Database migrations
- `Views/` — Razor views
- `wwwroot/` — Styles and static assets
- `SiteActionTrace.Tests/` — Automated tests
- `Screenshots/` — Application screenshots
- `LICENSES/` — Additional third-party license documentation

## Demonstration Data

All demonstration records, including those appearing in earlier versions of this repository, were created for software testing and demonstration purposes. Any resemblance to actual individuals, businesses, properties, or incidents is coincidental.

## Third-Party Components

This application uses ASP.NET Core project template components, Bootstrap, Popper, jQuery, and related validation libraries.

Third-party license information, upstream sources, and direct NuGet dependencies are documented in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

The repository distributes source code and static web assets. Required NuGet packages are restored separately during development, building, and testing.

## Project Scope

Site Action Trace is a locally run application demonstrating C# development, ASP.NET Core MVC, relational database design, CRUD operations, validation, and automated testing.