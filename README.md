# D&D Illustrator

An AI tool that generates images on the fly during Dungeons & Dragons sessions to illustrate the story as it unfolds. Each player runs a small client on their own laptop, holds a push-to-talk key to narrate, and a shared viewer — projectable to a TV at the table — shows the scene as it changes.

## How it works

![Architecture diagram](docs/architecture.webp)

Three decoupled services communicate in a unidirectional pipeline:

```
Client (one per player) → POST /events/ → Server → SSE /events/stream → Viewer
```

### Client — one per player

Every participant runs their own instance on their own laptop, all pointed at the same `SERVER_URL`. It has two responsibilities.

**1. Setup surface.** All onboarding lives in the client — there is no separate web app or admin console:

- Registration and sign-in, via username/password or Google account.
- Creating a campaign and inviting others to it; accepting an invite to join one.
- Entering and editing character details within a campaign.

Ownership rule: **a player has exactly one character per campaign; the DM may own many** (NPCs, villains, etc.). Anything that assigns or looks up a character has to handle the DM's multi-character case rather than assuming one-to-one.

**2. Push-to-talk recorder.** During play, audio is captured only while that player holds the **`x`** key, and the clip is sent on release. Two consequences follow downstream:

- Speaker identity comes from *which client sent the event*, not from diarization. Events carry the sending account and character.
- Push-to-talk is the relevance filter. The server assumes everything it receives was intentionally spoken *to* the illustrator; there is no "is this D&D-relevant?" classification step.

### Character state is derived, not hand-entered

After initial setup, character details are updated from the event stream — level-ups, armor and equipment changes, injuries, and similar. The sheet is a projection over game events, so the illustration pipeline can render a character as they currently are.

### Image generation is triggered by significant visual change

Push-to-talk already filters for relevance, but relevance is not the same as *redraw-worthy*. An orchestration step over the transcript decides when to call the image model, on three kinds of trigger:

- the setting changes — the party moves somewhere new, or the current place is visibly transformed;
- a character enters or leaves the setting — PC, NPC, or monster; arrival, departure, or being downed;
- a significant action is taken — an attack, a spell, or anything whose outcome visibly alters the scene.

The general rule: a render happens when what the table would *see* has changed significantly. Events with no visual consequence (planning, rules discussion, an information-only skill check) do not produce an image. So:

- Illustrations are **scene-level, not event-level** — a many-clip conversation in one unchanged room is one image, not one per clip.
- The trigger decision needs *scene context*, not just the latest clip: knowing whether the setting changed means knowing what the setting was.
- Renders read the derived character state above, so a render reflects sheet updates from events preceding it.

### Server

FastAPI app in `server/app/`. `POST /events/` accepts `GameEvent` payloads and `GET /events/stream` is the SSE endpoint the viewer subscribes to.

### Viewer

React SPA (`viewer/src/App.jsx`) that opens an `EventSource` on `/events/stream` and renders incoming events. The Vite dev server proxies `/events` to `localhost:8000`; the production build is served by nginx (see `viewer/Dockerfile`).

## Key data model

`server/app/models/event.py::GameEvent` is the only model that exists so far:

| Field | Description |
|-------|-------------|
| `type` | Event kind |
| `source` | Where the event came from |
| `payload` | Freeform dict |
| `timestamp` | When it occurred |

There is no dedicated speaker field, so per-player identity from the push-to-talk client currently has to ride in `source` or `payload`.

## Implementation status

Much of the above is design, not code:

- The client is a bare `GameEventListener` skeleton — no audio capture, hotkey handling, or setup UI.
- `server/app/routers/` contains only the `events` router; `/events/` and `/events/stream` raise `NotImplementedError`, and `/events/ws` is an echo. The event bus / fan-out logic (in-memory queue, Redis pub/sub, etc.) still needs to be implemented there.
- Accounts, campaigns, characters, event-derived character updates, and the whole illustration path (scene state, trigger detection, image model calls, image storage and delivery) have no models, routes, or storage yet.

Don't assume any of it exists — check before wiring against it.

## Stack

| Layer | Technology |
|-------|------------|
| Client | Python, httpx |
| Server | Python, FastAPI, uvicorn |
| Viewer | React 18, Vite, nginx |
| Infra | GCP, Terraform, Docker |

## Local development

Prerequisites: Docker, or Python 3.12+ and Node 20+.

### Full stack (Docker Compose)
```bash
cd infra
docker compose up --build
```
- Server: http://localhost:8000
- Viewer: http://localhost:3000

Covers the server and viewer only. The client is intentionally excluded — a container can't reach a laptop's microphone or keyboard.

### Server (FastAPI)
```bash
cd server
pip install -r requirements.txt
cp .env.example .env
uvicorn app.main:app --reload
```

### Client (listener)
Runs natively on each player's laptop — it needs local mic and global keyboard access, so it is not part of Docker Compose.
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
npm run dev   # http://localhost:5173, proxies /events → localhost:8000
```

## Infrastructure (Terraform / GCP)

`infra/main.tf` targets GCP via Terraform (provider not yet wired). Configure your provider and credentials before applying.

```bash
cd infra
terraform init
terraform plan -var="environment=dev"
terraform apply
```

## Extending the client

`GameEventListener` in `client/src/listener.py` is an async base class with a `watch()` generator overridden per source — push-to-talk audio being the primary one, with VTT feeds and similar as possible additions. It POSTs every yielded event dict to `SERVER_URL/events/`.

```python
class MyVTTListener(GameEventListener):
    async def watch(self):
        async for line in my_vtt_feed():
            yield {"type": "narrative", "source": "vtt", "payload": {"text": line}}
```