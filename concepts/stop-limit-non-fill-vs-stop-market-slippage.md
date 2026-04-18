# Stop-Limit Non-Fill Risk vs Stop-Market Slippage Risk

Dual perspective: choosing between two different bad outcomes vs mapping them to order-type math.

---

## Layman’s perspective

You face a fork:

| Path | Plain English | What can go wrong |
|------|----------------|-------------------|
| **Stop → market** | “If we hit trouble, **get me out**, price be damned.” | You exit, but maybe at a **terrible** price (**slippage** / gap-through fills). |
| **Stop-limit** | “If we hit trouble, try to exit — **but don’t give it away** below my limit.” | You might **not sell at all** while the stock keeps falling (**non-fill** / stranded position). |

There is no universal “safe” choice—only **which risk you prefer to own**.

**SEC:** Stop orders become market orders; execution can deviate from stop. Stop-limit orders may **not execute** if price moves away from the limit.  
— [SEC Investor Bulletin](https://www.sec.gov/resources-for-investors/investor-alerts-bulletins/ib_stoporders)

---

## Technical perspective

Let stop = \(S\), limit = \(L\) (sell stop-limit: typically \(L \le S\) or \(L\) near \(S\) depending on intent; SEC example uses stop above limit for a sell stop-limit narrative—always verify sign conventions in your broker UI).

**Stop-market (sell):**

- **Trigger set:** \( \text{last} \le S \) (or quote-based rule)
- **Child order:** market (liquidity-taking)
- **Feasible outcomes:** Fill \(\approx\) prevailing prices \(\ll S\) possible under gaps / thin book
- **Dominant risk:** **execution risk** (price uncertainty), comparatively lower **non-exit** risk once triggered

**Stop-limit (sell):**

- **Trigger set:** same trigger semantics (firm-dependent)
- **Child order:** limit at \(L\): fills require trades at \(\ge L\) (better for seller)
- **Dominant risk:** **non-execution** if best bid collapses below \(L\) and never returns
- **Secondary risk:** partial fills + continued adverse move on remainder

**Formal tradeoff (conceptual):**

- Stop-market: higher **probability of flat position** after trigger, higher **variance of wealth** from fill price.
- Stop-limit: lower **probability of immediate flat** in gap scenarios, lower **variance conditional on fill**, but **fat left tail** from staying long through disaster.

**Trailing variants:** Same tension, with a **moving** stop parameter; still resolves to market vs limit child behavior.

---

## Deeper understanding

1. **Utility function matters:** A trader who **cannot** tolerate being in the trade after \(S\) should not rely on a tight stop-limit in gap-prone names. A trader who **cannot** tolerate a catastrophic print should not assume stop-market caps loss at \(S\).

2. **“Widen the limit” is not free:** Loosening the limit toward stop-market reduces non-fill probability but **re-imports** slippage-like outcomes (and can behave oddly around partial queues).

3. **Event windows:** Binary events (earnings, clinical reads) inflate **jump risk**, which is exactly where stop-limit non-fills concentrate.

4. **Product design implication:** Honest UX should force users to pick: **“prioritize exit”** or **“prioritize min price”**—not imply both.

5. **Alternatives (high level):** Smaller size, different instrument, options hedges, or pre-planned **manual** discipline each change the outcome distribution; none is a moral victory—just different engineering.

**Related concept docs:** `stop-to-market.md`, `stop-limit.md`, `gap-risk.md`, `slippage.md`

---

*Educational content only; not investment advice.*
