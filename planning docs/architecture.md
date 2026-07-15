# BoutiqueBloom — Architecture (TRD)

> **Reference:** [requirements_outline.md](file:///c:/Users/tmcha/.gemini/antigravity-ide/brain/136692d5-8639-43e2-86ae-19d7887b736d/requirements_outline.md)

---

## 1. System Overview

```
┌─────────────────────────────────────────────────────────┐
│                      Vercel (Free)                      │
│  ┌───────────────────────────────────────────────────┐  │
│  │              Next.js App (App Router)              │  │
│  │  ┌──────────────┐    ┌─────────────────────────┐  │  │
│  │  │  React UI    │    │   API Routes            │  │  │
│  │  │  (Pages)     │───▶│   /api/orders           │  │  │
│  │  │              │    │   /api/customers         │  │  │
│  │  │              │    │   /api/photos/upload     │  │  │
│  │  │              │    │   /api/payments          │  │  │
│  │  └──────────────┘    └────────┬────────────────┘  │  │
│  └───────────────────────────────┼────────────────────┘  │
└──────────────────────────────────┼───────────────────────┘
                                   │
                    ┌──────────────┼──────────────┐
                    │              │              │
               ┌────▼────┐   ┌────▼────┐   ┌────▼────┐
               │  Neon    │   │  R2     │   │NextAuth │
               │ Postgres │   │ (Photos)│   │ (Auth)  │
               │  (Free)  │   │ (Free)  │   │         │
               └──────────┘   └─────────┘   └─────────┘
```

---

## 2. Tech Stack (Decided)

| Layer | Technology | Version |
|-------|------------|---------|
| Framework | Next.js (App Router) | 15.x |
| Language | TypeScript | 5.x |
| ORM | Prisma | 6.x |
| Database | Neon PostgreSQL | Serverless |
| File Storage | Cloudflare R2 | S3-compatible API |
| Auth | NextAuth.js (Auth.js v5) | 5.x |
| Validation | Zod | 3.x |
| Forms | React Hook Form | 7.x |
| Styling | Vanilla CSS | — |
| Hosting | Vercel | Free tier |

---

## 3. Directory Structure

```
boutiquebloom/
├── prisma/
│   └── schema.prisma              # Database schema
├── public/
│   └── icons/                     # PWA icons
├── src/
│   ├── app/
│   │   ├── layout.tsx             # Root layout (Server Component)
│   │   ├── page.tsx               # Dashboard (Server Component)
│   │   ├── login/
│   │   │   └── page.tsx           # Login page
│   │   ├── orders/
│   │   │   ├── page.tsx           # Order list
│   │   │   ├── new/
│   │   │   │   └── page.tsx       # New order form
│   │   │   └── [id]/
│   │   │       └── page.tsx       # Order detail
│   │   ├── customers/
│   │   │   ├── page.tsx           # Customer list
│   │   │   └── [id]/
│   │   │       └── page.tsx       # Customer detail
│   │   └── api/
│   │       ├── auth/
│   │       │   └── [...nextauth]/
│   │       │       └── route.ts   # NextAuth handler
│   │       ├── orders/
│   │       │   ├── route.ts       # GET (list), POST (create)
│   │       │   └── [id]/
│   │       │       └── route.ts   # GET, PATCH, DELETE
│   │       ├── customers/
│   │       │   ├── route.ts       # GET (list/search), POST (create)
│   │       │   └── [id]/
│   │       │       └── route.ts   # GET, PATCH
│   │       ├── payments/
│   │       │   └── route.ts       # POST (record payment)
│   │       └── photos/
│   │           └── upload/
│   │               └── route.ts   # POST (get presigned URL)
│   ├── components/
│   │   ├── ui/                    # Reusable UI primitives
│   │   │   ├── Button.tsx
│   │   │   ├── Input.tsx
│   │   │   ├── Select.tsx
│   │   │   ├── Badge.tsx
│   │   │   ├── Card.tsx
│   │   │   └── Modal.tsx
│   │   ├── OrderForm.tsx          # New/edit order form (Client Component)
│   │   ├── OrderCard.tsx          # Order summary card
│   │   ├── OrderStatusBadge.tsx   # Status pill
│   │   ├── PhotoCapture.tsx       # Camera capture + compress (Client Component)
│   │   ├── CustomerSearch.tsx     # Autocomplete search (Client Component)
│   │   ├── PaymentLog.tsx         # Payment history list
│   │   ├── DashboardStats.tsx     # Dashboard count cards
│   │   └── Navbar.tsx             # App navigation
│   ├── hooks/
│   │   ├── useOrders.ts           # Order CRUD hooks (TanStack Query)
│   │   ├── useCustomers.ts        # Customer hooks
│   │   └── usePhotoUpload.ts      # Photo compress + upload hook
│   ├── lib/
│   │   ├── db.ts                  # Prisma client singleton
│   │   ├── auth.ts                # NextAuth config
│   │   ├── r2.ts                  # R2 client (S3 SDK)
│   │   └── utils.ts               # Shared utilities
│   ├── schemas/
│   │   ├── order.schema.ts        # Zod: order create/update
│   │   ├── customer.schema.ts     # Zod: customer create/update
│   │   └── payment.schema.ts      # Zod: payment record
│   └── types/
│       └── index.ts               # Shared TypeScript types
├── .env.local                     # Environment variables
├── next.config.ts
├── package.json
└── tsconfig.json
```

### Architecture Decisions

| Decision | Choice | Rationale |
|----------|--------|-----------|
| App Router vs Pages Router | App Router | Server Components by default, better data fetching, current standard |
| Separation of concerns | UI / hooks / lib / schemas / types | Per frontend-architecture skill — components don't own data fetching |
| Server vs Client Components | Server by default, Client only for interactivity | Reduce JS bundle, faster page loads on 4G |
| Styling | Vanilla CSS | User wants basic MVP, no framework overhead |

---

## 4. Database Schema (Prisma)

```prisma
// prisma/schema.prisma

datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}

generator client {
  provider = "prisma-client-js"
}

model Customer {
  id        String   @id @default(cuid())
  name      String
  phone     String   @unique
  address   String?
  createdAt DateTime @default(now()) @map("created_at")
  updatedAt DateTime @updatedAt @map("updated_at")
  orders    Order[]

  @@map("customers")
}

model Order {
  id           String      @id @default(cuid())
  orderNumber  String      @unique @map("order_number")
  customerId   String      @map("customer_id")
  customer     Customer    @relation(fields: [customerId], references: [id])
  itemsDesc    String      @map("items_desc")
  numItems     Int         @map("num_items")
  deliveryDate DateTime    @map("delivery_date")
  status       OrderStatus @default(RECEIVED)
  totalAmount  Decimal     @default(0) @map("total_amount") @db.Decimal(10, 2)
  notes        String?
  createdAt    DateTime    @default(now()) @map("created_at")
  updatedAt    DateTime    @updatedAt @map("updated_at")
  photos       OrderPhoto[]
  payments     Payment[]

  @@index([customerId])
  @@index([status])
  @@index([deliveryDate])
  @@map("orders")
}

enum OrderStatus {
  RECEIVED
  IN_PROGRESS
  READY
  DELIVERED
}

model OrderPhoto {
  id         String   @id @default(cuid())
  orderId    String   @map("order_id")
  order      Order    @relation(fields: [orderId], references: [id], onDelete: Cascade)
  fileKey    String   @map("file_key")   // R2 object key
  fileUrl    String   @map("file_url")   // Public/presigned URL
  uploadedAt DateTime @default(now()) @map("uploaded_at")

  @@index([orderId])
  @@map("order_photos")
}

model Payment {
  id       String        @id @default(cuid())
  orderId  String        @map("order_id")
  order    Order         @relation(fields: [orderId], references: [id], onDelete: Cascade)
  amount   Decimal       @db.Decimal(10, 2)
  method   PaymentMethod
  paidAt   DateTime      @default(now()) @map("paid_at")

  @@index([orderId])
  @@map("payments")
}

enum PaymentMethod {
  CASH
  UPI
  CARD
}
```

### Index Strategy

| Index | Purpose |
|-------|---------|
| `orders.customer_id` | Fast lookup: "show orders for this customer" |
| `orders.status` | Dashboard filter: "all pending / ready orders" |
| `orders.delivery_date` | Dashboard: "orders due today / overdue" |
| `order_photos.order_id` | Load photos for an order |
| `payments.order_id` | Load payment history for an order |

### Key Design Decisions

| Decision | Choice | Rationale |
|----------|--------|-----------|
| ID type | `cuid()` | URL-safe, sortable, no sequential guessing |
| Payment status | Derived (sum of payments vs totalAmount) | No stale boolean to sync; always accurate |
| Photo storage | Store R2 key + URL in DB | Key for deletion, URL for display |
| Order number | Auto-generated unique string | Human-readable reference (e.g., `BB-20260715-001`) |
| Column naming | `snake_case` with `@@map` | DB convention, Prisma uses camelCase in code |

---

## 5. API Routes (REST)

All routes are under `/api/` and return consistent JSON:

```typescript
// Success response
{ "data": T, "meta"?: { "total": number, "page": number } }

// Error response
{ "error": { "message": string, "code": string } }
```

### Endpoints

| Method | Route | Purpose | Auth |
|--------|-------|---------|------|
| `POST` | `/api/auth/[...nextauth]` | Login/logout (NextAuth) | Public |
| `GET` | `/api/orders` | List orders (filterable by status, date, customer) | ✅ |
| `POST` | `/api/orders` | Create new order | ✅ |
| `GET` | `/api/orders/[id]` | Get order detail (with photos, payments) | ✅ |
| `PATCH` | `/api/orders/[id]` | Update order (status, details) | ✅ |
| `DELETE` | `/api/orders/[id]` | Delete order | ✅ |
| `GET` | `/api/customers` | List/search customers | ✅ |
| `POST` | `/api/customers` | Create customer | ✅ |
| `GET` | `/api/customers/[id]` | Get customer with order history | ✅ |
| `PATCH` | `/api/customers/[id]` | Update customer | ✅ |
| `POST` | `/api/payments` | Record a payment against an order | ✅ |
| `POST` | `/api/photos/upload` | Get presigned R2 upload URL | ✅ |

### Query Parameters (Orders)

```
GET /api/orders?status=RECEIVED&from=2026-07-01&to=2026-07-15&customer=cuid&page=1&limit=20
```

---

## 6. Photo Upload Flow (Cloudflare R2)

```
┌──────────┐    1. Request presigned URL     ┌──────────────┐
│  Browser  │ ──────────────────────────────▶ │ /api/photos/ │
│ (Camera)  │                                 │   upload     │
│           │ ◀────────────────────────────── │              │
│           │    2. Return { uploadUrl, key }  └──────┬───────┘
│           │                                         │
│           │    3. PUT compressed photo         ┌────▼────┐
│           │ ──────────────────────────────────▶│  R2     │
│           │                                    │ Bucket  │
│           │    4. Save photo record to DB       └─────────┘
│           │ ──────────────────────────────────▶ Neon DB
└──────────┘
```

### R2 Client Setup

```typescript
// src/lib/r2.ts
import { S3Client } from "@aws-sdk/client-s3";

export const r2 = new S3Client({
  region: "auto",
  endpoint: process.env.R2_ENDPOINT,        // https://<account_id>.r2.cloudflarestorage.com
  credentials: {
    accessKeyId: process.env.R2_ACCESS_KEY_ID!,
    secretAccessKey: process.env.R2_SECRET_ACCESS_KEY!,
  },
});

export const R2_BUCKET = process.env.R2_BUCKET_NAME!;
export const R2_PUBLIC_URL = process.env.R2_PUBLIC_URL!; // Public bucket or custom domain
```

### Photo Compression (Client-side)

Before uploading, the browser compresses the photo to ≤ 500 KB using canvas:

```typescript
// src/hooks/usePhotoUpload.ts — compression logic
async function compressImage(file: File, maxSizeKB = 500): Promise<Blob> {
  const img = await createImageBitmap(file);
  const canvas = new OffscreenCanvas(img.width, img.height);
  const ctx = canvas.getContext("2d")!;

  // Scale down if needed (max 1200px wide)
  const scale = Math.min(1, 1200 / img.width);
  canvas.width = img.width * scale;
  canvas.height = img.height * scale;
  ctx.drawImage(img, 0, 0, canvas.width, canvas.height);

  // Reduce quality until under maxSizeKB
  let quality = 0.8;
  let blob = await canvas.convertToBlob({ type: "image/jpeg", quality });
  while (blob.size > maxSizeKB * 1024 && quality > 0.3) {
    quality -= 0.1;
    blob = await canvas.convertToBlob({ type: "image/jpeg", quality });
  }
  return blob;
}
```

---

## 7. Authentication (NextAuth.js)

### Strategy: Credentials Provider (Owner-only MVP)

```typescript
// src/lib/auth.ts
import NextAuth from "next-auth";
import Credentials from "next-auth/providers/credentials";

export const { handlers, signIn, signOut, auth } = NextAuth({
  providers: [
    Credentials({
      credentials: {
        email: { label: "Email", type: "email" },
        password: { label: "Password", type: "password" },
      },
      async authorize(credentials) {
        // MVP: single owner — check against env vars
        if (
          credentials.email === process.env.OWNER_EMAIL &&
          credentials.password === process.env.OWNER_PASSWORD
        ) {
          return { id: "owner", name: "Boutique Owner", email: credentials.email as string };
        }
        return null;
      },
    }),
  ],
  pages: {
    signIn: "/login",
  },
});
```

> [!NOTE]
> For MVP, the owner's email/password is stored in environment variables. When staff access is added (post-MVP), this will migrate to a `User` table with hashed passwords (bcrypt).

---

## 8. Environment Variables

```bash
# .env.local

# Database (Neon)
DATABASE_URL="postgresql://user:pass@ep-xxx.us-east-2.aws.neon.tech/boutiquebloom?sslmode=require"

# Cloudflare R2
R2_ENDPOINT="https://<account_id>.r2.cloudflarestorage.com"
R2_ACCESS_KEY_ID="your_r2_access_key"
R2_SECRET_ACCESS_KEY="your_r2_secret_key"
R2_BUCKET_NAME="boutiquebloom-photos"
R2_PUBLIC_URL="https://photos.boutiquebloom.com"  # or R2 public bucket URL

# Auth (MVP: owner credentials)
OWNER_EMAIL="owner@boutiquebloom.com"
OWNER_PASSWORD="change-this-strong-password"
NEXTAUTH_SECRET="generate-with-openssl-rand-base64-32"
NEXTAUTH_URL="http://localhost:3000"
```

---

## 9. Key Architectural Decisions (ADRs)

### ADR-1: Next.js API Routes vs Separate Backend

| | Next.js API Routes | Separate Express/Fastify |
|---|---|---|
| **Chose** | ✅ | |
| Deployment | Single Vercel deploy | Two services to manage |
| Complexity | Lower | Higher |
| Cost | Free (Vercel) | Need separate hosting |
| Scale ceiling | Serverless (auto-scales) | Manual scaling |

**Rationale:** For an MVP with one user, a separate backend is unnecessary complexity. API routes co-deploy with the frontend on Vercel for free.

---

### ADR-2: Prisma vs Drizzle ORM

| | Prisma | Drizzle |
|---|---|---|
| **Chose** | ✅ | |
| Type safety | Excellent (generated types) | Excellent (schema-as-code) |
| Migrations | Built-in `prisma migrate` | Kit-based |
| AI/vibe coding | Better — more examples, wider adoption | Fewer AI training examples |
| Neon support | First-class | Good |
| Bundle size | Larger | Smaller |

**Rationale:** Prisma has broader AI training data coverage, making vibe coding more reliable. The bundle size trade-off is acceptable for an MVP.

---

### ADR-3: Presigned URL Upload vs Server-side Upload

| | Presigned URL (client → R2) | Server-side (client → API → R2) |
|---|---|---|
| **Chose** | ✅ | |
| Vercel limit | No body size limit | 4.5 MB body limit (free tier) |
| Speed | Faster (direct to R2) | Slower (double hop) |
| Bandwidth | Doesn't count against Vercel | Counts against Vercel bandwidth |

**Rationale:** Vercel free tier has a 4.5 MB request body limit. Presigned URLs bypass this entirely and are faster.

---

### ADR-4: Payment Status — Derived vs Stored

| | Derived (SUM payments vs total) | Stored boolean |
|---|---|---|
| **Chose** | ✅ | |
| Accuracy | Always correct | Can go stale |
| Partial payments | Naturally supported | Needs extra logic |
| Query cost | Slightly more (aggregate) | Simpler query |

**Rationale:** Boutique needs partial payment support. A derived status from the payments table is always accurate and requires no sync logic.

---

## 10. Data Flow Examples

### Create New Order

```
1. Owner opens /orders/new
2. Searches/selects customer (CustomerSearch component)
3. Fills order details (items, delivery date, amount)
4. Captures bag photo (PhotoCapture component)
   → Client compresses to ≤500KB
   → Requests presigned URL from /api/photos/upload
   → Uploads directly to R2
5. Submits form
   → POST /api/orders (with photo key from step 4)
   → Prisma creates Order + OrderPhoto records
   → Redirect to /orders/[id]
```

### Dashboard Load

```
1. Server Component fetches from Prisma directly (no API call needed):
   - COUNT orders WHERE status != DELIVERED
   - COUNT orders WHERE delivery_date <= today AND status != DELIVERED (overdue)
   - COUNT orders WHERE delivery_date = today (due today)
   - SELECT last 10 orders ORDER BY created_at DESC
2. Renders DashboardStats + recent activity
```

---

## 11. Order Number Generation

```typescript
// Format: BB-YYYYMMDD-NNN (e.g., BB-20260715-042)
async function generateOrderNumber(): Promise<string> {
  const today = new Date();
  const dateStr = today.toISOString().slice(0, 10).replace(/-/g, "");
  const prefix = `BB-${dateStr}-`;

  const count = await prisma.order.count({
    where: {
      orderNumber: { startsWith: prefix },
    },
  });

  const seq = String(count + 1).padStart(3, "0");
  return `${prefix}${seq}`;
}
```

---

## 12. Next Steps

After approving this architecture:
1. 🔲 Create `implementation_plan.md` — Phased build roadmap
2. 🔲 Create `design.md` — Basic UI tokens (minimal for MVP)
3. 🔲 Start Phase 1: Project scaffolding + DB setup
