# Scriberr Architecture

This document describes the overall pipeline architecture, how data flows through the system, and how the UI is decoupled.

## High-level overview

Scriberr is a single-process Go server that:
- serves a React SPA (embedded into the Go binary for production)
- exposes a REST + SSE API for all app functions
- stores metadata in SQLite and audio/transcript artifacts on disk
- runs transcription/diarization jobs in a worker queue using a unified model adapter architecture

## Core components

### Server bootstrap
- Entry point: `cmd/server/main.go`
- Wires: config, DB, auth, repositories, services, queue, transcription adapters, SSE broadcaster, and API routes.

### API layer (REST + SSE)
- Router: `internal/api/router.go`
- Handlers: `internal/api/handlers.go` (transcription, profiles, notes, summaries, chat, auth)
- SSE broadcaster: `internal/sse/broadcaster.go`

### Persistence
- SQLite via GORM: `internal/database/database.go`
- File storage: `internal/service/file_service.go`
- Uploads -> `data/uploads`, transcripts -> `data/transcripts` (configurable)

### Queue and job processing
- Worker queue + auto-scaling: `internal/queue/queue.go`
- Unified processor wrapper: `internal/transcription/queue_integration.go`

### Transcription pipeline (unified architecture)
- Interfaces + registry + adapters: `internal/transcription/README.md`
- Orchestrator: `internal/transcription/unified_service.go`
- Preprocessing pipeline: `internal/transcription/pipeline/pipeline.go`

### Multi-track processing
- Parse AUP, merge tracks, then run standard pipeline:
  `internal/processing/multitrack_processor.go`

### UI delivery
- Production: embedded Vite build served by the Go server:
  `internal/web/static.go`
- Development: Vite dev server with API proxy:
  `web/frontend/vite.config.ts`

## Data flow: standard transcription job

1) Upload or submit audio
   - UI or CLI calls:
     - `/api/v1/transcription/upload`
     - `/api/v1/transcription/upload-video`
     - `/api/v1/transcription/submit`
   - Handler saves file to disk and creates a DB job record.
   - `internal/api/handlers.go`

2) Enqueue job
   - Job status -> `pending`
   - Queue enqueues job ID
   - `internal/queue/queue.go`

3) Worker picks job
   - Status -> `processing`
   - Calls unified job processor
   - `internal/queue/queue.go` -> `internal/transcription/queue_integration.go`

4) Unified pipeline runs
   - Load job parameters from DB
   - Preprocess audio (normalize to mono 16kHz WAV)
   - Select adapters via registry
   - Transcribe, and optionally diarize, then merge
   - Persist transcript JSON to DB
   - `internal/transcription/unified_service.go`

5) Notify clients
   - SSE broadcasts job status updates
   - Clients fetch transcript and job data
   - `internal/sse/broadcaster.go`

## Data flow: multi-track transcription

1) Upload multitrack bundle
   - `/api/v1/transcription/upload-multitrack`
   - Creates job + track records

2) Merge tracks
   - Parse `.aup` for offsets and mix params
   - Merge into a single audio file
   - Update job audio path to merged file
   - `internal/processing/multitrack_processor.go`

3) Transcribe
   - Standard unified pipeline (same as single-track)

## Data flow: quick transcription

1) Upload temp audio
   - `/api/v1/transcription/quick`
   - Stores audio in a temp directory
   - Creates an in-memory job record (and a temporary DB entry)
   - `internal/transcription/quick_transcription.go`

2) Process
   - Reuses the unified pipeline
   - Results are copied back to the in-memory job

3) Cleanup
   - Background cleanup removes expired jobs

## UI decoupling assessment

The UI is moderately decoupled:

### Decoupled aspects
- Separate Vite/React app in `web/frontend`
- Pure HTTP boundary (REST + SSE)
- Dev mode proxies API calls without sharing build tooling

### Coupling points
- Production UI is embedded in the Go server (same process and deployment unit)
- Frontend uses relative API paths (`/api/v1/...`) with no configurable base URL
- API calls are scattered across hooks/components (no typed client)

### Practical conclusion
- The UI is cleanly separated in code and can be developed independently.
- Deployment is still tightly coupled to the server, and the API contract is implicit rather than generated/typed.

## Optional improvements (if desired)

- Introduce a typed API client (OpenAPI or TS generation)
- Add a configurable API base URL for standalone UI hosting
- Document core request/response schemas in a single place
