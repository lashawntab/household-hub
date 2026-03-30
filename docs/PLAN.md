# PLAN `household-hub`

This file tracks progress across all phases and modules.
Each checkbox maps to one or more commits. Check off as you ship.

---

## Project setup & planning

- [x] Set up GitHub repo and branch strategy
- [x] Name the repository `household-hub`
- [x] Define monorepo folder structure (`apps/`, `infrastructure/`, `shared/`, `docs/`)
- [x] Write root `README.md`
- [ ] Define UX flows for each app
- [ ] Create wireframes
- [ ] Set up linting, Prettier, Husky (per app)
- [ ] Create `.env.example` files (per app)

---

## Apps

### Bills and expense splitting (`apps/bills`)

Personal bill tracking with shared expense splitting between two people.
Not a joint finances tool — each person owns their own bills, splitting is opt-in per bill.

#### Architecture decisions (done)
- [x] Name app folder `bills`
- [x] Define data model: `users`, `bills`, `bill_splits`, `payments`
- [x] Document architecture in `apps/bills/ARCHITECTURE.md`
- [x] Choose stack: Java 21 + Spring Boot, GraphQL, PostgreSQL, Python + FastAPI, React + Apollo

#### Phase 1 — Spring Boot foundation
- [x] Generate project via start.spring.io
- [x] Configure Docker Compose for PostgreSQL 16
- [x] Configure `application.properties` (Flyway, JPA, datasource)
- [ ] Write Flyway migration `V1__create_schema.sql` (users, bills, bill_splits, payments)
- [ ] Seed two users and one sample bill with 50/50 split
- [ ] Create `Bill` entity with JPA annotations
- [ ] Create `BillRepository` extending `JpaRepository`
- [ ] Create `BillService` with `getAllBills()`
- [ ] Create `BillController` with `GET /api/bills`
- [ ] Verify endpoint returns seeded data from DB

#### Phase 2 — GraphQL layer
- [ ] Add `graphql-java` and `graphql-spring-boot-starter` dependencies
- [ ] Define GraphQL schema: `Bill`, `BillSplit`, `Payment`, `User`, `UserBalance`
- [ ] Write resolvers for `bills` and `bill` queries
- [ ] Write resolver for `settlement` computed query
- [ ] Verify queries work in Apollo Studio or GraphiQL

#### Phase 3 — React frontend
- [ ] Scaffold React app with TypeScript and Tailwind (`bills-web`)
- [ ] Configure Apollo Client pointing at GraphQL endpoint
- [ ] Build bill list view
- [ ] Build add-bill form (name, amount, due day, category, split percentage)
- [ ] Build payment entry form
- [ ] Full round trip: UI → GraphQL → DB

#### Phase 4 — Python analytics service
- [ ] Scaffold FastAPI app (`bills-analytics`)
- [ ] Connect to same PostgreSQL DB
- [ ] `GET /analytics/summary` — monthly spend totals
- [ ] `GET /analytics/settlement` — live balance per user
- [ ] `GET /analytics/trends` — spend by category over time
- [ ] `GET /analytics/forecast` — next month estimate
- [ ] `GET /analytics/export/csv` — full payment history
- [ ] Render charts in React frontend from analytics data

#### Phase 5 — Notifications and recurrence
- [ ] Add `@Scheduled` Spring Boot jobs for due-date detection
- [ ] Recurrence expansion logic (monthly bill → upcoming due dates)
- [ ] In-app notification or email alert on due dates
- [ ] Support `MONTHLY`, `ANNUAL`, and `ONE_TIME` recurrence types

#### Features (ongoing)
- [ ] Personal bills (private, not split)
- [ ] Shared bills with configurable split percentage
- [ ] Mark bill as paid per user independently
- [ ] Settlement view — who owes whom and how much
- [ ] Monthly summary per user
- [ ] Receipt or file attachments (optional)
- [ ] Reminder system

---

### Utility providers (`apps/providers`)

Compare utility providers (electricity, internet, etc.) and track active plans.

- [ ] Define data model and architecture
- [ ] Choose tech stack
- [ ] Create vendor categories (electricity, internet, gas, etc.)
- [ ] Provider list and comparison UI
- [ ] Store contract details per provider
- [ ] Select and track active provider
- [ ] Comparison history
- [ ] Notes and ratings per provider
- [ ] Optional: import or scrape pricing data

---

### Meal planning (`apps/meals`)

Household meal planning with member food adversity tracking.

- [ ] Define data model and architecture
- [ ] Choose tech stack
- [ ] Weekly meal calendar UI
- [ ] Add meal (name, ingredients, notes)
- [ ] Assign meals to dates and household members
- [ ] Meal history tracking
- [ ] Food adversities per member (allergies, intolerances, dislikes)
- [ ] Warn when assigning meals with conflicts
- [ ] Optional: recipe links
- [ ] Optional: random meal generator
- [ ] Optional: grocery list integration
- [ ] Optional: export adversity summary

---

### AI task inbox (`apps/tasks`)

Dump anything in natural language — the app categorizes, prioritizes, and generates a weekly plan.
Accounts for big tasks, small tasks, recurring habits (workouts, vitamins, water), and hard deadlines.
Daily plan derived from the weekly plan with notifications throughout the day.

- [ ] Define data model and architecture
- [ ] Choose tech stack
- [ ] Natural language task entry (Claude API)
- [ ] AI categorization and urgency inference
- [ ] Weekly plan generation
- [ ] Daily plan breakdown from weekly plan
- [ ] Recurring habit support (daily, weekly)
- [ ] Hard deadline support
- [ ] Daily notifications and check-ins
- [ ] Progress summary across all tasks
- [ ] Replan on demand when priorities shift

---

## Shared infrastructure

- [ ] Root `docker-compose.yml` — runs all services and one Postgres instance with per-app databases
- [ ] nginx reverse proxy config routing `/bills`, `/meals`, `/providers`, `/tasks`
- [ ] Shared database init script (creates `bills_db`, `meals_db`, `providers_db`, `tasks_db`)
- [ ] Shared TypeScript types (if needed across frontends — keep minimal)

---

## Authentication

Planned as a shared concern once multiple apps are live.

- [ ] Decide approach: shared auth service vs per-app
- [ ] Google OAuth login
- [ ] Passkey support via WebAuthn (Face ID, Touch ID)
- [ ] Session and token handling
- [ ] Route protection
- [ ] Optional: invite flow for second household member
- [ ] Optional: fallback local-only mode

---

## Developer experience

- [ ] Seed scripts for dev data (per app)
- [ ] Unit tests — Java (JUnit + Mockito), Python (pytest), React (Vitest)
- [ ] Integration tests (Playwright or Cypress)
- [ ] API docs — GraphQL schema auto-docs + FastAPI Swagger
- [ ] Pre-commit hooks (Husky or per-language equivalent)

---

## Deployment

- [ ] Containerize each service (Dockerfiles)
- [ ] Set up production database (Railway or Supabase)
- [ ] Deploy apps (Render, Railway, or VPS)
- [ ] CI/CD via GitHub Actions (test → build → deploy)
- [ ] Configure production environment variables
- [ ] Custom domain (optional)
- [ ] Monitoring and error logging (Sentry or similar)