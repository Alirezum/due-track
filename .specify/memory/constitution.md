<!--
Sync Impact Report
==================
Version change: 1.0.0 → 1.1.0
Bump rationale: MINOR — adds a sixth principle requiring the `frontend-design` skill for
all frontend UI and visual-design work. This materially expands the project's design
governance without redefining existing principles.

Previous version:
- template (unversioned) → 1.0.0 — initial ratification.

Modified principles:
- None. Principles I–V remain unchanged.

Added principles:
- VI. Skill-Guided, Distinctive Frontend Design.

Added sections:
- Frontend Design Workflow under Technical Constraints
- Frontend design documentation requirement under Development Workflow

Removed sections:
- None

Follow-up TODOs:
- None. RATIFICATION_DATE remains 2026-11-04; LAST_AMENDED_DATE is 2026-11-05.
-->

# due-track Constitution

## Core Principles

### I. Deterministic Domain & Recurrence Logic

Overdue status, date boundaries, and future recurrence calculations MUST be deterministic
and isolated in a pure, UI-agnostic Python domain module. All timestamps and due dates
MUST be stored and processed in UTC ISO-8601 format; local timezone conversion MUST
happen only at the presentation boundary. Recurrence advancement (e.g., end-of-month
clamping, leap years, completion-to-next-due calculation) MUST be pure functions that
accept an explicit reference clock rather than calling `datetime.now()` implicitly.

Rationale: Deadline tracking lives or dies on predictable date math. Implicit system
clocks and scattered date logic make edge cases untestable and cause inconsistent
overdue states between the API and UI.

### II. Local-First, Single-User Privacy by Default

The application MUST operate entirely locally with SQLite as its single persistence
engine. The backend server MUST bind to loopback (`127.0.0.1`) by default. The tool MUST
NOT send user data over a network, collect telemetry, require an online service, or
implement authentication/multi-tenancy in v1. Any future networked sync or notification
feature requires a constitutional amendment.

Rationale: Personal deadlines, bills, and obligations are private. Local-first operation
guarantees zero latency, offline reliability, and zero cloud maintenance overhead.

### III. Data Safety & Atomic Persistence

User deadline records and completion history MUST NOT be silently lost or corrupted.
SQLite MUST run with `PRAGMA foreign_keys = ON` and Write-Ahead Logging (`WAL`) enabled
for safe, backup-friendly storage. Schema changes MUST be managed through versioned,
forward-and-backward-safe migrations. Destructive actions (hard-deleting a recurring
series or purging history) MUST require explicit user confirmation; completing or
archiving a due item MUST preserve audit history.

Rationale: A deadline tracker that loses or corrupts due dates is worse than paper.
Storage must remain trivially backup-friendly as a single local database file.

### IV. Clear API Boundary & Thin Client

All persistence, filtering, status grouping, and recurrence calculations MUST reside in
the FastAPI backend exposed strictly under `/api`. The React SPA MUST act purely as a
presentation and state-synchronization client. The frontend MUST NOT duplicate business
rules for calculating next recurrence dates or overdue thresholds. All `/api` requests
and responses MUST be validated by strict Pydantic schemas.

Rationale: Splitting domain rules across Python and TypeScript guarantees drift between
what the database records and what the dashboard displays.

### V. Simplicity, YAGNI & Verified Changes

v1 MUST remain free of background worker queues (Celery/Redis), external message brokers,
or microservices. Recurrence generation and overdue evaluation MUST occur synchronously
on read/write operations. Every behavior change MUST include automated tests, and bug
fixes MUST include a regression test. Changes SHOULD be the smallest reversible step
that satisfies the active specification.

Rationale: The project is focused; predictable quality gates and minimal dependency
surface area matter more than speculative scalability.

### VI. Skill-Guided, Distinctive Frontend Design

Every frontend UI or visual-design change MUST begin by loading and following the
`frontend-design` skill. This includes new pages, layouts, components, typography,
color, spacing, responsive behavior, motion, empty/loading/error states, and interaction
states. Design decisions MUST be deliberate and specific to due-track's subject matter
rather than template defaults, while remaining within the product specification, the
active implementation plan, and this constitution.

The skill is guidance, not authority: the feature specification, approved plan, and this
constitution take precedence. All frontend work MUST still satisfy the Keyboard-First UX,
WCAG 2.1 AA contrast, reduced-motion, 200% zoom, and light/dark theme requirements.
Interface copy, layout, and interaction behavior MUST preserve the existing ledger-like
visual language unless the specification explicitly calls for a new visual direction.

Rationale: A deadline tracker is a daily-use tool whose clarity and calm depend on
coherent visual decisions. Skill-guided design prevents generic, inconsistent UI work
while preserving the project's established identity and accessibility promises.

## Technical Constraints

- **Backend Stack:** Python managed via `uv`, FastAPI under `/api`, and SQLite with
  explicit schema migrations and Pydantic validation.
- **Frontend Stack:** React SPA (Vite + TypeScript in strict mode). Frontend source
  remains in `frontend/` and MUST pass production build and type-check gates.
- **No Background Daemons in v1:** Overdue status is computed dynamically against the
  reference timestamp; next occurrences of recurring items are spawned transactionally
  upon completion.
- **Keyboard-First UX:** Interactive web views MUST remain keyboard-operable with visible
  focus states and quick-entry shortcuts.
- **Frontend Design Workflow:** Load and follow the `frontend-design` skill before any
  frontend UI or visual-design work. The active feature plan MUST record the resulting
  layout, typography, color-token, responsive, and interaction-state decisions before
  implementation.
- **Public Contracts:** The `/api` HTTP schema and SQLite schema change only with a
  documented migration or a MAJOR/MINOR amendment.

## Development Workflow

- Make atomic commits: one logical, reviewable change per commit.
- Update `README.md` and `CHANGELOG.md` for user-visible behavior or schema changes.
- Before committing, run the full quality gate: backend tests (`pytest`),
  linter/formatter (`ruff`), strict type-checking, and the frontend production build
  (`tsc -b && vite build`).
- Add or update unit tests for every domain or API behavior change; bug fixes MUST
  include a regression test covering the exact date/recurrence edge case.
- Frontend changes MUST document their design direction — layout, typography, color
  tokens, responsive behavior, empty/loading/error states, and keyboard/focus states —
  in the active feature plan, and MUST verify the `frontend-design` skill was loaded.
- Review every change for timezone safety, SQLite transaction safety, and strict
  adherence to the `/api` boundary.

## Git & Commit Policy

- **Atomic Commits:** Each individual task from `tasks.md` MUST be committed separately
  upon completion and test verification.
- **Convention:** All commit messages MUST follow the Conventional Commits specification:
  - Format: `<type>(<scope>): <short description>`
  - Allowed types: `feat`, `fix`, `refactor`, `test`, `chore`, `docs`, `style`.
  - Recommended scopes: `domain`, `api`, `db`, `ui`, `spec`.
- **Validation:** Never commit code that fails existing test suites, type-checkers, or
  linters.

## Governance

This constitution supersedes conflicting development practices. Amendments MUST include a
documented rationale, a semantic version bump, and an updated amendment date. MAJOR
versions remove or redefine governance incompatibly; MINOR versions add or materially
expand principles (such as introducing background reminders or auth); PATCH versions
clarify wording without changing meaning.

Every `/speckit.plan`, `/speckit.tasks`, and `/speckit.analyze` review MUST verify
compliance with these principles; deviations require explicit justification.

**Version**: 1.1.0 | **Ratified**: 2026-11-04 | **Last Amended**: 2026-11-05
