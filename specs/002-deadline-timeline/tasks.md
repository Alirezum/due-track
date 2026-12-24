---

description: "Task list for the Deadline Timeline feature"
---

# Tasks: Deadline Timeline View

**Input**: Design documents from `/specs/002-deadline-timeline/`

**Prerequisites**: [plan.md](./plan.md), [spec.md](./spec.md), [research.md](./research.md), [data-model.md](./data-model.md), [contracts/timeline.openapi.yaml](./contracts/timeline.openapi.yaml), [quickstart.md](./quickstart.md)

**Tests**: REQUIRED. The implementation plan and constitution v1.1.0 require automated tests for every behavior change. Write each test task first, run it, and confirm it fails for the expected reason before implementing the paired task.

**Organization**: Tasks are grouped by user story. US1 is the MVP; US2 and US3 are additive layers that become independently testable once the US1 timeline baseline exists.

**Frontend design gate**: Before any frontend task, load and follow the `frontend-design` skill, then use the design decisions recorded in [plan.md](./plan.md) §Frontend Design. Do not invent a different visual language.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel with other marked tasks in the same batch (different files, no unfinished dependency).
- **[Story]**: `[US1]`, `[US2]`, or `[US3]` for user-story phase tasks only.
- Every task names the exact file or directory it changes.

## Path Conventions

- Backend application: `backend/src/due_track/`
- Backend tests: `backend/tests/`
- Frontend application: `frontend/src/`
- Frontend tests: `frontend/tests/`
- Living API contract: `specs/001-due-track-v1/contracts/openapi.yaml`

---

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Establish the green baseline and shared test fixtures before adding timeline behavior.

- [X] T001 Run the baseline gates from `specs/001-due-track-v1/quickstart.md` in `backend/` and `frontend/`: `uv run pytest`, `uv run ruff check .`, `uv run ruff format --check .`, `uv run mypy src`, `npm run test:run`, `npm run lint`, and `npm run build`. Confirm the expected baseline (106 backend tests, 39 frontend tests, three pre-existing non-failing oxlint warnings); stop and report if any gate is already failing before changing code.
- [X] T002 [P] Create shared frontend timeline builders in `frontend/tests/timelineFixtures.ts`: `makeTimelineEntry`, `makeTimelineResponse`, `makeDenseTimeline`, and `makeThousandEntryTimeline`. Use a fixed reference of `2026-11-05T12:00:00Z`, `timezone: 'America/New_York'`, `currency_code: 'USD'`, and cover overdue, due-now, within-24h, within-7d, later, date-only, long-title, and 20-same-instant cases.
- [X] T003 [P] Create backend timeline seeding helpers in `backend/tests/integration/api/timeline_fixtures.py`: `insert_timeline_item(connection, *, title, due_at_utc, status='active', category=None, priority='medium', recurrence_freq='none', ...)` and `seed_timeline_items(connection, count)`. Insert directly into the existing `due_items` table using `connect` from `due_track.db.connection`; support active, completed, and deleted rows, exact UTC instants, and a shared category/priority/recurrence for 1,000-item filter tests.

**Checkpoint**: Baseline is green and both test suites have reusable timeline fixtures.

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Build the read-only timeline projection, shared API plumbing, frontend data/clock layer, query invalidation, and design tokens. No user story work can start until this phase is complete.

### Backend domain and API

- [X] T004 [P] Write unit tests in `backend/tests/unit/domain/test_timeline.py` for `classify_urgency` and `seconds_until_due`: due before now, due exactly at now, 1 second ahead, exactly 24 hours, 24 hours + 1 second, exactly 7 days, 7 days + 1 second; positive, zero, and negative seconds; floor behavior at microsecond boundaries; date-only instants stored at end of local day; and no timezone conversion inside the domain functions.
- [X] T005 Implement `backend/src/due_track/domain/timeline.py` with `Urgency(StrEnum)` values `overdue`, `due_now`, `within_24h`, `within_7d`, `later`; `classify_urgency(*, due_at_utc: datetime, reference_time: datetime) -> Urgency`; and `seconds_until_due(*, due_at_utc: datetime, reference_time: datetime) -> int`. Boundaries: `due < now → overdue`, `due == now → due_now`, `0 < delta <= 24h → within_24h`, `24h < delta <= 7d → within_7d`, otherwise `later`. Seconds are `floor((due - now).total_seconds())`. Read no clocks and use only timezone-aware UTC inputs.
- [X] T006 [P] Create `backend/src/due_track/api/filters.py` with a frozen `ItemFilters` dataclass and `get_item_filters` FastAPI dependency (`category` 1–50 chars, `priority` enum, `recurring` bool, `q` max 200 chars; trim category and search; preserve current 422 behavior). Create `backend/src/due_track/api/serializers.py` with `record_to_due_item(record, tz)` moved verbatim from `backend/src/due_track/api/routes/items.py`. Refactor `backend/src/due_track/api/routes/items.py` to use both without changing the dashboard response.
- [X] T007 [P] Add strict timeline schemas to `backend/src/due_track/api/schemas.py`: import `Urgency` from `due_track.domain.timeline`, then `TimelineEntry` (`item: DueItem`, `urgency: Urgency`, `seconds_until_due: int`) and `TimelineResponse` (`reference_time_utc: datetime`, `timezone: str`, `currency_code: str`, `entries: list[TimelineEntry]`). Both must use the existing `StrictModel` (`extra="forbid"`) and all fields are required.
- [X] T008 Write integration tests in `backend/tests/integration/api/test_timeline.py` for `GET /api/timeline`: every filtered active item appears exactly once; `reference_time_utc` equals `FIXED_NOW`; `timezone`/`currency_code` equal settings; chronological order with priority-descending/title-ascending/id tie-breakers; urgency and signed seconds match the domain functions; date-only items sit at end of local day; all four filters combine with AND; completed and deleted rows are excluded; empty results return `entries: []`; invalid `priority`, `category` length, `q` length, and `recurring` return 422.
- [X] T009 Implement `backend/src/due_track/api/routes/timeline.py` and register its router in `backend/src/due_track/api/app.py`. `GET /api/timeline` uses `ItemFiltersDep`, `list_active_items`, `record_to_due_item`, `classify_urgency`, `seconds_until_due`, and `NowDep`; returns `TimelineResponse` with server `reference_time_utc`, settings `timezone` and `currency`; sorts entries by due instant ascending, priority descending, case-insensitive title, then `item.id`; returns 200 with `entries: []` when empty. Add no storage or migration.
- [X] T010 [P] Merge the additive timeline surface from `specs/002-deadline-timeline/contracts/timeline.openapi.yaml` into `specs/001-due-track-v1/contracts/openapi.yaml`: add `GET /api/timeline` and `Urgency`, `TimelineEntry`, `TimelineResponse`. Reuse the existing `DueItem` and `ValidationError` components; do not alter or remove any existing path or schema.
- [X] T011 Add a timeline response assertion to `backend/tests/integration/api/test_openapi_contract.py`: create at least one item, call `/api/timeline`, assert `200`, and validate the body against the `TimelineResponse` schema. Keep the existing exact operation-parity test passing now that `/api/timeline` exists in both the app and the living contract.
- [X] T012 Add `test_timeline_1000_items_under_one_second` to `backend/tests/integration/api/test_performance.py`: seed 1,000 active items with a shared category, priority, one-time recurrence, and `Benchmark` title, call `/api/timeline` with `category`, `priority`, `recurring=false`, and `q=Benchmark`, assert the response contains 1,000 matching entries exactly once, and assert the elapsed time is under 1.0 second using the existing `MAX_SECONDS` threshold.

### Frontend data and design foundation

- [X] T013 [P] Add timeline wire types to `frontend/src/api/types.ts`: `Urgency`, `TimelineEntry` (`item: DueItem`, `urgency: Urgency`, `seconds_until_due: number`), and `TimelineResponse` (`reference_time_utc`, `timezone`, `currency_code`, `entries`). Keep existing item/history types unchanged.
- [X] T014 [P] Create `frontend/src/lib/timeline/format.ts` and `frontend/tests/timeline-format.test.ts`. Export `formatTimelineDue(iso, timezone, isDateOnly, locale?)` (exact due moment or `All day`), `formatTimelineDayHeader(iso, timezone, locale?)`, `formatTimelineTick(iso, timezone, horizon: '24h' | '7d' | '30d' | '90d' | '1y' | 'all', locale?)`, and `formatVisibleSpan(startMs, endMs, timezone, locale?)`. Use `Intl.DateTimeFormat` with an explicit `timeZone`; never read browser-local date/time getters. Include a DST-boundary test for `America/New_York` and assert date-only items never shift a day.
- [X] T015 Create `frontend/src/hooks/useTimeline.ts`: `timelineQueryKey`, `fetchTimeline(filters)` using `filtersToQueryString`, and `useTimeline(filters)` using query key `[...timelineQueryKey, filters]` with `keepPreviousData`, explicit `refetchOnWindowFocus: true`, and an adaptive `refetchInterval` function capped at 60 seconds and scheduled at the nearest positive `seconds_until_due` plus a small epsilon; keep `refetchIntervalInBackground` false. Anchor a `liveNowMs` value to `reference_time_utc` plus `performance.now()` elapsed time, update it on a 15-second tick, and reset the anchor on each successful response. Export the reference time and anchor helpers for tests.
- [X] T016 Create `frontend/src/lib/queryKeys.ts` exporting `itemsQueryKey`, `historyQueryKey`, `timelineQueryKey`, `invalidateDeadlineQueries(queryClient)` (items + timeline), and `invalidateHistoryAndDeadlines(queryClient)` (history + items + timeline). Update `frontend/src/hooks/useItems.ts`, `frontend/src/hooks/useCompleteItem.ts`, `frontend/src/hooks/useHistory.ts`, and `frontend/src/hooks/useTimeline.ts` to use the shared keys and invalidation helpers. Preserve existing named re-exports (`itemsQueryKey`, `historyQueryKey`, `timelineQueryKey`) so current imports keep working; every create/update/delete/complete/undo/history-delete must invalidate the timeline.
- [X] T017 [P] Add the timeline design tokens and theme mappings to `frontend/src/styles/index.css` exactly as specified in [plan.md](./plan.md) §Color tokens: `--timeline-paper`, `--timeline-grid`, `--timeline-rule`, `--timeline-tick`, `--timeline-now`, `--timeline-now-foreground`, `--timeline-overdue`, `--timeline-overdue-soft`, `--timeline-imminent`, `--timeline-imminent-soft`, `--timeline-soon`, `--timeline-soon-soft`, `--timeline-later`, `--timeline-later-soft`, `--timeline-cluster`, `--timeline-cluster-foreground`, `--timeline-highlight`, and `--timeline-edge`. Define light values in `:root`, dark values in `.dark`, and `--color-timeline-*` aliases under `@theme inline`. Add a reduced-motion block that removes lifts, pulses, and crossfades. Do not alter existing semantic tokens.

**Checkpoint**: `GET /api/timeline` is documented, tested, and performs under one second; the frontend has types, a server-anchored query hook, shared invalidation, formatting, and tokens. User stories can begin.

---

## Phase 3: User Story 1 — See every deadline in time (Priority: P1) 🎯 MVP

**Goal**: Open a Timeline destination that plots every active deadline against a server-authoritative now line, with exact due moments, two-unit countdowns, overdue/due-now/date-only distinctions, live updates, and empty/loading/error states.

**Independent Test**: Create deadlines that are overdue, due now, minutes away, hours away, days away, weeks away, and months away, including a date-only item. Open Timeline and confirm each appears exactly once at the correct position around the now line, with the exact due moment and an accurate remaining/overdue duration, and that the view updates without a reload as time passes.

### Tests for User Story 1

- [X] T018 [P] [US1] Write `frontend/tests/countdown.test.ts` for `formatDuration`/`formatCountdown`: two largest non-zero units from years (365 days), months (30 days), weeks, days, hours, minutes; zero units omitted; floor behavior; `365d → 1y`, `30d → 1mo`, `7d → 1w`, `60s → 1m`, `59s → <1m`; overdue uses `Overdue · …`; due-now returns `Due now`; unit abbreviations stay stable for singular and plural (`1d`, `2d`); negative and zero inputs.
- [X] T019 [US1] Implement `frontend/src/lib/timeline/countdown.ts` to satisfy T018. Export `formatDuration(seconds: number)` and `formatCountdown(secondsUntilDue: number, urgency: Urgency)`. `formatCountdown` must use the server-supplied urgency for the status word (`Overdue · …`, `Due now`, `in …`) and the signed seconds only for the duration text; never re-derive urgency thresholds.
- [X] T020 [P] [US1] Write `frontend/tests/horizons.test.ts` for `resolveTimelineWindow`: 24h, 7d, 30d, 90d, 1y, and all-time spans; default 30d includes every overdue deadline and the next 30 days; when no future deadline is inside 30 days, extend the forward edge to the nearest future deadline; all-time starts at the earliest overdue (or now) and ends at the latest deadline (or now); now always lies inside the window; window duration is positive; a selected entry outside a new window extends the nearest edge just enough; manual edge reveal is monotonic and never shrinks; reset restores the horizon window.
- [X] T021 [US1] Implement `frontend/src/lib/timeline/horizons.ts` to satisfy T020. Export `TimeHorizon`, `HORIZONS`, `DEFAULT_HORIZON = '30d'`, `resolveTimelineWindow({ horizon, nowMs, entries, selectedId, revealedEdges })`, `revealEdge(window, edge, boundaryMs)`, and `resetReveals()`. Ensure `endMs > startMs`; when no entries or an empty span would result, use a one-millisecond window around now. Use UTC epoch milliseconds only; no browser-local date math.
- [X] T022 [P] [US1] Write `frontend/tests/timeline.test.tsx` for the US1 baseline: Timeline nav link exists without removing Deadlines/History; the page renders every entry exactly once in chronological DOM order; exact due moment and countdown text are visible; overdue entries sit below/after the now line and show elapsed time; due-now entries show `Due now`; date-only entries show `All day` and a distinct node shape; the now line is labelled; loading, empty, error, all-overdue, and all-far-future states render; the empty state can open the create form; a 15-second tick updates countdowns; a mutation invalidation refreshes the timeline without a manual reload.
- [X] T023 [P] [US1] Build `frontend/src/components/timeline/TimelineAxis.tsx` and `frontend/src/components/timeline/TimelineMarker.tsx`. Axis: hairline rule, date/time ticks from the resolved window (a simple evenly spaced set in US1; measured density arrives in US2), tick labels formatted with the API timezone, `NOW` tab. Marker: future above the rule, overdue below it; shape by urgency/date-only; exact due moment (`NOV 07 · 09:00` or `ALL DAY`), countdown, title clamp, priority text chip (`C/H/M/L` with accessible label), edge-aware card alignment, 1 px stem, tabular numerals. Accept `selected`/`onSelect` props and expose `aria-current` and a visible selected ring; full details arrive in US3. Use the tokens from T017 and the plan's typography; do not encode status by color alone.
- [X] T024 [US1] Build `frontend/src/components/timeline/TimelineCanvas.tsx` and `frontend/src/components/timeline/TimelineLegend.tsx`. Canvas composes the axis, now line, and markers; renders the horizontal ledger at ≥1024 px and a basic chronological vertical list below it; uses `useMemo` for derived positions and memoized markers; has no horizontal page scrolling at the US1 widths. Legend explains above/below, now, overdue, and date-only shapes.
- [X] T025 [P] [US1] Build `frontend/src/components/timeline/TimelineStates.tsx`: skeleton ledger with `aria-busy` and a reduced-motion-safe shimmer; initial error with `role="alert"` and a Try again action; empty ledger with `Nothing on the ledger yet.` and a New deadline button; no-results message; all-overdue contextual note; all-far-future contextual note. Keep the rule/filters visible where the state allows.
- [X] T026 [US1] Build `frontend/src/pages/TimelinePage.tsx` and wire the destination: header `Time, laid bare.`, a one-sentence deck, ledger summary (next deadline/countdown, overdue count, active count, `as of` reference time), `useTimeline` with default filters, default 30d window, now line and live countdowns, `New deadline` dialog using `ItemForm` + `useCreateItem`, loading/error/empty handling, stale-data behavior, and basic `selectedItemId` state wired to marker click/`Enter` (detail rendering arrives in US3). Add `/timeline` to `frontend/src/App.tsx` and `Timeline` to `NAV_ITEMS` in `frontend/src/components/AppShell.tsx` without changing Deadlines or History.
- [X] T027 [US1] Run `frontend/tests/countdown.test.ts`, `frontend/tests/horizons.test.ts`, and `frontend/tests/timeline.test.tsx`; run the existing `frontend/tests/dashboard.test.tsx` and `frontend/tests/history.test.tsx`; run `npm run build`. Fix US1 failures only. Confirm the default 30d view includes all overdue items, the now line is visible, and create-from-empty works.

**Checkpoint**: US1 is fully functional and independently testable. This is the MVP; stop and validate before starting US2.

---

## Phase 4: User Story 2 — Shape the timeline to the horizon that matters (Priority: P2)

**Goal**: Make the timeline readable at any density or width: six horizons, edge summaries that reveal hidden deadlines, in-place clustering, shared filters, measured tick density, and a vertical ledger on narrow screens and at 200% zoom.

**Independent Test**: Seed a dense mix across hours, days, months, and years, including 20 deadlines at one instant and 1,000 active deadlines. Switch horizons, resize from 320 px to 1920 px, apply filters, and confirm labels never overlap, edge summaries account for every hidden deadline, clusters expand in place, and the selected item stays visible.

### Tests for User Story 2

- [X] T028 [P] [US2] Write `frontend/tests/geometry.test.ts`: `positionFor` ratio/clamp; tick interval choice yields 3–8 labels at 320, 768, and 1440 px for each horizon; clustering groups 20 same-instant entries into one cluster and preserves chronological order; cluster threshold is `markerWidth + 8` (~148 px); edge summaries count/boundary left and right; 1,000-item geometry completes without pathological behavior; no two expanded rows overlap.
- [X] T029 [P] [US2] Extend `frontend/tests/timeline.test.tsx` with US2 behavior: switching among all six horizons updates axis labels/positions; default 30d behavior; right/left edge summaries appear with counts; activating an edge reveals the smallest span including the summarized deadlines while keeping now and selection visible; `Reset span` appears after a manual reveal; clusters show their count, expand in place, expose all 20 same-instant entries, and restore focus on `Esc`; FilterBar applies category/priority/recurrence/search with AND semantics; no-results state; narrow viewport (with `matchMedia`/`ResizeObserver` test doubles) switches to the vertical ledger without horizontal page scrolling; selection survives horizon/resize; 1,000-entry render smoke test completes within a generous 2-second budget and bounded marker count.
- [X] T030 [US2] Implement `frontend/src/lib/timeline/geometry.ts` to satisfy T028: `positionFor(dueMs, startMs, endMs)`, `clampRatio`, `chooseTickInterval(startMs, endMs, width, horizon)`, `buildTicks`, `clusterMarkers(entries, width, window)`, and `summarizeEdges(entries, window)`. Clustering is greedy over due-sorted anchors when adjacent pixel gaps are below `markerWidth + 8` (~148 px); cluster x is the first/mean anchor; clustering is `O(n log n)`. Edge summaries return `count`, `boundary`, and `edge`.
- [X] T031 [P] [US2] Build `frontend/src/components/timeline/HorizonControl.tsx`: a six-option segmented control (`24h`, `7d`, `30d`, `90d`, `1y`, `All`), each target at least 2.5 rem tall, `aria-pressed` or a radiogroup with arrow-key movement, visible focus, and an accessible group label. It reports the selected horizon and does not own window state.
- [X] T032 [US2] Build `frontend/src/components/timeline/TimelineToolbar.tsx`: horizon control, visible-span readout in the API timezone, `Jump to now`, an `Updating…` polite indicator when fetching with previous data, and a `Reset span` action when manual edge reveals exist. Integrate it below the TimelinePage summary.
- [X] T033 [P] [US2] Build `frontend/src/components/timeline/TimelineCluster.tsx`: stacked-paper badge with serif count and visible `N deadlines here`; a real button with `aria-expanded`/`aria-controls`; expands an anchored panel in place at the cluster x without changing the horizon; lists each entry as a focusable row with time, title, countdown, and status; caps the panel height and scrolls internally beyond eight rows; `Esc` collapses and restores focus to the cluster.
- [X] T034 [P] [US2] Build `frontend/src/components/timeline/TimelineEdgeSummary.tsx`: dashed left/right summaries (`← 3 earlier`, `12 later →`) with count and direction; a button with an explicit action label; activating it calls `revealEdge` to the earliest hidden left boundary or latest hidden right boundary; it disappears when no entries remain outside that edge and never shrinks the window.
- [X] T035 [P] [US2] Create `frontend/src/hooks/useElementWidth.ts` using `ResizeObserver`, with a safe fallback for environments without it. Return the measured content width and a ref; no layout reads during render.
- [X] T036 [US2] Update `frontend/src/components/timeline/TimelineCanvas.tsx` to use `useElementWidth` for tick density and clustering, render ticks from `buildTicks`, render clusters and edge summaries, and switch layouts with a new `frontend/src/hooks/useMediaQuery.ts` hook: horizontal ledger at ≥1024 px; vertical ledger below it with sticky local-day headers, a full-width `NOW` divider after overdue entries and before due-now/future entries (due-now cards align with the divider label), top/bottom bound rows for out-of-window entries, and `content-visibility: auto`. Ensure no fixed pixel height clips content and no horizontal page scrolling occurs at 320–1023 px or 200% zoom.
- [X] T037 [US2] Integrate `FilterBar` into `frontend/src/pages/TimelinePage.tsx` with the shared `ItemFilters` and `EMPTY_FILTERS`: category options from timeline entries, priority/recurrence/search AND semantics, Clear filters, no-results state, reset manual edge reveals on filter or horizon change, and preserve the selected entry and approximate position after the view settles.
- [X] T038 [US2] Run `frontend/tests/geometry.test.ts`, `frontend/tests/timeline.test.tsx`, the 1,000-item geometry/render smoke test, and `npm run build`. Fix US2 failures in `frontend/src/lib/timeline/`, `frontend/src/components/timeline/`, and `frontend/src/pages/TimelinePage.tsx`. Confirm every hidden active deadline is accounted for by a cluster or an edge summary at every horizon, and that no labels overlap at 320, 768, 1024, 1440, and 1920 px.

**Checkpoint**: US1 and US2 are fully functional. The timeline is flexible across density, horizon, filters, and screen width; the selected item survives view changes.

---

## Phase 5: User Story 3 — Act on a deadline without losing place (Priority: P3)

**Goal**: Inspect full deadline details, add/edit/complete/delete from the timeline, preserve focus and position after actions, and make the whole flow keyboard- and screen-reader-operable with reduced-motion support.

**Independent Test**: Starting on Timeline, add a deadline that matches the filters and one that they exclude, inspect details, edit, complete, and delete with confirmation, then repeat using only the keyboard (`J`, `K`, `Home`, `End`, `Enter`, `C`, `E`, `Delete`, `Esc`). Confirm the selected horizon never jumps, focus moves to the nearest remaining deadline, and assistive text carries due moment, remaining time, and status.

### Tests for User Story 3

- [X] T039 [P] [US3] Extend `frontend/tests/timeline.test.tsx` with US3 behavior: selecting a marker opens the detail rail/dialog with title, exact due moment, countdown/status, category, priority, amount, recurrence, and full notes; edit updates in place and keeps selection; complete removes the entry, records history through the existing hook, and moves focus to the nearest remaining chronological entry; delete shows confirmation, cancel changes nothing, confirm removes it and preserves history; a created item matching filters is selected/highlighted without changing horizon; a created item excluded by filters shows a named `role="status"` notice with Clear filters and highlights after clearing; `J`/`K`/`Home`/`End`/`Enter`/`C`/`E`/`Delete`/`Esc` work with visible focus; each marker has an accessible name with due/remaining/status; a single polite live region announces selection/actions but not ticks; reduced-motion mode removes non-essential animation.
- [X] T040 [P] [US3] Extract the existing `recurrenceSummary` helper from `frontend/src/components/ItemCard.tsx` into `frontend/src/lib/recurrence.ts` and use it from both ItemCard and the new `frontend/src/components/timeline/TimelineDetail.tsx`. TimelineDetail must show title, exact due moment (API timezone), countdown/status, category, priority, formatted amount with `currency_code`, recurrence summary (frequency/interval/anchor/end/remaining), and full notes with `overflow-wrap: anywhere`. Accept action children/props for Complete, Edit, and Delete; use display/sans typography from the plan and tabular numerals.
- [X] T041 [US3] Build `frontend/src/components/timeline/TimelineDetailShell.tsx`: sticky right rail at ≥1280 px, inline panel below the canvas at 1024–1279 px, and a shared dialog below 1024 px using `useMediaQuery`. Trap focus only while the dialog is open; restore focus to the invoking marker on close; support `Esc`.
- [X] T042 [US3] Extend the US1 selection state in `frontend/src/pages/TimelinePage.tsx` with detail shell rendering, click/`Enter` detail opening, stable selection across horizon/filter/resize, and clearing selection with nearest-remaining focus when filters remove it.
- [X] T043 [P] [US3] Build `frontend/src/hooks/useTimelineShortcuts.ts` on top of `frontend/src/hooks/useShortcuts.ts`: `J`/`K` move chronologically through the full sorted sequence (not just visible markers), auto-expanding the containing cluster; `Home`/`End` jump to first/last; `Enter` opens detail; `C` completes; `E` edits; `Delete` requests confirmation; `Esc` closes detail/cluster/help and restores focus. Add roving tabindex so one marker is in the tab order. Keep typing targets exempt.
- [X] T044 [US3] Add the edit flow to `frontend/src/pages/TimelinePage.tsx`: open `ItemForm` with the selected item, submit with `useUpdateItem`, keep the entry selected, preserve the horizon/window after the refetch, and extend the nearest window edge if the edited due instant would otherwise fall outside. Show server validation errors through the existing `ItemForm` error path.
- [X] T045 [US3] Add complete and delete flows to `frontend/src/pages/TimelinePage.tsx`: Complete uses `useCompleteItem`; Delete uses `ConfirmDialog` + `useDeleteItem`; both preserve the selected horizon/window and move focus to the nearest remaining deadline based on the pre-mutation chronological list (next later entry, otherwise previous earlier entry). For a recurring item, the existing complete response advances the same id: after refetch, select/highlight the advanced occurrence if it remains visible. Cancel leaves the item and focus unchanged. Surface action errors in a `role="alert"` strip without discarding stale data.
- [X] T046 [US3] Add create reconciliation and highlighting to `frontend/src/pages/TimelinePage.tsx`: after a successful create, await the timeline refetch with current filters; if the new id is present, select it, ensure the window includes it, apply the static `--timeline-highlight` outline, and announce `Added {title}. Highlighted on the timeline.`; if absent, show `Saved “{title}”, but the current filters hide it.` in a `role="status"` notice with a one-click Clear filters action. Clear filters refetches, reveals, selects, and highlights the item; keep the chosen horizon unchanged. Clear the highlight on the next selection; never auto-dismiss the filter-exclusion notice.
- [X] T047 [US3] Add accessibility polish across `frontend/src/components/timeline/` and `frontend/src/pages/TimelinePage.tsx`: generate complete `aria-label`s (title, priority label, exact due moment, countdown/status, category); keep the chronological `<ol>` DOM order independent of visual side; use `aria-expanded`/`aria-controls` for clusters, explicit action labels for edge summaries, and `aria-current` for selection; render one polite live region for selection/completion/deletion/focus/filter notices and never announce countdown ticks; add `prefers-reduced-motion` handling so nothing essential relies on animation. Integrate `ShortcutHelp` (`?`) and ensure focus rings are never clipped.
- [X] T048 [US3] Run `frontend/tests/timeline.test.tsx`, all existing frontend tests, and `npm run build`. Fix focus, announcement, and action failures in `frontend/src/pages/TimelinePage.tsx`, `frontend/src/hooks/useTimelineShortcuts.ts`, and `frontend/src/components/timeline/`. Confirm no keyboard trap, no lost horizon after 100 action cycles, and no action leaves the timeline inconsistent.

**Checkpoint**: All three user stories work together. The timeline is inspectable and actionable from keyboard, pointer, and assistive technology without losing time context.

---

## Phase 6: Polish & Cross-Cutting Concerns

**Purpose**: Final documentation, full-gate verification, accessibility/performance audit, and cleanup across all stories.

- [X] T049 [P] Update `README.md` and `CHANGELOG.md` for the Timeline destination, the read-only `GET /api/timeline` projection, the no-migration guarantee, and the constitution v1.1.0 `frontend-design` requirement. Keep existing Dashboard/History documentation accurate.
- [X] T050 Run every scenario in `specs/002-deadline-timeline/quickstart.md` against the local app at 320, 639, 768, 1024, 1280, 1440, and 1920 px, in light and dark themes, at 200% zoom, and with `prefers-reduced-motion: reduce`. Fix any clipping, overflow, overlap, focus, or contrast regressions.
- [X] T051 [P] Verify the no-migration claim: inspect `backend/src/due_track/db/migrations/` for an unchanged migration set, run the migration/startup tests, and confirm `backend/src/due_track/db/` has no new DDL. Confirm the timeline reads only existing `due_items` columns.
- [X] T052 Run the complete quality gate from `specs/002-deadline-timeline/quickstart.md`: `uv run pytest`, `uv run ruff check .`, `uv run ruff format --check .`, `uv run mypy src`, `npm run test:run`, `npm run lint`, and `npm run build`. All existing dashboard/history tests must pass unchanged; the only allowed lint output is the three pre-existing non-failing oxlint warnings.
- [X] T053 [P] Re-run and review the contract and performance gates: `backend/tests/integration/api/test_openapi_contract.py` must show exact operation parity and a valid `TimelineResponse`; `backend/tests/integration/api/test_performance.py` must keep the 1,000-item API under one second; the quickstart manual check must keep the UI usable within two seconds.
- [X] T054 [P] Audit every timeline text and essential graphic pair in `frontend/src/styles/index.css` and `frontend/src/components/timeline/` at 4.5:1 for text and 3:1 for essential graphics in both themes, including focus rings, now tab, countdowns, chips, clusters, and edge summaries. Adjust lightness only; preserve non-color cues (side, shape, text).
- [X] T055 [P] Add any missing regression coverage in `backend/tests/unit/domain/test_timeline.py` and `frontend/tests/timeline.test.tsx` for the spec's edge cases: DST/local midnight, exact 24-hour and 7-day boundaries, 20 identical instants, 1,000 items, all-overdue, all-far-future, long text, filter-excluded create, and 100 consecutive actions.
- [X] T056 Perform a final review of `backend/src/due_track/domain/timeline.py`, `backend/src/due_track/api/routes/timeline.py`, `frontend/src/hooks/useTimeline.ts`, `frontend/src/hooks/useTimelineShortcuts.ts`, `frontend/src/pages/TimelinePage.tsx`, `frontend/src/lib/timeline/`, and `frontend/src/components/timeline/`. Remove dead code and duplicated threshold logic, confirm React never reclassifies urgency, confirm all presentation uses the API timezone/reference time, and confirm no new dependencies or persisted timeline state were introduced.

---

## Dependencies & Execution Order

### Phase Dependencies

```text
Phase 1 Setup (T001–T003)
        │
        ▼
Phase 2 Foundational (T004–T017)  ← blocks every user story
        │
        ▼
Phase 3 US1 (T018–T027)  ← MVP baseline
        │
        ▼
Phase 4 US2 (T028–T038)
        │
        ▼
Phase 5 US3 (T039–T048)
        │
        ▼
Phase 6 Polish (T049–T056)
```

- **Setup (Phase 1)**: No dependencies; T002 and T003 can run in parallel after T001.
- **Foundational (Phase 2)**: Depends on Setup. Blocks all user stories. Backend (`T004–T012`) and frontend foundations (`T013–T017`) can be staffed in parallel.
- **US1 (Phase 3)**: Depends on Foundational. No dependency on US2 or US3.
- **US2 (Phase 4)**: Depends on US1. It adds horizons, clustering, edge summaries, filters, and responsive behavior to the US1 timeline; it is independently testable after US1.
- **US3 (Phase 5)**: Depends on US2 (focus handling must account for clusters and edge-revealed entries). It is independently testable after US1/US2.
- **Polish (Phase 6)**: Depends on all desired stories.

### Key Intra-Phase Ordering

- **Backend domain**: T004 (failing tests) → T005 (implementation).
- **Backend API**: T006/T007 may run in parallel; T008 (failing integration tests) → T009 (route) → T011 (contract assertion); T010 (contract update) can run alongside T006/T007 and must precede T011. T012 follows T009.
- **Frontend foundation**: T013 → T015 → T016; T014 and T017 are independent.
- **US1**: T018 → T019; T020 → T021; T022 is written first; T023 → T024; T025 is independent; T026 depends on T021, T023–T025; T027 validates.
- **US2**: T028 → T030; T029 is written before UI work; T031/T033/T034/T035 are independent components; T032 depends on T031; T036 depends on T030/T035 and the canvas from T024; T037 depends on T036; T038 validates.
- **US3**: T039 is written first; T040 → T041; T043 is independent of T040; T042 depends on T041; T044–T047 build on T042/T043; T048 validates.
- **Polish**: T049–T055 may run in parallel where marked; T056 follows all of them.

### User Story Dependencies

- **US1 (P1)**: No dependencies on other stories; deliver first as the MVP.
- **US2 (P2)**: Builds on the US1 page/canvas but changes only additive view behavior. Its independent test starts from the US1 baseline and verifies horizon, cluster, filter, and responsive behavior.
- **US3 (P3)**: Builds on US1/US2 for selection and focus handoff. Its independent test verifies actions and accessibility without requiring a new backend endpoint.

### Parallel Opportunities

- Setup: T002 and T003.
- Foundational backend: T004, T006, T007, and T010 are separate files and can run in parallel after Setup.
- Foundational frontend: T013, T014, and T017 are separate files and can run in parallel.
- US1: T018, T020, and T022 are separate test files; T023 and T025 are separate component files.
- US2: T028 and T029 are separate test files; T031, T033, T034, and T035 are separate component/hook files.
- US3: T039, T040, and T043 are separate files.
- Polish: T049, T051, T053, T054, and T055 are separate files/audits.

---

## Parallel Example: User Story 1

```bash
# Write the three US1 test layers together:
Task: "Write frontend/tests/countdown.test.ts for the two-unit ladder"
Task: "Write frontend/tests/horizons.test.ts for default-window rules"
Task: "Write frontend/tests/timeline.test.tsx for the US1 baseline"

# After T021 and T022 are in place, build independent visual pieces together:
Task: "Build frontend/src/components/timeline/TimelineAxis.tsx and TimelineMarker.tsx"
Task: "Build frontend/src/components/timeline/TimelineStates.tsx"
```

## Parallel Example: User Story 2

```bash
# Write pure geometry expectations and the US2 UI expectations together:
Task: "Write frontend/tests/geometry.test.ts"
Task: "Extend frontend/tests/timeline.test.tsx with US2 scenarios"

# After T030, build independent controls and summaries together:
Task: "Build frontend/src/components/timeline/HorizonControl.tsx"
Task: "Build frontend/src/components/timeline/TimelineCluster.tsx"
Task: "Build frontend/src/components/timeline/TimelineEdgeSummary.tsx"
Task: "Create frontend/src/hooks/useElementWidth.ts"
```

## Parallel Example: User Story 3

```bash
# Write the US3 action/accessibility expectations first:
Task: "Extend frontend/tests/timeline.test.tsx with detail, actions, keyboard, and filter-exclusion cases"

# Build independent detail and keyboard pieces together:
Task: "Build frontend/src/components/timeline/TimelineDetail.tsx"
Task: "Build frontend/src/hooks/useTimelineShortcuts.ts"
```

---

## Implementation Strategy

### MVP First (User Story 1 Only)

1. Complete Phase 1: Setup.
2. Complete Phase 2: Foundational — this is the blocking API/query/design foundation.
3. Complete Phase 3: US1.
4. **STOP and VALIDATE**: run T027 and the US1 independent test. Confirm the default 30d ledger, now line, exact due moments, countdowns, overdue/date-only semantics, empty state, create form, and live updates.
5. Demo the MVP. Do not start US2 until US1 is green.

### Incremental Delivery

1. Setup + Foundational → backend projection and frontend data layer ready.
2. US1 → default ledger MVP; validate independently.
3. US2 → horizons, clusters, edge summaries, filters, responsive/zoom; validate independently.
4. US3 → detail, actions, keyboard, announcements, reduced motion; validate independently.
5. Polish → documentation, full gates, contrast, performance, edge-case regressions.

### Parallel Team Strategy

- **Backend developer**: T004–T012 (domain, filters/serializer, schemas, route, contract, tests) while the frontend developer works on T013–T017.
- After Foundational, one developer owns US1 while another prepares US2 pure helpers/tests; US2 UI starts once US1 is stable.
- One developer owns US3 detail/shortcuts while another owns US3 action flows; both converge on T048.
- Polish audits can be split by file: docs, migrations, contract/perf, contrast, and regression coverage.

---

## Notes

- `[P]` tasks touch different files and may run concurrently once their prerequisites are complete.
- `[Story]` labels map each task to the spec's user stories for traceability.
- Tests are not optional: the plan and constitution require them. Confirm each test fails before implementing.
- Keep the existing Dashboard and History behavior, contracts, and tests unchanged.
- Do not add tables, columns, indexes, migrations, persisted timeline state, or new runtime dependencies.
- Do not reimplement overdue or urgency thresholds in React. Use the API's `urgency`, `seconds_until_due`, and `reference_time_utc`.
- Always format dates with `Intl.DateTimeFormat` and the API-provided `timezone`; never use browser-local getters for timeline presentation.
- Commit after each task or logical group. Stop at each checkpoint to validate the story independently.
