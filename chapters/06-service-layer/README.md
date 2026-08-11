# Chapter 6 – Service Layer

## 1. Definition

The Service Layer is the part of the application that contains the **business logic** and **use cases**.

It sits between the API (controllers) and the data access layer (repositories).  

Controllers should be thin. Repositories should only talk to the database.  
**Everything that is a business rule or a use case belongs in the Service Layer.**

In the Employee Directory solution, the Service Layer lives in the **Application** project.

## 2. Why It’s Used

- Keeps controllers thin and focused only on HTTP concerns
- Centralizes business rules in one place
- Makes the application easier to unit test (you test the service, not the controller)
- Allows the same business logic to be reused by different entry points (API, future background jobs, etc.)
- Protects the domain from presentation and infrastructure details

Without a Service Layer, business rules end up either in controllers (hard to test) or in repositories (wrong responsibility).

## 3. Where I Used It in Employee Directory

| Component | Location | Responsibility |
|-----------|----------|----------------|
| `IEmployeeService` | Application/Interfaces | Contract for employee use cases |
| `IDepartmentService` | Application/Interfaces | Contract for department use cases |
| `EmployeeService` | Application/Services | All employee business logic |
| `DepartmentService` | Application/Services | All department business logic |

Key business rules currently living in the Service Layer:

- Department must exist before creating/updating an employee
- Email must be unique
- Input trimming (FirstName, LastName, Email, JobTitle, etc.)
- Mapping between entities and DTOs
- Building paged results

## 4. Code Examples from My Project

### Service Interface

```csharp
// EmployeeDirectory.Application/Interfaces/IEmployeeService.cs
public interface IEmployeeService
{
    Task<PagedResult<EmployeeDto>> GetPagedAsync(EmployeeQueryParameters parameters);
    Task<EmployeeDto?> GetByIdAsync(int id);
    Task<EmployeeDto> CreateAsync(CreateEmployeeDto employeeDto);
    Task<bool> UpdateAsync(int id, UpdateEmployeeDto employeeDto);
    Task<bool> DeleteAsync(int id);
}
```

### Service Implementation – Constructor & Dependencies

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
}
```

### Business Rule Example – Create Employee

```csharp
public async Task<EmployeeDto> CreateAsync(CreateEmployeeDto employeeDto)
{
    ArgumentNullException.ThrowIfNull(employeeDto);

    // Business rule: Department must exist
    var department = await _departmentRepository.GetByIdAsync(employeeDto.DepartmentId);
    if (department is null)
    {
        throw new ArgumentException(
            $"Department with ID {employeeDto.DepartmentId} does not exist.");
    }

    // Business rule: Email must be unique
    var emailExists = await _employeeRepository.EmailExistsAsync(employeeDto.Email);
    if (emailExists)
    {
        throw new InvalidOperationException(
            $"An employee with email '{employeeDto.Email}' already exists.");
    }

    var employee = _mapper.Map<Employee>(employeeDto);

    // Business rule: Clean input data
    employee.FirstName = employee.FirstName.Trim();
    employee.LastName = employee.LastName.Trim();
    employee.Email = employee.Email.Trim();
    employee.JobTitle = employee.JobTitle.Trim();

    var createdEmployee = await _employeeRepository.AddAsync(employee);

    return _mapper.Map<EmployeeDto>(createdEmployee);
}
```

### Business Rule Example – Update Employee

```csharp
public async Task<bool> UpdateAsync(int id, UpdateEmployeeDto employeeDto)
{
    ArgumentNullException.ThrowIfNull(employeeDto);

    var existingEmployee = await _employeeRepository.GetByIdAsync(id);
    if (existingEmployee is null)
        return false;

    // Business rule: Department must exist
    var department = await _departmentRepository.GetByIdAsync(employeeDto.DepartmentId);
    if (department is null)
    {
        throw new ArgumentException(
            $"Department with ID {employeeDto.DepartmentId} does not exist.");
    }

    // Business rule: Email must be unique (excluding current employee)
    var emailExists = await _employeeRepository.EmailExistsAsync(employeeDto.Email, id);
    if (emailExists)
    {
        throw new InvalidOperationException(
            $"Another employee with email '{employeeDto.Email}' already exists.");
    }

    _mapper.Map(employeeDto, existingEmployee);

    existingEmployee.FirstName = existingEmployee.FirstName.Trim();
    existingEmployee.LastName = existingEmployee.LastName.Trim();
    existingEmployee.Email = existingEmployee.Email.Trim();
    existingEmployee.JobTitle = existingEmployee.JobTitle.Trim();

    await _employeeRepository.UpdateAsync(existingEmployee);
    return true;
}
```

### Pagination Use Case

```csharp
public async Task<PagedResult<EmployeeDto>> GetPagedAsync(EmployeeQueryParameters parameters)
{
    ArgumentNullException.ThrowIfNull(parameters);

    var sortDescending = parameters.SortDirection
        .Equals("desc", StringComparison.OrdinalIgnoreCase);

    var result = await _employeeRepository.GetPagedAsync(
        parameters.PageNumber,
        parameters.PageSize,
        parameters.Search,
        parameters.DepartmentId,
        parameters.SortBy,
        sortDescending);

    var employeeDtos = _mapper.Map<IReadOnlyCollection<EmployeeDto>>(result.Items);

    return new PagedResult<EmployeeDto>
    {
        Items = employeeDtos,
        PageNumber = parameters.PageNumber,
        PageSize = parameters.PageSize,
        TotalCount = result.TotalCount
    };
}
```

## 5. Diagram

```
┌──────────────────────────────┐
│         Controller           │  ← Only HTTP concerns
│  (EmployeesController)       │
└──────────────┬───────────────┘
               │ calls
               ▼
┌──────────────────────────────┐
│       Service Layer          │  ← Business rules & use cases live here
│  (EmployeeService)           │
│                              │
│  - Validate department       │
│  - Check email uniqueness    │
│  - Trim inputs               │
│  - Map Entity ↔ DTO          │
│  - Orchestrate repositories  │
└──────────────┬───────────────┘
               │ calls
               ▼
┌──────────────────────────────┐
│       Repository Layer       │  ← Only data access
│  (EmployeeRepository)        │
└──────────────────────────────┘
```

## 6. Best Practices

- One service per aggregate or major feature area (`EmployeeService`, `DepartmentService`).
- Services should depend on **repository interfaces**, never on concrete repositories.
- Keep services focused on business logic — do not put HTTP status codes or `ActionResult` inside them.
- Throw meaningful domain/application exceptions (e.g. `ArgumentException`, `InvalidOperationException`) and let middleware translate them into proper HTTP responses.
- Use DTOs at the boundary of the service. Never return domain entities from the service to the controller.
- Prefer constructor injection for all dependencies.

## 7. Common Mistakes

| Mistake | Why it’s bad | Better approach |
|---------|--------------|-----------------|
| Putting business rules in the controller | Controllers become fat and hard to unit test | Move rules into the service |
| Putting business rules in the repository | Repositories become polluted and harder to reuse | Keep repositories focused on data access |
| Returning domain entities from the service | Breaks encapsulation and couples the API to the domain model | Always return DTOs |
| Making the service depend on `DbContext` | Violates Clean Architecture | Depend only on repository interfaces |
| Creating a “God Service” that does everything | Hard to maintain and test | Split by feature / aggregate |

## 8. Interview Corner

**Easy**  
What is the Service Layer and why do we use it?

**Medium**  
Why do we put business validation (email uniqueness, department existence) in the service instead of the controller or the repository?

**Hard**  
Explain the difference in responsibility between a Service and a Repository. Give a concrete example from the Employee Directory project.

**Whiteboard Question**  
Walk through what happens when a client calls `POST /api/employees`. Show which class is responsible for each step (validation, mapping, persistence, response).

**Coding Challenge**  
Add a new business rule: an employee’s `HireDate` cannot be in the future. Implement it in the correct layer and show the updated `CreateAsync` and `UpdateAsync` methods.

## 9. Flashcards

**Q:** Where should business rules live in Clean Architecture?  
**A:** In the Service Layer (Application project).

**Q:** Why shouldn’t a controller contain business logic?  
**A:** Controllers should only handle HTTP concerns. Business logic in controllers makes the code harder to test and reuse.

**Q:** What does the Service Layer depend on?  
**A:** Repository interfaces (and other application services or mappers), never on concrete infrastructure classes.

**Q:** In Employee Directory, who is responsible for checking that an email is unique?  
**A:** `EmployeeService` (it calls `_employeeRepository.EmailExistsAsync`).

## 10. Mini Exercises

1. Open `EmployeeService.CreateAsync` and list every business rule it currently enforces.
2. Move the email uniqueness check into the controller. Notice how the controller becomes harder to unit test.
3. Explain why `EmployeeService` injects both `IEmployeeRepository` *and* `IDepartmentRepository`.
4. Write a unit test outline (Arrange / Act / Assert) for the case where `CreateAsync` is called with a non-existent `DepartmentId`.

## 11. Real World

In professional applications the Service Layer (sometimes called Application Services or Use Case services) is where the real value of the system lives.  

Interviewers often ask:

- “Where do you put business logic?”
- “How do you keep controllers thin?”
- “How would you unit test this feature?”

Being able to open your real `EmployeeService` and walk through the validation and orchestration decisions is one of the strongest ways to demonstrate that you understand professional application design.
