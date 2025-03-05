# Entity Framework Core: Eager, Lazy, and Explicit Loading

## Introduction
In Entity Framework Core (EF Core), loading related data is a crucial concept. There are three primary ways to load related entities:

1. **Eager Loading** - Data is loaded immediately with the main entity.
2. **Lazy Loading** - Data is loaded on demand when accessed.
3. **Explicit Loading** - Data is loaded manually via code.

This document demonstrates these loading methods using an Employee-Department model.

---

## Setup Instructions

### 1. Install Required Packages

Ensure you have installed the necessary NuGet packages:
```sh
Install-Package Microsoft.EntityFrameworkCore
Install-Package Microsoft.EntityFrameworkCore.SqlServer
Install-Package Microsoft.EntityFrameworkCore.Proxies
Install-Package Microsoft.Extensions.Configuration.Json
```

### 2. Configure `appsettings.json`
Create an `appsettings.json` file and add your SQL Server connection string:
```json
{
  "ConnectionStrings": {
    "DefaultConnection": "Server=YOUR_SERVER;Database=CompanyDB;Trusted_Connection=True;"
  }
}
```

### 3. Define Models

#### Employee.cs
```csharp
public class Employee
{
    public int Id { get; set; }
    public string Name { get; set; }
    public int DepartmentId { get; set; }
    public virtual Department Department { get; set; }
}
```

#### Department.cs
```csharp
public class Department
{
    public int Id { get; set; }
    public string DepartmentName { get; set; }
    public virtual ICollection<Employee> Employees { get; set; } = new List<Employee>();
}
```

### 4. Configure `ApplicationDbContext`

```csharp
public class ApplicationDbContext : DbContext
{
    public DbSet<Employee> Employees { get; set; }
    public DbSet<Department> Departments { get; set; }

    public ApplicationDbContext(DbContextOptions<ApplicationDbContext> options) : base(options) { }
}
```

---

## Implementing Different Loading Strategies

### 1. Eager Loading
Eager loading retrieves related entities along with the main entity using `Include()`.

```csharp
static void EagerLoading(ApplicationDbContext context)
{
    var departments = context.Departments.Include(d => d.Employees).ToList();
    foreach (var department in departments)
    {
        Console.WriteLine($"{department.DepartmentName} has employees: {string.Join(", ", department.Employees.Select(e => e.Name))}");
    }
}
```

![image](https://github.com/user-attachments/assets/c9d23253-48f6-47d1-a140-f9e2dd6d68a3)

### 2. Lazy Loading
Lazy loading loads related data only when it is accessed for the first time.

**Enable Lazy Loading:**
Modify dependency injection in `Program.cs`:
```csharp
services.AddDbContext<ApplicationDbContext>(options =>
    options.UseSqlServer(configuration.GetConnectionString("DefaultConnection"))
           .UseLazyLoadingProxies());
```

**Implementation:**
```csharp
static void LazyLoading(ApplicationDbContext context)
{
    var departments = context.Departments.ToList();
    foreach (var department in departments)
    {
        Console.WriteLine($"{department.DepartmentName} has employees: {string.Join(", ", department.Employees.Select(e => e.Name))}");
    }
}
```
![image](https://github.com/user-attachments/assets/09d2acff-5da9-400c-bbce-b61dba26a609)

### 3. Explicit Loading
Explicit loading requires manually calling `Load()` on the navigation property.

```csharp
static void ExplicitLoading(ApplicationDbContext context)
{
    var department = context.Departments.FirstOrDefault();
    if (department != null)
    {
        context.Entry(department).Collection(d => d.Employees).Load();
        Console.WriteLine($"{department.DepartmentName} has employees: {string.Join(", ", department.Employees.Select(e => e.Name))}");
    }
}
```
![image](https://github.com/user-attachments/assets/8bd72a45-c9da-4d39-a4e3-bc486c2a4823)

## Conclusion

- **Eager Loading:** Fetches data immediately with `.Include()`.
- **Lazy Loading:** Fetches related data only when accessed (requires `UseLazyLoadingProxies()`).
- **Explicit Loading:** Manually loads related data using `Load()`.

[Git Repo](https://github.com/Maniconserve/Loadings.git)
---

