> **AI-drafted technical reference.** This file covers the mechanics of Step 2's workflow feature (data model, validation, access control, search/filter/sort, and states). Reviewed and verified against the actual code and tests. See [`Workflow-Documentation.md`](./Workflow-Documentation.md) in this folder for the human write-up.

## Data model

`Workflow`: `name`, `description` (optional), `status` (`NOT_STARTED` / `IN_PROGRESS` / `DONE`), `ownerId`, `organisationId`, `createdAt`/`updatedAt`. Added in migration `20260801065150_add_workflow`.

## Validation

A single Zod schema (`lib/workflow-validation.ts`) is shared by the client form and the server actions, so the same rules apply on both sides:
- `name`: required, trimmed, ≤120 characters
- `description`: optional, trimmed, ≤2000 characters
- `status`: must be one of the three enum values

Server actions (`app/dashboard/actions.ts`) re-run `workflowSchema.safeParse` on every create/update — client validation is a UX convenience, not the actual boundary.

## Access control

Create/update/delete run through `requireOrganisationMembership()` first, then update/delete use `updateMany`/`deleteMany` filtered by `{ id, organisationId }` — **not** `ownerId`. Any member of the organisation can edit or delete any workflow in it, not just ones they created. This is a deliberate "shared team workspace" model carried over from the Step 5 organisation work, not an oversight — see `Organisations-Documentation.md`. A request for a workflow in a different organisation returns "not found" rather than "forbidden," since `updateMany`/`deleteMany` simply match zero rows.

## Search, filter, sort

Implemented server-side in `lib/workflows.ts` via `searchParams` on `/dashboard` (`q`, `status`, `sort`) — a normal GET form submission, no client-side JS required:
- **Search** (`q`): case-insensitive `contains` match across `name` and `description`
- **Filter** (`status`): exact match against the status enum
- **Sort**: `newest` (default, `createdAt` desc), `oldest` (`createdAt` asc), or `name` (asc)

Plain Postgres `LIKE`/`ILIKE` via Prisma's `contains` + `mode: "insensitive"` — no separate search index or engine, appropriate for this scale.

## Loading, empty, and error states

- **Loading**: `app/dashboard/loading.tsx` — a skeleton matching the page's layout, shown automatically by Next.js while the server component fetches.
- **Empty**: two distinct messages depending on context — "No workflows yet" (with a create action inline) when the org truly has none, vs. "No workflows match these filters" (with a Clear link) when filters produced zero results. Distinguishing these two cases was a deliberate UX call, not a single generic empty state.
- **Errors**: server actions return `{ error: string | null }` rather than throwing, so the form can render the message inline next to the field instead of an unhandled crash/toast.

## Tests

`lib/workflows.test.ts` is an integration test against a real Postgres instance (not a mocked Prisma client) — specifically to catch the class of bug a mock would hide, e.g. a workflow from another organisation leaking into results. Covers: org isolation, search (including case-insensitivity), status filtering, and name sorting.

## Where to look in the app

- `/dashboard` — list, search/filter/sort, create/edit/delete
- `app/dashboard/actions.ts` — server actions (`createWorkflow`, `updateWorkflow`, `deleteWorkflow`)
- `lib/workflows.ts` — `listWorkflows` query logic
- `lib/workflow-validation.ts` — shared Zod schema
