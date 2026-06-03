# n8n Workflows — AI & Business Automation

Production-style **n8n** automation workflows by [Juan Perez](https://github.com/Juanllenato) — Applied AI Engineer.
Each workflow is an importable `workflow.json` plus a README explaining the problem, the design, and the nodes.

These mirror automation patterns I run in real systems (see my [PrevenSalud AI CRM case study](https://github.com/Juanllenato/prevensalud-ai-crm)): document AI, LLM-generated reporting, and AI-personalized customer messaging — all with graceful fallbacks and human-in-the-loop where it matters.

> 🔐 No credentials are committed. Every workflow uses n8n credential references or `YOUR_*` placeholders. Import, plug in your own credentials, and run.

## Workflows

| # | Workflow | What it shows |
|---|---|---|
| 01 | [**Invoice OCR → Structured Data → Sheets**](./01-invoice-ocr-to-sheets) | Webhook → OCR (Google Vision) → regex parsing → Google Sheets. Document AI / data extraction. |
| 02 | [**AI Daily Business Report**](./02-ai-daily-report) | Schedule → fetch metrics → LLM writes executive summary (with deterministic fallback) → WhatsApp. |
| 03 | [**Abandoned Cart Recovery (AI)**](./03-abandoned-cart-recovery) | Cart event → wait → re-check → AI-personalized WhatsApp only if still abandoned. |

## How to import

1. n8n → **Workflows** → **Import from File** → select a `workflow.json`.
2. Open each credential-bound node and connect your own credential.
3. Replace `YOUR_SHEET_ID`, `YOUR_SID`, and example URLs/numbers with yours.
4. Activate.

## Stack

`n8n` · `LLM APIs (Anthropic)` · `Google Vision OCR` · `Google Sheets` · `Twilio WhatsApp` · `Webhooks` · `Schedule triggers`
