# Step 6 — Design pass: technical notes

> **AI-drafted technical reference.** This file covers the design audit,
> alternatives considered, and screenshot evidence for the Step 6 Impeccable
> design pass. Reviewed and verified, but drafted with AI assistance — see
> [`Design-Documentation.md`](./Design-Documentation.md) in this folder for
> the human write-up.

## Scope

Installed [Impeccable](https://impeccable.style/) (`npx impeccable install`), captured its
generated design context in `PRODUCT.md` and `DESIGN.md` (committed to the
`demo-nextjs-app` repo), then redesigned the three target surfaces: the
workflow list, the document upload flow, and the document processing-result
rows. No backend behaviour changed — scoped to `app/components` and
`app/dashboard` presentation, plus the shared UI primitives those pages use.

## Main problems identified (before)

1. **Default type stack** — Inter/system fonts made the product feel like an unstyled starter.
2. **Flat, repetitive cards** — Every row and form used the same white rounded card + soft shadow, so hierarchy collapsed.
3. **Weak Operate hierarchy** — Large "Welcome" marketing energy competed with the actual work (filters, list, upload).
4. **Document processing clarity** — In-flight extraction needed a stronger pending/processing treatment and clearer completed structure.
5. **Inconsistent chrome** — Header/nav duplicated per page with slight drift risk; loading skeletons didn't match final structure.
6. **Atmosphere** — Flat `#f8fafc` read as placeholder rather than a deliberate ops surface.

## Alternatives considered

| Direction | Why considered | Why not chosen |
|-----------|----------------|----------------|
| **A. Dense table console** | Maximum scan density for workflows | Too cold; fights the calm Northstar voice |
| **B. Kanban / board for statuses** | Status-first metaphor | Overbuilt for current CRUD scope; backend unchanged |
| **C. Refined teal ops list (chosen)** | Keeps brand; improves hierarchy, type, states | — |

Also rejected generic "AI SaaS" looks: purple gradients, glass panels, cream+terracotta editorial kits.

## Why C won

- Matches `PRODUCT.md`'s Operate mode and the existing teal mark.
- Improves the three Step 6 surfaces (workflow list, upload flow, result rows) without inventing features.
- Typography and tokens are intentional and documented in `DESIGN.md`.
- States (empty / loading / error / in-flight / success) are explicit and accessible.

## A bug found during the pass

The expanded "New workflow" panel could overlap the page header, because it
was a flex sibling of the filter toolbar under `items-end`. Fixed with
`lg:self-start` on the expanded panel; verified the collapsed state was
unaffected.

## Before / after screenshots

Desktop before/after captured by running `main` and the design branch side by
side (two dev servers against the same DB, same signed-in session, same
seeded workflow/documents) so comparisons are pixel-for-pixel the same data.

**Workflows — `/dashboard`**

| Before | After |
|---|---|
| ![before workflows](./screenshots/before-workflows-desktop.jpg) | ![after workflows](./screenshots/after-workflows-desktop.jpg) |

Old plain-card style vs. the redesigned list.

**Documents — `/dashboard/documents`**

| Before | After |
|---|---|
| ![before documents](./screenshots/before-documents-desktop.jpg) | ![after documents hero](./screenshots/after-documents-hero-desktop.jpg) |

Old generic upload text vs. new explicit in-flight copy and progress bar.
Pending/processing row detail:

![after documents list](./screenshots/after-documents-list-desktop.jpg)

**Completed result row** (no `main` equivalent worth pairing — the extraction
UI itself didn't change, only its presentation):

![after documents completed](./screenshots/after-documents-completed-desktop.jpg)

**Mobile (~390px)** — after only; the browser automation tool used for this
review couldn't resize below ~1269px in this environment, worked around with
an in-page iframe sized to 390x900 for a genuine mobile CSS viewport:

| Workflows | Documents | Documents (scrolled) |
|---|---|---|
| ![mobile workflows](./screenshots/after-workflows-mobile.jpg) | ![mobile documents](./screenshots/after-documents-mobile.jpg) | ![mobile documents upload](./screenshots/after-documents-mobile-upload.jpg) |

(Each screenshot has a small red/teal "N" badge — Next.js's dev-mode
indicator, unrelated to Step 6, never renders in production.)

## Impeccable usage

- Installed via `npx impeccable install` (skills under `.cursor/skills/impeccable` and `.claude/skills/impeccable`).
- Captured durable context in `PRODUCT.md` and the visual system in `DESIGN.md`.
- Used Impeccable's Operate guidance and anti-slop constraints; final composition choices were human-directed (list refinement over board/table).

## What was tested

- `npm run typecheck`, `npm run lint`, `npm test` (43/43), and `npm run build` all passed.
- Manually exercised: sign-up, workflow create/edit/delete (including validation errors and guard rails), document upload states seeded across all four statuses (pending/processing/completed/failed), keyboard focus visibility (confirmed via computed styles, not just visual inspection).
- Confirmed no files under `lib/` or `prisma/` were touched.
