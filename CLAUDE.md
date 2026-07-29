# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Development Commands

### Full stack (Docker Compose)
```bash
cd infra
docker compose up --build
```
Server: http://localhost:8000 | Viewer: http://localhost:3000

### Server (FastAPI)
```bash
cd server
pip install -r requirements.txt
cp .env.example .env
uvicorn app.main:app --reload
```

### Client (listener)
Runs natively on each player's laptop — needs local mic and global keyboard access, so it is intentionally not part of Docker Compose.
```bash
cd client
pip install -r requirements.txt
cp .env.example .env   # set SERVER_URL
python src/main.py
```

### Viewer (React/Vite)
```bash
cd viewer
npm install
npm run dev   # proxies /events → localhost:8000
```

### Infrastructure (Terraform / GCP)
```bash
cd infra
terraform init
terraform plan -var="environment=dev"
terraform apply
```

## Architecture

Three decoupled services communicate in a unidirectional pipeline:

```
Client (one per player) → POST /events/ → Server → SSE /events/stream → Viewer
```

**Client** (`client/src/`) — deployed **per player**: every participant runs their own instance on their own laptop, all pointed at the same `SERVER_URL`. It has two responsibilities.

*1. Setup surface.* All onboarding lives in the client — there is no separate web app or admin console for it:

- Registration and sign-in, via username/password or Google account.
- Creating a campaign and inviting others to it; accepting an invite to join one.
- Entering and editing character details within a campaign.

Ownership rule: **a player has exactly one character per campaign; the DM may own many** (NPCs, villains, etc.). Anything that assigns or looks up a character must handle the DM's multi-character case rather than assuming one-to-one.

*2. Push-to-talk recorder.* During play, audio is captured only while that player holds the **`x`** key, and the clip is sent on release. Two downstream consequences to preserve when working on this code:

- Speaker identity is established by *which client sent the event*, not by diarization. Events must carry the sending account and character.
- Push-to-talk is the relevance filter. The server should assume everything it receives was intentionally spoken *to* the illustrator; there is no "is this D&D-relevant?" classification step.

Underneath, `GameEventListener` (`client/src/listener.py`) is an async base class with a `watch()` generator that is overridden per source (push-to-talk audio being the primary one; VTT feeds and similar are possible additions). It POSTs every yielded event dict to `SERVER_URL/events/`.

**Character state is derived, not hand-entered.** After initial setup, character details are updated from the event stream — level-ups, armor and equipment changes, injuries, and similar. Treat the sheet as a projection over game events, so the illustration pipeline can render a character as they currently are.

**Image generation is triggered by significant visual change, not by every event.** Push-to-talk already filters for relevance (everything received was meant for the illustrator), but relevance is not the same as *redraw-worthy*. An orchestration step over the transcript decides when to call the image model, on three kinds of trigger:

- the setting changes — the party moves somewhere new, or the current place is visibly transformed;
- a character enters or leaves the setting — PC, NPC, or monster; arrival, departure, or being downed;
- a significant action is taken — an attack, a spell, or anything whose outcome visibly alters the scene.

The general rule is that a render happens when what the table would *see* has changed significantly. Events that carry no visual consequence (planning, rules discussion, an information-only skill check) should not produce an image. Consequences for anything touching this path:

- Illustrations are **scene-level, not event-level** — a many-clip conversation in one unchanged room is one image, not one per clip. Don't design the pipeline as event-in/image-out.
- The trigger decision needs *scene context*, not just the latest clip: knowing whether the setting changed means knowing what the setting was. Whatever holds that state is a prerequisite for the trigger logic.
- Renders read the derived character state above, so a render must reflect sheet updates from events preceding it.

**Server** (`server/app/`) — FastAPI app. `POST /events/` accepts `GameEvent` payloads (type, source, payload, timestamp) and `GET /events/stream` is an SSE endpoint that the viewer subscribes to. Both endpoints are currently stubs in `routers/events.py` — the event bus / fan-out logic (in-memory queue, Redis pub/sub, etc.) needs to be implemented there.

**Viewer** (`viewer/src/App.jsx`) — React SPA that opens an `EventSource` on `/events/stream` and renders incoming events. Vite dev server proxies `/events` to `localhost:8000`. Production build is served by nginx (see `viewer/Dockerfile`).

**Key data model** — `server/app/models/event.py::GameEvent` is the only model that exists: `type`, `source`, `payload` (freeform dict), `timestamp`. There is no dedicated speaker field, so per-player identity from the push-to-talk client currently has to ride in `source` or `payload`.

**Implementation status** — much of the above is design, not code. The client is still a bare `GameEventListener` skeleton with no audio capture, hotkey handling, or setup UI; `server/app/routers/` contains only the `events` router (`/events/` and `/events/stream` raise `NotImplementedError`; `/events/ws` is an echo). Accounts, campaigns, characters, the event-derived character updates, and the whole illustration path (scene state, trigger detection, image model calls, image storage and delivery) have no models, routes, or storage yet. Don't assume any of it exists — check before wiring against it.

**Infra** — `infra/main.tf` targets GCP via Terraform (provider not yet wired). `infra/docker-compose.yml` is the local dev entrypoint, covering the server and viewer only; the client is intentionally excluded, since a container can't reach a laptop's microphone or keyboard.
