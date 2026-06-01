# Server-Side Plan State Specification

## Problem Statement

Every plan-stateful tool currently takes the **entire plan as an input string** and, for mutations, returns the **entire updated plan**:

```ts
devplan_get_subtask      { plan_content: z.string(), subtask_id }      // full plan IN
devplan_update_progress  { plan_content: z.string(), subtask_id, ... } // full plan IN → full plan OUT
devplan_progress_summary { plan_content: z.string() }                  // full plan IN
```

For a realistic plan (a current production plan is **~102 KB**), flipping a single subtask checkbox costs:

1. Agent reads ~102 KB `DEVELOPMENT_PLAN.md` from disk → context
2. Ships ~102 KB **into** `devplan_update_progress`
3. Tool returns ~102 KB (`ACTION REQUIRED: Update DEVELOPMENT_PLAN.md with the following content: …`)
4. Agent writes ~102 KB back to disk

That is **~200–300 KB of tokens to mutate one row**, and it grows with the plan. The same per-call cost applies to `get_subtask` and `progress_summary`. It also defeats the headline value proposition: **cross-session resume**. Today "resume" means re-reading the whole 100 KB file into a fresh context; the plan also decays through compaction because it lives in the conversation, not in the server.

Lessons already live server-side in `DEVPLAN_KV` — the storage pattern is proven. It simply hasn't been applied to the artifact that is 100× larger.

## Proposed Solution

Make the server the **source of truth** for plan state, stored relationally so individual subtasks can be read and mutated without materializing the whole plan. The local `DEVELOPMENT_PLAN.md` becomes a **render** of that state (for humans and git), produced on demand — not the thing tools pass around.

- **Storage:** add a **Cloudflare D1** binding (`DEVPLAN_DB`). D1 (relational) is preferred over KV here because the access pattern is "give me one subtask / the next actionable subtask / phase aggregates," which are row reads and `WHERE`/`ORDER BY`/aggregate queries — not whole-blob gets.
- **Back-compatible:** every plan tool keeps working with `plan_content`. New behavior is opt-in via a `project_id`. No existing caller breaks.
- **One-time migration:** `devplan_import_plan` parses an existing `DEVELOPMENT_PLAN.md` **once** (reusing the current markdown parsers) to populate D1. After that, the 100 KB string never crosses the wire again.

### Token impact

| Operation | Today | Proposed |
|---|---|---|
| Mark a subtask complete | ~200–300 KB (in + out) | ~0.5 KB (id + notes in, 1-line out) |
| Get one subtask | ~102 KB in | ~0.3 KB |
| Progress summary | ~102 KB in | ~0.4 KB (server aggregates) |
| Cross-session resume | re-read ~102 KB file | one `devplan_next` call (~0.3 KB) |
| Import plan (once) | — | ~102 KB, **once per plan** |

## D1 Schema

```sql
CREATE TABLE plans (
  project_id   TEXT PRIMARY KEY,        -- slug, e.g. "sallyport"
  name         TEXT NOT NULL,
  brief        TEXT,                    -- PROJECT_BRIEF.md (optional)
  language     TEXT,
  version      INTEGER NOT NULL DEFAULT 1,   -- optimistic concurrency / etag
  created_at   TEXT NOT NULL,
  updated_at   TEXT NOT NULL
);

CREATE TABLE phases (
  project_id   TEXT NOT NULL REFERENCES plans(project_id) ON DELETE CASCADE,
  phase_id     TEXT NOT NULL,           -- "0", "1", … or "03"
  title        TEXT NOT NULL,
  prerequisite TEXT,
  order_idx    INTEGER NOT NULL,
  PRIMARY KEY (project_id, phase_id)
);

CREATE TABLE subtasks (
  project_id       TEXT NOT NULL REFERENCES plans(project_id) ON DELETE CASCADE,
  subtask_id       TEXT NOT NULL,        -- "X.Y.Z"
  phase_id         TEXT NOT NULL,
  task_id          TEXT NOT NULL,        -- "X.Y"
  title            TEXT NOT NULL,
  body             TEXT NOT NULL,        -- full markdown for THIS subtask only
  files            TEXT,                 -- JSON array of file hints
  deliverables     TEXT,                 -- JSON array of checklist items
  verification     TEXT,                 -- verification command/criteria
  status           TEXT NOT NULL DEFAULT 'pending',  -- pending|in_progress|complete|blocked
  completion_notes TEXT,
  completed_at     TEXT,
  order_idx        INTEGER NOT NULL,
  PRIMARY KEY (project_id, subtask_id)
);

CREATE INDEX idx_subtasks_next
  ON subtasks (project_id, status, order_idx);
```

`subtasks.body` holds only that subtask's markdown, so a slice read is a single small row — never the whole plan.

## Tool Surface

### New: `devplan_import_plan`
Parse an existing `DEVELOPMENT_PLAN.md` into D1 once. Reuses the current parsers (`getSubtask`/`generateProgressSummary` already tokenize the markdown into phases/subtasks — factor that into a `parsePlan(planContent)` and call it here).

```ts
{ project_id: z.string(), plan_content: z.string() }
// → { project_id, phases: n, subtasks: n, version: 1 }  (compact confirmation)
```

### New: `devplan_next`
The "give me exactly what to do now" primitive. Returns the single next actionable subtask plus only the lessons scoped to its phase/tech.

```ts
{ project_id: z.string() }
// → {
//     subtask: { id, title, body, files, deliverables, verification },
//     lessons: Lesson[]   // top-K relevant, NOT the global list
//   }
```

### Changed (dual-mode): `devplan_get_subtask`, `devplan_update_progress`, `devplan_progress_summary`
Accept **either** `project_id` (server-side path) **or** `plan_content` (legacy path). Exactly one is required.

```ts
// devplan_get_subtask
{ project_id: z.string().optional(), plan_content: z.string().optional(), subtask_id: z.string() }
// project_id → SELECT one row; plan_content → existing getSubtask() path

// devplan_update_progress
{ project_id: z.string().optional(), plan_content: z.string().optional(),
  subtask_id: z.string(), completion_notes: z.string(), expected_version: z.number().optional() }
// project_id → UPDATE one row, bump plans.version; returns:
//   { ok: true, subtask_id, version, next_subtask_id }   ← ~1 line, no full plan
// plan_content → existing updateProgress() path (unchanged)

// devplan_progress_summary
{ project_id: z.string().optional(), plan_content: z.string().optional() }
// project_id → computed from D1 aggregates (COUNT by status, per phase)
```

`expected_version` gives cheap optimistic concurrency: if it doesn't match `plans.version`, return a conflict instead of silently overwriting.

### New: `devplan_export_plan`
Render the full `DEVELOPMENT_PLAN.md` markdown from D1 — only when a human/git actually wants the file (rare), not on every state op.

```ts
{ project_id: z.string() }
// → { content: "<full DEVELOPMENT_PLAN.md>" }   // ACTION REQUIRED: write to disk
```

This inverts today's model: the markdown file is a generated artifact, the D1 rows are the source of truth.

## Generated-Agent Impact

The generated executor agent currently instructs *"Read DEVELOPMENT_PLAN.md completely."* For a 100 KB plan, every subtask execution (often a cheap Haiku subagent) pays that in full. Update the executor/verifier templates to call **`devplan_next(project_id)`** (or `devplan_get_subtask(project_id, id)`) and read only the slice. This compounds the savings on the highest-frequency path — per-subtask execution.

## Lesson Scoping (follow-on, enabled by the same D1)

`devplan_list_lessons` returns *all* lessons (optional `project_type` filter only); as the corpus grows it becomes an unbounded context dump. With lessons in D1 (tagged by `project_type`/phase/tech), `devplan_next` can join in **only the top-K relevant** lessons for the current subtask, and plan generation can inject the scoped subset rather than the global list. Higher relevance, fewer tokens — the same relevance-over-completeness principle the plan store uses.

## Rollout

1. **Additive, no breakage:** add the `DEVPLAN_DB` binding + schema + `devplan_import_plan` + `devplan_export_plan`. Existing `plan_content` tools untouched.
2. **Dual-mode:** add the optional `project_id` path to `get_subtask` / `update_progress` / `progress_summary`, plus `devplan_next`. Refactor the existing markdown tokenizer into a shared `parsePlan()` used by both `import_plan` and the legacy path.
3. **Generated agents:** switch executor/verifier templates to slice reads via `devplan_next`.
4. **Follow-on:** migrate lessons to D1 with tags; scope retrieval and generation-time injection.

## Non-Goals / Notes

- Keep KV for lessons and auth in phases 1–3; only plans move to D1 initially.
- The legacy `plan_content` path is retained indefinitely for stateless callers; `project_id` is strictly opt-in.
- No change to the public landing page or install instructions; this is an internal storage/behavior upgrade that makes the existing value proposition (preserved context, cheap resume) actually cheap.
