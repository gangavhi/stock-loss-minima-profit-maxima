# Gap Risk

Dual perspective: the “overnight surprise” story vs how discontinuities appear in price series and order lifecycles.

---

## Layman’s perspective

**Gap risk** is the chance that the **next time you can trade**, the price is **not near** where it was when you last looked.

Classic story: stock closes **$100**. Bad news drops overnight. It **opens** at **$85**. There was no orderly walk from $100 down to $95 where your stop could “catch” you gently—price **jumped**.

So any rule that assumes “prices move smoothly through every cent” will mislead you.

---

## Technical perspective

**Definition:** A **gap** is a discontinuity between periods: the new session’s opening auction / early prints may occur with **no executed volume** at intermediate prices that were “between” prior close and open.

**Why gaps exist (non-exhaustive):**

- **Information arrival** (earnings, guidance, lawsuits, FDA, macro)
- **Overnight trading** in other venues (futures, ADRs, crypto-adjacent sentiment) repricing expectations
- **Auction imbalance** at the open: supply/demand clears at a new equilibrium
- **Halts** and **reopen** mechanics (see `halts.md`)

**Interaction with stop → market:**

- If the stop is **$95** but the first tradeable regular-session prices are **$90**, the stop **triggers** into a market sell and fills near the **available** prices—not $95.

**SEC / educational framing:** Stop orders can be affected by fast markets and price discontinuities; stop price is a **trigger**, not a guaranteed execution price.  
— [SEC Investor Bulletin](https://www.sec.gov/resources-for-investors/investor-alerts-bulletins/ib_stoporders)

**Interaction with stop-limit:**

- If the stock **opens below** your limit, your stop-limit may **trigger** but the **limit** may prevent any execution until/unless price recovers—leaving you exposed to further downside while uncapped on the downside of the **position** (not the order).

---

## Deeper understanding

1. **Gap risk scales with event volatility × float / liquidity:** Small-cap biotech names are poster children; large liquid megacaps gap too, but distributions differ.

2. **Calendar risk:** Weekends, holidays, and foreign-session news increase time between **marks**.

3. **Modeling mindset:** Think in **distributions** of open-to-close returns conditional on events, not in “my line on the chart.”

4. **Mitigation is not a single toggle:** Position sizing, diversification, options (with their own costs), avoiding holding through known binary events, and understanding order types all change the **shape** of outcomes—none eliminates gap risk in equities in general.

**Related concept docs:** `stop-to-market.md`, `slippage.md`, `halts.md`, `extended-hours-vs-regular-session-stops.md`

---

*Educational content only; not investment advice.*
