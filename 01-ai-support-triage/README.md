# 01 — AI Support Triage & Auto-Resolution

Turn raw inbound support messages into resolved tickets — automatically when safe, escalated when not.

![AI Support Triage workflow](./media/workflow.png)

> ⚠️ **The red badges are expected.** This workflow ships with **no credentials or secrets** — every node that talks to an external service shows an alert until *you* connect your own credential. That's the secure way to share a workflow. See [**⚙️ Configuration**](#️-configuration--credentials) for exactly how to wire each one.

## Flow (18 nodes)
```
Webhook → Normalize
  → AI classify (category, urgency 1-5, sentiment, needs_human, summary)
  → Switch by category (billing / technical / account / other)
      billing  → lookup billing account   (module-specific context)
      account  → lookup account status    (module-specific context)
  → RAG: search knowledge base
  → AI: draft resolution (can_resolve, confidence, reply)
  → IF  can_resolve AND confidence ≥ 0.7 AND not needs_human AND urgency < 4
      TRUE  → send auto-reply → close ticket (CRM)
      FALSE → create ticket + AI draft → escalate to Slack #support
  → Merge → track metrics → respond
```

## Why it's not a toy
- The LLM **decides the route** (category) and **whether it's safe to auto-resolve** — multiple gates (confidence, urgency, sentiment, needs_human) must all pass.
- RAG grounds the reply in real docs; low-confidence answers never go out unsupervised.
- Every escalation carries the AI summary so a human starts with context, not a cold ticket.

## ⚙️ Configuration & Credentials

The nodes flagged in red need three things connected before the flow runs. Here's how to set each up in n8n (**Credentials → New**):

| Node(s) | Credential type | How to configure |
|---|---|---|
| `AI: Classify Ticket`, `AI: Draft Resolution` | **HTTP Header Auth** (or native *OpenAI* credential) | Name: `Authorization`, Value: `Bearer sk-...` (your OpenAI key). With the native OpenAI credential, just paste the API key and select it on the node. |
| `RAG: Search Knowledge Base` | **HTTP Header Auth** | Point the URL to your vector store / search service and add its API key header. Swap for a Pinecone/Supabase/Qdrant node if you prefer. |
| `Lookup Billing Account`, `Lookup Account Status`, `Log Resolved (CRM)`, `Create Ticket + AI Draft`, `Track Metrics` | **HTTP Header Auth** | Replace `https://api.your-crm.com` / `your-helpdesk.com` / `your-analytics.com` with your real base URLs and add each service's API-key header. |
| `Escalate to Slack` | **HTTP Header Auth** | Header `Authorization: Bearer xoxb-...` (Slack **bot token** with `chat:write` scope). Or use n8n's native *Slack* node + OAuth and set the channel. |

**Steps:** open the red node → **Credential to connect with → Create New** → pick the type above → paste the value → **Save** → reselect it on every node using the same service. Then replace the placeholder URLs and hit **Execute Workflow** with a test payload to the webhook.

> Why it's left unconfigured: committing API keys to a public repo is a security risk. The workflow is the engineering; the credentials are environment-specific and belong in n8n's encrypted credential store, never in the JSON.
