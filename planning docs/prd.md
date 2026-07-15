# BoutiqueBloom — MVP Requirements Outline

> **Source Documents:** [snehaja botique problem.docx](file:///c:/Study/real%20world%20projects/BotiqueBloom/snehaja%20botique%20problem.docx) (problem & research) + [req_docs_for_botique.md](file:///c:/Study/real%20world%20projects/BotiqueBloom/req_docs_for_botique.md) (vibe coding framework)

---

## 1. Problem Statement

A boutique in India handles ~50 bags/day and ~20 customers/day with ~30 employees. Currently, order tracking (bag intake, clothes details, delivery dates, payments, status) is done manually. There is no digital system for:
- Recording bag orders with photos
- Tracking delivery dates and order status
- Managing customer records
- Tracking payments
- Getting an overview of daily operations

**Goal:** Build a basic digital order management system that the **boutique owner** can use immediately, with staff access added later.

---

## 2. User Persona (MVP)

| Persona | Description | Access Level |
|---------|-------------|--------------|
| **Boutique Owner** | Primary user. Manages all operations — intake bags, track orders, view dashboard | Full access (single user for MVP) |
| *Staff (Post-MVP)* | *Employees who handle bag intake and status updates* | *Role-based access — future scope* |
| *Customers (Post-MVP)* | *Can check order status online* | *Read-only status view — future scope* |

---

## 3. MVP Features (MoSCoW)

### MUST Have (MVP v1)

#### F1: Bag/Order Registration
- Create a new order with: customer name, phone, number of items, item descriptions, delivery date, notes
- Link order to existing customer or create new customer inline
- Auto-generate order ID / job card number
- Set initial status: "Received"

#### F2: Photo Capture & Upload
- Capture 1 photo per bag via device camera (mobile browser)
- Auto-compress to ~300–500 KB before upload
- Photo linked to the order record
- View photo from order detail page

#### F3: Customer Management
- Add new customer (name, phone, address — optional)
- Search customers by name or phone
- View customer history (past orders)
- No duplicate customers (phone-based dedup)

#### F4: Delivery Date Tracking & Status Updates
- Each order has a delivery date (set at creation)
- Order statuses: `Received → In Progress → Ready → Delivered`
- Owner can update status manually
- Visual indicator for overdue orders (past delivery date, not yet delivered)

#### F5: Payment Tracking
- Record payment status per order: `Unpaid / Partial / Paid`
- Record amount received vs total amount
- Simple payment log (date, amount, method — cash/UPI/card)

#### F6: Dashboard Overview
- Today's summary: new orders, orders due today, overdue orders
- Quick counts: total pending, total ready for pickup
- Recent activity feed (last 10 actions)

### SHOULD Have (v1.1)
- SMS/WhatsApp notification link (manual `wa.me/` link generation)
- Basic search/filter across all orders (by status, date range, customer)
- Print/share job card (simple receipt format)

### COULD Have (v2+)
- Employee login & role-based access
- Customer-facing order status page
- WhatsApp Business API integration
- Reports & analytics (daily/weekly/monthly revenue, order volume)
- Bulk status updates
- Barcode/QR on job cards

### WON'T Have (Out of Scope)
- Inventory management
- E-commerce / online ordering
- POS (Point of Sale) integration
- Multi-branch support
- Accounting / GST integration

---

## 4. Tech Stack Recommendation

> [!IMPORTANT]
> **Stack: Next.js + Neon PostgreSQL + Cloudflare R2** — all on free tiers.
> More setup work than a managed backend, but ₹0 monthly cost and production-grade from day one. No migration needed later.

| Layer | Technology | Free Tier Limits | Why |
|-------|------------|-------------------|-----|
| **Frontend** | Next.js (React) | — | Modern, PWA-capable, great AI/vibe coding support |
| **Backend API** | Next.js API Routes | — | Co-located with frontend, no separate server |
| **Database** | Neon PostgreSQL | 0.5 GB storage, 100 CU-hours/mo | Production-grade Postgres, scales when needed |
| **ORM** | Prisma | — | Type-safe DB queries, easy schema migrations |
| **File Storage** | Cloudflare R2 | 10 GB storage, 1M writes, 10M reads/mo | ~13–22 months of compressed bag photos free |
| **Auth** | NextAuth.js | — | Simple credentials auth for owner login |
| **Hosting** | Vercel (free tier) | 100 GB bandwidth/mo | Zero-config Next.js deployment |

### Cost Estimate
| Item | Monthly Cost |
|------|--------------|
| Neon database | ₹0 (free tier) |
| Cloudflare R2 storage | ₹0 (free tier for ~13–22 months) |
| Vercel hosting | ₹0 (free tier) |
| Domain (optional) | ₹70–125/mo (₹800–1500/year) |
| **Total** | **₹0 – ₹125/mo** |

---

## 5. Data Model (Simplified)

```
┌──────────────┐       ┌──────────────────┐       ┌──────────────┐
│  Customers   │       │     Orders       │       │   Payments   │
├──────────────┤       ├──────────────────┤       ├──────────────┤
│ id           │──┐    │ id               │──┐    │ id           │
│ name         │  │    │ customer_id (FK) │  │    │ order_id(FK) │
│ phone (uniq) │  ├───→│ order_number     │  ├───→│ amount       │
│ address      │       │ items_desc       │       │ method       │
│ created_at   │       │ num_items        │       │ paid_at      │
└──────────────┘       │ delivery_date    │       └──────────────┘
                       │ status           │
                       │ total_amount     │       ┌──────────────┐
                       │ photo_url        │       │  OrderPhotos │
                       │ notes            │       ├──────────────┤
                       │ created_at       │       │ id           │
                       │ updated_at       │──────→│ order_id(FK) │
                       └──────────────────┘       │ file_url     │
                                                  │ uploaded_at  │
                                                  └──────────────┘
```

**Status enum:** `received` | `in_progress` | `ready` | `delivered`  
**Payment status:** Derived from sum of payments vs `total_amount`

---

## 6. Key Screens (MVP)

| Screen | Purpose | Key Elements |
|--------|---------|--------------|
| **Dashboard** | Daily overview | Today's counts, overdue alerts, recent activity |
| **New Order** | Create bag order | Form: customer search/add, items, delivery date, photo capture, amount |
| **Order List** | Browse/search orders | Filterable table with status badges, search by customer/date |
| **Order Detail** | View/edit single order | All order info, photo, payment log, status update buttons |
| **Customer List** | Browse customers | Searchable list with order count |
| **Customer Detail** | View customer + history | Contact info, past orders |

---

## 7. Non-Functional Requirements

| Requirement | Specification |
|-------------|---------------|
| **Platform** | Mobile-first web app (responsive, works on phone browser) |
| **Offline** | Not required for MVP |
| **Performance** | Pages load < 2s on 4G |
| **Photo Size** | Auto-compress to ≤ 500 KB |
| **Auth** | Single owner login (email + password via NextAuth.js) |
| **Language** | English UI (localization not in MVP) |
| **Data Volume** | ~50 orders/day, ~20 customers/day |
| **Browser Support** | Chrome, Safari (mobile), Edge |

---

## 8. Constraints & Risks

| Risk | Impact | Mitigation |
|------|--------|------------|
| Photo storage fills up | Can't add new bag photos | Compress to 300KB; monitor usage; migrate to R2 if needed |
| Neon free tier limits | 0.5GB DB may fill after ~2 years | Monitor usage; upgrade to paid ($19/mo) when needed |
| Owner not tech-savvy | Won't use the app | Mobile-first design, minimal clicks, large buttons |
| R2 upload complexity | Presigned URLs needed for direct upload | Abstract behind API route; well-documented pattern |

---

## 9. Documents to Create (per Vibe Coding Framework)

Based on [req_docs_for_botique.md](file:///c:/Study/real%20world%20projects/BotiqueBloom/req_docs_for_botique.md), these documents should be created next:

| # | Document | File | Status | Purpose |
|---|----------|------|--------|---------|
| 1 | **PRD** | `prd.md` | ⬅️ This document serves as the PRD | North star, MVP features, out-of-scope |
| 2 | **TRD / Architecture** | `architecture.md` | 🔲 Next | Tech stack, schemas, directory structure, APIs |
| 3 | **Implementation Plan** | `implementation_plan.md` | 🔲 After TRD | Phased build roadmap |
| 4 | **Design & Patterns** | `design.md` | 🔲 After plan | UI tokens, coding conventions (basic for MVP) |
| 5 | **Daily Manager** | `task_today.md` | 🔲 During build | Per-session 2-hour goals |
| 6 | **Audit** | `audit.md` | 🔲 After first build | Codebase self-correction checks |

---

## 10. Suggested Next Steps

1. ✅ **Requirements Outline** — You are here
2. 🔲 **Review & approve** this requirements outline
3. 🔲 **Create `architecture.md`** — Tech stack details, PocketBase schema, directory structure
4. 🔲 **Create `implementation_plan.md`** — Phased build plan (Phase 1: PocketBase setup + data model, Phase 2: Order CRUD, Phase 3: Photos, Phase 4: Dashboard)
5. 🔲 **Create `design.md`** — Basic design tokens (keep minimal per your "basic MVP" constraint)
6. 🔲 **Start building** — Execute Phase 1
