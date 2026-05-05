# .NET Backend Learning Path

A self-paced .NET / ASP.NET Core / Redis / MSSQL backend journey, organized as **8 progressive proof-of-concept apps**. Each POC is its own runnable repo with its own git history; each one introduces new concepts on top of the last.

The full curriculum, ordering, and rationale lives in [`learning-path.md`](./learning-path.md).

---

## Why this exists

I'm a frontend developer learning the .NET backend stack used in a private company API (`api-member`). Rather than cramming theory, the plan is:

1. **Build a small but real POC** that exercises a handful of new concepts end-to-end.
2. **Walk the resulting code** as the textbook — each commit is one teaching step.
3. **Move to the next POC** only when the previous one feels obvious.

After finishing all 8, the goal is to read any controller in `api-member` and recognise it as the same shapes I built myself.

## The 8 POCs

| # | Phase | POC | New concepts | Status |
|---|---|---|---|---|
| 1 | Foundation | **URL Shortener** ([repo](https://github.com/chiehLiu/url-shortener-poc)) | ASP.NET Core, DI lifetimes, layered architecture, cache-aside, Redis `INCR`, `IHostedService`, Docker Compose, Swagger, FluentValidation | ✅ Done |
| 2 | Foundation | **Todo API with Auth** ([repo](https://github.com/chiehLiu/todo-auth-poc)) | JWT (in HTTP-only cookies), BCrypt password hashing, `[Authorize]`, refresh-token rotation, logout-all, user-scoped queries | ✅ Done |
| 3 | Foundation | Notes API with Tests | xUnit, Moq, `WebApplicationFactory`, Testcontainers | ⏳ Planned |
| 4 | Real-world | Expense API w/ Validation & Error Handling | FluentValidation depth, `ProblemDetails` (RFC 7807), global exception middleware, correlation IDs | ⏳ Planned |
| 5 | Real-world | Order + Inventory two-service system | `IHttpClientFactory`, typed clients, Polly retries / circuit breaker | ⏳ Planned |
| 6 | Real-world | Event-driven worker | Redis Pub/Sub or RabbitMQ, idempotency, retry semantics | ⏳ Planned |
| 7 | Operations | Observable API | Serilog structured logging, OpenTelemetry traces/metrics, health checks | ⏳ Planned |
| 8 | Operations | Migrations & Performance | EF/SqlSugar migrations, indexes, explain plans, k6 load testing | ⏳ Planned |

✅ **After Phase 1** → can read api-member and open a simple PR.
✅ **After Phase 2** → can own a feature end-to-end.
✅ **After Phase 3** → can lead features and reason about production.

## Honest timeline

At ~8–10 hrs/week of evenings/weekends:
- Phase 1 alone: ~6 weeks
- All three phases: ~4–6 months

There's no shortcut — most of the growth comes from hours-under-fingertips, not reading.

## Repo layout

```
~/SideProject/dotnet-backend-learning/
├── README.md           ← you are here
├── learning-path.md    ← the curriculum (full reasoning)
├── url-shortener-poc/  ← POC 1 (own git repo, own history, separate GitHub repo)
└── (future POCs as siblings)
```

Each POC is intentionally a **separate git repo** so its commit history reads as a clean teaching narrative on its own.

## Stack used across the path

| Concern | Library / tool |
|---|---|
| Runtime | .NET 10 |
| Web framework | ASP.NET Core Web API |
| ORM | SqlSugar |
| Database | MSSQL (SQL Server 2022 in Docker) |
| Redis client | StackExchange.Redis |
| Validation | FluentValidation |
| Container | Docker Compose / OrbStack |
| API docs | Swashbuckle |

This matches the libraries used in the reference codebase, so concepts transfer 1:1 when contributing back.
