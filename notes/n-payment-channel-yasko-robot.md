---
id: n-payment-channel-yasko-robot
title: New payment channel, Telegram bot @yasko_robot (for warm sales)
tags: [funnel, payment, infrastructure]
sources: [src-20260513-vlad-tg-sales-message]
confidence: H
created: 2026-05-13
supersedes: []
superseded_by: null
---

# New payment channel: Telegram bot @yasko_robot (for warm sales)

In the Telegram sales post, all payment CTA links go through **@yasko_robot**, not via direct WayForPay buttons:

- $647 -> https://t.me/yasko_robot?start=pay_88697b36-3
- $997 -> https://t.me/yasko_robot?start=pay_a8f59095-4
- $2500 -> https://t.me/yasko_robot?start=pay_f223e555-5

On the landing https://new.aimarketolog.site/ are direct WayForPay buttons.

**These are two parallel payment channels:**
- **Cold** (landing + WayForPay): for new users, registration, payment via direct link
- **Warm** (Telegram + @yasko_robot): for those who already know Vlad, via bot = personalized flow + keeping the user in the Telegram ecosystem

**Telegram bot advantages:**
- The user does not leave Telegram (where the community lives)
- The bot can up-sell / cross-sell after payment
- Collects UTM data and contacts without a separate form
- Convenience for an audience used to paying through TG

**Implication:**
- In Telegram posts we use @yasko_robot
- On the landing, WayForPay (for cold)
- In email sequences, choice of both
- Conversion metric measured **separately** per channel

## Links

- supports: [n-funnel-7-stages-webinar]
- refines: []
- contradicts: []
- generalizes: []
