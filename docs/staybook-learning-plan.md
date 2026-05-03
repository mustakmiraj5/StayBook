# ASP.NET Core Learning Plan
## Project: StayBook — Hotel & Room Booking System

> **You already know:** NestJS, Prisma, Next.js, REST APIs, JWT auth, Docker, AWS.
> **Goal:** Learn ASP.NET Core + EF Core by building a real project, while staying interview-ready at every phase.
>
> **Estimated total time:** 6–8 weeks at 4+ hours/day
> Each phase ends with a working, runnable feature — never just theory.

---

## What You're Building

**StayBook** — a backend API for a hotel/room booking platform.

**Core features (built phase by phase):**
- Hotels and rooms with availability
- User registration & login (JWT)
- Room search with filters
- Booking creation, cancellation, status tracking
- Admin panel endpoints (manage hotels, rooms, bookings)
- Email notifications on booking events
- File uploads (hotel/room images to S3 or local)
- Background jobs (auto-cancel unpaid bookings)
- Full Swagger documentation

By the end, you'll have a production-quality API that covers every topic interviewers ask about.

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Language | C# 12 |
| Framework | ASP.NET Core 8 Web API |
| ORM | Entity Framework Core 8 |
| Database | MySQL (familiar from GOLFEE) |
| Auth | JWT Bearer tokens |
| Validation | FluentValidation |
| Mapping | AutoMapper |
| Logging | Serilog |
| Docs | Swagger (Swashbuckle) |
| Background Jobs | Hosted Services / Hangfire |
| Testing | xUnit + Moq |
| Container | Docker |

---

## Project Structure (Target Architecture)

```
StayBook/
├── StayBook.sln
├── src/
│   ├── StayBook.Api/               ← ASP.NET Core Web API (entry point)
│   │   ├── Controllers/
│   │   ├── Middleware/
│   │   ├── Filters/
│   │   ├── Program.cs
│   │   └── appsettings.json
│   │
│   ├── StayBook.Application/       ← Business logic (Services, DTOs, Validators)
│   │   ├── Services/
│   │   ├── DTOs/
│   │   ├── Validators/
│   │   ├── Mappings/
│   │   └── Interfaces/
│   │
│   └── StayBook.Infrastructure/    ← Data access (EF Core, Repositories, External services)
│       ├── Data/
│       │   ├── AppDbContext.cs
│       │   └── Migrations/
│       ├── Repositories/
│       └── Services/               ← Email, Storage, etc.
│
└── tests/
    ├── StayBook.UnitTests/
    └── StayBook.IntegrationTests/
```

> You'll start with a single project (simple), then refactor into this layered architecture in Phase 3. This mirrors how real teams work.

---

---

# PHASE 1 — Foundation
## "Get the project running with your first working endpoint"
### ⏱ Estimated time: 4–5 days

---

### What You'll Build
A running ASP.NET Core Web API with:
- Health check endpoint
- Hotels CRUD (no auth yet)
- Database connected via EF Core
- Swagger UI working

---

### Step 1.1 — Set Up the Project

```bash
# Create the solution and project
mkdir StayBook && cd StayBook
dotnet new sln -n StayBook
dotnet new webapi -n StayBook.Api --use-controllers
dotnet sln add ./StayBook.Api/StayBook.Api.csproj

cd StayBook.Api
dotnet run   # Should work out of the box
# Open http://localhost:5000/swagger
```

**Explore the generated files:**
- `Program.cs` — understand the builder/app pattern
- `WeatherForecastController.cs` — read it, then delete it
- `appsettings.json` — understand the structure
- `Properties/launchSettings.json` — change the port to 5000

**Install packages:**
```bash
dotnet add package Microsoft.EntityFrameworkCore
dotnet add package Pomelo.EntityFrameworkCore.MySql   # MySQL provider
dotnet add package Microsoft.EntityFrameworkCore.Tools
dotnet add package Swashbuckle.AspNetCore
```

---

### Step 1.2 — Design the Database Schema

Before writing any code, design the entities on paper (or a tool like dbdiagram.io):

```
Hotel
  - Id, Name, Description, Address, City, Country
  - StarRating (1-5), PhoneNumber, Email
  - CreatedAt, UpdatedAt, IsActive

Room
  - Id, HotelId (FK), RoomNumber, Name, Description
  - Type (Single/Double/Suite/Deluxe)
  - PricePerNight (decimal), MaxGuests
  - IsAvailable, CreatedAt

User
  - Id, FirstName, LastName, Email, PasswordHash
  - Role (Guest/Admin), PhoneNumber
  - CreatedAt, IsActive

Booking
  - Id, UserId (FK), RoomId (FK)
  - CheckInDate, CheckOutDate
  - GuestCount, TotalPrice
  - Status (Pending/Confirmed/Cancelled/Completed)
  - CreatedAt, UpdatedAt, CancelledAt

BookingPayment
  - Id, BookingId (FK), Amount
  - Method (Card/Cash/Online), Status
  - PaidAt
```

---

### Step 1.3 — Create Entities & DbContext

```csharp
// StayBook.Api/Models/Hotel.cs
public class Hotel
{
    public int Id { get; set; }
    public string Name { get; set; } = string.Empty;
    public string Description { get; set; } = string.Empty;
    public string Address { get; set; } = string.Empty;
    public string City { get; set; } = string.Empty;
    public string Country { get; set; } = string.Empty;
    public int StarRating { get; set; }
    public bool IsActive { get; set; } = true;
    public DateTime CreatedAt { get; set; } = DateTime.UtcNow;
    public DateTime UpdatedAt { get; set; } = DateTime.UtcNow;

    public ICollection<Room> Rooms { get; set; } = new List<Room>();
}
```

**What to learn here:**
- Navigation properties and how EF Core uses them
- `ICollection<T>` vs `List<T>` for navigation properties
- Why `= new List<>()` prevents null reference exceptions

---

### Step 1.4 — Configure DbContext

```csharp
// StayBook.Api/Data/AppDbContext.cs
public class AppDbContext : DbContext
{
    public AppDbContext(DbContextOptions<AppDbContext> options) : base(options) { }

    public DbSet<Hotel> Hotels { get; set; }
    public DbSet<Room> Rooms { get; set; }
    public DbSet<User> Users { get; set; }
    public DbSet<Booking> Bookings { get; set; }

    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        // You'll add Fluent API config here
        // For now, let conventions handle it
        base.OnModelCreating(modelBuilder);
    }
}
```

Register in `Program.cs`:
```csharp
builder.Services.AddDbContext<AppDbContext>(options =>
    options.UseMySql(
        builder.Configuration.GetConnectionString("DefaultConnection"),
        ServerVersion.AutoDetect(builder.Configuration.GetConnectionString("DefaultConnection"))
    ));
```

---

### Step 1.5 — First Migration & Hotels CRUD

```bash
dotnet ef migrations add InitialCreate
dotnet ef database update
```

Write your first controller — `HotelsController` with full CRUD.
No DTOs yet, no services — just controller directly calling DbContext.

**Why start messy?** You'll see exactly why layers exist when you refactor in Phase 3.

```csharp
[ApiController]
[Route("api/[controller]")]
public class HotelsController : ControllerBase
{
    private readonly AppDbContext _context;

    public HotelsController(AppDbContext context) { _context = context; }

    [HttpGet]
    public async Task<IActionResult> GetAll()
    {
        var hotels = await _context.Hotels.Where(h => h.IsActive).ToListAsync();
        return Ok(hotels);
    }

    // Add GetById, Create, Update, Delete yourself
}
```

---

### ✅ Phase 1 Checklist
- [ ] Project runs, Swagger opens at `/swagger`
- [ ] MySQL connected, migrations applied
- [ ] Hotels CRUD working (test all 5 endpoints in Swagger)
- [ ] `dotnet watch run` for hot reload during development

---

### 🎯 Phase 1 Interview Topics to Study

**Q: What is Kestrel?**
A: The built-in cross-platform web server in ASP.NET Core. Unlike IIS (Windows-only), Kestrel runs on Linux, macOS, and Windows. In production, it's typically placed behind a reverse proxy (Nginx, Apache) for SSL termination and load balancing.

**Q: What is the difference between `AddDbContext` with Scoped vs Singleton?**
A: `AddDbContext` is Scoped by default — one `DbContext` instance per HTTP request. This is correct because `DbContext` is NOT thread-safe. Never register it as Singleton.

**Q: What does `dotnet ef migrations add` actually generate?**
A: It generates a C# class with `Up()` (apply changes) and `Down()` (revert changes) methods containing the SQL operations as C# EF code. A snapshot file tracks the current model state.

---

---

# PHASE 2 — Auth & Users
## "Secure the API with JWT authentication"
### ⏱ Estimated time: 5–6 days

---

### What You'll Build
- User registration with password hashing
- Login returning JWT access token + refresh token
- Protected endpoints
- Current user context (`/api/auth/me`)
- Role-based access (Guest vs Admin)

---

### Step 2.1 — Password Hashing

```bash
dotnet add package BCrypt.Net-Next
```

```csharp
// Never store plain text passwords
public class PasswordService
{
    public string Hash(string password) => BCrypt.Net.BCrypt.HashPassword(password);
    public bool Verify(string password, string hash) => BCrypt.Net.BCrypt.Verify(password, hash);
}
```

**What to learn here:**
- Why you hash passwords and not encrypt them (one-way vs two-way)
- What a salt is and why BCrypt includes it automatically
- Cost factor — what it means for brute force resistance

---

### Step 2.2 — Registration & Login Endpoints

Build `AuthController` with:

```
POST /api/auth/register   → Create user, return tokens
POST /api/auth/login      → Validate credentials, return tokens
POST /api/auth/refresh    → Exchange refresh token for new access token
POST /api/auth/logout     → Invalidate refresh token
GET  /api/auth/me         → Return current user profile
```

**What to learn here:**
- How to generate JWT tokens (claims, signing key, expiry)
- What claims are and what to put in them (`sub`, `email`, `role`, `jti`)
- Access token vs refresh token — why two tokens?
  - Access token: short-lived (15–60 min), stateless
  - Refresh token: long-lived (7–30 days), stored in DB
- How to store refresh tokens securely (hashed in DB, not plain)

---

### Step 2.3 — Protect Endpoints

```csharp
// Program.cs — add JWT middleware
builder.Services.AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
    .AddJwtBearer(/* options */);

app.UseAuthentication();
app.UseAuthorization();
```

```csharp
// Protect routes
[Authorize]                          // Any logged-in user
[Authorize(Roles = "Admin")]         // Admin only
[AllowAnonymous]                     // Override — public
```

**What to learn here:**
- The difference between `UseAuthentication` and `UseAuthorization` and why order matters
- How JWT validation works (signature, expiry, issuer, audience)
- How to read the current user's ID from claims inside a controller

---

### Step 2.4 — User-Aware Endpoints

Refactor `HotelsController` so only Admins can Create/Update/Delete hotels, but anyone can GET.

Create a `CurrentUserService` that reads from `IHttpContextAccessor`:

```csharp
public interface ICurrentUserService
{
    int UserId { get; }
    string Email { get; }
    bool IsAdmin { get; }
}

public class CurrentUserService : ICurrentUserService
{
    private readonly IHttpContextAccessor _httpContextAccessor;

    public CurrentUserService(IHttpContextAccessor httpContextAccessor)
    {
        _httpContextAccessor = httpContextAccessor;
    }

    public int UserId => int.Parse(
        _httpContextAccessor.HttpContext!.User.FindFirstValue(ClaimTypes.NameIdentifier)!);

    public string Email =>
        _httpContextAccessor.HttpContext!.User.FindFirstValue(ClaimTypes.Email)!;

    public bool IsAdmin =>
        _httpContextAccessor.HttpContext!.User.IsInRole("Admin");
}
```

**What to learn here:**
- What `IHttpContextAccessor` is and why it's needed outside controllers
- Why it must be registered as `AddHttpContextAccessor()` in `Program.cs`

---

### ✅ Phase 2 Checklist
- [ ] Register creates a user with hashed password
- [ ] Login returns access + refresh token
- [ ] Protected endpoints return 401 without token
- [ ] Admin-only endpoints return 403 for non-admin users
- [ ] `/api/auth/me` returns current user's info from token
- [ ] Refresh token flow works end to end

---

### 🎯 Phase 2 Interview Topics to Study

**Q: What is the difference between authentication and authorization?**
**Q: Why use a refresh token instead of a long-lived access token?**
**Q: Where should you store JWT tokens on the client side? (cookies vs localStorage)**
**Q: What is a JWT claim? Name some standard claims.**
**Q: What happens if someone steals a JWT access token? How do you mitigate this?**
**Q: What is `IHttpContextAccessor` and when do you need it?**

---

---

# PHASE 3 — Clean Architecture
## "Refactor into layers — the way real teams build"
### ⏱ Estimated time: 4–5 days

---

### What You'll Build
No new features — but refactor the existing code into a proper layered architecture. This phase is about understanding **why** the layers exist.

---

### Step 3.1 — Create the Solution Structure

```bash
# From StayBook/ root
dotnet new classlib -n StayBook.Application
dotnet new classlib -n StayBook.Infrastructure
dotnet sln add ./StayBook.Application/StayBook.Application.csproj
dotnet sln add ./StayBook.Infrastructure/StayBook.Infrastructure.csproj

# Add references
dotnet add StayBook.Api reference StayBook.Application
dotnet add StayBook.Api reference StayBook.Infrastructure
dotnet add StayBook.Application reference StayBook.Infrastructure  # debatable — see note
dotnet add StayBook.Infrastructure reference StayBook.Application
```

---

### Step 3.2 — Introduce DTOs

Move from returning raw entities to DTOs. This is critical — never expose your DB entities directly through the API.

```csharp
// Application/DTOs/Hotel/HotelResponseDto.cs
public class HotelResponseDto
{
    public int Id { get; set; }
    public string Name { get; set; } = string.Empty;
    public string City { get; set; } = string.Empty;
    public string Country { get; set; } = string.Empty;
    public int StarRating { get; set; }
    public int RoomCount { get; set; }
}

// Application/DTOs/Hotel/CreateHotelDto.cs
public class CreateHotelDto
{
    public string Name { get; set; } = string.Empty;
    public string Description { get; set; } = string.Empty;
    public string Address { get; set; } = string.Empty;
    public string City { get; set; } = string.Empty;
    public string Country { get; set; } = string.Empty;
    public int StarRating { get; set; }
}
```

**What to learn here:**
- Why exposing entities directly is dangerous (over-posting attacks, leaking sensitive fields like `PasswordHash`)
- The difference between Request DTOs (what comes in) and Response DTOs (what goes out)

---

### Step 3.3 — AutoMapper

```bash
dotnet add package AutoMapper
```

```csharp
// Application/Mappings/HotelMappingProfile.cs
public class HotelMappingProfile : Profile
{
    public HotelMappingProfile()
    {
        CreateMap<Hotel, HotelResponseDto>()
            .ForMember(dest => dest.RoomCount, opt => opt.MapFrom(src => src.Rooms.Count));

        CreateMap<CreateHotelDto, Hotel>()
            .ForMember(dest => dest.CreatedAt, opt => opt.MapFrom(_ => DateTime.UtcNow))
            .ForMember(dest => dest.IsActive, opt => opt.MapFrom(_ => true));
    }
}

// Register in Program.cs
builder.Services.AddAutoMapper(typeof(HotelMappingProfile).Assembly);
```

**What to learn here:**
- How AutoMapper works under the hood (reflection + compiled expressions)
- When AutoMapper is good vs when manual mapping is better
- `ForMember()`, `Ignore()`, `MapFrom()` — the three you'll use 90% of the time

---

### Step 3.4 — Service Layer

Move all business logic out of controllers into services.

```csharp
// Application/Interfaces/IHotelService.cs
public interface IHotelService
{
    Task<PagedResult<HotelResponseDto>> GetAllAsync(HotelQueryDto query);
    Task<HotelResponseDto?> GetByIdAsync(int id);
    Task<HotelResponseDto> CreateAsync(CreateHotelDto dto);
    Task<HotelResponseDto?> UpdateAsync(int id, UpdateHotelDto dto);
    Task<bool> DeleteAsync(int id);
}

// Application/Services/HotelService.cs
public class HotelService : IHotelService
{
    private readonly AppDbContext _context;
    private readonly IMapper _mapper;
    private readonly ILogger<HotelService> _logger;

    public HotelService(AppDbContext context, IMapper mapper, ILogger<HotelService> logger)
    {
        _context = context;
        _mapper = mapper;
        _logger = logger;
    }

    public async Task<HotelResponseDto> CreateAsync(CreateHotelDto dto)
    {
        var hotel = _mapper.Map<Hotel>(dto);
        await _context.Hotels.AddAsync(hotel);
        await _context.SaveChangesAsync();

        _logger.LogInformation("Hotel {HotelId} created: {HotelName}", hotel.Id, hotel.Name);
        return _mapper.Map<HotelResponseDto>(hotel);
    }

    // Implement other methods...
}
```

---

### Step 3.5 — Repository Pattern (Optional but Interview-Important)

Wrap EF Core in repositories to abstract data access. Controversial in the EF world — understand both sides.

```csharp
// Application/Interfaces/IRepository.cs
public interface IRepository<T> where T : class
{
    Task<T?> GetByIdAsync(int id);
    Task<IEnumerable<T>> GetAllAsync();
    Task<T> AddAsync(T entity);
    Task UpdateAsync(T entity);
    Task DeleteAsync(T entity);
    Task<int> SaveChangesAsync();
}

// Infrastructure/Repositories/Repository.cs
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
    public async Task<T> AddAsync(T entity) { await _dbSet.AddAsync(entity); return entity; }
    public Task UpdateAsync(T entity) { _dbSet.Update(entity); return Task.CompletedTask; }
    public Task DeleteAsync(T entity) { _dbSet.Remove(entity); return Task.CompletedTask; }
    public async Task<int> SaveChangesAsync() => await _context.SaveChangesAsync();
}
```

**What to learn here:**
- The debate: "EF Core is already a repository — do you need another layer?"
- Unit of Work pattern and how `DbContext` already implements it
- When the Repository pattern genuinely helps (testing, swapping ORMs)

---

### Step 3.6 — FluentValidation

```bash
dotnet add package FluentValidation.AspNetCore
```

```csharp
// Application/Validators/CreateHotelValidator.cs
public class CreateHotelValidator : AbstractValidator<CreateHotelDto>
{
    public CreateHotelValidator()
    {
        RuleFor(x => x.Name)
            .NotEmpty().WithMessage("Hotel name is required.")
            .MaximumLength(200);

        RuleFor(x => x.StarRating)
            .InclusiveBetween(1, 5).WithMessage("Star rating must be between 1 and 5.");

        RuleFor(x => x.City)
            .NotEmpty();

        RuleFor(x => x.Country)
            .NotEmpty()
            .Length(2, 100);
    }
}
```

**What to learn here:**
- FluentValidation vs Data Annotations — pros and cons
- How async validators work (checking DB uniqueness)
- How validation errors are returned as 400 responses automatically

---

### ✅ Phase 3 Checklist
- [ ] Code split into Api / Application / Infrastructure projects
- [ ] All endpoints use DTOs — no raw entities exposed
- [ ] AutoMapper profiles defined and working
- [ ] Service interfaces extracted, controllers only call services
- [ ] FluentValidation on all input DTOs
- [ ] Controllers are thin — 5–10 lines per action max

---

### 🎯 Phase 3 Interview Topics to Study

**Q: Why should you never return EF entities directly from your API?**
**Q: What is AutoMapper and what problem does it solve?**
**Q: What is the Repository pattern? Is it needed with EF Core?**
**Q: What is the difference between a Service Layer and a Repository Layer?**
**Q: What is over-posting and how do DTOs prevent it?**
**Q: What is separation of concerns and why does it matter?**

---

---

# PHASE 4 — Core Business Logic
## "The actual booking system"
### ⏱ Estimated time: 6–7 days

---

### What You'll Build
- Room search with availability checking
- Create a booking
- Booking conflict detection (overlapping dates)
- Cancel a booking
- Admin: view and manage all bookings
- Pagination on all list endpoints

---

### Step 4.1 — Room Search with Availability

This is the most complex query in the project. A room is available if:
1. It belongs to the requested hotel
2. It has enough capacity (`MaxGuests >= guestCount`)
3. It has no **confirmed/pending** bookings overlapping the requested dates

```csharp
// The availability query — core business logic
public async Task<IEnumerable<RoomResponseDto>> SearchAvailableRoomsAsync(RoomSearchDto query)
{
    var rooms = await _context.Rooms
        .Where(r => r.HotelId == query.HotelId)
        .Where(r => r.MaxGuests >= query.GuestCount)
        .Where(r => r.IsAvailable)
        .Where(r => !r.Bookings.Any(b =>
            (b.Status == BookingStatus.Confirmed || b.Status == BookingStatus.Pending) &&
            b.CheckInDate < query.CheckOutDate &&   // Overlap condition
            b.CheckOutDate > query.CheckInDate))    // Overlap condition
        .Include(r => r.Hotel)
        .ToListAsync();

    return _mapper.Map<IEnumerable<RoomResponseDto>>(rooms);
}
```

**What to learn here:**
- Date overlap logic — the standard formula: `A.start < B.end && A.end > B.start`
- How EF Core translates complex LINQ `.Any()` with conditions to SQL EXISTS
- Why checking overlaps in the DB (not app layer) is important for correctness at scale

---

### Step 4.2 — Create Booking with Conflict Detection

```csharp
public async Task<BookingResponseDto> CreateBookingAsync(CreateBookingDto dto, int userId)
{
    // 1. Check room exists
    var room = await _context.Rooms.Include(r => r.Hotel).FirstOrDefaultAsync(r => r.Id == dto.RoomId)
        ?? throw new NotFoundException($"Room {dto.RoomId} not found.");

    // 2. Validate dates
    if (dto.CheckInDate >= dto.CheckOutDate)
        throw new ValidationException("Check-out must be after check-in.");

    if (dto.CheckInDate.Date < DateTime.UtcNow.Date)
        throw new ValidationException("Check-in date cannot be in the past.");

    // 3. Check for conflicts (race condition safe with DB constraint)
    bool hasConflict = await _context.Bookings.AnyAsync(b =>
        b.RoomId == dto.RoomId &&
        (b.Status == BookingStatus.Confirmed || b.Status == BookingStatus.Pending) &&
        b.CheckInDate < dto.CheckOutDate &&
        b.CheckOutDate > dto.CheckInDate);

    if (hasConflict)
        throw new ConflictException("Room is not available for the selected dates.");

    // 4. Calculate price
    int nights = (dto.CheckOutDate - dto.CheckInDate).Days;
    decimal totalPrice = nights * room.PricePerNight;

    // 5. Create booking
    var booking = new Booking
    {
        UserId = userId,
        RoomId = dto.RoomId,
        CheckInDate = dto.CheckInDate,
        CheckOutDate = dto.CheckOutDate,
        GuestCount = dto.GuestCount,
        TotalPrice = totalPrice,
        Status = BookingStatus.Pending
    };

    await _context.Bookings.AddAsync(booking);
    await _context.SaveChangesAsync();

    return _mapper.Map<BookingResponseDto>(booking);
}
```

**What to learn here:**
- Optimistic vs pessimistic concurrency — two users booking the same room simultaneously
- Database-level unique constraints as the final safety net
- Why validating business rules in the service layer is better than in the controller
- The difference between a 400 (validation error) and 409 (conflict)

---

### Step 4.3 — Pagination

Implement pagination on every list endpoint. This is a must-know for interviews.

```csharp
// Application/Common/PagedResult.cs
public class PagedResult<T>
{
    public IEnumerable<T> Items { get; set; } = Enumerable.Empty<T>();
    public int TotalCount { get; set; }
    public int Page { get; set; }
    public int PageSize { get; set; }
    public int TotalPages => (int)Math.Ceiling(TotalCount / (double)PageSize);
    public bool HasNextPage => Page < TotalPages;
    public bool HasPreviousPage => Page > 1;
}

// Extension method for reuse
public static class QueryableExtensions
{
    public static async Task<PagedResult<T>> ToPagedResultAsync<T>(
        this IQueryable<T> query, int page, int pageSize)
    {
        var totalCount = await query.CountAsync();
        var items = await query
            .Skip((page - 1) * pageSize)
            .Take(pageSize)
            .ToListAsync();

        return new PagedResult<T>
        {
            Items = items,
            TotalCount = totalCount,
            Page = page,
            PageSize = pageSize
        };
    }
}

// Usage in service
var result = await _context.Hotels
    .Where(h => h.IsActive)
    .OrderBy(h => h.Name)
    .ProjectTo<HotelResponseDto>(_mapper.ConfigurationProvider)
    .ToPagedResultAsync(query.Page, query.PageSize);
```

**What to learn here:**
- Why `Skip().Take()` works for pagination
- The N+1 problem with `ToList()` then mapping vs `ProjectTo<T>()` (AutoMapper projection directly in SQL)
- Cursor-based vs offset-based pagination and when each is better

---

### Step 4.4 — Booking Cancellation & Status Flow

```
Pending → Confirmed (admin confirms)
Pending → Cancelled (user or admin cancels)
Confirmed → Cancelled (admin cancels)
Confirmed → Completed (auto on checkout date)
```

Implement:
```
POST /api/bookings/{id}/cancel      → User cancels their booking
POST /api/bookings/{id}/confirm     → Admin confirms booking
GET  /api/bookings/my               → User's own bookings
GET  /api/bookings                  → Admin: all bookings with filters
GET  /api/bookings/{id}             → Single booking detail
```

**What to learn here:**
- State machine patterns for status transitions
- Why you should validate "can this status transition happen?" in the service
- Using `[Authorize]` vs `[Authorize(Roles = "Admin")]` on the same controller

---

### ✅ Phase 4 Checklist
- [ ] Room search returns only available rooms for the given dates
- [ ] Double-booking the same room on overlapping dates returns 409
- [ ] Booking price calculated correctly from nights × price
- [ ] User can view and cancel their own bookings
- [ ] Admin can confirm/cancel any booking
- [ ] All list endpoints are paginated with metadata

---

### 🎯 Phase 4 Interview Topics to Study

**Q: How do you prevent double-booking at the database level?**
**Q: What is the difference between 400 Bad Request and 409 Conflict?**
**Q: What is `ProjectTo<T>()` in AutoMapper and how is it different from `Map<T>()`?**
**Q: What is offset pagination? What are its limitations at scale?**
**Q: What is a race condition and how can it affect a booking system?**
**Q: How would you implement optimistic concurrency in EF Core?**

---

---

# PHASE 5 — Middleware, Filters & Error Handling
## "Make the API production-grade"
### ⏱ Estimated time: 3–4 days

---

### What You'll Build
- Global exception handling middleware
- Request/response logging middleware
- Rate limiting
- API versioning
- Consistent error response format across the entire API

---

### Step 5.1 — Global Exception Handling

Replace scattered try/catch blocks with a single exception handling middleware.

```csharp
// Api/Middleware/ExceptionHandlingMiddleware.cs
public class ExceptionHandlingMiddleware
{
    private readonly RequestDelegate _next;
    private readonly ILogger<ExceptionHandlingMiddleware> _logger;

    public ExceptionHandlingMiddleware(RequestDelegate next, ILogger<ExceptionHandlingMiddleware> logger)
    {
        _next = next;
        _logger = logger;
    }

    public async Task InvokeAsync(HttpContext context)
    {
        try { await _next(context); }
        catch (Exception ex) { await HandleAsync(context, ex); }
    }

    private async Task HandleAsync(HttpContext context, Exception exception)
    {
        _logger.LogError(exception, "Unhandled: {Method} {Path}", 
            context.Request.Method, context.Request.Path);

        var (status, message) = exception switch
        {
            NotFoundException e    => (404, e.Message),
            ConflictException e    => (409, e.Message),
            ValidationException e  => (400, e.Message),
            UnauthorizedException  => (401, "Unauthorized."),
            ForbiddenException     => (403, "Access denied."),
            _                      => (500, "An unexpected error occurred.")
        };

        context.Response.StatusCode = status;
        context.Response.ContentType = "application/json";

        await context.Response.WriteAsJsonAsync(new
        {
            status,
            message,
            traceId = context.TraceIdentifier
        });
    }
}
```

Remove ALL try/catch from services and controllers. Let the middleware handle everything.

**What to learn here:**
- Why centralized error handling is better than scattered try/catch
- The difference between exception middleware and exception filters
- When to use exception filters vs middleware for error handling

---

### Step 5.2 — Request Logging Middleware

```csharp
public class RequestLoggingMiddleware
{
    private readonly RequestDelegate _next;
    private readonly ILogger<RequestLoggingMiddleware> _logger;

    public RequestLoggingMiddleware(RequestDelegate next, ILogger<RequestLoggingMiddleware> logger)
    {
        _next = next;
        _logger = logger;
    }

    public async Task InvokeAsync(HttpContext context)
    {
        var sw = Stopwatch.StartNew();
        await _next(context);
        sw.Stop();

        var level = context.Response.StatusCode >= 500 ? LogLevel.Error
                  : context.Response.StatusCode >= 400 ? LogLevel.Warning
                  : LogLevel.Information;

        _logger.Log(level,
            "{Method} {Path} → {StatusCode} in {Elapsed}ms",
            context.Request.Method,
            context.Request.Path,
            context.Response.StatusCode,
            sw.ElapsedMilliseconds);
    }
}
```

---

### Step 5.3 — Rate Limiting (.NET 7+)

```csharp
// Program.cs
builder.Services.AddRateLimiter(options =>
{
    // Global: 100 requests per minute per IP
    options.GlobalLimiter = PartitionedRateLimiter.Create<HttpContext, string>(context =>
        RateLimitPartition.GetFixedWindowLimiter(
            partitionKey: context.Connection.RemoteIpAddress?.ToString() ?? "unknown",
            factory: _ => new FixedWindowRateLimiterOptions
            {
                PermitLimit = 100,
                Window = TimeSpan.FromMinutes(1)
            }));

    // Stricter limit for auth endpoints
    options.AddFixedWindowLimiter("auth", opt =>
    {
        opt.PermitLimit = 5;
        opt.Window = TimeSpan.FromMinutes(1);
    });

    options.RejectionStatusCode = 429;
});

app.UseRateLimiter();

// Apply strict limit to auth controller
[EnableRateLimiting("auth")]
public class AuthController : ControllerBase { }
```

**What to learn here:**
- Fixed window vs sliding window vs token bucket rate limiting algorithms
- Why rate limiting belongs in middleware/infra, not business logic
- How to return proper 429 Too Many Requests responses

---

### Step 5.4 — Serilog Structured Logging

```csharp
// Program.cs
Log.Logger = new LoggerConfiguration()
    .MinimumLevel.Information()
    .MinimumLevel.Override("Microsoft", LogEventLevel.Warning)
    .Enrich.FromLogContext()
    .Enrich.WithMachineName()
    .WriteTo.Console(new JsonFormatter())
    .WriteTo.File(
        path: "logs/staybook-.log",
        rollingInterval: RollingInterval.Day,
        retainedFileCountLimit: 7)
    .CreateLogger();

builder.Host.UseSerilog();
```

**What to learn here:**
- Structured vs plain text logging — why `{UserId}` is better than string interpolation
- Log levels and when to use each
- Log enrichers — what they add to every log entry
- Why `Microsoft.*` logs are set to Warning (too noisy otherwise)

---

### ✅ Phase 5 Checklist
- [ ] Every exception returns consistent JSON error format
- [ ] No try/catch in services or controllers (except intentional ones)
- [ ] Every request logged with method, path, status, and duration
- [ ] Auth endpoints rate limited (max 5 attempts/min)
- [ ] Serilog writing to file with daily rolling

---

### 🎯 Phase 5 Interview Topics to Study

**Q: What is the difference between middleware and filters for error handling?**
**Q: What is structured logging and why is it preferred over string concatenation?**
**Q: What is rate limiting? What are the different algorithms?**
**Q: What is a TraceId and why is it useful in error responses?**
**Q: What is the difference between `LogError` and `LogCritical`?**

---

---

# PHASE 6 — Background Jobs & Events
## "Work that happens outside the request cycle"
### ⏱ Estimated time: 3–4 days

---

### What You'll Build
- Auto-cancel bookings that are Pending for more than 24 hours (background job)
- Send confirmation email on booking creation
- Hosted service that marks completed bookings daily

---

### Step 6.1 — IHostedService / BackgroundService

```csharp
// Auto-cancel expired pending bookings every hour
public class BookingExpiryService : BackgroundService
{
    private readonly IServiceProvider _serviceProvider;
    private readonly ILogger<BookingExpiryService> _logger;

    public BookingExpiryService(IServiceProvider serviceProvider, ILogger<BookingExpiryService> logger)
    {
        _serviceProvider = serviceProvider;
        _logger = logger;
    }

    protected override async Task ExecuteAsync(CancellationToken stoppingToken)
    {
        while (!stoppingToken.IsCancellationRequested)
        {
            await CancelExpiredBookingsAsync();
            await Task.Delay(TimeSpan.FromHours(1), stoppingToken);
        }
    }

    private async Task CancelExpiredBookingsAsync()
    {
        // BackgroundService is Singleton — must create a Scope to use Scoped services (DbContext)
        using var scope = _serviceProvider.CreateScope();
        var context = scope.ServiceProvider.GetRequiredService<AppDbContext>();

        var expiredBookings = await context.Bookings
            .Where(b => b.Status == BookingStatus.Pending &&
                        b.CreatedAt < DateTime.UtcNow.AddHours(-24))
            .ToListAsync();

        foreach (var booking in expiredBookings)
        {
            booking.Status = BookingStatus.Cancelled;
            booking.CancelledAt = DateTime.UtcNow;
        }

        if (expiredBookings.Any())
        {
            await context.SaveChangesAsync();
            _logger.LogInformation("Auto-cancelled {Count} expired bookings", expiredBookings.Count);
        }
    }
}

// Register
builder.Services.AddHostedService<BookingExpiryService>();
```

**What to learn here:**
- Why `BackgroundService` is Singleton and why that forces `CreateScope()` for DbContext
- The difference between `IHostedService` and `BackgroundService`
- `CancellationToken` — how the app signals the background service to stop gracefully

---

### Step 6.2 — Email Notifications

```csharp
// Application/Interfaces/IEmailService.cs
public interface IEmailService
{
    Task SendBookingConfirmationAsync(Booking booking, User user);
    Task SendBookingCancellationAsync(Booking booking, User user);
}

// Send email after booking is created (in BookingService)
public async Task<BookingResponseDto> CreateBookingAsync(CreateBookingDto dto, int userId)
{
    // ... create booking ...

    // Fire-and-forget email (don't make the API wait for email to send)
    _ = _emailService.SendBookingConfirmationAsync(booking, user)
        .ContinueWith(t =>
            _logger.LogError(t.Exception, "Failed to send confirmation email for booking {Id}", booking.Id),
            TaskContinuationOptions.OnlyOnFaulted);

    return _mapper.Map<BookingResponseDto>(booking);
}
```

**What to learn here:**
- Fire-and-forget vs awaited async — trade-offs for non-critical operations
- How to safely handle fire-and-forget without swallowing exceptions
- Retry patterns for transient failures (email server down)

---

### Step 6.3 — Hangfire (Production Job Scheduler)

```bash
dotnet add package Hangfire.AspNetCore
dotnet add package Hangfire.MySqlStorage
```

```csharp
// More powerful than BackgroundService for recurring jobs
builder.Services.AddHangfire(config =>
    config.UseStorage(new MySqlStorage(connectionString)));
builder.Services.AddHangfireServer();

// Program.cs
app.UseHangfireDashboard("/hangfire", new DashboardOptions
{
    Authorization = new[] { new HangfireAdminAuthFilter() }
});

// Schedule recurring job
RecurringJob.AddOrUpdate<BookingExpiryService>(
    "cancel-expired-bookings",
    service => service.CancelExpiredBookingsAsync(),
    Cron.Hourly);
```

**What to learn here:**
- Hangfire vs `BackgroundService` — when to use each
- Fire-and-forget, delayed, recurring job types in Hangfire
- How Hangfire persists jobs in the DB for reliability

---

### ✅ Phase 6 Checklist
- [ ] Pending bookings older than 24h are auto-cancelled hourly
- [ ] Confirmation email is triggered on booking creation
- [ ] Background service starts and stops gracefully with the app
- [ ] (Optional) Hangfire dashboard accessible at `/hangfire`

---

### 🎯 Phase 6 Interview Topics to Study

**Q: What is `BackgroundService` and when would you use it?**
**Q: Why can't you inject a Scoped service into a Singleton directly?**
**Q: What is the difference between fire-and-forget and awaited tasks?**
**Q: What is Hangfire and how is it different from a HostedService?**
**Q: How does ASP.NET Core handle graceful shutdown for background services?**

---

---

# PHASE 7 — Testing
## "Prove your code works — and keep it working"
### ⏱ Estimated time: 4–5 days

---

### What You'll Build
- Unit tests for services (with mocked dependencies)
- Integration tests for the full API (real DB, real HTTP)
- Test for the booking conflict logic specifically

---

### Step 7.1 — Unit Testing with xUnit + Moq

```bash
dotnet new xunit -n StayBook.UnitTests
dotnet add StayBook.UnitTests reference ../StayBook.Application/StayBook.Application.csproj
dotnet add package Moq
dotnet add package FluentAssertions  # Better assertion readability
```

```csharp
public class BookingServiceTests
{
    private readonly Mock<IBookingRepository> _repoMock = new();
    private readonly Mock<IRoomRepository> _roomRepoMock = new();
    private readonly Mock<IMapper> _mapperMock = new();
    private readonly Mock<ILogger<BookingService>> _loggerMock = new();
    private readonly BookingService _sut; // SUT = System Under Test

    public BookingServiceTests()
    {
        _sut = new BookingService(
            _repoMock.Object,
            _roomRepoMock.Object,
            _mapperMock.Object,
            _loggerMock.Object);
    }

    [Fact]
    public async Task CreateBookingAsync_ShouldThrowNotFoundException_WhenRoomDoesNotExist()
    {
        // Arrange
        _roomRepoMock.Setup(r => r.GetByIdAsync(It.IsAny<int>()))
            .ReturnsAsync((Room?)null);

        var dto = new CreateBookingDto { RoomId = 99, CheckInDate = DateTime.Today.AddDays(1), CheckOutDate = DateTime.Today.AddDays(3) };

        // Act
        var act = () => _sut.CreateBookingAsync(dto, userId: 1);

        // Assert
        await act.Should().ThrowAsync<NotFoundException>()
            .WithMessage("*99*");
    }

    [Fact]
    public async Task CreateBookingAsync_ShouldThrowConflictException_WhenDatesOverlap()
    {
        // Arrange
        var room = new Room { Id = 1, PricePerNight = 100m };
        _roomRepoMock.Setup(r => r.GetByIdAsync(1)).ReturnsAsync(room);
        _repoMock.Setup(r => r.HasConflictAsync(1, It.IsAny<DateTime>(), It.IsAny<DateTime>()))
            .ReturnsAsync(true); // Simulate existing booking

        var dto = new CreateBookingDto { RoomId = 1, CheckInDate = DateTime.Today.AddDays(1), CheckOutDate = DateTime.Today.AddDays(3) };

        // Act & Assert
        await _sut.Invoking(s => s.CreateBookingAsync(dto, 1))
            .Should().ThrowAsync<ConflictException>();
    }

    [Theory]
    [InlineData(1, 3, 200)]   // 2 nights × $100
    [InlineData(1, 8, 700)]   // 7 nights × $100
    [InlineData(1, 2, 100)]   // 1 night × $100
    public async Task CreateBookingAsync_ShouldCalculateTotalPriceCorrectly(
        int daysFromNow, int checkoutOffset, decimal expectedTotal)
    {
        // Arrange
        var room = new Room { Id = 1, PricePerNight = 100m };
        _roomRepoMock.Setup(r => r.GetByIdAsync(1)).ReturnsAsync(room);
        _repoMock.Setup(r => r.HasConflictAsync(It.IsAny<int>(), It.IsAny<DateTime>(), It.IsAny<DateTime>()))
            .ReturnsAsync(false);

        var checkIn = DateTime.Today.AddDays(daysFromNow);
        var checkOut = DateTime.Today.AddDays(checkoutOffset);
        var dto = new CreateBookingDto { RoomId = 1, CheckInDate = checkIn, CheckOutDate = checkOut };

        // Act
        var booking = await _sut.CreateBookingAsync(dto, 1);

        // Assert
        booking.TotalPrice.Should().Be(expectedTotal);
    }
}
```

**What to learn here:**
- `[Fact]` vs `[Theory]` + `[InlineData]` — single test vs parameterized tests
- Arrange / Act / Assert pattern — every test follows this
- Mocking with Moq: `Setup`, `Returns`, `Verify`, `It.IsAny<T>()`
- FluentAssertions: why `result.Should().Be(x)` is better than `Assert.Equal(x, result)`

---

### Step 7.2 — Integration Testing

```bash
dotnet new xunit -n StayBook.IntegrationTests
dotnet add package Microsoft.AspNetCore.Mvc.Testing
dotnet add package Testcontainers.MySql   # Spin up real MySQL in Docker for tests
```

```csharp
// Integration tests use a real (test) database
public class BookingsApiTests : IClassFixture<WebApplicationFactory<Program>>
{
    private readonly HttpClient _client;

    public BookingsApiTests(WebApplicationFactory<Program> factory)
    {
        _client = factory.WithWebHostBuilder(builder =>
        {
            builder.ConfigureServices(services =>
            {
                // Replace real DB with test DB
                var descriptor = services.SingleOrDefault(d => d.ServiceType == typeof(DbContextOptions<AppDbContext>));
                if (descriptor != null) services.Remove(descriptor);

                services.AddDbContext<AppDbContext>(options =>
                    options.UseInMemoryDatabase("TestDb")); // Or Testcontainers MySQL
            });
        }).CreateClient();
    }

    [Fact]
    public async Task CreateBooking_ShouldReturn201_WhenRoomIsAvailable()
    {
        // Arrange — login first to get token
        var loginResponse = await _client.PostAsJsonAsync("/api/auth/login", new { email = "test@test.com", password = "Test1234!" });
        var token = (await loginResponse.Content.ReadFromJsonAsync<LoginResponseDto>())!.AccessToken;
        _client.DefaultRequestHeaders.Authorization = new AuthenticationHeaderValue("Bearer", token);

        var dto = new CreateBookingDto { RoomId = 1, CheckInDate = DateTime.Today.AddDays(10), CheckOutDate = DateTime.Today.AddDays(12), GuestCount = 2 };

        // Act
        var response = await _client.PostAsJsonAsync("/api/bookings", dto);

        // Assert
        response.StatusCode.Should().Be(HttpStatusCode.Created);
        var booking = await response.Content.ReadFromJsonAsync<BookingResponseDto>();
        booking!.TotalPrice.Should().BeGreaterThan(0);
    }
}
```

**What to learn here:**
- `WebApplicationFactory<T>` — spins up the real app in memory for tests
- In-memory DB vs Testcontainers (real MySQL in Docker) — trade-offs
- Integration tests test the whole stack; unit tests test isolated logic

---

### ✅ Phase 7 Checklist
- [ ] Unit tests for booking conflict detection
- [ ] Unit tests for price calculation
- [ ] Unit tests for validation edge cases
- [ ] Integration test for the full create-booking flow
- [ ] `dotnet test` runs all tests and passes

---

### 🎯 Phase 7 Interview Topics to Study

**Q: What is the difference between unit tests and integration tests?**
**Q: What is mocking? When should you mock vs use real implementations?**
**Q: What is `[Theory]` with `[InlineData]` in xUnit?**
**Q: What is `WebApplicationFactory<T>` and what does it do?**
**Q: What is AAA (Arrange, Act, Assert)?**
**Q: What is test coverage and is 100% coverage always the goal?**

---

---

# PHASE 8 — Polish & Deployment
## "Ship it"
### ⏱ Estimated time: 3–4 days

---

### What You'll Build
- Swagger with JWT auth support
- API versioning
- Docker containerization
- Health check endpoints
- Environment-based config for production

---

### Step 8.1 — Swagger with JWT

```csharp
builder.Services.AddSwaggerGen(options =>
{
    options.SwaggerDoc("v1", new OpenApiInfo
    {
        Title = "StayBook API",
        Version = "v1",
        Description = "Hotel and Room Booking System"
    });

    // Add JWT auth to Swagger UI
    options.AddSecurityDefinition("Bearer", new OpenApiSecurityScheme
    {
        In = ParameterLocation.Header,
        Description = "Enter: Bearer {your token}",
        Name = "Authorization",
        Type = SecuritySchemeType.ApiKey
    });

    options.AddSecurityRequirement(new OpenApiSecurityRequirement
    {
        {
            new OpenApiSecurityScheme { Reference = new OpenApiReference { Type = ReferenceType.SecurityScheme, Id = "Bearer" }},
            Array.Empty<string>()
        }
    });
});
```

---

### Step 8.2 — Health Checks

```csharp
builder.Services.AddHealthChecks()
    .AddDbContextCheck<AppDbContext>("database")
    .AddUrlGroup(new Uri("https://smtp.myserver.com"), "email-server");

app.MapHealthChecks("/health", new HealthCheckOptions
{
    ResponseWriter = UIResponseWriter.WriteHealthCheckUIResponse
});

app.MapHealthChecks("/health/live", new HealthCheckOptions
{
    Predicate = _ => false   // Liveness: just "is the app running?"
});

app.MapHealthChecks("/health/ready", new HealthCheckOptions
{
    Predicate = check => check.Tags.Contains("ready")  // Readiness: "is app ready to serve traffic?"
});
```

---

### Step 8.3 — Dockerize

```dockerfile
# Dockerfile
FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build
WORKDIR /src

COPY ["src/StayBook.Api/StayBook.Api.csproj", "StayBook.Api/"]
COPY ["src/StayBook.Application/StayBook.Application.csproj", "StayBook.Application/"]
COPY ["src/StayBook.Infrastructure/StayBook.Infrastructure.csproj", "StayBook.Infrastructure/"]
RUN dotnet restore "StayBook.Api/StayBook.Api.csproj"

COPY . .
RUN dotnet publish "src/StayBook.Api/StayBook.Api.csproj" -c Release -o /app/publish

FROM mcr.microsoft.com/dotnet/aspnet:8.0 AS final
WORKDIR /app
COPY --from=build /app/publish .
ENTRYPOINT ["dotnet", "StayBook.Api.dll"]
```

```yaml
# docker-compose.yml
version: '3.8'
services:
  api:
    build: .
    ports:
      - "5000:8080"
    environment:
      - ASPNETCORE_ENVIRONMENT=Production
      - ConnectionStrings__DefaultConnection=Server=db;Database=staybook;User=root;Password=secret;
    depends_on:
      - db

  db:
    image: mysql:8.0
    environment:
      MYSQL_ROOT_PASSWORD: secret
      MYSQL_DATABASE: staybook
    volumes:
      - mysql_data:/var/lib/mysql

volumes:
  mysql_data:
```

---

### ✅ Phase 8 Checklist
- [ ] Swagger UI has Authorize button — can test protected endpoints
- [ ] `/health` returns database connection status
- [ ] `docker-compose up` starts the full app + MySQL
- [ ] Production config uses environment variables, not appsettings secrets

---

### 🎯 Phase 8 Interview Topics to Study

**Q: What is the difference between a liveness check and a readiness check?**
**Q: What is a multi-stage Docker build and why use it?**
**Q: How do you manage secrets in production (not in appsettings.json)?**
**Q: What is API versioning and how do you implement it in ASP.NET Core?**

---

---

## Full Timeline Summary

| Phase | Topic | Days |
|-------|-------|------|
| 1 | Foundation — project setup, EF Core, first CRUD | 4–5 |
| 2 | Authentication — JWT, refresh tokens, roles | 5–6 |
| 3 | Clean Architecture — DTOs, AutoMapper, services, validation | 4–5 |
| 4 | Core Business Logic — booking, availability, pagination | 6–7 |
| 5 | Middleware & Error Handling — global exceptions, logging, rate limiting | 3–4 |
| 6 | Background Jobs — hosted services, email, Hangfire | 3–4 |
| 7 | Testing — unit tests, integration tests | 4–5 |
| 8 | Polish & Deployment — Swagger, health checks, Docker | 3–4 |
| **Total** | | **32–40 days** |

---

## Interview Readiness Tracker

After each phase, you should be able to answer these without hesitation:

### After Phase 1–2
- [ ] Explain the ASP.NET Core request pipeline
- [ ] Explain JWT authentication end to end
- [ ] Explain DI lifetimes with examples
- [ ] Explain what EF Core migrations do

### After Phase 3–4
- [ ] Explain why you use DTOs instead of entities
- [ ] Explain the Repository pattern and its trade-offs
- [ ] Explain the N+1 problem and how to fix it
- [ ] Explain how you handle concurrency in bookings

### After Phase 5–6
- [ ] Explain the difference between middleware and filters
- [ ] Explain how background services work in .NET
- [ ] Explain structured logging and why it matters

### After Phase 7–8
- [ ] Explain the difference between unit and integration tests
- [ ] Explain how you'd deploy this app to production
- [ ] Explain health checks and what they're used for in Kubernetes

---

## API Endpoint Reference (Full Project)

```
Auth
  POST   /api/auth/register
  POST   /api/auth/login
  POST   /api/auth/refresh
  POST   /api/auth/logout
  GET    /api/auth/me

Hotels
  GET    /api/hotels                  (public, paginated)
  GET    /api/hotels/{id}             (public)
  POST   /api/hotels                  (Admin)
  PUT    /api/hotels/{id}             (Admin)
  DELETE /api/hotels/{id}             (Admin)

Rooms
  GET    /api/hotels/{hotelId}/rooms  (public)
  GET    /api/rooms/search            (public, with availability filter)
  POST   /api/hotels/{hotelId}/rooms  (Admin)
  PUT    /api/rooms/{id}              (Admin)

Bookings
  POST   /api/bookings                (Authenticated)
  GET    /api/bookings/my             (Authenticated — own bookings)
  GET    /api/bookings/{id}           (Authenticated — own, or Admin)
  POST   /api/bookings/{id}/cancel    (Authenticated — own, or Admin)
  GET    /api/bookings                (Admin — all bookings)
  POST   /api/bookings/{id}/confirm   (Admin)

System
  GET    /health
  GET    /health/live
  GET    /health/ready
```

---

*Build one phase at a time. Don't skip ahead. The messiness of Phase 1–2 is intentional — you'll appreciate Phase 3 much more having felt the pain of controllers directly accessing DbContext.*
