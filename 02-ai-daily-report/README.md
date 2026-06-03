# 02 — AI Daily Business Report → WhatsApp

Every night, fetch the day's KPIs, have an LLM write an executive summary, and deliver it on WhatsApp.
Demo version of the automated partner-reporting engine in my production CRM.

## Flow
```
Schedule (21:00)
  → HTTP: fetch daily metrics (your API)
  → LLM (Claude Haiku): write concise executive summary in Spanish
  → Code: extract narrative + DETERMINISTIC FALLBACK
  → Twilio: send WhatsApp
```

## Design notes
- **Deterministic fallback** — if the LLM is unavailable, a templated summary is built from the
  raw metrics so the report *always* ships. A model outage never breaks the business process.
- **Grounded prompt** — the system prompt forbids using anything but the provided data (no hallucinated numbers).
- **Bounded cost** — `max_tokens` capped; runs once a day.

## Setup
- HTTP header-auth credential for your metrics API (`/v1/metrics/daily`).
- Anthropic API key (header `x-api-key`).
- Twilio Basic Auth credential; set `From` / `To` WhatsApp numbers and `YOUR_SID`.
