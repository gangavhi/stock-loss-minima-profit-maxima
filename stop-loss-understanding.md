# Stop-Loss Understanding: What the Order Actually Promises

This note defines **what a typical retail “stop loss” is in market structure terms**, so expectations can be aligned with reality before discussing failures or “bugs.”

## The scenario (numbers)

- **Entry:** Buy at **$100**
- **Intent:** “Cap loss at **5%**” → mentally anchor at **$95**
- **Intent:** “Book profit at **10%**” → typically means **$110** (if the text said “$100,” that would be break-even, not +10%)

The rest of this document assumes **$95** stop and **$110** profit target unless stated otherwise.

## What “stop loss” usually means on apps like Robinhood

On many U.S. retail brokers, a plain **sell stop** (often labeled stop-loss) is:

1. **A trigger price** (the “stop”) — *not* a guaranteed sale price.
2. When the stop condition is met, the order typically becomes a **market order** (or equivalent “seek liquidity now” behavior).
3. The market order is worked for **prompt execution at the best price currently available** subject to venue rules, liquidity, halts, and volatility.

Robinhood states this explicitly: the stop price **does not guarantee** the execution price, and during volatility the execution may be **far** from the stop price. See [Robinhood — Stop order](https://robinhood.com/us/en/support/articles/stop-order/).

The SEC’s investor bulletin makes the same core point: the stop price is a **trigger** that converts the order into a market order; execution can **deviate significantly** from the stop in fast markets. See [SEC Investor Bulletin: Stop, Stop-Limit, and Trailing Stop Orders](https://www.sec.gov/resources-for-investors/investor-alerts-bulletins/ib_stoporders).

## Mental model: “Stop” is a fire alarm, not a price lock

- **Stop price:** “Start trying to exit *now*.”
- **Execution price:** “What the market lets you get *when your turn comes*.”

If many sellers appear at once, or the next trade prints far below your stop, your fill can be worse than the stop.

## Common order-type distinctions (high level)

| Order shape | What you usually gain | What you usually give up |
|------------|------------------------|---------------------------|
| **Stop → market** | High likelihood you exit once triggered | **No cap** on how bad the fill can be vs stop (slippage / gaps) |
| **Stop-limit** | A **ceiling** on how bad the fill can be (the limit) | Risk the order **does not execute** if price blows through your limit |
| **Limit take-profit** | Control on sale price (if it trades there) | May not fill if price never reaches the limit |

There is no retail-standard order that simultaneously guarantees: “Always exit *and* always exit at exactly $95 or better.” Markets can gap; liquidity can vanish.

## Related concepts to learn next

- **Gap risk** (overnight news, openings)
- **Slippage** (fast tape, thin book)
- **Halts** (trading pauses)
- **Extended hours** vs regular session behavior for stops
- **Stop-limit non-fill risk** vs **stop-market slippage risk**

Companion docs in this folder:

- `is-it-true.md`
- `why-is-it-the-case.md`
- `why-major-platforms-does-not-adhere-to-stop-loss-strictly-technical-challenges.md`
- `is-there-opportunity-in-this-space.md`
- `layman-terms-explaination.md`

## Disclaimer

Educational research notes only; not investment, tax, or legal advice. Broker features vary by jurisdiction and product.
