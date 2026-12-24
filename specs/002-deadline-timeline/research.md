# Research: Deadline Timeline View

**Feature**: `002-deadline-timeline` | **Date**: 2026-11-05

The specification contains no unresolved clarification markers. The decisions below resolve the
technical unknowns from the plan's Technical Context and record why each approach was chosen.
They also satisfy the amended constitution (v1.1.0), which requires the `frontend-design` skill for
all frontend UI work.

## 1. API Surface: Dedicated `GET /api/timeline`

**Decision**: Add a read-only `GET /api/timeline` endpoint with the same four query parameters as
`GET /api/items`, returning `reference_time_utc`, `timezone`, `currency_code`, and a chronological
`entries` array. Each entry wraps the existing `DueItem` plus server-computed `urgency` and signed
`seconds_until_due`.

**Rationale**:
- The dashboard response is bucket-oriented and already frozen by an exact contract test. Adding
  reference time and per-entry urgency to `ItemListResponse` would widen that contract and mix two
  presentation shapes.
- A dedicated projection names the timeline contract explicitly and lets the frontend consume one
  simple chronological list instead of flattening four buckets.
- The existing `list_active_items` repository function and `DueItem` serializer are reused, so the
  endpoint is small and does not touch persistence.
- The contract test's exact operation parity becomes a useful guard: the new route must be added to
  the living OpenAPI document, so documentation cannot drift.

**Alternatives considered**:
- *Extend `GET /api/items` with `reference_time_utc` and `urgency`*: fewer routes, but pollutes the
  dashboard response, requires all consumers to carry timeline-only fields, and still needs a
  contract change. Rejected.
- *Fetch `/api/items`, flatten buckets, and compute urgency in React*: duplicates overdue/urgency
  thresholds in TypeScript, violating Constitution IV, and still lacks the server reference time.
  Rejected.
- *WebSocket or Server-Sent Events stream*: real-time pushes are unnecessary for one local user and
  add lifecycle complexity. Rejected.

## 2. Server-Authoritative Status and Urgency

**Decision**: Put urgency classification and signed seconds in a new pure module
`backend/src/due_track/domain/timeline.py`:
- `overdue`: `due_at_utc < reference_time`
- `due_now`: `due_at_utc == reference_time`
- `within_24h`: `0 < delta <= 24h`
- `within_7d`: `24h < delta <= 7d`
- `later`: `delta > 7d`
- `seconds_until_due = floor((due_at_utc - reference_time).total_seconds())`

The route passes the existing `NowDep` reference time. The frontend never reimplements these bands.

**Rationale**:
- Constitution I requires deterministic, UI-agnostic domain logic with an explicit reference clock.
- Equality handling matches the dashboard: an item due exactly now is not overdue.
- Flooring is the safe direction: remaining time is never overstated and elapsed time is never
  understated. It also gives the client a single integer anchor for countdowns.
- The urgency ladder is time-based only, so priority remains a separate displayed attribute, as the
  specification requires.

**Alternatives considered**:
- *Client-side classification from `due_at_utc`*: duplicates thresholds and risks dashboard/timeline
  disagreement. Rejected.
- *Reuse dashboard buckets as timeline urgency*: the buckets include due-today/upcoming/later and
  are not the five time-based urgency bands the spec defines. Rejected.
- *Return formatted countdown strings from the API*: the text must tick every minute without a
  request; preformatted strings would be stale or force constant polling. Rejected.

## 3. Countdown Formatting and Ticking

**Decision**: Keep a **server-anchored client clock**. On each response, record
`reference_time_utc` and a monotonic receipt time; derive live now as
`referenceTime + (performance.now() - receivedAt)`. A 15-second tick updates the now line and the
displayed countdown. Formatting uses the fixed ladder year = 365 days, month = 30 days, week,
day, hour, minute; the two largest non-zero units are shown, rounded down, with `<1m` under one
minute. Overdue uses the same ladder with an `Overdue ·` prefix.

**Rationale**:
- Countdowns must refresh at least once per minute without a reload (FR-006/FR-010). A 15-second
  display tick meets that with margin while avoiding second-by-second churn.
- Anchoring to the server reference avoids browser clock skew and keeps positioning, status, and
  countdowns on one time source (FR-029).
- Formatting is presentation, not domain classification. It does not decide overdue or urgency; it
  only renders the server-supplied signed duration / due moment.

**Alternatives considered**:
- *Use `Date.now()` directly*: vulnerable to system clock drift relative to the server reference.
  Rejected.
- *Refetch every second*: wasteful and unnecessary for minute-granularity text. Rejected.
- *Formatted strings from the server*: see decision 2. Rejected.

## 4. Horizon Model and Edge Reveals

**Decision**:
- The selected horizon sets the forward reach: 24h, 7d, 30d, 90d, 1y, or all-time.
- Backward reach is symmetric for 24h/7d/90d/1y.
- The 30-day default always includes every overdue deadline (at least now − 30d) and extends its
  forward edge to the nearest future deadline when there are no future deadlines inside 30 days.
- All-time spans the earliest overdue (or now) to the latest deadline (or now).
- Entries outside the resolved window become left/right edge summaries. Activating a summary extends
  that edge to the earliest/latest summarized due instant. Manual extensions reset on horizon or
  filter change.
- A selected entry outside a newly chosen window extends that edge just enough to keep it visible.

**Rationale**:
- This is the literal reading of FR-012: the default covers overdue plus the next 30 days, with the
  nearest-future extension. Other horizons still disclose everything via edge summaries (FR-002),
  and the reveal behavior is exactly the clarification's “smallest span that includes every
  summarized deadline” rule.
- Separating forward reach from the overdue context keeps the “24h” or “7d” choice meaningful while
  offering a predictable way back to older items.
- Session-only horizon state matches the dashboard's filter behavior and avoids new persistence.

**Alternatives considered**:
- *Forward-only for every horizon, with overdue always hidden in a left summary*: makes overdue
  obligations easy to miss on the primary view. Rejected.
- *A total span centered on now*: “24h” would mean 48 hours of visible time and conflicts with the
  default's overdue requirement. Rejected.
- *Server-side windowing*: the horizon is session-only UI state; server-side ranges would add query
  parameters, reduce caching reuse, and complicate edge reveal. Rejected.

## 5. Client-Side Geometry and Clustering

**Decision**: The backend returns all filtered entries; the frontend computes positions, ticks, and
clusters in pure TypeScript helpers. Position is
`(dueMs - windowStartMs) / (windowEndMs - windowStartMs)`, clamped to the visible range. Markers
cluster greedily when consecutive anchors are closer than the marker width plus a gap
(~148 px). Cluster activation expands an anchored, scrollable list in place; `J`/`K` auto-expands
the cluster containing the next chronological entry.

**Rationale**:
- Geometry is a rendering concern and must respond instantly to horizon, resize, and zoom changes
  (SC-004/SC-005). A round trip per horizon change is unnecessary.
- Greedy grouping on sorted anchors is `O(n log n)`, deterministic, and easy to test without a DOM.
- In-place expansion satisfies the clarification and keeps the selected horizon unchanged.
- A bounded cluster panel keeps 1,000-item DOM size manageable while preserving discoverability,
  including 20 identical due instants.

**Alternatives considered**:
- *Server-computed clusters*: requires sending canvas width/preferences and cannot adapt instantly
  to resize/zoom. Rejected.
- *Stacking every marker into lanes without clustering*: unbounded height and no count affordance;
  the spec explicitly requires clusters. Rejected.
- *A charting/virtualization dependency*: adds weight for a custom axis; not needed at this scale.
  Rejected.

## 6. Responsive Strategy

**Decision**: Use a horizontal ledger at ≥1024 px and a vertical chronological ledger below that.
Tick density and marker clustering derive from a measured canvas width (`ResizeObserver`), not from
breakpoint assumptions. The detail content renders in a sticky rail at ≥1280 px, an inline panel at
1024–1279 px, and a dialog below 1024 px. A `Jump to now` control is always available in the
vertical layout.

**Rationale**:
- The vertical layout removes horizontal overflow at 320 px and at 200% zoom, satisfying FR-021/
  FR-022 and SC-006.
- Measuring width is more reliable than guessing from breakpoints, especially at 200% zoom.
- Reusing one detail component in two shells avoids duplicated content and keeps actions identical.

**Alternatives considered**:
- *Horizontal scroll on narrow screens*: explicitly forbidden by FR-021. Rejected.
- *A miniature scaled-down horizontal axis on mobile*: labels become unreadable and markers overlap.
  Rejected.
- *Separate mobile-only components*: duplicates logic and drifts. Rejected.

## 7. Visual Language and Design Tokens

**Decision**: Design around “The Ledger Rule”: future deadlines rise above a hairline rule, overdue
deadlines hang below it, and a vermilion now line cuts through the canvas. Add a small set of
timeline-specific OKLCH tokens (paper, grid, rule, tick, now, five urgency tones, cluster, highlight,
edge) in `:root`/`.dark` and expose them through Tailwind's `@theme inline`. Retain the existing
serif display stack, sans UI stack, warm off-white, deep green, and `0.5rem` radius.

**Rationale**:
- The frontend-design skill calls for a deliberate identity grounded in the subject: a deadline
  tracker is a ledger of time. The ruler/ledger metaphor gives the view a specific visual idea
  without discarding the existing product language.
- Above/below encoding makes past versus future readable without color, supporting FR-023 and
  WCAG 2.1 AA.
- OKLCH tokens fit the existing token system and allow independent light/dark tuning for contrast.
- Status shapes (diamond, filled circle, hollow ring, plain tick, square for all-day) provide a
  second non-color channel.

**Alternatives considered**:
- *Reuse dashboard cards arranged by date*: no spatial sense of time; fails the core request.
  Rejected.
- *A conventional Gantt chart with bars*: implies durations/start dates the app does not have.
  Rejected.
- *Neon/cyberpunk timeline styling*: conflicts with the product's calm, local ledger identity.
  Rejected.

## 8. Filter Reuse and Excluded-New-Item Detection

**Decision**: Reuse `ItemFilters`, `FilterBar`, and the same query parameters. Backend filtering
stays in `list_active_items`. After creating an item, refetch `/api/timeline` with the active
filters and inspect the returned ids; presence means it is visible, absence means filters exclude
it. Do not locally evaluate category/priority/recurrence/search rules.

**Rationale**:
- Constitution IV forbids duplicating filtering business rules. The server-based presence check is
  exact by construction, including case-insensitive category matching and title/notes search.
- The refetch also supplies the item's server-computed urgency and seconds, so the highlight and
  position are immediately correct.
- Clearing filters is a one-click state change; the pending highlight then appears on the refetched
  item.

**Alternatives considered**:
- *Reimplement filter matching in TypeScript*: drift risk and prohibited duplication. Rejected.
- *Have the create response include a filter-match flag*: couples create to one view's transient
  filters and widens the create contract. Rejected.
- *Always clear filters after create*: violates the requirement that filters stay authoritative and
  is surprising. Rejected.

## 9. Refresh, Focus, and Cross-Tab Reconciliation

**Decision**: Use TanStack Query with `keepPreviousData`. Refetch on an adaptive interval: the
nearest upcoming due instant (plus epsilon), capped at 60 seconds. Enable `refetchOnWindowFocus` for
this query because the app-wide default is `false`. All item/history mutations invalidate both the
items and timeline query keys. The adaptive timer is based on due instants, not duplicated business
thresholds.

**Rationale**:
- The timeline must cross from upcoming to overdue at the right moment (SC-011) without a permanent
  one-second poll. Scheduling the next refetch at the nearest due instant achieves that locally.
- Window-focus refetch covers edits made in another tab or view (FR-011), without pretending to be
  real-time multi-tab sync.
- A shared invalidation helper prevents one mutation path (complete, undo, delete) from forgetting
  the timeline.

**Alternatives considered**:
- *Poll every second*: noisy and unnecessary. Rejected.
- *No polling; rely on ticks*: urgency would go stale and never re-band. Rejected.
- *True multi-tab sync*: out of scope and would require a transport beyond the local API. Rejected.

## 10. Contract and Migration Strategy

**Decision**: Update the living OpenAPI contract at
`specs/001-due-track-v1/contracts/openapi.yaml` additively with `/api/timeline`, `Urgency`,
`TimelineEntry`, and `TimelineResponse`. Document the same surface in the feature fragment
`specs/002-deadline-timeline/contracts/timeline.openapi.yaml`. Add a representative response
assertion to the contract test. No SQLite migration is created.

**Rationale**:
- The contract test compares app operations and documented operations in both directions; adding a
  route without documenting it would fail. Updating the living document is the intended workflow.
- The timeline is derived entirely from existing columns, so a migration would be unnecessary and
  risky.
- A delta fragment keeps the feature spec self-contained while the living document remains the
  single machine-checked contract.

**Alternatives considered**:
- *Create a separate app-wide contract for 002*: splits the source of truth and breaks the existing
  test path. Rejected.
- *Return fields not in the contract*: Pydantic's strict responses plus `additionalProperties:
  false` would fail the contract test. Rejected.
- *Add a new table for timeline positions*: positions depend on live now and viewport, and no new
  stored data is allowed. Rejected.

## 11. Accessibility and Motion

**Decision**: Render entries as a chronological ordered list; generate a full text `aria-label` for
each entry (title, priority, exact due moment, countdown/status, category); use roving tabindex and
the existing J/K/Enter/C/E/Delete/Esc shortcuts; use `aria-expanded`/`aria-controls` for clusters
and explicit action labels for edge summaries; announce selection/actions through one polite live
region; honor `prefers-reduced-motion`; verify AA contrast for all text and 3:1 for essential
graphics.

**Rationale**:
- Position and color cannot be the only carriers (FR-023/FR-024). The list structure and labels
  make the same information available to assistive technology.
- A single live region avoids noisy minute-by-minute announcements.
- Reduced motion is essential because the design uses elevation and span transitions as polish, not
  information.

**Alternatives considered**:
- *`role="listbox"` with custom selection semantics*: easy to get wrong across screen readers; native
  buttons in an ordered list are simpler and more robust. Rejected.
- *Announcing every countdown update*: unusable. Rejected.
- *Color-only urgency chips*: fails WCAG/FR-023. Rejected.

## 12. Performance at 1,000 Items

**Decision**: Keep the existing API performance gate and add a timeline variant. On the client,
memoize sorted entries, geometry, ticks, and clusters; cluster by pixel adjacency; cap expanded
cluster rows and scroll internally; use `content-visibility: auto` in the vertical list; avoid new
dependencies and layout reads in render.

**Rationale**:
- The backend returns 1,000 small JSON objects quickly on localhost; the existing 1,000-item test
  already proves the repository path is under one second.
- Clustering keeps the number of marker elements bounded at the default horizon, so rendering and
  countdown ticks stay responsive.
- `content-visibility` gives the long vertical list a cheap virtualization-like win without a
  dependency.

**Alternatives considered**:
- *Virtualize the horizontal canvas*: markers are spatially positioned, not a linear list;
  virtualization would complicate clustering and edge alignment. Rejected.
- *Server-side pagination*: the timeline needs all entries to compute edges and clusters. Rejected.
- *Web Worker for geometry*: unnecessary at this scale and adds lifecycle complexity. Rejected.

## 13. Timezone and Date-Only Handling

**Decision**: Use the API's `timezone` and UTC instants everywhere. Axis labels and exact due
moments are formatted with `Intl.DateTimeFormat` and `{ timeZone: timezone }`; never use local
`Date` getters for presentation. Date-only items keep their existing `due_at_utc` (end of the local
day) and show `All day` plus a square marker node. Seconds comparisons use instants only.

**Rationale**:
- This keeps the timeline consistent with dashboard buckets and the configured application timezone
  (FR-029), including DST transitions.
- It avoids the common bug where a browser in another timezone shifts axis labels relative to the
  API's local dates.
- Date-only deadlines need no new field; their stored instant is already correct.

**Alternatives considered**:
- *Use the browser's timezone*: would disagree with the server's dashboard. Rejected.
- *Return preformatted labels from the API*: less flexible and still needs timezone-aware axis
  formatting for arbitrary ticks. Rejected.
- *Convert date-only items to start-of-day*: changes existing semantics and the dashboard contract.
  Rejected.

## Summary of Resolved Technical Context

All Technical Context unknowns are resolved:

- API shape — dedicated read-only endpoint.
- Status/urgency authority — pure Python domain module and explicit reference time.
- Countdown ticking — server-anchored client clock with two-unit formatting.
- Horizons and edge behavior — client window rules with server-supplied entries.
- Clustering — deterministic pixel-adjacency grouping with in-place expansion.
- Persistence — none; no migration.
- Contract — additive update to the living OpenAPI document plus a feature fragment.
- Design — “The Ledger Rule” with explicit layout, typography, OKLCH tokens, responsive behavior,
  and interaction states.
- Verification — backend unit/integration/contract/performance tests and frontend unit/RTL/build
  gates, plus the quickstart scenarios.
