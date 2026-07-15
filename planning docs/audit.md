# BoutiqueBloom — Audit Checklist

> **Purpose:** Self-correction prompt. Run this audit after completing each phase or when something feels off.  
> **How to use:** Tell the AI: "Read `audit.md` and run the audit against the current codebase."

---

## 🔍 Structural Audit

Compare the current codebase against `architecture.md`:

- [ ] **Directory structure** matches the defined layout in architecture.md §3
- [ ] **All planned files exist** in the correct locations
- [ ] **No unexpected files** created outside the defined structure
- [ ] **Prisma schema** matches the schema in architecture.md §4
- [ ] **API routes** match the endpoint table in architecture.md §5
- [ ] **Environment variables** all defined in `.env.local` per architecture.md §8

---

## ✅ Feature Completeness

Compare against `implementation_plan.md` for the current phase:

- [ ] All tasks for the current phase are checked off
- [ ] Verification criteria for the current phase all pass
- [ ] No tasks from future phases were accidentally started
- [ ] No features from the "WON'T Have" list in `prd.md` were added

---

## 🧹 Code Quality

- [ ] **No hardcoded values** — colors, strings, URLs use design tokens / env vars / constants
- [ ] **Zod schemas exist** for all API inputs (per architecture.md — schemas/ folder)
- [ ] **Error handling** — API routes return consistent error format `{ error: { message, code } }`
- [ ] **Loading states** — pages show skeleton/spinner while fetching
- [ ] **TypeScript** — no `any` types, strict mode enabled
- [ ] **Components follow separation of concerns** — UI doesn't own data fetching (uses hooks)

---

## 📱 Mobile-First Check

- [ ] All pages tested at 375px width
- [ ] Tap targets are ≥ 44px height
- [ ] Forms are single-column on mobile
- [ ] No horizontal scroll on any page
- [ ] Text is readable without zooming (≥ 14px body)

---

## 🎨 Design Consistency

Compare against `design.md`:

- [ ] Colors match the token palette (no ad-hoc hex values)
- [ ] Typography uses Inter font with defined scale
- [ ] Status badges use the correct color mapping
- [ ] Spacing follows the defined scale (4/8/16/24/32px)
- [ ] Cards, buttons, inputs match component tokens

---

## 🔐 Security Check

- [ ] Auth middleware protects all routes except `/login` and `/api/auth`
- [ ] API routes validate input with Zod before processing
- [ ] No secrets in client-side code (all secrets in env vars, server-only)
- [ ] Presigned URLs expire within reasonable time (e.g., 5 minutes)
- [ ] Owner credentials not hardcoded in source code

---

## 📊 Performance Check

- [ ] Server Components used by default (client only where needed)
- [ ] Photos compressed to ≤ 500KB before upload
- [ ] No unnecessary re-renders (React DevTools check)
- [ ] Database queries use indexed columns for filtering
- [ ] No N+1 query patterns (use Prisma `include` properly)

---

## 🐛 Common Issues to Watch

| Issue | Where to Check | Fix |
|-------|---------------|-----|
| Prisma client not singleton | `src/lib/db.ts` | Use global pattern for dev mode |
| Missing `"use client"` | Interactive components | Add directive to components with state/effects |
| R2 CORS errors | Browser console | Configure R2 bucket CORS policy |
| NextAuth session not available | Protected pages | Check middleware matcher config |
| Order number collision | High-traffic creation | Use transaction for generate + create |

---

## How to Run This Audit

```
1. Read this file
2. For each section, check the current codebase
3. Mark items [x] if passing, leave [ ] if failing
4. For failing items:
   a. Identify the specific file/line causing the issue
   b. Fix it
   c. Re-verify
5. Report: "Audit complete. X/Y items passing. Issues: [list]"
```
