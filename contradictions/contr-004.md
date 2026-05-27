---
id: contr-004
between: [src-20260513-aimarketolog-site-new, src-20260513-vlad-tg-sales-message]
status: resolved (two sales channels, not a conflict)
resolution_date: 2026-05-13
created: 2026-05-13
---

# Contradiction 004: WayForPay (landing) vs @yasko_robot (Telegram post)

## Conflict

| Source | Payment channel |
|---|---|
| **Landing** (src-20260513-aimarketolog-site-new) | Direct WayForPay buttons + Special Reservation $25 |
| **Telegram post** (src-20260513-vlad-tg-sales-message) | All links go through `@yasko_robot` (Telegram bot) |

## Analysis

**This is NOT a real contradiction**, it is **funnel segmentation by audience**:
- Cold channel (landing + WayForPay) for new leads
- Warm channel (Telegram + bot) for those who already know Vlad

See in detail `notes/n-two-funnels-cold-vs-warm.md`.

## Resolution

**Recorded as a strategic decision, not a bug:**
- WayForPay buttons stay on the landing for cold traffic
- @yasko_robot is the main channel for warm traffic in Telegram
- Both channels feed into one CRM/accounting (presumed, confirm with team)

**Split metric:**
- UTM tagging by channel
- Separate conversion tracking

## Impact on claims

A new claim **c-0011** is created (see file): "AI-Marketolog Stream 2 uses a two-channel funnel: cold (WayForPay landing) + warm (Telegram @yasko_robot)".

## Impact on syntheses

- **syn-funnel-strategy** add a paragraph about the two channels in the next iteration.
