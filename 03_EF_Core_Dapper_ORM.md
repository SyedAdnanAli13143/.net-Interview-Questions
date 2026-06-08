# Entity Framework Core & Dapper
## AKSiQ Interview Prep — JD requires: EF Core, ORM, Migrations

---

## ONE-LINER DEFINITIONS

| Term | Definition |
|------|-----------|
| **EF Core** | Full ORM — you write C# LINQ, it generates SQL automatically |
| **Dapper** | Micro ORM — you write raw SQL, it maps results to C# objects (faster) |
| **DbContext** | The main class that manages database connections and entity tracking |
| **Migration** | A version-controlled change to your database schema (like Git for your DB) |
| **Code First** | Write C# classes first → EF creates database tables from them |
| **AsNoTracking** | Tell EF to not track changes — makes read-only queries faster |
| **N+1 Problem** | Accidentally running 100 queries instead of 1 because related data loads one-by-one |
| **Repository Pattern** | Hides database logic behind an interface — controller never talks to DB directly |
| **Unit of Work** | Groups multiple DB operations into one transaction — all succeed or all fail |

---

## Q1: What is Entity Framework Core?

**EF Core = You write C#, it writes SQL. Maps your classes to database tables automatically.**

```
C# Class (Order)  ←→  Database Table (Orders)
C# Property (Id)  ←→  Column (Id)
LINQ Query         →   SQL Query (auto-generated)
```

---

## Q2: Code First vs Database First

| Approach | How It Works | Use When |
|----------|-------------|----------|
| **Code First** | Write C# classes → EF creates tables | New project, you control schema |
| **Database First** | DB exists → EF generates C# classes | Legacy database, DBA controls schema |

**AKSiQ uses:** Likely Code First (SaaS product, they control schema).

---

## Q3: DbContext — The Heart of EF Core

```csharp
public class AppDbContext : DbContext
{
    public AppDbContext(DbContextOptions<AppDbContext> options) : base(options) { }

    public DbSet<Order> Orders { get; set; }
    public DbSet<Customer> Customers { get; set; }
    public DbSet<Product> Products { get; set; }

    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        // Fluent API configuration
        modelBuilder.Entity<Order>(entity =>
        {
            entity.HasKey(e => e.Id);
            entity.Property(e => e.Total).HasPrecision(18, 2);
            entity.HasIndex(e => e.OrderNumber).IsUnique();

            // Relationships
            entity.HasOne(e => e.Customer)
                  .WithMany(c => c.Orders)
                  .HasForeignKey(e => e.CustomerId)
                  .OnDelete(DeleteBehavior.Restrict);
        });

        // Apply all configs from separate files
        modelBuilder.ApplyConfigurationsFromAssembly(typeof(AppDbContext).Assembly);
    }
}

// Register in Program.cs
builder.Services.AddDbContext<AppDbContext>(options =>
    options.UseSqlServer(builder.Configuration.GetConnectionString("DefaultConnection")));
```

---

## Q4: Entity Configuration (Separate Files — Clean)

```csharp
public class OrderConfiguration : IEntityTypeConfiguration<Order>
{
    public void Configure(EntityTypeBuilder<Order> builder)
    {
        builder.ToTable("Orders");
        builder.HasKey(x => x.Id);

        builder.Property(x => x.OrderNumber)
            .IsRequired()
            .HasMaxLength(50);

        builder.Property(x => x.Total)
            .HasPrecision(18, 2);

        builder.HasIndex(x => x.OrderNumber).IsUnique();
        builder.HasIndex(x => x.CreatedDate); // For queries filtering by date

        // Relationship
        builder.HasMany(x => x.Items)
            .WithOne(x => x.Order)
            .HasForeignKey(x => x.OrderId);
    }
}
```

---

## Q5: Migrations — What and How?

**What:** Track database schema changes in code — like Git for your database.

```bash
# Create a migration after changing your entities
dotnet ef migrations add AddOrderTable

# Apply migration to database
dotnet ef database update

# Generate SQL script (for production — never run ef update in prod!)
dotnet ef migrations script --idempotent -o migration.sql

# Rollback to a specific migration
dotnet ef database update PreviousMigrationName
```

### Migration File Example

```csharp
public partial class AddOrderTable : Migration
{
    protected override void Up(MigrationBuilder migrationBuilder)
    {
        migrationBuilder.CreateTable(
            name: "Orders",
            columns: table => new
            {
                Id = table.Column<int>(nullable: false)
                    .Annotation("SqlServer:Identity", "1, 1"),
                OrderNumber = table.Column<string>(maxLength: 50, nullable: false),
                Total = table.Column<decimal>(precision: 18, scale: 2),
                CreatedDate = table.Column<DateTime>(nullable: false)
            },
            constraints: table =>
            {
                table.PrimaryKey("PK_Orders", x => x.Id);
            });

        migrationBuilder.CreateIndex("IX_Orders_OrderNumber", "Orders", "OrderNumber", unique: true);
    }

    protected override void Down(MigrationBuilder migrationBuilder)
    {
        migrationBuilder.DropTable("Orders"); // Rollback
    }
}
```

**Your answer:** "I always generate SQL scripts for production deployments — never run `ef database update` directly in production. The script is reviewed by the team, then applied through the CI/CD pipeline."

---

## Q6: Querying with EF Core

```csharp
// Basic queries
var orders = await _context.Orders
    .Where(o => o.Status == "Active")
    .OrderByDescending(o => o.CreatedDate)
    .Take(10)
    .ToListAsync();

// Include related data (JOIN)
var order = await _context.Orders
    .Include(o => o.Customer)                    // Load customer
    .Include(o => o.Items)                       // Load order items
        .ThenInclude(i => i.Product)             // Load product for each item
    .FirstOrDefaultAsync(o => o.Id == orderId);

// Projection — only load what you need (better performance)
var orderSummaries = await _context.Orders
    .Where(o => o.Status == "Active")
    .Select(o => new OrderSummaryDto
    {
        Id = o.Id,
        OrderNumber = o.OrderNumber,
        Total = o.Total,
        CustomerName = o.Customer.Name  // EF auto-joins
    })
    .ToListAsync();

// AsNoTracking — read-only queries (faster)
var products = await _context.Products
    .AsNoTracking()
    .Where(p => p.IsActive)
    .ToListAsync();

// Pagination
var pagedOrders = await _context.Orders
    .OrderBy(o => o.Id)
    .Skip((page - 1) * pageSize)
    .Take(pageSize)
    .ToListAsync();
```

---

## Q7: EF Core Performance Tips

| Tip | Why |
|-----|-----|
| Use `AsNoTracking()` for read-only | EF doesn't track changes = less memory |
| Use `Select()` projection | Load only needed columns, not entire entity |
| Avoid N+1 queries | Use `Include()` or `Select()` to load related data in one query |
| Use `AsSplitQuery()` for complex includes | Prevents Cartesian explosion with multiple includes |
| Use compiled queries for hot paths | Pre-compiles LINQ to SQL |
| Batch operations | EF Core 7+ batches SaveChanges automatically |

### N+1 Problem — Most Common Performance Bug

```csharp
// BAD — N+1 Problem: 1 query for orders + N queries for each customer
var orders = await _context.Orders.ToListAsync();
foreach (var order in orders)
{
    Console.WriteLine(order.Customer.Name); // Each access = separate SQL query!
}

// GOOD — Eager loading: 1 query with JOIN
var orders = await _context.Orders
    .Include(o => o.Customer)
    .ToListAsync();

// BEST — Projection: Only load what you need
var orders = await _context.Orders
    .Select(o => new { o.Id, CustomerName = o.Customer.Name })
    .ToListAsync();
```

---

## Q8: What is Dapper? When to use it over EF Core?

**What:** Micro ORM — you write raw SQL, Dapper maps results to C# objects. Fast and simple.

```csharp
using Dapper;

public class OrderRepository
{
    private readonly IDbConnection _connection;

    public OrderRepository(IDbConnection connection) => _connection = connection;

    // Simple query
    public async Task<Order> GetByIdAsync(int id)
    {
        var sql = "SELECT * FROM Orders WHERE Id = @Id";
        return await _connection.QueryFirstOrDefaultAsync<Order>(sql, new { Id = id });
    }

    // Query with JOIN
    public async Task<IEnumerable<OrderDto>> GetOrdersWithCustomerAsync()
    {
        var sql = @"
            SELECT o.Id, o.OrderNumber, o.Total, c.Name as CustomerName
            FROM Orders o
            INNER JOIN Customers c ON o.CustomerId = c.Id
            WHERE o.Status = @Status
            ORDER BY o.CreatedDate DESC";

        return await _connection.QueryAsync<OrderDto>(sql, new { Status = "Active" });
    }

    // Insert
    public async Task<int> CreateAsync(Order order)
    {
        var sql = @"
            INSERT INTO Orders (OrderNumber, CustomerId, Total, CreatedDate)
            VALUES (@OrderNumber, @CustomerId, @Total, @CreatedDate);
            SELECT CAST(SCOPE_IDENTITY() as int)";

        return await _connection.QuerySingleAsync<int>(sql, order);
    }

    // Stored procedure
    public async Task<IEnumerable<SalesReport>> GetSalesReportAsync(DateTime from, DateTime to)
    {
        return await _connection.QueryAsync<SalesReport>(
            "sp_GetSalesReport",
            new { FromDate = from, ToDate = to },
            commandType: CommandType.StoredProcedure);
    }
}
```

### EF Core vs Dapper Decision

| Scenario | Use |
|----------|-----|
| Standard CRUD operations | EF Core |
| Complex reporting queries with many JOINs | Dapper |
| Performance-critical queries | Dapper |
| Rapid development, schema changes | EF Core |
| Stored procedures | Dapper |
| Need change tracking, lazy loading | EF Core |

**Your answer:** "I use both. EF Core for standard CRUD and domain operations where change tracking helps. Dapper for complex reports, dashboards, and queries where I need full SQL control and maximum performance."

---

## Q9: Repository Pattern with EF Core

```csharp
// Generic repository interface
public interface IRepository<T> where T : class
{
    Task<T?> GetByIdAsync(int id);
    Task<IEnumerable<T>> GetAllAsync();
    Task<T> AddAsync(T entity);
    Task UpdateAsync(T entity);
    Task DeleteAsync(int id);
}

// Implementation
public class Repository<T> : IRepository<T> where T : class
{
    protected readonly AppDbContext _context;
    protected readonly DbSet<T> _dbSet;

    public Repository(AppDbContext context)
    {
        _context = context;
        _dbSet = context.Set<T>();
    }

    public async Task<T?> GetByIdAsync(int id) => await _dbSet.FindAsync(id);

    public async Task<IEnumerable<T>> GetAllAsync() => await _dbSet.ToListAsync();

    public async Task<T> AddAsync(T entity)
    {
        await _dbSet.AddAsync(entity);
        await _context.SaveChangesAsync();
        return entity;
    }

    public async Task UpdateAsync(T entity)
    {
        _dbSet.Update(entity);
        await _context.SaveChangesAsync();
    }

    public async Task DeleteAsync(int id)
    {
        var entity = await _dbSet.FindAsync(id);
        if (entity != null)
        {
            _dbSet.Remove(entity);
            await _context.SaveChangesAsync();
        }
    }
}
```

---

## Q10: Unit of Work Pattern

**What:** Groups multiple repository operations into a single transaction — all succeed or all fail.

```csharp
public interface IUnitOfWork : IDisposable
{
    IOrderRepository Orders { get; }
    ICustomerRepository Customers { get; }
    Task<int> SaveChangesAsync();
}

public class UnitOfWork : IUnitOfWork
{
    private readonly AppDbContext _context;

    public UnitOfWork(AppDbContext context)
    {
        _context = context;
        Orders = new OrderRepository(context);
        Customers = new CustomerRepository(context);
    }

    public IOrderRepository Orders { get; }
    public ICustomerRepository Customers { get; }

    public async Task<int> SaveChangesAsync() => await _context.SaveChangesAsync();

    public void Dispose() => _context.Dispose();
}

// Usage
public class OrderService
{
    private readonly IUnitOfWork _uow;

    public async Task CreateOrderAsync(CreateOrderRequest request)
    {
        var customer = await _uow.Customers.GetByIdAsync(request.CustomerId);
        var order = new Order { Customer = customer, Total = request.Total };

        await _uow.Orders.AddAsync(order);
        customer.TotalOrders++;

        await _uow.SaveChangesAsync(); // Both changes saved in one transaction
    }
}
```

---

## QUICK REVISION

| Concept | Remember |
|---------|---------|
| EF Core | Full ORM, LINQ→SQL, change tracking, migrations |
| Dapper | Micro ORM, raw SQL, faster, more control |
| Migrations | Like Git for DB schema. Never run `ef update` in production — use scripts |
| AsNoTracking | Always use for read-only queries |
| N+1 Problem | Use Include() or Select() projection — never access navigation properties in a loop |
| Repository + UoW | Abstract data access, group operations into transactions |
