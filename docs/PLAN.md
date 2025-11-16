# PLAN `household-hub`

This file tracks progress across all phases and modules.

## Project Setup & Planning

- [x] Set up GitHub repo & branch strategy
- [x] Name the repository `household-hub`
- [ ] Define UX flows for each module
- [ ] Create wireframes
- [ ] Choose tech stack and document why each was selected
- [ ] Define folder structure
- [ ] Initialize project (Next.js + Tailwind)
- [ ] Set up linting, Prettier, Husky
- [ ] Create `.env.example` file

## Core Modules

### Authentication (`/modules/authentication`)

- [ ] Set up module folder and routing
- [ ] Add login via Google OAuth
- [ ] Add passkey support via WebAuthn (Face ID, Touch ID, etc.)
- [ ] Create account-to-member linking (identify who is using the app)
- [ ] Secure session and token handling
- [ ] Logout and session timeout
- [ ] Protect routes and sensitive UI components
- [ ] Optional: fallback local-only (non-auth) mode
- [ ] Optional: invite flow for new household members

### Bills Management (`/modules/bills`)
- [ ] Set up module folder and route
- [ ] Bill entry form
- [ ] Mark bill as paid/unpaid
- [ ] Support recurring bills
- [ ] Auto-generate bills monthly
- [ ] Monthly summary:
  - [ ] Total amount
  - [ ] Split calculation
  - [ ] Who owes whom
- [ ] Settle-up transfers and logging
- [ ] Receipt/file attachments (optional)
- [ ] Reminder system

### Vendor Comparison (`/modules/vendors`)
- [ ] Set up module folder and route
- [ ] Create vendor categories (electricity, internet, etc.)
- [ ] Provider list and comparison UI
- [ ] Store contract details per provider
- [ ] Select active provider
- [ ] Comparison history
- [ ] Notes or ratings
- [ ] Scrape or import pricing data

### Meal Planning (`/modules/meals`)
- [ ] Set up module folder and route
- [ ] Weekly meal calendar UI
- [ ] Add meal (name, ingredients, notes)
- [ ] Assign meals to specific dates
- [ ] Assign who’s cooking or eating
- [ ] Meal history tracking
- [ ] Optional: Recipe links
- [ ] Optional: Random meal generator
- [ ] Optional: Grocery list integration
- [ ] Add/edit/remove food adversities (allergies, intolerances, dislikes) for user
- [ ] Support for custom adversity types
- [ ] Display food adversities in meal planning UI
- [ ] Warn when assigning meals with conflicts
- [ ] Optional: Export/print adversity summary for household

### Members (`/modules/members`)
- [ ] Add/edit/remove household members (adults, minors, pets)
- [ ] Store member metadata (name, type, avatar, etc.)
- [ ] Assign members to bills, meals, chores
- [ ] Flag members who are app users (with privileges)
- [ ] Identify the current app user
- [ ] Store user-specific preferences (theme, name, etc.)
- [ ] Render initials/avatars across UI
- [ ] Optional: Member types or roles (`admin`, `member`, `child`, `pet`)
- [ ] Optional: Future support for login/authentication

### Dashboard (`/modules/dashboard`)
- [ ] Create unified dashboard layout
- [ ] Display:
  - [ ] Current month's bills
  - [ ] Weekly meals
  - [ ] Current provider info
  - [ ] Member activity (optional)
- [ ] Add filters (month, category, member)
- [ ] Add visual summaries or charts
- [ ] Add quick action shortcuts (e.g. "Add Bill", "Settle Up")

---

## Developer Experience

- [ ] Shared components folder (`/shared/components`)
- [ ] Shared hooks and utilities (`/shared/hooks`)
- [ ] Add database schema (Prisma)
- [ ] Add seed script for dev data
- [ ] Add unit tests (Jest)
- [ ] Add integration tests (Playwright/Cypress)
- [ ] Add API docs (Swagger or Markdown)

## Deployment

- [ ] Set up database in production (Supabase/Railway)
- [ ] Deploy app (Vercel or Netlify)
- [ ] Set up CI/CD (GitHub Actions, Vercel preview)
- [ ] Configure environment variables
- [ ] Add custom domain (optional)
- [ ] Monitoring & error logging (Sentry, LogRocket, etc.)


