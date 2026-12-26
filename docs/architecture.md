# Architecture

## System overview

Tutorly captures live audio from a client (web/mobile), streams it
to the backend over WebSocket, and returns pronunciation and
grammar feedback in near real-time. Session reports are stored for
later review.

## Layering (api/)

```
api/
├── cmd/              # entry points
├── internal/
│   ├── domain/       # entities, value objects, domain errors
│   ├── application/  # use cases, ports
│   └── infrastructure/
│       ├── postgres/
│       ├── redis/
│       ├── azure/    # STT, pronunciation assessment
│       └── anthropic/
└── pkg/              # reusable, no project-specific logic
```

Dependency direction: `infrastructure → application → domain`.
Domain imports nothing from application or infrastructure.

## Use cases: Command / Handler / Result

Each use case is a command struct, a handler, and a result struct.
Handlers are the only place that orchestrates repositories and
external ports.

```go
type CreateSessionCommand struct {
    UserID     uuid.UUID
    MaterialID uuid.UUID
}

type CreateSessionResult struct {
    SessionID uuid.UUID
    StartedAt time.Time
}

type CreateSessionHandler struct {
    sessions SessionRepository
    clock    Clock
}

func (h *CreateSessionHandler) Handle(
    ctx context.Context,
    cmd CreateSessionCommand,
) (CreateSessionResult, error) {
    // ...
}
```

## External APIs — Anti-Corruption Layer

Third-party SDKs (Azure, Anthropic, Deepgram) are wrapped behind
interfaces defined in `application/ports/`. Domain and application
layers never touch vendor types.

```go
// internal/application/ports/speech.go
type SpeechAnalyzer interface {
    AnalyzePronunciation(
        ctx context.Context,
        audio []byte,
        reference string,
    ) (*PronunciationReport, error)
}

// internal/infrastructure/azure/speech.go — implements it
```

## Frontend layout

Vite + React SPA. Builds to static files, served by CDN. No Node
runtime in production.

```
web/src/
├── main.tsx          # entry point
├── router.tsx        # TanStack Router config
├── routes/           # route components (file-based)
├── components/       # shared UI primitives
├── features/         # domain features (sessions, materials, auth)
├── lib/              # API client, utilities
└── types/            # shared types
```

All components are client components — Vite SPA has no server/client
split. See `docs/decisions/0001-vite-spa-over-nextjs.md`.

## Real-time audio flow

1. Client captures mic audio in chunks (MediaRecorder or Web Audio API)
2. WebSocket streams chunks to `api/internal/application/stream/`
3. Handler forwards to `SpeechAnalyzer` (Azure STT + Pronunciation)
4. Analyzer results flow back through the same WebSocket
5. Session metadata persisted to Postgres after session ends
