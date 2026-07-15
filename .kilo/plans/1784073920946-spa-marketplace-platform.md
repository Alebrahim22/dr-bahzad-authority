# Spa Marketplace Platform - Implementation Plan

## Project Overview
Multi-tenant luxury spa marketplace with spa-managed staff scheduling, hybrid booking (instant + request-to-book), managed realtime (Supabase), multi-tenant isolation via RLS, MoR TBD (Paddle/Lemon Squeezy).

## Tech Stack
- **Frontend**: Next.js 14 (App Router), React 18, TypeScript, Tailwind CSS
- **API**: tRPC v11 (type-safe)
- **Auth**: Clerk Organizations (multi-tenant)
- **Database**: PostgreSQL (Supabase) with Row Level Security
- **Realtime**: Supabase Realtime (Postgres Changes)
- **Payments**: MoR TBD (Paddle / Lemon Squeezy)
- **Hosting**: Vercel + Supabase

---

## Phase 1: Foundation (Week 1-2)

### 1.1 Project Setup
- [ ] Initialize Next.js 14 + TypeScript + Tailwind
- [ ] Configure tRPC with React Query integration
- [ ] Set up Clerk with Organizations
- [ ] Configure Supabase project (DB, Auth, Realtime, Storage)
- [ ] Add ESLint, Prettier, Husky, TypeScript strict mode

### 1.2 Database Schema & RLS
- [ ] Create all tables (spas, staff, services, schedules, exceptions, bookings, customers, payments)
- [ ] Enable RLS on all tables with `spa_id` isolation policies
- [ ] Create helper functions: `current_spa_id()`, `current_org_id()`
- [ ] Create materialized view `available_slots` for fast availability queries
- [ ] Set up Supabase Realtime publications for bookings, schedules, availability

### 1.3 Auth & Multi-tenancy Context
- [ ] tRPC context: extract `userId`, `orgId`, `spaId`, `role` from Clerk
- [ ] Middleware: `spaProcedure` (requires spa membership), `adminProcedure`, `staffProcedure`, `customerProcedure`
- [ ] Clerk webhook handlers: org created → create spa record, user invited → link staff

---

## Phase 2: Public Booking Flow (Week 2-3)

### 2.1 Spa Discovery & Service Catalog
- [ ] Public API: list spas, search/filter by location, category
- [ ] Public API: spa detail with services, staff, hours
- [ ] Real-time availability API using materialized view + schedule exceptions
- [ ] Frontend: spa marketplace page, spa detail page, service selection

### 2.2 Booking Engine (Hybrid)
- [ ] **Instant Book Flow**: Select slot → Create pending booking → Payment → Confirm
- [ ] **Request-to-Book Flow**: Select slot → Create request → Notify staff → Approve/Decline → Payment → Confirm
- [ ] Slot locking during payment (5-min hold via Redis/DB)
- [ ] Customer booking management (view, cancel, reschedule)

### 2.3 Payments Integration (MoR TBD)
- [ ] Abstract payment provider interface
- [ ] Implement Paddle OR Lemon Squeezy checkout sessions
- [ ] Webhook handlers: payment succeeded/failed/refunded
- [ ] Split payments: platform fee + spa payout (via MoR)
- [ ] Booking status sync from payment webhooks

---

## Phase 3: Spa Admin Dashboard (Week 3-4)

### 3.1 Spa Onboarding
- [ ] Onboarding wizard: business details, services, staff, hours, payout account
- [ ] Connect MoR account (Paddle Connect / Lemon Squeezy Connect)
- [ ] Branding customization (logo, colors, subdomain)

### 3.2 Service & Staff Management
- [ ] CRUD for services (duration, price, category, approval mode, staff assignment)
- [ ] CRUD for staff (role, specialties, avatar)
- [ ] Staff schedule editor: recurring weekly + date exceptions (time off / custom hours)
- [ ] Drag-and-drop weekly schedule UI

### 3.3 Booking Management
- [ ] Dashboard: today's schedule, upcoming, past
- [ ] Request-to-book queue: approve/decline with notes
- [ ] Manual booking creation (walk-ins, phone)
- [ ] Check-in / complete / no-show workflows
- [ ] Customer communication (email/SMS via Resend)

### 3.4 Analytics & Payouts
- [ ] Revenue dashboard (daily/weekly/monthly)
- [ ] Booking conversion funnel
- [ ] Staff utilization
- [ ] Payout history & pending balance

---

## Phase 4: Staff Portal (Week 4)

### 4.1 Staff Authentication
- [ ] Staff invitation flow (Clerk org invite → staff record)
- [ ] Staff-specific dashboard (own schedule, bookings)

### 4.2 Staff Features
- [ ] Personal schedule management (view-only or self-edit per spa settings)
- [ ] Upcoming appointments with customer details
- [ ] Check-in customers, mark complete/no-show
- [ ] Push notifications for new bookings (via Supabase Realtime)

---

## Phase 5: Customer Portal (Week 4-5)

### 5.1 Account & History
- [ ] Customer login (Clerk) → link to customer profile
- [ ] Booking history, upcoming appointments
- [ ] Rebooking with one click

### 5.2 Preferences & Notifications
- [ ] Favorite spas/services
- [ ] Notification preferences (email, SMS, push)
-   - Booking confirmations
-   - Reminders (24h, 2h)
-   - Staff changes

---

## Phase 6: Realtime & Polish (Week 5)

### 6.1 Realtime Features
- [ ] Admin: live booking updates (new, cancelled, modified)
- [ ] Staff: live schedule changes
- [ ] Customer: booking status updates
- [ ] Public availability: debounced refresh (30s)

### 6.2 Platform Admin
- [ ] Super-admin dashboard: all spas, revenue, disputes
- [ ] Spa moderation (suspend, verify)
- [ ] Platform analytics

### 6.3 Testing & Deployment
- [ ] Unit tests (tRPC procedures, booking logic)
- [ ] E2E tests (Playwright): booking flows, admin workflows
- [ ] Load test availability API
- [ ] Deploy to Vercel + Supabase production
- [ ] Configure custom domains for spas

---

## Key Technical Decisions

| Decision | Choice | Rationale |
|----------|--------|-----------|
| Multi-tenancy | RLS + `spa_id` on all tables | Single DB, strong isolation, simple queries |
| Auth | Clerk Organizations | Built-in org management, SSO, invites |
| Realtime | Supabase Realtime | Zero-infra, Postgres Changes → WebSocket |
| Payments | MoR (TBD) | Handles tax, payouts, compliance globally |
| Scheduling | Recurring + exceptions | Flexible for spa staff patterns |
| Booking | Hybrid (instant + request) | Accommodates different spa preferences |

---

## Database Schema Summary

```
spas (clerk_org_id, settings, branding, moR_account_id)
staff (spa_id, clerk_user_id, role, working_hours, specialties)
services (spa_id, duration, price, requires_approval, staff_ids)
staff_schedules (staff_id, spa_id, day_of_week, start, end, recurring)
schedule_exceptions (staff_id, date, blocked/custom_hours)
bookings (spa_id, service_id, staff_id, customer_id, status, type, times, payment)
customers (spa_id, clerk_user_id, preferences)
payments (spa_id, booking_id, moR_payment_id, amount, status)
available_slots (materialized view, refreshed via cron)
```

---

## Risks & Mitigations

| Risk | Mitigation |
|------|------------|
| MoR decision pending | Abstract payment interface; implement Paddle first (better B2B) |
| Realtime scale | Supabase handles 10k+ concurrent; use presence for staff only |
| Double-bookings | DB-level unique constraint on (staff_id, start_time) + slot locking |
| Timezone complexity | Store all times UTC; convert in UI per spa timezone |
| Staff schedule conflicts | Validate on save; show conflicts in UI |

---

## Success Criteria (MVP Launch)

- [ ] 3+ pilot spas onboarded and taking bookings
- [ ] End-to-end booking flow (instant + request) working
- [ ] Payments processed, payouts to spas via MoR
- [ ] Realtime updates on all dashboards
- [ ] <200ms p95 availability API response
- [ ] Zero data leakage between spas (RLS verified)
- [ ] Custom subdomains working for spas

---

## Open Questions

1. **MoR Provider**: Paddle vs Lemon Squeezy? (Decide before Phase 2.3)
2. **SMS Provider**: Twilio vs Plivo vs Supabase? (For booking reminders)
3. **Calendar Sync**: Google/Outlook sync for staff? (Post-MVP)
4. **Mobile App**: React Native wrapper or PWA? (Post-MVP)