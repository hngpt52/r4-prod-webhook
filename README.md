# R4 Prod Webhook (n8n)

This repo captures the **production-webhook** n8n workflow for the R4 Groq research pipeline.

## What it is
An n8n workflow that:
- Accepts a POST to a **production webhook** (`/webhook/...`) with JSON body `{ "query": string }`
- Calls Groq chat completions to generate a research response
- Formats the response into the Vault42 ingest schema
- Pushes it to Vault42 via the Convex ingest webhook

## Endpoints
### Local (n8n running on this machine)
- Production webhook:
  - `POST http://localhost:5678/webhook/r4-research-groq-prod`
  - Body: `{ "query": "..." }`

### Public (desired)
- `POST https://n8n.n8n-hngpt52.uk/webhook/r4-research-groq-prod`

Note: public reachability depends on the external tunnel/DNS. Local webhook is confirmed working.

## Files
- `workflow.json` — workflow export pulled from n8n API (workflow id `3FrUZpk9QUI9HqOe`).

## Import
In n8n: Workflows → Import from file → select `workflow.json`.
Then activate it.
