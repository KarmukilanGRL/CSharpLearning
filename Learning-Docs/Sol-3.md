# Entity Framework Core (EF Core)

## Introduction:

### **What is Entity Framework Core (EF Core)?**

**Entity Framework Core (EF Core)** is an ORM (Object-Relational Mapper) provided by Microsoft for .NET applications.

It allows developers to interact with databases using C# objects instead of writing SQL queries for every database operation.

in simple terms:

Without EF Core, we generally write SQL queries manually.

With EF Core, we can perform database operations using C# code.

#### **Example: Without EF Core**

Suppose we want to retrieve all employees from a SQL Server database.

```
SELECT * FROM Employees;
```

We execute this SQL query and manually map the returned records to C# objects.

#### **Example: With EF Core**

First, create an Employee class:

```
public class Employee
{
    public int Id { get; set; }
    public string Name { get; set; }
    public decimal Salary { get; set; }
}
```

Then retrieve employees using EF Core:

```
var employees = await _context.Employees.ToListAsync();
```

EF Core automatically translates this LINQ query into SQL and executes it against the database.

The results are mapped back into C# Employee objects.

### **How EF Core works**

**1. C# Application** -> Business logic

**2. Entity Framework Core** -> Converts LINQ and entity operations into SQL

**3. SQL Server Database** -> Executes SQL queries and returns results

### What is ORM?

ORM stands for Object-Relational Mapping.

It is a technique that maps:

- C# classes to database tables.
- C# properties to database columns.
- C# objects to database records (rows).

For example:

| C#              | SQL Server      |
| --------------- | --------------- |
| Employee class  | Employees table |
| Id property     | Id column       |
| Name property   | Name column     |
| Employee object | Employee row    |

This allows developers to work with databases using object-oriented programming.

### Why do we use EF Core?

Important advantages:

1. Less SQL code: Perform many database operations using C#.
2. LINQ support: Query databases using LINQ.
3. Change Tracking: Automatically tracks changes made to entities.
4. Migrations: Helps manage database schema changes.
5. Database support: Supports SQL Server, SQLite, PostgreSQL, and other providers.
6. CRUD operations: Makes Create, Read, Update, and Delete operations easier.
7. Integration: Works well with ASP.NET Core and Dependency Injection.

### **EF Core vs ADO.NET**

This is a very common interview question.

| EF Core                                  | ADO.NET                                         |
| ---------------------------------------- | ----------------------------------------------- |
| ORM framework                            | Data access technology                          |
| Works primarily with C# objects and LINQ | Works with SQL commands and data readers        |
| Supports change tracking                 | No automatic entity change tracking             |
| Less manual SQL mapping                  | More manual mapping                             |
| Generally faster to develop with         | Provides more direct control over SQL execution |

**Interview point:** EF Core does not completely eliminate SQL. It generates SQL for many operations, but developers can also write raw SQL when needed.

### **Important interview questions**

**Q1. What is Entity Framework Core?**

EF Core is an open-source, cross-platform ORM framework developed by Microsoft. It allows .NET applications to interact with relational databases using C# objects and LINQ instead of writing SQL queries manually for every operation.

**Q2. What is ORM?**

ORM stands for Object-Relational Mapping. It maps object-oriented programming concepts such as classes and properties to relational database concepts such as tables and columns.

**Q3. Is EF Core a replacement for SQL?**

No. EF Core generates SQL queries behind the scenes. Developers still need SQL knowledge for performance optimization, complex queries, joins, and troubleshooting.

**Q4. Is EF Core the same as Entity Framework?**

No. EF Core is a modern, lightweight, cross-platform version of Entity Framework. It is a redesign and is not fully backward-compatible with the older Entity Framework 6.

**Q5. Can EF Core work with databases other than SQL Server?**

Yes. EF Core supports multiple database providers, including SQL Server, SQLite, PostgreSQL, and MySQL.

### Common interview traps

- EF Core is not a database. It is an ORM framework.
- EF Core does not mean you never need SQL.
- EF Core supports LINQ, but LINQ queries are translated into SQL when executed against the database.
- EF Core is not limited to SQL Server.
- EF Core is different from the older Entity Framework 6.

## **DbContext and DbSet**

### What is DbContext?

DbContext is the main class in EF Core that manages communication between your .NET application and the database.

In simple terms, DbContext acts as a bridge between your C# application and the database.

It is responsible for:

- Establishing database communication.
- Executing database queries.
- Tracking changes to entities.
- Saving changes to the database.
- Managing entity relationships.

#### **Practical example**

Suppose we have an Employee class:

```
public class Employee
{
    public int Id { get; set; }
    public string Name { get; set; }
    public decimal Salary { get; set; }
}
```

We create our own DbContext class by inheriting from DbContext.

```
using Microsoft.EntityFrameworkCore;

public class AppDbContext : DbContext
{
    public AppDbContext(DbContextOptions<AppDbContext> options)
        : base(options)
    {
    }

    public DbSet<Employee> Employees { get; set; }
}
```

Here:

- AppDbContext is our custom database context.
- It inherits from EF Core's DbContext.
- DbContextOptions provides configuration such as the database provider and connection string.
- Employees represents the Employee collection in the database.

### What is DbSet?

DbSet represents a collection of entities of a particular type that EF Core can query and manage.

For example:

```
public DbSet<Employee> Employees { get; set; }
```

This represents the Employee entity set, typically mapped to the `Employees` table.

Using DbSet, we can perform CRUD operations.

| Operation | Example                        |
| --------- | ------------------------------ |
| Create    | `Employees.Add(employee)`    |
| Read      | `Employees.ToListAsync()`    |
| Update    | Modify entity properties       |
| Delete    | `Employees.Remove(employee)` |

**Important:** DbSet is not literally the database table. It is an EF Core abstraction through which we work with entities mapped to the database.

### **Difference between DbContext and DbSet**

This is a very common interview question.

| DbContext                              | DbSet                                           |
| -------------------------------------- | ----------------------------------------------- |
| Represents a session with the database | Represents a collection of entities             |
| Manages database operations            | Performs operations on a particular entity type |
| Tracks changes across entities         | Provides access to specific entities            |
| Saves changes using`SaveChanges()`   | Supports Add, Remove, Find, etc.                |

Think of it this way:

**AppDbContext (DbContext)** [Manages database interaction]

**1. DbSet Employee** [Employees table]

**2. DbSet Department** [Departments table]

A single DbContext can contain multiple DbSet properties.

### How do we use DbContext in ASP.NET Core Web API?

In ASP.NET Core, we generally register DbContext using Dependency Injection.

Example in `Program.cs`:

```
builder.Services.AddDbContext<AppDbContext>(options =>
    options.UseSqlServer(
        builder.Configuration.GetConnectionString("DefaultConnection")
    ));
```

Connection string in `appsettings.json`:

```
{
  "ConnectionStrings": {
    "DefaultConnection": "Server=.;Database=EmployeeDB;Trusted_Connection=True;TrustServerCertificate=True;"
  }
}
```

Now we can inject `AppDbContext` into a controller.

```
public class EmployeeController : ControllerBase
{
    private readonly AppDbContext _context;

    public EmployeeController(AppDbContext context)
    {
        _context = context;
    }

    [HttpGet]
    public async Task<IActionResult> GetEmployees()
    {
        var employees = await _context.Employees.ToListAsync();

        return Ok(employees);
    }
}
```

Here:

1. ASP.NET Core creates the DbContext through DI.
2. The controller receives it through constructor injection.
3. _context.Employees accesses the employee entity set.
4. ToListAsync() executes the database query.
5. The results are returned as a list.

### **Important interview questions**

**Q1. What is DbContext in EF Core?**

DbContext is the primary class responsible for interacting with the database. It manages queries, change tracking, entity relationships, and saving changes.

**Q2. What is DbSet in EF Core?**

DbSet represents a collection of entities of a particular type. It provides methods to query and perform CRUD operations on those entities.

**Q3. Can one DbContext have multiple DbSet properties?**

Yes. A single DbContext can contain multiple DbSet properties representing different entity types.

**Q4. Is DbContext thread-safe?**

No. DbContext is not thread-safe. We should not use the same DbContext instance for multiple parallel operations.

**Q5. What is the default lifetime of DbContext when registered using AddDbContext?**

Scoped.

It means one DbContext instance is generally created per HTTP request and shared within that request's dependency injection scope.

**Q6. What happens if we don't call SaveChanges()?**

Changes tracked by EF Core, such as Add, Update, or Remove operations, are not persisted to the database until `SaveChanges()` or `SaveChangesAsync()` is called.

### Common interview traps

- DbContext is not the database itself.
- DbSet is not a physical database table; it represents an entity set.
- DbContext is not thread-safe.
- Add() does not immediately insert data into the database. It marks the entity as Added.
- SaveChanges() or SaveChangesAsync() persists tracked changes.
- AddDbContext() registers the context with a scoped lifetime by default.

## **Entities and Entity Configuration**

### **What is an Entity?**

An Entity is a C# class that represents data that EF Core manages and maps to a database table.

For example, consider an Employee table in SQL Server.

| Id | Name  | Salary |
| -- | ----- | ------ |
| 1  | Arun  | 40000  |
| 2  | Ravi  | 50000  |
| 3  | Kumar | 60000  |

In EF Core, we represent this table using a C# class.

```
public class Employee
{
    public int Id { get; set; }

    public string Name { get; set; }

    public decimal Salary { get; set; }
}
```

Here:

- Employee is the Entity.
- Id, Name, and Salary are properties.
- Each Employee object represents one record in the database.

**Important:** An entity class is not itself a database table. EF Core maps the class to a table when it is included in the model.

### **How does EF Core identify an Entity?**

EF Core identifies entities through the model.

Commonly, we expose an entity using a DbSet property inside DbContext.

```
public class AppDbContext : DbContext
{
    public DbSet<Employee> Employees { get; set; }
}
```

EF Core includes `Employee` in its model and maps it to a database table.

You can also include entity types through model configuration without declaring a DbSet property.

### **What is Primary Key?**

A Primary Key uniquely identifies each record in a database table.

In EF Core, primary keys can be identified using conventions.

For example:

```
public class Employee
{
    public int EmployeeId { get; set; }

    public string Name { get; set; }
}
```

EF Core recognizes `EmployeeId` as the primary key because it follows the naming convention.

These are also recognized:

- Id
- EmployeeId

You can explicitly configure a primary key using the `[Key]` attribute.

```
using System.ComponentModel.DataAnnotations;

public class Employee
{
    [Key]
    public int EmployeeCode { get; set; }

    public string Name { get; set; }
}
```

Here, `EmployeeCode` becomes the primary key.

### What is Entity Configuration?

Entity Configuration means defining how an entity class should be mapped to the database.

For example, we may want to:

- Change the table name.
- Change column names.
- Set maximum string length.
- Make properties required.
- Configure primary keys.
- Define relationships.

EF Core provides two main approaches.

#### **A. Data Annotations**

Data Annotations use attributes directly on entity properties.

Example:

```
using System.ComponentModel.DataAnnotations;
using System.ComponentModel.DataAnnotations.Schema;

[Table("EmployeeDetails")]
public class Employee
{
    [Key]
    public int EmployeeId { get; set; }

    [Required]
    [MaxLength(100)]
    public string Name { get; set; }

    [Column(TypeName = "decimal(18,2)")]
    public decimal Salary { get; set; }
}
```

Explanation:

| Attribute       | Purpose                                     |
| --------------- | ------------------------------------------- |
| `[Table]`     | Specifies the database table name           |
| `[Key]`       | Specifies the primary key                   |
| `[Required]`  | Makes a property required                   |
| `[MaxLength]` | Specifies maximum length                    |
| `[Column]`    | Configures the column name or database type |

#### **B. Fluent API**

Fluent API allows us to configure entities using C# code inside the DbContext class.

We generally configure it inside `OnModelCreating()`.

Example:

```
public class AppDbContext : DbContext
{
    public DbSet<Employee> Employees { get; set; }

    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        modelBuilder.Entity<Employee>(entity =>
        {
            entity.ToTable("EmployeeDetails");

            entity.HasKey(e => e.EmployeeId);

            entity.Property(e => e.Name)
                  .IsRequired()
                  .HasMaxLength(100);

            entity.Property(e => e.Salary)
                  .HasColumnType("decimal(18,2)");
        });
    }
}
```

Here:

- ToTable() configures the table name.
- HasKey() configures the primary key.
- IsRequired() makes the property required.
- HasMaxLength() specifies maximum length.
- HasColumnType() specifies the database column type.

### **Data Annotations vs Fluent API**

This is a frequently asked interview question.

| Data Annotations                        | Fluent API                       |
| --------------------------------------- | -------------------------------- |
| Uses attributes                         | Uses C# configuration methods    |
| Written inside entity classes           | Usually written in DbContext     |
| Easy for simple configurations          | Supports advanced configurations |
| Configuration is mixed with entity code | Keeps configuration separate     |
| Limited configuration options           | More flexible                    |

**Interview tip:** Fluent API takes precedence over Data Annotations when both configure the same aspect of an entity.

For larger applications, Fluent API is often preferred because it keeps entity classes clean and supports more complex configurations.

### **Important interview questions**

**Q1. What is an Entity in EF Core?**

An entity is a C# class that represents data managed by EF Core and is mapped to a database table.

**Q2. How does EF Core identify a primary key?**

By convention, EF Core identifies properties named `Id` or `{EntityName}Id` as primary keys.

**Q3. What is Data Annotation?**

Data Annotations are attributes used on entity classes and properties to configure database mapping, validation, keys, and constraints.

**Q4. What is Fluent API?**

Fluent API is a configuration approach in EF Core that uses methods inside `OnModelCreating()` to configure entities, properties, relationships, keys, and constraints.

**Q5. Which is better: Fluent API or Data Annotations?**

Both are useful. Data Annotations are suitable for simple configurations, while Fluent API provides greater flexibility and is generally better for complex database configurations.

**Q6. What is OnModelCreating()?**

`OnModelCreating()` is an override method in DbContext used to configure the EF Core model using ModelBuilder.

Common interview traps

- Entity class and database table are not the same thing.
- DbSet is not mandatory for every entity.
- [Key] explicitly configures a primary key.
- OnModelCreating() is used for model configuration, not for executing database queries.
- Fluent API can configure relationships, composite keys, indexes, and many other advanced features.
- EF Core conventions can automatically configure many things without explicit configuration.

## **Database First vs Code First**

Two important approaches used when developing applications with EF Core:

- Code First
- Database First

### **What is Code First?**

**Code First means we create our database structure based on C# classes and EF Core configurations.**

In simple terms: We write C# entity classes first, and EF Core helps create the database tables based on those classes.

**Example**

Suppose we create an Employee class:

```
public class Employee
{
    public int Id { get; set; }

    public string Name { get; set; }

    public decimal Salary { get; set; }
}
```

Then we create a DbContext:

```
public class AppDbContext : DbContext
{
    public DbSet<Employee> Employees { get; set; }
}
```

Next, we create a migration:

```
dotnet ef migrations add InitialCreate
```

Then apply it to the database:

```
dotnet ef database update
```

EF Core generates the required database schema and creates the Employees table.

Code First workflow

1. Create C# entity classes
2. Configure DbContext and entities
3. Create migration
4. Apply migration to database
5. Database tables are created or updated

**Important:** Code First does not mean EF Core automatically creates the database as soon as we create a class. We generally use migrations or database creation APIs to create the schema.

### **What is Database First?**

**Database First means we already have a database, and we generate C# entity classes and DbContext based on its existing structure.**

In simple terms: Database is created first, and then EF Core generates the corresponding C# code.

**Example**

Suppose we already have a SQL Server database with an Employees table:

| Id | Name | Salary |
| -- | ---- | ------ |
| 1  | Arun | 40000  |
| 2  | Ravi | 50000  |

Instead of manually creating the C# classes, we can use EF Core scaffolding.

Command:

```
dotnet ef dbcontext scaffold "Server=.;Database=EmployeeDB;Trusted_Connection=True;TrustServerCertificate=True;" Microsoft.EntityFrameworkCore.SqlServer -o Models
```

This command:

- Connects to the existing database.
- Reads its schema.
- Generates entity classes.
- Generates a DbContext class.
- Places generated entity classes inside the Models folder.

Database First workflow

1. Create or use an existing database
2. Run EF Core scaffolding command
3. EF Core reads database schema
4. Generates entity classes and DbContext
5. Use generated classes in the application

### **Difference between Code First and Database First**

This is a very common interview question.

| Code First                                      | Database First                                  |
| ----------------------------------------------- | ----------------------------------------------- |
| C# classes are created first                    | Database is created first                       |
| Database schema is generated from the model     | C# model is generated from database schema      |
| Uses migrations to update schema                | Uses scaffolding to generate code               |
| Suitable for new applications                   | Suitable for existing databases                 |
| Developers generally manage schema through code | Database schema is generally managed externally |

### **What is Migration in Code First?**

Since migrations are important in Code First, let's understand the basic idea.

**Migration is a mechanism in EF Core that tracks and applies changes to the database schema over time.**

For example: Initially, Employee has:

```
public class Employee
{
    public int Id { get; set; }
    public string Name { get; set; }
}
```

Later, we add a Salary property:

```
public decimal Salary { get; set; }
```

Now our C# model has changed, but the existing database table does not automatically get updated.

We create a migration:

```
dotnet ef migrations add AddEmployeeSalary
```

Then apply it:

```
dotnet ef database update
```

EF Core generates and applies the necessary schema changes. We will cover migrations in detail in our next dedicated topic.

### **Can we use Code First with an existing database?**

Yes.

We can create entity classes and configure EF Core to work with an existing database.

However, we must ensure that our model and database schema are compatible.

Also, migrations can be introduced into an existing database, but the initial migration and existing schema must be handled carefully.

### **Important interview questions**

**Q1. What is Code First in EF Core?**

Code First is an approach where we create entity classes and configurations first, and EF Core uses them to create and update the database schema through migrations.

**Q2. What is Database First?**

Database First is an approach where we start with an existing database and generate entity classes and DbContext using EF Core scaffolding.

**Q3. What is scaffolding in EF Core?**

Scaffolding is the process of generating entity classes and DbContext from an existing database schema.

**Q4. Which command is used for Database First?**

```
dotnet ef dbcontext scaffold
```

**Q5. Which command is used to create a migration?**

```
dotnet ef migrations add MigrationName
```

Q6. Which approach is better?

Neither is universally better.

- Code First is useful when the application team controls the data model and database schema.
- Database First is useful when working with an existing database, especially in legacy or database-managed projects.

Common interview traps

1. Code First does not mean the database is created automatically when a C# class is written.
2. Database First does not mean we cannot modify generated entity classes.
3. Scaffolding and migrations are different concepts.
4. Code First uses migrations to manage schema changes.
5. Database First can be scaffolded again when the database schema changes.
6. EF Core supports both approaches.

## **Migrations**

### **What is Migration in EF Core?**

A Migration is a feature in EF Core that helps us manage changes to the database schema whenever our C# entity models change.

In simple terms:

**When we modify our C# entity classes, migrations help us apply those changes to the database without manually writing SQL queries for every schema change.**

**Practical example**

Initially, we have an Employee entity:

```
public class Employee
{
    public int Id { get; set; }

    public string Name { get; set; }
}
```

The database contains:

| Id | Name |
| -- | ---- |
| 1  | Arun |
| 2  | Ravi |

Now suppose the business requirement changes, and we need to add an Email property.

```
public class Employee
{
    public int Id { get; set; }

    public string Name { get; set; }

    public string Email { get; set; }
}
```

Our C# model has changed, but the existing database table has not changed automatically.

We need a migration to update the database schema.

```
dotnet ef migrations add AddEmployeeEmail
```

Then apply the migration:

```
dotnet ef database update
```

Now EF Core adds the Email column to the Employees table.

### Why do we need migrations?

Imagine you are working on a project with multiple developers.

- Developer A adds a Salary column.
- Developer B adds a Department column.
- Developer C changes the Employee table structure.

Without a proper schema versioning mechanism, managing these changes across development, testing, and production environments becomes difficult.

Migrations help us:

1. Track database schema changes.
2. Maintain database version history.
3. Apply schema changes consistently across environments.
4. Add, modify, or remove database columns and tables.
5. Share schema changes through source control.

### **Important EF Core Migration Commands**

These are important commands to remember for interviews.

| Command                                     | Purpose                                  |
| ------------------------------------------- | ---------------------------------------- |
| `dotnet ef migrations add InitialCreate`  | Creates a migration                      |
| `dotnet ef migrations list`               | Lists migrations                         |
| `dotnet ef database update`               | Applies pending migrations               |
| `dotnet ef database update InitialCreate` | Updates database to a specific migration |
| `dotnet ef migrations remove`             | Removes the latest unapplied migration   |
| `dotnet ef migrations script`             | Generates SQL migration script           |
| `dotnet ef database drop`                 | Deletes the database                     |

**Important:** `dotnet ef database drop` is destructive. It deletes the database, so never run it against a database containing important data unless that is explicitly intended.

### **How do migrations work internally?**

This is an important interview question.

When we execute:

```
dotnet ef migrations add AddEmployeeEmail
```

EF Core performs the following operations:

**Step 1:** Compares the current EF Core model with the previous model snapshot.

**Step 2:** Identifies the differences.

**Step 3:** Generates a migration class containing the required schema changes.

For example:

```
public partial class AddEmployeeEmail : Migration
{
    protected override void Up(MigrationBuilder migrationBuilder)
    {
        migrationBuilder.AddColumn<string>(
            name: "Email",
            table: "Employees",
            type: "nvarchar(max)",
            nullable: true);
    }

    protected override void Down(MigrationBuilder migrationBuilder)
    {
        migrationBuilder.DropColumn(
            name: "Email",
            table: "Employees");
    }
}
```

Let's understand two important methods.

#### **Up() method**

Defines the changes to apply when moving forward.

Example: Add a column, create a table, or add an index.

#### **Down() method**

Defines how to reverse those changes.

Example: Remove the added column or drop the created table.

**Migration execution: Up()** - Apply changes and **Down()** - Reverse changes

Up and Down define opposite schema operations.

**Interview point:** Creating a migration does not immediately change the database. The database is changed when the migration is applied.

### **What is __EFMigrationsHistory?**

EF Core maintains a special database table named:

`__EFMigrationsHistory`

This table records which migrations have already been applied to the database.

For example:

| MigrationId                     | ProductVersion |
| ------------------------------- | -------------- |
| 20260101090000_InitialCreate    | 9.0.0          |
| 20260102100000_AddEmployeeEmail | 9.0.0          |

When we execute:

```
dotnet ef database update
```

EF Core checks this table and applies pending migrations.

This prevents already-applied migrations from being executed again.

### **What is ModelSnapshot?**

When we create a migration, EF Core also maintains a model snapshot file.

Example: `AppDbContextModelSnapshot.cs`

It represents the latest model structure known to the migrations system.

EF Core uses this snapshot to compare the current model with the previous model when generating future migrations.

Remember the difference:

- Migration class: Contains the schema changes.
- ModelSnapshot: Represents the latest model structure.
- __EFMigrationsHistory: Records migrations applied to the database.

These three are frequently confused in interviews.

### Important interview questions

Q1. What is migration in EF Core?

Migration is a feature used to manage database schema changes over time based on changes in the EF Core model.

Q2. Does creating a migration update the database?

No. Creating a migration generates migration files. We must apply it using dotnet ef database update to update the database.

Q3. What is the purpose of Up() and Down()?

- Up() applies schema changes.
- Down() reverses schema changes.

**Q4. What is**  **__** **EFMigrationsHistory?**

It is a table maintained by EF Core to track which migrations have been applied to the database.

**Q5. What is ModelSnapshot?**

It is a file representing the latest EF Core model state used to identify changes when generating new migrations.

**Q6. Can we generate SQL scripts from migrations?**

Yes.

```
dotnet ef migrations script
```

We can also generate scripts between specific migrations:

```
dotnet ef migrations script InitialCreate AddEmployeeEmail
```

This is useful when DBAs need to review and execute SQL scripts in production.

**Can we remove an applied migration?**

We should not simply remove an already-applied migration using `migrations remove`.

For an unapplied latest migration, we can use that command.

For an applied migration, we generally need to roll the database back to an earlier migration first, then remove the migration if appropriate. In shared or production environments, migration history must be handled carefully.

### Common interview traps

- migrations add does not update the database.
- database update applies pending migrations.
- Up() is forward; Down() is rollback.
- ModelSnapshot is not the same as __EFMigrationsHistory.
- Migrations track schema changes, not ordinary changes to employee records.
- Never casually modify or delete migrations that have already been applied to shared or production databases.
- SQL migration scripts can be reviewed before production deployment.

## **CRUD Operations**

CRUD stands for:

- C – Create
- R – Read
- U – Update
- D – Delete

These are the four basic operations performed on database records. We'll use an Employee example throughout this topic.

### **Create – Inserting data**

Suppose we want to insert a new employee into the database.

```
public async Task AddEmployee()
{
    var employee = new Employee
    {
        Name = "Arun",
        Salary = 40000
    };

    _context.Employees.Add(employee);

    await _context.SaveChangesAsync();
}
```

How does this work?

1. We create an Employee object.
2. Add() tells EF Core to track this entity with the Added state.
3. SaveChangesAsync() generates and executes the INSERT SQL query.
4. The employee is inserted into the database.

Conceptually, EF Core generates:

```
INSERT INTO Employees (Name, Salary)
VALUES ('Arun', 40000);
```

**Important interview point:**

`Add()` does not immediately insert data into the database. It marks the entity as Added. The actual database operation happens when `SaveChanges()` or `SaveChangesAsync()` is called.

### **Read – Retrieving data**

Reading means retrieving records from the database. There are several ways to retrieve data.

**A. Retrieve all employees**

```
var employees = await _context.Employees.ToListAsync();
```

**B. Retrieve an employee by ID**

```
var employee = await _context.Employees
    .FindAsync(1);
```

**C. Retrieve employees based on a condition**

```
var employees = await _context.Employees
    .Where(e => e.Salary > 40000)
    .ToListAsync();
```

EF Core translates LINQ expressions into SQL queries.

For example, the third query is conceptually equivalent to:

```
SELECT *
FROM Employees
WHERE Salary > 40000;
```

**Important:** `ToListAsync()` executes the query against the database and materializes the results into a list.

### **Update – Modifying data**

Suppose we want to update an employee's salary.

```
public async Task UpdateEmployee(int id)
{
    var employee = await _context.Employees
        .FindAsync(id);

    if (employee == null)
        return;

    employee.Salary = 60000;

    await _context.SaveChangesAsync();
}
```

How does this work?

1. Find the employee.
2. EF Core tracks the employee.
3. Modify the Salary property.
4. Call SaveChangesAsync().
5. EF Core detects the change and generates an UPDATE query.

Conceptually:

```
UPDATE Employees
SET Salary = 60000
WHERE Id = 1;
```

Notice that we did not explicitly call `Update()`.

Why? Because EF Core is already tracking the employee and automatically detects property changes.

**What does Update() do?** Consider this example:

```
_context.Employees.Update(employee);

await _context.SaveChangesAsync();
```

`Update()` marks the entity as Modified (and can mark reachable untracked entities as Modified according to graph tracking rules).

It is commonly used when working with disconnected entities, such as objects received from an API request.

We'll discuss tracking and entity states in detail later.

### **Delete – Removing data**

Suppose we want to delete an employee.

```
public async Task DeleteEmployee(int id)
{
    var employee = await _context.Employees
        .FindAsync(id);

    if (employee == null)
        return;

    _context.Employees.Remove(employee);

    await _context.SaveChangesAsync();
}
```

How does this work?

1. Find the employee.
2. Remove() marks the entity as Deleted.
3. SaveChangesAsync() executes the DELETE query.

Conceptually:

```
DELETE FROM Employees
WHERE Id = 1;
```

**Important:** `Remove()` does not immediately delete the database record. It marks the entity as Deleted. The deletion happens when changes are saved.

### **Important EF Core methods**

Let's summarize the commonly used methods.

| Method                    | Purpose                               |
| ------------------------- | ------------------------------------- |
| `Add()`                 | Adds a new entity                     |
| `AddRange()`            | Adds multiple entities                |
| `FindAsync()`           | Finds an entity using its primary key |
| `FirstOrDefaultAsync()` | Returns first matching record or null |
| `ToListAsync()`         | Retrieves results as a list           |
| `Update()`              | Marks an entity or graph as modified  |
| `Remove()`              | Marks an entity as deleted            |
| `SaveChangesAsync()`    | Persists tracked changes              |
| `AnyAsync()`            | Checks whether matching records exist |
| `CountAsync()`          | Counts matching records               |

### **What is SaveChanges() vs SaveChangesAsync()?**

This is a very common interview question.

Both methods persist tracked changes to the database.

| SaveChanges()                           | SaveChangesAsync()                                   |
| --------------------------------------- | ---------------------------------------------------- |
| Synchronous                             | Asynchronous                                         |
| Blocks the calling thread while waiting | Does not block the calling thread while awaiting I/O |
| Returns after completion                | Returns a Task containing the result                 |
| Useful for synchronous code             | Generally preferred in ASP.NET Core applications     |

Example:

```
_context.Employees.Add(employee);

_context.SaveChanges();
```

Asynchronous version:

```
_context.Employees.Add(employee);

await _context.SaveChangesAsync();
```

**Interview point:** Async operations are especially useful in web applications because database calls involve I/O waiting. They improve scalability by avoiding unnecessary thread blocking.

### **What happens if SaveChanges() fails?**

EF Core generally uses a transaction for the changes in a single `SaveChanges()` call when the database provider supports transactions.

If an operation fails, the transaction is rolled back, so the changes in that transaction are not partially committed.

However, you should handle exceptions appropriately.

Example:

```
try
{
    _context.Employees.Add(employee);

    await _context.SaveChangesAsync();
}
catch (DbUpdateException ex)
{
    // Handle database update error
}
```

`DbUpdateException` is commonly used to handle database update failures such as constraint violations.

### **Important interview questions**

**Q1. What are CRUD operations in EF Core?**

CRUD stands for Create, Read, Update, and Delete. EF Core provides methods such as Add(), querying with LINQ, Update(), and Remove() to perform these operations.

**Q2. Does Add() immediately insert a record into the database?**

No. Add() marks the entity as Added. The actual INSERT operation happens when SaveChanges() or SaveChangesAsync() is called.

**Q3. What is the difference between Update() and modifying an entity property?**

If the entity is already tracked, simply modifying its properties is enough. EF Core detects the changes automatically. Update() explicitly marks the entity as Modified.

Q4. What is the difference between FindAsync() and FirstOrDefaultAsync()?

- FindAsync() searches using the primary key and first checks whether the entity is already tracked by the current DbContext.
- FirstOrDefaultAsync() executes a LINQ query against the database and returns the first matching result or null.

**Q5. Why do we use SaveChangesAsync()?**

It asynchronously persists tracked changes to the database, helping ASP.NET Core applications avoid blocking threads during database I/O.

**Q6. Can we perform multiple CRUD operations with one SaveChanges() call?**

Yes. We can add, modify, and delete multiple entities and persist all tracked changes using one SaveChanges() call.

**Q7. What is DbUpdateException?**

It is an exception thrown when an error occurs while saving changes to the database.

### Common interview traps

1. Add() does not immediately execute INSERT.
2. Remove() does not immediately execute DELETE.
3. Update() is not always required when modifying a tracked entity.
4. SaveChangesAsync() persists all pending tracked changes in that DbContext, not just the most recently modified entity.
5. FindAsync() works using the primary key.
6. ToListAsync() executes the query and retrieves the results.
7. Never run multiple parallel operations on the same DbContext instance.

## **LINQ Queries with EF Core**

### **How does LINQ work with EF Core?**

LINQ (Language Integrated Query) allows us to query data using C# syntax.

In EF Core, we use LINQ to query database tables without manually writing SQL for every operation.

Example:

```
var employees = await _context.Employees
    .Where(e => e.Salary > 40000)
    .ToListAsync();
```

Here:

- _context.Employees accesses the Employee entity set.
- Where() filters employees.
- ToListAsync() executes the query against the database.
- EF Core translates the LINQ expression into SQL.

Conceptually, EF Core generates:

```
SELECT *
FROM Employees
WHERE Salary > 40000;
```

**Important interview point:** EF Core does not execute every LINQ operation in memory. It translates supported query expressions into SQL and executes them in the database.

### IQueryable vs IEnumerable in EF Core

This is one of the most important EF Core interview questions.

#### **IQueryable**

IQueryable builds an expression tree representing a query that can be translated by a query provider.

Example:

```
IQueryable<Employee> employees =
    _context.Employees.Where(e => e.Salary > 40000);
```

At this point, the query has been constructed but not executed.

When we call:

```
var result = await employees.ToListAsync();
```

EF Core translates the query into SQL and executes it against the database.

#### **IEnumerable**

`IEnumerable` represents a sequence that can be iterated in memory.

Example:

```
IEnumerable<Employee> employees =
    _context.Employees.ToList();

var result = employees
    .Where(e => e.Salary > 40000);
```

Here, `ToList()` first retrieves all employees from the database.

Then `Where()` filters the employees in application memory.

#### **Difference**

| IQueryable                                          | IEnumerable                                                   |
| --------------------------------------------------- | ------------------------------------------------------------- |
| Represents a queryable data source                  | Represents an enumerable sequence                             |
| Uses expression trees for query composition         | Uses delegates for in-memory LINQ operations                  |
| EF Core can translate supported operations into SQL | Operations after materialization execute in memory            |
| Filtering can happen at database level              | Filtering happens in memory when applied to materialized data |

#### **Important performance difference**

IQueryable

```
var employees = await _context.Employees
    .Where(e => e.Salary > 40000)
    .ToListAsync();
```

Database filters records and returns matching employees.

IEnumerable after ToList()

```
var employees = _context.Employees.ToList()
    .Where(e => e.Salary > 40000);
```

All employees are retrieved first, then filtered in memory.

**Interview trap:** IEnumerable itself does not always mean in-memory execution. An IEnumerable can wrap a database-backed query. What matters is where execution happens and whether the query has already been materialized.

### **What is Deferred Execution?**

Deferred execution means a query is not executed when it is defined. It executes when the results are actually requested.

Example:

```
var employees = _context.Employees
    .Where(e => e.Salary > 40000);
```

At this point, EF Core has constructed the query, but it has not executed it.

Now:

```
var result = await employees.ToListAsync();
```

The query executes against the database.

Common methods that trigger query execution include:

| Method                         | Purpose                                   |
| ------------------------------ | ----------------------------------------- |
| `ToList()`/`ToListAsync()` | Retrieves results as a list               |
| `First()`/`FirstAsync()`   | Retrieves the first matching record       |
| `FirstOrDefaultAsync()`      | Retrieves first match or default          |
| `SingleOrDefaultAsync()`     | Retrieves zero or one matching record     |
| `CountAsync()`               | Returns count                             |
| `AnyAsync()`                 | Checks whether any matching record exists |

**Important:** `ToListAsync()` materializes the query results. Once materialized, subsequent LINQ operations on the resulting list execute in memory.

### **Filtering using Where()**

`Where()` is used to filter records based on a condition.

Example:

```
var employees = await _context.Employees
    .Where(e => e.Salary > 50000)
    .ToListAsync();
```

Generated SQL conceptually:

```
SELECT *
FROM Employees
WHERE Salary > 50000;
```

Multiple conditions are also possible:

```
var employees = await _context.Employees
    .Where(e => e.Salary > 50000 && e.Name.StartsWith("A"))
    .ToListAsync();
```

EF Core translates supported expressions into SQL.

### **Sorting using OrderBy() and OrderByDescending()**

These methods are used to sort database records.

Ascending order:

```
var employees = await _context.Employees
    .OrderBy(e => e.Salary)
    .ToListAsync();
```

Descending order:

```
var employees = await _context.Employees
    .OrderByDescending(e => e.Salary)
    .ToListAsync();
```

Generated SQL conceptually:

```
SELECT *
FROM Employees
ORDER BY Salary DESC;
```

For multiple sorting conditions, we use `ThenBy()` and `ThenByDescending()`.

```
var employees = await _context.Employees
    .OrderBy(e => e.DepartmentId)
    .ThenByDescending(e => e.Salary)
    .ToListAsync();
```

### **Projection using Select()**

Projection means selecting only the required properties instead of retrieving the entire entity.

Example:

```
var employees = await _context.Employees
    .Select(e => new
    {
        e.Name,
        e.Salary
    })
    .ToListAsync();
```

Instead of retrieving every column, EF Core selects only the required columns.

Conceptually:

```
SELECT Name, Salary
FROM Employees;
```

Why is projection important?

- Reduces unnecessary data retrieval.
- Improves query performance.
- Reduces memory usage.
- Useful when returning DTOs from Web APIs.

### **What is Include() in EF Core?**

`Include()` is used to load related entities along with the main entity.

Suppose we have two entities:

```
public class Employee
{
    public int Id { get; set; }
    public string Name { get; set; }

    public int DepartmentId { get; set; }
    public Department Department { get; set; }
}

public class Department
{
    public int Id { get; set; }
    public string DepartmentName { get; set; }
}
```

Now suppose we want employees along with their department details.

```
var employees = await _context.Employees
    .Include(e => e.Department)
    .ToListAsync();
```

Here:

- Employees are the main entities.
- Department is the related entity.
- Include() loads the related Department data.

Conceptually, EF Core may generate a SQL query using a JOIN.

**Important:** `Include()` is commonly associated with eager loading. We will study eager, lazy, and explicit loading separately in the relationships section of our roadmap.

### **Important interview questions**

**Q1. How does LINQ work with EF Core?**

LINQ allows us to write database queries using C# syntax. EF Core translates supported LINQ expressions into SQL and executes them against the database.

**Q2. What is the difference between IQueryable and IEnumerable?**

IQueryable supports expression-tree-based query composition, allowing EF Core to translate supported operations into SQL. IEnumerable represents an enumerable sequence, and operations on materialized collections execute in memory.

**Q3. What is deferred execution?**

Deferred execution means a query is not executed when it is defined. It executes when a terminal operation such as ToListAsync(), FirstOrDefaultAsync(), or CountAsync() is called.

**Q4. What is projection in EF Core?**

Projection means selecting only required properties using Select(), rather than retrieving the complete entity.

**Q5. What is Include() used for?**

Include() is used to load related entities along with the main entity. It is commonly used for eager loading.

**Q6. Does EF Core execute LINQ queries in memory?**

Not necessarily. EF Core translates supported query expressions into SQL and executes them in the database. Operations performed after materialization execute in memory.

**Q7. What happens if EF Core cannot translate a LINQ expression?**

In EF Core 3.0 and later, an untranslatable expression in most query positions causes a runtime exception rather than silently evaluating the entire query on the client. Explicit client evaluation can be requested using methods such as AsEnumerable().

### Common interview traps

1. Where() on an IQueryable does not immediately execute the database query.
2. ToListAsync() executes and materializes the query.
3. Filtering before ToListAsync() generally happens in SQL.
4. Filtering after ToList() happens in memory.
5. Select() helps retrieve only required columns.
6. Include() loads related entities; it is not the same as Select().
7. EF Core does not translate every possible C# method into SQL.
8. Avoid retrieving entire tables when only a few records are needed.

## **Change Tracking**

### **What is Change Tracking in EF Core?**

Change Tracking is a feature in EF Core that automatically tracks changes made to entity objects.

It helps EF Core identify:

- Which entities are newly added.
- Which entities have been modified.
- Which entities have been deleted.
- Which entities have not changed.

Based on this information, EF Core generates the appropriate SQL commands when we call `SaveChanges()` or `SaveChangesAsync()`.

**In simple terms:** EF Core remembers the original state of an entity and checks whether its properties have changed.

#### **Practical example**

Suppose we have an Employee table:

| Id | Name | Salary |
| -- | ---- | ------ |
| 1  | Arun | 40000  |
| 2  | Ravi | 50000  |

We want to update Arun's salary.

```
var employee = await _context.Employees
    .FirstOrDefaultAsync(e => e.Id == 1);

employee.Salary = 60000;

await _context.SaveChangesAsync();
```

What happens internally?

1. EF Core retrieves Arun from the database.
2. EF Core starts tracking the Employee entity.
3. Initially, its state is Unchanged.
4. We modify the Salary property.
5. EF Core detects the change.
6. The entity becomes Modified.
7. SaveChangesAsync() generates an UPDATE query.

Conceptually, EF Core executes:

```
UPDATE Employees
SET Salary = 60000
WHERE Id = 1;
```

Notice something important:

**We didn't explicitly call **`Update()`**.**

Why? Because EF Core was already tracking the employee and automatically detected the property change.

### **What are Entity States in EF Core?**

EF Core maintains different states for tracked entities.

There are five important entity states.

| Entity State | Meaning                            |
| ------------ | ---------------------------------- |
| Added        | New entity waiting to be inserted  |
| Unchanged    | Entity has no detected changes     |
| Modified     | Existing entity has been modified  |
| Deleted      | Entity is marked for deletion      |
| Detached     | Entity is not tracked by DbContext |

#### **A. Added**

When we add a new entity:

```
_context.Employees.Add(employee);
```

Its state becomes: `Added`

The record will be inserted when `SaveChangesAsync()` is called.

#### **B. Unchanged**

When we retrieve an entity from the database:

```
var employee = await _context.Employees.FindAsync(1);
```

Its initial state is generally: `Unchanged`

No changes have been made yet.

#### **C. Modified**

When we modify a tracked entity:

```
employee.Salary = 70000;
```

After change detection, its state becomes: `Modified`

EF Core will generate an UPDATE when changes are saved.

#### **D. Deleted**

When we remove an entity:

```
_context.Employees.Remove(employee);
```

Its state becomes: `Deleted`

EF Core generates a DELETE when changes are saved.

#### **E. Detached**

When an entity is not being tracked by the current DbContext, its state is:

`Detached`

For example:

```
var employee = new Employee
{
    Id = 1,
    Name = "Arun"
};
```

Simply creating an object does not automatically make it tracked.

**Entity state lifecycle:**

**1. Detached** - Entity is not tracked [level 1]

**2. Added / Unchanged** - Entity starts being tracked [level 2]

**3. Modified** - Property changed [level 3]

**4. Deleted** - Entity removed [level 3]

After SaveChanges succeeds, Added and Modified entities normally become Unchanged. Deleted entities become Detached.

### **How does EF Core detect changes?**

By default, EF Core uses a mechanism called **Snapshot Change Tracking**.

When EF Core starts tracking an entity, it takes a snapshot of its original property values.

Later, when change detection runs, EF Core compares the current property values with the original snapshot.

Example:

Original values:

```
Name = Arun
Salary = 40000
```

Modified values:

```
Name = Arun
Salary = 60000
```

EF Core identifies that Salary has changed. It marks the entity as Modified.

This process is called Snapshot Change Tracking.

**Important:** EF Core normally performs automatic change detection during operations such as `SaveChanges()` and when accessing certain change-tracking APIs. You can also trigger it manually using `ChangeTracker.DetectChanges()`.

### **How can we check an entity's state?**

EF Core provides the `Entry()` method.

Example:

```
var employee = await _context.Employees.FindAsync(1);
var state = _context.Entry(employee).State;
Console.WriteLine(state);
```

Output:

```
Unchanged
```

Now modify the employee:

```
employee.Salary = 70000;
_context.ChangeTracker.DetectChanges();
Console.WriteLine(_context.Entry(employee).State);
```

Output:

```
Modified
```

We can also explicitly change an entity's state:

```
_context.Entry(employee).State = EntityState.Modified;
```

This manually marks the entity as Modified.

Be careful: marking an entity as Modified can cause EF Core to update more properties than you intended.

### Why is Change Tracking important?

Change Tracking provides several benefits:

1. Automatically detects entity modifications.
2. Generates appropriate INSERT, UPDATE, and DELETE statements.
3. Avoids manually writing update queries for tracked entities.
4. Helps maintain consistency between application objects and database records.
5. Supports relationship and entity graph management.

### Important interview questions

Q1. What is Change Tracking in EF Core?

Change Tracking is a feature that tracks entity states and detects modifications made to entities. EF Core uses this information to generate the appropriate database operations when SaveChanges() is called.

Q2. What are the five entity states in EF Core?

Added, Unchanged, Modified, Deleted, and Detached.

Q3. What is the default state of an entity retrieved from the database?

Unchanged, assuming it is retrieved using a tracking query and no modifications have been made.

Q4. How does EF Core detect changes?

By default, EF Core uses Snapshot Change Tracking. It stores original property values and compares them with current values during change detection.

Q5. Is Update() required when modifying a tracked entity?

No. EF Core automatically detects property modifications on tracked entities. Calling SaveChanges() is sufficient.

Q6. What happens to an entity's state after SaveChanges()?

- Added becomes Unchanged.
- Modified becomes Unchanged.
- Deleted becomes Detached.

**Q7. What is EntityState.Detached?**

It means the entity is not currently tracked by the DbContext.

**Q8. Can we manually change an entity's state?**

Yes. We can use:

```
_context.Entry(employee).State = EntityState.Modified;
```

Common interview traps

- Retrieving an entity using a normal tracking query generally starts tracking it.
- Creating a C# object does not automatically make it tracked.
- Modifying a tracked entity does not require calling Update().
- SaveChangesAsync() automatically performs change detection by default.
- AsNoTracking() queries do not track returned entities by default.
- Change Tracking is managed by DbContext.
- After successfully saving changes, Modified entities normally become Unchanged.

## **Entity States in EF Core**

### **What are Entity States?**

Entity States tell EF Core the current status of an entity being tracked by DbContext.

EF Core provides an enum called `EntityState`.

```
public enum EntityState
{
    Detached,
    Unchanged,
    Deleted,
    Modified,
    Added
}
```

Let's understand each state with practical examples.

#### **A. Added**

Indicates that a new entity needs to be inserted into the database.

```
var employee = new Employee
{
    Name = "Arun",
    Salary = 40000
};

_context.Employees.Add(employee);

Console.WriteLine(_context.Entry(employee).State);
```

Output:

```
Added
```

When we call:

```
await _context.SaveChangesAsync();
```

EF Core executes an INSERT query.

#### **B. Unchanged**

Indicates that an entity is being tracked but no changes have been detected.

```
var employee = await _context.Employees.FindAsync(1);

Console.WriteLine(_context.Entry(employee).State);
```

Output:

```
Unchanged
```

This is generally the initial state when retrieving an entity using a tracking query.

#### **C. Modified**

Indicates that an existing entity has been modified.

```
var employee = await _context.Employees.FindAsync(1);

employee.Salary = 60000;

await _context.SaveChangesAsync();
```

EF Core detects the modification and marks the entity as Modified.

#### **D. Deleted**

Indicates that an existing entity is marked for deletion.

```
var employee = await _context.Employees.FindAsync(1);

_context.Employees.Remove(employee);

Console.WriteLine(_context.Entry(employee).State);
```

Output:

```
Deleted
```

The actual DELETE query executes when changes are saved.

#### **E. Detached**

Indicates that an entity is not currently tracked by DbContext.

```
var employee = new Employee
{
    Id = 1,
    Name = "Arun"
};

Console.WriteLine(_context.Entry(employee).State);
```

Output:

```
Detached
```

Simply creating an object does not automatically make it tracked.

### **Difference between Add(), Attach(), and Update()**

Important interview question. This is one of the most frequently asked EF Core questions.

All three methods start or modify tracking, but they have different purposes.

#### **A. Add()**

`Add()` marks an entity as Added.

```
var employee = new Employee
{
    Name = "Kumar",
    Salary = 50000
};

_context.Employees.Add(employee);
```

Entity state: `Added`

When SaveChanges() is called, EF Core inserts a new record.

#### **B. Attach()**

`Attach()` starts tracking an entity in the Unchanged state.

```
var employee = new Employee
{
    Id = 1,
    Name = "Arun",
    Salary = 40000
};

_context.Employees.Attach(employee);
```

Entity state: `Unchanged`

This is useful when we have an existing entity but it is not currently tracked by the DbContext.

For example, an entity may come from an API request or another source.

If we modify a property after attaching it:

```
employee.Salary = 60000;

await _context.SaveChangesAsync();
```

EF Core detects the change and updates the database.

**Important:** Attach does not verify that the record actually exists in the database. It starts tracking the object based on the assumption that it represents an existing entity.

#### **C. Update()**

`Update()` marks an entity as Modified.

```
var employee = new Employee
{
    Id = 1,
    Name = "Arun",
    Salary = 60000
};

_context.Employees.Update(employee);

await _context.SaveChangesAsync();
```

Entity state: `Modified`

EF Core generates an UPDATE operation.

For a disconnected entity, Update() generally marks all mapped properties as modified, potentially overwriting existing database values with default values if the object is incomplete.

### **Add vs Attach vs Update – Comparison**

| Method       | Initial entity state | Database operation on SaveChanges |
| ------------ | -------------------- | --------------------------------- |
| `Add()`    | Added                | INSERT                            |
| `Attach()` | Unchanged            | No operation if unchanged         |
| `Update()` | Modified             | UPDATE                            |

**Quick memory trick**

**Add()** - INSERT - New entity

**Attach()** - NO CHANGE - Existing entity, initially unchanged

**Update()** - UPDATE - Existing entity, marked modified

**Interview trap:** These methods can also affect related entities in an entity graph. Their state behavior is not always limited to just the root entity.

### **What is ChangeTracker?**

`ChangeTracker` is a property of DbContext that provides access to information about entities being tracked.

Example:

```
var employee = await _context.Employees.FindAsync(1);

employee.Salary = 70000;

var entries = _context.ChangeTracker.Entries();

foreach (var entry in entries)
{
    Console.WriteLine(entry.Entity.GetType().Name);
    Console.WriteLine(entry.State);
}
```

Possible output:

```
Employee
Modified
```

We can also check whether an entity is being tracked:

```
bool isTracked = _context.Entry(employee).State
                         != EntityState.Detached;
```

**Interview point:** ChangeTracker helps us inspect and manage tracked entities.

### Real-world scenario: Updating an entity from an API

Suppose an API receives employee details from a frontend. The entity is not automatically tracked by the current DbContext because it came from the HTTP request.

One approach is:

```
[HttpPut("{id}")]
public async Task<IActionResult> UpdateEmployee(
    int id, Employee employee)
{
    if (id != employee.Id)
        return BadRequest();

    _context.Employees.Update(employee);

    await _context.SaveChangesAsync();

    return NoContent();
}
```

However, this approach can overwrite fields that the client did not provide.

A safer approach for many applications is to retrieve the existing entity and update only the allowed properties:

```
[HttpPut("{id}")]
public async Task<IActionResult> UpdateEmployee(
    int id, Employee employee)
{
    var existingEmployee = await _context.Employees
        .FindAsync(id);

    if (existingEmployee == null)
        return NotFound();

    existingEmployee.Name = employee.Name;
    existingEmployee.Salary = employee.Salary;

    await _context.SaveChangesAsync();

    return NoContent();
}
```

Why is this better?

- The existing entity is already tracked.
- We update only the intended properties.
- EF Core detects changes automatically.
- We avoid accidentally overwriting unrelated fields.

In production APIs, DTOs are commonly used instead of accepting entity classes directly.

### **Important interview questions**

**Q1. What are the five entity states in EF Core?**

Added, Unchanged, Modified, Deleted, and Detached.

**Q2. What is the difference between Add() and Attach()?**

Add() marks an entity as Added, so EF Core inserts it when changes are saved.

Attach() marks an entity as Unchanged, assuming it represents an existing record.

**Q3. What is the difference between Attach() and Update()?**

Attach() initially marks an entity as Unchanged, whereas Update() generally marks it as Modified.

**Q4. Does Update() immediately execute an UPDATE query?**

No. It marks the entity as Modified. The SQL UPDATE executes when SaveChanges() or SaveChangesAsync() is called.

**Q5. What is ChangeTracker?**

ChangeTracker is the DbContext component responsible for tracking entity states and detecting changes.

**Q6. What happens after SaveChanges() for a Deleted entity?**

After successful deletion, the entity becomes Detached.

**Q7. Can Attach() be used for an entity that doesn't exist in the database?**

It can attach the object without checking database existence. However, attaching a nonexistent entity does not insert it. Saving an unchanged attached entity normally performs no INSERT or UPDATE.

### Common interview traps

1. Add() means INSERT, not UPDATE.
2. Attach() means Unchanged initially.
3. Update() generally marks all mapped properties as Modified.
4. Attach() does not check whether the record exists.
5. Update() does not immediately execute SQL.
6. ChangeTracker belongs to DbContext.
7. Updating a tracked entity usually doesn't require calling Update().
8. Be careful when using Update() with partially populated API request objects.

## **Loading Related Data in EF Core**

In EF Core, related data means data connected through navigation properties.

For example, imagine two tables:

- Department
- Employee

One department can have many employees.

```
public class Department
{
    public int Id { get; set; }
    public string Name { get; set; }

    public ICollection<Employee> Employees { get; set; }
}

public class Employee
{
    public int Id { get; set; }
    public string Name { get; set; }

    public int DepartmentId { get; set; }
    public Department Department { get; set; }
}
```

When you retrieve a department, you may also want its employees.

EF Core provides three ways to load related data:

1. Eager Loading
2. Lazy Loading
3. Explicit Loading

### 1. Eager Loading — Include()

Eager Loading means retrieving the main entity and its related data as part of the same query.

```
var departments = await _context.Departments
    .Include(d => d.Employees)
    .ToListAsync();
```

Here:

- Departments retrieves departments.
- Include() tells EF Core to load related employees.
- EF Core generally generates SQL using a JOIN (depending on the query and configuration).

To load multiple levels of related data, use `ThenInclude()`:

```
var departments = await _context.Departments
    .Include(d => d.Employees)
        .ThenInclude(e => e.Address)
    .ToListAsync();
```

This loads: `Department → Employees → Address`

**When to use it:** When you already know that you need related data.

### 2. Lazy Loading

Lazy Loading means related data is loaded automatically when you access its navigation property.

For example:

```
var department = await _context.Departments
    .FirstAsync();

var employees = department.Employees;
```

When `department.Employees` is accessed, EF Core can automatically execute another database query.

To use proxy-based lazy loading, configure the package and options:

```
dotnet add package Microsoft.EntityFrameworkCore.Proxies
```

```
services.AddDbContext<AppDbContext>(options =>
    options
        .UseLazyLoadingProxies()
        .UseSqlServer(connectionString));
```

Navigation properties must generally be `virtual`, and the entity classes must be inheritable.

```
public virtual ICollection<Employee> Employees { get; set; }
```

Important: Lazy Loading can cause the N+1 query problem.

For example, if you retrieve 100 departments and access employees for each department, EF Core may execute:

- 1 query to retrieve departments.
- 100 additional queries to retrieve employees.

That's 101 queries!

**When to use it:** When related data is needed occasionally and you understand the additional-query behavior.

### 3. Explicit Loading

Explicit Loading means manually requesting related data when you decide it is needed.

```
var department = await _context.Departments
    .FirstAsync();

await _context.Entry(department)
    .Collection(d => d.Employees)
    .LoadAsync();
```

For a reference navigation property:

```
await _context.Entry(employee)
    .Reference(e => e.Department)
    .LoadAsync();
```

Unlike Lazy Loading, EF Core does not automatically load the relationship when you access the property. You explicitly call `LoadAsync()`.

**When to use it:** When you want control over exactly when related data is retrieved.

### **Comparison: Eager vs Lazy vs Explicit**

| Feature          | Eager              | Lazy               | Explicit        |
| ---------------- | ------------------ | ------------------ | --------------- |
| How it loads     | With initial query | On property access | Manual request  |
| Method           | `Include()`      | Automatic          | `LoadAsync()` |
| Control          | Before query       | Automatic          | Manual          |
| N+1 risk         | Possible           | High               | Possible        |
| Additional setup | No                 | Yes, for proxies   | No              |

### **Important interview questions**

**Q1. What is the difference between Eager Loading and Lazy Loading?**

Eager Loading retrieves related data along with the main entity using `Include()`. Lazy Loading retrieves related data automatically when the navigation property is accessed.

**Q2. What is Explicit Loading?**

Explicit Loading allows developers to manually load related entities using `DbContext.Entry()` and `LoadAsync()`.

**Q3. Which loading approach is generally preferred in Web APIs?**

Eager Loading is often a good choice because the required relationships are clear in the query. It also helps avoid unexpected database queries during response serialization.

**Q4. Does **`Include()`** always generate a SQL JOIN?**

Not necessarily. EF Core can use a single query with JOINs or split queries, depending on configuration and query options.

For example:

```
var departments = await _context.Departments
    .Include(d => d.Employees)
    .AsSplitQuery()
    .ToListAsync();
```

`AsSplitQuery()` executes multiple SQL queries instead of one large JOIN query. This can help avoid duplicated data in certain complex relationships.

Interview trap: N+1 Query problem

Lazy Loading is convenient, but accessing navigation properties inside loops or during serialization can trigger many unexpected database queries. Always be aware of the N+1 problem.

## **AsNoTracking() in EF Core**

### What is AsNoTracking()?

By default, EF Core tracks entities retrieved from the database.

It keeps track of:

- The entity's original values.
- Changes made to its properties.
- The entity's current state.

When you call `SaveChanges()`, EF Core uses this information to identify changes and generate SQL.

But what if you're only retrieving data and displaying it? You don't need change tracking in that case.

That's where `AsNoTracking()` comes in. It tells EF Core not to track the returned entities.

### **Example**

#### **Without AsNoTracking:**

```
var employees = await _context.Employees
    .ToListAsync();
```

EF Core tracks the retrieved employees by default.

#### **With AsNoTracking:**

```
var employees = await _context.Employees
    .AsNoTracking()
    .ToListAsync();
```

EF Core retrieves the employees without tracking them.

### Why use AsNoTracking()?

It can improve performance for read-only queries because EF Core doesn't need to maintain change-tracking information for the returned entities.

Common use cases:

- GET APIs.
- Reports.
- Dashboards.
- Read-only screens.
- Data exports.

### **What happens if you modify an entity retrieved using AsNoTracking()?**

Consider:

```
var employee = await _context.Employees
    .AsNoTracking()
    .FirstAsync(e => e.Id == 1);

employee.Name = "John";
await _context.SaveChangesAsync();
```

**Will the database be updated?** No. Because the entity isn't tracked, EF Core doesn't automatically detect that modification.

If you want to update it, you must attach it or use another tracked entity.

For example:

```
_context.Employees.Update(employee);
await _context.SaveChangesAsync();
```

Be careful: `Update()` generally marks all mapped properties as modified. This can unintentionally overwrite database values if the object contains incomplete data.

A safer approach for many update scenarios is to fetch the existing entity as tracked and modify only the required properties.

### **AsNoTracking() vs AsTracking()**

| Feature                                          | AsTracking()            | AsNoTracking()    |
| ------------------------------------------------ | ----------------------- | ----------------- |
| Tracks entities                                  | Yes                     | No                |
| Detects property changes                         | Yes                     | No                |
| SaveChanges automatically persists modifications | Yes                     | No                |
| Memory overhead                                  | Generally higher        | Generally lower   |
| Typical use                                      | Insert/update workflows | Read-only queries |

`AsTracking()` explicitly enables tracking, even if the context has been configured with no-tracking queries by default.

### **Global No-Tracking Configuration**

You can configure a DbContext to use no-tracking queries by default:

```
services.AddDbContext<AppDbContext>(options =>
    options
        .UseSqlServer(connectionString)
        .UseQueryTrackingBehavior(
            QueryTrackingBehavior.NoTracking));
```

If a particular query needs tracking, use:

```
var employee = await _context.Employees
    .AsTracking()
    .FirstAsync(e => e.Id == 1);
```

### **AsNoTrackingWithIdentityResolution()**

There is another useful method:

```
var departments = await _context.Departments
    .AsNoTrackingWithIdentityResolution()
    .Include(d => d.Employees)
    .ToListAsync();
```

It doesn't track entities in the normal DbContext change tracker, but it uses temporary identity resolution to avoid creating duplicate entity instances for the same database identity within the query results.

This is useful when loading related data that may reference the same entity multiple times.

### **Important interview questions**

**Q1. What is AsNoTracking() in EF Core?**

It retrieves entities without enabling change tracking, making it useful for read-only queries.

**Q2. Does AsNoTracking() improve performance?**

It can improve read-query performance and reduce memory overhead because EF Core doesn't maintain normal change-tracking information.

**Q3. Can we update an entity retrieved using AsNoTracking()?**

Yes, but we must attach or explicitly mark it for update, or fetch a tracked entity and modify it.

**Q4. Is AsNoTracking() enabled by default?**

No. Tracking is the default behavior for entity queries unless the context's query tracking behavior is configured otherwise.

**Q5. What is the difference between AsNoTracking() and AsNoTrackingWithIdentityResolution()?**

Both avoid normal DbContext tracking. The second additionally resolves repeated entity identities within the query results.

Interview trap: `AsNoTracking()` does not mean that EF Core cannot execute SQL or retrieve data. It only disables normal change tracking for the returned entities.

## **Transactions in EF Core**

### **What is a transaction?**

A transaction is a group of database operations that are treated as a single unit.

The main principle is ACID:

- Atomicity: Either all operations succeed or none are applied.
- Consistency: Data remains valid according to database rules.
- Isolation: Concurrent transactions should not interfere improperly.
- Durability: Once committed, changes are persisted.

### **Does EF Core automatically use transactions?**

Yes. An important interview point:

When you call `SaveChanges()` or `SaveChangesAsync()`, EF Core automatically wraps multiple database changes in a transaction when the database provider supports transactions.

Example:

```
var employee1 = new Employee
{
    Name = "John"
};

var employee2 = new Employee
{
    Name = "David"
};

_context.Employees.Add(employee1);
_context.Employees.Add(employee2);

await _context.SaveChangesAsync();
```

Both inserts are normally executed within one transaction.

If one operation fails, the transaction is rolled back, so the changes from that `SaveChangesAsync()` call aren't partially committed.

**Important:** This automatic transaction applies to a single `SaveChanges()` call. It doesn't automatically combine multiple separate calls into one transaction.

### **Why do we need manual transactions?**

Suppose you're transferring money between two bank accounts.

You need to:

1. Deduct ₹1,000 from Account A.
2. Add ₹1,000 to Account B.

Both operations must succeed together. If money is deducted but not added to the second account, the data becomes inconsistent.

We can use a manual transaction.

### **How to implement a transaction in EF Core**

EF Core provides `BeginTransactionAsync()`, `CommitAsync()`, and `RollbackAsync()`.

```
using var transaction =
    await _context.Database.BeginTransactionAsync();

try
{
    var accountA = await _context.Accounts.FindAsync(1);
    var accountB = await _context.Accounts.FindAsync(2);

    accountA.Balance -= 1000;
    accountB.Balance += 1000;

    await _context.SaveChangesAsync();

    await transaction.CommitAsync();
}
catch
{
    await transaction.RollbackAsync();
    throw;
}
```

Explanation:

- BeginTransactionAsync() starts the transaction.
- SaveChangesAsync() sends the changes to the database.
- CommitAsync() permanently commits the transaction.
- RollbackAsync() cancels the uncommitted database changes.
- throw propagates the exception to the caller.

The `using` statement ensures the transaction is disposed.

### **Can we have multiple SaveChanges() calls in one transaction?**

Yes. This is one of the most important reasons to use manual transactions.

```
await using var transaction =
    await _context.Database.BeginTransactionAsync();

try
{
    _context.Employees.Add(new Employee
    {
        Name = "John"
    });

    await _context.SaveChangesAsync();

    _context.Departments.Add(new Department
    {
        Name = "IT"
    });

    await _context.SaveChangesAsync();

    await transaction.CommitAsync();
}
catch
{
    await transaction.RollbackAsync();
    throw;
}
```

Even though there are two `SaveChangesAsync()` calls, both belong to the same manually managed transaction.

If the second operation fails and the transaction is rolled back, the first operation is rolled back too.

### **Transaction vs SaveChanges()**

| Feature                                       | SaveChanges()                  | Manual Transaction   |
| --------------------------------------------- | ------------------------------ | -------------------- |
| Creates transaction automatically             | Yes, when supported and needed | Explicitly started   |
| Multiple operations in one call               | Yes                            | Yes                  |
| Multiple SaveChanges calls in one transaction | No, not automatically          | Yes                  |
| Commit/rollback control                       | Automatic                      | Developer controlled |

### Important interview questions

Q1. Does EF Core support transactions?

Yes. EF Core supports database transactions through Database.BeginTransaction() and related APIs.

Q2. Does SaveChanges() automatically create a transaction?

Yes. When supported by the provider, EF Core uses a transaction for the changes in a single SaveChanges() call.

Q3. Why do we need manual transactions?

When multiple database operations or multiple SaveChanges() calls must succeed or fail together.

Q4. What happens if an exception occurs before CommitAsync()?

If the transaction is rolled back, its uncommitted database changes are discarded.

Q5. What is the difference between Commit and Rollback?

- Commit permanently applies the transaction's changes.
- Rollback cancels its uncommitted changes.

Interview traps

- Don't assume multiple SaveChangesAsync() calls automatically belong to one transaction.
- Don't call CommitAsync() before all required operations succeed.
- Don't swallow exceptions after rollback; normally rethrow them or handle them appropriately.
- A database transaction cannot automatically roll back external operations such as sending an email or calling another API.

## **Concurrency Handling in EF Core**

### What is concurrency?

Concurrency occurs when multiple users or processes access and modify the same database record at the same time. Let's understand with an example.

Suppose an employee's salary is ₹50,000.

Two users open the same employee record:

- User A reads salary: ₹50,000.
- User B reads salary: ₹50,000.

Then:

- User A changes salary to ₹55,000 and saves.
- User B changes salary to ₹60,000 and saves.

User B's update may overwrite User A's change. This is called a **lost update problem**.

EF Core provides concurrency handling to help prevent this.

### Types of concurrency handling

There are two commonly discussed approaches:

1. Optimistic concurrency
2. Pessimistic concurrency

#### **Optimistic concurrency**

Assumes conflicts are uncommon. It allows multiple users to read data, but checks whether the data has changed before updating it.

EF Core supports this through concurrency tokens.

#### **Pessimistic concurrency**

Locks database records to prevent other transactions from modifying them while a transaction holds the lock.

This is generally implemented using database-specific locking mechanisms and transaction isolation levels. EF Core doesn't provide one universal API for pessimistic locking.

### **What is a Concurrency Token?**

A concurrency token is a property EF Core checks when updating or deleting an entity.

If the value has changed since the entity was read, EF Core detects a conflict.

For example:

```
public class Employee
{
    public int Id { get; set; }

    public string Name { get; set; }

    public decimal Salary { get; set; }

    [ConcurrencyCheck]
    public decimal SalaryVersion { get; set; }
}
```

When EF Core updates this entity, it includes the original `SalaryVersion` value in the SQL `WHERE` condition.

Conceptually:

```
UPDATE Employees
SET Salary = 60000
WHERE Id = 1 AND SalaryVersion = 50000;
```

If another user has changed `SalaryVersion`, the update affects zero rows.

EF Core then throws a `DbUpdateConcurrencyException`.

**Important:** The application must update the concurrency token whenever appropriate. A manually managed token is not automatically changed just because it has `[ConcurrencyCheck]`.

### **What is RowVersion?**

In SQL Server, `rowversion` is a database-generated binary value that changes whenever the row is updated.

It is commonly used for optimistic concurrency.

Example:

```
public class Employee
{
    public int Id { get; set; }

    public string Name { get; set; }

    public decimal Salary { get; set; }

    [Timestamp]
    public byte[] RowVersion { get; set; }
}
```

Alternatively, configure it using Fluent API:

```
modelBuilder.Entity<Employee>()
    .Property(e => e.RowVersion)
    .IsRowVersion();
```

SQL Server automatically generates a new rowversion value when the record changes.

EF Core uses the original rowversion value when updating the record.

Conceptually:

```
UPDATE Employees
SET Salary = 60000
WHERE Id = 1 AND RowVersion = @OriginalRowVersion;
```

If the rowversion no longer matches, the update affects zero rows and EF Core throws `DbUpdateConcurrencyException`.

**Note:** SQL Server's `rowversion` is not a date or time. It is a database-generated binary version value. Other database providers may implement concurrency tokens differently.

### **How to handle DbUpdateConcurrencyException**

Example:

```
try
{
    employee.Salary = 60000;

    await _context.SaveChangesAsync();
}
catch (DbUpdateConcurrencyException)
{
    // Handle concurrency conflict
}
```

In a real application, you need a clear conflict-resolution strategy.

Common approaches:

- Client wins: Apply the current user's changes over the latest database values.
- Database wins: Discard the user's changes and use the latest database values.
- Merge: Compare both versions and combine changes where possible.
- Ask the user: Display a conflict message and let the user decide.

### Important interview questions

Q1. What is concurrency in EF Core?

Concurrency occurs when multiple users or processes attempt to modify the same data simultaneously.

Q2. What is optimistic concurrency?

It allows multiple users to work with the same data but checks for changes before updating, preventing silent overwrites.

Q3. What is a concurrency token?

A property EF Core checks during updates or deletes to detect whether the database record has changed since it was retrieved.

Q4. What is RowVersion?

In SQL Server, it is a database-generated binary value that changes whenever a row is updated. It is commonly used for optimistic concurrency.

Q5. What exception does EF Core throw when a concurrency conflict occurs?

DbUpdateConcurrencyException.

Q6. Is [Timestamp] the same as [ConcurrencyCheck]?

Both configure concurrency checking, but they work differently:

- [ConcurrencyCheck] marks a property as a concurrency token.
- [Timestamp] configures a database-generated timestamp/rowversion-style concurrency token. With SQL Server, this maps to rowversion.

Interview traps

- RowVersion is not a date/time timestamp.
- [ConcurrencyCheck] does not automatically generate a new value for your manually managed property.
- DbUpdateConcurrencyException is different from DbUpdateException.
- Optimistic concurrency detects conflicts; it does not automatically resolve them.

## **Raw SQL Queries in EF Core**

### **What are Raw SQL Queries?**

EF Core allows us to execute SQL queries directly instead of writing everything using LINQ.

Normally, we write:

```
var employees = await _context.Employees
    .Where(e => e.Salary > 50000)
    .ToListAsync();
```

EF Core translates this LINQ query into SQL.

But sometimes we may already have a SQL query that we want to execute directly.

For that, EF Core provides Raw SQL APIs.

Common methods:

1. FromSql() – retrieve entity data using SQL.
2. ExecuteSql() – execute SQL commands that don't return entity results.
3. SqlQuery() – retrieve scalar or unmapped result types (supported in EF Core 8+).

### **FromSql() — Retrieve Data**

Suppose we want to retrieve employees whose salary is greater than ₹50,000.

```
var employees = await _context.Employees
    .FromSql($"SELECT * FROM Employees WHERE Salary > {50000}")
    .ToListAsync();
```

Here:

- FromSql() executes the SQL query.
- The result is mapped to the Employee entity.
- ToListAsync() executes and retrieves the results.

**Important:** `FromSql()` uses an interpolated SQL string that parameterizes values safely.

In older EF Core versions, you may see `FromSqlInterpolated()` instead.

### **ExecuteSql() — INSERT, UPDATE, DELETE**

Suppose we want to update an employee's salary directly using SQL.

```
var rowsAffected = await _context.Database
    .ExecuteSqlAsync(
        $"UPDATE Employees SET Salary = {60000} WHERE Id = {1}");
```

This executes the SQL command directly.

It returns the number of affected rows.

Other examples include:

```
await _context.Database.ExecuteSqlAsync(
    $"DELETE FROM Employees WHERE Id = {1}");
```

**Important:** `ExecuteSqlAsync()` does not automatically update the state of entities already tracked by the DbContext.

If you previously loaded an employee into the context, its in-memory values may now be stale.

### **What is SqlQuery()?**

EF Core 8 introduced `SqlQuery()` for querying scalar and unmapped result types.

For example, retrieving a scalar value:

```
var count = await _context.Database
    .SqlQuery<int>($"SELECT COUNT(*) AS Value FROM Employees")
    .SingleAsync();
```

This is useful when the result isn't an entity in your DbContext model.

**Raw SQL vs LINQ**

| Feature              | LINQ                     | Raw SQL                           |
| -------------------- | ------------------------ | --------------------------------- |
| Query writing        | C# expressions           | SQL                               |
| SQL generation       | EF Core generates SQL    | Developer writes SQL              |
| Database portability | Usually better           | Can be database-specific          |
| Complex SQL          | Sometimes difficult      | More direct                       |
| SQL injection safety | Parameterized by EF Core | Depends on how SQL is constructed |

### **SQL Injection — Important Interview Concept**

Consider this unsafe example:

```
var sql = "SELECT * FROM Employees WHERE Name = '" 
          + employeeName + "'";

var employees = await _context.Employees
    .FromSqlRaw(sql)
    .ToListAsync();
```

If a user supplies malicious SQL as `employeeName`, the query can be manipulated.

This is called **SQL Injection**.

Use parameterized SQL instead:

```
var employees = await _context.Employees
    .FromSql($"SELECT * FROM Employees WHERE Name = {employeeName}")
    .ToListAsync();
```

Or use `FromSqlRaw()` with parameters:

```
var employees = await _context.Employees
    .FromSqlRaw(
        "SELECT * FROM Employees WHERE Name = {0}",
        employeeName)
    .ToListAsync();
```

**Remember:** Never concatenate untrusted user input directly into SQL.

### Important limitations

- Entity queries using FromSql() must return all mapped properties required by that entity.
- The SQL must return the mapped column names expected by EF Core.
- FromSql() queries on entity types are tracking by default unless you use AsNoTracking().
- Raw SQL can reduce database portability.
- Raw SQL does not automatically synchronize already tracked entities after direct updates.

### Important interview questions

Q1. Why do we use Raw SQL in EF Core?

When we need more control over SQL, use database-specific features, or execute complex queries that are difficult to express using LINQ.

Q2. What is the difference between FromSql() and ExecuteSql()?

- FromSql() retrieves query results.
- ExecuteSql() executes commands such as INSERT, UPDATE, and DELETE and returns affected row count.

**Q3. Does FromSql() support LINQ operations?**

Yes. You can compose additional LINQ operations over composable SQL queries.

```
var employees = await _context.Employees
    .FromSql($"SELECT * FROM Employees")
    .Where(e => e.Salary > 50000)
    .ToListAsync();
```

**Q4. How do you prevent SQL Injection in EF Core?**

Use parameterized queries such as `FromSql()` or parameterized `FromSqlRaw()`. Avoid concatenating user input into SQL strings.

**Q5. Does ExecuteSql() update EF Core change tracking automatically?**

No. Direct SQL execution does not automatically synchronize entities already tracked by the DbContext.

Interview traps

- FromSql() is for retrieving results, not directly executing arbitrary update commands.
- ExecuteSql() doesn't return the retrieved records; it returns the affected row count.
- FromSqlRaw() is not inherently unsafe. It becomes unsafe when untrusted input is concatenated into the SQL string.
- FromSql() does not mean EF Core stops tracking entities.

## **EF Core Performance Optimization**

### **Use **`AsNoTracking()`** for Read-Only Queries**

By default, EF Core tracks retrieved entities. If you only need to display data, tracking is unnecessary.

**Without AsNoTracking:**

```
var employees = await _context.Employees
    .ToListAsync();
```

**With AsNoTracking:**

```
var employees = await _context.Employees
    .AsNoTracking()
    .ToListAsync();
```

Benefits:

- Reduces change-tracking overhead.
- Can reduce memory usage.
- Improves performance for suitable read-only queries.

**Interview point:** Use `AsNoTracking()` for read-only GET APIs.

### **Use Projection with**`Select()`

Suppose your Employee table has 20 columns, but your API only needs employee ID and name.

Instead of retrieving every column:

```
var employees = await _context.Employees
    .ToListAsync();
```

Use projection:

```
var employees = await _context.Employees
    .Select(e => new
    {
        e.Id,
        e.Name
    })
    .ToListAsync();
```

EF Core retrieves only the required columns.

Benefits:

- Less data transferred from the database.
- Less memory usage.
- Better performance for many read scenarios.

You can also project directly into a DTO:

```
var employees = await _context.Employees
    .Select(e => new EmployeeDto
    {
        Id = e.Id,
        Name = e.Name
    })
    .ToListAsync();
```

### Avoid N+1 Query Problems

Suppose you retrieve 100 departments and then access the employees of each department using Lazy Loading.

EF Core might execute:

- 1 query to retrieve departments.
- 100 additional queries to retrieve employees.

Total: 101 queries. This is the **N+1 Query Problem**.

A common solution is Eager Loading:

```
var departments = await _context.Departments
    .Include(d => d.Employees)
    .ToListAsync();
```

However, for some scenarios, projection into DTOs may be even more efficient.

### **Use Pagination**

Avoid retrieving thousands or millions of records at once.

Instead, retrieve records in smaller batches.

```
int pageNumber = 1;
int pageSize = 10;

var employees = await _context.Employees
    .OrderBy(e => e.Id)
    .Skip((pageNumber - 1) * pageSize)
    .Take(pageSize)
    .ToListAsync();
```

Here:

- Skip() skips previously retrieved records.
- Take() retrieves the required number of records.

For very large datasets or deep pagination, consider **keyset pagination** instead of large offsets.

### **Use Asynchronous Methods**

Use asynchronous database operations in ASP.NET Core applications.

```
var employees = await _context.Employees
    .ToListAsync();
```

Other examples:

```
await _context.SaveChangesAsync();

var employee = await _context.Employees
    .FirstOrDefaultAsync(e => e.Id == 1);
```

Benefits:

- Frees the request thread while waiting for database I/O.
- Helps server scalability under concurrent requests.

**Important interview point:** Async doesn't necessarily make one database query execute faster. It helps application scalability by avoiding blocking threads during I/O.

### **Avoid Unnecessary**`Include()`

Consider:

```
var departments = await _context.Departments
    .Include(d => d.Employees)
        .ThenInclude(e => e.Address)
    .ToListAsync();
```

If you only need department names, loading employees and addresses is unnecessary.

Instead:

```
var departments = await _context.Departments
    .Select(d => new
    {
        d.Id,
        d.Name
    })
    .ToListAsync();
```

Load only the data your application actually needs.

### **Use Database Indexes**

Indexes improve the performance of database searches and filtering.

For example, if your application frequently searches employees by email:

```
modelBuilder.Entity<Employee>()
    .HasIndex(e => e.Email);
```

This creates an index on the Email column when the corresponding migration is applied.

**Important:** Indexes improve certain read queries but can add overhead to INSERT, UPDATE, and DELETE operations.

### **Avoid Multiple Database Calls When Unnecessary**

Consider:

```
var employees = await _context.Employees.ToListAsync();

var activeEmployees = employees
    .Where(e => e.IsActive)
    .ToList();
```

This retrieves all employees and filters them in memory.

Better:

```
var activeEmployees = await _context.Employees
    .Where(e => e.IsActive)
    .ToListAsync();
```

The filtering happens in the database.

### **Use Compiled Queries for Frequently Executed Queries**

EF Core normally processes LINQ expressions to prepare database queries.

For frequently executed queries, compiled queries can reduce EF Core query-processing overhead.

```
private static readonly Func<AppDbContext, int, Employee?>
    GetEmployee =
        EF.CompileQuery(
            (AppDbContext context, int id) =>
                context.Employees
                    .FirstOrDefault(e => e.Id == id));
```

Usage:

```
var employee = GetEmployee(_context, 1);
```

**Interview point:** Compiled queries can help with frequently executed query shapes, but they are not automatically beneficial for every application. Measure before using them.

### **Performance Optimization Summary**

| Technique                 | Benefit                           |
| ------------------------- | --------------------------------- |
| `AsNoTracking()`        | Reduces tracking overhead         |
| `Select()`projection    | Retrieves only required columns   |
| Avoid N+1                 | Reduces database round trips      |
| Pagination                | Limits retrieved records          |
| Async methods             | Improves scalability              |
| Avoid unnecessary Include | Prevents loading unused data      |
| Database indexes          | Improves suitable searches        |
| Filter in SQL             | Reduces data transferred          |
| Compiled queries          | Reduces query-processing overhead |

### **Important interview questions**

**Q1. How do you improve EF Core performance?**

Use no-tracking queries for read-only operations, projection, pagination, indexes, asynchronous methods, and avoid unnecessary database calls and N+1 queries.

**Q2. Does async improve query execution speed?**

Not necessarily. It improves scalability by allowing threads to handle other work while waiting for database operations.

**Q3. Why is Select() useful for performance?**

It retrieves only the required columns instead of materializing complete entities.

**Q4. What is the N+1 problem?**

It occurs when one query retrieves a collection of parent records and additional queries are executed for each parent to retrieve related data.

**Q5. Do indexes always improve performance?**

No. They improve certain read operations but require storage and can slow down write operations.

**Q6. What is compiled query in EF Core?**

A compiled query is a precompiled LINQ query that can reduce repeated query-processing overhead.

### Interview traps

- Async doesn't automatically make SQL execute faster.
- AsNoTracking() is not a replacement for projection.
- Include() is not always the best solution; DTO projection may be more efficient.
- Too many indexes can hurt write performance.
- Don't optimize blindly. Check generated SQL and measure actual query performance.

## **N+1 Query Problem in EF Core**

### What is the N+1 Query Problem?

It occurs when an application executes:

- One query to retrieve a collection of records.
- An additional query for each record to retrieve its related data.

For example, suppose we have:

- 10 departments.
- Each department has multiple employees.

We retrieve all departments and then access their employees individually.

### **Example of N+1 Problem**

Consider:

```
var departments = await _context.Departments
    .ToListAsync();

foreach (var department in departments)
{
    var employees = department.Employees;
}
```

Assume Lazy Loading is enabled.

What happens?

1. First query retrieves all departments.
2. When department.Employees is accessed, EF Core executes another query.
3. This happens for every department.

If there are 10 departments: **Total database queries -> 1 + 10 = 11 :** 1 parent query + 10 related-data queries

If there are 1,000 departments, the application might execute 1,001 queries.

This can significantly affect performance.

### **How to Fix the N+1 Problem?**

There are several approaches.

#### **Approach 1: Eager Loading using Include()**

```
var departments = await _context.Departments
    .Include(d => d.Employees)
    .ToListAsync();
```

EF Core can retrieve departments and employees using a single SQL query with JOINs.

This avoids executing a separate query for every department.

#### **Approach 2: Projection using Select()**

Often, this is a better approach for Web APIs because you retrieve only the data required.

```
var departments = await _context.Departments
    .Select(d => new DepartmentDto
    {
        Id = d.Id,
        Name = d.Name,

        Employees = d.Employees.Select(e => new EmployeeDto
        {
            Id = e.Id,
            Name = e.Name
        }).ToList()
    })
    .ToListAsync();
```

EF Core translates supported parts of this projection into SQL.

#### **Approach 3: Disable Lazy Loading**

If Lazy Loading isn't required, avoid enabling it unnecessarily.

This prevents navigation-property access from silently triggering additional database queries.

### **How to Identify the N+1 Problem?**

You can inspect the SQL generated by EF Core.

Use:

```
var query = _context.Departments
    .Include(d => d.Employees);

Console.WriteLine(query.ToQueryString());
```

`ToQueryString()` displays the SQL for the LINQ query. It doesn't execute the query.

You can also enable EF Core logging:

```
services.AddDbContext<AppDbContext>(options =>
    options
        .UseSqlServer(connectionString)
        .LogTo(Console.WriteLine, LogLevel.Information));
```

This helps identify repeated database queries.

### **Does Include() Always Solve Performance Problems?**

No.

Consider loading multiple collections:

```
var departments = await _context.Departments
    .Include(d => d.Employees)
    .Include(d => d.Projects)
    .ToListAsync();
```

If a department has 10 employees and 5 projects, JOINs can produce up to 50 combinations for that department.

This is called **Cartesian explosion**.

One possible solution:

```
var departments = await _context.Departments
    .Include(d => d.Employees)
    .Include(d => d.Projects)
    .AsSplitQuery()
    .ToListAsync();
```

`AsSplitQuery()` retrieves the related collections using separate SQL queries instead of one large JOIN query.

It can reduce duplicated data, but it also introduces additional database round trips.

### **Important Interview Questions**

**Q1. What is the N+1 query problem?**

It occurs when one query retrieves parent records and additional queries are executed for each parent to retrieve related records.

**Q2. Why does Lazy Loading cause the N+1 problem?**

Because accessing navigation properties can automatically trigger separate database queries for each entity.

**Q3. How can you solve the N+1 problem?**

Use Eager Loading with `Include()`, projection with `Select()`, or avoid unnecessary Lazy Loading.

**Q4. Is Include() always better than Lazy Loading?**

Not necessarily. It depends on the required data and query shape. Projection can be more efficient when only selected fields are needed.

**Q5. What is Cartesian explosion?**

It happens when JOINs across multiple collection relationships produce many duplicated combinations of rows, increasing the amount of data returned.

**Q6. What is AsSplitQuery()?**

It instructs EF Core to retrieve related collections using separate SQL queries instead of combining everything into one large JOIN query.

### Interview trap

N+1 and Cartesian explosion are different problems:

- N+1: Too many separate database queries.
- Cartesian explosion: Too much duplicated data from JOINs.

`Include()` can help with N+1, but multiple collection includes can introduce Cartesian explosion.

## **Repository Pattern and Unit of Work**

### **What is the Repository Pattern?**

The Repository Pattern is a design pattern that separates database access logic from business logic.

In simple terms: Instead of writing database queries directly inside controllers or services, we create a separate class called a **Repository** to handle database operations.

**Without Repository Pattern:**

```
public class EmployeeService
{
    private readonly AppDbContext _context;

    public EmployeeService(AppDbContext context)
    {
        _context = context;
    }

    public async Task<List<Employee>> GetEmployees()
    {
        return await _context.Employees.ToListAsync();
    }
}
```

Here, the service directly communicates with EF Core.

**With Repository Pattern:**

We create an interface:

```
public interface IEmployeeRepository
{
    Task<List<Employee>> GetAllAsync();

    Task<Employee?> GetByIdAsync(int id);

    Task AddAsync(Employee employee);

    void Update(Employee employee);

    void Delete(Employee employee);
}
```

Then implement it:

```
public class EmployeeRepository : IEmployeeRepository
{
    private readonly AppDbContext _context;

    public EmployeeRepository(AppDbContext context)
    {
        _context = context;
    }

    public async Task<List<Employee>> GetAllAsync()
    {
        return await _context.Employees.ToListAsync();
    }

    public async Task<Employee?> GetByIdAsync(int id)
    {
        return await _context.Employees.FindAsync(id);
    }

    public async Task AddAsync(Employee employee)
    {
        await _context.Employees.AddAsync(employee);
    }

    public void Update(Employee employee)
    {
        _context.Employees.Update(employee);
    }

    public void Delete(Employee employee)
    {
        _context.Employees.Remove(employee);
    }
}
```

Now the service can use the repository instead of directly accessing DbContext.

### What is Unit of Work?

Unit of Work is a pattern that coordinates multiple database operations and commits them together.

For example, suppose you need to:

1. Add an employee.
2. Update a department.
3. Delete an old record.

Instead of saving each operation independently, Unit of Work coordinates them and commits them together.

A simple interface:

```
public interface IUnitOfWork
{
    IEmployeeRepository Employees { get; }

    Task<int> SaveChangesAsync();
}
```

Implementation:

```
public class UnitOfWork : IUnitOfWork
{
    private readonly AppDbContext _context;

    public IEmployeeRepository Employees { get; }

    public UnitOfWork(
        AppDbContext context,
        IEmployeeRepository employeeRepository)
    {
        _context = context;
        Employees = employeeRepository;
    }

    public Task<int> SaveChangesAsync()
    {
        return _context.SaveChangesAsync();
    }
}
```

Usage in a service:

```
public class EmployeeService
{
    private readonly IUnitOfWork _unitOfWork;

    public EmployeeService(IUnitOfWork unitOfWork)
    {
        _unitOfWork = unitOfWork;
    }

    public async Task AddEmployee(Employee employee)
    {
        await _unitOfWork.Employees.AddAsync(employee);

        await _unitOfWork.SaveChangesAsync();
    }
}
```

### Important: Does EF Core already implement Unit of Work and Repository?

Yes, this is a very important interview question.

EF Core already provides these concepts:

DbSet< TEntity >     - Repository-like functionality
DbContext	         - Unit of Work
SaveChanges()	 - Commit changes

- DbSet provides methods to query and manipulate entities.
- DbContext tracks changes across multiple entities.
- SaveChanges() commits the tracked changes together.

Therefore, implementing another generic Repository and Unit of Work on top of EF Core may introduce unnecessary abstraction.

### Why do companies use Repository Pattern?

Common reasons:

- Separate business logic from data access.
- Centralize frequently used queries.
- Provide an abstraction around persistence.
- Make certain unit tests easier by mocking repository interfaces.
- Keep complex data-access operations organized.

However, repository abstractions should add real value. A repository that simply duplicates every `DbSet` method may not help.

### **Repository Pattern vs Unit of Work**

| Repository Pattern               | Unit of Work                      |
| -------------------------------- | --------------------------------- |
| Manages data access for entities | Coordinates changes               |
| Provides query and CRUD methods  | Commits changes together          |
| Example:`EmployeeRepository`   | Example:`SaveChangesAsync()`    |
| Focuses on data access           | Focuses on transaction of changes |

### Important interview questions

Q1. What is Repository Pattern?

It separates data access logic from business logic by providing a dedicated class for database operations.

Q2. What is Unit of Work?

It coordinates multiple changes and commits them together as one unit.

Q3. Does EF Core implement Repository Pattern?

Yes. DbSet< TEntity > provides repository-like functionality.

Q4. Does EF Core implement Unit of Work?

Yes. DbContext tracks changes, and SaveChanges() commits them.

Q5. Should we always implement Repository Pattern with EF Core?

No. EF Core already provides repository and Unit of Work capabilities. An additional abstraction is useful only when it provides meaningful benefits.

Q6. Can multiple repositories share the same DbContext?

Yes. This is commonly done using dependency injection with a scoped DbContext, allowing changes from multiple repositories to be committed together using one SaveChangesAsync() call.

Interview trap

Repository Pattern and Unit of Work are not the same thing. Repository handles data access; Unit of Work coordinates and commits changes.

## **EF Core Advanced Concepts and Best Practices**

### **Fluent API vs Data Annotations**

Both are used to configure entity properties and database mappings.

#### **Data Annotations**

Configuration is written directly on entity properties using attributes.

```
public class Employee
{
    public int Id { get; set; }

    [Required]
    [MaxLength(100)]
    public string Name { get; set; }

    [Column("Employee_Email")]
    public string Email { get; set; }
}
```

#### **Fluent API**

Configuration is written inside `OnModelCreating()`.

```
protected override void OnModelCreating(ModelBuilder modelBuilder)
{
    modelBuilder.Entity<Employee>()
        .Property(e => e.Name)
        .IsRequired()
        .HasMaxLength(100);

    modelBuilder.Entity<Employee>()
        .Property(e => e.Email)
        .HasColumnName("Employee_Email");
}
```

| Data Annotations             | Fluent API                   |
| ---------------------------- | ---------------------------- |
| Uses attributes              | Uses method chaining         |
| Written in entity class      | Written in DbContext         |
| Simple configurations        | More advanced configurations |
| Can make entities less clean | Keeps configuration separate |

**Interview point:** Fluent API takes precedence when it conflicts with Data Annotations.

### **Global Query Filters**

A Global Query Filter applies a condition automatically whenever an entity is queried.

A common example is **Soft Delete**.

Instead of physically deleting an employee, we mark the employee as deleted.

```
public class Employee
{
    public int Id { get; set; }
    public string Name { get; set; }
    public bool IsDeleted { get; set; }
}
```

Configure the global filter:

```
protected override void OnModelCreating(ModelBuilder modelBuilder)
{
    modelBuilder.Entity<Employee>()
        .HasQueryFilter(e => !e.IsDeleted);
}
```

Now:

```
var employees = await _context.Employees.ToListAsync();
```

Automatically excludes employees where `IsDeleted` is true.

To retrieve all employees, including deleted ones:

```
var employees = await _context.Employees
    .IgnoreQueryFilters()
    .ToListAsync();
```

Where is it useful?

- Soft deletion.
- Multi-tenant applications.
- Automatically filtering inactive records.

Interview question: What is the difference between soft delete and hard delete?

- Soft delete: Record remains in the database but is marked deleted.
- Hard delete: Record is physically removed from the database.

### **Owned Entity Types**

An owned entity type represents a dependent object that belongs to another entity and does not have an independent lifecycle in the domain model.

Example: An employee has an address.

```
public class Employee
{
    public int Id { get; set; }
    public string Name { get; set; }

    public Address Address { get; set; }
}

[Owned]
public class Address
{
    public string City { get; set; }
    public string Country { get; set; }
}
```

EF Core can map the owned `Address` properties into the same database table as `Employee` using table splitting.

Conceptually:

| Id | Name | Address_City | Address_Country |
| -- | ---- | ------------ | --------------- |
| 1  | John | Mumbai       | India           |

**Important:** Owned types are not the same as normal entities with independent identity and lifecycle.

### **Value Conversions**

Value Conversions allow EF Core to convert a property from its C# type to another database-compatible type.

Example: Suppose your application uses an enum for employee status.

```
public enum EmployeeStatus
{
    Active,
    Inactive
}
```

Entity:

```
public class Employee
{
    public int Id { get; set; }

    public EmployeeStatus Status { get; set; }
}
```

Configure it to store the enum as a string:

```
modelBuilder.Entity<Employee>()
    .Property(e => e.Status)
    .HasConversion<string>();
```

Without this configuration, enums are generally stored as their underlying numeric values.

With this conversion, values such as Active and Inactive are stored as strings.

Where useful?

- Enum to string conversion.
- Custom value object conversions.
- Converting application-specific types to database-supported types.

### **Logging and Debugging SQL Queries**

When an EF Core query performs slowly, you should inspect the generated SQL.

You can enable logging:

```
services.AddDbContext<AppDbContext>(options =>
{
    options.UseSqlServer(connectionString);

    options.LogTo(
        Console.WriteLine,
        LogLevel.Information);
});
```

You can also inspect a LINQ query without executing it:

```
var query = _context.Employees
    .Where(e => e.Salary > 50000);

Console.WriteLine(query.ToQueryString());
```

This helps you understand:

- What SQL EF Core generates.
- Whether unnecessary columns are retrieved.
- Whether queries are executed repeatedly.
- Whether JOINs are becoming expensive.

Security trap

Avoid enabling sensitive-data logging in production without careful consideration. It may expose personal information or confidential parameter values in logs.

### **Bulk Operations — ExecuteUpdate and ExecuteDelete**

EF Core 7 introduced `ExecuteUpdate()` and `ExecuteDelete()`.

They allow you to update or delete multiple records directly in the database without loading and tracking each entity.

#### **ExecuteUpdate:**

```
await _context.Employees
    .Where(e => e.DepartmentId == 5)
    .ExecuteUpdateAsync(setters =>
        setters.SetProperty(
            e => e.Salary,
            e => e.Salary + 5000));
```

This increases the salary of all employees in department 5 by ₹5,000.

**ExecuteDelete:**

```
await _context.Employees
    .Where(e => e.IsDeleted)
    .ExecuteDeleteAsync();
```

This directly deletes matching records.

Why are these useful?

Imagine updating 10,000 records.

A traditional approach may:

1. Load all 10,000 entities.
2. Modify them in memory.
3. Save the changes.

With `ExecuteUpdateAsync()`, EF Core can generate a direct SQL UPDATE statement without materializing those entities.

**Important differences:**

| SaveChanges()                     | ExecuteUpdate/Delete            |
| --------------------------------- | ------------------------------- |
| Uses change tracking              | Bypasses change tracking        |
| Loads entities when required      | Doesn't load entities           |
| Detects tracked changes           | Executes directly in database   |
| Supports tracked entity workflows | Useful for set-based operations |

Be careful: These bulk operations do not synchronize already tracked entities in the DbContext. Also, they don't automatically apply the usual `SaveChanges()` workflow, such as automatic optimistic concurrency checks on tracked entities.

### **DbContext Lifetime Best Practices**

In ASP.NET Core, DbContext is normally registered as Scoped:

```
services.AddDbContext<AppDbContext>(options =>
    options.UseSqlServer(connectionString));
```

Why Scoped?

A scoped DbContext is generally created once per HTTP request and shared by services within that request.

Important points:

- DbContext is not thread-safe.
- Don't share one DbContext across parallel tasks.
- Dispose of DbContext properly.
- Avoid keeping DbContext alive for a long time.
- Use IDbContextFactory when you need to create independent DbContext instances outside the normal request scope.

### Important interview questions

Q1. What is a Global Query Filter?

A condition configured at the entity level that EF Core automatically applies to queries for that entity.

Q2. What is Soft Delete?

Marking a record as deleted without physically removing it from the database.

Q3. What are Owned Entity Types?

Dependent types that belong to an owner entity and are typically used for value-object-like data such as addresses.

Q4. What is Value Conversion?

Converting a C# property value into a different database representation, such as storing an enum as a string.

Q5. What is ExecuteUpdateAsync()?

It performs a set-based database UPDATE without loading and tracking each matching entity.

Q6. What is the difference between ExecuteDeleteAsync() and RemoveRange()?

- ExecuteDeleteAsync() directly deletes matching rows in the database.
- RemoveRange() marks entities as Deleted in the change tracker; SQL is executed when SaveChanges() is called.

**Q7. Is DbContext thread-safe?**

No. A DbContext instance must not be used concurrently by multiple threads or tasks.

**Q8. Why use ToQueryString()?**

To inspect the SQL generated by EF Core for a LINQ query without executing it.

## **EF Core Interview Revision**

### EF Core fundamentals

#### Q1. What is Entity Framework Core?

EF Core is an ORM (Object-Relational Mapper) developed by Microsoft. It allows developers to interact with relational databases using C# objects and LINQ instead of writing SQL for every operation.

#### Q2. What is DbContext?

DbContext represents a session with the database. It manages entity tracking, database queries, and saving changes.

#### Q3. What is DbSet?

DbSet< TEntity > represents a collection of entities of a particular type. It provides methods for querying and modifying those entities.

#### Q4. Is DbContext thread-safe?

No. A DbContext instance should not be used by multiple threads simultaneously.

#### Q5. What is the default DbContext lifetime in ASP.NET Core?

Scoped — normally one instance per HTTP request when registered using AddDbContext().

### **CRUD and Change Tracking**

#### **Q6. What is the difference between Add(), Attach(), and Update()?**

| Method       | Entity state | Typical SQL |
| ------------ | ------------ | ----------- |
| `Add()`    | Added        | INSERT      |
| `Attach()` | Unchanged    | No update   |
| `Update()` | Modified     | UPDATE      |

SQL is executed when `SaveChanges()` is called.

#### Q7. What is Change Tracking?

EF Core tracks entity states and property changes so it knows what database operations to perform during SaveChanges().

#### Q8. What are the entity states?

- Added
- Unchanged
- Modified
- Deleted
- Detached

#### **Q9. What happens if we modify a tracked entity without calling Update()?**

EF Core detects the changed properties and persists them during `SaveChanges()`.

#### **Q10. What is AsNoTracking()?**

It retrieves entities without normal change tracking. It is useful for read-only queries.

### LINQ and Related Data

#### Q11. What is the difference between IQueryable and IEnumerable?

- IQueryable builds an expression tree that a provider such as EF Core can translate into SQL.
- IEnumerable represents an enumerable sequence; after materialization, subsequent LINQ operations generally run in memory.

#### **Q12. What is Eager Loading?**

Loading related data along with the main entity using `Include()`.

#### **Q13. What is Lazy Loading?**

Loading related data automatically when a navigation property is accessed.

#### **Q14. What is Explicit Loading?**

Manually loading related data using `DbContext.Entry()` and `LoadAsync()`.

#### **Q15. What is the N+1 problem?**

One query retrieves parent records, followed by an additional query for each parent to retrieve related data.

#### **Q16. What is AsSplitQuery()?**

It instructs EF Core to retrieve related collections using separate SQL queries rather than one large JOIN query.

### **Migrations and Database Configuration**

#### **Q17. What are migrations?**

Migrations help keep the database schema synchronized with changes in the EF Core model.

Common commands:

```
dotnet ef migrations add InitialCreate
dotnet ef database update
dotnet ef migrations list
dotnet ef migrations remove
```

#### Q18. What is the difference between Code First and Database First?

- Code First: Define entity models in C# and create/update the database using migrations.
- Database First: Start with an existing database and scaffold entity classes and DbContext.

#### **Q19. Fluent API vs Data Annotations?**

Data Annotations use attributes on entity properties. Fluent API configures entities using `OnModelCreating()` and supports more advanced configurations.

#### **Q20. What is a Global Query Filter?**

A condition automatically applied to queries for an entity, commonly used for soft deletion and multi-tenancy.

### Transactions and Concurrency

#### Q21. Does SaveChanges() automatically use transactions?

Yes. EF Core normally wraps the changes in a single SaveChanges() call in a transaction when supported by the database provider.

#### Q22. Why do we need manual transactions?

When multiple SaveChanges() calls or operations must succeed or fail together.

#### Q23. What is optimistic concurrency?

It detects whether another user modified a record after it was retrieved, helping prevent lost updates.

#### Q24. What is RowVersion?

In SQL Server, it is a database-generated binary value that changes whenever a row is updated. EF Core can use it as a concurrency token.

#### Q25. Which exception occurs during a concurrency conflict?

DbUpdateConcurrencyException.

### Raw SQL and Performance

#### Q26. What is FromSql()?

It executes a SQL query and maps its results to an entity type.

#### Q27. What is ExecuteSql()?

It executes SQL commands such as UPDATE and DELETE and returns the affected row count.

#### Q28. How do you prevent SQL Injection in EF Core?

Use parameterized queries and avoid concatenating untrusted input into SQL strings.

#### Q29. How do you improve EF Core performance?

- Use AsNoTracking() for read-only entity queries.
- Use Select() projection.
- Avoid unnecessary Include().
- Use pagination.
- Avoid N+1 queries.
- Create appropriate database indexes.
- Use asynchronous database operations.
- Inspect generated SQL.

#### **Q30. What is ExecuteUpdateAsync()?**

It updates multiple matching records directly in the database without loading and tracking each entity.

### Repository Pattern and Unit of Work

#### Q31. What is Repository Pattern?

It separates data-access logic from business logic by providing dedicated repository classes.

#### Q32. What is Unit of Work?

It coordinates multiple database changes and commits them together.

#### Q33. Does EF Core already implement these patterns?

Yes.

- DbSet provides repository-like functionality.
- DbContext implements Unit of Work concepts.
- SaveChanges() commits tracked changes.

### **Practical interview scenarios**

#### **Scenario 1: Your GET API is slow. How would you optimize it?**

A good answer:

"First, I would inspect the generated SQL and database execution plan. Then I would check whether unnecessary columns or related entities are being retrieved. I would use projection, AsNoTracking for read-only queries, appropriate indexes, pagination, and check for N+1 queries."

#### **Scenario 2: Two users update the same employee record. How do you handle it?**

"I would use optimistic concurrency with a concurrency token, such as SQL Server RowVersion. If another user updates the record, EF Core throws DbUpdateConcurrencyException. I would handle that conflict according to the application's business requirements."

#### **Scenario 3: You need to update 10,000 employees. Would you load all entities?**

"Not necessarily. If the same update applies to all matching records, I would consider ExecuteUpdateAsync to execute a set-based database update without loading all entities."

#### **Scenario 4: You need to insert an employee and update a department together. What would you do?**

"I can perform both changes using the same DbContext and call SaveChangesAsync once. EF Core automatically uses a transaction for that save operation when supported by the provider."

#### **Scenario 5: Your application executes hundreds of SQL queries for one API request. What would you investigate?**

"I would inspect EF Core logs and look for Lazy Loading and the N+1 query problem. I would consider eager loading or projection to retrieve the required data efficiently."

### **Quick Revision**

| Concept             | Remember this                            |
| ------------------- | ---------------------------------------- |
| ORM                 | Maps objects to database tables          |
| DbContext           | Database session and Unit of Work        |
| DbSet               | Repository-like entity collection        |
| Migration           | Schema changes                           |
| Change Tracking     | Tracks entity modifications              |
| AsNoTracking        | Read-only query optimization             |
| Include             | Eager Loading                            |
| LoadAsync           | Explicit Loading                         |
| N+1                 | Too many database round trips            |
| AsSplitQuery        | Separate queries for related collections |
| SaveChanges         | Persists tracked changes                 |
| RowVersion          | Optimistic concurrency                   |
| FromSql             | Raw SQL entity query                     |
| ExecuteUpdate       | Direct set-based update                  |
| Global Query Filter | Automatically filters queries            |

# **SQL (Structured Query Language)**

## **SQL Introduction & Fundamentals**

### What is SQL?

SQL stands for Structured Query Language. It is a language used to communicate with relational databases.

We use SQL to:

- Create databases and tables.
- Insert records.
- Retrieve data.
- Update existing records.
- Delete records.
- Manage relationships between tables.

Example: Suppose we have an employee table.

| Id | Name  | Salary |
| -- | ----- | ------ |
| 1  | Arun  | 30000  |
| 2  | Ravi  | 45000  |
| 3  | Kumar | 50000  |

To retrieve all employees:

```
SELECT * FROM Employees;
```

To retrieve employees earning more than 40000:

```
SELECT *
FROM Employees
WHERE Salary > 40000;
```

### What is a Database?

A database is an organized collection of data stored electronically.

Example: An Employee Management System might have:

- Employees
- Departments
- Salaries
- Attendance
- Projects

These tables collectively store application data.

### What is RDBMS?

RDBMS stands for Relational Database Management System.

It stores data in tables consisting of rows and columns and supports relationships between tables.

Examples:

- Microsoft SQL Server
- MySQL
- PostgreSQL
- Oracle Database

**Interview question: What is the difference between DBMS and RDBMS?**

| DBMS                                        | RDBMS                                 |
| ------------------------------------------- | ------------------------------------- |
| Database Management System                  | Relational Database Management System |
| General database management                 | Stores data in related tables         |
| Relationships are not necessarily supported | Supports relationships using keys     |
| May not enforce relational constraints      | Supports relational constraints       |

**What is a Table?**

A table stores data in rows and columns.

Example: Employees

| Id | Name  | DepartmentId |
| -- | ----- | ------------ |
| 1  | Arun  | 101          |
| 2  | Ravi  | 102          |
| 3  | Kumar | 101          |

Row: A single employee record.

Column: An individual attribute, such as Name.

Cell: A single value in a row and column.

### **What is a Primary Key?**

A Primary Key uniquely identifies each record in a table.

Example:

```
CREATE TABLE Employees
(
    Id INT PRIMARY KEY,
    Name VARCHAR(100),
    Salary DECIMAL(10,2)
);
```

Here, Id is the Primary Key.

Important properties:

- Must contain unique values.
- Cannot contain NULL.
- A table can have only one Primary Key constraint.
- A Primary Key can consist of multiple columns (Composite Primary Key).

### **What is a Foreign Key?**

A Foreign Key establishes a relationship between two tables.

Example: **Departments**

| Id  | DepartmentName |
| --- | -------------- |
| 101 | IT             |
| 102 | HR             |

**Employees**

| Id | Name | DepartmentId |
| -- | ---- | ------------ |
| 1  | Arun | 101          |
| 2  | Ravi | 102          |

Here, `Employees.DepartmentId` references `Departments.Id`.

```
CREATE TABLE Departments
(
    Id INT PRIMARY KEY,
    DepartmentName VARCHAR(100)
);

CREATE TABLE Employees
(
    Id INT PRIMARY KEY,
    Name VARCHAR(100),
    DepartmentId INT,
    FOREIGN KEY (DepartmentId)
        REFERENCES Departments(Id)
);
```

This ensures that an employee cannot reference a department that doesn't exist, unless the foreign key value is NULL and the column permits it.

### Important interview questions

Q1. What is SQL?

SQL is a language used to create, retrieve, manipulate and manage data in relational databases.

Q2. What is the difference between SQL and SQL Server?

- SQL is a query language.
- SQL Server is Microsoft's relational database management system that uses T-SQL.

**Q3. Can a table have multiple Primary Keys?**

No. A table can have only one Primary Key constraint, but that constraint can contain multiple columns.

**Q4. Can a Foreign Key contain duplicate values?**

Yes. Multiple employees can belong to the same department.

**Q5. Can a Foreign Key contain NULL?**

Yes, provided the column allows NULL.

**Q6. Can a table have multiple Foreign Keys?**

Yes. A table can have multiple Foreign Keys referencing different tables.

### **Common interview traps**

| Question                                    | Correct answer     |
| ------------------------------------------- | ------------------ |
| Can Primary Key contain NULL?               | No                 |
| Can Foreign Key contain NULL?               | Yes, if permitted  |
| Can Foreign Key contain duplicates?         | Yes                |
| Can a table have multiple Primary Keys?     | No                 |
| Can a Primary Key contain multiple columns? | Yes                |
| Does SQL Server use SQL?                    | Yes, it uses T-SQL |

## **SQL Commands (DDL, DML, DQL, DCL, TCL)**

There are five major categories you should know for .NET backend interviews.

1. DDL – Data Definition Language
2. DML – Data Manipulation Language
3. DQL – Data Query Language
4. DCL – Data Control Language
5. TCL – Transaction Control Language

### **DDL – Data Definition Language**

DDL commands are used to define or modify the database structure.

Common DDL commands:

| Command  | Purpose                       |
| -------- | ----------------------------- |
| CREATE   | Creates database objects      |
| ALTER    | Modifies existing structure   |
| DROP     | Deletes database objects      |
| TRUNCATE | Removes all rows from a table |

**Examples**

#### **CREATE – Create a table**

```
CREATE TABLE Employees
(
    Id INT,
    Name VARCHAR(100),
    Salary DECIMAL(10,2)
);
```

#### **ALTER – Add a column**

```
ALTER TABLE Employees
ADD Email VARCHAR(100);
```

#### **DROP – Delete a table**

```
DROP TABLE Employees;
```

#### **TRUNCATE – Remove all records**

```
TRUNCATE TABLE Employees;
```

Important: `TRUNCATE` removes all rows but keeps the table structure.

### **DML – Data Manipulation Language**

DML commands are used to manipulate the data stored inside tables.

| Command | Purpose                   |
| ------- | ------------------------- |
| INSERT  | Adds new records          |
| UPDATE  | Modifies existing records |
| DELETE  | Removes records           |

#### **INSERT**

```
INSERT INTO Employees (Id, Name, Salary)
VALUES (1, 'Arun', 30000);
```

#### **UPDATE**

```
UPDATE Employees
SET Salary = 40000
WHERE Id = 1;
```

#### **DELETE**

```
DELETE FROM Employees
WHERE Id = 1;
```

Interview trap: What happens if you execute UPDATE without WHERE?

```
UPDATE Employees
SET Salary = 50000;
```

It updates the salary of **every employee** in the table.

Similarly:

```
DELETE FROM Employees;
```

Deletes all records from the table.

### **DQL – Data Query Language**

DQL is used to retrieve data from database tables.

The main command is:

#### **SELECT**

```
SELECT * FROM Employees;
```

Retrieve specific columns:

```
SELECT Name, Salary
FROM Employees;
```

Retrieve employees earning more than 30000:

```
SELECT *
FROM Employees
WHERE Salary > 30000;
```

Remember: SELECT retrieves data; it doesn't modify the stored records.

### **DCL – Data Control Language**

DCL commands control database permissions and access.

Two important commands:

| Command | Purpose             |
| ------- | ------------------- |
| GRANT   | Gives permissions   |
| REVOKE  | Removes permissions |

#### **GRANT**

```
GRANT SELECT
ON Employees
TO User1;
```

This gives User1 permission to read data from Employees.

**REVOKE example**

```
REVOKE SELECT
ON Employees
FROM User1;
```

This removes the granted SELECT permission.

### **TCL – Transaction Control Language**

TCL commands manage database transactions.

Important commands:

| Command           | Purpose                           |
| ----------------- | --------------------------------- |
| BEGIN TRANSACTION | Starts a transaction              |
| COMMIT            | Saves transaction changes         |
| ROLLBACK          | Undoes uncommitted changes        |
| SAVE TRANSACTION  | Creates a savepoint in SQL Server |

#### **COMMIT**

```
BEGIN TRANSACTION;

UPDATE Employees
SET Salary = 50000
WHERE Id = 1;

COMMIT;
```

The transaction is committed.

#### **ROLLBACK**

```
BEGIN TRANSACTION;

UPDATE Employees
SET Salary = 50000
WHERE Id = 1;

ROLLBACK;
```

The update is undone.

#### **SAVE TRANSACTION**

```
BEGIN TRANSACTION;

UPDATE Employees
SET Salary = 40000
WHERE Id = 1;

SAVE TRANSACTION SavePoint1;

UPDATE Employees
SET Salary = 60000
WHERE Id = 2;

ROLLBACK TRANSACTION SavePoint1;

COMMIT;
```

Here:

- First employee's update remains.
- Second employee's update is rolled back.
- The remaining transaction is committed.

### Important interview questions

#### Q1. What is the difference between DDL and DML?

- DDL manages database structure.
- DML manages the data inside database tables.

#### **Q2. What is the difference between DELETE, TRUNCATE and DROP?**

This is one of the most frequently asked SQL interview questions.

| Feature                           | DELETE | TRUNCATE           | DROP                 |
| --------------------------------- | ------ | ------------------ | -------------------- |
| Removes records                   | Yes    | Yes, all           | Removes table itself |
| WHERE supported                   | Yes    | No                 | No                   |
| Table structure remains           | Yes    | Yes                | No                   |
| Identity reset                    | No     | Yes, in SQL Server | Table removed        |
| Can be rolled back in transaction | Yes    | Yes, in SQL Server | Yes, in SQL Server   |

Important: In SQL Server, TRUNCATE and DROP can be rolled back when executed inside a transaction, subject to normal transactional conditions.

#### Q3. Is SELECT DML or DQL?

Traditionally, SELECT is classified as DQL. Some references include it under DML more broadly.

For interviews, explain both classifications if needed.

#### Q4. Can we use WHERE with TRUNCATE?

No. TRUNCATE removes all rows.

#### Q5. What is the difference between COMMIT and ROLLBACK?

- COMMIT permanently saves the transaction's changes.
- ROLLBACK undoes uncommitted transaction changes.

#### **Q6. What happens if we forget COMMIT?**

The transaction remains open until it is committed, rolled back, or otherwise handled by the connection/session lifecycle. It can hold locks and affect other queries.

### **Common interview traps**

| Question                                      | Answer                    |
| --------------------------------------------- | ------------------------- |
| Does DELETE remove table structure?           | No                        |
| Does TRUNCATE support WHERE?                  | No                        |
| Does DROP remove table structure?             | Yes                       |
| Can TRUNCATE be rolled back in SQL Server?    | Yes, inside a transaction |
| Does UPDATE without WHERE update all rows?    | Yes                       |
| Is COMMIT used to undo changes?               | No                        |
| Is ROLLBACK used to undo uncommitted changes? | Yes                       |
| Does SELECT modify data?                      | No, not by itself         |

## **Data Types in SQL Server**

Data types define what kind of values a database column can store.

For example:

- Employee ID → Integer
- Employee Name → String
- Salary → Decimal
- Date of Joining → Date

Choosing the correct data type is important for storage efficiency, data accuracy and application performance.

Since you're preparing for C# / .NET backend interviews, we'll focus on **Microsoft SQL Server data types**.

### **Numeric data types**

These data types store numbers.

| Data type | Storage | Range / Purpose                           |
| --------- | ------- | ----------------------------------------- |
| TINYINT   | 1 byte  | 0 to 255                                  |
| SMALLINT  | 2 bytes | -32,768 to 32,767                         |
| INT       | 4 bytes | Approximately -2.1 billion to 2.1 billion |
| BIGINT    | 8 bytes | Very large integers                       |

Example:

```
CREATE TABLE Employees
(
    Id INT,
    Age TINYINT,
    Experience SMALLINT,
    TotalTransactions BIGINT
);
```

Interview question: What is the difference between INT and BIGINT?

- INT uses 4 bytes.
- BIGINT uses 8 bytes.
- BIGINT supports a much larger range of values.

Use BIGINT when the expected number of records or identifier values may exceed the INT range.

### CHAR vs VARCHAR

Both store character/string data.

However, they behave differently.

#### CHAR

- Fixed-length storage.
- Pads shorter values with spaces to the defined length.

```
CREATE TABLE Employees
(
    Gender CHAR(1)
);
```

If we insert:

```
INSERT INTO Employees VALUES ('M');
```

It stores one character in a fixed-length CHAR(1) column.

#### VARCHAR

- Variable-length storage.
- Uses storage based on the actual data length, plus overhead.

```
CREATE TABLE Employees
(
    Name VARCHAR(100)
);
```

If we insert:

```
INSERT INTO Employees VALUES ('Arun');
```

It stores the four characters rather than reserving space for 100 characters.

#### **Comparison: CHAR vs VARCHAR**

| CHAR                            | VARCHAR                            |
| ------------------------------- | ---------------------------------- |
| Fixed length                    | Variable length                    |
| Pads shorter values with spaces | Does not pad to the defined length |
| Suitable for fixed-size values  | Suitable for variable-size values  |
| Example: CHAR(1)                | Example: VARCHAR(100)              |

**Interview question: When would you use CHAR instead of VARCHAR?**

When the values have a predictable, fixed length, such as a one-character status code.

### **VARCHAR vs NVARCHAR**

This is a very important SQL Server interview question.

#### **VARCHAR**

Stores non-Unicode character data using the configured code page or supported collation encoding.

#### **NVARCHAR**

Stores Unicode character data and supports a wider range of international characters.

Example:

```
CREATE TABLE Employees
(
    Name VARCHAR(100),
    NativeName NVARCHAR(100)
);
```

Suppose you need to store names in multiple languages, including Tamil, Hindi or Japanese.

NVARCHAR is a suitable choice.

#### **Comparison: VARCHAR vs NVARCHAR**

| VARCHAR                                         | NVARCHAR                                          |
| ----------------------------------------------- | ------------------------------------------------- |
| Non-Unicode (code-page based)                   | Unicode                                           |
| Supports characters available in its encoding   | Supports a wide range of international characters |
| Typically uses fewer bytes for ASCII characters | Traditionally uses UTF-16 storage                 |
| Example: VARCHAR(100)                           | Example: NVARCHAR(100)                            |

**Important:** In modern SQL Server versions, UTF-8 collations can also allow VARCHAR to store Unicode data. However, NVARCHAR remains a common choice for Unicode columns.

#### **Interview question: Why do we use N before a string in SQL Server?**

Example:

```
INSERT INTO Employees (NativeName)
VALUES (N'குமார்');
```

The `N` indicates that the string literal is Unicode.

### **DECIMAL vs FLOAT**

Both store numeric values, but their precision differs.

#### **DECIMAL**

Stores exact numeric values with a defined precision and scale.

Syntax:

```
DECIMAL(precision, scale)
```

Example:

```
Salary DECIMAL(10,2)
```

- Precision = 10 total digits.
- Scale = 2 digits after the decimal point.

Example value: `12345678.90`

#### **FLOAT**

Stores approximate numeric values using floating-point representation.

Example:

```
CREATE TABLE Measurements
(
    Temperature FLOAT
);
```

#### **Comparison: DECIMAL vs FLOAT**

| DECIMAL                                               | FLOAT                                |
| ----------------------------------------------------- | ------------------------------------ |
| Exact numeric representation within defined precision | Approximate numeric representation   |
| Precision and scale are configurable                  | Uses floating-point precision        |
| Suitable for financial values                         | Suitable for scientific calculations |

**Interview question: Why should we use DECIMAL for salary instead of FLOAT?**

Because salary and financial calculations require exact decimal representation. FLOAT can introduce rounding errors.

For .NET applications, SQL DECIMAL commonly maps to C# `decimal`.

### **Date and Time data types**

SQL Server provides several date and time types.

| Data type     | Stores                              |
| ------------- | ----------------------------------- |
| DATE          | Date only                           |
| TIME          | Time only                           |
| DATETIME      | Date and time                       |
| DATETIME2     | Date and time with higher precision |
| SMALLDATETIME | Date and time with lower precision  |

Examples:

```
CREATE TABLE Employees
(
    DateOfBirth DATE,
    LoginTime TIME,
    CreatedAt DATETIME2
);
```

#### **DATETIME vs DATETIME2**

| DATETIME                       | DATETIME2                         |
| ------------------------------ | --------------------------------- |
| Older SQL Server type          | Modern date/time type             |
| Range: 1753–9999              | Range: 0001–9999                 |
| Approximately 3.33 ms accuracy | Up to 100 ns precision            |
| Fixed 8-byte storage           | 6–8 bytes depending on precision |

**Interview question: Which should you prefer in new SQL Server applications?**

Generally, prefer DATETIME2 because it provides a wider date range and greater precision.

### BIT data type

BIT stores Boolean-like values.

It supports:

- 0
- 1
- NULL

Example:

```
CREATE TABLE Employees
(
    IsActive BIT
);
```

Insert:

```
INSERT INTO Employees
VALUES (1);
```

In C#, this generally maps to `bool` when non-nullable and `bool?` when nullable.

### NULL values

NULL represents a missing or unknown value.

It is not the same as:

- Zero (0)
- Empty string ('')
- Space (' ')

Example:

```
CREATE TABLE Employees
(
    Id INT,
    Name VARCHAR(100),
    Age INT NULL
);
```

To find employees whose age is NULL:

```
SELECT *
FROM Employees
WHERE Age IS NULL;
```

To find employees whose age is not NULL:

```
SELECT *
FROM Employees
WHERE Age IS NOT NULL;
```

Important interview trap

Incorrect:

```
SELECT *
FROM Employees
WHERE Age = NULL;
```

Correct:

```
SELECT *
FROM Employees
WHERE Age IS NULL;
```

Why? SQL uses three-valued logic: TRUE, FALSE and UNKNOWN. Comparing a value with NULL using `=` does not produce TRUE.

### **C# / .NET and SQL Server data type mapping**

This is particularly useful when working with EF Core and ADO.NET.

| C# data type | SQL Server data type |
| ------------ | -------------------- |
| int          | INT                  |
| long         | BIGINT               |
| short        | SMALLINT             |
| byte         | TINYINT              |
| string       | VARCHAR / NVARCHAR   |
| decimal      | DECIMAL              |
| double       | FLOAT                |
| bool         | BIT                  |
| DateTime     | DATETIME2            |
| DateOnly     | DATE                 |
| TimeOnly     | TIME                 |
| Guid         | UNIQUEIDENTIFIER     |

Remember: C# `byte` is 0–255, matching SQL Server TINYINT.

Also, C# nullable value types such as `int?` commonly map to nullable SQL columns.

### **Important interview questions**

**Q1. What is the difference between CHAR and VARCHAR?**

CHAR is fixed-length, whereas VARCHAR is variable-length.

**Q2. What is the difference between VARCHAR and NVARCHAR?**

VARCHAR uses non-Unicode encoding by default, while NVARCHAR supports Unicode.

**Q3. Why is DECIMAL preferred over FLOAT for financial calculations?**

DECIMAL provides exact decimal representation within its defined precision and scale.

**Q4. What is the difference between DATETIME and DATETIME2?**

DATETIME2 provides a wider date range and higher precision.

**Q5. Can a BIT column store NULL?**

Yes, if the column is defined as nullable.

**Q6. What is the difference between NULL and zero?**

NULL means unknown or missing, whereas zero is an actual numeric value.

**Q7. What is the difference between INT and BIGINT?**

INT uses 4 bytes; BIGINT uses 8 bytes and supports a larger range.

**Q8. What happens if we insert a value longer than the VARCHAR column size?**

SQL Server may raise a truncation error, depending on the operation and settings. The value cannot simply fit into the defined column without truncation or failure.

### **Common interview traps**

| Question                          | Correct answer                    |
| --------------------------------- | --------------------------------- |
| Is NULL equal to zero?            | No                                |
| Is NULL equal to empty string?    | No                                |
| Can VARCHAR store Unicode?        | Yes, with UTF-8 collations        |
| Is FLOAT exact?                   | No                                |
| Is DECIMAL exact?                 | Yes, within its defined precision |
| Is DATETIME2 newer than DATETIME? | Yes                               |
| Does CHAR use fixed length?       | Yes                               |
| Does VARCHAR use variable length? | Yes                               |
| Can BIT store NULL?               | Yes, if nullable                  |

## **Constraints in SQL Server**

Constraints are rules applied to table columns to maintain **data accuracy, consistency and integrity**.

For example:

- Employee ID should be unique.
- Employee name should not be NULL.
- Salary should not be negative.
- Department ID should reference an existing department.

SQL Server provides several constraints to enforce these rules.

### **PRIMARY KEY**

A Primary Key uniquely identifies each record in a table.

Example:

```
CREATE TABLE Employees
(
    Id INT PRIMARY KEY,
    Name VARCHAR(100),
    Salary DECIMAL(10,2)
);
```

Here:

- Id must be unique.
- Id cannot contain NULL.
- Duplicate employee IDs are not allowed.

**Can we create a Primary Key using multiple columns?**

Yes. This is called a Composite Primary Key.

```
CREATE TABLE EmployeeProjects
(
    EmployeeId INT,
    ProjectId INT,
    PRIMARY KEY (EmployeeId, ProjectId)
);
```

Here, the combination of EmployeeId and ProjectId must be unique.

For example:

| EmployeeId | ProjectId | Allowed?                    |
| ---------- | --------- | --------------------------- |
| 1          | 101       | Yes                         |
| 1          | 102       | Yes                         |
| 2          | 101       | Yes                         |
| 1          | 101       | No – duplicate combination |

### **FOREIGN KEY**

A Foreign Key establishes a relationship between two tables.

Example:

```
CREATE TABLE Departments
(
    Id INT PRIMARY KEY,
    DepartmentName VARCHAR(100)
);
```

```
CREATE TABLE Employees
(
    Id INT PRIMARY KEY,
    Name VARCHAR(100),
    DepartmentId INT,

    FOREIGN KEY (DepartmentId)
        REFERENCES Departments(Id)
);
```

Here, DepartmentId references Departments.Id.

This prevents employees from referencing departments that don't exist.

Important points:

- A Foreign Key can contain duplicate values.
- It can contain NULL if the column permits it.
- A table can have multiple Foreign Keys.
- A Foreign Key can reference a Primary Key or a suitable UNIQUE candidate key.

### **UNIQUE Constraint**

UNIQUE ensures that duplicate values are not allowed in a column or combination of columns.

Example:

```
CREATE TABLE Employees
(
    Id INT PRIMARY KEY,
    Name VARCHAR(100),
    Email VARCHAR(150) UNIQUE
);
```

Now two employees cannot have the same email address.

**Can a table have multiple UNIQUE constraints?**

Yes!

```
CREATE TABLE Employees
(
    Id INT PRIMARY KEY,
    Email VARCHAR(150) UNIQUE,
    PhoneNumber VARCHAR(15) UNIQUE
);
```

Both Email and PhoneNumber must be unique.

### **PRIMARY KEY vs UNIQUE**

| PRIMARY KEY                  | UNIQUE                                         |
| ---------------------------- | ---------------------------------------------- |
| Only one per table           | Multiple per table                             |
| Does not allow NULL          | Allows NULL, with SQL Server-specific behavior |
| Uniquely identifies records  | Prevents duplicate values                      |
| Can contain multiple columns | Can contain multiple columns                   |

Important SQL Server interview trap:

In SQL Server, a UNIQUE constraint on a single nullable column allows only one NULL value.

This differs from some other database systems.

### **NOT NULL Constraint**

NOT NULL ensures that a column must always contain a value.

Example:

```
CREATE TABLE Employees
(
    Id INT PRIMARY KEY,
    Name VARCHAR(100) NOT NULL,
    Salary DECIMAL(10,2)
);
```

This is valid:

```
INSERT INTO Employees (Id, Name, Salary)
VALUES (1, 'Arun', 30000);
```

This will fail:

```
INSERT INTO Employees (Id, Salary)
VALUES (2, 40000);
```

Because Name is NOT NULL.

**Interview question: Is NULL the same as an empty string?**

No. NULL means missing or unknown. ' ' means an actual string containing zero characters.

An empty string satisfies a NOT NULL constraint.

### **CHECK Constraint**

CHECK ensures that values satisfy a specified condition.

Example:

```
CREATE TABLE Employees
(
    Id INT PRIMARY KEY,
    Name VARCHAR(100),
    Age INT CHECK (Age >= 18),
    Salary DECIMAL(10,2)
        CHECK (Salary > 0)
);
```

Now:

- Age must be at least 18.
- Salary must be greater than zero.

You can also create a named constraint:

```
CREATE TABLE Employees
(
    Id INT PRIMARY KEY,
    Name VARCHAR(100),
    Age INT,

    CONSTRAINT CK_Employees_Age
        CHECK (Age >= 18)
);
```

Naming constraints makes them easier to identify and modify.

**Interview question: Can CHECK allow NULL?**

Yes. A CHECK constraint rejects FALSE, but UNKNOWN (which can result from NULL) does not violate the constraint.

If NULL must not be allowed, combine CHECK with NOT NULL.

### **DEFAULT Constraint**

DEFAULT automatically inserts a predefined value when no value is supplied for that column.

Example:

```
CREATE TABLE Employees
(
    Id INT PRIMARY KEY,
    Name VARCHAR(100),

    IsActive BIT
        CONSTRAINT DF_Employees_IsActive
        DEFAULT 1
);
```

Insert without specifying IsActive:

```
INSERT INTO Employees (Id, Name)
VALUES (1, 'Arun');
```

Result:

| Id | Name | IsActive |
| -- | ---- | -------- |
| 1  | Arun | 1        |

**Important interview trap:**

What happens if you explicitly insert NULL?

```
INSERT INTO Employees (Id, Name, IsActive)
VALUES (2, 'Ravi', NULL);
```

The DEFAULT value is not applied. SQL Server attempts to insert NULL.

If the column allows NULL, NULL is stored.

If the column is NOT NULL, the insertion fails.

To explicitly request the default value, use:

```
INSERT INTO Employees (Id, Name, IsActive)
VALUES (3, 'Kumar', DEFAULT);
```

### **IDENTITY Property**

IDENTITY automatically generates sequential numeric values when rows are inserted.

Example:

```
CREATE TABLE Employees
(
    Id INT IDENTITY(1,1) PRIMARY KEY,
    Name VARCHAR(100)
);
```

Syntax:

```
IDENTITY(seed, increment)
```

For IDENTITY(1,1):

- Seed = 1
- Increment = 1

Insert:

```
INSERT INTO Employees (Name)
VALUES ('Arun');

INSERT INTO Employees (Name)
VALUES ('Ravi');
```

Result:

| Id | Name |
| -- | ---- |
| 1  | Arun |
| 2  | Ravi |

**Can we manually insert an IDENTITY value?**

Yes, using `SET IDENTITY_INSERT`.

```
SET IDENTITY_INSERT Employees ON;

INSERT INTO Employees (Id, Name)
VALUES (10, 'Kumar');

SET IDENTITY_INSERT Employees OFF;
```

Only one table per session can have IDENTITY_INSERT ON at a time.

**Important:** IDENTITY does not guarantee gapless sequential numbers. Failed inserts, rollbacks and deletions can leave gaps.

Also, IDENTITY does not automatically guarantee uniqueness. Use PRIMARY KEY or UNIQUE to enforce uniqueness.

### **How to add constraints to an existing table**

You don't always need to define constraints while creating a table.

You can add them later using ALTER TABLE.

Example:

#### Add UNIQUE:

```
ALTER TABLE Employees
ADD CONSTRAINT UQ_Employees_Email
UNIQUE (Email);
```

#### Add CHECK:

```
ALTER TABLE Employees
ADD CONSTRAINT CK_Employees_Salary
CHECK (Salary > 0);
```

#### Add NOT NULL:

```
ALTER TABLE Employees
ALTER COLUMN Name VARCHAR(100) NOT NULL;
```

Note: Existing records must satisfy the new constraint, or the operation may fail.

### **SQL Constraints and EF Core connection**

Since you've already completed EF Core, this is an important connection.

Consider this C# entity:

```
public class Employee
{
    public int Id { get; set; }

    public string Name { get; set; } = null!;

    public string Email { get; set; } = null!;

    public decimal Salary { get; set; }
}
```

Using Fluent API:

```
protected override void OnModelCreating(
    ModelBuilder modelBuilder)
{
    modelBuilder.Entity<Employee>()
        .HasKey(e => e.Id);

    modelBuilder.Entity<Employee>()
        .HasIndex(e => e.Email)
        .IsUnique();

    modelBuilder.Entity<Employee>()
        .Property(e => e.Name)
        .IsRequired();

    modelBuilder.Entity<Employee>()
        .Property(e => e.Salary)
        .HasPrecision(10, 2);
}
```

EF Core migrations can generate the corresponding database schema and constraints.

Remember:

- HasKey() → Primary Key.
- IsRequired() → Required / NOT NULL.
- IsUnique() → Unique index.
- HasPrecision() → Numeric precision and scale.

A unique index and a UNIQUE constraint both enforce uniqueness in SQL Server, but they are different database objects.

### Important interview questions

#### Q1. What is the difference between PRIMARY KEY and UNIQUE?

A table can have only one Primary Key but multiple UNIQUE constraints. A Primary Key doesn't allow NULL, whereas a UNIQUE constraint can allow NULL subject to SQL Server's uniqueness rules.

#### Q2. Can a Foreign Key contain duplicate values?

Yes. Multiple employees can belong to the same department.

#### Q3. What is a Composite Primary Key?

A Primary Key consisting of two or more columns.

#### Q4. What is the difference between DEFAULT and NOT NULL?

- DEFAULT supplies a value when one is omitted.
- NOT NULL prevents NULL values.

#### **Q5. Does IDENTITY guarantee unique values?**

No. Use PRIMARY KEY or UNIQUE to guarantee uniqueness.

#### **Q6. Can we have multiple CHECK constraints in a table?**

Yes.

#### **Q7. Can we delete a parent record if child records reference it?**

Normally, SQL Server prevents deletion when a Foreign Key reference exists. You can configure cascading behavior using `ON DELETE CASCADE`, or handle dependent records first.

#### **Q8. What happens when a CHECK constraint evaluates to UNKNOWN?**

It passes. CHECK rejects FALSE, not UNKNOWN.

### **Common interview traps – Quick revision**

| Question                                          | Answer                            |
| ------------------------------------------------- | --------------------------------- |
| Multiple Primary Keys?                            | No                                |
| Multiple UNIQUE constraints?                      | Yes                               |
| Foreign Key duplicates?                           | Yes                               |
| Foreign Key NULL?                                 | Yes, if nullable                  |
| UNIQUE allows NULL?                               | Yes, with SQL Server restrictions |
| DEFAULT applied when NULL is explicitly inserted? | No                                |
| Does IDENTITY guarantee uniqueness?               | No                                |
| Does IDENTITY guarantee gapless values?           | No                                |
| Does CHECK reject NULL automatically?             | No                                |
| Does NOT NULL reject empty strings?               | No                                |

## **SELECT, WHERE, ORDER BY and DISTINCT**

Whenever you retrieve data from a database using EF Core, LINQ or ADO.NET, SQL SELECT queries are working behind the scenes.

We'll use the following `Employees` table throughout this lesson.

**Employees**

| Id | Name  | Department | Salary | Age |
| -- | ----- | ---------- | ------ | --- |
| 1  | Arun  | IT         | 40000  | 25  |
| 2  | Ravi  | HR         | 30000  | 28  |
| 3  | Kumar | IT         | 50000  | 30  |
| 4  | Priya | Finance    | 45000  | 26  |
| 5  | Divya | HR         | 30000  | 24  |

### **SELECT statement**

SELECT is used to retrieve data from one or more database tables.

**Retrieve all columns:**

```
SELECT *
FROM Employees;
```

' * 'means all columns.

**Retrieve specific columns:**

```
SELECT Name, Salary
FROM Employees;
```

Result:

| Name  | Salary |
| ----- | ------ |
| Arun  | 40000  |
| Ravi  | 30000  |
| Kumar | 50000  |
| Priya | 45000  |
| Divya | 30000  |

**Using column aliases**

Aliases give temporary names to columns in query results.

```
SELECT
    Name AS EmployeeName,
    Salary AS MonthlySalary
FROM Employees;
```

Result columns will be named EmployeeName and MonthlySalary.

Important interview question: What is the difference between * and selecting specific columns?

- SELECT * retrieves all columns.
- Selecting specific columns retrieves only the required columns.
- Selecting required columns is generally better for performance and reduces unnecessary data transfer.

### **WHERE clause**

WHERE is used to filter records based on a condition.

Example:

```
SELECT *
FROM Employees
WHERE Salary > 40000;
```

Result:

| Id | Name  | Department | Salary |
| -- | ----- | ---------- | ------ |
| 3  | Kumar | IT         | 50000  |
| 4  | Priya | Finance    | 45000  |

Only employees earning more than 40000 are returned.

#### **Comparison operators**

| Operator                           | Meaning                                                            | Example                        |
| ---------------------------------- | ------------------------------------------------------------------ | ------------------------------ |
| **`=`**                    | Equal to                                                           | `WHERE department = 'Sales'` |
| **`<>`**or**`!=`** | Not equal to (`<>`is standard ISO SQL;`!=`is widely supported) | `WHERE status <> 'Inactive'` |
| **`>`**                    | Greater than                                                       | `WHERE salary > 50000`       |
| **`<`**                    | Less than                                                          | `WHERE age < 30`             |
| **`>=`**                   | Greater than or equal to                                           | `WHERE marks >= 85`          |
| **`<=`**                   | Less than or equal to                                              | `WHERE price <= 100`         |

#### **AND**

Both conditions must be true.

```
SELECT *
FROM Employees
WHERE Department = 'IT'
AND Salary > 40000;
```

Only Kumar satisfies both conditions.

#### **OR**

At least one condition must be true.

```
SELECT *
FROM Employees
WHERE Department = 'IT'
OR Department = 'HR';
```

Returns employees from either department.

#### **NOT**

Reverses a condition.

```
SELECT *
FROM Employees
WHERE NOT Department = 'IT';
```

Returns employees who are not in IT.

#### **AND vs OR – Important interview trap**

Consider:

```
SELECT *
FROM Employees
WHERE Department = 'IT'
OR Department = 'HR'
AND Salary > 35000;
```

Many beginners assume both conditions are evaluated from left to right.

But SQL evaluates AND before OR.

Equivalent:

```
SELECT *
FROM Employees
WHERE Department = 'IT'
OR
(
    Department = 'HR'
    AND Salary > 35000
);
```

Use parentheses whenever combining AND and OR to make the intended logic clear.

#### **IN**

IN checks whether a value matches any value in a specified list.

Instead of writing:

```
SELECT *
FROM Employees
WHERE Department = 'IT'
OR Department = 'HR';
```

You can write:

```
SELECT *
FROM Employees
WHERE Department IN ('IT', 'HR');
```

This is cleaner and easier to maintain.

#### **NOT IN**

```
SELECT *
FROM Employees
WHERE Department NOT IN ('IT', 'HR');
```

Returns employees who are not in IT or HR.

Interview trap: Be careful when using NOT IN with NULL values in the list.

For example:

```
WHERE Id NOT IN (1, 2, NULL)
```

This will not return the expected remaining rows because comparisons involving NULL produce UNKNOWN.

#### **BETWEEN**

BETWEEN checks whether a value falls within a range.

Example:

```
SELECT *
FROM Employees
WHERE Salary BETWEEN 30000 AND 45000;
```

This includes both boundaries.

Result:

| Name  | Salary |
| ----- | ------ |
| Arun  | 40000  |
| Ravi  | 30000  |
| Priya | 45000  |
| Divya | 35000  |

**Important:** BETWEEN is inclusive.

It is equivalent to:

```
WHERE Salary >= 30000
AND Salary <= 45000;
```

#### **NOT BETWEEN**

```
SELECT *
FROM Employees
WHERE Salary NOT BETWEEN 30000 AND 45000;
```

Here, WHERE Salary < 30000 OR Salary > 45000.

#### **LIKE**

LIKE is used for pattern matching.

It is commonly used for searching text.

SQL Server supports two important wildcards:

| Wildcard | Meaning                 |
| -------- | ----------------------- |
| %        | Zero or more characters |
| _        | Exactly one character   |

Assume these employee names: Arun, Ravi, Kumar, Priya, Divya.

**Names starting with A:**

```
SELECT *
FROM Employees
WHERE Name LIKE 'A%';
```

**Names ending with i:**

```
SELECT *
FROM Employees
WHERE Name LIKE '%i';
```

**Names containing ar:**

```
SELECT *
FROM Employees
WHERE Name LIKE '%ar%';
```

**Names with exactly four characters:**

```
SELECT *
FROM Employees
WHERE Name LIKE '____';
```

Four underscores represent exactly four characters.

Note: LIKE matching case sensitivity depends on the column's collation. Many SQL Server databases use case-insensitive collations by default.

### **ORDER BY**

ORDER BY sorts the retrieved records.

#### **ASC – Ascending order**

```
SELECT *
FROM Employees
ORDER BY Salary ASC;
```

Lowest salary comes first.

#### **DESC – Descending order**

```
SELECT *
FROM Employees
ORDER BY Salary DESC;
```

Highest salary comes first.

#### **Sort using multiple columns:**

```
SELECT *
FROM Employees
ORDER BY Department ASC, Salary DESC;
```

This:

1. Sorts departments alphabetically.
2. Within each department, sorts salaries from highest to lowest.

Important:

- ASC is the default.
- DESC means descending.
- Without ORDER BY, SQL Server does not guarantee result ordering.

### **DISTINCT**

DISTINCT removes duplicate rows from the query result.

Example:

```
SELECT Department
FROM Employees;
```

Result:

| Department |
| ---------- |
| IT         |
| HR         |
| IT         |
| Finance    |
| HR         |

Using DISTINCT:

```
SELECT DISTINCT Department
FROM Employees;
```

Result:

| Department |
| ---------- |
| IT         |
| HR         |
| Finance    |

#### **DISTINCT on multiple columns:**

```
SELECT DISTINCT Department, Salary
FROM Employees;
```

Here, SQL Server considers the combination of Department and Salary.

It does not independently remove duplicates from each column.

### **TOP and OFFSET/FETCH**

These are useful when you want to retrieve a limited number of records.

#### **TOP**

Retrieve the top three highest-paid employees:

```
SELECT TOP 3 *
FROM Employees
ORDER BY Salary DESC;
```

#### **TOP WITH TIES**

Suppose multiple employees have the same salary as the third-highest employee.

```
SELECT TOP 3 WITH TIES *
FROM Employees
ORDER BY Salary DESC;
```

WITH TIES includes additional rows tied with the last selected row, based on the ORDER BY values.

#### **OFFSET and FETCH**

Used for pagination.

Example: Skip the first two employees and retrieve the next two.

```
SELECT *
FROM Employees
ORDER BY Id
OFFSET 2 ROWS
FETCH NEXT 2 ROWS ONLY;
```

This is commonly used when building paginated APIs in ASP.NET Core.

For example:

- Page 1 → First 10 records.
- Page 2 → Next 10 records.
- Page 3 → Next 10 records.

The query must use ORDER BY with OFFSET/FETCH.

### **SQL logical query processing order**

This is a very important interview concept.

Consider:

```
SELECT Department, AVG(Salary) AS AverageSalary
FROM Employees
WHERE Salary > 30000
GROUP BY Department
HAVING AVG(Salary) > 35000
ORDER BY AverageSalary DESC;
```

Although SELECT appears first, SQL logically processes the clauses in this order:

Logical execution order

1. FROM - Identify the source table.
2. WHERE - Filter individual rows.
3. GROUP BY - Group matching rows.
4. HAVING - Filter groups.
5. SELECT - Select the required output columns.
6. ORDER BY - Sort the final result.
7. TOP / OFFSET-FETCH - Limit the returned rows.

**Interview question: Why can't we normally use a SELECT alias in WHERE?**

Example:

```
SELECT Salary * 12 AS AnnualSalary
FROM Employees
WHERE AnnualSalary > 500000;
```

This fails because WHERE is logically processed before SELECT, so the alias is not yet available.

Correct approach:

```
SELECT Salary * 12 AS AnnualSalary
FROM Employees
WHERE Salary * 12 > 500000;
```

### Important interview questions

Q1. What is the difference between WHERE and ORDER BY?

WHERE filters records, whereas ORDER BY sorts records.

Q2. What is the difference between DISTINCT and GROUP BY?

DISTINCT removes duplicate result rows. GROUP BY groups rows and is commonly used with aggregate functions.

Q3. What is the difference between IN and BETWEEN?

- IN checks values against a list.
- BETWEEN checks whether a value falls within a range.

**Q4. What is the difference between LIKE and =?**

`=` checks exact equality, while LIKE supports pattern matching.

**Q5. What happens if ORDER BY is not specified?**

SQL Server does not guarantee the order of returned rows.

**Q6. What is the difference between TOP and OFFSET/FETCH?**

TOP limits the number of returned rows. OFFSET/FETCH supports skipping rows and retrieving a specific number, making it useful for pagination.

**Q7. Can we use multiple columns in ORDER BY?**

Yes. SQL Server sorts by the first column and uses subsequent columns to break ties.

**Q8. Can DISTINCT be used with multiple columns?**

Yes. It removes duplicate combinations of the selected columns.

**Q9. Why can't we use aggregate functions directly in WHERE?**

WHERE filters individual rows before grouping. Aggregate filtering belongs in HAVING.

**Q10. What is the default sorting order?**

ASC (ascending).

### **Common interview traps**

| Question                                                 | Answer      |
| -------------------------------------------------------- | ----------- |
| Is BETWEEN inclusive?                                    | Yes         |
| Is ASC the default?                                      | Yes         |
| Does DISTINCT remove duplicates across multiple columns? | Yes         |
| Does LIKE support wildcards?                             | Yes         |
| Does ORDER BY guarantee sorting?                         | Yes         |
| Does a query without ORDER BY guarantee order?           | No          |
| Can WHERE use SELECT aliases?                            | Normally no |
| Does AND have higher precedence than OR?                 | Yes         |
| Can TOP be used with ORDER BY?                           | Yes         |
| Is OFFSET/FETCH useful for pagination?                   | Yes         |

## **Aggregate Functions in SQL Server**

Aggregate functions perform calculations on multiple rows and return a single result.

For example, suppose we have an Employees table:

| Id | Name  | Department | Salary |
| -- | ----- | ---------- | ------ |
| 1  | Arun  | IT         | 40000  |
| 2  | Ravi  | HR         | 30000  |
| 3  | Kumar | IT         | 50000  |
| 4  | Priya | Finance    | 45000  |
| 5  | Divya | HR         | 35000  |

We can use aggregate functions to calculate:

- Total number of employees.
- Total salary paid.
- Average salary.
- Highest salary.
- Lowest salary.

There are five important aggregate functions.

### **COUNT()**

COUNT() returns the number of rows or non-NULL values.

#### **COUNT(*)** – Counts all rows

```
SELECT COUNT(*)
FROM Employees;
```

Result: `5`

#### **COUNT(column) – Counts non-NULL values**

```
SELECT COUNT(Salary)
FROM Employees;
```

Result: `5`

Suppose one employee's salary is NULL.

| Id | Name  | Salary |
| -- | ----- | ------ |
| 1  | Arun  | 40000  |
| 2  | Ravi  | NULL   |
| 3  | Kumar | 50000  |

Now:

```
SELECT COUNT(*)
FROM Employees;
```

Result: `3`

```
SELECT COUNT(Salary)
FROM Employees;
```

Result: `2`

Why?

- COUNT(*) counts every row.
- COUNT(Salary) ignores NULL values.

#### **COUNT(DISTINCT column)**

Counts unique, non-NULL values.

```
SELECT COUNT(DISTINCT Department)
FROM Employees;
```

If the departments are IT, HR, IT, Finance, HR, the result is `3`.

### **SUM()**

SUM() calculates the total of numeric values.

Example:

```
SELECT SUM(Salary) AS TotalSalary
FROM Employees;
```

Calculation: 40,000 + 30,000 + 50,000 + 45,000 + 35,000

Result: `200000`

#### **SUM with WHERE**

Calculate total salary paid to IT employees:

```
SELECT SUM(Salary) AS ITTotalSalary
FROM Employees
WHERE Department = 'IT';
```

Result: `90000`

Important: SUM ignores NULL values.

### **AVG()**

AVG() calculates the average of numeric values.

Example:

```
SELECT AVG(Salary) AS AverageSalary
FROM Employees;
```

Calculation: 200000 / 5 = 40000

Result: `40000`

#### **AVG with WHERE**

```
SELECT AVG(Salary) AS ITAverageSalary
FROM Employees
WHERE Department = 'IT';
```

Calculation: (40000 + 50000) / 2 = 45000

Result: `45000`

**Important:** AVG ignores NULL values.

For example, if salary values are 40000, NULL and 50000:

Average = (40000 + 50000) / 2 = 45000.

It does not divide by three.

### **MIN()**

MIN() returns the minimum value.

Example:

```
SELECT MIN(Salary) AS MinimumSalary
FROM Employees;
```

Result: `30000`

It can also work with dates and comparable string values.

Example:

```
SELECT MIN(Salary)
FROM Employees
WHERE Department = 'HR';
```

Result: `30000`

### **MAX()**

MAX() returns the maximum value.

Example:

```
SELECT MAX(Salary) AS MaximumSalary
FROM Employees;
```

Result: `50000`

Find the highest salary in IT:

```
SELECT MAX(Salary)
FROM Employees
WHERE Department = 'IT';
```

Result: `50000`

### **Comparison of aggregate functions**

| Function      | Purpose                | Handles NULL            |
| ------------- | ---------------------- | ----------------------- |
| COUNT(*)      | Counts all rows        | Includes rows with NULL |
| COUNT(column) | Counts non-NULL values | Ignores NULL            |
| SUM()         | Calculates total       | Ignores NULL            |
| AVG()         | Calculates average     | Ignores NULL            |
| MIN()         | Minimum value          | Ignores NULL            |
| MAX()         | Maximum value          | Ignores NULL            |

### **Using multiple aggregate functions together**

You can use multiple aggregate functions in one SELECT statement.

Example:

```
SELECT
    COUNT(*) AS TotalEmployees,
    SUM(Salary) AS TotalSalary,
    AVG(Salary) AS AverageSalary,
    MIN(Salary) AS MinimumSalary,
    MAX(Salary) AS MaximumSalary
FROM Employees;
```

Result:

| TotalEmployees | TotalSalary | AverageSalary | MinimumSalary | MaximumSalary |
| -------------- | ----------- | ------------- | ------------- | ------------- |
| 5              | 200000      | 40000         | 30000         | 50000         |

This is commonly used in dashboards and reporting applications.

### **Aggregate functions with GROUP BY – Introduction**

We'll study GROUP BY in detail in the next topic.

For now, understand that aggregate functions can calculate results separately for each group.

Example: Find the total salary for each department.

```
SELECT
    Department,
    SUM(Salary) AS TotalSalary
FROM Employees
GROUP BY Department;
```

Result:

| Department | TotalSalary |
| ---------- | ----------- |
| IT         | 90000       |
| HR         | 65000       |
| Finance    | 45000       |

Here, SQL Server groups employees by department and calculates the salary total for each group.

### **Important interview questions**

**Q1. What is an aggregate function?**

An aggregate function performs calculations on multiple rows and returns a single result per group.

 **Q2. What is the difference between COUNT(** * **) and COUNT(column)?**

COUNT(*) counts all rows, while COUNT(column) counts only non-NULL values.

**Q3. Does AVG() consider NULL values?**

No. AVG() ignores NULL values.

**Q4. Does SUM() return zero if all values are NULL?**

No. SUM() returns NULL when there are no non-NULL input values.

**Q5. Can aggregate functions be used with WHERE?**

Yes, but not directly as aggregate conditions. For aggregate filtering, use HAVING.

**Q6. Can we use multiple aggregate functions in one SELECT?**

Yes.

**Q7. What is COUNT(DISTINCT column)?**

It counts unique non-NULL values in the specified column.

**Q8. Can MIN() and MAX() work with dates?**

Yes. MIN() returns the earliest date and MAX() returns the latest date.

### **Common interview traps**

| Question                                     | Answer              |
| -------------------------------------------- | ------------------- |
| Does COUNT(*) count NULL rows?               | Yes                 |
| Does COUNT(column) count NULL?               | No                  |
| Does AVG ignore NULL?                        | Yes                 |
| Does SUM ignore NULL?                        | Yes                 |
| Does MIN ignore NULL?                        | Yes                 |
| Does MAX ignore NULL?                        | Yes                 |
| Does COUNT(DISTINCT) count NULL?             | No                  |
| Does SUM of all NULL values return zero?     | No, it returns NULL |
| Can aggregate functions work with GROUP BY?  | Yes                 |
| Can aggregate conditions be placed in WHERE? | No, use HAVING      |

## **GROUP BY and HAVING**

They are commonly used in:

- Employee salary reports.
- Department-wise employee counts.
- Sales reports.
- Dashboard calculations.
- Data aggregation.

### What is GROUP BY?

GROUP BY is used to group rows that have the same values in one or more columns.

It is commonly used with aggregate functions such as:

- COUNT()
- SUM()
- AVG()
- MIN()
- MAX()

Consider this Employees table:

| Id | Name    | Department | Salary |
| -- | ------- | ---------- | ------ |
| 1  | Arun    | IT         | 40000  |
| 2  | Ravi    | HR         | 30000  |
| 3  | Kumar   | IT         | 50000  |
| 4  | Priya   | Finance    | 45000  |
| 5  | Divya   | HR         | 35000  |
| 6  | Karthik | IT         | 60000  |

Suppose we want to find the total salary for each department.

Without GROUP BY, SUM() calculates one total for the entire table.

With GROUP BY:

```
SELECT
    Department,
    SUM(Salary) AS TotalSalary
FROM Employees
GROUP BY Department;
```

Result:

| Department | TotalSalary |
| ---------- | ----------- |
| IT         | 150000      |
| HR         | 65000       |
| Finance    | 45000       |

How does it work?

SQL Server:

1. Groups employees by Department.
2. Calculates SUM(Salary) separately for each department.
3. Returns one result per department.

#### **GROUP BY with COUNT()**

Suppose we want to find how many employees work in each department.

```
SELECT
    Department,
    COUNT(*) AS TotalEmployees
FROM Employees
GROUP BY Department;
```

Result:

| Department | TotalEmployees |
| ---------- | -------------- |
| IT         | 3              |
| HR         | 2              |
| Finance    | 1              |

This is frequently used in reporting applications.

#### **GROUP BY with AVG()**

Find the average salary for each department.

```
SELECT
    Department,
    AVG(Salary) AS AverageSalary
FROM Employees
GROUP BY Department;
```

Result:

| Department | AverageSalary |
| ---------- | ------------- |
| IT         | 50000         |
| HR         | 32500         |
| Finance    | 45000         |

#### **GROUP BY with multiple columns**

You can group using multiple columns.

Suppose we have an EmployeeAttendance table:

| Id | Department | Status  |
| -- | ---------- | ------- |
| 1  | IT         | Present |
| 2  | IT         | Absent  |
| 3  | HR         | Present |
| 4  | IT         | Present |
| 5  | HR         | Absent  |
| 6  | HR         | Present |

We want to count attendance status department-wise.

```
SELECT
    Department,
    Status,
    COUNT(*) AS TotalCount
FROM EmployeeAttendance
GROUP BY Department, Status;
```

Result:

| Department | Status  | TotalCount |
| ---------- | ------- | ---------- |
| IT         | Present | 2          |
| IT         | Absent  | 1          |
| HR         | Present | 2          |
| HR         | Absent  | 1          |

**Important:** GROUP BY Department, Status groups rows based on the combination of both columns.

#### Important GROUP BY rule

Every column in SELECT must generally be either:

1. Included in GROUP BY, or
2. Used inside an aggregate function.

Incorrect:

```
SELECT
    Department,
    Name,
    SUM(Salary)
FROM Employees
GROUP BY Department;
```

Why is this incorrect?

Because SQL Server doesn't know which employee Name to display for each department.

Correct:

```
SELECT
    Department,
    SUM(Salary) AS TotalSalary
FROM Employees
GROUP BY Department;
```

Or include Name in GROUP BY if you want individual employee groups.

### **What is HAVING?**

HAVING filters grouped results.

Suppose we want departments whose total salary is greater than 70000.

```
SELECT
    Department,
    SUM(Salary) AS TotalSalary
FROM Employees
GROUP BY Department
HAVING SUM(Salary) > 70000;
```

Result:

| Department | TotalSalary |
| ---------- | ----------- |
| IT         | 150000      |

Why?

- IT = 150000
- HR = 65000
- Finance = 45000

Only IT satisfies the condition.

Remember:

- WHERE filters individual rows.
- HAVING filters groups.

#### **WHERE vs HAVING**

This is one of the most frequently asked SQL interview questions.

| WHERE                                                    | HAVING                                  |
| -------------------------------------------------------- | --------------------------------------- |
| Filters individual rows                                  | Filters grouped results                 |
| Applied before GROUP BY                                  | Applied after GROUP BY                  |
| Normally used with column conditions                     | Commonly used with aggregate conditions |
| Cannot directly use aggregate functions in its condition | Can use aggregate functions             |

Example using WHERE:

Find departments' salary totals considering only employees earning more than 35000.

```
SELECT
    Department,
    SUM(Salary) AS TotalSalary
FROM Employees
WHERE Salary > 35000
GROUP BY Department;
```

Example using HAVING:

Find departments whose total salary exceeds 70000.

```
SELECT
    Department,
    SUM(Salary) AS TotalSalary
FROM Employees
GROUP BY Department
HAVING SUM(Salary) > 70000;
```

#### Using WHERE and HAVING together

You can use both in the same query.

Example:

Find departments where:

- Only employees earning more than 35000 are considered.
- The department's resulting total salary must exceed 70000.

```
SELECT
    Department,
    SUM(Salary) AS TotalSalary
FROM Employees
WHERE Salary > 35000
GROUP BY Department
HAVING SUM(Salary) > 70000;
```

Let's understand:

**Step 1 – WHERE** - Removes employees earning 35000 or less.

**Step 2 – GROUP BY** - Groups remaining employees by department.

**Step 3 – HAVING** - Keeps departments whose remaining salary total exceeds 70000.

Result:

| Department | TotalSalary |
| ---------- | ----------- |
| IT         | 150000      |

#### Logical execution order

SQL logical execution order

1. FROM – Identify source tables.
2. WHERE – Filter individual records.
3. GROUP BY – Group matching records.
4. HAVING – Filter groups.
5. SELECT – Select output columns.
6. ORDER BY – Sort the result.
7. TOP / OFFSET-FETCH – Limit returned rows.

This is the logical processing order, not necessarily the physical execution plan chosen by SQL Server.

### **Real-world interview examples**

These are common questions asked in SQL interviews.

#### **Example 1: Find departments having more than two employees.**

```
SELECT
    Department,
    COUNT(*) AS TotalEmployees
FROM Employees
GROUP BY Department
HAVING COUNT(*) > 2;
```

Result: IT.

#### **Example 2: Find departments with average salary greater than 40000.**

```
SELECT
    Department,
    AVG(Salary) AS AverageSalary
FROM Employees
GROUP BY Department
HAVING AVG(Salary) > 40000;
```

Result: IT and Finance.

#### **Example 3: Find the highest salary in each department.**

```
SELECT
    Department,
    MAX(Salary) AS HighestSalary
FROM Employees
GROUP BY Department;
```

#### **Example 4: Find departments having at least two employees earning more than 35000.**

```
SELECT
    Department,
    COUNT(*) AS TotalEmployees
FROM Employees
WHERE Salary > 35000
GROUP BY Department
HAVING COUNT(*) >= 2;
```

Result: IT.

### **Important interview questions**

**Q1. What is GROUP BY?**

GROUP BY groups rows having the same values in specified columns, usually to perform aggregate calculations.

**Q2. What is HAVING?**

HAVING filters groups after GROUP BY.

**Q3. What is the difference between WHERE and HAVING?**

WHERE filters individual rows before grouping. HAVING filters grouped results after grouping.

**Q4. Can we use GROUP BY without aggregate functions?**

Yes. It can return distinct combinations of grouped columns, although DISTINCT is often clearer for that purpose.

**Q5. Can we use WHERE and HAVING together?**

Yes. WHERE filters rows before grouping, and HAVING filters groups afterward.

**Q6. Can we use aggregate functions in WHERE?**

No, not directly. Use HAVING for aggregate conditions.

**Q7. Can GROUP BY contain multiple columns?**

Yes. It groups by the combination of the specified columns.

**Q8. Can we use SELECT aliases in HAVING?**

In SQL Server, don't rely on SELECT aliases in HAVING. Repeat the aggregate expression or use a derived table/CTE.

**Q9. What happens if we use GROUP BY without aggregate functions?**

It returns one row for each unique combination of grouped column values.

**Q10. Can we use ORDER BY with GROUP BY?**

Yes. ORDER BY sorts the grouped results.

### **Common interview traps**

| Question                                               | Correct answer |
| ------------------------------------------------------ | -------------- |
| Does WHERE execute before GROUP BY?                    | Yes            |
| Does HAVING execute before GROUP BY?                   | No             |
| Can WHERE directly contain SUM()?                      | No             |
| Can HAVING contain SUM()?                              | Yes            |
| Can GROUP BY contain multiple columns?                 | Yes            |
| Can GROUP BY work without aggregate functions?         | Yes            |
| Can we select an ungrouped column without aggregation? | Generally no   |
| Can we use WHERE and HAVING together?                  | Yes            |
| Does HAVING filter individual rows?                    | No             |
