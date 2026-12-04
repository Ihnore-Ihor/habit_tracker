# Harmony — Habit, Sleep & Mood Analytics Platform

> ASP.NET Core 9 + PostgreSQL 15 backend with a React SPA. Users log habits, sleep and mood; analysts study aggregated behaviour; content managers turn analyst proposals into catalog changes. An event-driven gamification engine rewards streaks and combos.

**Status:** 🟡 Finished **local MVP** — runs end-to-end on a dev machine (Docker Postgres + `dotnet run` + Vite). Not deployed, no automated test suite yet.

[TODO: 45s GIF — log in as a User → tick 2 habits on the Dashboard → open Achievements and show progress bars moving after the outbox tick (~2 s)]

---

## 1. Context & Problem

Most habit trackers are a checklist with a streak counter. Harmony was built to explore the data side of the problem:

- **Mood is not a 1–10 slider.** Mood is recorded on the PAD model (Pleasure, Arousal, Dominance, each −5…+5), several times a day, and condensed into a daily summary in the database.
- **Sleep is a time interval, not a number.** Sleep logs are `tstzrange`s that must never overlap, and a rule-based planner generates a multi-day sleep plan from the user's profile and sleep debt.
- **The catalog should improve from data.** Three roles form a loop: *Users* generate data → *Analysts* see aggregated stats and file proposals → *Content Managers* approve or reject them and edit the catalog.
- **Rewards must not break writes.** Gamification runs asynchronously, so a failing achievement rule can never roll back a user's habit log.

## 2. Architecture

```mermaid
flowchart LR
    subgraph Client["React 19 SPA (Vite)"]
        UI["Role-based pages<br/>User · Analyst · Content Manager"]
    end

    subgraph API["ASP.NET Core 9 Web API"]
        C["Controllers<br/>(JWT + role policies)"]
        S["Application services<br/>Habits · Sleep · Affect · Catalog"]
        A["AnalyticsService<br/>(read side, raw SQL → DTO)"]
        OW["OutboxWriter"]
        D["OutboxDispatcher<br/>(BackgroundService, PeriodicTimer)"]
        G["GamificationService<br/>13 IAchievementEvaluator strategies"]
    end

    subgraph DB["PostgreSQL 15"]
        T[("Tables<br/>+ native enums")]
        OB[("outbox_messages")]
        TR["Triggers & PL/pgSQL<br/>streaks · soft delete · affect centroid"]
        V["Views + 4 materialized views"]
    end

    UI -- "Axios + Bearer JWT" --> C
    C --> S
    C --> A
    S -- "same SaveChangesAsync" --> T
    S --> OW --> OB
    D -- "poll every 2 s, batch 100" --> OB
    D --> G -- "UserAchievement progress" --> T
    T --- TR
    A -- "SqlQueryRaw&lt;T&gt;" --> V
```

**Write path:** a controller calls a service → the service saves the entity *and* an outbox row in one `SaveChangesAsync` → PostgreSQL triggers update streak counters → the `OutboxDispatcherService` picks the event up and routes it to the matching achievement evaluators.

**Read path:** analytics endpoints skip the entity model and read pre-aggregated SQL views straight into DTOs (CQRS-lite).

[TODO: screenshot — Swagger UI with the controller list expanded (Auth, UserHabit, Sleep, Affect, Analytics, AnalystDashboard, ContentManager, Awards)]

### Code layout

```
BackendProject/HabitTracker/HabitTracker/
├── Domain/          # 13 entities, value objects (ScheduleRule, SleepPlan), domain events, read models
├── Application/     # services, DTOs, gamification engine (13 evaluators)
├── Infrastructure/  # JWT, transactional outbox, DI extensions
├── Data/            # AppDbContext, seeder, SqlScripts/01…10 (+ Down_* rollbacks)
├── Migrations/      # EF Core migrations, some of which apply the raw SQL scripts
└── Controllers/     # thin HTTP layer
FrontendProject/     # React 19 + Vite + Tailwind SPA
```

A longer onboarding guide (request lifecycle, domain workflows, how-to recipes) lives in [`README_ARCHITECTURE.md`](README_ARCHITECTURE.md).

## 3. Key Technical Decisions

| Decision | Why | Where |
|---|---|---|
| **Transactional Outbox** instead of calling gamification inline | Removes the dual-write problem: the habit log and its domain event commit atomically. Failed events retry up to 5 times; unknown or undeserialisable events are marked as poison instead of blocking the queue. | `Infrastructure/Outbox/` |
| **Strategy pattern for achievements** | One `IAchievementEvaluator` per `ConditionKey`, collected from DI into a dictionary. A new achievement type is one class and one registration. 11 of 13 evaluators are active; `PERFECT_DAY_STREAK` and `ANY_X_HABITS_STREAK` are deliberate no-ops until a backing SQL view exists. | `Application/Gamification/` |
| **Overlap protection in the database, not in C#** | `EXCLUDE USING gist (user_id WITH =, tstzrange(sleep_start, sleep_end, '[)') WITH &&)` makes overlapping sleep logs impossible even under concurrent requests. | `SqlScripts/01_Extensions_and_Indexes.sql` |
| **Daily mood summary in PL/pgSQL** | `fn_calculate_daily_affect_centroid` computes a time-weighted centroid (trapezoidal AUC over the awake window) plus a Peak-End score per PAD axis, next to the data. | `SqlScripts/02_Functions.sql` |
| **Streaks maintained by triggers + functions** | `trg_on_habit_execution` updates the streak on insert; `fn_calc_current_streak` / `fn_calc_longest_streak` and `sp_resync_streaks()` rebuild them after bulk imports. | `SqlScripts/02, 07, 09, 10` |
| **CQRS-lite analytics** | Four views (`vw_user_daily_summary`, `vw_user_habit_stats`, `vw_user_category_balance`, `vw_user_correlations`) and four materialized views for global stats, achievement rarity, proposal impact and sleep-plan effectiveness. Each MV has a unique index for `REFRESH … CONCURRENTLY`. | `SqlScripts/04, 05` |
| **PostgreSQL-native enums** | `frequency_type`, `proposal_status`, `condition_key` are real Postgres enums mapped via `NpgsqlDataSourceBuilder.MapEnum<T>()`. | `Program.cs` |
| **Soft delete by trigger** | `trg_soft_delete` turns `DELETE` into `IsArchived = true` for catalog tables, so history and analytics stay intact. | `SqlScripts/03_Triggers.sql` |
| **Reversible raw SQL** | Every `NN_*.sql` script has a matching `Down_NN_*.sql`, applied through EF migrations. | `Data/SqlScripts/` |
| **Role-based access via JWT claims** | HS256 tokens carry `sub` and `role`; catalog writes need `ContentManager`, the analyst dashboard needs `Analyst`. User IDs come from the token, never from the request body. | `Infrastructure/Authentication/`, `Controllers/` |

[TODO: screenshot — psql or DBeaver: `INSERT` of an overlapping sleep log failing with the `no_overlapping_sleep` constraint error]

[TODO: screenshot — Analyst dashboard: global habit stats + "sleep plan effectiveness" (adherent vs non-adherent cohorts)]

[TODO: screenshot — Affect view with the 3D PAD space and a day's mood readings]

## 4. Tech Stack

| Layer | Technology |
|---|---|
| Backend | C# 13, .NET 9, ASP.NET Core Web API, EF Core 9 |
| Database | PostgreSQL 15 (`btree_gist`, GiST `EXCLUDE`, GIN on `TEXT[]`, JSONB, PL/pgSQL, materialized views, native enums) |
| Driver | `Npgsql.EntityFrameworkCore.PostgreSQL` 9.0.3 |
| Auth | JWT Bearer (HS256), `BCrypt.Net-Next` password hashing |
| API docs | Swashbuckle / OpenAPI |
| Frontend | React 19, Vite 7, React Router 7, Tailwind CSS 3, Axios, Framer Motion |
| Infra (local) | Docker Compose (PostgreSQL service) |

## 5. Project Status

**Local MVP — complete, not deployed.**

Working:
- Registration / login, three roles with separate landing pages.
- Habit catalog, subscriptions with schedule rules, habit execution logging, streaks.
- Sleep profile, sleep logs, rule-based multi-day sleep plan with sleep-debt tracking.
- PAD mood entries with context tags and daily centroid.
- Personal analytics, analyst dashboard, proposal workflow, content-manager catalog CRUD.
- Gamification via outbox (11 active achievement strategies).
- Seeder that imports sample users from CSV and generates a 30-day history.

Known gaps:
- No automated tests yet.
- `sp_daily_streak_maintenance()` exists, but nothing schedules it nightly (needs `pg_cron` or a hosted job).
- Outbox dispatcher assumes a single instance (the code documents the `FOR UPDATE SKIP LOCKED` upgrade path).
- Two achievement evaluators are stubs (see §3).
- `docker-compose.yml` mounts `./init-db`, which isn't in the repo; Docker creates an empty folder and it has no effect.

## 6. Running Locally

**Prerequisites:** .NET 9 SDK, Node.js 20+, Docker, `dotnet-ef` (`dotnet tool install --global dotnet-ef`).

```bash
# 1. PostgreSQL (from repo root)
docker compose up -d

# 2. Backend
cd BackendProject/HabitTracker/HabitTracker
dotnet user-secrets init
dotnet user-secrets set "Jwt:Secret" "$(openssl rand -base64 48)"
dotnet ef database update      # EF migrations + raw SQL scripts
dotnet run --launch-profile https   # API + Swagger at https://localhost:7152/swagger

# 3. Frontend (new terminal)
cd FrontendProject
cp .env.example .env           # VITE_API_BASE_URL=https://localhost:7152
npm install
npm run dev                    # http://localhost:5173
```

The first run seeds the catalog, sample users and history, then refreshes the materialized views. More detail: [`BackendProject/README.md`](BackendProject/README.md).

[TODO: screenshot — terminal after `dotnet run` showing `[Seeder] CSV import complete …` and `OutboxDispatcherService started — polling every 00:00:02`]
