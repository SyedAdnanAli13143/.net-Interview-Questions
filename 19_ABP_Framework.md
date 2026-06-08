# ABP Framework — EF Core & SQL Concepts
## AKSiQ Interview Prep — LinkedIn lead mentioned ABP, so learn the basics

---

## WHAT IS ABP FRAMEWORK?

ABP (ASP.NET Boilerplate → now ABP.io) is an **opinionated application framework** built on top of ASP.NET Core. It provides a complete architecture with built-in modules for common enterprise needs.

**One-liner:** "ABP is a full-stack framework that gives you DDD structure, multi-tenancy, authorization, and 50+ pre-built modules out of the box — so you don't wire everything from scratch."

---

## ONE-LINER DEFINITIONS

| Term | Definition |
|------|-----------|
| **ABP Framework** | Open-source application framework built on ASP.NET Core with DDD architecture |
| **ABP Commercial** | Paid version with extra modules (chat, CMS, payment, file management) |
| **ABP Suite** | Code generator tool that scaffolds CRUD pages, entities, and services |
| **Module System** | ABP's way of packaging features as reusable NuGet packages |
| **Multi-Tenancy** | Built-in support for SaaS apps — one codebase, multiple tenants (separate or shared DB) |
| **Virtual File System** | Lets modules embed and override static files (views, JS, CSS) |
| **Data Seeding** | IDataSeedContributor — structured way to insert default/seed data |
| **Dynamic API** | Auto-generates REST endpoints from your Application Services — no controllers needed |

---

## ABP PROJECT STRUCTURE (DDD Layers)

```
MyApp/
├── src/
│   ├── MyApp.Domain/              → Entities, Aggregates, Domain Services, Repositories (interfaces)
│   ├── MyApp.Domain.Shared/       → Enums, Constants, Shared DTOs between bounded contexts
│   ├── MyApp.Application/         → Application Services (business logic), DTOs, AutoMapper profiles
│   ├── MyApp.Application.Contracts/ → Interfaces for App Services, DTOs (shared with client)
│   ├── MyApp.EntityFrameworkCore/ → DbContext, EF Core config, Repository implementations, Migrations
│   ├── MyApp.HttpApi/             → Controllers (if you need custom ones, otherwise auto-generated)
│   ├── MyApp.HttpApi.Host/        → The running API host (Program.cs, Swagger, modules config)
│   └── MyApp.Web/                 → Razor Pages / Blazor UI (if using ABP UI)
├── test/
│   ├── MyApp.Application.Tests/
│   └── MyApp.Domain.Tests/
```

**Interview tip:** "ABP enforces DDD layers at the project level — Domain can't reference Application, Application can't reference EF Core directly. This prevents architecture violations."

---

## EF CORE IN ABP — KEY CONCEPTS

### 1. DbContext in ABP

```csharp
// MyApp.EntityFrameworkCore/MyAppDbContext.cs
public class MyAppDbContext : AbpDbContext<MyAppDbContext>
{
    public DbSet<Product> Products { get; set; }
    public DbSet<Order> Orders { get; set; }

    public MyAppDbContext(DbContextOptions<MyAppDbContext> options)
        : base(options) { }

    protected override void OnModelCreating(ModelBuilder builder)
    {
        base.OnModelCreating(builder); // MUST call — registers ABP module tables

        builder.ConfigureMyApp(); // Your entity configurations
    }
}
```

**Key difference from plain EF Core:** `AbpDbContext` automatically handles:
- **Soft delete** (`ISoftDelete` → sets `IsDeleted = true` instead of actual delete)
- **Audit fields** (`CreationTime`, `CreatorId`, `LastModificationTime`, etc.)
- **Multi-tenancy filtering** (auto-filters by `TenantId`)
- **Concurrency stamp** (`IHasConcurrencyStamp`)

### 2. Entity Base Classes

```csharp
// Simple entity with int Id
public class Product : Entity<int>
{
    public string Name { get; set; }
    public decimal Price { get; set; }
}

// Full audited entity (CreationTime, CreatorId, LastModTime, DeletionTime, IsDeleted)
public class Order : FullAuditedAggregateRoot<Guid>
{
    public string OrderNumber { get; set; }
    public decimal Total { get; set; }
    public OrderStatus Status { get; set; }

    // Navigation
    public List<OrderLine> Lines { get; set; } = new();
}

// Value Object example
public class Address : ValueObject
{
    public string Street { get; set; }
    public string City { get; set; }

    protected override IEnumerable<object> GetAtomicValues()
    {
        yield return Street;
        yield return City;
    }
}
```

**Entity hierarchy:**
```
Entity<TKey>
  └── AuditedEntity<TKey>           → + CreationTime, CreatorId, LastModTime
       └── FullAuditedEntity<TKey>  → + IsDeleted, DeletionTime, DeleterId

AggregateRoot<TKey>                 → Entity + Domain Events + ConcurrencyStamp
  └── AuditedAggregateRoot<TKey>
       └── FullAuditedAggregateRoot<TKey>
```

### 3. Repository Pattern in ABP

```csharp
// ABP gives you IRepository<T, TKey> for FREE — no need to write basic CRUD repos

// Domain layer — interface (only if you need custom queries)
public interface IOrderRepository : IRepository<Order, Guid>
{
    Task<List<Order>> GetOrdersByCustomerAsync(Guid customerId);
    Task<Order?> GetWithLinesAsync(Guid id);
}

// EF Core layer — implementation
public class OrderRepository : EfCoreRepository<MyAppDbContext, Order, Guid>, IOrderRepository
{
    public OrderRepository(IDbContextProvider<MyAppDbContext> dbContextProvider)
        : base(dbContextProvider) { }

    public async Task<List<Order>> GetOrdersByCustomerAsync(Guid customerId)
    {
        var dbContext = await GetDbContextAsync();
        return await dbContext.Orders
            .Where(o => o.CustomerId == customerId)
            .OrderByDescending(o => o.CreationTime)
            .ToListAsync();
    }

    public async Task<Order?> GetWithLinesAsync(Guid id)
    {
        var dbContext = await GetDbContextAsync();
        return await dbContext.Orders
            .Include(o => o.Lines)
            .FirstOrDefaultAsync(o => o.Id == id);
    }
}
```

**Interview point:** "You don't write repositories for basic CRUD — ABP's `IRepository<T>` already gives you `GetAsync`, `InsertAsync`, `UpdateAsync`, `DeleteAsync`, `GetListAsync`, `GetCountAsync`, and queryable support."

### 4. Application Service (The Business Logic Layer)

```csharp
// Application.Contracts — interface + DTOs
public interface IProductAppService : ICrudAppService<
    ProductDto,         // Output DTO
    Guid,               // Primary key
    PagedAndSortedResultRequestDto,  // For paging/sorting
    CreateUpdateProductDto>          // Input DTO
{ }

// Application — implementation (CRUD is automatic!)
public class ProductAppService :
    CrudAppService<Product, ProductDto, Guid, PagedAndSortedResultRequestDto, CreateUpdateProductDto>,
    IProductAppService
{
    public ProductAppService(IRepository<Product, Guid> repository)
        : base(repository) { }
}
// That's it! You get GET, GET LIST, CREATE, UPDATE, DELETE endpoints auto-generated
```

### 5. Custom Application Service Example

```csharp
public class OrderAppService : ApplicationService, IOrderAppService
{
    private readonly IOrderRepository _orderRepository;
    private readonly IProductRepository _productRepository;

    public OrderAppService(
        IOrderRepository orderRepository,
        IProductRepository productRepository)
    {
        _orderRepository = orderRepository;
        _productRepository = productRepository;
    }

    public async Task<OrderDto> CreateOrderAsync(CreateOrderDto input)
    {
        // Business logic
        var order = new Order
        {
            OrderNumber = $"ORD-{DateTime.Now:yyyyMMddHHmmss}",
            Status = OrderStatus.Pending
        };

        foreach (var line in input.Lines)
        {
            var product = await _productRepository.GetAsync(line.ProductId);
            order.Lines.Add(new OrderLine
            {
                ProductId = product.Id,
                Quantity = line.Quantity,
                UnitPrice = product.Price
            });
        }

        order.Total = order.Lines.Sum(l => l.Quantity * l.UnitPrice);
        await _orderRepository.InsertAsync(order);

        return ObjectMapper.Map<Order, OrderDto>(order); // AutoMapper
    }
}
```

---

## SQL CONCEPTS IN ABP

### 1. Migrations

```bash
# Add migration
dotnet ef migrations add Added_Order_Entity -p src/MyApp.EntityFrameworkCore -s src/MyApp.HttpApi.Host

# Update database
dotnet ef database update -p src/MyApp.EntityFrameworkCore -s src/MyApp.HttpApi.Host
```

### 2. Fluent Configuration (EF Core)

```csharp
// MyAppDbContextModelCreatingExtensions.cs
public static void ConfigureMyApp(this ModelBuilder builder)
{
    builder.Entity<Product>(b =>
    {
        b.ToTable("Products");
        b.HasKey(x => x.Id);
        b.Property(x => x.Name).IsRequired().HasMaxLength(200);
        b.Property(x => x.Price).HasColumnType("decimal(18,2)");
        b.HasIndex(x => x.Name);
    });

    builder.Entity<Order>(b =>
    {
        b.ToTable("Orders");
        b.HasKey(x => x.Id);
        b.Property(x => x.OrderNumber).IsRequired().HasMaxLength(50);
        b.Property(x => x.Total).HasColumnType("decimal(18,2)");
        b.HasMany(x => x.Lines).WithOne().HasForeignKey(x => x.OrderId);

        // Composite index
        b.HasIndex(x => new { x.CustomerId, x.CreationTime });
    });
}
```

### 3. Multi-Tenancy Database Strategies

```
Strategy 1: Single Database (default)
  → All tenants share one DB, filtered by TenantId column
  → ABP auto-adds WHERE TenantId = @current to every query

Strategy 2: Database per Tenant
  → Each tenant gets their own connection string
  → Configured in ABP's tenant management module

Strategy 3: Hybrid
  → Some tenants share, big customers get their own DB
```

```csharp
// Entity with multi-tenancy
public class Product : FullAuditedAggregateRoot<Guid>, IMultiTenant
{
    public Guid? TenantId { get; set; }  // ABP auto-filters this
    public string Name { get; set; }
}
```

### 4. Soft Delete — How ABP Changes SQL

```csharp
// When you call DeleteAsync on a FullAuditedEntity:

// What you write:
await _repository.DeleteAsync(id);

// What ABP actually sends to SQL:
// UPDATE Products SET IsDeleted = 1, DeletionTime = GETUTCDATE(), DeleterId = @userId
// WHERE Id = @id

// When you query:
await _repository.GetListAsync();

// ABP auto-adds:
// SELECT * FROM Products WHERE IsDeleted = 0
// (You never see deleted records unless you explicitly disable the filter)
```

### 5. Disabling Filters

```csharp
// Temporarily disable soft-delete filter to see deleted records
using (_dataFilter.Disable<ISoftDelete>())
{
    var allProducts = await _repository.GetListAsync(); // includes deleted
}

// Temporarily disable multi-tenant filter
using (_dataFilter.Disable<IMultiTenant>())
{
    var allTenantProducts = await _repository.GetListAsync(); // all tenants
}
```

### 6. Raw SQL / Stored Procedures in ABP

```csharp
// When you need raw SQL (complex reports, performance)
public async Task<List<SalesReport>> GetSalesReportAsync()
{
    var dbContext = await GetDbContextAsync();

    return await dbContext.Database
        .SqlQueryRaw<SalesReport>(
            "EXEC sp_GetSalesReport @StartDate, @EndDate",
            new SqlParameter("@StartDate", startDate),
            new SqlParameter("@EndDate", endDate))
        .ToListAsync();
}
```

---

## ABP UNIT OF WORK (UoW)

```csharp
// ABP auto-wraps each Application Service method in a Unit of Work
// So SaveChanges is called automatically at the end

// If you need explicit control:
[UnitOfWork]
public async Task ComplexOperationAsync()
{
    await _orderRepo.InsertAsync(order);
    await _productRepo.UpdateAsync(product);
    // Both save together in one transaction — if either fails, both roll back
}

// Disable auto-save for a method:
[UnitOfWork(isTransactional: false)]
public async Task ReadOnlyOperationAsync() { }
```

---

## INTERVIEW QUESTIONS ABOUT ABP

### Q1: What problem does ABP solve?

> "ABP provides a production-ready DDD architecture out of the box. Without it, you'd manually set up: repository pattern, unit of work, audit logging, soft delete, multi-tenancy, authorization, background jobs, event bus, and module system. ABP gives all of this pre-wired."

### Q2: How does ABP's Dynamic API work?

> "If your Application Service implements `IApplicationService`, ABP auto-generates REST endpoints based on naming conventions. A method `GetListAsync` in `ProductAppService` becomes `GET /api/app/product`. No controller needed."

```
Naming convention:
  GetAsync        → GET    /api/app/{entity}/{id}
  GetListAsync    → GET    /api/app/{entity}
  CreateAsync     → POST   /api/app/{entity}
  UpdateAsync     → PUT    /api/app/{entity}/{id}
  DeleteAsync     → DELETE /api/app/{entity}/{id}
```

### Q3: How is ABP different from Clean Architecture?

| Aspect | ABP | Clean Architecture (manual) |
|--------|-----|---------------------------|
| Structure | Pre-defined DDD layers | You define your own layers |
| Modules | Built-in module system with NuGet | Roll your own |
| Multi-tenancy | Built-in | Build from scratch |
| Audit/Soft-delete | Automatic | Manual implementation |
| Learning curve | Higher (ABP conventions) | Lower (your own patterns) |
| Flexibility | Opinionated | Full freedom |

### Q4: How does ABP handle Authorization?

```csharp
// Define permissions
public class MyAppPermissions
{
    public const string Products = "MyApp.Products";
    public const string Products_Create = "MyApp.Products.Create";
    public const string Products_Edit = "MyApp.Products.Edit";
    public const string Products_Delete = "MyApp.Products.Delete";
}

// Use in Application Service
[Authorize(MyAppPermissions.Products_Create)]
public async Task<ProductDto> CreateAsync(CreateProductDto input)
{
    // Only users with this permission can call this
}
```

### Q5: What EF Core features does ABP use heavily?

1. **Global Query Filters** — for soft delete (`IsDeleted = false`) and multi-tenancy (`TenantId = current`)
2. **Shadow Properties** — audit fields are sometimes shadow properties
3. **Change Tracking** — for auto-detecting modifications and setting audit fields
4. **DbContext Pooling** — for performance
5. **Interceptors** — ABP hooks into SaveChanges for audit logging and domain events

### Q6: When would you NOT use ABP?

> "For small microservices or simple APIs where the overhead isn't justified. ABP shines in enterprise apps with multi-tenancy, complex authorization, and many modules. For a 3-endpoint API, plain ASP.NET Core is better."

---

## CHEAT SHEET

```
ABP Architecture:
  HttpApi.Host → Application Service (auto API) → Domain → EF Core → SQL Server
                      ↑ DTOs + AutoMapper              ↑ Repositories
                      ↑ Authorization                   ↑ Soft Delete filter
                      ↑ Unit of Work (auto)             ↑ Multi-Tenant filter
                      ↑ Validation (FluentValidation)   ↑ Audit fields (auto)

Entity Base Classes:
  Entity → AuditedEntity → FullAuditedEntity
  AggregateRoot → AuditedAggregateRoot → FullAuditedAggregateRoot

Built-in Interfaces:
  ISoftDelete       → IsDeleted
  IMultiTenant      → TenantId
  IHasCreationTime  → CreationTime
  IAuditedObject    → All audit fields
  IHasConcurrencyStamp → optimistic concurrency
```
