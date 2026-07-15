# 6 Essential Documents for Vibe Coding

Structuring Context for AI Development

While the term "vibe coding" suggests you can just type a loose prompt and watch an
app build itself, the reality is that AI context windows get messy fast. Without strict
guardrails, coding agents will hallucinate, over-engineer, or simply forget your original
goal. To keep the AI focused, developers use a "file system" of context documents. 

## 1. Product Requirements Document (PRD)

**The File:** prd.md

**The Purpose:** Your North Star. It defines exactly what the app is, the target audience, the
core problem it solves, and the MVP features.

**Why AI needs it:** AI models are notorious people-pleasers. If you casually mention a
tangential idea mid-session, the AI will immediately try to build it, often breaking your core
loop. Your PRD explicitly lists what is Out of Scope to prevent feature creep.

## 2. Technical Requirements Document (TRD)

**The File:** architecture.md (or trd. md)

**The Purpose:** The technical blueprint. It dictates your tech stack, database schemas,
directory structure, data models, and external APIs.

**Why AI needs it:** Left to its own devices, an AI might mix three different state management
libraries or write inconsistent database calls. This document forces the AI to stick to your
chosen infrastructure.

<!-- PageBreak -->

## 3. The Implementation Plan

**The File:** implementation_plan.md

**The Purpose:** Translates your PRD and TRD into a step-by-step roadmap.

**Why AI needs it:** You should never ask an AI to "build the app" all at once. The
implementation plan breaks the project into tiny, sequential phases (e.g., Phase 1: Auth,
Phase 2: Navigation). You point the AI to this file and say, "Execute Phase 1," keeping its
output predictable and contained.

## 4. Design and Patterns

**The File:** design.md (or patterns. md)

**The Purpose:** Your UI and code standard rulebook. It holds hex codes, typography, spacing
units, and strict coding conventions (e.g., "always use React functional components").

**Why AI needs it:** Without this, the AI will generate generic, unstyled, or visually inconsistent
interfaces every time it builds a new component.

## 5. The Daily Manager

**The File:** task_today.md

**The Purpose:** The immediate, short-term focus.

**Why AI needs it:** If you're building an app over a week, the AI carries the baggage of
hundreds of past prompts and gets sluggish. Instead of giving it your entire project history,
you create a daily task file with a 2-hour goal (e.g., "Build the user settings page") and feed
only that to a fresh AI session.

<!-- PageBreak -->

## 6. The Reality Check / Audit

**The File:** audit.md

**The Purpose:** A self-correction prompt for the AI.

**Why AI needs it:** Because you aren't writing the code line-by-line, you might not realize if
the AI put files in the wrong folder or skipped an error-handling step. You use this document
to tell the AI: "Analyze the current codebase. Compare it to the implementation_plan.md.
What is missing or built wrong?"


