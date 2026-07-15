# BoutiqueBloom — Today's Task

> **Updated:** 2026-07-16  
> **Session Goal:** Phase 1 — Project Scaffold + Database Setup  
> **Time Budget:** ~30 minutes  
> **Reference Docs:** [architecture.md](file:///c:/Study/real%20world%20projects/BotiqueBloom/architecture.md) · [implementation_plan.md](file:///c:/Study/real%20world%20projects/BotiqueBloom/implementation_plan.md)

---

## 🎯 What to Build This Session

Initialize the Next.js project with TypeScript and connect it to Neon PostgreSQL via Prisma.

### Tasks

- [ ] Initialize Next.js (App Router, TypeScript, Vanilla CSS)
- [ ] Install deps: `prisma`, `@prisma/client`, `zod`, `react-hook-form`
- [ ] Create Prisma schema — 4 models: Customer, Order, OrderPhoto, Payment + enums
- [ ] Add `DATABASE_URL` to `.env.local`
- [ ] Run `prisma migrate dev` — verify tables in Neon
- [ ] Create `src/lib/db.ts` — Prisma singleton
- [ ] Create root layout with placeholder nav
- [ ] Create home page placeholder

### Done When

- [ ] `npm run dev` → app loads at localhost:3000
- [ ] `npx prisma studio` → shows 4 empty tables

---

## 📌 Context for AI

If starting a fresh AI session, point it to these files:
1. `prd.md` — What we're building (requirements)
2. `architecture.md` — How it's built (tech stack, schema, APIs)
3. `implementation_plan.md` — Current phase and next steps
4. `design.md` — UI tokens and visual rules
5. **This file** — What to do RIGHT NOW

---

## 📝 Session Notes

*(Add notes during the session — decisions made, issues hit, changes from plan)*

---

## ⏭️ Next Session

Phase 2: Authentication (NextAuth.js owner login)
