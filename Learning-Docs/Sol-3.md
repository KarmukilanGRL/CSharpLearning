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
