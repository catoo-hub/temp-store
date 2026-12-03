# TEMP — sportswear storefront

[English](README.md) · [Русский](README-RU.md)

A sportswear store built with ASP.NET Core Blazor. The homepage combines product compositions, sticky navigation, curated collections, and a photo footer revealed on scroll.

![Homepage](docs/home.png)

## Walkthrough and engineering focus

The image above is the existing homepage capture included in this repository. For an interactive review, use the local setup below; a public deployment is not required.

1. Browse the catalog, change filters, and open a product to select a size.
2. Add it to the cart and reload to inspect browser persistence.
3. Use a disposable local customer account to inspect checkout and order history. Payment is simulated; do not enter card details.

| Area | Source | What to examine |
| --- | --- | --- |
| Visual interface | [Homepage](src/TempStore/Components/Pages/Home.razor), [UI components](src/TempStore/Components/UI), [styles](src/TempStore/Styles) | Composition, shared controls, and responsive presentation. |
| Client state | [Cart service](src/TempStore/Services/CartService.cs), [catalog service](src/TempStore/Services/CatalogService.cs) | Persistence, retry behavior, and the small-catalog snapshot tradeoff. |
| Order integrity | [Order endpoints](src/TempStore/Data/OrderEndpoints.cs), [order database](src/TempStore/Data/OrderDatabase.cs) | Server-side prices, order snapshots, duplicate submissions, and customer access. |
| Verification | [Repository checks](tests/TempStore.Checks/Program.cs) | Local database test coverage; test commands and isolation requirements are below. |

## Contribution and attribution

Nikita Vakhrushev's stated contribution covers product requirements, interface design, architecture, implementation review, and security/operations decisions, using AI-assisted development. This describes his engineering responsibility without claiming every source line as independently written. Product photos, fonts, and UI dependencies retain their respective attribution; image sources and font licenses are linked below.

## Stack and architecture

- C# / .NET 10, Blazor Interactive Server, and Razor components.
- HeroUI Styles and Tailwind CSS 4; local Unbounded and Inter fonts.
- PostgreSQL through Npgsql. `/api/catalog` provides the storefront snapshot.
- `Components/`: pages and UI; `Services/`: catalog, cart, and notifications; `Data/`: PostgreSQL access and seed SQL; `wwwroot/`: static assets and compiled CSS.

## Features and project status

The source implements a responsive catalog, product pages, brands, reviews, search, sorting, filters, and a cart persisted in `localStorage`. Customer registration, sign-in, and profile editing use `/api/account`; the account page is `/account`. Passwords are stored as hashes.

Authenticated customers can submit orders. The server validates products and sizes, calculates totals from current prices, and saves an order snapshot. A repeated submission does not create another order. Each customer can view only their own order history. Delivery is free in the current implementation.

**Payment is simulated:** the test payment action marks an order paid without charging a card. No real payment provider is integrated. The feedback form is also not connected. Initial products and reviews are demo data.

`/admin` supports catalog editing and order status changes. Images are selected from existing files in `wwwroot/images/products`; uploading new images through the UI is not implemented. Deleting a product also deletes its reviews while preserving previously placed order items.

Paid orders follow New → Processing → Shipped → Completed. An order can be cancelled before shipment; a simulated payment does not require a money refund.

## Installation

Install the **.NET 10 SDK** and **Docker Compose**. Node.js and pnpm are only needed when rebuilding styles. From a cloned repository, run in PowerShell:

```powershell
docker compose up -d --wait
$env:DATABASE_URL = "postgresql://tempstore:tempstore_dev@127.0.0.1:5438/tempstore?sslmode=disable"
pnpm install --frozen-lockfile
pnpm run build:css
dotnet restore TempStore.slnx
dotnet run --project src/TempStore
```

Open http://localhost:5186. Compiled CSS is committed, so the two pnpm commands can be skipped if styles are unchanged. Compose runs PostgreSQL 17 on `127.0.0.1:5438` and persists it in `postgres_data`. Its credentials are for local development only.

The database itself must exist before startup. The application creates its schema and seeds 8 products, 2 brands, and 3 reviews once, from `src/TempStore/Data/catalog.sql`. Restarts preserve changes and do not restore deleted products. Prices are stored as integer kopecks, and deleted product IDs are not reused.

## Configuration

| Setting | Purpose |
| --- | --- |
| `DATABASE_URL` | Required PostgreSQL URL or Npgsql connection string. Missing configuration stops startup. |
| `Admin__Password` | Enables administrator login. When unset, administrator access is closed. Restart after changing it. |
| `TEST_DATABASE_URL` | Local-only database used by the repository's checks. |

`postgres://` and `postgresql://` URLs support `sslmode=disable`, `allow`, `prefer`, `require`, `verify-ca`, and `verify-full`. URL-encode special characters in credentials and the database name. Use an Npgsql connection string for additional parameters.

Development settings can be stored outside the repository:

```powershell
dotnet user-secrets set "DATABASE_URL" "postgresql://tempstore:tempstore_dev@127.0.0.1:5438/tempstore?sslmode=disable" --project src/TempStore
dotnet user-secrets set "Admin:Password" "your-local-admin-password" --project src/TempStore
```

Choose your own administrator password. Admin sessions use protected cookies, last up to 8 hours or a process restart, and use rate-limited login and antiforgery protection for mutations. Production hosting requires HTTPS.

## Checks and formatting

```powershell
$env:TEST_DATABASE_URL = "postgresql://tempstore:tempstore_dev@127.0.0.1:5438/tempstore?sslmode=disable"
dotnet build TempStore.slnx
dotnet run --project tests/TempStore.Checks
```

Checks only accept a local database host (`localhost`, `127.0.0.1`, or `::1`). They create three uniquely named temporary schemas and remove them afterwards; the account needs permission to create schemas. They do not use the application's schema.

```sh
pnpm run watch:css
pnpm run format
pnpm run format:check
dotnet format whitespace TempStore.slnx
dotnet format whitespace TempStore.slnx --verify-no-changes
```

Rebuild after changing CSS to refresh static asset fingerprints. Prettier handles JavaScript, source CSS, JSON, YAML, and Markdown; C# uses `dotnet format`, and Razor uses the editor formatter. Generated CSS and the lockfile are excluded from formatting.

## Hosting and persistence

The repository includes a Dockerfile that builds CSS and publishes the .NET 10 app on port `10000`. The existing deployment instructions target [Relaxdev](https://relaxdev.ru/projects/temp-store): repository `catoo-hub/temp-store`, branch `main`, root context, Dockerfile build. Configure autodeploy in the hosting Git integration; creating its webhook requires repository administration rights. Deployment availability was not verified as part of this documentation update.

Set `DATABASE_URL` for the external PostgreSQL instance and `Admin__Password` in the hosting environment. Use the provider's SSL settings. Persist ASP.NET Core Data Protection keys to keep login sessions valid across deployments; otherwise users must sign in again.

The app only uses PostgreSQL. Old SQLite files are neither changed nor migrated automatically, and `Database__Path` is no longer used. Any existing SQLite data needs a separate migration.

`CatalogService` keeps the catalog snapshot until the page reloads. A failed fetch offers retry and preserves the cart. This is a small-catalog implementation without server pagination.

Photo sources are recorded in `src/TempStore/wwwroot/images/products/sources.json`. Font licenses are stored beside the fonts in `src/TempStore/wwwroot/fonts`.
