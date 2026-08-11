# Chapter 4 – Dependency Injection

## 1. Definition

Dependency Injection (DI) is a design pattern where a class receives the objects it depends on (its dependencies) from the outside, instead of creating them itself.

In ASP.NET Core, the framework provides a built-in **Inversion of Control (IoC) container** that manages the creation and lifetime of these dependencies.

Instead of this:

```csharp
public class EmployeeService
{
    private readonly EmployeeRepository _repo = new EmployeeRepository(); // tightly coupled
}
```

We do this:

```csharp
public class EmployeeService
{
    private readonly IEmployeeRepository _repo;

    public EmployeeService(IEmployeeRepository repo) // injected from outside
    {
        _repo = repo;
    }
}
```

## 2. Why It’s Used

- **Loose coupling** — classes depend on abstractions (interfaces), not concrete implementations.
- **Testability** — you can easily inject mocks or fakes during unit tests.
- **Flexibility** — you can swap implementations (e.g., change from SQL Server to another database) without changing the consuming code.
- **Centralized configuration** — all wiring happens in one place (`Program.cs`), called the **Composition Root**.

Without DI, Clean Architecture becomes almost impossible to maintain.

## 3. Where I Used It in Employee Directory

Dependency Injection is used throughout the solution:

| Location | What is injected |
|----------|------------------|
| `EmployeesController` | `IEmployeeService` |
| `DepartmentsController` | `IDepartmentService` |
| `EmployeeService` | `IEmployeeRepository`, `IDepartmentRepository`, `IMapper` |
| `DepartmentService` | `IDepartmentRepository`, `IMapper` |
| `EmployeeRepository` / `DepartmentRepository` | `EmployeeDirectoryDbContext` |
| `Program.cs` | All interface → concrete class registrations |

The **Composition Root** is `EmployeeDirectory.Api/Program.cs`.

## 4. Code Examples from My Project

### Registration (Composition Root)

```csharp
// EmployeeDirectory.Api/Program.cs

builder.Services.AddDbContext<EmployeeDirectoryDbContext>(options =>
    options.UseSqlServer(connectionString));

builder.Services.AddAutoMapper(
    configuration =>
    {
        configuration.LicenseKey = autoMapperLicenseKey;
    },
    typeof(MappingProfile).Assembly);

builder.Services.AddScoped<IDepartmentRepository, DepartmentRepository>();
builder.Services.AddScoped<IDepartmentService, DepartmentService>();
builder.Services.AddScoped<IEmployeeRepository, EmployeeRepository>();
builder.Services.AddScoped<IEmployeeService, EmployeeService>();
```

### Constructor Injection in the Service Layer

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

    // ... methods use the injected dependencies
}
```

### Constructor Injection in the Controller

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

### Repository also receives its dependency via DI

```csharp
// EmployeeDirectory.Infrastructure/Repositories/EmployeeRepository.cs

public class EmployeeRepository : IEmployeeRepository
{
    private readonly EmployeeDirectoryDbContext _context;

    public EmployeeRepository(EmployeeDirectoryDbContext context)
    {
        _context = context;
    }
}
```

## 5. Diagram

```
┌──────────────────────────────────────────────────────┐
│                   Program.cs                         │
│              (Composition Root)                      │
│                                                      │
│  AddScoped<IEmployeeService, EmployeeService>()      │
│  AddScoped<IEmployeeRepository, EmployeeRepository>()│
│  AddDbContext<EmployeeDirectoryDbContext>()          │
└──────────────────────┬───────────────────────────────┘
                       │ creates & injects
                       ▼
┌──────────────────────────────────────────────────────┐
│              EmployeesController                     │
│  needs → IEmployeeService                            │
└──────────────────────┬───────────────────────────────┘
                       │ injected
                       ▼
┌──────────────────────────────────────────────────────┐
│                EmployeeService                       │
│  needs → IEmployeeRepository                         │
│  needs → IDepartmentRepository                       │
│  needs → IMapper                                     │
└──────────────────────┬───────────────────────────────┘
                       │ injected
                       ▼
┌──────────────────────────────────────────────────────┐
│              EmployeeRepository                      │
│  needs → EmployeeDirectoryDbContext                  │
└──────────────────────────────────────────────────────┘
```

## 6. Best Practices

- Register dependencies against **interfaces**, not concrete classes.
- Prefer **constructor injection** over property or method injection.
- Keep the Composition Root (`Program.cs`) as the only place that knows about concrete implementations.
- Choose the correct lifetime:
  - `AddScoped` → one instance per HTTP request (most common for services & repositories)
  - `AddTransient` → new instance every time it is requested
  - `AddSingleton` → one instance for the entire application lifetime
- Never call `new` on services or repositories inside your application code.
- Register `DbContext` with `AddDbContext` (it is scoped by default).

## 7. Common Mistakes

| Mistake | Why it’s bad | Better approach |
|---------|--------------|-----------------|
| Using `new` inside a service or controller | Creates tight coupling and makes testing hard | Inject the dependency |
| Registering a concrete class instead of an interface | You lose the ability to swap implementations | Always register `Interface → Implementation` |
| Using Singleton for a service that depends on Scoped (e.g. DbContext) | Causes captive dependency bugs | Match lifetimes carefully |
| Putting business logic or service resolution inside `Program.cs` beyond registration | Composition Root becomes polluted | Keep it only for registration |
| Injecting too many dependencies into one class | Class is doing too much (SRP violation) | Split the class |

## 8. Interview Corner

**Easy**  
What is Dependency Injection and why do we use it?

**Medium**  
Explain the difference between Transient, Scoped, and Singleton lifetimes. Which one did you use for repositories and services in Employee Directory, and why?

**Hard**  
What is a captive dependency? How can it occur in ASP.NET Core, and how do you avoid it?

**Whiteboard Question**  
Draw the dependency flow from a controller request all the way down to the database in the Employee Directory project. Show where each dependency is injected.

**Coding Challenge**  
Refactor a class that currently creates its own `EmployeeRepository` with `new` so that it receives `IEmployeeRepository` via constructor injection. Then show how you would register it in `Program.cs`.

## 9. Flashcards

**Q:** What is the Composition Root?  
**A:** The single place in the application (usually `Program.cs`) where all concrete implementations are registered with the DI container.

**Q:** Why do we inject interfaces instead of concrete classes?  
**A:** So we can change the implementation without changing the consuming code, and so we can easily mock dependencies in tests.

**Q:** What lifetime should most services and repositories use in a web application?  
**A:** Scoped (`AddScoped`) — one instance per HTTP request.

**Q:** What happens if a Singleton service depends on a Scoped service?  
**A:** Captive dependency. The Scoped service is effectively promoted to Singleton and can cause bugs (especially with DbContext).

## 10. Mini Exercises

1. Open `Program.cs` and list every `AddScoped` registration. Explain why each one is Scoped.
2. Temporarily change `IEmployeeService` registration to `AddSingleton`. What problems could this cause?
3. In `EmployeeService`, remove the constructor parameters and try to create the repositories with `new`. Notice how the code becomes harder to test.
4. Write a unit test for `EmployeeService` that passes a mock `IEmployeeRepository`. (You will expand this in the Unit Testing chapter.)

## 11. Real World

In professional .NET codebases, Dependency Injection is non-negotiable. Almost every modern ASP.NET Core application uses the built-in container (or a third-party one like Autofac or Lamar for advanced scenarios).

Interviewers frequently ask:

- “How do you manage dependencies in your projects?”
- “What is the lifetime of a DbContext?”
- “Have you ever had a captive dependency issue?”

Being able to point to your real `Program.cs` and walk through the exact registrations in Employee Directory is a strong signal that you understand professional application design.
