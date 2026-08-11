# Chapter 1 – Architecture

## 1. Definition

Architecture is the high-level structure of a software system — how the code is organized into projects, layers, and responsibilities, and how those pieces communicate with each other.

In modern .NET applications, the most common professional approach is **Clean Architecture** (also called Onion Architecture or Hexagonal Architecture). The core idea is simple:

> The most important business rules live in the center.  
> Everything else (database, UI, frameworks) depends on the center, never the other way around.

## 2. Why It’s Used

Without a clear architecture, applications quickly become:

- Hard to change
- Hard to test
- Hard to understand
- Fragile when new features are added

Clean Architecture solves these problems by enforcing **separation of concerns** and the **Dependency Rule**:

- Domain has no dependencies
- Application depends only on Domain
- Infrastructure and Api depend on Application and Domain
- Nothing depends on the Api or Infrastructure layers

This makes the system easier to maintain, test, and evolve over years.

## 3. Where I Used It in Employee Directory

My solution is split into **four projects** + a test project:

```
EmployeeDirectory/
├── EmployeeDirectory.Api
├── EmployeeDirectory.Application
├── EmployeeDirectory.Domain
├── EmployeeDirectory.Infrastructure
└── tests/
    └── EmployeeDirectory.Application.Tests
```

| Project                        | Responsibility                                      | Key Contents                                      |
|--------------------------------|-----------------------------------------------------|---------------------------------------------------|
| **Domain**                     | Core business entities and repository contracts     | `Employee`, `Department`, `IEmployeeRepository`, `IDepartmentRepository` |
| **Application**                | Use cases, business logic, DTOs, service contracts  | `EmployeeService`, `DepartmentService`, DTOs, AutoMapper profiles |
| **Infrastructure**             | Data access and external concerns                   | `EmployeeDirectoryDbContext`, `EmployeeRepository`, `DepartmentRepository`, Migrations |
| **Api**                        | HTTP entry point                                    | Controllers, Middleware, `Program.cs`             |

## 4. Code Examples from My Project

**Domain Entity (pure business object)**

```csharp
// EmployeeDirectory.Domain/Entities/Employee.cs
namespace EmployeeDirectory.Domain.Entities
{
    public class Employee
    {
        public int Id { get; set; }
        public string FirstName { get; set; } = string.Empty;
        public string LastName { get; set; } = string.Empty;
        public string Email { get; set; } = string.Empty;
        public string JobTitle { get; set; } = string.Empty;
        public DateTime HireDate { get; set; }

        public int DepartmentId { get; set; }
        public Department Department { get; set; } = null!;
    }
}
```

**Domain Interface (contract defined in the center)**

```csharp
// EmployeeDirectory.Domain/Interfaces/IEmployeeRepository.cs
public interface IEmployeeRepository
{
    Task<(IReadOnlyCollection<Employee> Items, int TotalCount)> GetPagedAsync(
        int pageNumber, int pageSize, string? search,
        int? departmentId, string sortBy, bool sortDescending);

    Task<Employee?> GetByIdAsync(int id);
    Task<Employee> AddAsync(Employee employee);
    Task UpdateAsync(Employee employee);
    Task DeleteAsync(Employee employee);
    Task<bool> EmailExistsAsync(string email, int? excludedEmployeeId = null);
}
```

**Application Service (business logic lives here)**

```csharp
// EmployeeDirectory.Application/Services/EmployeeService.cs
public class EmployeeService : IEmployeeService
{
    private readonly IEmployeeRepository _employeeRepository;
    private readonly IDepartmentRepository _departmentRepository;
    private readonly IMapper _mapper;

    public EmployeeService(
        IEmployeeRepository employeeRepository,
        IDepartmentRepository departmentRepository,
        IMapper mapper)
    {
        _employeeRepository = employeeRepository;
        _departmentRepository = departmentRepository;
        _mapper = mapper;
    }

    // Business rules (email uniqueness, department existence, trimming, etc.) live here
}
```

**Infrastructure Implementation**

```csharp
// EmployeeDirectory.Infrastructure/Repositories/EmployeeRepository.cs
public class EmployeeRepository : IEmployeeRepository
{
    private readonly EmployeeDirectoryDbContext _context;

    public EmployeeRepository(EmployeeDirectoryDbContext context)
    {
        _context = context;
    }

    // EF Core queries live only in this project
}
```

**Api Layer (thin controller)**

```csharp
// EmployeeDirectory.Api/Controllers/EmployeesController.cs
[ApiController]
[Route("api/[controller]")]
public class EmployeesController : Controller
{
    private readonly IEmployeeService _employeeService;

    public EmployeesController(IEmployeeService employeeService)
    {
        _employeeService = employeeService;
    }

    [HttpGet]
    public async Task<ActionResult<PagedResult<EmployeeDto>>> GetPaged(
        [FromQuery] EmployeeQueryParameters parameters)
    {
        var result = await _employeeService.GetPagedAsync(parameters);
        return Ok(result);
    }
}
```

**Composition Root (Program.cs)**

```csharp
// EmployeeDirectory.Api/Program.cs
builder.Services.AddScoped<IEmployeeRepository, EmployeeRepository>();
builder.Services.AddScoped<IEmployeeService, EmployeeService>();
builder.Services.AddScoped<IDepartmentRepository, DepartmentRepository>();
builder.Services.AddScoped<IDepartmentService, DepartmentService>();
```

## 5. Diagram

```
┌─────────────────────────────────────────────────────┐
│                    Api Project                      │
│  Controllers  │  Middleware  │  Program.cs          │
└──────────────────────┬──────────────────────────────┘
                       │ depends on
┌──────────────────────▼──────────────────────────────┐
│               Application Project                   │
│  Services  │  DTOs  │  Interfaces  │  Mappings      │
└──────────────────────┬──────────────────────────────┘
                       │ depends on
┌──────────────────────▼──────────────────────────────┐
│                 Domain Project                      │
│           Entities  │  Repository Interfaces        │
└──────────────────────▲──────────────────────────────┘
                       │ implemented by
┌──────────────────────┴──────────────────────────────┐
│             Infrastructure Project                  │
│  DbContext  │  Repositories  │  Migrations          │
└─────────────────────────────────────────────────────┘
```

## 6. Best Practices

- Keep the Domain project free of any external dependencies (no EF Core, no ASP.NET, no AutoMapper).
- Define repository interfaces in Domain (or Application) and implement them in Infrastructure.
- Controllers should be extremely thin — only map HTTP concerns and call services.
- Register all dependencies in the Api project’s `Program.cs` (Composition Root).
- Prefer constructor injection over service locator patterns.
- Use DTOs at the Application boundary so entities never leave the inner layers.

## 7. Common Mistakes

| Mistake | Why it’s bad | Better approach |
|---------|--------------|-----------------|
| Putting business logic in controllers | Controllers become fat and hard to test | Move logic into Application services |
| Referencing Infrastructure from Application | Breaks the Dependency Rule | Application only knows interfaces |
| Exposing entities directly from the API | Creates tight coupling and security risks | Always return DTOs |
| Creating a single “god” project | Impossible to test or evolve cleanly | Split into the four projects shown above |
| Leaking EF Core types (`IQueryable`, `DbSet`) outside Infrastructure | Makes the rest of the system depend on the database | Return plain entities or DTOs |

## 8. Interview Corner

**Easy**  
What is the main purpose of separating an application into multiple projects?

**Medium**  
In Clean Architecture, why do we put repository interfaces in the Domain (or Application) project instead of the Infrastructure project?

**Hard**  
Explain the Dependency Rule and how it is enforced in a typical ASP.NET Core solution with four projects.

**Whiteboard Question**  
Draw the layer diagram of a Clean Architecture .NET solution and show the direction of dependencies. Then explain what would break if the Application project referenced the Infrastructure project.

**Coding Challenge**  
Given a single-project ASP.NET Core app that has controllers talking directly to a DbContext, sketch how you would refactor it into the four-project structure used in Employee Directory.

## 9. Flashcards

**Q:** What is the Dependency Rule?  
**A:** Source code dependencies can only point inward. Outer layers depend on inner layers, never the reverse.

**Q:** Where should business rules live?  
**A:** In the Application layer (services) or Domain layer (entities), never in controllers or repositories.

**Q:** Why is `Program.cs` called the Composition Root?  
**A:** It is the single place where all concrete implementations are wired to their interfaces.

**Q:** Name the four projects in Employee Directory and their main responsibility.  
**A:** Domain (entities + contracts), Application (use cases + DTOs), Infrastructure (data access), Api (HTTP).

## 10. Mini Exercises

1. Open your solution and list every project reference. Verify that Domain has zero project references.
2. Move the email-uniqueness check from `EmployeeService` into the controller. Notice how the controller becomes harder to unit test.
3. Try to make the Application project reference Infrastructure. Observe the architectural violation.
4. Write a short paragraph explaining why `EmployeeDto` lives in Application and not in Domain or Api.

## 11. Real World

In real companies, this exact four-project structure (or a very close variation) is the standard for any non-trivial ASP.NET Core application. Teams use it because:

- New developers can understand the codebase faster
- Features can be developed and tested in isolation
- Database technology can be swapped later with minimal impact
- The system survives years of feature growth without becoming a mess

When interviewers ask “How would you structure a real enterprise application?”, answering with this architecture and being able to defend every decision is one of the strongest signals of professional-level thinking.
