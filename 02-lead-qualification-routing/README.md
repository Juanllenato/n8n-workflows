# 02 — Lead Qualification, Enrichment & AI Routing (BANT)

Score every inbound lead with AI and route it to the right play automatically.

![Lead Qualification & Routing workflow](./media/workflow.png)

> ⚠️ **The red badges are expected.** This workflow ships with **no credentials or secrets** — each external node alerts until *you* connect your own credential. See [**⚙️ Configuration**](#️-configuration--credentials) for how to wire each one.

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

## ⚙️ Configuration & Credentials

Connect these before running (**Credentials → New** in n8n):

| Node(s) | Credential type | How to configure |
|---|---|---|
| `Enrich Company`, `Enrich Person` | **HTTP Header Auth** | Use Clearbit / Apollo / Hunter. Header e.g. `Authorization: Bearer <key>`; point the URL at the provider's endpoint. |
| `AI: BANT Scoring`, `AI: Personalized Outreach` | **OpenAI** (or HTTP Header Auth) | Paste your OpenAI API key; the JSON-mode scoring prompt returns the BANT object. |
| `Create Deal (HubSpot)`, `Upsert CRM Contact` | **HubSpot** (Private App token) or **HTTP Header Auth** | In HubSpot create a Private App with `crm.objects.deals.write` + `crm.objects.contacts.write`; use the token as `Authorization: Bearer <token>`. |
| `Alert Sales Team` | **HTTP Header Auth** | Slack bot token (`xoxb-...`, scope `chat:write`) → set channel `#sales`. |
| `Enroll in Nurture`, `Add to Long-Term Drip`, `Send Outreach Email` | **HTTP Header Auth** | Replace `your-marketing.com` / `your-mail.com` with your ESP/marketing tool (Mailchimp, Customer.io, Resend…) and its API key. |

**Steps:** open each red node → **Create New** credential of the type above → paste key → **Save** → reselect on sibling nodes → replace placeholder URLs → test by POSTing a sample lead to the webhook.

> Credentials live in n8n's encrypted store, never in the committed JSON — that's why the nodes start red.
