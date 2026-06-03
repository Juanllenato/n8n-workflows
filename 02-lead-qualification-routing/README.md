# 02 — Lead Qualification, Enrichment & AI Routing (BANT)

Score every inbound lead with AI and route it to the right play automatically.

## Flow (19 nodes)
```
Webhook → Normalize → IF valid email
  (invalid → log & stop)
  → Enrich company → Enrich person → Combine
  → AI: BANT scoring (budget/authority/need/timeline → score 0-100 → tier)
  → Switch by tier
      HOT  → create deal (HubSpot) → alert sales (Slack) → AI personalized outreach → send email
      WARM → enroll in 14-day nurture sequence
      COLD → add to long-term drip
  → Merge → upsert CRM contact (with score) → respond
```

## Why it's not a toy
- **AI does the qualifying** — a BANT breakdown with reasoning, not a keyword rule.
- Each tier triggers a **genuinely different business action**, not just a tag.
- Hot leads get an **AI-written, personalized first-touch email** referencing their enriched company data.
- Bad emails are caught and logged before wasting enrichment credits.

## Setup
Enrichment API (Clearbit/Apollo) · OpenAI · HubSpot/CRM · marketing automation · Slack · email.
