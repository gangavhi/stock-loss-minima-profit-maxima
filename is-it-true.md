# Is It True? “My 5% Stop Didn’t Work — I Lost 10%”

## Short answer

**Yes, it can be true — and it does not necessarily mean the broker ‘ignored’ the stop or cheated.** In the most common retail setup (**sell stop that becomes a market order**), a **5% stop** means “**try to start selling around $95**,” not “**I can’t lose more than 5%**.”

If the stock **gaps down**, **halts and reopens lower**, or **moves faster than available liquidity** at $95, your **average fill** can be near **$90** (about **10%** loss from $100) or worse.

## When it would be “false” or misleading wording

Claims like “stop loss guarantees max 5% loss” are **generally false** for standard stop-market mechanics.

What *is* true:

- The stop is usually a **real trigger** tied to market data rules at your broker/venue.
- After trigger, execution is constrained by **market realities**, not by your psychological loss budget.

Authoritative framing:

- **SEC:** stop price is **not** the guaranteed execution price; in fast markets execution can deviate substantially. [SEC Investor Bulletin — Stop orders](https://www.sec.gov/resources-for-investors/investor-alerts-bulletins/ib_stoporders)
- **Robinhood:** stop becomes a market order; execution may be **very different** from stop, especially at the open or in volatility. [Robinhood — Stop order](https://robinhood.com/us/en/support/articles/stop-order/)

## Cases where something else happened (worth verifying)

If the outcome seems impossible even under gap/slippage logic, investigate **operational** explanations:

- **Wrong order type** (limit vs stop vs stop-limit; buy vs sell)
- **Wrong symbol** / ADR vs ordinary shares confusion
- **Order not active** (canceled, rejected, expired day-order)
- **Extended hours**: some stop behaviors are **regular-hours-centric** on retail apps; overnight moves can compress into an opening print
- **Corporate action** (split, merger consideration) adjusting basis or tick data
- **Partial fills** and subsequent price moves
- **Different trigger convention** (some venues/brokers discuss last sale vs quotes for triggers — SEC notes firms can differ). [SEC bulletin](https://www.sec.gov/resources-for-investors/investor-alerts-bulletins/ib_stoporders)

## Bottom line

Your friend’s story is **plausible and common in principle** for **stop-market** exits on volatile or illiquid names.

If you want a rigorous post-mortem for a specific trade, you need the **order audit trail**: timestamps, order type, trigger time, route, fills, and any halts on the tape for that session.
