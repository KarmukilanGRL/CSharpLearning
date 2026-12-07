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

**1. Detached** - Entity is not tracked

**2. Added / Unchanged** - Entity starts being tracked

**3. Modified** - Property changed

**4. Deleted** - Entity removed

After SaveChanges succeeds, Added and Modified entities normally become Unchanged. Deleted entities become Detached.
