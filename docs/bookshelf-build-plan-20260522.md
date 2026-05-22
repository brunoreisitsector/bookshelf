# BookShelf — Build Plan

> Generated: 2026-05-22
> Stack: .NET 10 · Blazor Web App · Blazor Blueprint (shadcn/ui) · EF Core + SQLite · Playwright · GitHub Actions
> Skill: `plan-dotnet-app` v1.3.0 — https://github.com/rquintino/skills
>
> **Self-contained.** Execute with a coding agent using orchestrator/sub-agent pattern. No internet access required.

---

## Table of Contents

- [Execution Model](#execution-model)
- [Reference](#reference--best-practices)
- [Solution Overview](#solution-overview)
- [Entity Model](#entity-model)
- [Page Inventory](#page-inventory)
- [Gotchas](#-gotchas-read-before-delegating)
- [Phase 1: Environment Setup](#phase-1-environment-setup)
- [Phase 2: Solution Scaffold](#phase-2-solution-scaffold)
- [Phase 3: Data Layer](#phase-3-data-layer)
- [Phase 4: UI Layer](#phase-4-ui-layer)
- [Phase 5: Testing + Screenshots](#phase-5-testing--screenshots)
- [Phase 6: CI Workflow](#phase-6-ci-workflow)
- [Phase 7: Customization Layer](#phase-7-customization-layer)
- [Phase 8: Demo Video](#phase-8-demo-video)
- [Final Verification & Archive](#final-verification--archive)

---

## Execution Model

**You are the orchestrator.** Delegate each phase to a sub-agent. Sub-agents are isolated — pass ALL context inline.

- Plan persisted at `tasks/current/bookshelf/plan.md` — single source of truth
- Extract phase via: `sed -n '/<!-- §phase-N -->/,/<!-- §phase-/p' tasks/current/bookshelf/plan.md`
- Sequential phases. Checkpoint after each: `dotnet build` ✓, re-read phase, verify requirements, update `progress.md`
- On failure: spawn new sub-agent with error context. Max 2 retries.

### 🚫 GIT PUSH BAN — CRITICAL

**`git push` WILL FAIL.** Only `git add` + `git commit`.

**Start every sub-agent prompt with:**
```
⚠️ RULES — read before doing anything:
1. Do NOT run `git push`. It will fail. Only `git add` + `git commit`.
2. After finishing, run `dotnet build` to verify. Report pass/fail.
```

### Before Phase 1 — Plan Persistence (orchestrator, FIRST ACTION)

```bash
mkdir -p tasks/current/bookshelf
```
1. Copy this entire plan to `tasks/current/bookshelf/plan.md`
2. Create `tasks/current/bookshelf/progress.md` with a phase table (all ⏳ Pending) and a Checkpoint Log section
3. `git add tasks/ && git commit -m "chore: persist build plan and progress tracker"`

After every phase: update row (⏳→✅/❌), append checkpoint log with build/test results.

---

## Reference — Best Practices

**Blazor Web App Render Modes (.NET 10):** Use `@rendermode` per component — Static SSR for read-only pages, `InteractiveServer` for forms. Auto mode starts server-side, transitions to WASM. Source: https://learn.microsoft.com/en-us/aspnet/core/blazor/components/render-modes

**Blazor Blueprint (shadcn/ui):** `dotnet add package BlazorBlueprint.Components` + `BlazorBlueprint.Icons.Lucide`. Register: `builder.Services.AddBlazorBlueprint()`. Add `<BbPortalHost />` + `<BbToastProvider />` in root layout (required for Dialog/Select/Toast). Pre-built CSS — no Tailwind step needed. Remove Bootstrap entirely. Theme: OKLCH CSS variables. Source: https://blazorblueprintui.com/docs/installation

**EF Core + SQLite:** `HasData()` in `OnModelCreating` for seed. Auto-migrate: `db.Database.Migrate()` in scoped startup block. Always async. `dotnet-ef` must be installed globally. Source: https://learn.microsoft.com/en-us/ef/core/providers/sqlite/

**Playwright E2E:** `WebApplicationFactory<Program>` + `Microsoft.Playwright.Xunit`. New browser context per test. Headless in CI. Source: https://playwright.dev/dotnet/docs/intro

**OAuth (GitHub + Google):** `AddCookie()` + `AddGoogle()` + `AddOAuth("GitHub",...)`. Minimal API routes: `/login-github`, `/login-google`, `/logout`. `[Authorize]` on mutation pages. Secrets in env vars. Source: https://learn.microsoft.com/en-us/aspnet/core/security/authentication/social/

**Open Library + Google Books:** Open Library: `https://openlibrary.org/search.json?q={q}&limit=10` (no key). Google Books: `https://www.googleapis.com/books/v1/volumes?q={q}&maxResults=10` (free tier). Use typed `HttpClient` via `IHttpClientFactory`. Run both with `Task.WhenAll`. Source: https://openlibrary.org/developers/api

---

## Solution Overview

**Name**: BookShelf · **Namespace**: BookShelf · **TFM**: net10.0

| Project | Path |
|---|---|
| BookShelf.Web | `src/BookShelf.Web/` |
| BookShelf.Core | `src/BookShelf.Core/` |
| BookShelf.UnitTests | `tests/BookShelf.UnitTests/` |
| BookShelf.E2ETests | `tests/BookShelf.E2ETests/` |

---

## Entity Model

**Author**: `Id(int PK)`, `Name(string req 100)`, `Bio(string? 1000)`, `BirthYear(int?)`, `Nationality(string? 50)`, nav `Books`

**Genre**: `Id(int PK)`, `Name(string req 50 unique)`, `Description(string? 500)`, nav `Books`

**Book**: `Id(int PK)`, `Title(string req 200)`, `ISBN(string? 20)`, `PublishedYear(int?)`, `Description(string? 2000)`, `CoverUrl(string? 500)`, `AuthorId(FK)`, `GenreId(FK)`, navs `Author`, `Genre`, `Reviews`

**Review**: `Id(int PK)`, `BookId(FK)`, `ReviewerName(string req 100)`, `Rating(int 1-5)`, `Comment(string? 2000)`, `ReviewedAt(DateTime utcnow)`, nav `Book`

**ExternalBookResult** (DTO): `Title`, `Authors(List<string>)`, `CoverUrl?`, `PublishedYear?`, `Source`

### Seed Data

Authors: `{1,"J.R.R. Tolkien",1892,"British"}`, `{2,"George Orwell",1903,"British"}`, `{3,"Ursula K. Le Guin",1929,"American"}`, `{4,"Frank Herbert",1920,"American"}`, `{5,"Octavia Butler",1947,"American"}`

Genres: `{1,"Fantasy"}`, `{2,"Dystopian"}`, `{3,"Science Fiction"}`, `{4,"Classic"}`, `{5,"Literary Fiction"}`

Books: `{1,"The Lord of the Rings",AuthorId=1,GenreId=1,1954}`, `{2,"Nineteen Eighty-Four",2,2,1949}`, `{3,"The Left Hand of Darkness",3,3,1969}`, `{4,"Dune",4,3,1965}`, `{5,"Kindred",5,5,1979}`

Reviews: `{1,BookId=1,"Alice",5,"Masterpiece of world-building"}`, `{2,2,"Bob",5,"Chillingly relevant"}`, `{3,3,"Carol",4,"Profound exploration of gender"}`, `{4,4,"Dave",5,"Epic — the spice must flow!"}`, `{5,5,"Eve",5,"Gripping and thought-provoking"}`

Use fixed `new DateTime(2026,1,1,0,0,0,DateTimeKind.Utc)` for seed ReviewedAt values.

---

## Page Inventory

| Route | Page | Mode | Description |
|---|---|---|---|
| `/` | Home | Static SSR | Stats cards (book/author/review counts), recent 5 reviews |
| `/books` | Books List | Static SSR | BbDataTable: Title(link), Author, Genre, Year; Add button (auth only) |
| `/books/add` | Add Book | InteractiveServer [Authorize] | EditForm: Title, Author(select), Genre(select), ISBN, Year, Description |
| `/books/{id:int}` | Book Detail | Static SSR | Book info, cover img, reviews list |
| `/books/{id:int}/edit` | Edit Book | InteractiveServer [Authorize] | Pre-filled form + delete with BbDialog confirm |
| `/authors` | Authors | Static SSR | BbDataTable: Name, Nationality, BirthYear, Book count |
| `/authors/add` | Add Author | InteractiveServer [Authorize] | EditForm: Name, Bio, BirthYear, Nationality |
| `/genres` | Genres | Static SSR | BbDataTable: Name, Description, Book count |
| `/genres/add` | Add Genre | InteractiveServer [Authorize] | EditForm: Name, Description |
| `/search` | Book Search | InteractiveServer | Search Open Library + Google Books; Import button per result |
| `/login` | Login | Static SSR | GitHub + Google OAuth sign-in buttons |

**Navigation**: `BbSidebar`/`BbNavMenu` — Home, Books, Authors, Genres, Search. Header: app title + user name + Logout/Login.

---

## Auth: OAuth (GitHub + Google)

Default scheme: Cookie. Add `AddGoogle()` (env vars `GOOGLE_CLIENT_ID`/`GOOGLE_CLIENT_SECRET`) and `AddOAuth("GitHub",...)` (env vars `GITHUB_CLIENT_ID`/`GITHUB_CLIENT_SECRET`; endpoints: authorize=`https://github.com/login/oauth/authorize`, token=`https://github.com/login/oauth/access_token`, userinfo=`https://api.github.com/user`). Map `/login-github`, `/login-google`, `/logout` as minimal API GET routes. Secrets in env vars — never committed.

---

## ⚠️ Gotchas (read before delegating)

1. **🚫 `git push` FORBIDDEN** — only `git add` + `git commit`.
2. **`dotnet new sln`** creates `.slnx` in .NET 10 — use `dotnet sln add`, not `dotnet slnx add`.
3. **`dotnet-ef`** must be installed: `dotnet tool install --global dotnet-ef`.
4. **Three Playwright packages**: `@playwright/cli` (npm, screenshots), `Microsoft.Playwright` (NuGet, E2E), `playwright` (npm, demo video).
5. **Port 5177**: `--urls http://localhost:5177`. Health-check: `until curl -sf http://localhost:5177 > /dev/null 2>&1; do sleep 1; done`
6. **npm min-release-age**: override with `npm install -g @playwright/cli@latest --minimum-release-age=0`
7. **Blazor Blueprint**: no Tailwind step. `<BbPortalHost />` required in root layout. Remove Bootstrap entirely.
8. **OAuth secrets**: never commit. Use env vars or `appsettings.Development.json` (gitignored).

---

<!-- §phase-1 -->
## Phase 1: Environment Setup

**Sub-agent instructions:**

⚠️ RULES — read before doing anything:
1. Do NOT run `git push`. It will fail. Only `git add` + `git commit`.
2. After finishing, run `dotnet build` to verify. Report pass/fail.

**Create supply chain files:**

`.npmrc`: `min-release-age=15`

`Directory.Build.props`:
```xml
<Project><PropertyGroup>
  <NuGetAudit>true</NuGetAudit><NuGetAuditMode>all</NuGetAuditMode>
  <NuGetAuditLevel>low</NuGetAuditLevel><RestorePackagesWithLockFile>true</RestorePackagesWithLockFile>
</PropertyGroup></Project>
```

`.github/dependabot.yml`: nuget + npm, weekly, cooldown 15 days.

**Runtimes:**
```bash
dotnet tool install --global dotnet-ef
npm install -g @playwright/cli@latest --minimum-release-age=0
playwright-cli install && playwright-cli install --skills
playwright install --with-deps chromium
```

**`.github/workflows/copilot-setup-steps.yml`** (job: `copilot-setup-steps`, runner: `ubuntu-latest`):
Steps: checkout → setup-dotnet 10.x → setup-node 22 → install dotnet-ef → install playwright-cli → install browsers → `npx @blazorblueprint/mcp@latest --version || true` → `dotnet restore && dotnet build` → print versions.

**`scripts/setup-dev.sh`**: same steps, `chmod +x`.

`git add . && git commit -m "chore: environment setup and supply chain hardening"`

**Checkpoint**: dotnet 10.x ✓, dotnet-ef ✓, playwright-cli ✓, copilot-setup-steps.yml ✓
```bash
sed -n '/<!-- §phase-1 -->/,/<!-- §phase-2 -->/p' tasks/current/bookshelf/plan.md
```

---

<!-- §phase-2 -->
## Phase 2: Solution Scaffold

**Sub-agent instructions:**

⚠️ RULES — read before doing anything:
1. Do NOT run `git push`. It will fail. Only `git add` + `git commit`.
2. After finishing, run `dotnet build` to verify. Report pass/fail.

```bash
dotnet new sln -n BookShelf
dotnet new blazor -n BookShelf.Web -o src/BookShelf.Web --interactivity Auto --empty
dotnet new classlib -n BookShelf.Core -o src/BookShelf.Core
dotnet new xunit -n BookShelf.UnitTests -o tests/BookShelf.UnitTests
dotnet new xunit -n BookShelf.E2ETests -o tests/BookShelf.E2ETests
dotnet sln add src/BookShelf.Web src/BookShelf.Core tests/BookShelf.UnitTests tests/BookShelf.E2ETests
dotnet add src/BookShelf.Web reference src/BookShelf.Core
dotnet add tests/BookShelf.UnitTests reference src/BookShelf.Core
dotnet add tests/BookShelf.E2ETests reference src/BookShelf.Web
dotnet add src/BookShelf.Core package Microsoft.EntityFrameworkCore.Sqlite
dotnet add src/BookShelf.Core package Microsoft.EntityFrameworkCore.Design
dotnet add src/BookShelf.Web package BlazorBlueprint.Components
dotnet add src/BookShelf.Web package BlazorBlueprint.Icons.Lucide
dotnet add src/BookShelf.Web package Microsoft.AspNetCore.Authentication.Google
dotnet add src/BookShelf.Web package AspNet.Security.OAuth.GitHub
dotnet add tests/BookShelf.E2ETests package Microsoft.Playwright
dotnet add tests/BookShelf.E2ETests package Microsoft.Playwright.Xunit
```

**Blazor Blueprint setup** in `src/BookShelf.Web/`:
1. `Program.cs`: `builder.Services.AddBlazorBlueprint();`
2. `_Imports.razor`: `@using BlazorBlueprint.Components` + `@using BlazorBlueprint.Icons.Lucide.Components`
3. `App.razor <head>`: `<link href="css/theme.css" rel="stylesheet" />` + `<link href="_content/BlazorBlueprint.Components/blazorblueprint.css" rel="stylesheet" />`
4. `wwwroot/css/theme.css`: shadcn/ui default theme — CSS variables in `:root` (OKLCH: `--background`, `--foreground`, `--primary`, `--primary-foreground`, `--secondary`, `--muted`, `--accent`, `--destructive`, `--border`, `--ring`, `--radius`) plus `.dark {}` variant.
5. `MainLayout.razor`: add `<BbPortalHost />` and `<BbToastProvider />` after `@Body`
6. **Remove all Bootstrap CSS/JS** from template.

`global.json`: `{ "sdk": { "version": "10.0.100", "rollForward": "latestFeature" } }`

Create dirs: `docs/screenshots/`, `docs/demo/`, `scripts/`, `.github/agents/`, `.github/hooks/scripts/`, `.github/instructions/`, `.github/skills/playwright-e2e/`, `tasks/current/bookshelf/`

`git add . && git commit -m "chore: solution scaffold with Blazor Blueprint"`

**Checkpoint**: `dotnet build` passes, 4 projects, Blazor Blueprint renders.
```bash
sed -n '/<!-- §phase-2 -->/,/<!-- §phase-3 -->/p' tasks/current/bookshelf/plan.md
```

---

<!-- §phase-3 -->
## Phase 3: Data Layer

**Sub-agent instructions:**

⚠️ RULES — read before doing anything:
1. Do NOT run `git push`. It will fail. Only `git add` + `git commit`.
2. After finishing, run `dotnet build` to verify. Report pass/fail.

Create entities in `src/BookShelf.Core/Entities/` per Entity Model section. File-scoped namespaces, nullable enabled.

**`AppDbContext`** (`src/BookShelf.Core/Data/AppDbContext.cs`):
- DbSets: `Books`, `Authors`, `Genres`, `Reviews`
- `OnModelCreating`: unique index on `Genre.Name`; `HasData` seed using all values from the Entity Model seed tables. Use `new DateTime(2026,1,1,0,0,0,DateTimeKind.Utc)` for ReviewedAt.

`appsettings.json`: `"ConnectionStrings": { "Default": "Data Source=app.db" }`

`Program.cs`:
```csharp
builder.Services.AddDbContext<AppDbContext>(o =>
    o.UseSqlite(builder.Configuration.GetConnectionString("Default")));
// after app.Build():
using (var scope = app.Services.CreateScope()) {
    var db = scope.ServiceProvider.GetRequiredService<AppDbContext>();
    db.Database.Migrate();
}
```

**Services** in `src/BookShelf.Core/Services/` (interface + implementation for each):
- `IBookService`: `GetAllAsync`, `GetByIdAsync(int)`, `SearchAsync(string)`, `CreateAsync(Book)`, `UpdateAsync(Book)`, `DeleteAsync(int)`
- `IAuthorService`: `GetAllAsync`, `GetByIdAsync(int)`, `CreateAsync`, `UpdateAsync`, `DeleteAsync(int)`
- `IGenreService`: `GetAllAsync`, `GetByIdAsync(int)`, `CreateAsync`, `UpdateAsync`, `DeleteAsync(int)`
- `IReviewService`: `GetByBookIdAsync(int)`, `CreateAsync(Review)`, `DeleteAsync(int)`
- `IBookSearchService`: `SearchOpenLibraryAsync(string)→Task<List<ExternalBookResult>>`, `SearchGoogleBooksAsync(string)→Task<List<ExternalBookResult>>` — typed HttpClients; Open Library: `https://openlibrary.org/search.json?q={q}&limit=10`; Google Books: `https://www.googleapis.com/books/v1/volumes?q={q}&maxResults=10`

Register all services as scoped in `Program.cs`. Register `IHttpClientFactory`.

```bash
dotnet ef migrations add InitialCreate --project src/BookShelf.Core --startup-project src/BookShelf.Web
dotnet build
```

`git add . && git commit -m "feat: data layer — entities, DbContext, migrations, services"`

**Checkpoint**: `dotnet build` passes, migration file with seed data exists.
```bash
sed -n '/<!-- §phase-3 -->/,/<!-- §phase-4 -->/p' tasks/current/bookshelf/plan.md
```

---

<!-- §phase-4 -->
## Phase 4: UI Layer

**Sub-agent instructions:**

⚠️ RULES — read before doing anything:
1. Do NOT run `git push`. It will fail. Only `git add` + `git commit`.
2. After finishing, run `dotnet build` to verify. Report pass/fail.

Build all pages per Page Inventory. Use **Blazor Blueprint** components only — no Bootstrap, no raw HTML where a component exists. Lucide icons: `<LucideIcon Name="..." />`. Component API: https://blazorblueprintui.com/llms.txt

**Auth in `Program.cs`** — implement exactly as specified in the Auth section above. Add `UseAuthentication()` + `UseAuthorization()` after `app.Build()`. Map the three minimal API GET routes (`/login-github`, `/login-google`, `/logout`). Read client secrets from `builder.Configuration`.

**Page implementations** (all in `src/BookShelf.Web/Components/Pages/`):

`Home.razor` `/`: stat `BbCard`s for book/author/review counts; recent 5 reviews as `BbCard` rows with `BbBadge` rating.

`Books/BooksList.razor` `/books`: `BbDataTable` (Title as link, Author, Genre, Year); `BbButton` "Add Book" → `/books/add` shown only if authenticated.

`Books/BookAdd.razor` `/books/add` `[Authorize]`: `EditForm` + `DataAnnotationsValidator`; `BbFormFieldInput` Title/ISBN/Year; `BbFormFieldTextarea` Description; `BbSelect` AuthorId/GenreId; submit → `IBookService.CreateAsync` → navigate to `/books/{id}`.

`Books/BookDetail.razor` `/books/{Id:int}`: `BbCard` with book info; cover `<img>` if CoverUrl present; reviews list as `BbCard`s with `BbBadge` rating; Edit button (auth) + Back button.

`Books/BookEdit.razor` `/books/{Id:int}/edit` `[Authorize]`: pre-filled same form as Add; delete `BbButton` → `BbDialog` confirm → `IBookService.DeleteAsync` → navigate `/books`.

`Authors/AuthorsList.razor` `/authors`: `BbDataTable` (Name, Nationality, BirthYear, book count); Add button (auth).

`Authors/AuthorAdd.razor` `/authors/add` `[Authorize]`: `EditForm`; `BbFormFieldInput` Name/Nationality/BirthYear; `BbFormFieldTextarea` Bio.

`Genres/GenresList.razor` `/genres`: `BbDataTable` (Name, Description, book count).

`Genres/GenreAdd.razor` `/genres/add` `[Authorize]`: `EditForm`; `BbFormFieldInput` Name; `BbFormFieldTextarea` Description.

`Search/BookSearch.razor` `/search`: `BbFormFieldInput` query + `BbButton` "Search"; call both `IBookSearchService` methods via `Task.WhenAll`; show results in two columns; `BbButton` "Import" per result → `IBookService.CreateAsync` with sensible defaults.

`Login.razor` `/login`: centered `BbCard`; `BbButton` "Sign in with GitHub" → `/login-github`; `BbButton` variant=outline "Sign in with Google" → `/login-google`.

`MainLayout.razor`: `BbSidebar`/`BbNavMenu` with Home/Books/Authors/Genres/Search links; header with title + auth state (user name + Logout, or Login link).

`git add . && git commit -m "feat: UI layer — Blazor pages with Blazor Blueprint"`

**Checkpoint**: `dotnet build` passes, all 11 pages accessible at correct routes.
```bash
sed -n '/<!-- §phase-4 -->/,/<!-- §phase-5 -->/p' tasks/current/bookshelf/plan.md
```

---

<!-- §phase-5 -->
## Phase 5: Testing + Screenshots

**Sub-agent instructions:**

⚠️ RULES — read before doing anything:
1. Do NOT run `git push`. It will fail. Only `git add` + `git commit`.
2. After finishing, run `dotnet build` to verify. Report pass/fail.

**Unit Tests** (`tests/BookShelf.UnitTests/`) — in-memory SQLite (`SqliteConnection("DataSource=:memory:")`), `db.Database.EnsureCreated()` in setup:
- `BookServiceTests`: CreateBook_PersistsToDb, GetById_ReturnsCorrectBook, DeleteBook_RemovesFromDb, SearchBooks_MatchesTitleSubstring
- `AuthorServiceTests`: CreateAuthor_PersistsToDb, GetAllAuthors_ReturnsAll
- `GenreServiceTests`: CreateGenre_PersistsToDb, DuplicateName_ThrowsOrErrors
- `ReviewServiceTests`: CreateReview_ValidRating_Persists, GetByBookId_ReturnsCorrect

**E2E Tests** (`tests/BookShelf.E2ETests/`) — `WebApplicationFactory<Program>` + Playwright, new context per test class:
- `HomePageTests`: HomePage_Loads (title has "BookShelf"), HomePage_ShowsStatCards
- `BooksListTests`: BooksList_ShowsSeedBook ("The Lord of the Rings" visible)
- `BookDetailTests`: BookDetail_ShowsInfo (navigate /books/1, assert title visible)
- `SearchPageTests`: SearchPage_HasSearchInput (input present on /search)

**Screenshots:**
```bash
dotnet run --project src/BookShelf.Web --urls "http://localhost:5177" &
APP_PID=$!
until curl -sf http://localhost:5177 > /dev/null 2>&1; do sleep 1; done
playwright-cli screenshot http://localhost:5177 docs/screenshots/home.png --full-page
playwright-cli screenshot http://localhost:5177/books docs/screenshots/books-list.png --full-page
playwright-cli screenshot http://localhost:5177/books/1 docs/screenshots/book-detail.png --full-page
playwright-cli screenshot http://localhost:5177/authors docs/screenshots/authors.png --full-page
playwright-cli screenshot http://localhost:5177/genres docs/screenshots/genres.png --full-page
playwright-cli screenshot http://localhost:5177/search docs/screenshots/search.png --full-page
playwright-cli screenshot http://localhost:5177/login docs/screenshots/login.png --full-page
kill $APP_PID
git add docs/screenshots/ && git commit -m "chore: add page screenshots"
```

**Checkpoint**: all tests pass, 7 screenshots in `docs/screenshots/`.
```bash
sed -n '/<!-- §phase-5 -->/,/<!-- §phase-6 -->/p' tasks/current/bookshelf/plan.md
```

---

<!-- §phase-6 -->
## Phase 6: CI Workflow

**Sub-agent instructions:**

⚠️ RULES — read before doing anything:
1. Do NOT run `git push`. It will fail. Only `git add` + `git commit`.
2. After finishing, run `dotnet build` to verify. Report pass/fail.

Create `.github/workflows/ci.yml`:
```yaml
name: CI
on:
  push: { branches: [main] }
  pull_request: { branches: [main] }
jobs:
  build-test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-dotnet@v4
        with: { dotnet-version: '10.x' }
      - uses: actions/setup-node@v4
        with: { node-version: '22' }
      - run: dotnet tool install --global dotnet-ef
      - run: dotnet restore
      - run: dotnet build --no-restore -c Release
      - run: dotnet test tests/BookShelf.UnitTests --no-build -c Release
      - run: pwsh tests/BookShelf.E2ETests/bin/Release/net10.0/playwright.ps1 install --with-deps chromium
      - run: dotnet test tests/BookShelf.E2ETests --no-build -c Release
      - uses: actions/upload-artifact@v4
        if: always()
        with:
          name: screenshots
          path: docs/screenshots/
          retention-days: 7
```

`git add . && git commit -m "ci: GitHub Actions CI workflow"`

**Checkpoint**: YAML valid, all tests pass locally.
```bash
sed -n '/<!-- §phase-6 -->/,/<!-- §phase-7 -->/p' tasks/current/bookshelf/plan.md
```

---

<!-- §phase-7 -->
## Phase 7: Customization Layer

**Sub-agent instructions:**

⚠️ RULES — read before doing anything:
1. Do NOT run `git push`. It will fail. Only `git add` + `git commit`.
2. After finishing, run `dotnet build` to verify. Report pass/fail.

Read the ACTUAL codebase — all content must reference real paths/entities.

1. **`AGENTS.md`** (root): project overview, solution structure, entity list (Author/Genre/Book/Review), service interface summaries, commands (`dotnet run --project src/BookShelf.Web`, `dotnet test`, `dotnet ef migrations add <Name> --project src/BookShelf.Core --startup-project src/BookShelf.Web`), auth env vars, workflow for adding features.

2. **`README.md`**: `# BookShelf 📚`, description, architecture table, quick start (set env vars → `dotnet run`), Screenshots section with all 7 page images (`![Home](docs/screenshots/home.png)` etc.), footer: `> Scaffolded by [plan-dotnet-app](https://github.com/rquintino/skills) v1.3.0`

3. **`.github/instructions/blazor.instructions.md`** (`applyTo: **/*.razor`): Blazor Blueprint only, no Bootstrap, ref https://blazorblueprintui.com/llms.txt

4. **`.github/instructions/efcore.instructions.md`** (`applyTo: **/Data/**,**/Entities/**`): async, constructor injection, POCOs, migrations via dotnet-ef.

5. **`.github/instructions/playwright-tests.instructions.md`** (`applyTo: **/E2ETests/**`): WebApplicationFactory, new context per test, headless CI.

6. **`.github/skills/playwright-e2e/SKILL.md`**: BookShelf patterns — port 5177, health-check loop, screenshot paths.

7. **`.github/hooks/format-on-edit.json`**: `{ "postToolUse": { "edit": "dotnet format --verbosity quiet" } }` + `scripts/format-csharp.sh` (`chmod +x`).

8. **`.github/agents/dev.agent.md`** + **`.github/agents/test.agent.md`**: workflow guides for adding features and tests.

`git add . && git commit -m "docs: AGENTS.md, README, instructions, agent configs"`

**Checkpoint**: all files reference real entity/path names, `dotnet test` passes.
```bash
sed -n '/<!-- §phase-7 -->/,/<!-- §phase-8 -->/p' tasks/current/bookshelf/plan.md
```

---

<!-- §phase-8 -->
## Phase 8: Demo Video

**Sub-agent instructions:**

⚠️ RULES — read before doing anything:
1. Do NOT run `git push`. It will fail. Only `git add` + `git commit`.
2. After finishing, run `dotnet build` to verify. Report pass/fail.

Create `scripts/record-demo.mjs` (Node.js, `npm install playwright` first):
1. Start app: `dotnet run --project src/BookShelf.Web --urls http://localhost:5177 &` + health-check wait
2. Launch chromium with `recordVideo: { dir: 'docs/demo/', size: { width:1280, height:720 } }`
3. Banner helper: inject fixed `div` (dark bg, white text, centered top) with text, wait 2s, remove
4. Navigate with banners: `/`→"🏠 Home — Stats & Reviews", `/books`→"📚 Books List", `/books/1`→"📖 The Lord of the Rings", `/authors`→"✍️ Authors", `/genres`→"🏷️ Genres", `/search`→"🔍 Book Search", `/login`→"🔐 Login with OAuth"
5. Opening banner: "🚀 BookShelf — Your Digital Library" (3s); closing: "✅ Built with GitHub Copilot" (3s)
6. Close page → context → browser (video auto-saved); kill app; `mv docs/demo/*.webm docs/demo/bookshelf-demo.webm`

```bash
node scripts/record-demo.mjs
git add docs/demo/ && git commit -m "chore: add demo video"
```

**Checkpoint**: `docs/demo/bookshelf-demo.webm` exists, shows all pages, `dotnet test` passes.
```bash
sed -n '/<!-- §phase-8 -->/,/<!-- §final -->/p' tasks/current/bookshelf/plan.md
```

---

<!-- §final -->
## Final Verification & Archive

Orchestrator direct:

**Verify**: `dotnet build` ✓ · `dotnet test` all pass ✓ · 7 screenshots ✓ · demo video ✓ · `copilot-setup-steps.yml` ✓ · `ci.yml` ✓ · `AGENTS.md` accurate ✓

**Create `docs/PR_BODY.md`** with: title, one-line description, screenshots table (all 7 pages), What's included checklist, How to run (with env var exports), and `> Scaffolded by plan-dotnet-app v1.3.0`.

```bash
PR_NUMBER=$(gh pr list --head "$(git branch --show-current)" --json number -q '.[0].number')
[ -n "$PR_NUMBER" ] && gh pr edit "$PR_NUMBER" --body-file docs/PR_BODY.md
git add docs/PR_BODY.md && git commit -m "docs: PR description with screenshots"
```

**Self-improvement**: review sub-agent logs, note problems/root causes in `progress.md`.

**Archive:**
```bash
STAMP=$(date +%Y%m%d)
mkdir -p tasks/done/bookshelf-$STAMP
mv tasks/current/bookshelf/* tasks/done/bookshelf-$STAMP/
rmdir tasks/current/bookshelf tasks/current 2>/dev/null || true
git add tasks/ && git commit -m "chore: archive completed build plan"
```

Update Final Verification row → ✅ with timestamp.

---

## Time Budget

| Phase | Est. |
|---|---|
| 1 Env Setup | ~5m |
| 2 Scaffold | ~8m |
| 3 Data | ~10m |
| 4 UI | ~15m |
| 5 Testing | ~12m |
| 6 CI | ~3m |
| 7 Customization | ~5m |
| 8 Demo Video | ~5m |
| Final | ~5m |
| **Total** | **~68m** |
