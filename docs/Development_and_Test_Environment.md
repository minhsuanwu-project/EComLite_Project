# Development and Test Environment

## EComLite — CISC 594

| Field | Value |
|---|---|
| Project | EComLite |
| Student | Min Hsuan Wu (Allen Wu) |
| Instructor | Khalid Lateef, Ph.D., PMP |
| Course | CISC 594 |
| Semester | Summer 2026 |
| Repository | https://github.com/minhsuanwu-project/EComLite_Project |
| Software versions covered | v1.0 (`61cd86a`), v2.0 (`c214408`) |
| Document version | 1.0 |
| Last updated | 2026-08-14 |

This document accompanies the [System Testing Report](System-Testing-Report.md). It records
the software used to **develop** EComLite, the software used to **test** it, and the setup
instructions needed to reproduce both environments.

---

# 1. Software Used to Develop the Application

## 1.1 Runtime and framework

| Software | Version | Purpose | Source of fact |
|---|---|---|---|
| .NET SDK | 8.0.200 | Build and run the application | `dotnet --version` on the development machine |
| .NET target framework | `net8.0` | Compilation target | `EComLite.Web/EComLite.Web.csproj` |
| ASP.NET Core | 8.0 | Web framework (Razor Pages) | `Microsoft.NET.Sdk.Web` in the project file |
| C# | 12 (default for `net8.0`) | Implementation language | Implied by the target framework |

## 1.2 Application NuGet packages

| Package | Version | Purpose |
|---|---|---|
| Microsoft.EntityFrameworkCore.SqlServer | 8.0.0 | SQL Server data provider |
| Microsoft.EntityFrameworkCore.Tools | 8.0.0 | Migration tooling |
| Microsoft.AspNetCore.Identity.EntityFrameworkCore | 8.0.2 | Identity persistence |
| Microsoft.AspNetCore.Identity.UI | 8.0.2 | Registration, sign-in and account pages |
| Microsoft.AspNetCore.Diagnostics.EntityFrameworkCore | 8.0.2 | Developer database diagnostics |

## 1.3 Client-side libraries

| Library | Location |
|---|---|
| Bootstrap | `EComLite.Web/wwwroot/lib/bootstrap` |
| jQuery | `EComLite.Web/wwwroot/lib/jquery` |
| jQuery Validation | `EComLite.Web/wwwroot/lib/jquery-validation` |
| jQuery Validation Unobtrusive | `EComLite.Web/wwwroot/lib/jquery-validation-unobtrusive` |

## 1.4 Database

| Software | Version | Notes |
|---|---|---|
| Microsoft SQL Server | 2022 (container image `mcr.microsoft.com/mssql/server:2022-latest`) | Used for containerized development and for system testing |
| Microsoft SQL Server | 2019 Express 15.0.2000.5 | Available on the development machine as an alternative local database |

Schema is created and updated by Entity Framework Core migrations, applied automatically at
startup by `db.Database.Migrate()` in `Program.cs`. Migrations present:

| Migration | Introduces |
|---|---|
| `20251120235641_InitialIdentitySchema` | ASP.NET Core Identity tables |
| `20251121030313_AddECommerceEntities` | `Products`, `Orders`, `OrderItems` |
| `20260730013326_AddIdempotencyKeyAndPersistedCart` | `Order.IdempotencyKey` with a filtered unique index, and the `PersistedCarts` table |

## 1.5 Development tooling

| Software | Version | Purpose |
|---|---|---|
| Visual Studio Code / Visual Studio | Not pinned | Code editing |
| Git | 2.x | Version control |
| GitHub | — | Remote repository, pull requests, releases |
| dotnet-ef | 10.0.10 | Creating EF Core migrations |
| Docker Desktop | 29.3.1 | Containerized build and run |

## 1.6 Operating system

| Environment | Operating system |
|---|---|
| Development machine | Windows 11 Pro (build 10.0.26200) |
| Application container | `mcr.microsoft.com/dotnet/aspnet:8.0` (Linux) |
| Build container | `mcr.microsoft.com/dotnet/sdk:8.0` (Linux) |
| Continuous integration runner | `ubuntu-latest` (GitHub Actions) |

---

# 2. Software Used to Test the Application

## 2.1 Automated test stack

| Software | Version | Purpose |
|---|---|---|
| xUnit | 2.5.3 | Test framework |
| xunit.runner.visualstudio | 2.5.3 | Test discovery and execution |
| Microsoft.NET.Test.Sdk | 17.8.0 | Test host |
| Moq | 4.20.72 | Mocking `IHttpContextAccessor` and other dependencies |
| Microsoft.EntityFrameworkCore.InMemory | 8.0.0 | In-memory database for integration-style tests |
| coverlet.collector | 6.0.0 | Code coverage collector (installed; not yet executed) |

The automated suite contains 55 tests across 8 test classes. It is unit and integration
level only; it contains no system-level tests.

## 2.2 System testing tools

System tests are **manual** and require no test framework. The following were used to
execute and verify them:

| Software | Version | Purpose |
|---|---|---|
| Docker Desktop | 29.3.1 | Build and run the application and database together |
| Docker Compose | bundled with Docker Desktop | Orchestration via `docker-compose.yml` |
| Web browser | Chromium-based | Executing user workflows |
| Browser developer tools | bundled | Capturing and replaying HTTP requests for duplicate-submission and authorization tests |
| `sqlcmd` (in the `ecomlite-db` container, `/opt/mssql-tools18/bin/sqlcmd`) | 18.x | Verifying database state independently of the user interface |

## 2.3 Continuous integration

| Item | Value |
|---|---|
| Workflow file | `.github/workflows/ci.yml` |
| Runner | `ubuntu-latest` |
| Triggers | `push` and `pull_request` |
| Actions | `actions/checkout@v3`, `actions/setup-dotnet@v3` |
| .NET version | `8.0.x` |
| Steps | `dotnet restore`, then `dotnet test` |

---

# 3. Setup Instructions — Application Environment

Two options are supported. Option A is the environment used for system testing and is
recommended, because it is self-contained.

## Option A — Docker Compose (recommended)

**Prerequisites:** Docker Desktop installed and running.

1. Clone the repository:
   ```
   git clone https://github.com/minhsuanwu-project/EComLite_Project.git
   cd EComLite_Project
   ```
2. Check out the version to be tested:
   ```
   git checkout master        # or: git checkout v2.0 / v1.0
   ```
3. Build and start the application together with SQL Server:
   ```
   docker compose up --build
   ```
   Compose starts `ecomlite-db` first, waits for its health check to pass, then starts
   `ecomlite-app`. EF Core migrations are applied automatically at startup.
4. Open the application at **http://localhost:8080**.
5. Shut down, preserving data:
   ```
   docker compose down
   ```
   Shut down and discard the database volume for a clean run:
   ```
   docker compose down -v
   ```

The database is published on `localhost:1433`. Credentials are defined in
`docker-compose.yml` for local development only.

## Option B — Local .NET with a local SQL Server

**Prerequisites:** .NET SDK 8.0.x and a reachable SQL Server instance.

1. Clone the repository and restore packages:
   ```
   dotnet restore
   ```
2. Supply a connection string. `EComLite.Web/appsettings.json` defaults to
   `Server=localhost\SQLEXPRESS;Database=EComLite;Trusted_Connection=True;...`. Override it
   with user-secrets rather than editing the committed file:
   ```
   dotnet user-secrets init --project EComLite.Web
   dotnet user-secrets set "ConnectionStrings:DefaultConnection" "<your connection string>" --project EComLite.Web
   ```
   The account used must be able to create the `EComLite` database, or the database must
   already exist and be accessible to that account.
3. Build and run:
   ```
   dotnet build EComLite.sln
   dotnet run --project EComLite.Web
   ```
4. Open the URL printed in the console output.

## 3.1 Creating an administrator account

The application seeds the `Admin` role at every startup. It creates an admin **user** only
when both values below are supplied through protected configuration. No credential is ever
hardcoded, and none is committed to the repository.

```
dotnet user-secrets set "AdminUser:Email" "<email>" --project EComLite.Web
dotnet user-secrets set "AdminUser:Password" "<password>" --project EComLite.Web
```

For a container, supply them as environment variables `AdminUser__Email` and
`AdminUser__Password`.

If no admin user is configured, the startup log records:
`No AdminUser:Email/Password configured; skipping admin user seeding.`

---

# 4. Setup Instructions — Test Environment

## 4.1 Running the automated suite

```
dotnet test EComLite.Tests/EComLite.Tests.csproj --nologo
```

No database is required. The integration-style tests use the EF Core in-memory provider.
Expected result at v2.0: **55 passed, 0 failed**.

To produce a machine-readable result file:

```
dotnet test EComLite.Tests/EComLite.Tests.csproj --logger "trx;LogFileName=results.trx" --results-directory TestResults
```

To collect code coverage:

```
dotnet test --collect:"XPlat Code Coverage"
```

## 4.2 Preparing the system test environment

System tests need a running deployment, catalog data, and three user accounts.

1. Start the application using **Option A** above.
2. Insert catalog test data. The application has no product administration UI, so products
   are created directly in the database:
   ```
   docker exec ecomlite-db /opt/mssql-tools18/bin/sqlcmd -S localhost -U sa -P "EComLite_Pass123" -C -d EComLite -Q "
   INSERT INTO Products (ProductId, Sku, Name, Description, Price, Currency, StockQty, IsArchived, CreatedAt, UpdatedAt) VALUES
   ('11111111-1111-1111-1111-111111111111','SKU-A','Product A - Wireless Mouse','Test product A',25.00,'USD',50,0,GETUTCDATE(),GETUTCDATE()),
   ('22222222-2222-2222-2222-222222222222','SKU-B','Product B - USB Keyboard','Test product B',45.50,'USD',30,0,GETUTCDATE(),GETUTCDATE()),
   ('33333333-3333-3333-3333-333333333333','SKU-C','Product C - Archived Item','Archived product',9.99,'USD',0,1,GETUTCDATE(),GETUTCDATE());"
   ```
   The archived product is required by SYS-TC-Catalog-01.
3. Register the test accounts through the application's registration page. Each must be
   confirmed using the development confirmation link shown after registration, because
   `SignIn.RequireConfirmedAccount` is enabled.

   | Account | Password | Role |
   |---|---|---|
   | `customer1@ecomlite.local` | `Tester#12345` | none |
   | `customer2@ecomlite.local` | `Tester#12345` | none |
   | `admin@ecomlite.local` | `Admin#12345` | Admin |

4. Grant the Admin role. Either configure `AdminUser:Email` / `AdminUser:Password` before
   startup so the seeder creates the account, or promote an already-registered account:
   ```
   docker exec ecomlite-db /opt/mssql-tools18/bin/sqlcmd -S localhost -U sa -P "EComLite_Pass123" -C -d EComLite -Q "
   INSERT INTO AspNetUserRoles (UserId, RoleId)
   SELECT u.Id, r.Id FROM AspNetUsers u, AspNetRoles r
   WHERE u.Email='admin@ecomlite.local' AND r.Name='Admin';"
   ```

## 4.3 Verifying results independently of the user interface

System test results should be confirmed against the database, not only against the page:

```
docker exec ecomlite-db /opt/mssql-tools18/bin/sqlcmd -S localhost -U sa -P "EComLite_Pass123" -C -d EComLite -Q "
SELECT o.OrderNumber, o.Status, o.TotalAmount, SUM(i.Qty*i.UnitPriceSnapshot) AS SumLines
FROM Orders o JOIN OrderItems i ON i.OrderId=o.OrderId
GROUP BY o.OrderNumber, o.Status, o.TotalAmount;"
```

## 4.4 Resetting between test runs

```
docker compose down -v
docker compose up --build
```

This discards the database volume, so catalog data and accounts must be recreated from
section 4.2. A full reset is recommended before executing the suite against a different
release tag.

---

# 5. Environment Assumptions and Reproducibility Gaps

| Item | Status |
|---|---|
| Browser name and version | **Not pinned.** System tests were executed in a Chromium-based browser; no version is recorded in the repository |
| Product seed data | **Not scripted.** Catalog data must be inserted manually, so runs are not byte-identical |
| Development machine specification | Not recorded. Adequate for functional system testing; would matter for performance testing |
| Local SQL Server permissions | Option B requires an account that can create the database. A least-privilege account cannot start the application, because startup calls `Migrate()` |
| Secrets | No credential is committed. Development credentials in `docker-compose.yml` are for local use only and must not be reused elsewhere |
| Time zone | Order timestamps are stored in UTC and rendered in the viewer's local time |

---

# 6. Related Documents

| Document | Path |
|---|---|
| Product Requirements Document | [Product_Requirements_Document.md](Product_Requirements_Document.md) |
| Software Test Plan and Report | [Software_Test_Plan_and_Report.md](Software_Test_Plan_and_Report.md) |
| System Testing Report | [System-Testing-Report.md](System-Testing-Report.md) |
| Configuration Management Report | [Configuration_Management_Report.md](Configuration_Management_Report.md) |
| System test execution evidence | [test-evidence/2026-08-14-system-test-execution.md](test-evidence/2026-08-14-system-test-execution.md) |
| Automated test execution evidence | [test-evidence/2026-08-02-dotnet-test.md](test-evidence/2026-08-02-dotnet-test.md) |
