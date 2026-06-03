# 03 — Invoice Approval Pipeline

End-to-end accounts-payable automation with OCR, 3-way matching, fraud detection, and human approval.

![Invoice Approval Pipeline workflow](./media/workflow.png)

> ⚠️ **The red badges are expected.** This workflow ships with **no credentials or secrets** — each external node alerts until *you* connect your own credential. See [**⚙️ Configuration**](#️-configuration--credentials) for how to wire each one.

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

## ⚙️ Configuration & Credentials

Connect these before running (**Credentials → New** in n8n):

| Node(s) | Credential type | How to configure |
|---|---|---|
| `OCR (Document AI)` | **Google API** (Service Account) | In Google Cloud: enable **Document AI**, create an *Invoice* processor, make a Service Account with `Document AI API User`, download the JSON key, and load it into n8n's Google credential. Put the processor ID in the URL. |
| `AI: Fraud / Anomaly Check` | **OpenAI** (or HTTP Header Auth) | Paste your OpenAI key; the JSON-mode prompt returns `risk_score`, `flags`, `recommendation`. |
| `Fetch Matching PO`, `Duplicate Check` | **HTTP Header Auth** | Replace `api.your-erp.com` with your ERP base URL + API key header. |
| `Post to Accounting` | **Xero / QuickBooks** OAuth, or **HTTP Header Auth** | Connect your accounting provider; map vendor/amount/PO to a bill. |
| `Archive Document` | **HTTP Header Auth** | Your storage/S3 API. |
| `Request Approval (Slack)`, `Notify Finance`, `Notify Rejected`, `Flag Exception` | **HTTP Header Auth** | Slack bot token (`xoxb-...`, scope `chat:write`) → set channels `#ap-approvals`, `#finance`, `#ap-exceptions`. |

**Human-approval step:** `Wait for Approval` uses n8n's **Wait → resume on webhook** mode. The Slack message links carry `?d=approved` / `?d=rejected`; clicking one resumes the paused execution and the `Approved?` IF routes it. For a real deployment, secure the resume URL (signed token) so only authorized approvers can call it.

**Steps:** open each red node → **Create New** credential of the type above → save → reselect on sibling nodes → set the `$5k` threshold in `Decision Engine` to your policy → replace placeholder URLs → test by POSTing a base64 invoice to the webhook.

> Credentials and the OCR processor ID are environment-specific; they live in n8n's encrypted store, never in the committed JSON — that's why the nodes start red.
