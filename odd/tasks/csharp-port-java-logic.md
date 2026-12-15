# Port Java MVC behavior to the C# project

Objective: bring the Java project's business logic (TI.2.1) to the ASP.NET Core MVC + EF Core + SQL Server project, for Pais and, by analogy, Universidad.

Authorized scope: C# project only. No commits (user pushes later and runs on Windows). Not buildable here: only .NET SDK 8 is installed and the project targets net10.0.

## Tasks
- [x] T1 Shared: `Models/ResultadoImportacion.cs` (recibidos, guardados, existentes + user message), TempData banner in `_Layout`.
- [x] T2 Config: DotNetEnv loads `.env` in `Program.cs`; remove ApiKey from `appsettings.json`.
- [x] T3 Pais: DB-first search then API fallback then save; duplicate-safe import/create/edit (key: Nombre); Vaciar with typed confirmation; ModelState validation.
- [x] T4 Universidad: same behavior (key: Nombre + Pais).
- [x] T5 AppDbContext unique indexes (user generates the migration on Windows).

- [x] T5b `ApiSegura` helper: friendly error when the external API fails (done inline).
- [x] T6 SOLID per the workshop document: `IPaisRepository`/`PaisRepository`, `IPaisService` (API, returns `List<Pais>`), reports behind their own interface (ISP), same for Universidad; controllers depend only on interfaces; `AddScoped`/typed HttpClient in `Program.cs`.

## Acceptance
- Search finds DB hits without calling the API; calls API only with zero hits and saves without duplicates.
- Importing twice creates no duplicates and reports received/saved/existing.
- Create/Edit reject an existing key with a form message.

## Route
Delegated direct: one writer (2+ non-trivial files).

## Evidence
Static review only (not buildable here: SDK 8 vs net10.0; no dotnet build/restore run). Checked usings, record/tuple deconstruction, Razor syntax, and that no view references ImportarPorNombre (rg). Pending on Windows: build, `dotnet ef migrations add` for the unique indexes (T5), runtime test of search/import/vaciar. Note: if the existing DB already has duplicate rows the unique-index migration will fail until they are removed.

T6: static review only. Controllers depend solely on IPaisRepository/IReportePaisRepository/IUniversidadRepository and IPaisService/IUniversidadService; rg for AppDbContext|Newtonsoft|JArray|JToken|ConvertirPais|ConvertirUniversidad|GuardarSinDuplicados in Controllers/ returns nothing; ViewBag types (List<string>) and models unchanged. Not built (SDK 8 vs net10.0); verify on Windows.
