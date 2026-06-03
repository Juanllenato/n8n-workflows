# 03 — Abandoned Cart Recovery with AI Personalization

Recover abandoned carts with a warm, AI-written WhatsApp — but only if the customer hasn't
already purchased. Built for an e-commerce supplements brand use case.

## Flow
```
Webhook (cart abandoned)
  → Wait 1h
  → HTTP: re-check cart status
  → IF still "abandoned"
       → AI (Claude Haiku): personalized short WhatsApp copy
       → Twilio: send recovery message
     ELSE
       → Stop (already purchased)
```

## Design notes
- **Re-check before sending** — avoids messaging customers who already completed checkout (no spam, no annoyance).
- **AI personalization** — message references the customer name + product, kept under 50 words.
- **Wait node** — gives the customer time to finish on their own before nudging.

## Setup
- Cart platform webhook → POST `{ "cart_id": "...", "customer_name": "...", "product_name": "..." }`.
- Store API endpoint to re-check cart status.
- Anthropic + Twilio credentials; set numbers and `YOUR_SID`.
