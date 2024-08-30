# Prerequisites
Before you start, make sure you have the following installed:

- **Docker**: This is required to raise a container that hosts the project database. 
- **Docker Compose**: It will be used for the creation and execution of the database container.
- **.NET SDK (8.0)**: The main project is developed in C# using .NET 8.0.
- **Git**: You will need Git to clone the repository. 

# Clone Repository

```bash
git clone https://github.com/programacion-6/Opcion1FakeOrgasm.git
```

# Configure the Development Environment

### Create and Run Containers
To create and run the containers that include the database:

```bash
docker compose up -d
```

### List Active Containers
To list the active containers and the ports they are using:

```bash
docker ps
```

### Stop Conflicting Containers
If you find a container that uses the same ports, you can stop it with:

```bash
docker stop <CONTAINER_ID>
```

# To compile and run the application:
Navigate to the **/LibrarySystem** folder and run the following command to start the application:

```bash
dotnet run
```
# System Usage
Once the application is running, you can interact with the system using commands in the terminal. The system handles several views (or sections) and each has its own commands.

### Switching Views
To switch between the different views of the system, use the following commands:

```
view books
view patrons
view loans
view reports
view fines
```

### Commands Available by View

### books:

```
new
delete
update
show all
show by genre
find by title
find by author
find by ISBN
```

### patrons:

```
new
delete
update
show all
find by name
find by m-number
```

### loans:

```
lend
return

```

### reports:

```
show overdue books
show borrowed books
show current loans by patron
show loans by patron
show most borrowed books
show most active patrons
show patron debts
```

### fines:

```
pay
make
show all
show actives
```

