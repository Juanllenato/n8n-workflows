# 01 — Invoice OCR → Structured Data → Google Sheets

Turn a photo of an invoice into a structured, reviewable accounting row — automatically.
This mirrors the OCR-over-WhatsApp expense pipeline from my production CRM.

## Problem
Invoices arrive as images (WhatsApp, email, photos). Manually typing amount / date / vendor
into a sheet is slow and error-prone.

## Flow
```
Webhook (image_url)
  → OCR (Google Vision DOCUMENT_TEXT_DETECTION)
  → Code: regex-first parsing (amount, date, RUC, vendor) + status flag
  → Google Sheets: append row
  → Respond with extracted JSON
```

## Design notes
- **Regex-first with fallbacks** — if no amount is found, the row is flagged `REVISAR_MANUAL` instead of failing silently.
- **Human-in-the-loop** — rows land as `PENDIENTE_CONFIRMACION`; a person approves before they count.
- **Raw text kept** (truncated) for audit/debugging.
- Swap the OCR node for Tesseract / Document AI / Claude Vision without touching the rest.

## Setup
- Google Vision API credential (or replace with your OCR provider).
- Google Sheets credential + set `YOUR_SHEET_ID` and sheet name `Egresos`.
- POST `{ "image_url": "https://..." }` to the webhook.
