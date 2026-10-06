# grokbuildc# - Fullstack Task CRUD App (Educational)

**Goal:** Level up from noob to junior SWE using ASP.NET Core + React.

## Stack Choices (Popular in .NET startups)
- Backend: ASP.NET Core Web API (Minimal APIs) + Entity Framework Core + PostgreSQL
- Frontend: Vite + React + TypeScript + Tailwind + TanStack Query
- Why this combo: Very common in companies that already use Microsoft stack or want strong typing end-to-end.

See JOURNAL.md for the full thought process of a senior engineer building this, and PHASE2.md for the feature roadmap.

## What is actually in this repo (checked 2026-10-06)

This is a code sketch, not a runnable app. Read it; don't expect `dotnet run` or `npm run dev` to work yet.

| Path | What it is |
|------|------------|
| `backend/Program.cs` | Minimal API with all five task endpoints (`GET/POST /api/tasks`, `GET/PUT/DELETE /api/tasks/{id}`), plus its own `TaskItem` and `AppDbContext` classes at the bottom of the file |
| `backend/Models/TaskItem.cs` | A second, namespaced copy of `TaskItem`. `Program.cs` uses the copy defined in its own file, so this one is unused |
| `frontend/src/api/tasks.ts`, `frontend/src/pages/TasksPage.tsx` | Fetch client (expects the API on port 5000) and a TanStack Query task page. No `package.json`, `main.tsx` or Vite config |
| `docker-compose.yml` | Postgres 16 on port 5432, database `grokbuildcsharp` |
| `coding-problems/problem-01-api.cs` | Five API-design problem statements, no starter code |
| `examples/` | 114 files. Two have real content: `example-aspnet-minimal-api.cs` and `advanced-ef.ts` (C# in a `.ts` file). The other 112 (`example-aspnet-<topic>-01..08.cs`) share one template whose code filters a `List<object>` and has nothing to do with the topic in the file name. Skip them |

What's missing before the backend can run: there is no `.csproj`, no `appsettings.json` connection string, no migrations, and `Program.cs` has `using grokbuildcsharps.Backend.Data;`, a namespace that exists nowhere in the repo. PHASE2.md section 0 turns these gaps into exercises.
