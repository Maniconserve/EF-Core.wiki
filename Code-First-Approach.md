# Code First Approach in .NET Console Application

Code First approach in Entity Framework allows you to define database tables using C# classes instead of designing the database first. The database is automatically created based on the model classes and can be updated using migrations. 

## Step 1: Install Required Packages
To use the **Code First** approach in a **.NET Console Application**, install the necessary NuGet packages:

```
Install-Package Microsoft.EntityFrameworkCore
Install-Package Microsoft.EntityFrameworkCore.SqlServer
Install-Package Microsoft.EntityFrameworkCore.Tools
```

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
Define a context class that inherits from **DbContext**.

```
using Microsoft.EntityFrameworkCore;

public class SchoolContext : DbContext
{
    public DbSet<Student> Students { get; set; }

    protected override void OnConfiguring(DbContextOptionsBuilder optionsBuilder)
    {
        optionsBuilder.UseSqlServer("Server=YOUR_SERVER;Database=SchoolDB;Trusted_Connection=True;");
    }
}
```

## Step 4: Create and Apply Migrations
Use **Entity Framework** commands to create and apply migrations.

```
dotnet ef migrations add InitialCreate
dotnet ef database update
```

## Step 5: Insert Data into Database
Add new records using the **DbContext**.

```
using (var context = new SchoolContext())
{
    var student = new Student { Name = "John Doe", Age = 20 };
    context.Students.Add(student);
    context.SaveChanges();
}
```

## Step 6: Retrieve and Display Data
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

## Step 7: Update a Record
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

## Step 8: Delete a Record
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

## Step 9: Summary
1. **Install** EF Core Packages
2. **Create** Model and Context Classes
3. **Apply Migrations** to Generate Database
4. **Perform CRUD Operations** (**Insert, Retrieve, Update, Delete**)


