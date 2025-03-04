# Code First Approach in .NET Console Application

Code First approach in Entity Framework allows you to define database tables using C# classes instead of designing the database first. The database is automatically created based on the model classes and can be updated using migrations. 

## Step 1: Install Required Packages
To use the **Code First** approach in a **.NET Console Application**, install the necessary NuGet packages:

```
Install-Package Microsoft.EntityFrameworkCore
Install-Package Microsoft.EntityFrameworkCore.SqlServer
Install-Package Microsoft.EntityFrameworkCore.Tools
```
![image](https://github.com/user-attachments/assets/d567d868-bb78-45cb-9947-7e8ac49ebb4c)

## Step 2: Create Model Class
Create an entity class representing a database table.

```
public class Student
{
    public int Id { get; set; }
    public string Name { get; set; }
    public int Age { get; set; }
}
```

## Step 3: Create a DbContext Class
Define a context class that inherits from **DbContext** and reads the connection string from a configuration file.

```
using Microsoft.EntityFrameworkCore;
using Microsoft.Extensions.Configuration;
using System.IO;

public class SchoolContext : DbContext
{
    public DbSet<Student> Students { get; set; }

    protected override void OnConfiguring(DbContextOptionsBuilder optionsBuilder)
    {
        var configuration = new ConfigurationBuilder()
            .SetBasePath(Directory.GetCurrentDirectory())
            .AddJsonFile("appsettings.json")
            .Build();
        
        string connectionString = configuration.GetConnectionString("DefaultConnection");
        optionsBuilder.UseSqlServer(connectionString);
    }
}
```

## Step 4: Configure Connection String in appsettings.json
Create an **appsettings.json** file in the project root and define the connection string.
```
{
  "ConnectionStrings": {
    "DefaultConnection": "Server=YOUR_SERVER;Database=SchoolDB;Trusted_Connection=True;"
  }
}
```
## Step 5: Create and Apply Migrations
Use **Entity Framework** commands to create and apply migrations.

```
PM> Add-Migration students
```
![image](https://github.com/user-attachments/assets/cf95e3dd-6229-4e02-a1cc-86078958adab)

When a migration is created, a generated C# file is produced with the specified migration name. This file contains Up and Down methods, which define the changes applied to the database and the actions needed to revert those changes, respectively.

![image](https://github.com/user-attachments/assets/74db8e34-3016-4066-a45e-2ce60c8e51a9)

```
PM> Update-Database
```

![image](https://github.com/user-attachments/assets/37007b94-92a5-4d43-a16d-01feabb5ede7)

we can see the table created in the respective database

![image](https://github.com/user-attachments/assets/fd59ed15-4859-4cf9-b0c3-f28f0dc29b17)

## Step 6: Insert Data into Database
Add new records using the **DbContext**.

```
using (var context = new SchoolContext())
{
    var student = new Student { Name = "John Doe", Age = 20 };
    context.Students.Add(student);
    context.SaveChanges();
}
```

## Step 7: Retrieve and Display Data
Query the database to retrieve data.

```
using (var context = new SchoolContext())
{
    var students = context.Students.ToList();
    foreach (var student in students)
    {
        Console.WriteLine($"ID: {student.Id}, Name: {student.Name}, Age: {student.Age}");
    }
}
```

## Step 8: Update a Record
Modify an existing record in the database.

```
using (var context = new SchoolContext())
{
    var student = context.Students.FirstOrDefault(s => s.Name == "John Doe");
    if (student != null)
    {
        student.Age = 21;
        context.SaveChanges();
    }
}
```

## Step 9: Delete a Record
Remove an entry from the database.

```
using (var context = new SchoolContext())
{
    var student = context.Students.FirstOrDefault(s => s.Name == "John Doe");
    if (student != null)
    {
        context.Students.Remove(student);
        context.SaveChanges();
    }
}
```

## Step 10: Summary
1. **Install** EF Core Packages
2. **Create** Model and Context Classes
3. **Apply Migrations** to Generate Database
4. **Perform CRUD Operations** (**Insert, Retrieve, Update, Delete**)


