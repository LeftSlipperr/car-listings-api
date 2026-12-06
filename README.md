# Car Listings API

An educational ASP.NET Core Web API for creating, retrieving, updating, and deleting car listings.

## Features

- Create a car record
- List all cars and retrieve one by ID
- Update and delete car records
- PostgreSQL persistence through Entity Framework Core
- Layered organization: API, application services, data access, and domain model
- Swagger UI in development

## Technology

- C# / .NET 8
- ASP.NET Core Web API
- Entity Framework Core
- PostgreSQL
- AutoMapper and Swagger

## Run locally

1. Install the .NET 8 SDK and Docker.
2. Start a local PostgreSQL container:
   ```bash
   docker run --name car-listings-db -e POSTGRES_PASSWORD=localdev -e POSTGRES_DB=cars -p 5432:5432 -d postgres
   ```
3. Configure the CarsDbContext connection string in local configuration or user secrets. Do not commit credentials.
4. From the repository root, restore and build:
   ```bash
   dotnet restore testcase.sln
   dotnet build testcase.sln
   ```
5. Apply EF Core migrations and start the API:
   ```bash
   dotnet ef database update --project Cars.Data --startup-project Cars.Api
   dotnet run --project Cars.Api
   ```
6. Open the local URL printed by ASP.NET Core. Swagger is enabled in Development.

The API routes are defined in Cars.Api/Controllers/CarsController.cs. This is a learning project and should not be used with real customer data.