# Feedback Lifecycle Tracker

A single-page UI that queries a live **Hermes Agent** pipeline for end-to-end product feedback management.

## What it does

Customer feedback enters the pipeline as raw text. The agent runs four skills in sequence:

| Skill | What it does |
|---|---|
| `triage` | Classifies the message as **bug**, **support request**, or **feature request** |
| `log_item` | Writes the classified item to the agent's memory ledger and assigns it an ID |
| `advance` | Moves an item through stages: `new → in product review → in development → shipped` |
| `feedback` | On `shipped`, spawns two parallel subagents — one routes feedback back to the **Product** team, the other to the **Dev** team |

Each item is also routed to the right team at triage time: **Dev** (bugs), **Support** (support requests), or **Product** (feature requests).

## Architecture

```
Customer message
      │
      ▼
  [triage skill]  ──→  classify + assign team
      │
  [log_item skill]  ──→  persist to agent memory
      │
  [advance skill]  ──→  stage transitions on demand
      │
  [feedback skill]  ──→  on "shipped": fan-out to Product + Dev subagents
```

## The UI

`index.html` is a self-contained static page. It calls the Hermes Agent API (exposed via ngrok tunnel) using the OpenAI-compatible `/v1/chat/completions` endpoint with `model: "hermes-agent"`.

**Quick actions** on the page let you:**
- List all tracked items as a table
- Pull the full record and history for a specific item
- Triage a new bug or feature request end-to-end in one shot

## Running locally

1. Start the Hermes Agent gateway and ngrok tunnel.
2. Update `API` and `KEY` at the top of the `<script>` block in `index.html`.
3. Open `index.html` in a browser — no build step needed.

The status indicator turns green when the agent is reachable.
