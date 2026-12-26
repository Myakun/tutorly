# AGENTS.md

Entry point for AI coding agents (Claude Code, Cursor, etc.) and
new contributors. For deeper context, follow the links at the bottom.

## Project

Tutorly — AI tutor that listens to live language-learning sessions
and gives real-time pronunciation and grammar feedback. Monorepo
with Go backend and React SPA (Vite).

## Repo layout

```
tutorly/
├── api/              # Go backend (REST + WebSocket)
├── web/              # React + Vite SPA
├── mobile/           # React Native (not started)
├── shared/           # shared protocol types
├── docs/             # architecture, conventions, decisions
└── docker-compose.yml
```

## Setup

Prerequisites: Go 1.25+, Node 22+, pnpm, Docker.

```bash
docker compose up -d
cd api && go mod download && go run ./cmd/api
cd web && pnpm install && pnpm dev
```

## Common commands

```bash
# Tests
cd api && go test ./...
cd web && pnpm test

# Lint
cd api && golangci-lint run
cd web && pnpm lint

# New migration
cd api && goose -dir migrations/postgres create <name> sql

# Apply migrations
cd api && goose -dir migrations/postgres postgres "$DATABASE_URL" up

# Production build
cd api && go build -o bin/api ./cmd/api
cd web && pnpm build
```

## Critical rules

- Match existing patterns before introducing new ones
- One concern per PR
- No secrets in commits — use `.env` (gitignored)
- No direct commits to `main`
- No TODOs in merged code

## Where to look

- **Architecture** (system design, layering, data flow): `docs/architecture.md`
- **Conventions** (Go, TypeScript, database, git): `docs/conventions.md`
- **Architecture decisions**: `docs/decisions/`
- **Runbooks**: `docs/runbooks/`

If the answer isn't here or in `docs/`, propose a pattern before
implementing.
