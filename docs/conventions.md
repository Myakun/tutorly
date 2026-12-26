# Conventions

Coding rules for the whole repo. Jump to the section you need:
[Go](#go) · [TypeScript](#typescript) · [Database](#database) ·
[Git](#git).

## Go

### Errors
Always wrap: `fmt.Errorf("saving session: %w", err)`.

### Context
Propagate through all IO-touching methods. First parameter, no
exceptions.

### Interfaces
Define in consumer package, not implementer. Keep them small.

### Constructors
`NewX(deps...) *X` returns concrete type, not interface.

### IDs
UUIDv7 via `github.com/google/uuid`.

### Time
Inject `Clock` interface. Never call `time.Now()` in business
logic directly.

### Logging
`slog` with structured fields. No `fmt.Println` or `log.Printf` in
production code.

### Config
Single struct, loaded once at startup from env vars.

### Testing
- Table-driven tests when parameters vary
- `testify/require` for assertions
- `testcontainers-go` for integration tests against real Postgres
- Hand-written fakes over `testify/mock`
- Test behavior, not private helpers

## TypeScript

### Type safety
- Strict mode on
- No `any` without a comment explaining why
- No `as` casting outside parsing boundaries

### Runtime validation
`zod` for all external data: API responses, user input, form data.

### State
- `tanstack/react-query` for server state
- `useState`/`useReducer` for local component state
- Context sparingly, only for truly global concerns (auth, theme)

### Components
- Function components only, no class components
- Keep component files under ~200 lines, extract when larger
- Co-locate styles, tests and small helpers next to component
- One component per file (except trivial helpers used only there)

### Routing
TanStack Router. Routes defined in `src/routes/`. Use typed
params and loaders; never parse URL strings manually.

### Imports
Absolute imports via `@/` alias, no `../../../`.

## Database

### Engine
Postgres 16+, pgvector extension for embeddings.

### Table conventions
- Every table has: `id` (UUIDv7), `created_at`, `updated_at`
- Soft deletes via `deleted_at` for user-owned data
- Foreign keys always indexed

### Naming
- Tables: plural snake_case (`users`, `sessions`, `pronunciation_reports`)
- Columns: snake_case
- Indexes: `idx_<table>_<column>`
- Foreign keys: `fk_<table>_<referenced_table>`

### Migrations
- goose, SQL files only
- One concern per migration
- Never edit a migration after it's applied in any environment
- `-- +goose Up` and `-- +goose Down` always present

## Git

### Branching
Trunk-based. Branch from `main`, merge via PR, squash on merge.

### Branch names
- `feat/add-session-create`
- `fix/audio-chunk-missing`
- `refactor/extract-speech-port`
- `docs/update-architecture`

### Commits
Imperative present tense, under 72 chars for subject.
- Good: `add session creation endpoint`
- Bad: `Added session creation endpoint.`

### PRs
- One concern per PR
- Rebase on `main` before merge
- No direct commits to `main`
- CI must pass
