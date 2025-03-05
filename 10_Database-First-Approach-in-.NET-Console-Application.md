## Introduction
Database First is an approach in Entity Framework where the database schema is already designed, and models are generated based on the existing database. This guide explains how to implement the Database First approach in a .NET Console Application using Entity Framework Core.

## Step 1: Install Required Packages
In your .NET console project, install the required EF Core packages via NuGet Package Manager Console:

```
Install-Package Microsoft.EntityFrameworkCore.SqlServer
Install-Package Microsoft.EntityFrameworkCore.Tools
```

## Step 2: Scaffold the Database Context and Models
Run the following command in Package Manager Console (PMC) to generate entity classes and DbContext from the database:

```powershell
Scaffold-DbContext "Server=localhost\SQLEXPRESS;Database=YourDatabaseName;Trusted_Connection=True;TrustServerCertificate=True;" Microsoft.EntityFrameworkCore.SqlServer -OutputDir Models
```
Before Running

![image](https://github.com/user-attachments/assets/93e2b5aa-4507-474a-a621-33e1586a2a61)

This command generates:
- `DbContext` class (e.g., `YourDatabaseNameContext`)
- Entity classes for each table in the `Models` folder

![image](https://github.com/user-attachments/assets/ffd6ea1a-6f3c-4542-8e27-375898d3856a)

## Step 3: Configure DbContext in Console Application
Modify `Program.cs` to initialize `DbContext` and interact with the database:

```csharp
using System;
using System.Linq;
using Microsoft.EntityFrameworkCore;
using YourNamespace.Models;

class Program
{
    static void Main()
    {
        using (var context = new YourDatabaseNameContext())
        {
            var records = context.YourTableName.ToList();
            foreach (var record in records)
            {
                Console.WriteLine($"ID: {record.Id}, Name: {record.Name}");
            }
        }
    }
}
```
![image](https://github.com/user-attachments/assets/734d7a41-c52b-49c3-9a04-d9c064902175)

## Step 4: Storing Connection String Securely
Instead of hardcoding, store the connection string in `appsettings.json`:
```json
{
  "ConnectionStrings": {
    "DefaultConnection": "Server=localhost\\SQLEXPRESS;Database=YourDatabaseName;Trusted_Connection=True;TrustServerCertificate=True;"
  }
}
```

Modify `DbContext` to use the configuration:
```csharp
protected override void OnConfiguring(DbContextOptionsBuilder optionsBuilder)
{
    if (!optionsBuilder.IsConfigured)
    {
        IConfigurationRoot configuration = new ConfigurationBuilder()
            .SetBasePath(Directory.GetCurrentDirectory())
            .AddJsonFile("appsettings.json")
            .Build();
        
        optionsBuilder.UseSqlServer(configuration.GetConnectionString("DefaultConnection"));
    }
}
```
[Git Link](https://github.com/Maniconserve/EFCore_DBFirst.git)

## Conclusion
The Database First approach in EF Core is useful when working with an existing database. By scaffolding the DbContext and models, developers can easily integrate a database into a .NET Console application and perform CRUD operations efficiently.

