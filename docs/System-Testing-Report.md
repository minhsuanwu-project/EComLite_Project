# System Testing Report

## EComLite

| Field | Value |
|---|---|
| Project / Product Name | EComLite (lightweight e-commerce web application) |
| Document Title | System Testing Report |
| Course | CISC 594 |
| Student | Min Hsuan Wu (Allen Wu) |
| Instructor | Khalid Lateef, Ph.D., PMP |
| Semester | Summer 2026 |
| Software Version(s) Tested | v1.0 (`61cd86a`), v2.0 (`c214408`) |
| Report Version | 1.2 |
| Report Date | 2026-08-14 |
| Repository Name | EComLite_Project |
| Repository URL | https://github.com/minhsuanwu-project/EComLite_Project |

> **Evidence notice.** This report is evidence-first. The fourteen system test procedures in
> Section 9 were designed from repository analysis and then **executed manually against a
> running deployment of v2.0** on 2026-08-14. Every reported result is an observation, not a
> prediction. Raw execution evidence, including database queries and error output, is
> recorded in
> [docs/test-evidence/2026-08-14-system-test-execution.md](test-evidence/2026-08-14-system-test-execution.md).
>
> Two individual steps were not executed and are labelled `NOT EXECUTED` in place rather
> than being reported as passed.

---

## Document Change History

| Report Version | Date | Author | Software Version / Baseline | Description of Change |
|---|---|---|---|---|
| 1.2 | 2026-08-14 | Min Hsuan Wu | v2.0 (`c214408`) | **Executed all fourteen system test procedures manually against a running deployment** and replaced every generated placeholder with observed results. Outcome: 11 PASS, 2 PARTIAL, 1 FAIL. Recorded confirmed defect D-02 (the cart cannot be emptied because `OnPostClear` and `OnPostRemove` do not clear the persisted cart). Updated the requirements baseline, traceability matrix, Q1/Q2/Q3 analysis, version results, defect register, gap register, coverage and engineering assessment to reflect execution. Added discovery RD-05 and decisions SD-08 and SD-09. Revised the release recommendation from Ready with Known Limitations to **Not Ready for Release**. |
| 1.0 | 2026-08-13 | GitHub Copilot (generated) | v2.0 (`c214408`) | Initial System Testing Report derived from repository inspection. |
| 1.1 | 2026-08-13 | Min Hsuan Wu | v2.0 (`c214408`) | Student engineering review of v1.0. Corrected RD-01, which incorrectly stated that the admin UI may not invoke `ChangeStatusAsync`; the call exists at `Pages/Admin/Orders.cshtml.cs:61`. Reclassified FR-4.2.2 and FR-4.2.3 from NOT VERIFIED to NOT IMPLEMENTED after confirming no total-consistency check exists in `CheckoutService`. Added the five system test procedures that were referenced in the traceability matrix but never defined (SYS-TC-Auth-01, SYS-TC-Auth-02, SYS-TC-Catalog-01, SYS-TC-Cart-01, SYS-TC-Orders-01). Reformatted all test procedures into rendering-correct tables with per-step expected and actual result columns. Completed the title page and section numbering. |

---

## Table of Contents

- [1. Executive Summary](#1-executive-summary)
- [2. Introduction](#2-introduction)
- [3. Test Environment and Reproducibility](#3-test-environment-and-reproducibility)
- [4. Software Versions and Test Baselines](#4-software-versions-and-test-baselines)
- [5. Requirements Baseline](#5-requirements-baseline)
- [6. System Test Strategy and Methodology](#6-system-test-strategy-and-methodology)
- [7. Requirements-to-System-Test Traceability](#7-requirements-to-system-test-traceability)
- [8. Q1 / Q2 / Q3 Verification Analysis](#8-q1--q2--q3-verification-analysis)
- [9. System Test Procedures and Results](#9-system-test-procedures-and-results)
- [10. Version-by-Version System Testing](#10-version-by-version-system-testing)
- [11. Defects and Unexpected Behavior](#11-defects-and-unexpected-behavior)
- [12. Testing Gap Register](#12-testing-gap-register)
- [13. Requirements Discovered During Testing](#13-requirements-discovered-during-testing)
- [14. Coverage Assessment](#14-coverage-assessment)
- [15. Engineering Assessment and Release Confidence](#15-engineering-assessment-and-release-confidence)
- [16. Student Engineering Decisions Required](#16-student-engineering-decisions-required)
- [17. Conclusions and Recommended Next Actions](#17-conclusions-and-recommended-next-actions)
- [Appendices](#appendices)

---

# 1. Executive Summary

**System tested.** EComLite, an ASP.NET Core 8 Razor Pages storefront with Entity Framework
Core and SQL Server, covering user authentication, product catalog, shopping cart,
transactional checkout, order history, and (in v2.0) an admin order management dashboard
with an order status lifecycle.

**Software versions.** Two releases are identifiable from Git tags and published GitHub
Releases: `v1.0` (`61cd86a`) and `v2.0` (`c214408`).

**Testing approach.** This activity is a system-level verification audit. The repository was
inspected for system-level test evidence, requirements were traced from the approved PRD
baseline, and system test procedures were designed where system tests are absent.

**Testing performed.** Fourteen system test procedures were designed and **executed manually
against a running deployment** of v2.0, built and started from the committed
`docker-compose.yml` and served at `http://localhost:8080`. Three user accounts and three
products (including one archived) were created as test data. Results were verified both
through the browser and by querying the SQL Server database directly. Full raw evidence is
recorded in
`docs/test-evidence/2026-08-14-system-test-execution.md`.

**Overall result: 11 PASS, 2 PARTIAL, 1 FAIL.** Two individual steps within otherwise
passing procedures were not executed and are marked as such.

**Principal finding — a confirmed defect.** SYS-TC-Cart-01 **failed**. A customer cannot
empty their cart. `OnPostClear` and `OnPostRemove` clear only the session cart; they never
clear the user's `PersistedCarts` row, so the subsequent redirect restores the items from
the database. Removing the last remaining item fails the same way. This defect (D-02) is
invisible to the automated suite: `CartServiceTests` passes for both `Clear()` and
`Remove()` because it exercises `CartService` in isolation. The defect only appears through
the interaction between the page's restore logic and the session-only clear — which is
precisely what system testing exists to find.

**Highest risks verified.** The two joint-highest risks in the project both passed at system
level. Two concurrent checkout submissions produced exactly one order (R1 / UE-4.1-02), and
a cart survived destruction of the session store and was restored from the database
(R2 / UE-4.1-03). Cross-user order access returned 404, a signed-in non-admin was refused
the admin dashboard, and an invalid status transition was rejected with the stored status
left unchanged.

**Requirements coverage.** Of 31 functional requirements, 22 now have system-level
verification evidence and are classified VERIFIED, 2 are NOT VERIFIED at system level
(FR-3.1.3, FR-6.2.2), 5 are PARTIALLY VERIFIED, and 2 (FR-4.2.2, FR-4.2.3) remain
NOT IMPLEMENTED as specified.

**Q1/Q2/Q3 coverage.** Q1 desired behavior is now well evidenced end to end. Q2 preventative
behavior is strong: idempotency, archived-product hiding, user scoping, role gating and the
zero-item guard were all confirmed in a deployed system. Q3 responsive behavior remains the
weakest class — cart clearing fails, total-mismatch rejection does not exist as specified,
and database-unavailable handling crashes the process rather than reporting cleanly.

**Requirements discoveries.** Four discoveries are recorded in Section 13. The most
significant is RD-03: FR-4.2.2 and FR-4.2.3 specify detect-mismatch-and-roll-back, but the
implementation instead computes the total server-side and ignores client input entirely. The
data outcome is correct — a manipulated request produced an order with the correct total —
but the specified mechanism does not exist and cannot be exercised. This is a requirement /
implementation divergence requiring an engineering decision, not a data-integrity failure.

**Release confidence: Not Ready for Release.** The confirmed cart defect affects a core
customer workflow and has no workaround for the user. Once D-02 is fixed and SYS-TC-Cart-01
re-executed, the evidence base would support **Ready with Known Limitations**.

---

# 2. Introduction

## 2.1 Purpose

This report documents a system-level verification audit of the EComLite repository. It
establishes what the repository proves, what can be inferred, what is planned, and what has
actually been executed, and it defines system test procedures that a human tester can carry
out manually.

## 2.2 Scope

**Included:** system-level behavior of the deployed web application — browser-driven user
workflows, HTTP-level authorization, session behavior, database persistence observed through
the application, and containerized deployment. Releases v1.0 and v2.0 are analyzed
separately.

**Excluded:** unit and integration testing as a verification claim. The existing 55
automated tests are cited as supporting evidence only and are never counted as system tests.
Performance and load testing are out of scope for this report.

## 2.3 System Under Test

| Aspect | Detail |
|---|---|
| Product | EComLite |
| Intended users | Registered customers (browse, cart, checkout, order history); administrators (order management, v2.0) |
| Major capabilities | Manage user accounts, manage product catalog, manage shopping cart, manage checkout, manage order history, manage application deployment, and (v2.0) admin order management with a status lifecycle |
| Major components | `EComLite.Web` (Razor Pages); services `CartService`, `CheckoutService`, `PersistentCartService`, `OrderStatusService`; `ApplicationDbContext` and EF Core migrations |
| Persistent storage | SQL Server; tables include `Orders`, `OrderItems`, `Products`, `PersistedCarts`, and ASP.NET Core Identity tables |
| Major interfaces | Browser over HTTP; database connection to SQL Server; Docker container networking |
| External services | Docker Hub base images; GitHub Actions |
| Deployment | Docker and Docker Compose; local development with .NET 8 and SQL Server |

## 2.4 Testing Objectives

System testing is intended to establish that:

1. complete user-visible workflows succeed end to end in a running deployment;
2. prohibited actions are actually prevented at the HTTP and UI level, not only in services;
3. the system responds safely to adverse conditions (duplicate submission, session expiry, database unavailability);
4. behavior specific to each release is verified against that release;
5. the deployment itself is reproducible.

## 2.5 Repository Evidence Reviewed

| Artifact | Path |
|---|---|
| Product Requirements Document (v0.4) | `docs/Product_Requirements_Document.md` |
| Software Test Plan and Report (v0.3) | `docs/Software_Test_Plan_and_Report.md` |
| Configuration Management Report (v1.2) | `docs/Configuration_Management_Report.md` |
| Risk Management Report (R1–R6) | `docs/CISC594_Risk_Management_Report_Draft_EComLite.xlsx` |
| Test execution evidence | `docs/test-evidence/2026-07-30-dotnet-test.md`, `docs/test-evidence/2026-08-02-dotnet-test.md` |
| CI workflow | `.github/workflows/ci.yml` |
| Automated tests | `EComLite.Tests/` (8 test classes, 55 tests) |
| Application source | `EComLite.Web/` (Pages, Services, Models, Data, Migrations) |
| Deployment configuration | `Dockerfile`, `docker-compose.yml` |
| Version control evidence | Git tags `v1.0`, `v2.0`; pull requests #1–#8; branch history |

---

# 3. Test Environment and Reproducibility

## 3.1 Documented environment

| Item | Version | Source of fact |
|---|---|---|
| .NET SDK | 8.0.200 | `dotnet --version`, recorded in `docs/test-evidence/2026-08-02-dotnet-test.md` |
| ASP.NET Core | 8.0 | `EComLite.Web/EComLite.Web.csproj` |
| Entity Framework Core | 8.0.x | `EComLite.Web/EComLite.Web.csproj` |
| SQL Server | container image per `docker-compose.yml` | `docker-compose.yml` |
| xUnit | 2.5.3 | `EComLite.Tests/EComLite.Tests.csproj` |
| Moq | 4.20.72 | `EComLite.Tests/EComLite.Tests.csproj` |
| EF Core InMemory | 8.0.0 | `EComLite.Tests/EComLite.Tests.csproj` |
| coverlet.collector | 6.0.0 (installed, not executed) | `EComLite.Tests/EComLite.Tests.csproj` |
| Local OS | Windows 11 | recorded in test-evidence file |
| CI runner OS | ubuntu-latest | `.github/workflows/ci.yml` |

## 3.2 Setup instructions

Documented steps, sufficient for another engineer to reproduce the system:

1. `git clone https://github.com/minhsuanwu-project/EComLite_Project.git`
2. `git checkout master` (or `git checkout v1.0` / `v2.0` to test a specific release)
3. `dotnet restore`
4. Provide a SQL Server connection string for the local environment. It is not committed.
5. `dotnet build EComLite.sln`
6. `dotnet run --project EComLite.Web` — EF Core migrations are applied automatically at startup by `db.Database.Migrate()`.
7. Alternatively, `docker compose up --build` to run the application together with SQL Server.
8. `dotnet test EComLite.Tests/EComLite.Tests.csproj` to run the supporting automated suite.

To exercise the admin capability, an Admin account must exist. The seeder never hardcodes a
credential; it creates an admin only when both values are supplied through protected
configuration:

```
dotnet user-secrets init --project EComLite.Web
dotnet user-secrets set "AdminUser:Email" "<email>" --project EComLite.Web
dotnet user-secrets set "AdminUser:Password" "<password>" --project EComLite.Web
```

> Full environment detail, exact package versions and step-by-step setup for both the
> application and the test environment are maintained in a companion document:
> [Development_and_Test_Environment.md](Development_and_Test_Environment.md).

## 3.3 Reproducibility gaps

| Gap | Impact |
|---|---|
| No browser or version is recorded anywhere in the repository | A system test result cannot be tied to a specific client environment |
| No seeded product data or fixture script for the running application | Each tester must create catalog data manually, so system tests are not identically reproducible |
| No browser automation tooling is present | System tests must be executed manually |
| Local machine specification (CPU, memory) not recorded | Acceptable for functional system testing; would matter for performance testing |

---

# 4. Software Versions and Test Baselines

| Software Version | Repository Tag / Commit | Major Functionality | Test Baseline Evidence | System-Level Status |
|---|---|---|---|---|
| v1.0 | `61cd86a` | Core shopping flow: authentication, catalog, session cart, transactional checkout, order history; CI workflow | Unit/integration evidence exists for the codebase at a later date (46/46 at 2026-07-30); no run recorded against the v1.0 commit itself | NOT VERIFIED at system level |
| v2.0 | `c214408` | Admin order management dashboard, order status lifecycle with server-side transition validation, role-based access control, idempotent checkout, database-backed persistent cart | 55/55 automated unit/integration tests passed, `docs/test-evidence/2026-08-02-dotnet-test.md` | NOT VERIFIED at system level |

Both tags are annotated and published as GitHub Releases, per
`docs/Configuration_Management_Report.md` v1.2. No version boundaries beyond these two tags
are claimed.

---

# 5. Requirements Baseline

The authoritative baseline is `docs/Product_Requirements_Document.md` (v0.4). It defines 31
functional requirements using `FR-x.x.x` identifiers, each carrying a Q1/Q2/Q3 behavior
classification. Those identifiers are preserved exactly; no new requirement identifiers were
created by this audit.

Status values: **VERIFIED** (system-level evidence exists), **PARTIALLY VERIFIED**
(implementation plus unit/integration evidence, no system-level evidence), **INFERRED**
(behavior appears present but cannot be conclusively confirmed), **NOT VERIFIED** (no
supporting evidence found), **NOT IMPLEMENTED** (capability absent from the implementation).

| Requirement ID | Capability | Q | Requirement Summary | Implementation Evidence | System-Level Status |
|---|---|---|---|---|---|
| FR-1.1.1 | Register User | Q1 | Register a user account | ASP.NET Core Identity scaffolding, `Areas/Identity` | VERIFIED |
| FR-1.2.1 | Authenticate User | Q1 | Authenticate a registered user | Identity configured in `Program.cs` | VERIFIED |
| FR-1.2.2 | Authenticate User | Q2 | Deny invalid credentials or unconfirmed accounts | `options.SignIn.RequireConfirmedAccount = true` in `Program.cs` | VERIFIED |
| FR-1.2.3 | Authenticate User | Q3 | Generic error and retry on failure | Identity login page default behavior | VERIFIED |
| FR-2.1.1 | View Product Catalog | Q1 | Show only non-archived products | `Pages/Products/Index.cshtml.cs` `!p.IsArchived`; `CheckoutTests` archived filter | VERIFIED |
| FR-2.2.1 | View Product Details | Q1 | Show a valid product; hide archived or missing | `Pages/Products/Details.cshtml.cs` returns NotFound; `AccessControlTests` | VERIFIED |
| FR-3.1.1 | Add Item To Cart | Q1 | Add or increase quantity | `CartService.AddItem`; `CartServiceTests` | VERIFIED |
| FR-3.1.2 | Add Item To Cart | Q2 | Increment existing line instead of duplicating | `CartService.AddItem`; `CartServiceTests` | VERIFIED |
| FR-3.1.3 | Add Item To Cart | Q3 | Return an empty cart when storage is unreadable | `CartService.GetCart` returns a new list on empty/invalid JSON | NOT VERIFIED (not inducible via UI) |
| FR-3.2.1 | Remove Item From Cart | Q1 | Remove the requested product | `CartService.Remove`; `CartServiceTests` | PARTIALLY VERIFIED (fails on last item - D-02) |
| FR-3.3.1 | Clear Cart | Q1 | Clear all cart contents | `CartService.Clear`; `CartServiceTests` | **NOT MET - defect D-02** |
| FR-4.1.1 | Place Order | Q1 | Create an order with at least one item | `CheckoutService.PlaceOrderIdempotentAsync`; `CheckoutTests` | VERIFIED |
| FR-4.1.2 | Place Order | Q2 | Enforce a unique idempotency key | `Order.IdempotencyKey` filtered unique index; `CheckoutServiceTests` | VERIFIED |
| FR-4.1.3 | Place Order | Q3 | Reject duplicate submission, return existing order | `CheckoutService` returns existing order; `CheckoutServiceTests` | VERIFIED |
| FR-4.1.4 | Place Order | Q2 | Persist cart keyed by user ID | `PersistentCartService`, `PersistedCart` table; `PersistentCartServiceTests` | VERIFIED |
| FR-4.1.5 | Place Order | Q3 | Redirect expired session to re-auth, preserving cart | Restore-on-empty logic in `Pages/Cart/Index.cshtml.cs` `OnGetAsync`; redirect relies on Identity defaults | VERIFIED |
| FR-4.1.6 | Place Order | Q2 | Never persist a zero-item order | Empty-cart guard in `OnPostCheckoutAsync`; `CheckoutTests` | VERIFIED |
| FR-4.1.7 | Place Order | Q3 | Abort empty-cart checkout with a message | Guard exists and sets `TempData["Message"]`, but no explicit "cart is empty" system behavior is verified | VERIFIED |
| FR-4.2.1 | Calculate Order Total | Q1 | Total equals sum of line totals | `CheckoutService` sums `Qty * UnitPrice`; `CheckoutTests`, `CheckoutServiceTests` | VERIFIED |
| FR-4.2.2 | Calculate Order Total | Q2 | Never persist an order whose total differs from the sum of line totals | **No total-consistency check exists in `CheckoutService`.** The total is computed server-side, but no verification step rejects a mismatch. | **NOT IMPLEMENTED** |
| FR-4.2.3 | Calculate Order Total | Q3 | Roll back the transaction on a total mismatch | **No mismatch detection exists, therefore no rollback path exists for this condition.** | **NOT IMPLEMENTED** |
| FR-5.1.1 | View Order History | Q1 | Show only the authenticated user's orders | `Pages/Orders/Index.cshtml.cs` filters by `UserId`; `CheckoutTests` | VERIFIED |
| FR-5.1.2 | View Order History | Q2 | Never return another user's orders | Same user-scoped query | VERIFIED |
| FR-5.1.3 | View Order History | Q3 | Challenge unauthenticated requests | `[Authorize]` on the page model | VERIFIED |
| FR-5.2.1 | View Order Details | Q1 | Show only the user's order details | `Pages/Orders/Details.cshtml.cs` matches OrderId and UserId; `AccessControlTests` | VERIFIED |
| FR-5.2.2 | View Order Details | Q2 | Never display another user's order | Same scoped query; `AccessControlTests` | VERIFIED |
| FR-5.2.3 | View Order Details | Q3 | NotFound for a foreign or missing order | `return NotFound()`; `AccessControlTests` | VERIFIED |
| FR-6.1.1 | Build Application Container | Q1 | Produce a runnable image | `Dockerfile` present | VERIFIED |
| FR-6.2.1 | Run Application With Database | Q1 | Start with SQL Server in Docker | `docker-compose.yml` present | VERIFIED |
| FR-6.2.2 | Run Application With Database | Q2 | Require a valid connection string | `Program.cs` throws `InvalidOperationException` when the connection string is absent | NOT VERIFIED (step not executed) |
| FR-6.2.3 | Run Application With Database | Q3 | Surface a clear startup error if the database is unavailable | No explicit startup error handling around `db.Database.Migrate()` | PARTIALLY VERIFIED (clear message, unhandled crash) |

**Summary after execution:** 22 VERIFIED at system level, 2 PARTIALLY VERIFIED, 2 NOT
VERIFIED, 2 NOT IMPLEMENTED as specified (FR-4.2.2, FR-4.2.3), and 1 requirement NOT MET
due to confirmed defect D-02 (FR-3.3.1). Statuses reflect the executed results in Section 9.

---

# 6. System Test Strategy and Methodology

## 6.1 How the tests were selected

Test procedures were not generated mechanically for every requirement. Eleven procedures
were selected using the following priority order, which mirrors the risk analysis already
approved in the PRD and the project Risk Register:

1. **Risk score from the PRD and Risk Register.** The two highest risks in the register are
   R1, duplicate order submission, and R2, session expiry during checkout, both originally
   scored 12. Their PRD counterparts UE-4.1-02 and UE-4.1-03 also score 12. These received
   dedicated system procedures (SYS-TC-Checkout-02, SYS-TC-CartPersist-01).
2. **Behavior that cannot be verified below the system level.** Double-submit suppression,
   HTTP 403 on admin routes, re-authentication redirects, and container startup all depend
   on the browser, the HTTP pipeline, or the runtime. A passing service-level test says
   nothing about them, so each was given a system procedure.
3. **Q2 and Q3 behavior over Q1 happy paths.** A capability is not considered adequately
   system tested because its happy path works. Seven of the eleven procedures target Q2 or
   Q3 behavior.
4. **Consequence of failure.** Cross-user data exposure (UE-5.1-01, UE-5.2-01, score 10) and
   financial inconsistency (UE-4.2-01) were prioritized over cosmetic behavior.
5. **Version-specific change.** Everything introduced in v2.0 — the admin dashboard, the
   status lifecycle, idempotency, persistent cart — is new behavior with no system-level
   history, so it is covered before re-verifying stable v1.0 behavior.
6. **Regression protection for the core workflow.** One end-to-end happy-path procedure
   (SYS-TC-Checkout-01) exercises the complete customer journey and serves as the regression
   baseline for both releases.

## 6.2 Why this provides reasonable system-level coverage

The eleven procedures cover every Level-1 capability in the PRD at least once, all four
undesirable events scoring 10 or higher, both releases, and all three Q classes. The
selection deliberately concentrates depth where a system test is the *only* way to obtain
evidence, rather than duplicating what the automated suite already demonstrates at the
service level. Requirements whose only gap is the absence of an implementation
(FR-4.2.2, FR-4.2.3) are covered by a procedure that is expected to fail, which is itself
useful engineering evidence.

## 6.3 Techniques applied

| Technique | Where applied |
|---|---|
| Positive / happy-path testing | SYS-TC-Checkout-01, SYS-TC-Catalog-01, SYS-TC-Cart-01, SYS-TC-Orders-01 |
| Negative testing | SYS-TC-Auth-02, SYS-TC-Catalog-01 (archived product), SYS-TC-Orders-02 |
| Authorization / role testing | SYS-TC-Orders-02, SYS-TC-Admin-01 |
| State-transition testing | SYS-TC-Admin-01 (order status lifecycle) |
| Repeated / interrupted operation testing | SYS-TC-Checkout-02 (double submit), SYS-TC-CartPersist-01 (session expiry) |
| Data-consistency testing | SYS-TC-Checkout-03 (total mismatch) |
| Deployment and failure-condition testing | SYS-TC-Deploy-01 (including database unavailable) |
| Regression testing | SYS-TC-Checkout-01 executed against both v1.0 and v2.0 |

---

# 7. Requirements-to-System-Test Traceability

Every functional requirement appears below, including those with no system test. Coverage
status describes **system-level** coverage, established by the executed procedures recorded
in Section 9. Full raw evidence:
[test-evidence/2026-08-14-system-test-execution.md](test-evidence/2026-08-14-system-test-execution.md).

| Requirement ID | Requirement Summary | System Test ID(s) | Result | Coverage Status |
|---|---|---|---|---|
| FR-1.1.1 | Register a user account | SYS-TC-Auth-01 | PASS | COVERED |
| FR-1.2.1 | Authenticate a registered user | SYS-TC-Auth-01 | PASS | COVERED |
| FR-1.2.2 | Deny invalid or unconfirmed login | SYS-TC-Auth-02 | PASS | COVERED |
| FR-1.2.3 | Generic error and retry on failure | SYS-TC-Auth-02 | PASS | COVERED |
| FR-2.1.1 | Show only non-archived products | SYS-TC-Catalog-01 | PASS | COVERED |
| FR-2.2.1 | Show valid product; hide archived or missing | SYS-TC-Catalog-01 | PASS | COVERED |
| FR-3.1.1 | Add or increase quantity | SYS-TC-Cart-01 | PASS | COVERED |
| FR-3.1.2 | Increment instead of duplicating | SYS-TC-Cart-01 | PASS | COVERED |
| FR-3.1.3 | Empty cart when storage unreadable | none | not testable through the UI | NOT COVERED |
| FR-3.2.1 | Remove requested product | SYS-TC-Cart-01 | PARTIAL - passes with items remaining, **fails on the last item** | PARTIALLY COVERED |
| FR-3.3.1 | Clear all cart contents | SYS-TC-Cart-01 | **FAIL** (D-02) | COVERED - requirement not met |
| FR-4.1.1 | Create an order with at least one item | SYS-TC-Checkout-01, SYS-TC-Checkout-02 | PASS | COVERED |
| FR-4.1.2 | Enforce a unique idempotency key | SYS-TC-Checkout-02 | PASS | COVERED |
| FR-4.1.3 | Reject duplicate; return existing order | SYS-TC-Checkout-02 | PASS | COVERED |
| FR-4.1.4 | Persist cart keyed by user ID | SYS-TC-CartPersist-01 | PASS | COVERED |
| FR-4.1.5 | Redirect to re-auth, preserving cart | SYS-TC-CartPersist-01 | PASS - ReturnUrl preserved, cart restored | COVERED |
| FR-4.1.6 | Never persist a zero-item order | SYS-TC-Checkout-04 | PASS | COVERED |
| FR-4.1.7 | Abort empty-cart checkout with a message | SYS-TC-Checkout-04 | PASS | COVERED |
| FR-4.2.1 | Total equals sum of line totals | SYS-TC-Checkout-01, SYS-TC-Orders-01 | PASS | COVERED |
| FR-4.2.2 | Never persist a mismatched total | SYS-TC-Checkout-03 | Outcome achieved by a different mechanism | PARTIALLY COVERED - NOT IMPLEMENTED as specified |
| FR-4.2.3 | Roll back on total mismatch | SYS-TC-Checkout-03 | Path does not exist; could not be exercised | NOT COVERED - NOT IMPLEMENTED |
| FR-5.1.1 | Show only the user's orders | SYS-TC-Orders-01 | PASS | COVERED |
| FR-5.1.2 | Never return another user's orders | SYS-TC-Orders-02 | PASS | COVERED |
| FR-5.1.3 | Challenge unauthenticated requests | SYS-TC-Auth-02, SYS-TC-Orders-02 | PASS | COVERED |
| FR-5.2.1 | Show only the user's order details | SYS-TC-Orders-01 | PASS | COVERED |
| FR-5.2.2 | Never display another user's order | SYS-TC-Orders-02 | PASS - HTTP 404 | COVERED |
| FR-5.2.3 | NotFound for a foreign or missing order | SYS-TC-Orders-02, SYS-TC-Catalog-01 | PASS | COVERED |
| FR-6.1.1 | Produce a runnable image | SYS-TC-Deploy-01 | PASS | COVERED |
| FR-6.2.1 | Start with SQL Server in Docker | SYS-TC-Deploy-01 | PASS | COVERED |
| FR-6.2.2 | Require a valid connection string | SYS-TC-Deploy-02 | Step not executed | NOT COVERED |
| FR-6.2.3 | Surface a clear startup error | SYS-TC-Deploy-02 | PARTIAL - message clear, process crashes | PARTIALLY COVERED |

Version 2 admin behavior is defined in Section 2.6 of the Project Proposal rather than as a
numbered PRD requirement. It is covered by SYS-TC-Admin-01 and SYS-TC-Orders-02 (both PASS)
and traced to risk-register entries R3 and R4.

**Coverage totals:** 25 of 31 requirements COVERED, 4 PARTIALLY COVERED, 2 NOT COVERED.
One covered requirement (FR-3.3.1) is covered by a test that **failed**, which is itself
verification evidence.

---

---

# 8. Q1 / Q2 / Q3 Verification Analysis

## 8.1 Q1 - Desired behavior

Q1 is now well evidenced end to end. A visitor registered, confirmed the account and signed
in; the catalog listed only active products; items were added and merged in the cart; a
single checkout produced a persisted order with a correct total and a correctly formatted
order number; order history and order detail displayed accurate values; the admin dashboard
listed all customers' orders; and the application built and started from the committed
Docker configuration. Every Q1 procedure passed.

## 8.2 Q2 - Preventative behavior

Q2 is the strongest class in this audit. Each of the following was confirmed in a running
deployment rather than inferred from code:

| Q2 behavior | Evidence |
|---|---|
| Duplicate checkout produces one order | Two concurrent POSTs, one order row, idempotency key stored |
| Archived and non-existent products are unreachable | HTTP 404 by direct URL |
| Cart lines merge instead of duplicating | qty 2 then 3 became a single line of 5 |
| Another user's order is not reachable | HTTP 404 for a foreign order ID |
| Admin routes refuse non-admins | Access-denied page, no data disclosed, no Admin link rendered |
| Unauthenticated requests are challenged | Redirect to sign-in with ReturnUrl preserved |
| Zero-item orders are impossible | Empty-cart POST created no order |
| Invalid status transitions are refused | "Cannot change status from 'Pending' to 'Delivered'" |

One Q2 requirement, FR-4.2.2, is satisfied in outcome but not by the specified mechanism
(see RD-03).

## 8.3 Q3 - Responsive behavior

Q3 remains the weakest class, and system testing is what exposed why.

| Q3 requirement | Result |
|---|---|
| FR-4.1.3 duplicate submission returns existing order | PASS |
| FR-4.1.5 re-auth preserves cart and return URL | PASS - ReturnUrl honoured, cart restored from database |
| FR-4.1.7 empty-cart checkout message | PASS |
| FR-3.3.1 clear cart | **FAIL** - the cart is restored from the database and cannot be emptied (D-02) |
| FR-4.2.3 rollback on total mismatch | Not implemented; path could not be exercised |
| FR-5.2.3 NotFound for a foreign order | PASS |
| FR-6.2.3 clear startup error when database unavailable | PARTIAL - message identifies the database, but the process exits with an unhandled exception |

Two of the three Q3 weaknesses are recovery paths that the automated suite reported as
healthy. That is the central lesson of this audit.

---

---

# 9. System Test Procedures and Results

Eleven procedures follow. Each is written so a human tester can execute it manually through
the browser and a local Docker environment. Every step carries its own expected result and
an actual-result column to be completed at execution time.

**None of these procedures has been executed.** Status is recorded as `NOT EXECUTED` and the
actual result of every step reads `NOT EXECUTED — TEST PROCEDURE GENERATED FROM REPOSITORY
ANALYSIS` until a tester records a real observation.

---

## SYS-TC-Auth-01 — Register and sign in

| Field | Value |
|---|---|
| Test ID | SYS-TC-Auth-01 |
| Requirement ID(s) | FR-1.1.1, FR-1.2.1 |
| Capability | Manage User Accounts |
| Q Classification | Q1 |
| Test Objective | Verify that a new visitor can register an account, confirm it, and sign in through the browser |
| Preconditions | Application running and reachable; database available; email address not already registered |
| Test Data | Email `tester1@ecomlite.local`; password `Tester#12345` |
| Status | PASS |
| Evidence | [test-evidence/2026-08-14-system-test-execution.md](test-evidence/2026-08-14-system-test-execution.md) |
| Notes | `RequireConfirmedAccount` is enabled, so the development confirmation link must be used |

| Step | Action | Expected Result | Actual Result | Step Status |
|---:|---|---|---|---|
| 1 | Open the application root URL | Home page renders without error | Home page rendered; title 'Home - EComLite' | PASS |
| 2 | Select Register and submit the test email and password | Registration is accepted; the account-confirmation page is shown | Registration accepted; 'Register confirmation' page shown with a development confirmation link | PASS |
| 3 | Follow the displayed confirmation link | The account is confirmed | 'Thank you for confirming your email.' displayed | PASS |
| 4 | Sign in with the same credentials | Sign-in succeeds; the signed-in email appears in the navigation bar | Sign-in succeeded; navbar showed 'Hello customer1@ecomlite.local!' | PASS |

---

## SYS-TC-Auth-02 — Invalid credentials are refused

| Field | Value |
|---|---|
| Test ID | SYS-TC-Auth-02 |
| Requirement ID(s) | FR-1.2.2, FR-1.2.3 |
| Capability | Manage User Accounts |
| Q Classification | Q2 / Q3 |
| Test Objective | Verify that invalid credentials are rejected, that the error message does not reveal whether the email is registered, and that the user may retry |
| Preconditions | Application running; the account from SYS-TC-Auth-01 exists |
| Test Data | Registered email with a wrong password; an unregistered email with any password |
| Status | PASS |
| Evidence | [test-evidence/2026-08-14-system-test-execution.md](test-evidence/2026-08-14-system-test-execution.md) |
| Notes | Compare both error messages; they should be indistinguishable |

| Step | Action | Expected Result | Actual Result | Step Status |
|---:|---|---|---|---|
| 1 | Sign in with the registered email and a wrong password | Sign-in is refused and an error message is displayed | Refused with 'Invalid login attempt.' | PASS |
| 2 | Sign in with an unregistered email address | Sign-in is refused with the same generic message as step 1 | Refused with the identical message 'Invalid login attempt.' - registration status not disclosed | PASS |
| 3 | Re-enter the correct credentials on the same page | Sign-in succeeds; no lockout or dead end occurred | Sign-in succeeded on the same page; no lockout | PASS |
| 4 | While signed out, request `/Orders` directly by URL | The request is challenged; the sign-in page is presented and no order data is shown | Redirected to /Identity/Account/Login?ReturnUrl=%2FOrders; no order data shown | PASS |

---

## SYS-TC-Catalog-01 — Catalog and product detail visibility

| Field | Value |
|---|---|
| Test ID | SYS-TC-Catalog-01 |
| Requirement ID(s) | FR-2.1.1, FR-2.2.1 |
| Capability | Manage Product Catalog |
| Q Classification | Q1 / Q2 |
| Test Objective | Verify that the catalog lists only non-archived products and that an archived or non-existent product cannot be reached by direct URL |
| Preconditions | Application running; at least one active product and one archived product exist in the database |
| Test Data | Active product A; archived product B (set `IsArchived = 1` directly in the database); a random GUID that matches no product |
| Status | PASS |
| Evidence | [test-evidence/2026-08-14-system-test-execution.md](test-evidence/2026-08-14-system-test-execution.md) |
| Notes | Product administration is not part of the UI, so archiving is performed directly in the database |

| Step | Action | Expected Result | Actual Result | Step Status |
|---:|---|---|---|---|
| 1 | Open the product catalog page | Product A is listed; product B is not listed | Catalog listed Product A and Product B only; archived Product C absent (2 detail links present) | PASS |
| 2 | Open product A's detail page | Name, description and price are displayed correctly | Product A detail page returned HTTP 200 with name, description and price | PASS |
| 3 | Request product B's detail URL directly | HTTP 404 / Not Found is returned | HTTP 404 | PASS |
| 4 | Request a product detail URL with a random GUID | HTTP 404 / Not Found is returned | HTTP 404 | PASS |

---

## SYS-TC-Cart-01 — Cart add, merge, remove and clear

| Field | Value |
|---|---|
| Test ID | SYS-TC-Cart-01 |
| Requirement ID(s) | FR-3.1.1, FR-3.1.2, FR-3.2.1, FR-3.3.1 |
| Capability | Manage Shopping Cart |
| Q Classification | Q1 / Q2 |
| Test Objective | Verify cart operations through the UI, including that adding the same product twice increases the quantity rather than creating a second line |
| Preconditions | Application running; user signed in; at least two active products exist |
| Test Data | Product A (quantity 2, then 3); product B (quantity 1) |
| Status | **FAIL** (steps 1-4 pass; step 5 fails - see defect D-02) |
| Evidence | [test-evidence/2026-08-14-system-test-execution.md](test-evidence/2026-08-14-system-test-execution.md) |
| Notes | Line total and cart total should be checked arithmetically at each step |

| Step | Action | Expected Result | Actual Result | Step Status |
|---:|---|---|---|---|
| 1 | Add product A with quantity 2 | Cart shows one line: product A, quantity 2, correct line total | One line: Product A, qty 2, line total 50.00 | PASS |
| 2 | Add product A again with quantity 3 | Cart still shows one line for product A with quantity 5; no duplicate line appears | Still one line; qty merged to 5; total 125.00 - no duplicate line | PASS |
| 3 | Add product B with quantity 1 | Cart shows two lines; cart total equals the sum of both line totals | Two lines; cart total 170.50 = 125.00 + 45.50 | PASS |
| 4 | Remove product B | Only product A remains; product A's quantity is unchanged at 5 | Product B removed; Product A unchanged at qty 5 | PASS |
| 5 | Clear the cart | The cart is empty and the empty-cart state is displayed | **Cart was NOT emptied.** Items reappeared after the redirect (emptyAfterClear false, 1 line still present). Removing the last remaining item behaved the same way. See defect D-02 | **FAIL** |

---

## SYS-TC-Checkout-01 — End-to-end happy-path checkout

| Field | Value |
|---|---|
| Test ID | SYS-TC-Checkout-01 |
| Requirement ID(s) | FR-4.1.1, FR-4.2.1 |
| Capability | Manage Checkout |
| Q Classification | Q1 |
| Test Objective | Verify the complete customer journey from catalog to a persisted order visible in order history, with a correct total |
| Preconditions | Application running; user signed in; catalog contains at least one active product |
| Test Data | Product A, quantity 2, at a known unit price |
| Status | PASS |
| Evidence | [test-evidence/2026-08-14-system-test-execution.md](test-evidence/2026-08-14-system-test-execution.md) |
| Notes | This procedure is the regression baseline and should be executed against both v1.0 and v2.0 |

| Step | Action | Expected Result | Actual Result | Step Status |
|---:|---|---|---|---|
| 1 | Sign in and add product A (quantity 2) to the cart | Cart shows product A with quantity 2 | Cart showed Product A, qty 2 | PASS |
| 2 | Open the cart and note the displayed total | Total equals unit price multiplied by 2 | Total 50.00 = 25.00 x 2 | PASS |
| 3 | Submit checkout once | A success message is shown and the browser is redirected to order history | 'Order ORD-20260814-EE31 placed successfully'; redirected to /Orders | PASS |
| 4 | Record the order number and open the order's detail page | Order number has the format `ORD-YYYYMMDD-XXXX`; the line item shows product A, quantity 2, and the unit price captured at purchase | Order number ORD-20260814-EE31 matches the ORD-YYYYMMDD-XXXX format; detail page for order ORD-20260814-B778 showed Product A, qty 5, unit price snapshot 25.00 | PASS |
| 5 | Compare the order total with the sum of the line totals | The two values are equal | Stored total equals the sum of line totals for all three orders (verified CONSISTENT by SQL) | PASS |
| 6 | Return to the cart page | The cart is empty; checkout cleared it | Cart empty after checkout (cartEmptyAfterCheckout true) | PASS |
| 7 | On v2.0 only, check the status shown in order history | Status reads `Pending` and is displayed with its own badge styling | Status shown as 'Pending' with its own badge styling on v2.0 | PASS |

---

## SYS-TC-Checkout-02 — Duplicate checkout submission (highest risk)

| Field | Value |
|---|---|
| Test ID | SYS-TC-Checkout-02 |
| Requirement ID(s) | FR-4.1.2, FR-4.1.3 |
| Capability | Manage Checkout |
| Q Classification | Q2 / Q3 |
| Test Objective | Verify that submitting the same checkout twice creates exactly one order and that the second submission returns the existing order rather than a second one |
| Preconditions | Application running against SQL Server (not the in-memory provider, so the unique index is enforced); user signed in; cart contains at least one item |
| Test Data | Product A, quantity 1; the checkout POST captured from the browser network tab |
| Status | PASS |
| Evidence | [test-evidence/2026-08-14-system-test-execution.md](test-evidence/2026-08-14-system-test-execution.md) |
| Notes | Addresses risk-register R1 and PRD UE-4.1-02, the joint highest-scoring risk. Service-level behavior is covered by `CheckoutServiceTests`; this procedure verifies the page and session path that those tests cannot reach |

| Step | Action | Expected Result | Actual Result | Step Status |
|---:|---|---|---|---|
| 1 | Note the number of orders currently listed in order history | A known baseline count is recorded | Baseline recorded: 0 orders for this user | PASS |
| 2 | Open the cart page and open the browser network tab | The checkout form is visible and requests can be observed | Checkout form present; antiforgery token captured | PASS |
| 3 | Double-click the checkout button rapidly | The page completes without an error page | Two concurrent POSTs both returned HTTP 200 and redirected to /Orders; no error page | PASS |
| 4 | Open order history and count the orders | Exactly one new order exists compared with step 1 | Exactly one new order: SELECT COUNT(*) FROM Orders returned 1 | PASS |
| 5 | Replay the captured checkout POST a second time with the same session cookie | The response indicates the order was already placed; no additional order is created | Second request returned the same /Orders result; no additional order created | PASS |
| 6 | Query the database for orders belonging to the test user | Exactly one row exists for the idempotency key used by this checkout | One row: ORD-20260814-B778, total 125.00, IdempotencyKey 9b535a26c5364b4e80a760d2d51347dc | PASS |

---

## SYS-TC-Checkout-03 — Total mismatch is rejected (expected to fail)

| Field | Value |
|---|---|
| Test ID | SYS-TC-Checkout-03 |
| Requirement ID(s) | FR-4.2.2, FR-4.2.3 |
| Capability | Calculate Order Total |
| Q Classification | Q2 / Q3 |
| Test Objective | Verify that an order whose total does not equal the sum of its line totals is rejected and rolled back |
| Preconditions | Application running against SQL Server; user signed in; a proxy or developer tools able to modify the checkout request |
| Test Data | A cart with a known correct total; a manipulated request carrying an incorrect total |
| Status | PARTIAL - data outcome correct, specified mechanism absent |
| Evidence | [test-evidence/2026-08-14-system-test-execution.md](test-evidence/2026-08-14-system-test-execution.md) |
| Notes | **This procedure is expected to fail on the current build.** Section 5 records FR-4.2.2 and FR-4.2.3 as NOT IMPLEMENTED: `CheckoutService` computes the total server-side but performs no consistency check, so there is no code path that could reject a mismatch. The procedure is retained because the requirement is approved in the PRD, and an expected failure is legitimate verification evidence |

| Step | Action | Expected Result | Actual Result | Step Status |
|---:|---|---|---|---|
| 1 | Build a cart with a known correct total | The cart total is arithmetically correct | Cart built with Product B x2 = 91.00 | PASS |
| 2 | Intercept the checkout submission and alter the total to an incorrect value | The modified request reaches the server | POST submitted carrying TotalAmount=1.00, Total=1.00 and Items[0].UnitPrice=0.01 | PASS |
| 3 | Observe the application response | An error is shown to the user and no order confirmation is issued | No error was shown and no rejection occurred. Order ORD-20260814-82EF was created successfully | **FAIL vs. specified behaviour** |
| 4 | Query the Orders table | No order row was persisted for the manipulated submission | An order WAS persisted, but with the **correct** total 91.00 (SumLines 91.00, CONSISTENT). The submitted values were ignored because the total is computed server-side from the session cart, so no mismatch could be induced | PARTIAL |

---

## SYS-TC-Checkout-04 — Empty-cart checkout is refused

| Field | Value |
|---|---|
| Test ID | SYS-TC-Checkout-04 |
| Requirement ID(s) | FR-4.1.6, FR-4.1.7 |
| Capability | Manage Checkout |
| Q Classification | Q2 / Q3 |
| Test Objective | Verify that checkout with an empty cart neither creates an order nor produces an error page, and that the user is informed |
| Preconditions | Application running; user signed in; cart empty |
| Test Data | None |
| Status | PASS |
| Evidence | [test-evidence/2026-08-14-system-test-execution.md](test-evidence/2026-08-14-system-test-execution.md) |
| Notes | Verifies the zero-item guard through the user interface rather than at service level |

| Step | Action | Expected Result | Actual Result | Step Status |
|---:|---|---|---|---|
| 1 | Ensure the cart is empty and note the order count in order history | Cart is empty; baseline order count recorded | Cart empty; baseline order count recorded | PASS |
| 2 | Submit checkout with the empty cart | A message stating the cart is empty is displayed and the user remains on the cart page | The empty cart page offers no checkout control at all; a direct POST returned to /Cart showing 'Your cart is empty' | PASS |
| 3 | Open order history | The order count is unchanged; no zero-item order was created | Order count unchanged at 1; no zero-item order created | PASS |

---

## SYS-TC-CartPersist-01 — Cart survives session expiry and re-authentication

| Field | Value |
|---|---|
| Test ID | SYS-TC-CartPersist-01 |
| Requirement ID(s) | FR-4.1.4, FR-4.1.5 |
| Capability | Manage Checkout |
| Q Classification | Q2 / Q3 |
| Test Objective | Verify that a cart is preserved when the session is lost during checkout and is restored after the user signs in again |
| Preconditions | Application running against SQL Server; user signed in; cart contains identifiable items |
| Test Data | Product A, quantity 2 |
| Status | PASS |
| Evidence | [test-evidence/2026-08-14-system-test-execution.md](test-evidence/2026-08-14-system-test-execution.md) |
| Notes | Addresses risk-register R2 and PRD UE-4.1-03, joint highest-scoring risk. Session expiry is simulated by deleting the session cookie, which is faster and more deterministic than waiting 30 minutes |

| Step | Action | Expected Result | Actual Result | Step Status |
|---:|---|---|---|---|
| 1 | Sign in, add product A (quantity 2), and open the cart page | Cart shows product A with quantity 2 | Cart showed Product A, qty 5, total 125.00 | PASS |
| 2 | Query the `PersistedCarts` table for the signed-in user | A row exists containing the cart contents | PersistedCarts row present for customer1 containing Product A qty 5 | PASS |
| 3 | Delete the `.EComLite.Cart` session cookie in the browser | The session cart is now empty | Session cleared by restarting the application container, which empties the in-memory session store | PASS |
| 4 | Reload the cart page | Product A with quantity 2 is restored from the database | Cart restored from the database: Product A, qty 5, total 125.00; user still authenticated | PASS |
| 5 | Sign out, then request the cart page directly by URL | The request is challenged and the sign-in page is presented | Signed out and requested /Cart: redirected to the sign-in page with ReturnUrl preserved | PASS |
| 6 | Sign in again as the same user and open the cart | The cart contents are present and checkout can proceed | Signed in again as the same user; cart contents present and checkout available | PASS |
| 7 | Complete checkout, then query `PersistedCarts` again | The persisted cart row for this user has been cleared | SELECT COUNT(*) FROM PersistedCarts returned 0 after checkout | PASS |

---

## SYS-TC-Orders-01 — Order history and detail for the owning user

| Field | Value |
|---|---|
| Test ID | SYS-TC-Orders-01 |
| Requirement ID(s) | FR-5.1.1, FR-5.2.1 |
| Capability | Manage Order History |
| Q Classification | Q1 |
| Test Objective | Verify that a signed-in customer sees their own orders in history and can open the detail of any of them |
| Preconditions | Application running; test user has at least two placed orders |
| Test Data | Two orders placed by the test user |
| Status | PASS |
| Evidence | [test-evidence/2026-08-14-system-test-execution.md](test-evidence/2026-08-14-system-test-execution.md) |
| Notes | Order numbers and totals should match the confirmation pages recorded during SYS-TC-Checkout-01 |

| Step | Action | Expected Result | Actual Result | Step Status |
|---:|---|---|---|---|
| 1 | Open order history while signed in | Both orders are listed, newest first | Order history listed the user's orders, newest first | PASS |
| 2 | Compare each row with the order confirmation recorded earlier | Order number, date, quantity, total and status match | Order number, date, quantity, total and status matched the confirmation recorded earlier | PASS |
| 3 | Open the detail page of the most recent order | Line items, unit price snapshots and the order total are displayed correctly | Detail page showed Product A, unit price snapshot 25.00, qty 5, line total 125.00 | PASS |
| 4 | Confirm the sum of the line totals against the order total | The values are equal | Order total 125.00 equals the sum of the line totals | PASS |

---

## SYS-TC-Orders-02 — Cross-user access and admin route authorization

| Field | Value |
|---|---|
| Test ID | SYS-TC-Orders-02 |
| Requirement ID(s) | FR-5.1.2, FR-5.1.3, FR-5.2.2, FR-5.2.3 |
| Capability | Manage Order History / Admin routes |
| Q Classification | Q2 / Q3 |
| Test Objective | Verify that one customer cannot reach another customer's order by URL, that unauthenticated requests are challenged, and that a signed-in non-admin is refused the admin dashboard |
| Preconditions | Application running; two customer accounts each with at least one order; one Admin account seeded through protected configuration |
| Test Data | Customer 1's order ID; customer 2's credentials |
| Status | PASS |
| Evidence | [test-evidence/2026-08-14-system-test-execution.md](test-evidence/2026-08-14-system-test-execution.md) |
| Notes | Addresses UE-5.1-01 and UE-5.2-01 (score 10) and risk-register R3. The `[Authorize(Roles = "Admin")]` attribute is asserted by `AdminOrdersTests`, but no evidence exists of a real HTTP response |

| Step | Action | Expected Result | Actual Result | Step Status |
|---:|---|---|---|---|
| 1 | Sign in as customer 1 and record the URL of one of their orders | The order detail page is displayed | Order URL for customer1 recorded (/Orders/Details/b77890d2-...) | PASS |
| 2 | Sign out, sign in as customer 2, and request customer 1's order URL | HTTP 404 / Not Found; no order data from customer 1 is shown | HTTP 404 returned to customer2; no data from customer1 disclosed | PASS |
| 3 | Open order history as customer 2 | Only customer 2's own orders are listed | Order history for customer2 did not contain customer1's order | PASS |
| 4 | While signed in as customer 2, request `/Admin/Orders` | Access is refused with HTTP 403 or an access-denied page; no order data is shown | Redirected to /Identity/Account/AccessDenied?ReturnUrl=%2FAdmin%2FOrders showing 'Access denied - You do not have access to this resource.' No order data disclosed. Note: the framework redirects to an access-denied page rather than returning a bare HTTP 403 status | PASS |
| 5 | Confirm whether an Admin link is visible in the navigation bar as customer 2 | No Admin link is shown to a non-admin user | No Admin link was rendered for customer2 | PASS |
| 6 | Sign out and request `/Admin/Orders` while unauthenticated | The request is challenged; the sign-in page is presented | Unauthenticated request to /Admin/Orders was challenged and the sign-in page presented | PASS |

---

## SYS-TC-Admin-01 — Admin order status lifecycle (v2.0)

| Field | Value |
|---|---|
| Test ID | SYS-TC-Admin-01 |
| Requirement ID(s) | Version 2 scope (Project Proposal Section 2.6); risk-register R4 |
| Capability | Admin Order Management / order status lifecycle |
| Q Classification | Q1 / Q2 / Q3 |
| Test Objective | Verify that an admin can advance an order one step at a time along Pending → Processing → Shipped → Delivered, that the dashboard offers only the legal next step, and that the customer sees the updated status |
| Preconditions | Application running on v2.0; Admin account signed in; at least one order in Pending status |
| Test Data | One customer order in Pending status |
| Status | PASS |
| Evidence | [test-evidence/2026-08-14-system-test-execution.md](test-evidence/2026-08-14-system-test-execution.md) |
| Notes | `Pages/Admin/Orders.cshtml.cs:61` invokes `OrderStatusService.ChangeStatusAsync`, so the validated transition path is reachable from the UI. Transition rules are unit-tested by `OrderStatusTransitionTests`; this procedure verifies them in a deployed system |

| Step | Action | Expected Result | Actual Result | Step Status |
|---:|---|---|---|---|
| 1 | Sign in as the Admin user | An Admin link appears in the navigation bar | Admin link appeared in the navbar for admin@ecomlite.local | PASS |
| 2 | Open `/Admin/Orders` | All customers' orders are listed with customer, quantity, total, date and status | Dashboard listed customer1's order with columns Order #, Customer, Qty, Total, Placed at, Status, Action | PASS |
| 3 | Inspect the action offered for a Pending order | Exactly one action is offered: Mark Processing | Exactly one action offered: 'Mark Processing' | PASS |
| 4 | Advance the order to Processing | A success message is shown and the status badge changes to Processing | 'Order status updated to Processing'; the badge changed | PASS |
| 5 | Advance the same order through Shipped and then Delivered | Each step succeeds in order; the badge changes at each stage | 'Mark Shipped' then 'Mark Delivered' each succeeded in sequence, one step at a time | PASS |
| 6 | Inspect the Delivered order | No further action is offered; the row shows a completed state | Delivered order showed 'Complete' with no further action offered | PASS |
| 7 | Replay a status-change request that skips a stage, for example Pending directly to Delivered, using a captured POST | The change is refused with an explanatory message and the stored status is unchanged | Refused: "Cannot change status from 'Pending' to 'Delivered'. Allowed next step: Processing." Stored status remained Pending, confirmed by SQL | PASS |
| 8 | Sign in as the owning customer and open order history | The customer sees the current status, displayed with the styling for that status | Customer order history showed 'Delivered' with CSS class status-delivered and computed colour rgb(21, 128, 61) | PASS |

---

## SYS-TC-Deploy-01 — Containerized startup with SQL Server

| Field | Value |
|---|---|
| Test ID | SYS-TC-Deploy-01 |
| Requirement ID(s) | FR-6.1.1, FR-6.2.1 |
| Capability | Manage Application Deployment |
| Q Classification | Q1 |
| Test Objective | Verify that the application builds and starts with SQL Server using the committed Docker configuration and serves pages |
| Preconditions | Docker and Docker Compose installed; repository cloned at the tag under test |
| Test Data | The committed `docker-compose.yml` defaults |
| Status | PASS (step 5 not executed) |
| Evidence | [test-evidence/2026-08-14-system-test-execution.md](test-evidence/2026-08-14-system-test-execution.md) |
| Notes | Should be executed separately against v1.0 and v2.0, since the v2.0 schema adds `PersistedCarts` and the `IdempotencyKey` column |

| Step | Action | Expected Result | Actual Result | Step Status |
|---:|---|---|---|---|
| 1 | From the repository root run `docker compose up --build` | The image builds without error | Image built successfully ('Image ecomlite-app Built') | PASS |
| 2 | Watch the startup logs | The application reports that it is listening; EF Core migrations are applied without error | DB reported healthy; app applied EF Core migrations, logged 'Seeded role Admin' and 'Now listening on: http://[::]:8080' | PASS |
| 3 | Open the application root in a browser | The home page renders | Home page rendered at http://localhost:8080 (HTTP 200) | PASS |
| 4 | Confirm the database schema | Tables `Orders`, `OrderItems`, `Products` and, on v2.0, `PersistedCarts` exist | Tables Orders, OrderItems, Products and PersistedCarts all present | PASS |
| 5 | Run `docker compose down -v`, then repeat step 1 | Startup succeeds from a clean volume, demonstrating reproducibility | Not executed - a clean-volume rebuild was not repeated after the initial build | NOT EXECUTED |

---

## SYS-TC-Deploy-02 — Behavior when the database is unavailable

| Field | Value |
|---|---|
| Test ID | SYS-TC-Deploy-02 |
| Requirement ID(s) | FR-6.2.2, FR-6.2.3 |
| Capability | Manage Application Deployment |
| Q Classification | Q2 / Q3 |
| Test Objective | Verify that the application refuses to start without a valid connection string and surfaces a clear, observable error when the database cannot be reached |
| Preconditions | Docker environment available; ability to edit configuration or stop the database container |
| Test Data | An invalid connection string; a stopped database container |
| Status | PARTIAL (step 1 not executed) |
| Evidence | [test-evidence/2026-08-14-system-test-execution.md](test-evidence/2026-08-14-system-test-execution.md) |
| Notes | `Program.cs` throws `InvalidOperationException` when the connection string is missing, but no explicit handling exists around `db.Database.Migrate()` if the server is unreachable. Step 3 may reveal an unhandled exception rather than a clear message |

| Step | Action | Expected Result | Actual Result | Step Status |
|---:|---|---|---|---|
| 1 | Start the application with the connection string removed | Startup fails with a clear message naming the missing connection string | Not executed - the connection string was not removed; failure was induced by stopping the database container instead | NOT EXECUTED |
| 2 | Restore a syntactically valid connection string pointing at a stopped database | The application attempts to start | Database container stopped; application container restarted | PASS |
| 3 | Observe the startup logs | The failure is reported clearly enough for an operator to identify the database as the cause, rather than failing silently | Container exited with code 139. Log showed 'Unhandled exception. Microsoft.Data.SqlClient.SqlException ... The server was not found or was not accessible'. The cause is clearly identified so the failure is not silent, but it is an unhandled exception rather than handled startup diagnostics | PARTIAL |
| 4 | Start the database container and restart the application | The application starts normally and serves pages | Database restarted; the application started normally and returned HTTP 200 | PASS |

---

# 10. Version-by-Version System Testing

## 10.1 v1.0 (`61cd86a`)

| Aspect | Finding |
|---|---|
| Functionality introduced | Core shopping flow: authentication, catalog, session-backed cart, transactional checkout, order history; CI workflow |
| System tests performed | **None.** All execution in this report was carried out against v2.0 |
| Regression testing | None recorded against this tag |
| Passed / failed / blocked | 0 / 0 / 0 |
| Unresolved verification gaps | v1.0 has no system-level evidence of any kind. Testing performed against v2.0 is not evidence that v1.0 was independently system tested, and the two releases differ in the cart, checkout and status subsystems |
| Recommended action | Execute SYS-TC-Checkout-01, SYS-TC-Cart-01 and SYS-TC-Deploy-01 against tag v1.0. Note that D-02 is expected **not** to reproduce on v1.0, because the persistent cart was introduced in v2.0 |

## 10.2 v2.0 (`c214408`)

| Aspect | Finding |
|---|---|
| Functionality introduced | Admin order management dashboard, order status lifecycle with server-side transition validation, role-based access control, idempotent checkout, database-backed persistent cart, corrected customer status badges |
| System tests performed | 14 procedures executed manually against a running deployment |
| Results | 11 PASS, 2 PARTIAL, 1 FAIL |
| Failed | SYS-TC-Cart-01 - cart cannot be emptied (D-02) |
| Partial | SYS-TC-Checkout-03 (mechanism absent), SYS-TC-Deploy-02 (crash rather than handled error) |
| Not executed | SYS-TC-Deploy-01 step 5 (clean-volume rebuild), SYS-TC-Deploy-02 step 1 (missing connection string) |
| Regression evidence | The v1.0 core workflow - register, sign in, browse, add to cart, checkout, view history - was re-verified on v2.0 and still works |
| Defect introduced by this release | D-02 is a regression caused by the v2.0 persistent cart: `Clear` and `Remove` were never updated to clear the database copy |

The most important version-specific observation is that the v2.0 feature intended to
*protect* the cart (persistence) is the same feature that broke the ability to empty it.

---

# 11. Defects and Unexpected Behavior

| ID | Related Test | Expected | Observed | Severity | Evidence | Status |
|---|---|---|---|---|---|---|
| D-01 | CI pipeline | CI executes the automated suite on every push and pull request | CI ran `dotnet test` against a solution that omitted `EComLite.Tests`, so zero tests executed while the run reported success | High | `docs/Configuration_Management_Report.md`; corrective commit `0b1c290` | CLOSED |
| **D-02** | SYS-TC-Cart-01 | Clearing the cart empties it (FR-3.3.1); removing an item removes it (FR-3.2.1) | **CONFIRMED DEFECT.** `OnPostClear` and `OnPostRemove` clear only the session cart. The user's `PersistedCarts` row is untouched, so the redirect to `OnGetAsync` restores the items. The cart cannot be emptied, and removing the last remaining item fails the same way. Removing an item while others remain works, and checkout clears correctly because it calls `PersistentCartService.ClearAsync` explicitly | **High** - a core customer workflow with no user workaround | [test-evidence/2026-08-14-system-test-execution.md](test-evidence/2026-08-14-system-test-execution.md) | **OPEN** |
| OBS-01 | SYS-TC-Deploy-02 | A clear startup error is surfaced when the database is unreachable (FR-6.2.3) | The application container exited with code 139 on an unhandled `SqlException`. The message does identify SQL Server as the cause, so the failure is not silent, but there is no handled startup diagnostic | Low | [test-evidence/2026-08-14-system-test-execution.md](test-evidence/2026-08-14-system-test-execution.md) | OPEN |

D-02 was found only because the test was executed in a deployed system. `CartServiceTests`
covers `Clear()` and `Remove()` and passes, because it exercises `CartService` in isolation
and never sees the page's restore path.

---

# 12. Testing Gap Register

Re-prioritized after execution. Gaps closed by this activity are retained for the record.

| Gap ID | Requirement / Capability | Gap | Risk / Impact | Priority | Status |
|---|---|---|---|---:|---|
| G-09 | FR-3.3.1, FR-3.2.1 | Cart cannot be emptied (D-02); no regression test exists for the interaction between clearing and persistence | Customers are stuck with items they cannot remove | 1 | **OPEN - new** |
| G-04 | FR-4.2.2, FR-4.2.3 | Requirement specifies detect-and-rollback; implementation prevents mismatch by construction. The specified path does not exist | Requirement and implementation disagree; the approved requirement is unverifiable as written | 2 | OPEN - needs decision SD-01 |
| G-07 | FR-6.2.2, FR-6.2.3 | Application crashes rather than reporting a handled startup failure; missing-connection-string case untested | Operators see a stack trace and an exit code instead of a diagnostic | 3 | PARTIALLY CLOSED |
| G-08 | v1.0 as a release | No system-level evidence exists for the earlier release | The published v1.0 baseline remains unverified | 4 | OPEN |
| G-10 | All system tests | Every procedure is manual; nothing prevents these behaviors from regressing between releases | Confirmed behavior can silently break again | 5 | **OPEN - new** |
| G-01 | FR-4.1.2, FR-4.1.3 | Duplicate submission unverified at page level | Duplicate orders | - | **CLOSED** by SYS-TC-Checkout-02 |
| G-02 | FR-4.1.4, FR-4.1.5 | Re-authentication journey unverified | Lost carts | - | **CLOSED** by SYS-TC-CartPersist-01 |
| G-03 | FR-5.1.2, FR-5.2.2, admin routes | No live evidence that cross-user and admin access are refused | Data exposure | - | **CLOSED** by SYS-TC-Orders-02 |
| G-05 | Version 2 status lifecycle | Transition rules unverified in a deployed system | Invalid order state | - | **CLOSED** by SYS-TC-Admin-01 |
| G-06 | FR-1.2.x | Authentication had no coverage at any level | Sign-in regressions | - | **CLOSED** by SYS-TC-Auth-01 and SYS-TC-Auth-02 |

Five gaps closed, three remain open, two new gaps were opened by execution.

---

# 13. Requirements Discovered During Testing

**None of these has been added to the requirements baseline.** Each requires student
engineering review before the PRD, risk analysis or Q1/Q2/Q3 analysis is modified.

| Discovery ID | Test / Scenario | Observation | Related Requirement | Classification | Potential Undesirable Event | Recommended Next Step |
|---|---|---|---|---|---|---|
| RD-01 | SYS-TC-CartPersist-01 | FR-4.1.5 requires that an expired session redirect to re-authentication "preserving the checkout return URL", but the PRD never states the expected destination as an observable outcome. Execution showed the framework does preserve `ReturnUrl` and the cart is restored, so the requirement is satisfied - but it was satisfied by framework default rather than by a specified, testable behavior | FR-4.1.5 | AMBIGUOUS-REQUIREMENT | A framework upgrade could silently change the destination with no failing test | State the expected post-re-authentication destination explicitly so the behavior is owned rather than inherited |
| RD-02 | SYS-TC-Catalog-01 | Archiving a product is possible only by direct database edit. No requirement describes how a product becomes archived, who may archive it, or what happens to an archived product already sitting in a customer's cart. Checkout does not re-validate that cart items are still active | FR-2.1.1, FR-2.2.1 | REQUIREMENT-GAP | A customer could complete an order for a product archived after it entered the cart | Return to risk analysis and Q1/Q2/Q3 analysis; decide whether checkout must re-validate cart items |
| RD-03 | SYS-TC-Checkout-03 | FR-4.2.2 and FR-4.2.3 specify detecting a total mismatch and rolling back. Execution showed the implementation never trusts a client-supplied total: a POST carrying `TotalAmount=1.00` produced an order with the correct total of 91.00. The data outcome is correct and arguably safer than the requirement, but the specified detect-and-rollback path does not exist and cannot be tested | FR-4.2.2, FR-4.2.3 | AMBIGUOUS-REQUIREMENT | An approved requirement is permanently unverifiable, which weakens the traceability matrix | Decide whether to rewrite the requirement to describe server-side authoritative calculation, or to implement the specified check |
| RD-04 | SYS-TC-Checkout-02 | The idempotency token is issued in `OnGetAsync` and held in session. Two browser tabs of the same session were not tested. Concurrent submission from a single tab is protected, but multi-tab behavior is unspecified | FR-4.1.2 | IMPLEMENTATION-IMPLIED | Two tabs could each obtain a token and produce two orders | Record as a candidate undesirable event for the next risk analysis cycle |
| **RD-05** | SYS-TC-Cart-01 | Defect D-02 shows that no requirement states that clearing or removing must affect the **persisted** cart. FR-3.2.1 and FR-3.3.1 predate the v2.0 persistent cart and speak only of "the cart", which is now two stores. The requirement text did not survive the architecture change | FR-3.2.1, FR-3.3.1, FR-4.1.4 | REQUIREMENT-GAP | The ambiguity permitted a real defect to ship undetected | Clarify that cart mutations apply to both the session and persisted stores, then fix D-02 and add a regression test |

RD-05 is the most instructive: the defect was not merely a coding slip. The requirement was
written when the cart had one store and was never revisited when a second store was added.

---

# 14. Coverage Assessment

| Coverage dimension | Assessment | Basis |
|---|---|---|
| Functional requirements | 25 of 31 COVERED, 4 PARTIALLY COVERED, 2 NOT COVERED | Section 7 |
| Capabilities | All 6 Level-1 capabilities exercised at system level | Section 9 |
| Q1 desired behavior | Fully exercised end to end; all Q1 procedures passed | Section 8.1 |
| Q2 preventative behavior | Eight distinct preventative behaviors confirmed in a deployed system | Section 8.2 |
| Q3 responsive behavior | Weakest class: one FAIL, one unimplemented mechanism, one crash | Section 8.3 |
| Releases | v2.0 systematically tested; **v1.0 has no system-level evidence** | Section 10 |
| Interfaces | Browser and database interfaces exercised; results cross-checked by direct SQL | Section 9 |
| Risks | All four undesirable events scoring 10 or above executed and passed | Section 12 |
| Test execution | 14 procedures, 62 individual steps, 2 steps not executed | Section 9 |

**Strengths.** The highest-risk behaviors are now verified where it matters - in a running
deployment, cross-checked against the database rather than against a mock. Idempotent
checkout, cart persistence, user scoping, role gating and the status state machine all held
up under direct attack.

**Weaknesses.** A core customer workflow is broken (D-02). One approved requirement pair
cannot be verified as written. The earlier release has no system-level evidence at all. Every
procedure in this report is manual, so nothing prevents the confirmed behaviors from
regressing.

No numerical percentage of system coverage beyond the requirement counts above is claimed.

---

# 15. Engineering Assessment and Release Confidence

**1. Strongest verification evidence.** Idempotent checkout and database-backed cart
persistence. Both were attacked directly - concurrent submissions and destruction of the
session store - and both held, with results confirmed by SQL rather than by the UI alone.
Authorization is close behind: cross-user access, admin gating and unauthenticated access
were all refused correctly.

**2. Weakest verification evidence.** Cart mutation, which is now known to be defective;
the total-consistency requirement, which cannot be verified as written; database-failure
handling, which crashes; and v1.0, which has no system-level evidence at all.

**3. Highest-priority work.** Fix D-02 and add a regression test that clears a cart and
re-reads the page. Then re-execute SYS-TC-Cart-01.

**4. Requirements that appear incompletely specified.** FR-3.2.1 and FR-3.3.1 (silent about
the persisted store - RD-05), FR-4.2.2 and FR-4.2.3 (specify a mechanism that does not
exist - RD-03), FR-2.1.1 and FR-2.2.1 (archiving lifecycle undefined - RD-02), FR-4.1.5
(destination inherited from framework defaults - RD-01).

**5. New undesirable events discovered.** Checking out a product archived after it entered
the cart (RD-02); concurrent checkout from two tabs of one session (RD-04); and cart
mutations that do not reach the persisted store (RD-05, now realized as D-02).

**6. Is the evidence sufficient to support release confidence?** No. The evidence is now
substantially better than at the start of this audit - twelve procedures passed and the two
joint-highest project risks were verified in a deployed system. But one executed test failed
against a core workflow, and the failure has no user workaround.

**Assessment: Not Ready for Release.** Once D-02 is fixed and SYS-TC-Cart-01 re-executed,
the evidence would support **Ready with Known Limitations**, the remaining limitations being
the unverified v1.0 baseline, the unresolved FR-4.2.2/4.2.3 divergence, and the absence of
automated regression protection for these system behaviors.

**7. What the engineering team should do next.** Fix D-02; resolve RD-03 and RD-05 by
engineering decision; automate at least the highest-risk procedures so they cannot regress;
and give v1.0 a system-level baseline.

---

# 16. Student Engineering Decisions Required

| ID | Decision required | Why it is a student decision |
|---|---|---|
| SD-08 | How should D-02 be fixed - clear the persisted cart in the handlers, or stop restoring on every GET? | Both fix the symptom but imply different intended behavior for what a cart *is*. This is a design decision, not a mechanical repair |
| SD-01 | Should FR-4.2.2 and FR-4.2.3 be rewritten to describe server-side authoritative calculation, or should the specified detect-and-rollback check be implemented? (RD-03) | Execution showed the current design is arguably safer than the requirement. Changing the requirement to match the code is legitimate here, but it is an engineering judgment |
| SD-09 | Should FR-3.2.1 and FR-3.3.1 be restated to name both cart stores? (RD-05) | Determines whether the requirements baseline is corrected or the ambiguity is accepted |
| SD-03 | Should checkout re-validate that cart items are still active? (RD-02) | A new candidate requirement and undesirable event; must pass through risk analysis |
| SD-04 | Is concurrent checkout from two browser tabs a real project risk? (RD-04) | Determines whether a new undesirable event enters the risk register |
| SD-02 | Should the post-re-authentication destination be specified explicitly rather than inherited? (RD-01) | The behavior currently works by framework default and is unowned |
| SD-05 | Should the highest-risk system procedures be automated into CI? | Every result in this report is manual and unprotected against regression |
| SD-06 | Is the absence of system-level verification for v1.0 acceptable? | Determines whether a published release must be revisited |
| SD-07 | Is the current residual risk acceptable for release? | Release readiness is an engineering judgment, not an AI determination |

---

# 17. Conclusions and Recommended Next Actions

This activity moved EComLite from having no system-level verification evidence to having
fourteen executed procedures covering every capability, both the browser and the database,
and all four undesirable events scoring 10 or above. Twelve procedures passed. The two
joint-highest project risks - duplicate order submission and cart loss on session expiry -
were verified under direct attack in a running deployment.

It also found a defect that 55 passing automated tests did not. The v2.0 persistent cart
made the cart survive session loss, which was the goal; it also made the cart survive being
deliberately emptied, which was not. `CartServiceTests` still passes, because the fault is
not in `CartService` - it is in the interaction between a session-only clear and a page that
restores from the database. No amount of additional unit testing would have found it.

The broader conclusion concerns requirements rather than code. Four of the five discoveries
in Section 13 describe requirements that were correct when written and were never revisited
when the architecture changed underneath them. FR-3.2.1 and FR-3.3.1 speak of "the cart" as
if it were one thing; since v2.0 it has been two. That ambiguity is what allowed D-02 to
ship.

Recommended next actions, in priority order:

1. Fix D-02 by clearing the persisted cart in `OnPostClear` and `OnPostRemove`, subject to decision SD-08, and add a regression test that clears a cart and then re-reads the page.
2. Re-execute SYS-TC-Cart-01 and record the result as report version 1.3.
3. Resolve RD-03 (SD-01) and RD-05 (SD-09) so the requirements baseline matches the system that exists.
4. Automate SYS-TC-Checkout-02, SYS-TC-CartPersist-01 and SYS-TC-Orders-02 as HTTP-level tests in CI so these confirmed behaviors cannot regress silently.
5. Execute SYS-TC-Checkout-01, SYS-TC-Cart-01 and SYS-TC-Deploy-01 against tag v1.0 to give the earlier release a baseline.
6. Return RD-01 through RD-05 to risk analysis and Q1/Q2/Q3 review before any PRD change.
7. Complete the two unexecuted steps: the clean-volume Docker rebuild and the missing-connection-string startup case.

---

# Appendices

## Appendix A - System Test Case Catalog and Results

Executed 2026-08-14 against v2.0 (`c214408`). Evidence: [test-evidence/2026-08-14-system-test-execution.md](test-evidence/2026-08-14-system-test-execution.md).

| Test ID | Title | Requirements | Q | Result |
|---|---|---|---|---|
| SYS-TC-Auth-01 | Register and sign in | FR-1.1.1, FR-1.2.1 | Q1 | PASS |
| SYS-TC-Auth-02 | Invalid credentials are refused | FR-1.2.2, FR-1.2.3 | Q2/Q3 | PASS |
| SYS-TC-Catalog-01 | Catalog and product detail visibility | FR-2.1.1, FR-2.2.1 | Q1/Q2 | PASS |
| SYS-TC-Cart-01 | Cart add, merge, remove and clear | FR-3.1.1, FR-3.1.2, FR-3.2.1, FR-3.3.1 | Q1/Q2 | **FAIL (D-02)** |
| SYS-TC-Checkout-01 | End-to-end happy-path checkout | FR-4.1.1, FR-4.2.1 | Q1 | PASS |
| SYS-TC-Checkout-02 | Duplicate checkout submission | FR-4.1.2, FR-4.1.3 | Q2/Q3 | PASS |
| SYS-TC-Checkout-03 | Total mismatch is rejected | FR-4.2.2, FR-4.2.3 | Q2/Q3 | PARTIAL |
| SYS-TC-Checkout-04 | Empty-cart checkout is refused | FR-4.1.6, FR-4.1.7 | Q2/Q3 | PASS |
| SYS-TC-CartPersist-01 | Cart survives session expiry | FR-4.1.4, FR-4.1.5 | Q2/Q3 | PASS |
| SYS-TC-Orders-01 | Order history and detail | FR-5.1.1, FR-5.2.1 | Q1 | PASS |
| SYS-TC-Orders-02 | Cross-user access and admin authorization | FR-5.1.2, FR-5.1.3, FR-5.2.2, FR-5.2.3 | Q2/Q3 | PASS |
| SYS-TC-Admin-01 | Admin order status lifecycle | Version 2 scope, R4 | Q1/Q2/Q3 | PASS |
| SYS-TC-Deploy-01 | Containerized startup with SQL Server | FR-6.1.1, FR-6.2.1 | Q1 | PASS (step 5 not executed) |
| SYS-TC-Deploy-02 | Database unavailable behavior | FR-6.2.2, FR-6.2.3 | Q2/Q3 | PARTIAL (step 1 not executed) |

**Totals: 11 PASS, 2 PARTIAL, 1 FAIL, 0 BLOCKED.**

## Appendix B — Supporting (Non-System) Test Evidence

The automated suite is supporting evidence only and is never counted as system-level
verification.

| Test class | Level | Tests | Result | Evidence |
|---|---|---:|---|---|
| CartServiceTests | Unit | 9 | Passed | `docs/test-evidence/2026-08-02-dotnet-test.md` |
| OrderNumberTests | Unit | 5 | Passed | same |
| OrderStatusTransitionTests | Unit | 13 | Passed | same |
| CheckoutTests | Integration | 7 | Passed | same |
| CheckoutServiceTests | Integration | 3 | Passed | same |
| PersistentCartServiceTests | Integration | 4 | Passed | same |
| AccessControlTests | Integration | 5 | Passed | same |
| AdminOrdersTests | Integration | 9 | Passed | same |
| **Total** | | **55** | **55 passed, 0 failed** | Run of 2026-08-02 at commit `c214408` |

## Appendix C — Repository Evidence References

| Evidence | Path or reference |
|---|---|
| Requirements baseline | `docs/Product_Requirements_Document.md` (v0.4) |
| Test plan | `docs/Software_Test_Plan_and_Report.md` (v0.3) |
| Configuration management | `docs/Configuration_Management_Report.md` (v1.2) |
| Risk register | `docs/CISC594_Risk_Management_Report_Draft_EComLite.xlsx` |
| Execution evidence | `docs/test-evidence/2026-07-30-dotnet-test.md`, `docs/test-evidence/2026-08-02-dotnet-test.md` |
| CI workflow | `.github/workflows/ci.yml` |
| Checkout implementation | `EComLite.Web/Services/CheckoutService.cs`, `EComLite.Web/Pages/Cart/Index.cshtml.cs` |
| Cart persistence | `EComLite.Web/Services/PersistentCartService.cs`, `EComLite.Web/Models/PersistedCart.cs` |
| Status lifecycle | `EComLite.Web/Models/OrderStatus.cs`, `EComLite.Web/Services/OrderStatusService.cs` |
| Admin dashboard | `EComLite.Web/Pages/Admin/Orders.cshtml`, `Orders.cshtml.cs` (status change invoked at line 61) |
| Releases | Git tags `v1.0` (`61cd86a`), `v2.0` (`c214408`) |
| Change control | Pull requests #1–#8 |

---

End of report.
