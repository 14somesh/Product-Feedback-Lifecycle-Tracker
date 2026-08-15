# Feedback Lifecycle Tracker

A product feedback pipeline built on [Hermes Agent](https://github.com/HermesChatbot/hermes). Raw customer text is classified, routed to the right team, advanced through stages, and — once shipped — fans out to both Product and Dev via parallel subagents.

## How it works

**Four skills drive everything:**

| Skill | Role |
|---|---|
| `triage` | Classifies input as bug, support request, or feature request; assigns a team (Dev / Support / Product) |
| `log_item` | Writes the classified item to `pipeline_ledger.json` and assigns an ID |
| `advance` | Moves an item through stages: `new → in product review → in development → shipped` |
| `feedback` | On `shipped`, spawns two parallel subagents via `delegate_task` — one routes feedback to Product, one to Dev |

**State:** `pipeline_ledger.json` is the single source of truth. The agent reads and writes it directly; nothing is held in memory between sessions.

**Data:** preloaded with a synthetic FlytBase hackathon dataset — 83+ issues, feature requests, meeting notes, tasks, and accounts.

## UI

`index.html` is a self-contained static page. It calls the Hermes API server over an OpenAI-compatible endpoint (`POST /v1/chat/completions` with `model: "hermes-agent"`). Every response is produced by the live agent; there is no hardcoded logic in the frontend.

The tunnel URL is only valid while the local gateway is running. Closing the gateway takes the UI offline.

## Setup

**1. Configure Hermes API server**

Add to `~/.hermes/.env`:

```
API_SERVER_ENABLED=true
API_SERVER_KEY=your-key-here
API_SERVER_CORS_ORIGINS=http://localhost:8080
```

**2. Start the gateway**

```sh
hermes gateway
```

**3. Expose via tunnel**

```sh
ngrok http 5001   # or whatever port Hermes binds to
```

**4. Update the UI config**

In `index.html`, set `API` to your tunnel URL and `KEY` to match `API_SERVER_KEY`.

**5. Serve the frontend**

```sh
python -m http.server 8080
```

Open `http://localhost:8080`.
