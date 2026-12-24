# Feature Specification: Deadline Timeline View

**Feature Branch**: `002-deadline-timeline`

**Created**: 2026-11-05

**Status**: Draft

**Input**: User description: "Add time-line to due-track. - i want a time line that user add the item and see in time like view how much left to reach and time have and soo ... - the time line must visually be perfect and flawless and flexible"

## Clarifications

### Session 2026-11-05

- Q: When a user adds a deadline from the timeline while active filters exclude that new deadline, what should the timeline do? → A: Keep filters authoritative; confirm the save with the new deadline's name and a one-click "Clear filters" action, then highlight the deadline once it is visible.
- Q: How precise should the remaining or overdue time text be at different distances? → A: Show the two largest units, rounded down (for example "in 2d 4h" or "in 3h 20m"), with "<1m" under one minute; overdue mirrors the same format.
- Q: What should "urgency" mean when the timeline visually distinguishes deadlines? → A: Time-based bands only — overdue, due now, due within 24 hours, due within 7 days, and later — with priority kept as a separate displayed attribute.
- Q: When a cluster or an edge summary stands for multiple hidden deadlines, how should the user reveal the individual deadlines? → A: In-place reveal — clusters expand at their position into individually focusable deadlines; edge summaries extend the axis to the smallest span that includes every summarized deadline, keeping the now line and selection visible.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - See every deadline in time (Priority: P1)

A single user opens the timeline and immediately sees active deadlines arranged along a continuous
chronological axis. A clearly marked "now" line anchors the view. Every deadline shows its due
moment and a human-readable countdown, so the user can tell what is overdue, what is due now, and
how much time remains without opening each item.

**Why this priority**: The core request is a spatial sense of time: where each obligation sits
relative to now and how long is left. Without this, the timeline adds no value over the existing
bucketed dashboard.

**Independent Test**: Create deadlines at varied moments — overdue, exactly now, in minutes, hours,
days, weeks, and months — then confirm each is represented once, positioned correctly relative to
now, and shows an accurate remaining or overdue time.

**Acceptance Scenarios**:

1. **Given** active deadlines spread across past and future, **When** the timeline opens, **Then**
   each deadline is represented exactly once at its correct relative position and the now line is
   clearly visible.
2. **Given** a future deadline, **When** it is displayed, **Then** its countdown shows the two
   largest applicable units, rounded down (for example "in 3d 4h" or "in 2h 15m"), while the exact
   due moment remains available.
3. **Given** an overdue deadline, **When** it is displayed, **Then** it appears before the now line,
   is labelled overdue with the elapsed time, and is distinguishable without relying on color alone.
4. **Given** a deadline due exactly at the current moment, **When** it is displayed, **Then** it sits
   on the now line, is labelled "Due now", and is not classified as overdue.
5. **Given** a date-only deadline, **When** it is displayed, **Then** it is positioned at the end of
   its local due day and is visually distinguished from a deadline with an exact time.
6. **Given** the timeline stays open as time passes, **When** a deadline crosses the current moment,
   **Then** the now line and countdowns update without a reload and the deadline becomes overdue.
7. **Given** the user adds, edits, completes, or deletes a deadline, **When** the action succeeds,
   **Then** the timeline reflects the change without a manual refresh.
8. **Given** no active deadlines, **When** the timeline opens, **Then** a clear empty state explains
   what the timeline will show and offers a way to add the first deadline.

---

### User Story 2 - Shape the timeline to the horizon that matters (Priority: P2)

The user can change the visible time horizon and rely on clustering and responsive layout so the
timeline stays readable whether the nearest deadline is minutes away or the list spans years. The view
adapts to the available screen width without losing information.

**Why this priority**: A timeline that only works for a handful of near-term items is not flexible
enough for real use. Horizon control, clustering, and responsive behavior are what make the view
usable as the list grows.

**Independent Test**: Create a dense mix of deadlines across hours, days, months, and years; switch
between horizons; resize the window; and confirm labels never overlap, hidden ranges are summarized,
and the view remains readable and navigable.

**Acceptance Scenarios**:

1. **Given** active deadlines at mixed distances, **When** the user selects a 24-hour, 7-day, 30-day,
   90-day, 1-year, or all-time horizon, **Then** the axis labels and positions update to match the
   selected range.
2. **Given** the default horizon, **When** the timeline opens, **Then** it covers overdue items plus
   the next 30 days, extending to the nearest upcoming item when that range is empty.
3. **Given** deadlines beyond the selected horizon, **When** the timeline is displayed, **Then** they
   are summarized at the appropriate edge with a count; activating the summary extends the axis to
   the smallest span that includes every summarized deadline, keeping the now line and selection
   visible, so no active deadline silently disappears.
4. **Given** several deadlines that would overlap at the current scale, **When** they are displayed,
   **Then** they cluster or stack without covering one another, the cluster shows how many deadlines
   it contains, and activating the cluster expands it in place into individually focusable deadlines.
5. **Given** 1,000 active deadlines, **When** the timeline is displayed and its horizon is changed,
   **Then** the view remains readable through clustering and interactions remain responsive.
6. **Given** category, priority, recurrence, and text-search conditions, **When** the user applies
   them on the timeline, **Then** they combine with AND semantics and the timeline reflects the
   filtered set.
7. **Given** a narrow screen, **When** the timeline is displayed, **Then** it becomes a vertical
   chronological reading order with no horizontal page scrolling.
8. **Given** a selected deadline, **When** the user changes the horizon or window size, **Then** the
   selected item remains visible and the timeline preserves its position.
9. **Given** light or dark theme and a 200% zoom level, **When** the timeline is displayed, **Then**
   no label is clipped, no essential control is lost, and no markers overlap unintentionally.

---

### User Story 3 - Act on a deadline without losing place (Priority: P3)

The user can focus a timeline entry, inspect its details, add a new deadline, edit it, complete it,
or delete it, then continue from the same point in time. The whole flow works from the keyboard.

**Why this priority**: A timeline is most useful when it is the place where the user both understands
and acts on an obligation. Preserving context after an action keeps the view efficient for repeated
use.

**Independent Test**: Starting from the timeline, add a deadline, inspect it, edit it, complete it,
delete another deadline with confirmation, and perform the same sequence using only the keyboard;
confirm focus and timeline position remain predictable throughout.

**Acceptance Scenarios**:

1. **Given** a timeline entry, **When** the user selects it, **Then** its title, exact due moment,
   remaining or overdue time, category, priority, amount, recurrence, and notes are available, with
   the full text accessible when truncated.
2. **Given** the user chooses to add a deadline that matches the current filters, **When** the new
   deadline is saved, **Then** it appears at the correct position and is highlighted without the user
   losing the current horizon.
3. **Given** the user chooses to add a deadline that the current filters would exclude, **When** the
   new deadline is saved, **Then** a confirmation names it and offers a one-click "Clear filters"
   action, and the deadline is highlighted once it becomes visible.
4. **Given** the user edits a deadline from the timeline, **When** the change is saved, **Then** the
   entry updates in place and remains selected.
5. **Given** the user completes a deadline, **When** the action succeeds, **Then** it leaves the
   active timeline, is recorded in completion history, and focus moves to the next deadline.
6. **Given** the user deletes a deadline, **When** deletion is confirmed, **Then** it leaves the
   timeline and its completion history is preserved; cancelling leaves everything unchanged.
7. **Given** the user works from the keyboard, **When** the timeline is focused, **Then** `J` and `K`
   move chronologically, `Enter` opens details, `C` completes, `E` edits, `Delete` asks for
   confirmation, and `Esc` closes overlays, with visible focus at every step.
8. **Given** an action removes the focused entry, **When** the timeline settles, **Then** focus moves
   to the nearest remaining deadline and the timeline does not jump to a different horizon.
9. **Given** a screen reader, **When** the timeline is read, **Then** every entry exposes its due
   moment, remaining or overdue time, and status as text, so position and color are not the only
   source of information.
10. **Given** reduced-motion preferences, **When** the timeline updates, **Then** essential
    information is still delivered without relying on animation.

---

### Edge Cases

- No active deadlines exist, or every deadline is filtered out.
- Every active deadline is overdue.
- Every active deadline is far in the future.
- A deadline is due exactly at the current moment.
- A future deadline crosses the current moment while the timeline is open.
- Multiple deadlines share the same due instant.
- A dense cluster contains more entries than can be shown individually at the current horizon.
- A date-only deadline approaches local midnight, including across a daylight-saving transition.
- An item is completed or edited in another view or browser tab while the timeline is open.
- A deadline's title, category, or notes are much longer than the available marker space.
- The selected horizon is much smaller or much larger than the spacing between deadlines.
- The window is resized, zoomed to 200%, or switched between light and dark theme.
- The user applies a filter combination that produces no matches.
- A deadline is saved while active filters exclude it.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: The application MUST provide a Timeline destination reachable from primary navigation
  without removing or replacing the existing dashboard or history views.
- **FR-002**: The timeline MUST represent every active deadline that matches the current filters
  exactly once, either as a marker within the selected horizon or in a directional overflow summary
  at the horizon edge, and MUST NOT display active deadlines excluded by those filters.
- **FR-003**: The timeline MUST position each marker according to its due moment relative to the
  application's current time and MUST show a clearly labelled now line.
- **FR-004**: The timeline MUST label the axis with intervals appropriate to the selected horizon so
  that positions can be read as dates and times rather than as abstract distances.
- **FR-005**: Every deadline MUST show both its exact due moment and a human-readable remaining or
  overdue duration.
- **FR-006**: Remaining and overdue durations MUST show the two largest non-zero units from a fixed
  ladder of years (365 days), months (30 days), weeks, days, hours, and minutes, rounded down, with
  zero-valued units omitted; durations under one minute MUST read "<1m". Values MUST refresh at least
  once per minute while the timeline is open, and the exact due moment MUST remain available.
- **FR-007**: A deadline due exactly at the current moment MUST be shown as "Due now" and MUST NOT be
  classified as overdue, consistent with the dashboard's status rules.
- **FR-008**: Overdue deadlines MUST appear before the now line and MUST show elapsed time; future
  deadlines MUST appear after the now line.
- **FR-009**: Date-only deadlines MUST be positioned at the end of their configured local due day and
  MUST be visually distinguished from deadlines with an exact time.
- **FR-010**: The now line and all countdowns MUST update automatically at least once per minute
  without a page reload.
- **FR-011**: Successful add, edit, complete, and delete actions MUST be reflected on the timeline
  without a manual refresh, and the timeline MUST reconcile with saved data when the application
  regains focus.
- **FR-012**: The timeline MUST offer 24-hour, 7-day, 30-day, 90-day, 1-year, and all-time horizons.
  The default MUST cover overdue deadlines plus the next 30 days, extending to the nearest upcoming
  deadline when that range is empty.
- **FR-013**: Deadlines outside the selected horizon MUST be summarized with a count and direction at
  the corresponding edge. Activating the summary MUST extend the visible time span to the smallest
  span that includes every deadline summarized at that edge, while keeping the now line and current
  selection visible.
- **FR-014**: When markers would overlap, the timeline MUST cluster or stack them so labels remain
  readable; a cluster MUST show its size, and activating it MUST expand the contained deadlines in
  place into individually focusable entries without changing the selected horizon.
- **FR-015**: The timeline MUST support the same category, priority, recurrence, and text-search
  filters as the dashboard, combined with AND semantics, and MUST reflect only the filtered result
  set.
- **FR-016**: Selecting a deadline MUST reveal its title, exact due moment, remaining or overdue
  time, category, priority, amount, recurrence, and notes, with truncated text available in full.
- **FR-017**: The user MUST be able to start adding a deadline from the timeline. A saved deadline
  that matches the current filters MUST appear at its correct position and be highlighted without
  changing the selected horizon. A saved deadline excluded by the current filters MUST produce a
  confirmation naming it with a one-click action to clear filters, and MUST be highlighted once it
  becomes visible.
- **FR-018**: The user MUST be able to edit, complete, and delete a deadline from the timeline;
  deletion MUST require explicit confirmation, completing MUST preserve history, and both actions
  MUST remove the deadline from active timeline views.
- **FR-019**: All timeline interactions MUST be keyboard-operable with visible focus, and
  chronological `J`/`K` navigation plus the existing `Enter`, `C`, `E`, `Delete`, and `Esc`
  shortcuts MUST remain consistent with the rest of the application.
- **FR-020**: When an action removes or relocates the focused deadline, focus MUST move to the nearest
  remaining deadline and the timeline MUST preserve its selected horizon and approximate position.
- **FR-021**: The timeline MUST adapt its layout to the available width, using a horizontal time axis
  where space allows and a vertical chronological reading order on narrow screens, with no horizontal
  page scrolling at any supported width.
- **FR-022**: The timeline MUST support light and dark themes and remain usable at 200% zoom without
  clipped labels, lost controls, or unintended marker overlap.
- **FR-023**: Status and urgency MUST be conveyed through text, position, and shape in addition to
  color, and all text and essential graphical elements MUST meet accessible contrast requirements.
  Urgency MUST use time-based bands only — overdue, due now, due within 24 hours, due within 7 days,
  and later — based on the same reference now as the countdowns, with priority displayed as a
  separate attribute.
- **FR-024**: The timeline MUST expose every entry's due moment, remaining or overdue time, and
  status to assistive technology, so graphical position is not the only source of information.
- **FR-025**: The timeline MUST respect reduced-motion preferences and MUST NOT rely on animation to
  convey information.
- **FR-026**: The timeline MUST provide clear empty, no-results, all-overdue, and all-far-future
  states, each explaining what is shown and what the user can do next.
- **FR-027**: Long titles, categories, and notes MUST truncate gracefully while remaining available in
  full through focus, hover, detail view, or assistive technology; no essential label may be clipped.
- **FR-028**: The timeline MUST be derived from existing deadline records and MUST NOT introduce new
  stored item data or change the semantics of completion history, undo, or deletion.
- **FR-029**: The application's configured timezone and reference time MUST govern timeline
  positioning, day boundaries, and countdowns so the timeline agrees with dashboard status
  classification.
- **FR-030**: Changing horizon, filtering, resizing, or zooming MUST preserve the selected deadline
  and keep it visible after the view settles.

### Key Entities

- **Timeline Entry**: A derived representation of one active deadline that is not stored separately,
  containing its due moment, remaining or overdue duration, status, time-based urgency band, and
  display position.
- **Timeline Cluster**: A derived grouping of entries whose markers would overlap at the current
  horizon, exposing a count and expanding in place into individually focusable entries.
- **Time Horizon**: The visible span, selected from the available horizons or extended by an edge
  reveal, which controls axis labels, marker positions, and edge overflow summaries.
- **Reference Now**: The application's authoritative current moment, used for the now line, all
  countdowns, and the transition from upcoming to overdue.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: 100% of active deadlines matching the current filters are represented exactly once,
  either as a marker or in an edge overflow summary, across every horizon.
- **SC-002**: Displayed remaining and overdue durations are rounded down to the stated precision,
  never overstate remaining time or understate overdue time, refresh at least once per minute, and
  never show a deadline due exactly now as overdue.
- **SC-003**: At least 90% of first-time users can identify the next deadline and its remaining time
  within 10 seconds of opening the timeline.
- **SC-004**: At least 90% of users can switch to a different horizon and locate a specific deadline
  within 15 seconds.
- **SC-005**: With 1,000 active deadlines, the timeline becomes usable within 2 seconds and horizon
  or filter changes settle within 1 second.
- **SC-006**: The timeline displays without horizontal page scrolling and without overlapping labels
  at its default horizon from 320 pixels through 1920 pixels wide.
- **SC-007**: 100% of timeline actions are reachable by keyboard, with visible focus and no keyboard
  trap.
- **SC-008**: All timeline text and essential graphical elements meet WCAG 2.1 AA contrast, and
  neither status nor urgency is conveyed by color alone.
- **SC-009**: A newly added or edited deadline that matches the active filters appears at its correct
  position within 1 second of a successful save; when filters exclude a newly added deadline, the
  confirmation and one-click clear-filters action appear within 1 second.
- **SC-010**: When 20 deadlines share the same due instant, all 20 remain discoverable through
  clustering.
- **SC-011**: Across a 24-hour session spanning local midnight and a daylight-saving transition, the
  now line and countdowns remain correct and deadlines cross from upcoming to overdue at the right
  moment.
- **SC-012**: Across 100 consecutive add, edit, complete, and delete actions from the timeline, no
  action loses the user's horizon or leaves the view in an inconsistent state.

## Assumptions

- The timeline is a new top-level view; the existing dashboard and history views remain available and
  unchanged in purpose.
- Only active deadlines appear. Completed and deleted deadlines leave the timeline, and completion
  history remains the place to review past work.
- The timeline is a projection of existing deadline data. It adds no new item fields, no new stored
  data, and no new history semantics.
- The requested "time have" is interpreted as time remaining until the due moment, and as time
  elapsed once overdue. It is not a progress fraction from creation to due, and no time-spent
  tracking is added.
- Deadline creation and full editing continue to use the existing item form, opened from the
  timeline.
- Horizon and filter choices are session-only and reset to sensible defaults on a new visit,
  consistent with the dashboard's filter behavior.
- Active filters remain authoritative: the timeline never displays a deadline excluded by them. A
  newly saved deadline that falls outside the filters is confirmed by name with a one-click
  clear-filters action.
- The default horizon shows overdue deadlines plus the next 30 days; deadlines outside the selected
  horizon are always summarized rather than silently omitted.
- "All time" includes every active deadline, however far in the future.
- The configured application timezone and the application's current time are the single source of
  truth for positioning, countdowns, and day boundaries.
- Multiple browser tabs are not synchronized in real time; the timeline reconciles with saved data
  when the application regains focus.
- The timeline serves one local user and inherits the existing privacy, offline, and no-telemetry
  constraints.
- "Visually perfect and flawless" is interpreted as a polished, consistent, accessible result under
  the defined screen widths, zoom levels, themes, and data volumes rather than an unlimited visual
  scope.
- The timeline may introduce a distinctive time-focused visual language while remaining consistent
  with the application's existing typography, spacing, theme, and interaction conventions.
- Urgency is a time-based display band and never replaces or reorders priority; priority remains a
  separate attribute shown with each deadline.
- Drag-and-drop rescheduling, reminders, notifications, calendar synchronization, and historical
  playback are not required for this feature.

### Out of Scope

- Dragging a deadline along the timeline to change its due date.
- Editing every deadline field inline on the timeline; the existing form remains authoritative.
- Showing completed or deleted deadlines on the timeline.
- Historical playback, animations of past time, or forecasting.
- Reminders, notifications, calendar export, or external calendar synchronization.
- Multi-user sharing, collaboration, or network sync.
- User-defined themes, per-item colors, or custom timeline palettes.
- Native mobile applications.
