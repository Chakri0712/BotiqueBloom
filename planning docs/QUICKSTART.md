# BoutiqueBloom — Quick Start Guide

> **What is this?** Instructions for starting a coding session with ANY AI tool (Antigravity, Cursor, OpenCode, Claude, ChatGPT, Copilot, etc.)

---

## Your 6 Documents

```
boutiquebloom/
├── prd.md                  ← 1. WHAT to build (requirements, features, scope)
├── architecture.md         ← 2. HOW it's built (tech stack, schema, APIs, directory)
├── implementation_plan.md  ← 3. BUILD ORDER (7 phases, step-by-step)
├── design.md               ← 4. HOW IT LOOKS (colors, fonts, spacing, components)
├── task_today.md            ← 5. WHAT TO DO NOW (current session's tasks)
└── audit.md                ← 6. DID WE DO IT RIGHT? (post-phase checklist)
```

---

## How to Start a Session

### Step 1: Update `task_today.md`

Before opening any AI tool, edit `task_today.md`:
- Set today's date
- Set the current phase (check `implementation_plan.md` for where you left off)
- List the specific tasks for this session

### Step 2: Feed Context to the AI

**Copy-paste this prompt template** at the start of your session:

```
I'm building BoutiqueBloom — a boutique order management system.

Read these files to understand the project:
1. @prd.md — requirements and features
2. @architecture.md — tech stack, database schema, API routes
3. @implementation_plan.md — phased build plan
4. @design.md — UI design tokens
5. @task_today.md — what to build RIGHT NOW

Execute the tasks in task_today.md. Follow the architecture 
and design docs strictly. Do not add features outside the PRD.
```

> **Note:** Replace `@filename` with whatever syntax your AI tool uses to attach files. Some tools use `@`, some need you to paste the content, some let you drag files in.

### Step 3: Work Through the Tasks

The AI will execute the tasks from `task_today.md`. As each task completes:
- Mark it `[x]` in `task_today.md`
- Run the verification check listed in `implementation_plan.md`

### Step 4: Run the Audit (End of Phase)

When you finish a phase, tell the AI:

```
Read audit.md and run the audit against the current codebase.
Compare to architecture.md and implementation_plan.md.
What is missing or built wrong?
```

### Step 5: Update for Next Session

At the end of your session:
- Update `task_today.md` with the next phase's tasks
- Add any session notes (decisions, issues, changes)
- Mark completed phases in `implementation_plan.md` with `[x]`

---

## Tool-Specific Tips

### Antigravity / Gemini (this tool)
```
Read @prd.md, @architecture.md, @implementation_plan.md, @design.md, @task_today.md
Execute the tasks in task_today.md for the current phase.
```

### Cursor
- Open all 5 docs in tabs (Cursor reads open files as context)
- Or use `@file` to reference: `@prd.md @architecture.md`
- Use Composer mode for multi-file changes

### OpenCode / Claude CLI
```
cat prd.md architecture.md implementation_plan.md design.md task_today.md | opencode
```
Or paste the content directly into the prompt.

### ChatGPT / Claude Web
- Upload all 5 files as attachments
- Use the prompt template from Step 2

### GitHub Copilot (VS Code)
- Use `#file:prd.md #file:architecture.md` syntax in chat
- Or open files in tabs — Copilot reads open files

---

## Phase Checklist (Track Your Progress)

Copy this to track which phases are done:

- [ ] **Phase 1:** Project Scaffold + Database → `npm run dev` works + Prisma tables exist
- [ ] **Phase 2:** Authentication → Login/logout works, routes protected
- [ ] **Phase 3:** Customer Management → Add/search/view customers
- [ ] **Phase 4:** Order CRUD → Create/list/update orders with status
- [ ] **Phase 5:** Photo Capture & Upload → Camera → compress → R2 → display
- [ ] **Phase 6:** Payment Tracking → Record payments, derived status
- [ ] **Phase 7:** Dashboard + Polish → Stats, mobile responsive, loading states

---

## If Something Goes Wrong

Tell the AI:

```
Read audit.md. Analyze the current codebase.
Compare it to architecture.md and implementation_plan.md.
What is missing or built wrong? Fix the issues.
```

---

## Key Rules for Any AI Tool

1. **One phase at a time** — never ask it to "build the whole app"
2. **Verify before moving on** — run the verification step at the end of each phase
3. **Don't let AI add features** — if it suggests something not in `prd.md`, say no
4. **Update task_today.md** — keep it current so any fresh session knows where you are
5. **Run the audit** — after each phase, use `audit.md` to catch mistakes
