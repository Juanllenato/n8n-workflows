# 01 — AI Support Triage & Auto-Resolution

Turn raw inbound support messages into resolved tickets — automatically when safe, escalated when not.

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

## Setup
OpenAI credential · knowledge-base search endpoint · CRM/helpdesk APIs · Slack token.
