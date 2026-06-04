# n8n Workflows — Enterprise AI Automation

<p>
  <img src="https://img.shields.io/badge/n8n-automation-EA4B71?style=flat-square&logo=n8n&logoColor=white" />
  <img src="https://img.shields.io/badge/AI-decisioning-6C2BD9?style=flat-square" />
  <img src="https://img.shields.io/badge/RAG-grounded-0EA5E9?style=flat-square" />
  <img src="https://img.shields.io/badge/Human--in--the--loop-approvals-22C55E?style=flat-square" />
  <img src="https://img.shields.io/badge/18--19-nodes%20each-F59E0B?style=flat-square" />
</p>

Production-grade **n8n** automations by [Juan Perez](https://github.com/Juanllenato) — Applied AI Engineer. These are not toy flows: each one **makes decisions, branches, validates, escalates to humans, and orchestrates multiple systems** — the kind of process automation companies actually pay for.

Companion to my [PrevenSalud AI CRM](https://github.com/Juanllenato/prevensalud-ai-crm) and [AI health app](https://github.com/Juanllenato/plataforma-bienestar-ai) case studies.

> 🔐 No credentials committed — every workflow uses n8n credential references or `YOUR_*` placeholders. Import, plug in credentials, run.

## Workflows

| # | Workflow | Nodes | What makes it real |
|---|---|:--:|---|
| 01 | [**AI Support Triage & Auto-Resolution**](./01-ai-support-triage) | 18 | AI classifies (intent/urgency/sentiment) → routes by category → RAG over a knowledge base → **auto-resolves only when confidence is high & no human needed**, otherwise creates a ticket + escalates to Slack. |
| 02 | [**Lead Qualification, Enrichment & AI Routing (BANT)**](./02-lead-qualification-routing) | 19 | Validates + enriches the lead → **AI scores BANT (0-100)** → routes Hot / Warm / Cold to *different* actions (create deal + alert sales + AI outreach · nurture sequence · long-term drip) → upserts CRM. |
| 03 | [**Invoice Approval Pipeline**](./03-invoice-approval-pipeline) | 19 | OCR (Document AI) → **3-way PO match within tolerance** → duplicate check → **AI fraud/anomaly scoring** → human approval via Slack (wait-for-webhook) when over threshold → posts to accounting, archives, notifies. |

Each workflow folder has a **canvas screenshot** and a **⚙️ Configuration & Credentials** guide explaining how to wire every external node.

## A note on the red node badges

When you import these, several nodes show a red alert badge. **That's intentional and correct** — the workflows ship with **zero credentials or secrets**. Committing API keys to a public repo is a security risk, so credentials are left to be connected in n8n's encrypted credential store. Each README documents exactly which credential type each node needs (OpenAI, Slack bot token, Google Document AI service account, HubSpot private app, generic HTTP Header Auth) and how to set it up. *Configuring them is a 2-minute, per-service step — the engineering is the workflow itself.*

## Patterns demonstrated

- **AI-in-the-loop decisioning** — LLM output drives branching (`Switch` / `IF`), not just text generation.
- **Confidence & risk gating** — auto-act only when safe; escalate otherwise.
- **Human-in-the-loop approvals** — `Wait` on a resume webhook for real sign-off on high-value/risky items.
- **Multi-system orchestration** — CRM, ERP, accounting, knowledge base, Slack, email, analytics in one flow.
- **Resilient parsing** — every LLM call is parsed with a deterministic fallback so a bad response never crashes the run.
- **Exception handling** — invalid/duplicate/mismatched records are flagged and routed, never silently dropped.

## How to import
n8n → **Workflows → Import from File** → pick a `workflow.json`. Open credential-bound nodes, connect your own credentials, replace `YOUR_*` / example URLs, activate.

## Stack
`n8n` · `LLM (OpenAI/Anthropic)` · `RAG / Knowledge base` · `Google Document AI (OCR)` · `HubSpot/CRM` · `ERP & Accounting APIs` · `Slack` · `Webhooks · Switch · IF · Merge · Wait · Code`
