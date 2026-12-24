# Quickstart: Deadline Timeline View

**Feature**: `002-deadline-timeline` | **Date**: 2026-11-05

This is a validation and run guide for the Timeline feature. It proves the behavior end to end;
implementation details live in [plan.md](./plan.md), [data-model.md](./data-model.md), and
[contracts/timeline.openapi.yaml](./contracts/timeline.openapi.yaml).

## Prerequisites

- Python 3.12+ and [`uv`](https://docs.astral.sh/uv/)
- Node.js 22 LTS and npm
- A current desktop or mobile browser
- Linux, macOS, or Windows
- No new services, environment variables, or dependencies are required

## Run the Application

### Backend

```bash
cd backend
uv sync
uv run python -m due_track.db.migrate
uv run uvicorn due_track.api.app:app --reload --host 127.0.0.1 --port 8351
```

The API is available at `http://127.0.0.1:8351/api`. Confirm the new projection:

```bash
curl -s http://127.0.0.1:8351/api/timeline
```

Expected: `200` with `reference_time_utc`, `timezone`, `currency_code`, and `entries`. An empty
database returns `entries: []`.

### Frontend

```bash
cd frontend
npm install
npm run dev
```

Open the URL Vite prints (typically `http://127.0.0.1:5173`) and choose **Timeline** in primary
navigation. The dev server proxies `/api` to the backend.

For a production smoke test:

```bash
cd frontend
npm run build
cd ../backend
uv run python -m due_track.main
```

Then open `http://127.0.0.1:8351`.

## Automated Gates

Run all existing gates; none may regress.

```bash
cd backend
uv run pytest
uv run ruff check .
uv run ruff format --check .
uv run mypy src
```

```bash
cd frontend
npm run test:run
npm run lint
npm run build
```

Expected:
- Backend: all existing 106+ tests pass, including the OpenAPI contract parity test and the
  timeline unit/integration/performance additions.
- Frontend: all existing tests pass, plus the new countdown/horizon/geometry/timeline suites.
- `npm run build` succeeds with strict TypeScript.
- `oxlint` may continue to report its three pre-existing non-failing warnings; no new warnings.

## Contract Check

The app-wide contract remains `specs/001-due-track-v1/contracts/openapi.yaml`. The feature adds:

- `GET /api/timeline` with `category`, `priority`, `recurring`, and `q`
- `Urgency`, `TimelineEntry`, and `TimelineResponse` schemas

The operation-parity test fails if the app exposes `/api/timeline` without documenting it (or
documents it without implementing it). A representative timeline response is validated against the
`TimelineResponse` JSON Schema.

```bash
cd backend
uv run pytest tests/integration/api/test_openapi_contract.py -q
```

Expected: all contract tests pass, and the documented operation set exactly equals the app's.

## Manual Validation Scenarios

Use the existing **New deadline** form. The timeline must reflect successful saves without a manual
refresh.

### 1. Empty state

1. Start with no active deadlines.
2. Open **Timeline**.

Expected: the ledger surface shows “Nothing on the ledger yet.” with a **New deadline** button.
No console errors.

### 2. Positions, exact moments, and countdowns

Create active deadlines at varied moments:

| Scenario | Suggested due value | Expected |
|----------|---------------------|----------|
| Overdue | local yesterday, 09:00 | Marker hangs **below** the rule, left of now; text starts “Overdue · …”; accessible label includes due moment and elapsed time |
| Due now | a few seconds/minutes from now | Marker sits on/at the now line; if exactly at the reference instant the API reports `due_now`; near-now text reads `<1m` |
| Very soon | +3 hours | Above the rule; countdown like “in 3h …”; `within_24h` |
| This week | +2 days | Above the rule; “in 2d …”; `within_7d` |
| This month | +20 days | Above the rule; “in 2w 6d” or similar two-unit text; `later` |
| Far future | +60 days | Above the rule or in the right edge summary depending on horizon; select **All** to confirm |
| Date-only | tomorrow | Square node; shows “All day”; positioned at the end of tomorrow in the configured timezone |

For each entry, confirm:
- It appears exactly once.
- The exact local due moment is visible on the marker and in the detail view.
- The countdown uses the two largest non-zero units, rounded down; zero units are omitted.
- Under one minute reads `<1m`.
- The visible status matches the API: `overdue`, `due_now`, `within_24h`, `within_7d`, or `later`.
- Priority appears separately (text chip) and does not change position or urgency.
- Overdue is distinguishable without relying on color (side, shape, text).

### 3. Horizons and edge summaries

1. Switch through **24h**, **7d**, **30d**, **90d**, **1y**, and **All**.
2. Confirm axis labels and positions update immediately.
3. With a deadline beyond the selected forward reach, confirm a right-edge summary such as
   “3 later →”.
4. Activate it.

Expected:
- The window extends to the latest summarized deadline, keeping the now line and selection visible.
- The summary count shrinks or disappears.
- A **Reset span** control appears when the window was manually extended.
- On non-default horizons with older overdue items, a left summary “← 2 earlier” is possible and
  behaves symmetrically.
- The default **30d** includes every overdue deadline plus the next 30 days, and extends to the
  nearest upcoming deadline when no future deadline is inside 30 days.

### 4. Clustering

1. Create 20 deadlines with the same due instant.
2. Open **Timeline** at the default horizon.

Expected:
- They form one cluster with a count of 20, not 20 overlapping cards.
- Activating the cluster expands an in-place, scrollable list; every one of the 20 is reachable.
- `J`/`K` moves chronologically through every entry and auto-expands the containing cluster.
- `Esc` collapses the cluster and restores focus to it.
- The selected horizon never changes during expansion.

### 5. Filters

1. Apply category, priority, recurrence, and search filters, individually and combined.
2. Confirm the timeline shows only the filtered active set with AND semantics.
3. Create a deadline while a filter excludes it.
4. Clear all filters.

Expected:
- A `role="status"` notice names the new deadline and offers a one-click **Clear filters** action.
- The deadline is not shown while the filter excludes it.
- After clearing, it appears at the correct position, is selected/highlighted, and the horizon is
  unchanged.
- A filter combination with no matches shows “No deadlines match these filters.” with a
  **Clear filters** action, while the rule and filters stay visible.

### 6. Detail and actions

1. Select an entry (click or `Enter`).
2. Inspect title, exact due moment, countdown/status, category, priority, amount, recurrence, and
   notes.
3. Edit it; save.
4. Complete it.
5. Delete another entry after confirming.

Expected:
- The detail rail (desktop) or dialog (compact) shows all fields; long text is available in full.
- Editing updates the entry in place and keeps it selected.
- Completing removes it from the timeline, adds it to History, and moves focus to the nearest
  remaining deadline without changing the horizon.
- Deleting asks for confirmation; cancelling changes nothing; confirming removes it from the
  timeline while preserving completion history.
- Undo from History restores the item to the timeline after refresh/invalidation.

### 7. Time passage

1. Create a deadline 1–2 minutes in the future.
2. Leave the timeline open.

Expected:
- The countdown refreshes at least once per minute without a reload.
- At the due moment, the entry crosses from “in <1m” to “Due now”/overdue at the correct boundary;
  the now line moves.
- The view does not jump to a different horizon.

### 8. Keyboard and accessibility

Perform the entire flow without a pointer:

- `N` — new deadline
- `/` — focus search
- `J` / `K` — next / previous deadline chronologically
- `Home` / `End` — first / last deadline
- `Enter` — open details
- `C` — complete
- `E` — edit
- `Delete` — request delete confirmation
- `?` — shortcut help
- `Esc` — close dialog, cluster, or help; restore focus

Expected:
- Visible focus at every step; no keyboard trap.
- Cluster expansion and edge reveals are keyboard-operable.
- A screen reader reads each entry's title, due moment, countdown/status, priority, and category;
  chronological DOM order is independent of visual side.
- Status and urgency are never conveyed by color alone.
- With `prefers-reduced-motion: reduce`, no lifts, pulses, or crossfades are required to understand
  state.

### 9. Width, zoom, and themes

Check at 320, 639, 768, 1024, 1280, 1440, and 1920 px wide, in both light and dark themes, and at
200% browser zoom.

Expected:
- No horizontal page scrolling at any width.
- Below 1024 px the layout is a vertical chronological ledger with no overlapping labels.
- At 200% zoom, controls and labels remain reachable; the layout may switch to vertical.
- Labels are not clipped; the now line, markers, clusters, and detail remain usable.
- All text and essential graphics meet WCAG 2.1 AA contrast.

### 10. Performance

Seed 1,000 active deadlines using the existing performance fixture pattern (direct inserts into
`due_items`, as in `backend/tests/integration/api/test_performance.py`) or a local script.

Expected:
- The timeline becomes usable within 2 seconds.
- Horizon and filter changes settle within 1 second.
- Clustering keeps markers readable; 1,000 items do not create 1,000 overlapping cards at the
  default horizon.
- The API response for a filtered 1,000-item set is under 1 second.

Run the automated performance gate:

```bash
cd backend
uv run pytest tests/integration/api/test_performance.py -q
```

## Expected API Shape

```bash
curl -s 'http://127.0.0.1:8351/api/timeline?priority=high&recurring=false&q=bill' | python -m json.tool
```

```json
{
  "reference_time_utc": "2026-11-05T17:00:00Z",
  "timezone": "America/New_York",
  "currency_code": "USD",
  "entries": [
    {
      "item": { "id": 4, "title": "Electric bill", "...": "existing DueItem fields" },
      "urgency": "overdue",
      "seconds_until_due": -10800
    }
  ]
}
```

Validation rules for the response are in [data-model.md](./data-model.md) and
[contracts/timeline.openapi.yaml](./contracts/timeline.openapi.yaml).

## Failure Triage

- **`/api/timeline` returns 404**: confirm `timeline.router` is registered under the `/api` router.
- **Contract test reports an undocumented operation**: add `/api/timeline` to the living
  `specs/001-due-track-v1/contracts/openapi.yaml`, not only to the feature fragment.
- **Markers appear in the wrong place**: verify the frontend is using `reference_time_utc` and the
  configured `timezone`; browser wall-clock time and local `Date` getters are not authoritative.
- **Countdowns disagree with status**: urgency must come from the API; only formatting/ticking is
  client-side.
- **Horizontal scrolling on mobile**: verify the layout switches to the vertical ledger and that no
  fixed-width marker row overflows the viewport.
- **A new item is missing after save**: check the filter-exclusion notice; the filters are
  authoritative until cleared.
- **Focus is lost after complete/delete**: verify the nearest-remaining calculation uses the
  pre-mutation chronological list and preserves the horizon/window.

## Definition of Done

- All automated gates pass.
- Every manual scenario above behaves as described at 320–1920 px, 200% zoom, light/dark, and
  reduced motion.
- No schema migration exists.
- Dashboard and History tests and behavior remain unchanged.
