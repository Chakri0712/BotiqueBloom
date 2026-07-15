# BoutiqueBloom — Implementation Plan

> **Reference:** [requirements_outline.md](file:///c:/Users/tmcha/.gemini/antigravity-ide/brain/136692d5-8639-43e2-86ae-19d7887b736d/requirements_outline.md) · [architecture.md](file:///c:/Users/tmcha/.gemini/antigravity-ide/brain/136692d5-8639-43e2-86ae-19d7887b736d/architecture.md)

---

## Build Order

```
Phase 1 → 2 → 3 → 4 → 5 → 6 → 7
  ↓       ↓     ↓     ↓     ↓     ↓     ↓
Scaffold  Auth  Customers Orders Photos Payments Dashboard
```

> [!IMPORTANT]
> **Rule:** Execute one phase at a time. Verify each phase works before starting the next. Point AI to this file and say "Execute Phase N."

---

## Phase 1: Project Scaffold + Database

**Goal:** Next.js app running locally with Prisma connected to Neon.

- [ ] Initialize Next.js project with TypeScript, App Router, Vanilla CSS
- [ ] Install dependencies: `prisma`, `@prisma/client`, `zod`, `react-hook-form`
- [ ] Create Prisma schema with all 4 models (Customer, Order, OrderPhoto, Payment) + enums
- [ ] Configure Neon connection string in `.env.local`
- [ ] Run `prisma migrate dev` — verify tables exist in Neon
- [ ] Create `src/lib/db.ts` — Prisma client singleton
- [ ] Create basic root layout with placeholder nav
- [ ] Create `src/app/page.tsx` — placeholder "BoutiqueBloom" home page

**Verify:** `npm run dev` → app loads at localhost:3000, Prisma Studio shows empty tables (`npx prisma studio`)

**Pre-requisites:** User must have a Neon account + project created with connection string ready.

---

## Phase 2: Authentication

**Goal:** Owner can log in; unauthenticated users are redirected to login page.

- [ ] Install `next-auth@beta` (Auth.js v5)
- [ ] Create `src/lib/auth.ts` — NextAuth config with Credentials provider (owner email/password from env vars)
- [ ] Create `src/app/api/auth/[...nextauth]/route.ts` — NextAuth handler
- [ ] Create `src/app/login/page.tsx` — simple login form (email + password)
- [ ] Add middleware (`middleware.ts`) to protect all routes except `/login` and `/api/auth`
- [ ] Add `OWNER_EMAIL`, `OWNER_PASSWORD`, `NEXTAUTH_SECRET` to `.env.local`
- [ ] Add sign-out button in navbar

**Verify:** Visit any page → redirected to `/login` → login with owner credentials → see home page → sign out → back to `/login`

---

## Phase 3: Customer Management

**Goal:** Owner can add, search, and view customers.

- [ ] Create `src/schemas/customer.schema.ts` — Zod validation (name required, phone unique, address optional)
- [ ] Create `src/app/api/customers/route.ts` — `GET` (list + search by name/phone), `POST` (create)
- [ ] Create `src/app/api/customers/[id]/route.ts` — `GET` (detail with orders), `PATCH` (update)
- [ ] Create `src/app/customers/page.tsx` — customer list with search bar
- [ ] Create `src/app/customers/[id]/page.tsx` — customer detail (info + order history placeholder)
- [ ] Create `src/components/CustomerSearch.tsx` — reusable autocomplete for order form (used in Phase 4)
- [ ] Handle duplicate phone error gracefully in UI

**Verify:** Add 3 customers → search by name → search by phone → view customer detail → edit customer phone → verify no duplicate phones allowed

---

## Phase 4: Order CRUD (Core Feature)

**Goal:** Owner can create, view, list, and update orders with status tracking.

- [ ] Create `src/schemas/order.schema.ts` — Zod validation
- [ ] Create order number generator utility (`BB-YYYYMMDD-NNN` format)
- [ ] Create `src/app/api/orders/route.ts` — `GET` (list with filters: status, date range, customer), `POST` (create)
- [ ] Create `src/app/api/orders/[id]/route.ts` — `GET` (detail with photos + payments), `PATCH` (update status/details), `DELETE`
- [ ] Create `src/components/OrderForm.tsx` — new order form (Client Component)
  - Customer search/select (uses CustomerSearch from Phase 3)
  - Items description, num items, delivery date, total amount, notes
  - Photo placeholder (wired in Phase 5)
- [ ] Create `src/components/OrderStatusBadge.tsx` — colored status pill
- [ ] Create `src/app/orders/page.tsx` — order list with status filter tabs and date filter
- [ ] Create `src/app/orders/new/page.tsx` — new order page (wraps OrderForm)
- [ ] Create `src/app/orders/[id]/page.tsx` — order detail (all info, status update buttons, payment placeholder)
- [ ] Add overdue visual indicator (red highlight if past delivery date and not delivered)
- [ ] Wire up customer detail page to show real order history

**Verify:** Create 5 orders with different statuses → filter by status → filter by date → update status from Received → In Progress → Ready → Delivered → verify overdue indicator on a past-due order → view order in customer detail

---

## Phase 5: Photo Capture & Upload

**Goal:** Owner can take a bag photo from phone camera, auto-compressed and uploaded to R2.

- [ ] Install `@aws-sdk/client-s3` and `@aws-sdk/s3-request-presigner`
- [ ] Create Cloudflare R2 bucket (`boutiquebloom-photos`)
- [ ] Create `src/lib/r2.ts` — S3 client pointing to R2
- [ ] Create `src/app/api/photos/upload/route.ts` — returns presigned PUT URL + object key
- [ ] Create `src/hooks/usePhotoUpload.ts` — compress image client-side (≤500KB) + upload via presigned URL
- [ ] Create `src/components/PhotoCapture.tsx` — camera button, preview thumbnail, upload progress
- [ ] Wire PhotoCapture into OrderForm (Phase 4) — save photo key with order
- [ ] Display photo on order detail page
- [ ] Add R2 env vars to `.env.local`

**Verify:** Create new order → tap camera → take photo → see preview (compressed) → submit order → view order detail → photo displays correctly → check R2 bucket has the file

**Pre-requisites:** User must have Cloudflare account + R2 bucket created with API credentials ready.

---

## Phase 6: Payment Tracking

**Goal:** Owner can record payments against orders, see payment status (unpaid/partial/paid).

- [ ] Create `src/schemas/payment.schema.ts` — Zod validation (amount > 0, method enum)
- [ ] Create `src/app/api/payments/route.ts` — `POST` (record payment linked to order)
- [ ] Create `src/components/PaymentLog.tsx` — list of payments for an order + "Add Payment" form
- [ ] Derive payment status in order detail: compare SUM(payments) vs totalAmount
- [ ] Show payment status badge on order list (Unpaid / Partial / Paid)
- [ ] Wire PaymentLog into order detail page

**Verify:** Create order with ₹1000 total → add ₹500 payment (cash) → status shows "Partial" → add ₹500 payment (UPI) → status shows "Paid" → verify on order list

---

## Phase 7: Dashboard + Polish

**Goal:** Dashboard with today's overview. Basic navigation polish.

- [ ] Create `src/components/DashboardStats.tsx` — stat cards (new today, due today, overdue, pending)
- [ ] Build `src/app/page.tsx` (dashboard) as Server Component — fetch counts directly from Prisma
- [ ] Add recent orders list (last 10) on dashboard
- [ ] Add quick-action buttons: "New Order", "Search Orders"
- [ ] Polish Navbar — active link indicator, mobile-friendly hamburger menu
- [ ] Add loading states (skeleton/spinner) for all pages
- [ ] Add error handling: toast/alert on API failures
- [ ] Mobile-responsive: test all pages at 375px width
- [ ] Add `<title>` tags and basic meta for each page

**Verify:** Dashboard shows correct counts → create a new order → dashboard updates → all pages work on mobile (375px) → navigation works smoothly → error states display properly

---

## Post-MVP Backlog (Not in this plan)

| Feature | Phase | Dependency |
|---------|-------|------------|
| WhatsApp notification link | v1.1 | None |
| Order search/filter improvements | v1.1 | None |
| Print job card | v1.1 | None |
| Staff login & roles | v2 | User table + role-based middleware |
| Customer status page | v2 | Public routes |
| WhatsApp Business API | v2 | API subscription |
| Reports & analytics | v2 | Charting library |

---

## Estimated Effort

| Phase | Estimated Time |
|-------|---------------|
| Phase 1: Scaffold + DB | ~30 min |
| Phase 2: Auth | ~30 min |
| Phase 3: Customers | ~45 min |
| Phase 4: Orders (Core) | ~90 min |
| Phase 5: Photos | ~60 min |
| Phase 6: Payments | ~45 min |
| Phase 7: Dashboard + Polish | ~60 min |
| **Total** | **~6 hours** (~3–4 sessions) |

> [!TIP]
> Each phase is designed as a ~30–90 min vibe coding session. Start a fresh AI session for each phase and point it to this file + `architecture.md`.
