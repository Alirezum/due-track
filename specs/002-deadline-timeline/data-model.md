# Data Model: Deadline Timeline View

**Feature**: `002-deadline-timeline` | **Date**: 2026-11-05

**Storage**: Existing local SQLite database, unchanged. The timeline is a **derived, read-only
projection** over `due_items`. There are no new tables, columns, indexes, migrations, or retained
timeline records.

## Persistence Impact

| Item | Change |
|------|--------|
| Tables | None |
| Columns | None |
| Indexes | None |
| Migrations | None |
| Completion/undo/deletion semantics | None |
| Stored timeline positions or windows | None |

All timeline data is recomputed from `due_items` plus the server's reference time and the client's
session-only horizon/filter state.

## Entity Overview

```text
due_items (existing, persisted)
      │  filtered: status = active and category/priority/recurring/q
      ▼
TimelineResponse (read model, per request)
      │
      ├── reference_time_utc ──────────────► ReferenceClock (client, session)
      └── entries[] = TimelineEntry
                │
                ▼
        TimelineWindow (client, session)
                │
                ▼
        PositionedMarker / TimelineCluster / EdgeSummary (client, derived)
                │
                ▼
        Selected TimelineEntry ──► TimelineDetail (client, transient)
```

## Persisted Entity (unchanged): `due_items`

Only the fields relevant to the timeline are listed. All existing constraints, validation, and
recurrence behavior remain authoritative.

| Field | Type | Relevance |
|-------|------|-----------|
| `id` | integer | Stable identity, selection, focus handoff, highlight |
| `title` | string (1–200) | Marker label, detail, accessible name |
| `notes` | string (≤10,000) | Detail view only; searched by the `q` filter |
| `due_at_utc` | UTC datetime | Exact instant used for position, order, urgency |
| `is_date_only` | boolean | “All day” presentation and square marker node |
| `category` | string (1–50) or null | Filter input, marker/detail attribute |
| `priority` | `low · medium · high · critical` | Separate display attribute; tie-break ordering |
| `amount_cents` | integer ≥ 0 or null | Detail view; formatted with `currency_code` |
| `recurrence_freq` | enum | Filter input; recurrence summary in detail |
| `recurrence_interval` | integer ≥ 1 | Recurrence summary |
| `recurrence_anchor_mode` | `schedule · completion` | Recurrence summary |
| `recurrence_remaining_count` | integer or null | Recurrence summary |
| `status` | `active · completed · deleted` | Only `active` rows enter the timeline |
| `created_at_utc`, `updated_at_utc` | UTC datetime | Detail metadata; not used for position |

`due_local_date` and `due_local_time` are derived at the API boundary from `due_at_utc` and the
configured timezone, exactly as on `GET /api/items`. They are not stored separately for the
timeline.

## Read Model: `TimelineResponse`

| Field | Type | Rules |
|-------|------|-------|
| `reference_time_utc` | aware UTC datetime | Server's authoritative now, including the test clock override. Never derived from the browser. |
| `timezone` | IANA string | From `DUE_TRACK_TIMEZONE`; used for all axis and due-moment formatting. |
| `currency_code` | ISO 4217 string | From settings; used only to format amounts. No conversion. |
| `entries` | `TimelineEntry[]` | Every filtered active item exactly once, chronological. May be empty. |

**Validation / invariants**:
- `entries` is sorted by due instant ascending, then priority descending, then case-insensitive
  title. The route adds `id` as a final stable tie-breaker.
- No duplicate `item.id` in one response.
- The response contains only `status = active` records.
- Filters combine with AND semantics, identical to `GET /api/items`.
- `reference_time_utc` is the same instant used to compute every entry's urgency and seconds.
- The response is strict: no undocumented fields.

## Read Model: `TimelineEntry`

| Field | Type | Rules |
|-------|------|-------|
| `item` | `DueItem` | The existing strict item schema, unchanged. |
| `urgency` | `overdue · due_now · within_24h · within_7d · later` | Server-computed against `reference_time_utc`. |
| `seconds_until_due` | signed integer | `floor((due_at_utc - reference_time_utc).total_seconds())`. Positive = remaining, negative = elapsed, zero = due now. |

**Urgency boundaries** (all comparisons on UTC instants):

| Condition | Urgency |
|-----------|---------|
| `due_at_utc < reference_time_utc` | `overdue` |
| `due_at_utc == reference_time_utc` | `due_now` |
| `0 < delta <= 24 hours` | `within_24h` |
| `24 hours < delta <= 7 days` | `within_7d` |
| `delta > 7 days` | `later` |

Boundary rules:
- Exactly 24 hours remaining is `within_24h`; one microsecond more is `within_7d` until 7 days.
- Exactly 7 days remaining is `within_7d`; anything beyond is `later`.
- Equality is `due_now`, never `overdue`.
- Urgency is time-based only. Priority never changes urgency or position.

**Signed-seconds rules**:
- Remaining time uses floor, so a deadline 59.9 seconds away is `59` and displays `<1m`.
- Overdue time also uses signed floor, so 59.1 seconds overdue is `-60` and displays an elapsed
  value that is never understated.
- The client may tick this value using the server reference anchor, but the backend value is the
  source on every response.

## Client Entity: `ReferenceClock`

Session-only, reconstructed on every timeline response.

| Field | Type | Rules |
|-------|------|-------|
| `serverTimeMs` | number | `reference_time_utc` in epoch milliseconds |
| `receivedAtMs` | number | Monotonic receipt time (e.g. `performance.now()`) |
| `liveNowMs` | number | `serverTimeMs + (monotonicNow - receivedAtMs)` |
| `tickMs` | number | 15,000 ms display tick |

Rules:
- Never use the browser's wall clock for status, positioning, or countdown text.
- Reset the anchor whenever a response arrives.
- The adaptive refetch timer is scheduled from the nearest future due instant, capped at 60 seconds.

## Client Entity: `TimeHorizon`

Session-only enum: `24h · 7d · 30d · 90d · 1y · all`. Default: `30d`.

| Horizon | Forward reach | Backward reach |
|---------|---------------|----------------|
| `24h` | now + 24h | now − 24h |
| `7d` | now + 7d | now − 7d |
| `30d` | now + 30d (extend to nearest future if none inside) | earliest overdue, at least now − 30d |
| `90d` | now + 90d | now − 90d |
| `1y` | now + 365d | now − 365d |
| `all` | latest deadline or now | earliest overdue or now |

## Client Entity: `TimelineWindow`

Session-only. Derived from the horizon, entries, clock, manual reveals, and selection.

| Field | Type | Rules |
|-------|------|-------|
| `startMs` | number | Always ≤ `nowMs` after selection inclusion. |
| `endMs` | number | Always ≥ `nowMs`; > `startMs`. |
| `source` | `horizon · selection · revealed-left · revealed-right` | Diagnostic for reset behavior. |
| `revealedEdges` | `{ left?: ISO; right?: ISO }` | Manual edge extensions; cleared on horizon/filter change. |
| `selectedItemId` | number or null | Preserved across horizon/resize/filter changes when still visible. |

**Invariants**:
- now is always inside the window.
- Every window has a positive duration.
- A selected entry is always inside the window; if a new horizon would exclude it, extend the
  nearest edge just enough to include it.
- Manual edge extension is monotonic outward; activating an edge summary never shrinks the window.
- Resizing or zooming does not change the window; only the rendered geometry changes.
- If filters remove the selected item, selection clears and focus moves to the nearest remaining
  entry.

## Client Entity: `PositionedMarker`

Derived per entry for the current window and measured canvas width.

| Field | Type | Rules |
|-------|------|-------|
| `entry` | `TimelineEntry` | Source entry |
| `ratio` | number | `(dueMs - startMs) / (endMs - startMs)`, clamped to `[0, 1]` |
| `xPx` | number | `ratio × measuredWidth` |
| `side` | `past · future` | Overdue entries are `past`; everything else is `future` |
| `align` | `left · center · right` | Edge-aware card alignment to prevent clipping |
| `nodeShape` | `tag · diamond · circle · ring · tick · square` | Overdue, due now, ≤24h, ≤7d, later, date-only |
| `statusLabel` | string | “Overdue · 2d 4h”, “Due now”, “in 3h 20m” |
| `dueLabel` | string | Exact local moment, or “All day” |
| `priorityLabel` | string | Separate text attribute |

## Client Entity: `TimelineCluster`

Derived grouping of markers whose anchors would overlap.

| Field | Type | Rules |
|-------|------|-------|
| `id` | string | Stable from first/last entry ids or first due instant |
| `entryIds` | number[] | Chronological |
| `entries` | `TimelineEntry[]` | Same order as the global chronological list |
| `xPx` | number | Mean anchor of the group, or first anchor |
| `expanded` | boolean | In-place expansion state |
| `count` | number | Number of entries |

Rules:
- Grouping is greedy over anchors sorted by due instant when adjacent pixel gaps are smaller than
  the marker width plus gap (~148 px at the default).
- A cluster expands in place; it never changes the horizon or selection.
- Expanded rows are focusable and capped/scrollable so 20 identical instants remain discoverable.
- `J`/`K` auto-expands the cluster containing the next chronological entry.

## Client Entity: `EdgeSummary`

| Field | Type | Rules |
|-------|------|-------|
| `edge` | `left · right` | Direction of hidden entries |
| `count` | number | Number of entries outside the window on that side |
| `boundary` | ISO datetime | Earliest hidden (left) or latest hidden (right) |
| `label` | string | “← 3 earlier” / “12 later →” |

Activating it sets the window edge to `boundary`, preserving now and the selected entry. The
summary disappears when the edge reaches the outermost item.

## State Transitions

### Entry lifecycle

```text
created (active) ──► appears on next timeline response
active ──► completed ──► leaves active timeline; completion log created (existing semantics)
active ──► deleted ──► leaves active timeline; history preserved (existing semantics)
completed ──► undo ──► active again ──► reappears on next timeline response
```

The timeline adds no new transitions and never mutates item state itself.

### Urgency over time (as the reference clock advances)

```text
later ──► within_7d ──► within_24h ──► due_now ──► overdue
```

- Transitions happen only through time passing; there is no user action that changes urgency.
- The adaptive refetch is scheduled at the nearest due instant so the overdue transition is
  observed promptly; a 60-second cap keeps all bands fresh.
- The `due_now` band exists only at exact equality; in practice it is a boundary instant, and the
  next response (a fraction later) reports `overdue`.

### View state transitions

```text
horizon change ──► reset manual edge reveals ──► keep selection if possible, else extend window
filter change ──► reset reveals ──► clear selection if filtered out ──► focus nearest
marker select ──► detail rail/dialog updates ──► live region announces
cluster activate ──► expand in place ──► Esc collapses and restores focus
edge activate ──► extend edge ──► reveal entries ──► summary count shrinks or disappears
complete/delete ──► remove entry ──► focus nearest remaining by due order ──► preserve horizon/window
```

## Derived Display Rules (not persisted business rules)

- **Countdown**: two largest non-zero units from year (365d), month (30d), week, day, hour, minute;
  floor; `<1m` under one minute; overdue uses the same ladder with an “Overdue ·” prefix.
- **Status word**: driven by the server `urgency` (`Overdue`, `Due now`, `in …`), never re-derived
  from the formatted duration.
- **Exact due moment**: formatted in the application timezone; date-only items show “All day”.
- **Position**: due instant relative to the resolved window. Date-only items use their existing
  end-of-local-day `due_at_utc`.
- **Marker side**: overdue below the rule; all others above it.
- **Priority**: separate text chip `C/H/M/L`; never affects order on the timeline beyond the
  deterministic tie-break within equal due instants.
- **New highlight**: static outline keyed to `timeline-highlight`, cleared on the next selection.

## Removed or Renamed Fields

None. Existing `DueItem`, `ItemListResponse`, `DashboardSummary`, and `Buckets` schemas are
unchanged. The timeline response is purely additive.

## Migration Plan

No migration. The implementation must confirm the migration test suite still passes with an
unchanged schema version, and must not add any DDL.
