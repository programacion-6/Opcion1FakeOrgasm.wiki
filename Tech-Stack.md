AUTHOR: Samuel Escalera Herrera

## Programming Language and Platform

C# (.NET 8.0): The main project is developed in C# using .NET 8.0.

## Dependency Management

**NuGet**: Several third-party libraries managed through NuGet are used:
- Dapper for database access.
- Npgsql for interaction with PostgreSQL
- Serilog for logging.

## Database

**PostgreSQL**: Data persistence is handled with **PostgreSQL**, configured and managed through an **init.sql** file and using **Npgsql** as the driver to connect the C# application to the database.

## Container Management

**Docker**: The project is configured to run in a container environment, using a docker-compose.yml file to orchestrate the necessary services, including **PostgreSQL**.

## Design Patterns

- **Repository Pattern**: the Repository pattern is implemented for the management of entities such as books, patrons, loans, and fines. 
- **Command Pattern**: The project uses the Command pattern to manage CRUD operations and user interactions with the console.

## Log and Monitoring:

**Serilog*: Serilog is used for log management.

## User Interface

**Spectre.Console**: The console-based user interface is managed using **Spectre.Console**, which provides a rich user experience with command line UI elements.

## Testing

**xUnit**: Unit tests are performed using xUnit.

## Documentation and Design

**PlantUML**: System design and requirements diagrams are documented using PlantUML, with .puml files to describe different aspects of the system such as book management, loan system, and patron management.