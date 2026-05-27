---
id: contr-001
between: [c-0002, n-pricing-update-2026-05]
status: resolved
resolution_date: 2026-05-13
created: 2026-05-13
---

# Contradiction 001: top anchor price changed $3 500 to $2 500, "Turnkey" package replaced with "Focus Group"

## Conflict

**c-0002** (created 2026-05-12): "The 'Turnkey $3500' package is a necessary anchor at the top of the price grid; it cannot be removed or made cheaper."

**n-pricing-update-2026-05** (created 2026-05-13, from src-20260513-aimarketolog-site-new): the active landing price grid shows the top package as **"Focus Group $2 500"** (not $3500), and the package format has **changed**: "2 experts × 4 calls × 2 hours × 8 weeks, up to 2 to 3 people, max 6 seats" instead of "Vlad runs the launch with his own hands for $3500".

## What happened

Between the moment c-0002 was formulated (based on the seed `product/01_offer_packages.md`) and the moment the landing was published, Vlad's product team **changed the structure of the top package**:
1. Price dropped $3500 to $2500 (-29%)
2. Format changed: "Vlad turnkey" (1-to-1, time-intensive for Vlad) into "Focus Group with 2 experts" (1-to-3, Vlad delegation)
3. Explicit scarcity added (6 seats)
4. Additional gradation added ($25 Special Reservation at the bottom)

## Resolution

**c-0002 (old)** now has confidence M (not H), and should be **rewritten or replaced** with a new claim that reflects **the new anchoring logic**:

**New anchoring principle (proposed):**
- A top anchor is still needed (the foundation)
- But the format of the anchor can change. What matters is the **function** (perception shift), not the specific number
- $2500 instead of $3500 is a working anchor for the current stack $297/$647/$997
- Ratio of top anchor to main package: was 7x, became 3.86x = **anchor effect weakening**
- Compensated by adding the Special Reservation $25 (lower anchor) and an upsell ladder

**Open question for experiment:**
If in Stream III the anchor is brought back to $3500+, will conversion into the main $647 package increase? (Direct A/B test only possible if there is another stream.)

## Update in `claims/c-0002.md`

Document c-0002 will be marked as **partially superseded** by the new claim c-0010 (created in this iteration). c-0002 itself remains as historical reference.

## Impact on syntheses

- **syn-offer-and-positioning** updated (price-grid and anchoring section)
- **syn-funnel-strategy** unchanged (funnel mechanic not affected)
- **syn-methodology-and-content-assets** unchanged
