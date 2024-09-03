AUTHOR: Diego Hernán Figueroa
The project applies the MVC architectural pattern, below we will briefly explain the file structure and its function.

## Controller

This directory contains the controller classes, which manage the main operations of the business logic. It is subdivided into several subdirectories to separate responsibilities according to the specific domain of the application.

### BookManagement
Controllers related to book management.
- BookController: Handles CRUD operations for books.
- BookRepository: Interface for book persistence.
- BookSearcher: Responsible for searching for books in the database.

### Concrete
Controllers defined as text for various concrete functionalities.
- AppControllerAsText, FineControllerAsText, LoanControllerAsText, ReporterControllerAsText: Specific controllers that handle the textual presentation of various functionalities such as fines, loans and reports.

### CrudHandlers
Classes that handle CRUD operations on various entities through the console.
- DataRequester: Requests data from the console for entity management.
- BookRequesterByConsole, PatronRequesterByConsole: Collects book and user data from the console.
- EntityCreatorByConsole: Creates new entities by requesting information from the user through the console.
- EntityEliminatorByConsole: Deletes specific entities based on user input.
- EntityRendererAsConsolePage: Renders entities as pages in the console.
- EntitySelectorByConsole: Selects a specific entity from the console.
- EntityUpdaterByConsole: Updates existing entities from the console.

### Interfaces
Defines interfaces for handlers and controllers.
- IAppController: Common interface for application controllers.
- IExecutableHandler: Interface for executable handlers.
- CrudHandlers/Interfaces: Contains the interfaces for creating, deleting, requesting, and updating entities:
- IEntityCreator, IEntityEliminator, IEntityRequester, IEntityUpdater.

### PatronManagement
Handles the logic related to the system's users or "patrons."
- PatronControllerAsText: Controller that manages the textual presentation of users.
- PatronInterfaceHandler: Handles the interface for interacting with users.
- PatronSearcher: Implements the logic for searching for users in the database.

## Data

Folder for configuring the database and interacting with data.

- DatabaseConfig: Database configuration for connecting and interacting with data.

## Model

This directory contains the model classes, which represent the entities and their associated logic.

### Models
Defines the main entities of the domain.
- Book: Model representing a book.
- EntityBase: Base class for all entities.
- Fine: Model representing a fine.
- Loan: Model representing a loan.
- Patron: Model representing a user.

### Repositories
Defines the repositories for interaction with the database.

- Abstractions: Contains the interfaces for the repositories.
- IBookRepository, IFineRepository, etc.: Interfaces for managing books, fines, and other entities.

- Concrete: Concrete implementations of the repositories.
- BookRepository, FineRepository, etc.: Implementations that interact with the database.

### Services
Services that encapsulate domain-specific logic.
- FineCalculator: Calculates fines.
- Lender: Manages the book loan process.
- Other specialized services.

### Validators
Handles the validation of entities and their business rules.
- Exceptions: Defines exceptions that can be thrown during validation.
- Logger: Logs system events.

## View

This directory contains the classes responsible for the presentation layer. Components that format, receive, render, and change views are defined here, facilitating user interaction and the representation of data in the appropriate format.

### FormatterFactories
This subdirectory contains the formatter factories. These factories are responsible for creating formatter instances as needed.

- Concrete: Concrete classes that implement the formatter interface
- IEntityFormatterFactory.cs: Defines an interface for entity formatter factories, which standardize how formatter instances are created.

### Receivers
This subdirectory contains the receiver classes, which handle receiving data in the view.

- ConsoleReceiver: Class that implements receiving data through the console.
- IReceiver: Interface that defines the general behavior of a receiver in the system.

### Renderers
The Renderers directory contains the classes responsible for the representation of information.

- Concrete: Concrete implementations of renderers,although no specific files are shown in the image.
- Interfaces: Defines the interfaces needed to create renderers.

### RenderingFormatters

This subdirectory contains formatters that are responsible for rendering various entities, such as books, debts, loans, and users.

- BookFormatters: Formatters for rendering books.
- DebtFormatters: Formatters for rendering debts.
- LoanFormatters: Formatters for rendering loans.
- PatronFormatters: Formatters for rendering users.
- IEntityFormatter.cs: Interface that defines the general behavior of entity formatters.
- IEntityVerboseFormatter.cs: Interface for detailed formatters that show more extensive information about entities.

### Utils
This subdirectory contains utilities for formatting and presenting data.

- ConsoleFormatter: Class that facilitates formatting of specific data for the console.

### ViewChangers
This subdirectory manages switching between different views.

- AbstractViewChanger: Abstract class that defines the base behavior for switching between views.
- ConsoleViewChanger: Concrete implementation for switching views in a console interface.
- MenuView: Class that manages the presentation of a menu within the console interface.