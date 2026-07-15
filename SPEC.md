# Spa Marketplace Platform - Technical Specification

## Project Overview
Multi-tenant spa marketplace platform with spa-managed staff scheduling, hybrid booking (instant + request-to-book), managed realtime, multi-tenant isolation, and MoR TBD.

## Architecture Overview

```
┌─────────────────────────────────────────────────────────────────┐
│                        API Gateway (tRPC)                       │
├─────────────────────────────────────────────────────────────────┤
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐              │
│  │   Public    │  │   Spa Admin │  │   Staff     │              │
│  │   API       │  │   API       │  │   API       │              │
│  └──────┬──────┘  └──────┬──────┘  └──────┬──────┘              │
│         │                │                │                     │
│         └────────┬───────┴────────────────┘                     │
│                  ▼                                             │
│         ┌─────────────────┐                                     │
│         │  tRPC Router    │  (Context: user, spa, role)        │
│         └────────┬────────┘                                     │
│                  │                                             │
│         ┌────────┴────────┐                                     │
│         ▼                 ▼                                     │
│  ┌─────────────┐  ┌─────────────┐                              │
│  │  Services   │  │  Realtime   │                              │
│  │  (Booking,  │  │  (Supabase  │                              │
│  │   Staff,    │  │   Realtime) │                              │
│  │   Payment)  │  │             │                              │
│  └──────┬──────┘  └──────┬──────┘                              │
│         │                │                                      │
│         ▼                ▼                                      │
│  ┌─────────────────────────────────┐                            │
│  │      PostgreSQL (Multi-tenant)  │                            │
│  │  Row Level Security per spa_id  │                            │
│  └─────────────────────────────────┘                            │
└─────────────────────────────────────────────────────────────────┘
```

## Tech Stack

| Layer | Technology |
|-------|------------|
| **Frontend** | Next.js 14 (App Router), React 18, TypeScript, Tailwind CSS |
| **API** | tRPC v11 (type-safe API layer) |
| **Auth** | Clerk (multi-tenant organizations) |
| **Database** | PostgreSQL (Supabase) with Row Level Security |
| **Realtime** | Supabase Realtime (Postgres Changes) |
| **Payments** | MoR TBD (Paddle / Lemon Squeezy / Stripe Connect) |
| **Auth Provider** | Clerk Organizations for multi-tenancy |
| **File Storage** | Supabase Storage / S3 |
| **Email** | Resend / SendGrid |
| **Hosting** | Vercel (Frontend) + Supabase (DB/Realtime/Auth) |
| **Observability** | Sentry, Vercel Analytics, Supabase Logs |

## Database Schema (Multi-tenant with RLS)

```sql
-- Core multi-tenant schema with Row Level Security
-- All tables have spa_id + RLS policies

-- Organizations (Spas) - managed by Clerk Organizations
CREATE TABLE spas (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  clerk_org_id TEXT UNIQUE NOT NULL,
  name TEXT NOT NULL,
  slug TEXT UNIQUE NOT NULL,
  subdomain TEXT UNIQUE,
  settings JSONB DEFAULT '{}',
  branding JSONB DEFAULT '{}',
  moR_account_id TEXT, -- Merchant of Record account ID
  onboarding_completed_at TIMESTAMPTZ,
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- Staff members belonging to a spa
CREATE TABLE staff (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  spa_id UUID REFERENCES spas(id) ON DELETE CASCADE,
  clerk_user_id TEXT, -- linked to Clerk user
  name TEXT NOT NULL,
  email TEXT NOT NULL,
  role TEXT NOT NULL DEFAULT 'therapist', -- therapist, manager, admin
  avatar_url TEXT,
  specialties TEXT[],
  working_hours JSONB DEFAULT '{}', -- { mon: [{start, end}], ... }
  is_active BOOLEAN DEFAULT true,
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- Services offered by spa
CREATE TABLE services (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  spa_id UUID REFERENCES spas(id) ON DELETE CASCADE,
  name TEXT NOT NULL,
  description TEXT,
  duration_minutes INT NOT NULL,
  price_cents INT NOT NULL,
  category TEXT,
  buffer_before_minutes INT DEFAULT 0,
  buffer_after_minutes INT DEFAULT 0,
  requires_approval BOOLEAN DEFAULT FALSE, -- request-to-book
  staff_ids UUID[] DEFAULT '{}', -- which staff can perform
  is_active BOOLEAN DEFAULT true,
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- Staff availability schedules (recurring + overrides)
CREATE TABLE staff_schedules (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  staff_id UUID REFERENCES staff(id) ON DELETE CASCADE,
  spa_id UUID REFERENCES spas(id) ON DELETE CASCADE,
  day_of_week INT NOT NULL, -- 0-6 (Sun-Sat)
  start_time TIME NOT NULL,
  end_time TIME NOT NULL,
  is_recurring BOOLEAN DEFAULT true,
  effective_from DATE,
  effective_until DATE,
  created_at TIMESTAMPTZ DEFAULT NOW()
);

-- Schedule exceptions (time off, special hours)
CREATE TABLE schedule_exceptions (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  staff_id UUID REFERENCES staff(id) ON DELETE CASCADE,
  spa_id UUID REFERENCES spas(id) ON DELETE CASCADE,
  date DATE NOT NULL,
  start_time TIME,
  end_time TIME,
  is_blocked BOOLEAN DEFAULT false, -- true = time off, false = custom hours
  reason TEXT,
  created_at TIMESTAMPTZ DEFAULT NOW()
);

-- Bookings
CREATE TABLE bookings (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  spa_id UUID REFERENCES spas(id) ON DELETE CASCADE,
  service_id UUID REFERENCES services(id),
  staff_id UUID REFERENCES staff(id),
  customer_id UUID REFERENCES customers(id),
  customer_email TEXT NOT NULL,
  customer_name TEXT NOT NULL,
  customer_phone TEXT,
  status TEXT NOT NULL DEFAULT 'pending', -- pending, confirmed, completed, cancelled, no_show
  booking_type TEXT NOT NULL DEFAULT 'instant', -- instant, request
  start_time TIMESTAMPTZ NOT NULL,
  end_time TIMESTAMPTZ NOT NULL,
  price_cents INT NOT NULL,
  payment_intent_id TEXT,
  payment_status TEXT DEFAULT 'pending', -- pending, paid, refunded, failed
  notes TEXT,
  cancellation_reason TEXT,
  cancelled_at TIMESTAMPTZ,
  confirmed_at TIMESTAMPTZ,
  completed_at TIMESTAMPTZ,
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- Customers (public users)
CREATE TABLE customers (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  spa_id UUID REFERENCES spas(id) ON DELETE CASCADE,
  clerk_user_id TEXT UNIQUE,
  email TEXT NOT NULL,
  name TEXT,
  phone TEXT,
  preferences JSONB DEFAULT '{}',
  marketing_consent BOOLEAN DEFAULT false,
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- Payments (webhook records from MoR)
CREATE TABLE payments (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  spa_id UUID REFERENCES spas(id) ON DELETE CASCADE,
  booking_id UUID REFERENCES bookings(id),
  moR_payment_id TEXT NOT NULL,
  amount_cents INT NOT NULL,
  currency TEXT DEFAULT 'USD',
  status TEXT NOT NULL, -- succeeded, failed, refunded
  metadata JSONB DEFAULT '{}',
  created_at TIMESTAMPTZ DEFAULT NOW()
);

-- Availability slots (materialized view for fast queries)
CREATE MATERIALIZED VIEW available_slots AS
SELECT 
  s.spa_id,
  s.id as service_id,
  st.id as staff_id,
  generate_series(
    date_trunc('day', CURRENT_DATE)::timestamptz,
    date_trunc('day', CURRENT_DATE + INTERVAL '90 days')::timestamptz,
    INTERVAL '15 minutes'
  ) as slot_start
FROM services s
JOIN staff st ON st.spa_id = s.spa_id 
  AND (s.staff_ids = '{}' OR st.id = ANY(s.staff_ids))
  AND st.is_active
WHERE s.is_active
  AND s.requires_approval = FALSE; -- instant book only in materialized view

-- RLS Policies
ALTER TABLE spas ENABLE ROW LEVEL SECURITY;
ALTER TABLE staff ENABLE ROW LEVEL SECURITY;
ALTER TABLE services ENABLE ROW LEVEL SECURITY;
ALTER TABLE staff_schedules ENABLE ROW LEVEL SECURITY;
ALTER TABLE schedule_exceptions ENABLE ROW LEVEL SECURITY;
ALTER TABLE bookings ENABLE ROW LEVEL SECURITY;
ALTER TABLE customers ENABLE ROW LEVEL SECURITY;
ALTER TABLE payments ENABLE ROW LEVEL SECURITY;

-- Spa isolation policy
CREATE POLICY spa_isolation ON spas FOR ALL USING (clerk_org_id = current_org_id());
CREATE POLICY spa_isolation ON staff FOR ALL USING (spa_id = current_spa_id());
CREATE POLICY spa_isolation ON services FOR ALL USING (spa_id = current_spa_id());
-- ... repeat for all tables

-- Helper functions
CREATE OR REPLACE FUNCTION current_spa_id() RETURNS UUID AS $$
  SELECT current_setting('app.current_spa_id')::UUID;
$$ LANGUAGE sql STABLE;

CREATE OR REPLACE FUNCTION current_org_id() RETURNS TEXT AS $$
  SELECT current_setting('app.current_org_id');
$$ LANGUAGE sql STABLE;
```

## tRPC Router Structure

```typescript
// server/api/root.ts
export const appRouter = createTRPCRouter({
  // Public API (no auth required)
  public: publicProcedure.router({
    spas: spaPublicRouter,
    services: servicePublicRouter,
    availability: availabilityPublicRouter,
    bookings: bookingPublicRouter,
  }),

  // Authenticated customer API
  customer: protectedProcedure.router({
    bookings: customerBookingRouter,
    profile: customerProfileRouter,
    favorites: customerFavoritesRouter,
  }),

  // Spa Admin API (requires spa membership)
  admin: spaAdminProcedure.router({
    spa: spaAdminRouter,
    staff: staffAdminRouter,
    services: serviceAdminRouter,
    schedules: scheduleAdminRouter,
    bookings: bookingAdminRouter,
    analytics: analyticsRouter,
    payouts: payoutRouter,
  }),

  // Staff API (staff members of a spa)
  staff: staffProcedure.router({
    schedule: staffScheduleRouter,
    bookings: staffBookingRouter,
    profile: staffProfileRouter,
  }),

  // Realtime subscriptions
  realtime: realtimeRouter,
});

// Context creation with multi-tenant isolation
export const createTRPCContext = async (opts: CreateNextContextOptions) => {
  const { userId, orgId } = await auth();
  
  let spaId: string | null = null;
  let role: 'customer' | 'staff' | 'admin' | 'owner' = 'customer';
  
  if (orgId) {
    const spa = await db.spa.findUnique({ where: { clerkOrgId: orgId } });
    spaId = spa?.id ?? null;
    role = getUserRoleInOrg(userId, orgId); // owner, admin, staff
  }
  
  return {
    ...opts,
    userId,
    orgId,
    spaId,
    role,
    db,
  };
};

// Middleware for spa isolation
const spaProcedure = protectedProcedure.use(async ({ ctx, next }) => {
  if (!ctx.spaId) throw new TRPCError({ code: 'FORBIDDEN' });
  return next({ ctx: { ...ctx, spaId: ctx.spaId } });
});
```

## Realtime Architecture (Supabase Realtime)

```typescript
// server/realtime/channels.ts
export const realtimeChannels = {
  // Spa admin: new bookings, cancellations, schedule changes
  spaAdmin: (spaId: string) => `spa:${spaId}:admin`,
  
  // Staff: their own bookings, schedule changes
  staff: (staffId: string) => `staff:${staffId}:bookings`,
  
  // Customer: their booking status updates
  customer: (customerId: string) => `customer:${customerId}:bookings`,
  
  // Public availability (debounced)
  availability: (spaId: string, serviceId: string, date: string) => 
    `availability:${spaId}:${serviceId}:${date}`,
};

// Database changes → Realtime broadcasts
// Supabase handles Postgres Changes -> WebSocket broadcast

// Client subscription example
const useBookingUpdates = (bookingId: string) => {
  const channel = useSupabaseChannel(`booking:${bookingId}`, {
    event: 'UPDATE',
    schema: 'public',
    table: 'bookings',
    filter: `id=eq.${bookingId}`,
  });
  
  return useQuery({ queryKey: ['booking', bookingId], ... });
};
```

## Booking Flow (Hybrid Model)

```
CUSTOMER BOOKING FLOW (Instant Book)
┌─────────┐   ┌──────────┐   ┌─────────┐   ┌──────────┐   ┌─────────┐
│ Select  │──▶│ Check    │──▶│ Create  │──▶│ Process  │──▶│ Confirm │
│ Service │   │ Real-time│   │ Pending │   │ Payment  │   │ Booking │
│ & Time  │   │ Availability            │ (MoR)    │   │         │
└─────────┘   └──────────┘   └─────────┘   └──────────┘   └─────────┘
                                             │
                                             ▼
                                    ┌──────────────┐
                                    │ Webhook:     │
                                    │ payment_     │
                                    │ succeeded    │
                                    └──────────────┘

CUSTOMER BOOKING FLOW (Request-to-Book)
┌─────────┐   ┌──────────┐   ┌──────────┐   ┌──────────┐   ┌─────────┐
│ Select  │──▶│ Create   │──▶│ Notify   │──▶│ Spa      │──▶│ Confirm │
│ Service │   │ Request  │   │ Staff/   │   │ Approves │   │ & Pay   │
│ & Time  │   │ (pending)│   │ Admin    │   │ /Declines│   │         │
└─────────┘   └──────────┘   └──────────┘   └──────────┘   └─────────┘
                                              │
                                              ▼
                                    ┌──────────────┐
                                    │ If declined: │
                                    │ Release slot │
                                    │ Notify cust  │
                                    └──────────────┘
```

## Staff Scheduling (Spa-Managed)

```typescript
// Staff manages their own weekly schedule + exceptions
interface StaffSchedule {
  recurring: {
    dayOfWeek: 0-6;
    startTime: string; // "09:00"
    endTime: string;   // "17:00"
  }[];
  exceptions: {
    date: string; // "2024-12-25"
    type: 'blocked' | 'custom_hours';
    startTime?: string;
    endTime?: string;
    reason?: string;
  }[];
}

// Availability calculation (server-side)
function calculateAvailableSlots(
  spaId: string,
  serviceId: string,
  date: Date,
  staffId?: string
): TimeSlot[] {
  // 1. Get service duration + buffers
  // 2. Get staff schedules for that day
  // 3. Apply exceptions
  // 4. Subtract existing bookings
  // 5. Return 15-min slots where staff available
}
```

## Payment Integration (MoR - TBD)

```typescript
// lib/payments/provider.ts
interface PaymentProvider {
  createPaymentIntent(params: PaymentParams): Promise<PaymentIntent>;
  handleWebhook(payload: any, signature: string): Promise<WebhookResult>;
  createRefund(paymentId: string, amount?: number): Promise<Refund>;
  createConnectedAccount(spa: Spa): Promise<ConnectedAccount>;
  getPayouts(spaId: string): Promise<Payout[]>;
}

// Provider implementations: PaddleProvider, LemonSqueezyProvider, StripeConnectProvider
```

## Frontend Structure (Next.js 14 App Router)

```
app/
├── (public)/
│   ├── [spaSlug]/
│   │   ├── page.tsx              # Spa landing page
│   │   ├── services/page.tsx     # Service listing
│   │   ├── booking/
│   │   │   ├── [serviceId]/page.tsx
│   │   │   └── confirm/page.tsx
│   │   └── login/page.tsx
│   └── layout.tsx
├── (customer)/
│   ├── dashboard/page.tsx
│   ├── bookings/page.tsx
│   └── profile/page.tsx
├── (spa-admin)/
│   ├── [spaSlug]/
│   │   ├── dashboard/page.tsx
│   │   ├── staff/page.tsx
│   │   ├── services/page.tsx
│   │   ├── schedule/page.tsx
│   │   ├── bookings/page.tsx
│   │   ├── analytics/page.tsx
│   │   └── settings/page.tsx
│   └── layout.tsx
└── (staff)/
    ├── schedule/page.tsx
    ├── bookings/page.tsx
    └── profile/page.tsx

components/
├── ui/                    # shadcn/ui components
├── booking/               # Booking flow components
├── calendar/              # Availability calendar
├── spa-admin/             # Admin dashboard components
└── realtime/              # Realtime hooks/components
```

## API Endpoints (Webhooks)

```
POST /api/webhooks/clerk          # User/org sync
POST /api/webhooks/payments       # MoR payment webhooks
POST /api/webhooks/supabase       # Realtime triggers (if needed)
GET  /api/health                  # Health check
```

## Environment Variables

```env
# Auth
CLERK_PUBLISHABLE_KEY=
CLERK_SECRET_KEY=
CLERK_WEBHOOK_SECRET=

# Database
DATABASE_URL=
SUPABASE_URL=
SUPABASE_SERVICE_ROLE_KEY=
SUPABASE_ANON_KEY=

# Realtime
SUPABASE_REALTIME_URL=

# Payments (TBD based on MoR choice)
PAYMENT_PROVIDER=  # paddle | lemon-squeezy | stripe-connect
PADDLE_API_KEY=
PADDLE_WEBHOOK_SECRET=
# or LEMON_SQUEEZY_API_KEY=
# or STRIPE_SECRET_KEY=

# Email
RESEND_API_KEY=
EMAIL_FROM=

# App
NEXT_PUBLIC_APP_URL=
NEXT_PUBLIC_APP_NAME=
```

## Deployment Architecture

```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│   Vercel    │────▶│   Supabase  │────▶│  PostgreSQL │
│  (Next.js)  │     │  (Auth/DB/  │     │  (Multi-    │
│             │     │  Realtime)  │     │   tenant)   │
└─────────────┘     └─────────────┘     └─────────────┘
                           │
                    ┌──────┴──────┐
                    ▼             ▼
              ┌──────────┐  ┌──────────┐
              │  Clerk   │  │  MoR     │
              │  (Auth)  │  │  (Pay)   │
              └──────────┘  └──────────┘
```

## Development Phases

### Phase 1: Foundation (Week 1-2)
- [ ] Next.js + tRPC + Clerk + Supabase setup
- [ ] Multi-tenant database schema with RLS
- [ ] Spa onboarding flow (Clerk Org → Spa profile)
- [ ] Basic auth contexts (public, customer, staff, admin)

### Phase 2: Core Booking (Week 3-4)
- [ ] Service CRUD (spa admin)
- [ ] Staff management + schedules
- [ ] Availability calculation engine
- [ ] Public booking flow (instant + request)
- [ ] Realtime booking updates

### Phase 3: Payments (Week 5-6)
- [ ] MoR provider selection & integration
- [ ] Payment intent creation
- [ ] Webhook handling (success, refund, dispute)
- [ ] Spa payouts / connected accounts

### Phase 4: Staff & Admin (Week 7-8)
- [ ] Staff portal (schedule, bookings)
- [ ] Admin dashboard (analytics, settings)
- [ ] Notification system (email, in-app)
- [ ] Customer portal (history, rebook)

### Phase 5: Polish & Launch (Week 9-10)
- [ ] SEO / public spa pages
- [ ] Testing (unit, integration, e2e)
- [ ] Monitoring & alerting
- [ ] Documentation

## Key Technical Decisions

| Decision | Choice | Rationale |
|----------|--------|-----------|
| Multi-tenancy | PostgreSQL RLS + Clerk Orgs | Row-level security enforced at DB level |
| API | tRPC | End-to-end type safety, great DX |
| Realtime | Supabase Realtime | Built on Postgres, no separate WS server |
| Auth | Clerk Organizations | Battle-tested multi-tenant auth |
| Payments | TBD (MoR) | Handles tax/compliance globally |
| Frontend | Next.js 14 App Router | React Server Components, streaming |
| Styling | Tailwind + shadcn/ui | Fast development, consistent design |

## Open Questions

1. **MoR Provider**: Paddle Billing, Lemon Squeezy, or Stripe Connect?
2. **Staff Calendar Sync**: Google/Outlook calendar integration needed?
3. **Multi-location Spas**: Single spa = single location, or support chains?
4. **Membership/Subscriptions**: Recurring memberships or packages?
5. **Gift Cards**: Digital gift card support?
6. **Waitlist**: Waitlist for fully booked slots?
7. **Reviews**: Post-booking review system?
8. **Mobile App**: React Native wrapper needed?

---

*This spec is a living document. Update as decisions are made.*
