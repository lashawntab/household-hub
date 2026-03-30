# household-hub

A monorepo of tools for managing household life — built for a real home, not a demo.

## Apps

| App | Status | Description |
|---|---|---|
| `apps/bills` | In progress | Personal bill tracking with shared expense splitting |
| `apps/meals` | Planned | Meal planning with household member food adversities |
| `apps/providers` | Planned | Compare utility providers and track active plans |
| `apps/tasks` | Planned | Personal task inbox — dump anything, get a plan |

## Monorepo structure

```
household-hub/
├── apps/
│   ├── bills/              # Bill tracking and expense splitting
│   ├── meals/              # Meal planning and food adversity tracking
│   ├── providers/          # Utility provider comparisons
│   └── tasks/              # Task inbox and planner
├── infrastructure/
│   ├── docker-compose.yml  # Runs all services locally
│   └── nginx/              # Reverse proxy config
├── shared/                 # Cross-app utilities (kept minimal)
└── docs/
    └── PLAN.md
```

## Getting started

Each app is self-contained. See the README inside each app folder for setup instructions.

To run everything locally:

```bash
cd infrastructure
docker compose up -d
```

## Tech stack

Apps are built independently and may use different stacks. Current choices:

- **bills-api** — Java 21, Spring Boot, GraphQL, PostgreSQL
- **bills-analytics** — Python, FastAPI
- **bills-web** — React, TypeScript, Apollo Client

## Roadmap

See [`docs/PLAN.md`](./docs/PLAN.md) for detailed planning.

## License

[MIT](./LICENSE)