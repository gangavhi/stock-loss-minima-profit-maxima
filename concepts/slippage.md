# Slippage

Dual perspective: “I didn’t get the price I saw on the chart” vs execution shortfall in microstructure terms.

---

## Layman’s perspective

**Slippage** is the gap between the **price you had in mind** (or the last headline number you saw) and the **price you actually got** when your trade completed.

You tapped “sell” thinking **$95**, but your average fill is **$93.40**. That difference is slippage in everyday language—often worse in **fast**, **thin**, or **panic** markets.

---

## Technical perspective

**Definition (execution research):** Slippage is commonly measured as **implementation shortfall** vs a benchmark:

- **Decision price** vs **average fill price** (possibly including fees), or
- **Arrival midprice** at order submission vs fills.

For **marketable** orders (market or aggressive limit), slippage tends to correlate with:

- **Spread** (bid–ask distance)
- **Depth** at each price level (book thickness)
- **Volatility** (short-horizon variance of midprice)
- **Order size** relative to typical top-of-book size
- **Rate of price change** (velocity) during the fill window

**Stop → market pathway:** After stop trigger, the order behaves like a **liquidity-taking** sequence; fills walk through the book—**each slice** can be worse than the last.

**Volatility clusters:** Slippage distributions have **fat tails**: most days are modest; crisis days dominate realized pain.

---

## Deeper understanding

1. **Slippage vs gap:** **Gaps** are discrete jumps across time/venues; **slippage** is often **continuous book consumption** *within* a session—though in practice users blur the words.

2. **Displayed vs hidden liquidity:** You might slip less if **dark/internal** liquidity interacts with your route—or more if only displayed size was illusory (icebergs, flickering quotes).

3. **Adverse selection:** If you always trade when the market “runs,” your fills systematically occur on the **bad side** of short-term mean reversion—slippage is not purely random.

4. **Retail aggregation:** Some brokers **internalize** flow; outcomes can differ from “pure exchange book” intuition while still consistent with **best execution** policies and disclosures.

5. **Measurement discipline:** If you care quantitatively, log **order timestamps**, **child fills**, and **NBBO** snapshots (where available) for post-trade analysis.

**Related concept docs:** `stop-to-market.md`, `gap-risk.md`, `halts.md`

---

*Educational content only; not investment advice.*
