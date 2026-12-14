
# BookStoreManager

A console-based bookstore management application built with C# and .NET 9. The project provides basic tools for managing a bookstore's catalog, tracking inventory, processing sales, and handling user access.

## Overview

BookStoreManager is a bookstore management system designed to simplify everyday bookstore operations. It supports book catalog management, inventory control, user authentication, and sales operations.

The application uses Microsoft SQL Server LocalDB for data storage and Dapper for database queries.

## Features

### Book Management
- Retrieve all books from the database.
- Find a book by its ID.
- Add new books.
- Update existing book information.
- Delete books.
- Search books by title, author, or genre.

### Inventory Management
- Track the available stock quantity of each book.
- Sell books and automatically update inventory.
- Write off books from stock.
- Check stock availability before processing sales.

### User Authentication and Authorization
- User login and logout.
- Authentication state tracking.
- Role-based access control.
- Separate permissions for administrators and regular users.

### Sales
- Record book sales.
- Store the quantity sold, sale date, book ID, and user ID.
- Automatically decrease stock after a successful sale.

### Database Structure

The database initialization logic creates the following tables:

| Table | Description |
|---|---|
| `users` | User accounts, credentials, and roles |
| `books` | Book information and inventory |
| `sales` | Sales records |
| `reservations` | Book reservation data |
| `promotions` | Promotion and discount data |

The database schema includes support for reservations and promotions.

## Technologies

- **C#**
- **.NET 9**
- **Dapper** — lightweight object mapping and SQL queries.
- **Microsoft SQL Server LocalDB** — database engine.
- **Microsoft.Data.SqlClient** — SQL Server connectivity.
- **Entity Framework Core** — included in the project dependencies.

## Project Structure

```text
BookStoreManager/
│
├── Data/
│   └── DataContext.cs
│
├── Services/
│   ├── AuthService.cs
│   ├── BookService.cs
│   └── SearchService.cs
│
├── Program.cs
├── EXdNE.csproj
└── README.md
```

## Getting Started

### Prerequisites

Before running the application, make sure you have:

- [.NET 9 SDK](https://dotnet.microsoft.com/download/dotnet/9.0)
- Microsoft SQL Server LocalDB
- Visual Studio or another IDE that supports .NET development

### Installation

1. Clone the repository:

```bash
git clone https://github.com/MS256N/BookStoreManager.git
```

2. Navigate to the project directory:

```bash
cd BookStoreManager
```

3. Restore NuGet dependencies:

```bash
dotnet restore
```

4. Configure the database connection.

Open `Data/DataContext.cs` and update the database connection string to point to your local SQL Server LocalDB database file.

For example:

```csharp
private const string ConnectionString =
    @"Data Source=(LocalDB)\MSSQLLocalDB;AttachDbFilename=YOUR_DATABASE_PATH\BookstoreDB.mdf;Integrated Security=True";
```

Replace `YOUR_DATABASE_PATH` with the actual location of your database file.

5. Run the application:

```bash
dotnet run
```

## User Roles

The application supports two user roles:

| Role | Permissions |
|---|---|
| `Admin` | Manage books, update book information, delete books, and write off inventory |
| `User` | Access authenticated operations, including book sales |

Administrative operations are protected by role checks in the service layer.

## Database

The application initializes its database tables through `DataContext`.

The main `books` table stores information such as:

- Title
- Author
- Publisher
- Page count
- Genre
- Publication year
- Cost price
- Selling price
- Stock quantity
- Sequel information
- Creation date

Sales records are associated with books and users.

## Current Limitations

This project is a work in progress. Some implementation details should be improved before using it in a production environment.

- **Database configuration:** The connection string currently depends on a local database file path and must be adjusted for another environment.
- **Password security:** Passwords are currently compared as plain text. Password hashing should be implemented.
- **Configuration:** Database settings are not yet separated into an external configuration file.
- **Database access:** SQL queries are written directly in the service layer using Dapper.
- **Testing:** Automated tests should be added to improve reliability.

## Future Improvements

- [ ] Move database configuration to `appsettings.json`.
- [ ] Implement secure password hashing.
- [ ] Add automated unit and integration tests.
- [ ] Improve exception handling and validation.
- [ ] Implement and expand reservation management.
- [ ] Implement promotion management.
- [ ] Add reporting and sales statistics.
- [ ] Improve application architecture and maintainability.

## Author

**MS256N**

GitHub: [@MS256N](https://github.com/MS256N)

## License

No license has been specified for this repository yet.
