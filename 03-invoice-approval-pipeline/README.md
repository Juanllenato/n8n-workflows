# 03 — Invoice Approval Pipeline

End-to-end accounts-payable automation with OCR, 3-way matching, fraud detection, and human approval.

## Flow (19 nodes)
```
Webhook (invoice) → OCR (Document AI) → Extract fields
  → Fetch matching PO
  → IF  PO exists AND amount within 2% tolerance
      FALSE → flag exception (Slack #ap-exceptions) → respond
  → Duplicate check
  → IF  not a duplicate
      FALSE → flag exception → respond
  → AI: fraud / anomaly scoring (risk 0-100, flags, recommendation)
  → Decision Engine (needs_human = amount ≥ $5k OR risk ≥ 50 OR not auto_approve)
  → IF needs_human
      TRUE  → request approval in Slack → WAIT for approval webhook → IF approved
                 approved → post  |  rejected → notify rejected
      FALSE → auto-post
  → Post to accounting → archive document → notify finance
```

## Why it's not a toy
- **Three independent controls** before money moves: PO match within tolerance, duplicate detection, and AI fraud scoring.
- **Human-in-the-loop** via a real `Wait`-for-webhook approval — high-value or risky invoices pause for sign-off, the rest auto-post.
- **Decision Engine** node combines amount threshold + AI risk into one auditable rule.
- Exceptions are routed to dedicated Slack channels, never silently dropped.

## Setup
Google Document AI · OpenAI · ERP (PO/invoice lookup) · accounting API (Xero/QuickBooks) · storage · Slack.

> The approval step uses n8n's `Wait` node in *resume-on-webhook* mode — the Slack message links carry `?d=approved` / `?d=rejected` back to the execution.
