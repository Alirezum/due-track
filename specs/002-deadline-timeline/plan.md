# Implementation Plan: Deadline Timeline View

**Branch**: `002-deadline-timeline` | **Date**: 2026-11-05 | **Spec**: [spec.md](./spec.md)

**Input**: Feature specification from `specs/002-deadline-timeline/spec.md`

**Constitution**: `v1.1.0` (amended 2026-11-05 to require the `frontend-design` skill for all
frontend UI work). The design below was produced after loading and following that skill.

## Summary

Add a third top-level destination, **Timeline**, that plots every filtered active deadline against
one authoritative "now". The backend gains a small, read-only `GET /api/timeline` projection that
reuses the existing `due_items` table, applies the existing filters, and returns each item with a
server-computed urgency band and signed seconds-until-due. No table, column, migration, completion
rule, undo rule, or deletion rule changes.

The frontend renders a distinctive **ledger rule** on wide screens: a horizontal surveyor-style
axis with future deadlines rising above the rule and overdue deadlines hanging below it. On narrow
screens the same data becomes a vertical chronological ledger grouped by local day. Markers carry
the exact due moment and a live two-unit countdown; overlapping markers become expandable clusters;
deadlines beyond an edge become directional summaries that extend the axis in place. A detail rail
(desktop) or dialog (compact screens) exposes the full entry and actions. Every interaction is
keyboard-operable, works in both themes and at 200% zoom, and respects reduced motion.

## Technical Context

**Language/Version**: Python 3.12+ (backend), TypeScript 5.x in strict mode + React 19 (frontend)

**Primary Dependencies**: FastAPI, Pydantic v2, SQLite (`sqlite3`), `uv`; React 19, Vite, Tailwind
CSS v4, shadcn/Radix primitives, TanStack Query v5, React Router 7, Vitest, Testing Library,
`oxlint`. No new runtime dependencies are required.

**Storage**: Existing local SQLite database. Read-only projection over `due_items`. No new tables,
columns, indexes, or migrations.

**Testing**: `pytest` (unit domain + integration API + OpenAPI contract + performance), `ruff`
check/format, `mypy`; Vitest + Testing Library, `oxlint`, `tsc -b && vite build`.

**Target Platform**: Local-first web application in a current desktop or mobile browser, served
from `127.0.0.1`; 320 px through 1920 px wide; light and dark themes; 200% zoom; reduced motion.

**Project Type**: Web application monorepo (`backend/` + `frontend/`) with a living OpenAPI contract
at `specs/001-due-track-v1/contracts/openapi.yaml`.

**Performance Goals**: 1,000 active deadlines display within 2 seconds; horizon and filter changes
settle within 1 second; the timeline API answers a filtered 1,000-item set in under 1 second
(existing gate); no horizontal page scrolling; no overlapping labels at the default horizon.

**Constraints**: Single local user; no new persisted item data; no drag-to-reschedule, inline full
editing, reminders, notifications, calendar sync, or completed/deleted items on the timeline; all
status, urgency, filtering, and timezone rules remain server-authoritative; existing Dashboard and
History behavior and contracts must not regress.

**Scale/Scope**: One SQLite database, one active user, up to 1,000 active items plus completion
history, one new route, one new page, and a bounded set of derived view models.

## Constitution Check

*GATE: Passed before Phase 0 research and re-checked after Phase 1 design.*

| Principle | Gate | Result |
|-----------|------|--------|
| I. Deterministic Domain & Recurrence Logic | Overdue/urgency boundaries are pure Python functions with an explicit reference clock; UTC instants remain the storage/processing form; timezone conversion stays at the API presentation boundary. | **PASS** — new `due_track/domain/timeline.py`; no implicit clock reads. |
| II. Local-First, Single-User Privacy by Default | No network service, telemetry, auth, or multi-tenancy. | **PASS** — existing loopback SQLite/FastAPI architecture; no new external calls. |
| III. Data Safety & Atomic Persistence | No data loss, no schema changes, history/undo/deletion semantics preserved. | **PASS** — read-only projection; no migration; existing mutations untouched. |
| IV. Clear API Boundary & Thin Client | Filtering, status, urgency, and time rules live in FastAPI; React only presents, formats, and lays out. | **PASS** — new endpoint returns urgency and reference time; frontend geometry is presentation math, countdown formatting is display-only. |
| V. Simplicity, YAGNI & Verified Changes | No new queues, brokers, services, storage, or unnecessary dependencies; every behavior tested. | **PASS** — one endpoint, one page, reused filters/components, pure helpers with unit tests. |
| VI. Skill-Guided, Distinctive Frontend Design | `frontend-design` loaded before design decisions; plan records layout, typography, color tokens, responsive and interaction states. | **PASS** — skill loaded; full design system specified below. |

**Post-design re-check**: All gates still pass. The only apparent duplication — a TypeScript
countdown formatter and geometry helpers — is presentation logic. Status and urgency classifications
are never recomputed as business rules in React; they come from the API and are refreshed against
the server reference clock. No complexity exception is required.

## Project Structure

### Documentation (this feature)

```text
specs/002-deadline-timeline/
├── spec.md
├── plan.md
├── research.md
├── data-model.md
├── quickstart.md
├── contracts/
│   └── timeline.openapi.yaml    # additive fragment; merged into the living 001 contract
└── checklists/
    └── requirements.md
```

`tasks.md` is produced later by `/speckit.tasks`.

### Source Code (repository root)

```text
backend/
├── src/due_track/
│   ├── domain/
│   │   └── timeline.py              # urgency, signed seconds, timeline ordering
│   ├── api/
│   │   ├── filters.py               # shared, typed filter dependency for items + timeline
│   │   ├── schemas.py               # TimelineEntry, TimelineResponse, Urgency
│   │   ├── app.py                   # register timeline.router
│   │   └── routes/
│   │       ├── items.py             # use shared filter dependency (no behavior change)
│   │       └── timeline.py          # GET /api/timeline
├── tests/
│   ├── unit/domain/test_timeline.py
│   └── integration/api/
│       ├── test_timeline.py
│       ├── test_openapi_contract.py # add TimelineResponse assertion
│       └── test_performance.py      # add timeline 1,000-item gate
└── pyproject.toml

frontend/
├── src/
│   ├── App.tsx                      # add the /timeline route
│   ├── api/types.ts                 # TimelineResponse, TimelineEntry, Urgency
│   ├── hooks/
│   │   ├── useTimeline.ts           # query, adaptive refetch, server-anchored clock
│   │   └── useTimelineShortcuts.ts  # J/K/Enter/C/E/Delete/Esc wiring
│   ├── lib/timeline/
│   │   ├── countdown.ts             # two-unit duration ladder
│   │   ├── horizons.ts              # horizon/window/edge-reveal rules
│   │   ├── geometry.ts              # ticks, ratios, clustering, edge clamping
│   │   └── format.ts                # timezone-aware axis/date formatting
│   ├── components/
│   │   ├── AppShell.tsx             # add Timeline to primary navigation
│   │   └── timeline/
│   │       ├── TimelineToolbar.tsx
│   │       ├── HorizonControl.tsx
│   │       ├── TimelineCanvas.tsx
│   │       ├── TimelineAxis.tsx
│   │       ├── TimelineMarker.tsx
│   │       ├── TimelineCluster.tsx
│   │       ├── TimelineEdgeSummary.tsx
│   │       ├── TimelineDetail.tsx
│   │       ├── TimelineDetailShell.tsx
│   │       ├── TimelineStates.tsx
│   │       └── TimelineLegend.tsx
│   ├── pages/TimelinePage.tsx
│   └── styles/index.css             # timeline design tokens under @theme inline
├── tests/
│   ├── countdown.test.ts
│   ├── horizons.test.ts
│   ├── geometry.test.ts
│   └── timeline.test.tsx
└── package.json
```

**Structure Decision**: Keep the two-part monorepo and the existing domain/API/UI layering. Add one
domain module, one route, one schema group, one query hook, one pure timeline library, one page,
and a focused component family. Reuse `FilterBar`, `ItemForm`, `ConfirmDialog`, `ShortcutHelp`,
`Button`, `Badge`, and the existing theme provider.

## Backend Design

### Domain module: `backend/src/due_track/domain/timeline.py`

Pure, dependency-free, and explicit about time:

```text
Urgency = StrEnum: "overdue" | "due_now" | "within_24h" | "within_7d" | "later"

classify_urgency(*, due_at_utc, reference_time) -> Urgency
    due_at_utc <  reference_time                         -> overdue
    due_at_utc == reference_time                         -> due_now
    0 < delta <= 24 hours                                -> within_24h
    24 hours < delta <= 7 days                           -> within_7d
    otherwise                                            -> later

seconds_until_due(*, due_at_utc, reference_time) -> int
    floor((due_at_utc - reference_time).total_seconds())
```

- Both inputs are timezone-aware UTC instants; the function performs no timezone conversion and
  never reads the system clock.
- `seconds_until_due` is signed. Positive = remaining; negative = elapsed. Flooring guarantees the
  displayed remaining time never overstates the time left and the displayed overdue time never
  understates the elapsed time. It is the single numeric source for the client countdown anchor.
- Equality is deliberately `due_now`, matching the dashboard rule that an item due exactly at the
  reference moment is not overdue.
- Date-only items need no special domain path: `due_at_utc` already represents the end of the
  configured local due day.
- Ordering reuses `domain.sorting.sort_items` (due instant ascending, priority descending, then
  case-insensitive title) for deterministic, dashboard-consistent ordering. `id` is the final
  stable tie-breaker added in the route when two records compare equal.

### API: `GET /api/timeline`

Query parameters are identical to `GET /api/items`: `category`, `priority`, `recurring`, `q`.
A new `api/filters.py` dependency owns the parsed parameters and is used by both routes so the
filter contract cannot drift.

Response (`TimelineResponse`):

```json
{
  "reference_time_utc": "2026-11-05T12:00:00Z",
  "timezone": "America/New_York",
  "currency_code": "USD",
  "entries": [
    {
      "item": { "...DueItem fields, unchanged...": true },
      "urgency": "within_24h",
      "seconds_until_due": 5400
    }
  ]
}
```

- `reference_time_utc` is the server's authoritative now (including the test `now_override`).
- `entries` contains every active item matching the filters exactly once, chronological.
- `item` reuses the existing strict `DueItem` schema, so the frontend and contract reuse one item
  shape. The timeline projection does not mutate or extend persisted data.
- `urgency` and `seconds_until_due` are computed against `reference_time_utc` server-side and are
  refreshed on every request.
- Empty results return `entries: []`, never 404.
- Only `active` rows are read through `list_active_items`; completed and deleted rows never enter
  the projection.

**Why a dedicated endpoint**: `GET /api/items` remains the dashboard's bucket-oriented contract.
Overloading it with reference time and per-entry urgency would widen a frozen response for all
consumers. A dedicated read model keeps the timeline contract explicit, keeps the dashboard
untouched, and gives the contract test one new operation to verify. The cost is a second read of
the same table, which is trivial for one local user and can share the filter dependency and item
serializer.

**No migration**: `due_items` already stores every field the timeline needs. The projection adds no
persistence and changes no completion, undo, or deletion semantics.

### Contract and test updates

- Add the new path and schemas to the living OpenAPI document at
  `specs/001-due-track-v1/contracts/openapi.yaml` as a backward-compatible additive change; no
  existing operation or schema is removed or altered.
- Add a representative `TimelineResponse` assertion to
  `backend/tests/integration/api/test_openapi_contract.py`; the existing operation-parity test then
  requires `/api/timeline` in both the app and the contract.
- The feature contract fragment `specs/002-deadline-timeline/contracts/timeline.openapi.yaml`
  documents the additive surface and is merged into the living document during implementation.

### Backend tests

- **Unit domain**: urgency at every boundary (`< now`, `== now`, 1 second in, exactly 24 hours,
  24 hours + 1 second, exactly 7 days, beyond 7 days); signed seconds for positive, zero, and
  negative deltas; floor behavior; date-only instants; no timezone conversion.
- **Integration API**: exact-once representation of filtered active items; reference time equals the
  fixed clock; timezone and currency; chronological order and stable ties; urgency/seconds match
  domain results; date-only item positioned at end of local day; all filters combine with AND;
  completed/deleted items excluded; empty response; 422 validation.
- **Contract**: parity plus a schema-validated timeline response.
- **Performance**: 1,000 seeded items through `/api/timeline` with all filters in under 1 second.

## Frontend Design

The `frontend-design` skill was loaded before these decisions. The direction is intentionally
specific to due-track rather than a generic card grid: a **ledger rule** derived from accounting
paper, surveyor's rules, and a printed daybook. It keeps the existing warm off-white, deep-green,
serif-display identity while introducing one memorable time-focused gesture.

### Visual concept: "The Ledger Rule"

- A single hairline rule runs across the canvas. Ticks and dates sit on the rule like a ruler.
- **Future** deadlines rise above the rule as upright flags. **Overdue** deadlines hang below it
  as notched tags. Time direction is therefore encoded by side as well as position, not by color.
- A vermilion **now** line cuts vertically through the canvas, labeled `NOW` in a small tab.
- Clusters look like small stacks of paper with a serif count; edge summaries are dashed tabs at
  the ends of the rule.
- Background is a faint warm grid, like ledger paper, never a busy texture. Motion is restrained:
  one 120 ms crossfade when a span extends; nothing moves by default.

### Page layout

```text
┌ Timeline ──────────────────────────────────────────────────────────────────┐
│ Time, laid bare.                                        [New deadline]     │
│ Next: Rent · in 2d 4h        3 overdue · 12 active      as of Nov 5, 12:00 │
│ Horizon [24h] [7d] [30d] [90d] [1y] [All]   Visible Oct 6 – Dec 5  [Now]   │
│ Category / Priority / Repeats / Search                     [Clear filters] │
├────────────────────────────────────────────────────────────┬───────────────┤
│  future ↑                                                  │  DETAIL       │
│      ╭ Rent · in 2d 4h ╮                                   │  Rent         │
│      │ Nov 7 · 09:00   │        ╭ Dentist ╮                 │  Nov 7, 9:00  │
│ ─────┼──────────────────┼────────┼─────────┼───────  later → │  in 2d 4h     │
│      │ overdue tag      │  NOW   │ cluster │                │  High · Bills │
│      ╰ Electric · 3d    ╯        ╰ 4 here  ╯                │  $120 · yearly│
│   Oct 6          Nov 5          Nov 12          Dec 5      │  Notes…       │
│                                                            │  [Complete]   │
│                                                            │  [Edit][Delete]│
└────────────────────────────────────────────────────────────┴───────────────┘
```

- **Container**: the existing `AppShell` width (`max-w-6xl`, 5/8 padding) is kept for consistency.
  The timeline surface is a bordered, slightly recessed ledger panel at least `20rem` tall on
  desktop; it never scrolls horizontally at the page level.
- **Desktop (≥ 1024 px)**: timeline canvas plus a `20rem` sticky detail rail at extra-large widths.
  The rail is `position: sticky; top: 5.5rem` and scrolls internally if the entry is long.
- **Compact (< 1024 px)**: the canvas becomes a vertical ledger; selecting an entry opens the
  shared detail content in a dialog. The page itself remains a single column. The vertical layout
  reads oldest first, inserts a full-width `NOW` divider after overdue entries and before due-now
  and future entries (due-now cards align with the divider label), groups entries under sticky
  local-day headers, and renders out-of-window deadlines as top/bottom bound rows (“← 4 earlier”,
  “7 later →”) that extend the window exactly like the horizontal edge summaries.
- **Header**: display-serif title, one-sentence deck, `New deadline` button, and a ledger summary
  line with the next deadline and counts. The summary is computed from API-provided urgency, not
  from re-derived thresholds.
- **Toolbar**: horizon segmented control, visible-span readout in the application timezone, and a
  `Jump to now` button (especially useful on the vertical layout). Axis ticks and exact due moments
  are formatted from UTC instants with `Intl.DateTimeFormat` and the API-provided `timezone`; browser
  local-time getters are never used for presentation.
- **Filters**: reuse `FilterBar` unchanged below the toolbar. The active filter set is authoritative.
- **Detail rail / dialog**: title, exact due moment, countdown/status, category, priority, amount,
  recurrence, notes, and actions. Truncated text expands in the detail view. Actions are Complete,
  Edit, Delete; the existing form and confirmation dialog are reused.

### Responsive behavior

| Width | Layout | Axis labels | Detail |
|-------|--------|-------------|--------|
| 320–639 px | Vertical ledger, single column; day headers; sticky `Now` button | Day and time on each entry; day separators | Dialog |
| 640–1023 px | Vertical ledger, wider cards; two-column metadata inside details | Day separators + relative labels | Dialog |
| 1024–1279 px | Horizontal ledger; full-width canvas below toolbar | Adaptive 3–6 ticks | Inline panel below canvas |
| ≥ 1280 px | Horizontal ledger + sticky right detail rail | Adaptive 4–8 ticks | Sticky rail |

- At 200% zoom the effective viewport usually crosses into the vertical layout; no fixed pixel
  heights may clip content. Marker cards wrap and the detail panel scrolls.
- Tick count is derived from measured canvas width via `ResizeObserver`, not from breakpoint guesses:
  choose a "nice" interval from the horizon (3h, 6h, 1d, 1w, 1mo, 3mo, 1y) that yields 3–8 labels.
- No horizontal page scrolling at any width; focus rings are never clipped.

### Typography

Existing families are retained: `font-display` (Iowan Old Style / Palatino / Georgia) for display
and numerals that should feel printed; `font-sans` (Avenir Next / Segoe UI Variable) for UI.
All numerals use `font-variant-numeric: tabular-nums`.

| Element | Family | Size / line-height | Weight · tracking | Notes |
|---------|--------|--------------------|-------------------|-------|
| Page title | display | `clamp(2.5rem, 4vw, 3.5rem)` / `1.02` | 600 · `-0.04em` | “Time, laid bare.” |
| Deck | sans | `1rem` / `1.65` | 400 | Muted, max `62ch` |
| Summary label | sans | `0.6875rem` / `1.2` | 600 · `0.14em` uppercase | “Next”, “Active” |
| Summary value | display | `1.25rem` / `1.2` | 600 | Tabular |
| Horizon button | sans | `0.8125rem` / `1` | 600 | Min height 2.5rem |
| Axis date | sans | `0.6875rem` / `1` | 600 · `0.12em` uppercase | Tabular |
| Axis time | sans | `0.625rem` / `1` | 500 | Muted, tabular |
| Marker time | sans | `0.6875rem` / `1` | 600 · `0.08em` uppercase | “NOV 07 · 09:00” |
| Marker countdown | sans | `0.9375rem` / `1.25` | 600 | Tabular; strongest marker signal |
| Marker title | sans | `0.8125rem` / `1.35` | 500 | Two-line clamp; full title in detail |
| Priority chip | sans | `0.625rem` / `1` | 700 | Text `C/H/M/L`, never color-only |
| Cluster count | display | `1.5rem` / `1` | 600 | Tabular |
| Detail title | display | `1.75rem` / `1.15` | 600 · `-0.025em` | Full title, wraps |
| Detail label | sans | `0.6875rem` / `1.2` | 600 · `0.12em` uppercase | Muted |
| Detail value | sans | `0.875rem` / `1.5` | 400 | Tabular for dates/amounts |
| Edge summary | sans | `0.6875rem` / `1` | 600 | “12 later →” |

Small text never drops below `0.625rem` (10 px) and remains AA-compliant; body copy stays at
`0.875rem` or larger. Long titles use `overflow-wrap: anywhere` and line clamps, never ellipsis-only
without a full-text path.

### Color tokens

Add timeline tokens to `:root` and `.dark` in `frontend/src/styles/index.css` and expose them through
`@theme inline` as `--color-timeline-*`. Existing semantic tokens stay untouched.

| Token | Light (OKLCH) | Dark (OKLCH) | Role |
|-------|---------------|--------------|------|
| `--timeline-paper` | `0.972 0.008 105` | `0.185 0.016 160` | Canvas ground |
| `--timeline-grid` | `0.86 0.02 150 / 45%` | `1 0 0 / 7%` | Faint ledger grid |
| `--timeline-rule` | `0.55 0.035 160` | `0.58 0.03 160` | Axis rule, stems |
| `--timeline-tick` | `0.48 0.03 160` | `0.72 0.02 160` | Tick marks and axis text |
| `--timeline-now` | `0.52 0.17 32` | `0.72 0.16 38` | Now line, due-now diamond |
| `--timeline-now-foreground` | `0.99 0.005 95` | `0.17 0.02 160` | Text on now tab |
| `--timeline-overdue` | `0.47 0.16 22` | `0.76 0.13 25` | Overdue tags |
| `--timeline-overdue-soft` | `0.95 0.035 25` | `0.25 0.05 25` | Overdue chip ground |
| `--timeline-imminent` | `0.47 0.115 65` | `0.82 0.12 80` | Within 24 hours |
| `--timeline-imminent-soft` | `0.96 0.05 80` | `0.27 0.05 80` | Within-24h chip ground |
| `--timeline-soon` | `0.38 0.08 165` | `0.80 0.08 160` | Within 7 days |
| `--timeline-soon-soft` | `0.94 0.03 160` | `0.25 0.035 160` | Within-7d chip ground |
| `--timeline-later` | `0.46 0.022 160` | `0.72 0.02 160` | Later |
| `--timeline-later-soft` | `0.94 0.008 150` | `0.24 0.012 160` | Later chip ground |
| `--timeline-cluster` | `0.30 0.05 165` | `0.85 0.045 160` | Cluster badge |
| `--timeline-cluster-foreground` | `0.98 0.005 100` | `0.17 0.02 160` | Cluster count |
| `--timeline-highlight` | `0.66 0.13 85` | `0.84 0.13 85` | New/edited deadline outline |
| `--timeline-edge` | `0.60 0.03 160` | `0.65 0.03 160` | Edge summaries, dashed fades |

Values are OKLCH components; write them in CSS as `oklch(L C H)` and alpha variants as
`oklch(L C H / A)`. Existing semantic tokens remain unchanged.

**Shape, spacing, and elevation**

- Use a 4 px base spacing scale: 4, 8, 12, 16, 24, 32, 48. The canvas uses 24 px inner padding on
  compact screens and 32 px on desktop; the marker card uses 10 × 12 px; the toolbar rows use 16 px
  gaps.
- The ledger surface is a flat sheet: 1 px border, 2 px radius, no drop shadow. The detail rail is
  separated by a 1 px rule, not a floating card.
- Marker cards use a 4 px radius; priority chips use a 4 px radius; the cluster uses a 6 px radius
  with two offset paper outlines behind it. Avoid pill-shaped controls; the small-radius system
  carries the printed-ledger feel.
- Elevation is reserved for focus and the cluster stack. Selection uses a ring, not a shadow.
- Gradients are limited to the directional edge fades. No glassmorphism, neon glows, or decorative
  blobs; the grid and rule carry the identity.

**Contrast verification**: during implementation, check every text pair at 4.5:1 and every essential
graphic (rule, now line, marker node, focus ring) at 3:1 against its adjacent ground in both themes.
Adjust lightness — not hue — until the pair passes. Critical pairs: marker countdown on card; marker
time/title on card; each status chip foreground on its soft ground; cluster count on cluster; now
tab text; axis labels on paper; focus ring on paper and on card. Status is always also encoded by
side, shape, and text, so color is never the only carrier.

The proposed values were pre-checked with an OKLCH → linear-sRGB WCAG calculation. Representative
ratios:

| Pair | Light | Dark |
|------|-------|------|
| Axis tick text on paper | 5.94:1 | 7.55:1 |
| Muted text on card | 6.96:1 | 6.87:1 |
| Now tab text on now | 5.82:1 | 7.22:1 |
| Overdue chip on soft ground | 6.26:1 | 7.18:1 |
| ≤24h chip on soft ground | 6.18:1 | 8.58:1 |
| ≤7d chip on soft ground | 8.15:1 | 8.74:1 |
| Later chip on soft ground | 5.92:1 | 6.67:1 |
| Cluster count on cluster | 12.60:1 | 12.27:1 |
| Axis rule on paper (graphic, needs 3:1) | 4.40:1 | 4.40:1 |

### Markers, status, and shapes

| Status | Side of rule | Node shape | Visible text | Additional cue |
|--------|--------------|------------|--------------|----------------|
| Overdue | Below | Notched tag | `Overdue · 2d 4h` | Left border, hangs down |
| Due now | On the now line | Diamond | `Due now` | Vermilion now tab |
| Within 24h | Above, near | Filled circle | `in 3h 20m` | Chip `≤24h` in detail |
| Within 7d | Above | Hollow ring | `in 2d 4h` | Chip `≤7d` in detail |
| Later | Above, far | Plain tick | `in 3w 2d` | Muted card |
| Date-only | Same as status | Hollow square | due date + `All day` | Square node, “All day” |

- The priority is a separate small text chip (`C`, `H`, `M`, `L`) with an accessible label
  (“Critical priority”). It never changes marker position or urgency.
- The exact due moment is always visible on the marker (`NOV 07 · 09:00` or `NOV 07 · ALL DAY`),
  and repeated in the detail with the configured timezone.
- Marker cards are approximately `8.75rem` wide, with edge-aware alignment: near the left edge the
  card aligns left, near the right edge it aligns right, otherwise it centers on its anchor. A 1 px
  stem connects card to rule.
- Oversized titles are clamped to two lines on the marker and available in full in the detail and
  via `aria-label`.

### Clustering and edge summaries

- Compute each entry's horizontal ratio from the resolved window, then convert to pixels using the
  measured canvas width. Sort by due instant.
- **Clusters** form greedily when consecutive anchors are closer than `markerWidth + 8px`
  (~148 px at the default). A cluster renders as a stacked-paper badge with a serif count and the
  visible label “N deadlines here”.
- Activating a cluster expands an anchored panel **in place** at that x position, without changing
  the horizon. It lists each contained deadline as a focusable row: time, title, countdown, and
  status. The panel is height-capped and scrolls internally beyond eight rows, so 20 identical
  instants remain discoverable. `Esc` collapses and returns focus to the cluster.
- `J`/`K` navigation walks the full chronological sequence, not just visible markers. Moving into a
  clustered entry auto-expands its cluster and keeps the selected row in view.
- Edge summaries appear only at edges that have hidden deadlines. The right summary reads
  `N later →`; if an older-overdue left edge exists for a non-default horizon it reads `← N earlier`.
  Activating a summary extends the corresponding window edge to the earliest/latest summarized due
  instant, preserving the now line and selection. A `Reset span` action appears when the user has
  manually extended the window.
- Clusters and edge summaries are buttons, never decorative divs, and expose `aria-expanded` /
  `aria-controls` or a clear action label.

### Horizon and window rules

| Horizon | Forward reach | Backward reach |
|---------|---------------|----------------|
| 24h | now + 24h | now − 24h |
| 7d | now + 7d | now − 7d |
| **30d (default)** | now + 30d; if there are no future deadlines inside, extend to the nearest future deadline | all overdue deadlines (at least now − 30d) |
| 90d | now + 90d | now − 90d |
| 1y | now + 365d | now − 365d |
| All | latest deadline (or now) | earliest overdue (or now) |

- The default therefore always covers overdue plus the next 30 days, exactly as specified, and
  extends to the nearest upcoming item when the forward range is empty.
- All windows include now. A selected entry outside a newly chosen window extends that edge just
  enough to include it; the horizon selection itself does not change.
- Changing horizon or filters clears manual edge extensions; the selected deadline is preserved and
  re-included if necessary.
- Older overdue deadlines beyond a non-default lookback appear in the left edge summary, so no active
  filtered deadline silently disappears.
- Horizon and filter choices are session-only, consistent with the dashboard.

### Countdown and clock behavior

- `useTimeline` reads `reference_time_utc` and anchors a monotonic client clock at response receipt:
  `liveNow = referenceTime + (performance.now() - receivedAt)`. This avoids trusting the browser's
  wall clock and keeps all markers on the server's time.
- A 15-second tick updates the now line and countdown text; the two-unit formatter means displayed
  minutes change at the correct boundary without second-level noise.
- The visible status word (`Overdue`, `Due now`, `in …`) is driven by the server-supplied
  `urgency`, never re-derived from the formatted seconds. The duration text is display-only.
- Urgency is never recomputed in React. The query refetches on an adaptive interval capped at 60
  seconds, and **also at the nearest upcoming due instant** (plus a small epsilon), so a deadline
  crosses from upcoming to overdue at the right moment. The interval pauses while the tab is hidden;
  `refetchOnWindowFocus` is explicitly enabled for this query (the app default is `false`).
- Mutations invalidate both `itemsQueryKey` and `timelineQueryKey`; history undo/deletion also
  invalidates the timeline projection.

### Filter-exclusion confirmation

The frontend must not reimplement server filter semantics. After a successful create:

1. Await a timeline refetch with the current filters.
2. If the new id is present, select it, ensure the window includes it, and apply the static
   `--timeline-highlight` outline plus an `aria-live` announcement (“Added Rent. Highlighted on the
   timeline.”). The selected horizon stays as chosen.
3. If the new id is absent, show a `role="status"` notice beneath the filters:
   “Saved “Rent”, but the current filters hide it.” with a one-click **Clear filters** button.
   Clearing filters refetches, reveals, selects, and highlights the item. The notice remains until
   acted on; it does not auto-dismiss.

### Interaction states

| State | Visual | Input / announcement |
|-------|--------|----------------------|
| Rest | Card on ledger paper, hairline stem, muted time, strong countdown | In chronological ordered list |
| Hover | Border strengthens; card lifts 1 px; stem darkens | Pointer only; no information hidden |
| Focus-visible | 3 px ring in `--ring`, 2 px offset, on both sides of the rule | `J`/`K` move, `Enter` opens detail |
| Selected | Accent ground, 2 px ring, `aria-current="true"`; detail rail updates | Announced by the polite live region |
| Newly highlighted | Static 2 px `--timeline-highlight` outline; no pulse under reduced motion | Announced once |
| Cluster collapsed | Stacked-paper pill, count, chevron | `Enter`/`Space` expands; label states count |
| Cluster expanded | Rows appear in place; selected row scrolled into view | `Esc` collapses and restores focus |
| Edge summary | Dashed fade and directional tab | `Enter` extends span; label states count and direction |
| Completing | Marker dims to 60%, `aria-busy="true"`; removed on success | Focus moves to nearest remaining entry |
| Error | Ink-colored inline error strip; stale data remains if available | `role="alert"`; retry button |
| Reduced motion | No lift, pulse, or crossfade; static outlines only | `prefers-reduced-motion` honored |
| Disabled control | 45% opacity, `aria-disabled`, no pointer affordance | Only when no action is possible |

### Empty, no-results, and contextual states

- **Initial loading**: skeleton ledger rule with tick bones and three marker bones; `aria-busy`.
  Reduced motion stops the shimmer.
- **Refreshing with previous data**: keep the current timeline visible and show a small, polite
  “Updating…” indicator in the toolbar; never replace the surface with a skeleton mid-session.
- **No active deadlines at all**: a quiet blank-ruler illustration (inline SVG), title
  “Nothing on the ledger yet.”, body “Add your first deadline and it will take its place in time.”,
  and a primary **New deadline** button.
- **Filters produce no matches**: keep the rule and filters visible; center the message
  “No deadlines match these filters.” with “Clear filters”. The header still states the active filter
  set.
- **All overdue**: render the timeline normally; add a contextual note in the summary line
  “All 6 active deadlines are overdue.” Every marker is to the left of now, with the empty forward
  span visible to the right.
- **All far future**: render normally; the summary notes “Nothing is overdue. Next: Dentist · in 8d.”.
- **Error with no data**: “The timeline could not be read.” plus the shared error description and a
  **Try again** button.
- **Error with stale data**: keep the last successful timeline visible and show a non-blocking error
  strip above it with Retry.

### Accessibility

- The timeline is an ordered list in chronological order regardless of visual side; screen readers
  never depend on x/y position.
- Every marker/row exposes a generated `aria-label` containing title, priority, exact due moment,
  countdown/status, and category. The visible text remains available.
- Roving tabindex: one marker (the selected or first) is in the tab order; `J`/`K` move focus and
  selection chronologically; `Home`/`End` jump to first/last; `Enter` opens details; `C`, `E`,
  `Delete`, `Esc`, `N`, `/`, and `?` follow the existing shortcut system and focus-visible rules.
- Clusters use `aria-expanded`/`aria-controls`; edge summaries use explicit action labels; dialogs
  trap focus only while open and restore focus on close.
- A single polite live region announces selection changes, completion, deletion, focus movement, and
  filter-exclusion notices. It does not announce every countdown tick.
- The visible “NOW” tab and axis labels are supplementary; entries carry all essential information as
  text. Contrast and non-color encoding meet WCAG 2.1 AA.
- `prefers-reduced-motion` removes transitions, elevation changes, and highlight pulses; no
  information depends on animation.
- 200% zoom is part of the test matrix; the vertical layout, wrapping detail panel, and scrollable
  cluster expansion prevent clipping or lost controls.

### Frontend tests

- **`countdown.test.ts`**: two largest non-zero units across the year/month/week/day/hour/minute
  ladder; 365-day years, 30-day months; zero-unit omission; `<1m` under sixty seconds in both
  directions; floor behavior; singular/plural labels; exact due moment formatting with timezone.
- **`horizons.test.ts`**: default 30-day window includes all overdue; nearest-future extension when
  the forward range is empty; each horizon span; all-time; left/right edge reveal; selection
  inclusion; reset behavior.
- **`geometry.test.ts`**: ratio and clamp; tick ladder density at 320/768/1440 widths; cluster
  grouping; 20 same-instant entries form one cluster; expanded cluster ordering; no overlap for
  representative dense sets; 1,000-item geometry completion without pathological behavior.
- **`timeline.test.tsx`**: rendered due/countdown/status text; detail rail contents; J/K focus and
  selection; Enter/C/E/Delete/Esc; cluster expansion and focus restoration; edge summary reveal;
  empty, no-results, all-overdue, all-far-future, loading, and error states; filter-exclusion notice
  and clear-filters flow; new-item highlight; complete/delete focus handoff; nav link.
- Existing dashboard/history/shortcut tests must continue to pass unchanged.

### Performance approach

- Geometry and clustering are `useMemo`-derived from `(entries, window, width)`; clustering is
  `O(n log n)`.
- Markers and clusters are memoized; the 15-second clock tick only re-renders the timeline surface,
  not the page shell or dialogs.
- The default horizon and clustering keep the number of rendered markers bounded; expanded clusters
  cap visible rows and scroll internally. The vertical layout uses `content-visibility: auto` so
  1,000 stacked cards do not all paint at once.
- `ResizeObserver` drives tick density and clustering; no layout reads during render.
- The adaptive refetch avoids a constant chatty poll while still crossing due moments on time.
- No new runtime dependencies; no virtualization library.

## Implementation Order

1. **Backend domain + endpoint + contract** — pure timeline functions, shared filter dependency,
   schemas, route, contract fragment and living-contract update, unit/integration/contract tests.
2. **Frontend data layer + pure helpers** — types, `useTimeline`, clock anchor, countdown, horizons,
   geometry, timezone formatting, and their unit tests.
3. **Visual system + page shell** — tokens, typography, toolbar, nav, ledger canvas, markers, now
   line, loading/empty/error states.
4. **Interactions** — clusters, edge reveals, detail rail/dialog, keyboard navigation, filters,
   create/edit/complete/delete flows, filter-exclusion notice, focus handoff.
5. **Hardening** — 1,000-item performance, 320–1920 px and 200% zoom checks, both themes, reduced
   motion, screen-reader pass, full quality gates and quickstart scenarios.

## Complexity Tracking

No constitution violations or exceptions. The feature adds one derived read model and one page;
everything else reuses existing modules, tests, and semantics.
