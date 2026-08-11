# Chapter 5 – Repository Pattern

## 1. Definition

The Repository Pattern is a design pattern that creates an abstraction layer between the business logic and the data access logic.

A repository acts like an in-memory collection of domain objects. The rest of the application talks to the repository interface and never knows (or cares) whether the data is coming from SQL Server, PostgreSQL, a file, or an in-memory list.

In Clean Architecture terms:

- The **interface** lives in the Domain (or Application) layer
- The **implementation** lives in the Infrastructure layer

## 2. Why It’s Used

- **Decouples** business logic from data access technology
- Makes the Application layer **testable** (you can mock the repository)
- Centralizes all data-access queries in one place
- Makes it possible to change the database later without rewriting services or controllers
- Enforces the Dependency Rule (inner layers never depend on outer layers)

Without the Repository Pattern, your services would talk directly to `DbContext`, tightly coupling the entire application to Entity Framework Core.

## 3. Where I Used It in Employee Directory

| Layer | File | Role |
|-------|------|------|
| **Domain** | `IEmployeeRepository.cs` | Contract |
| **Domain** | `IDepartmentRepository.cs` | Contract |
| **Infrastructure** | `EmployeeRepository.cs` | EF Core implementation |
| **Infrastructure** | `DepartmentRepository.cs` | EF Core implementation |
| **Application** | `EmployeeService` / `DepartmentService` | Consumes the interfaces |
| **Api** | `Program.cs` | Registers interface → implementation |

## 4. Code Examples from My Project

### Repository Interface (lives in Domain)

```csharp
// EmployeeDirectory.Domain/Interfaces/IEmployeeRepository.cs
public interface IEmployeeRepository
{
    Task<(IReadOnlyCollection<Employee> Items, int TotalCount)>
        GetPagedAsync(
            int pageNumber,
            int pageSize,
            string? search,
            int? departmentId,
            string sortBy,
            bool sortDescending);

    Task<Employee?> GetByIdAsync(int id);
    Task<Employee> AddAsync(Employee employee);
    Task UpdateAsync(Employee employee);
    Task DeleteAsync(Employee employee);
    Task<bool> EmailExistsAsync(string email, int? excludedEmployeeId = null);
}
```

```csharp
// EmployeeDirectory.Domain/Interfaces/IDepartmentRepository.cs
public interface IDepartmentRepository
{
    Task<IEnumerable<Department>> GetAllAsync();
    Task<Department?> GetByIdAsync(int id);
    Task<Department> AddAsync(Department department);
    Task UpdateAsync(Department department);
    Task DeleteAsync(int id);
}
```

### Repository Implementation (lives in Infrastructure)

```csharp
// EmployeeDirectory.Infrastructure/Repositories/EmployeeRepository.cs
public class EmployeeRepository : IEmployeeRepository
{
    private readonly EmployeeDirectoryDbContext _context;

    public EmployeeRepository(EmployeeDirectoryDbContext context)
    {
        _context = context;
    }

    public async Task<(IReadOnlyCollection<Employee> Items, int TotalCount)>
        GetPagedAsync(
            int pageNumber,
            int pageSize,
            string? search,
            int? departmentId,
            string sortBy,
            bool sortDescending)
    {
        var query = _context.Employees
            .AsNoTracking()
            .Include(employee => employee.Department)
            .AsQueryable();

        if (!string.IsNullOrWhiteSpace(search))
        {
            var normalizedSearch = search.Trim();

            query = query.Where(employee =>
                employee.FirstName.Contains(normalizedSearch) ||
                employee.LastName.Contains(normalizedSearch) ||
                employee.Email.Contains(normalizedSearch) ||
                employee.JobTitle.Contains(normalizedSearch));
        }

        if (departmentId.HasValue)
        {
            query = query.Where(employee =>
                employee.DepartmentId == departmentId.Value);
        }

        var totalCount = await query.CountAsync();

        query = ApplySorting(query, sortBy, sortDescending);

        var skip = (pageNumber - 1) * pageSize;

        var employees = await query
            .Skip(skip)
            .Take(pageSize)
            .ToListAsync();

        return (employees, totalCount);
    }

    public async Task<Employee?> GetByIdAsync(int id)
    {
        return await _context.Employees
            .AsNoTracking()
            .Include(e => e.Department)
            .FirstOrDefaultAsync(e => e.Id == id);
    }

    public async Task<Employee> AddAsync(Employee employee)
    {
        _context.Employees.Add(employee);
        await _context.SaveChangesAsync();

        return await _context.Employees
            .AsNoTracking()
            .Include(e => e.Department)
            .FirstAsync(e => e.Id == employee.Id);
    }

    public async Task UpdateAsync(Employee employee)
    {
        _context.Employees.Update(employee);
        await _context.SaveChangesAsync();
    }

    public async Task DeleteAsync(Employee employee)
    {
        _context.Employees.Remove(employee);
        await _context.SaveChangesAsync();
    }

    public async Task<bool> EmailExistsAsync(
        string email,
        int? excludedEmployeeId = null)
    {
        var normalizedEmail = email.Trim().ToLower();

        return await _context.Employees.AnyAsync(e =>
            e.Email.ToLower() == normalizedEmail &&
            (!excludedEmployeeId.HasValue ||
             e.Id != excludedEmployeeId.Value));
    }

    // Private helper for dynamic sorting
    private static IQueryable<Employee> ApplySorting(...) { ... }
}
```

```csharp
// EmployeeDirectory.Infrastructure/Repositories/DepartmentRepository.cs
public class DepartmentRepository : IDepartmentRepository
{
    private readonly EmployeeDirectoryDbContext _context;

    public DepartmentRepository(EmployeeDirectoryDbContext context)
    {
        _context = context;
    }

    public async Task<IEnumerable<Department>> GetAllAsync()
    {
        return await _context.Departments
            .OrderBy(d => d.Name)
            .ToListAsync();
    }

    // ... GetByIdAsync, AddAsync, UpdateAsync, DeleteAsync
}
```

### Registration in Program.cs

```csharp
builder.Services.AddScoped<IEmployeeRepository, EmployeeRepository>();
builder.Services.AddScoped<IDepartmentRepository, DepartmentRepository>();
```

## 5. Diagram

```
┌─────────────────────────────────────┐
│         Application Layer           │
│                                     │
│   EmployeeService                   │
│   depends on → IEmployeeRepository  │  ← only knows the interface
└──────────────────┬──────────────────┘
                   │
                   │ injected at runtime
                   ▼
┌─────────────────────────────────────┐
│       Infrastructure Layer          │
│                                     │
│   EmployeeRepository                │
│   implements IEmployeeRepository    │
│   talks to → EmployeeDirectoryDbContext
└─────────────────────────────────────┘
```

## 6. Best Practices

- Define repository interfaces in the **Domain** (or Application) project.
- Implement them only in the **Infrastructure** project.
- Keep repositories focused on data access — no business rules.
- Prefer returning domain entities (or simple tuples) from repositories. Mapping to DTOs belongs in the Service layer.
- Use `AsNoTracking()` for read-only queries to improve performance.
- Avoid exposing `IQueryable` from the repository (it leaks EF Core).
- One repository per aggregate root is a common and clean approach (`Employee`, `Department`).

## 7. Common Mistakes

| Mistake | Why it’s bad | Better approach |
|---------|--------------|-----------------|
| Putting repository interfaces in Infrastructure | Breaks the Dependency Rule | Put interfaces in Domain |
| Returning `IQueryable` from the repository | Leaks EF Core into upper layers | Return concrete collections or specific shapes |
| Putting business logic inside the repository | Repositories become hard to test and reuse | Keep business rules in the Service layer |
| Creating a generic `IRepository<T>` too early | Often becomes a leaky abstraction | Start with specific repositories |
| Calling `SaveChangesAsync` in every method without thinking about unit of work | Can lead to partial saves | Acceptable for simple apps; consider Unit of Work later |

## 8. Interview Corner

**Easy**  
What is the Repository Pattern and why do we use it?

**Medium**  
Why do we put the repository interface in the Domain project and the implementation in the Infrastructure project?

**Hard**  
What are the trade-offs between a specific repository (`IEmployeeRepository`) and a generic repository (`IRepository<T>`)? When would you choose one over the other?

**Whiteboard Question**  
Draw the flow of a “Get Paged Employees” request from the controller down to the database, highlighting where the repository is used and what each layer is responsible for.

**Coding Challenge**  
Write an `IDepartmentRepository` and its EF Core implementation that supports getting all departments ordered by name and checking whether a department name already exists (for uniqueness validation).

## 9. Flashcards

**Q:** Where should the repository interface live in Clean Architecture?  
**A:** In the Domain (or Application) layer so that the Application layer can depend on it without knowing about Infrastructure.

**Q:** Why shouldn’t a repository return `IQueryable`?  
**A:** It exposes Entity Framework details to upper layers and makes the repository leaky.

**Q:** What is the main responsibility of a repository?  
**A:** To act as a collection-like interface for retrieving and persisting domain entities.

**Q:** In Employee Directory, why does `GetPagedAsync` return a tuple `(Items, TotalCount)`?  
**A:** So the service can build a proper `PagedResult` DTO without the repository knowing about DTOs or pagination presentation concerns.

## 10. Mini Exercises

1. Open both repository interfaces and both implementations. Confirm that the Application project never references the Infrastructure project.
2. Add a new method `Task<bool> NameExistsAsync(string name)` to `IDepartmentRepository` and implement it.
3. Temporarily make `EmployeeService` depend on `EmployeeRepository` (the concrete class) instead of the interface. Notice how this breaks testability and the Dependency Rule.
4. Explain why `AsNoTracking()` is used in most of the read methods in `EmployeeRepository`.

## 11. Real World

Almost every professional ASP.NET Core application that follows Clean Architecture or similar layered design uses the Repository Pattern (or a close variation such as a query/command handler that still abstracts the data source).

Interviewers love this topic because it reveals whether you understand:

- Separation of concerns
- Testability
- The Dependency Rule

Being able to open your real `IEmployeeRepository` and `EmployeeRepository` and walk through the design decisions is far more powerful than reciting a textbook definition.
