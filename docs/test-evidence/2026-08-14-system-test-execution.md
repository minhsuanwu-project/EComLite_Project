# System Test Execution Evidence — EComLite

- **Date (UTC):** 2026-08-14
- **Tester:** Min Hsuan Wu
- **Software version under test:** v2.0 (`c214408`), running from the committed `docker-compose.yml`
- **Execution method:** Manual system testing through a browser against a running deployment
- **Environment:** Docker Desktop 29.3.1; `mcr.microsoft.com/mssql/server:2022-latest`; application container built from the repository `Dockerfile`; application served on `http://localhost:8080`
- **Database inspection:** `sqlcmd` executed inside the `ecomlite-db` container

## Test accounts created during execution

| Account | Role | Purpose |
|---|---|---|
| `customer1@ecomlite.local` | (none) | Primary customer for cart, checkout, order history |
| `customer2@ecomlite.local` | (none) | Second customer for cross-user access testing |
| `admin@ecomlite.local` | Admin | Admin dashboard and status lifecycle testing |

The Admin role was granted by inserting into `AspNetUserRoles`, because the application
seeds the role but only creates an admin user when `AdminUser:Email` / `AdminUser:Password`
are supplied through protected configuration.

## Test data created

| Product | SKU | Price | Archived |
|---|---|---|---|
| Product A - Wireless Mouse | SKU-A | 25.00 | No |
| Product B - USB Keyboard | SKU-B | 45.50 | No |
| Product C - Archived Item | SKU-C | 9.99 | **Yes** |

## Results summary

| Test ID | Result |
|---|---|
| SYS-TC-Auth-01 | PASS |
| SYS-TC-Auth-02 | PASS |
| SYS-TC-Catalog-01 | PASS |
| SYS-TC-Cart-01 | **FAIL** — clearing the cart and removing the last item do not persist |
| SYS-TC-Checkout-01 | PASS |
| SYS-TC-Checkout-02 | PASS |
| SYS-TC-Checkout-03 | PARTIAL — outcome correct, specified mechanism absent |
| SYS-TC-Checkout-04 | PASS |
| SYS-TC-CartPersist-01 | PASS |
| SYS-TC-Orders-01 | PASS |
| SYS-TC-Orders-02 | PASS |
| SYS-TC-Admin-01 | PASS |
| SYS-TC-Deploy-01 | PASS |
| SYS-TC-Deploy-02 | PARTIAL — error is clear but the application crashes |

**11 PASS, 2 PARTIAL, 1 FAIL, 0 BLOCKED.**

### Defect found: cart cannot be emptied (D-02)

`OnPostClear` and `OnPostRemove` call `CartService`, which only mutates the **session**
cart. They never clear the user's `PersistedCarts` row. The handler then redirects to
`OnGetAsync`, which sees an empty session cart and restores it from the database, so the
items reappear.

Observed when clearing a cart holding Product A x2:

```
cartBeforeClear: ["Product A - Wireless Mouse | 25.00 | 2 | 50.00"]
emptyAfterClear: false
linesAfter: 1
```

Observed when removing the last remaining item:

```
before:    ["Product A - Wireless Mouse | 25.00 | 2 | 50.00"]
afterRows: ["Product A - Wireless Mouse | 25.00 | 2 | 50.00"]
showsEmpty: false
```

Removing an item while other items remain works correctly, because the session cart is
still non-empty and is mirrored back to the database. Checkout also clears correctly,
because `OnPostCheckoutAsync` explicitly calls `PersistentCartService.ClearAsync`.

`CartServiceTests` passes for both `Clear()` and `Remove()`. The defect is invisible at unit
level because it only appears through the interaction between the page's restore logic and
the session-only clear.

## Key raw observations

### Duplicate checkout (SYS-TC-Checkout-02)

Two identical checkout POST requests were issued concurrently with the same session and
antiforgery token. Both returned HTTP 200 and redirected to `/Orders`.

Database after the double submission:

```
TotalOrders
-----------
          1

OrderNumber|TotalAmount|Status|IdempotencyKey
ORD-20260814-B778|125.00|Pending|9b535a26c5364b4e80a760d2d51347dc
```

Exactly one order was created.

### Cart survives session loss (SYS-TC-CartPersist-01)

Cart persisted to the database while shopping:

```
Id|Email|ItemsJson
1|customer1@ecomlite.local|[{"ProductId":"1111...","ProductName":"Product A - Wireless Mouse","UnitPrice":25.00,"Qty":5}]
```

The application container was restarted, which clears the in-memory session store. After the
restart the user was still authenticated and the cart page showed
`Product A - Wireless Mouse | 25.00 | 5 | 125.00` — restored from the database.

After checkout, `SELECT COUNT(*) FROM PersistedCarts` returned `0`.

### Authorization (SYS-TC-Orders-02)

Signed in as `customer2`, requesting `customer1`'s order URL:

```
foreignOrderStatus: 404
ownHistoryShowsForeignOrder: false
adminLinkVisible: false
```

Requesting `/Admin/Orders` as `customer2` redirected to
`/Identity/Account/AccessDenied?ReturnUrl=%2FAdmin%2FOrders` showing
"Access denied — You do not have access to this resource." No order data was disclosed.

### Status lifecycle (SYS-TC-Admin-01)

Invalid transition attempt (Pending directly to Delivered) returned:

```
Cannot change status from 'Pending' to 'Delivered'. Allowed next step: Processing.
```

The stored status remained `Pending`, confirmed by direct database query.

Valid transitions, each offering exactly one next action:

```
buttonOffered "Mark Processing" -> "Order status updated to Processing"
buttonOffered "Mark Shipped"    -> "Order status updated to Shipped"
buttonOffered "Mark Delivered"  -> "Order status updated to Delivered"
final row: ORD-20260814-B778 ... Delivered  Complete
```

The customer's order history then showed `Delivered` with CSS class `status-delivered`
and computed color `rgb(21, 128, 61)`.

### Total manipulation (SYS-TC-Checkout-03)

A checkout POST was submitted carrying `TotalAmount=1.00`, `Total=1.00` and
`Items[0].UnitPrice=0.01`. The order was created successfully with the **correct** total:

```
OrderNumber|StoredTotal|SumOfLines|Check_
ORD-20260814-82EF|91.00|91.00|CONSISTENT
ORD-20260814-B778|125.00|125.00|CONSISTENT
```

The submitted values were ignored because `CheckoutService` computes the total server-side
from the session cart. No mismatch could be induced, so the specified detect-and-roll-back
path was never exercised.

### Database unavailable (SYS-TC-Deploy-02)

With the `db` container stopped, the application container exited:

```
ecomlite-app | Exited (139)
Unhandled exception. Microsoft.Data.SqlClient.SqlException (0x80131904): A network-related
or instance-specific error occurred while establishing a connection to SQL Server. The
server was not found or was not accessible...
   at Program.<Main>$(String[] args) in /src/EComLite.Web/Program.cs:line 48
```

The message identifies the database as the cause, so the failure is not silent, but it is
an unhandled exception rather than handled startup diagnostics. After restarting the
database container the application started normally and returned HTTP 200.

### Single-submission checkout (SYS-TC-Checkout-01)

A separate single checkout submission produced:

```
cartBefore: ["Product A - Wireless Mouse | 25.00 | 2 | 50.00"]
msg: "Order ORD-20260814-EE31 placed successfully"
finalUrl: http://localhost:8080/Orders
cartEmptyAfterCheckout: true
```

### Final database state

```
OrderNumber|Status|TotalAmount|SumLines
ORD-20260814-82EF|Pending|91.00|91.00
ORD-20260814-B778|Delivered|125.00|125.00
ORD-20260814-EE31|Pending|50.00|50.00

PersistedCartsNow
0
```

All three orders have a stored total equal to the sum of their line totals.
