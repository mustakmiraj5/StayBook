# StayBook API

Hotel and Room Booking System — ASP.NET Core 8 Web API

---

## Prerequisites

| Tool | Version | Install |
|------|---------|---------|
| .NET SDK | 8.0+ | https://dotnet.microsoft.com/download |
| MySQL | 8.0+ | https://dev.mysql.com/downloads/ or via Docker |
| Docker | Latest | https://www.docker.com/products/docker-desktop |
| EF Core CLI | 8.0+ | `dotnet tool install --global dotnet-ef` |

Verify installs:

```bash
dotnet --version        # 8.x.x
dotnet ef --version     # 8.x.x
mysql --version         # 8.x.x (skip if using Docker)
docker --version
```

---

## Project Initialization

```bash
# Create solution and project
mkdir StayBook && cd StayBook
dotnet new sln -n StayBook
dotnet new webapi -n StayBook.Api --use-controllers
dotnet sln add ./StayBook.Api/StayBook.Api.csproj

# Verify it runs
cd StayBook.Api
dotnet run
# Open http://localhost:5000/swagger
```

---

## Install NuGet Packages

Run these from inside `StayBook.Api/`:

```bash
# Database
dotnet add package Microsoft.EntityFrameworkCore
dotnet add package Pomelo.EntityFrameworkCore.MySql
dotnet add package Microsoft.EntityFrameworkCore.Tools

# API Documentation
dotnet add package Swashbuckle.AspNetCore

# Authentication
dotnet add package Microsoft.AspNetCore.Authentication.JwtBearer
dotnet add package BCrypt.Net-Next

# Validation
dotnet add package FluentValidation.AspNetCore

# Mapping
dotnet add package AutoMapper

# Logging
dotnet add package Serilog.AspNetCore
dotnet add package Serilog.Sinks.File

# Background Jobs (Phase 6)
dotnet add package Hangfire.AspNetCore
dotnet add package Hangfire.MySqlStorage

# Testing (in test projects)
dotnet add package xunit
dotnet add package Moq
dotnet add package FluentAssertions
dotnet add package Microsoft.AspNetCore.Mvc.Testing
```

---

## Database Setup

### Option A — Local MySQL

Create the database:

```sql
CREATE DATABASE staybook CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'staybook'@'localhost' IDENTIFIED BY 'your_password';
GRANT ALL PRIVILEGES ON staybook.* TO 'staybook'@'localhost';
FLUSH PRIVILEGES;
```

### Option B — Docker (Recommended)

```bash
docker run --name staybook-mysql \
  -e MYSQL_ROOT_PASSWORD=secret \
  -e MYSQL_DATABASE=staybook \
  -p 3306:3306 \
  -d mysql:8.0
```

---

## Configuration

### `appsettings.json`

```json
{
  "ConnectionStrings": {
    "DefaultConnection": "Server=localhost;Port=3306;Database=staybook;User=staybook;Password=your_password;"
  },
  "Jwt": {
    "Key": "your-super-secret-key-minimum-32-characters",
    "Issuer": "StayBookApi",
    "Audience": "StayBookClient",
    "AccessTokenExpiryMinutes": 60,
    "RefreshTokenExpiryDays": 30
  },
  "Serilog": {
    "MinimumLevel": "Information"
  }
}
```

### `appsettings.Development.json`

```json
{
  "ConnectionStrings": {
    "DefaultConnection": "Server=localhost;Port=3306;Database=staybook_dev;User=root;Password=secret;"
  }
}
```

> Never commit real credentials. Use `dotnet user-secrets` or environment variables for secrets.

Set secrets locally:

```bash
cd StayBook.Api
dotnet user-secrets init
dotnet user-secrets set "Jwt:Key" "your-super-secret-key-minimum-32-characters"
dotnet user-secrets set "ConnectionStrings:DefaultConnection" "Server=localhost;..."
```

---

## Migrations

```bash
# From StayBook.Api/ directory
dotnet ef migrations add InitialCreate
dotnet ef database update

# Later migrations
dotnet ef migrations add AddBookingsTable
dotnet ef database update

# Rollback
dotnet ef database update PreviousMigrationName

# Drop and recreate (dev only)
dotnet ef database drop
dotnet ef database update
```

---

## Running the API

```bash
# Development with hot reload
cd StayBook.Api
dotnet watch run

# Standard run
dotnet run

# Swagger UI
open http://localhost:5000/swagger
```

---

## Project Structure (Layered Architecture)

```
StayBook/
├── StayBook.sln
├── src/
│   ├── StayBook.Api/               ← Entry point (Controllers, Middleware, Program.cs)
│   ├── StayBook.Application/       ← Business logic (Services, DTOs, Validators, Mappings)
│   └── StayBook.Infrastructure/    ← Data access (EF Core, Repositories, External services)
└── tests/
    ├── StayBook.UnitTests/
    └── StayBook.IntegrationTests/
```

Set up multi-project structure (Phase 3):

```bash
# From StayBook/ root
dotnet new classlib -n StayBook.Application
dotnet new classlib -n StayBook.Infrastructure
dotnet sln add ./StayBook.Application/StayBook.Application.csproj
dotnet sln add ./StayBook.Infrastructure/StayBook.Infrastructure.csproj

# Wire up project references
dotnet add StayBook.Api reference StayBook.Application
dotnet add StayBook.Api reference StayBook.Infrastructure
dotnet add StayBook.Infrastructure reference StayBook.Application
```

---

## Docker (Full Stack)

```bash
# Start everything (API + MySQL)
docker-compose up --build

# Run in background
docker-compose up -d

# Stop
docker-compose down

# Stop and remove volumes (wipes DB)
docker-compose down -v
```

`docker-compose.yml` is at the project root. API runs at `http://localhost:5000`.

---

## Testing

```bash
# Run all tests
dotnet test

# Run with output
dotnet test --logger "console;verbosity=detailed"

# Run specific project
dotnet test tests/StayBook.UnitTests/

# Run with coverage
dotnet test --collect:"XPlat Code Coverage"
```

---

## Health Checks

Once implemented (Phase 8):

| Endpoint | Purpose |
|----------|---------|
| `GET /health` | Full status with DB check |
| `GET /health/live` | Is the process alive? |
| `GET /health/ready` | Is the app ready to serve traffic? |

---

## API Endpoints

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
  GET    /api/bookings/my             (Authenticated)
  GET    /api/bookings/{id}           (Authenticated or Admin)
  POST   /api/bookings/{id}/cancel    (Authenticated or Admin)
  GET    /api/bookings                (Admin)
  POST   /api/bookings/{id}/confirm   (Admin)

System
  GET    /health
  GET    /health/live
  GET    /health/ready
```

---

## Hangfire Dashboard

Available at `/hangfire` (Admin only) once background jobs are set up in Phase 6.

---

## Environment Variables (Production)

Override any `appsettings.json` value via environment variables using `__` as separator:

```bash
ConnectionStrings__DefaultConnection="Server=db;Database=staybook;..."
Jwt__Key="production-secret-key"
ASPNETCORE_ENVIRONMENT="Production"
```
