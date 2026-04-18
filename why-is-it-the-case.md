# Why Is It the Case? Mechanics Behind Worse-Than-Stop Fills

This document explains **why** a stop at **$95** can still produce fills around **$90** (or lower) without assuming malice.

## 1) A stop-loss is usually a trigger, not a floor

For a typical **sell stop** configured as **stop → market**:

- When the stop condition is satisfied, the broker’s system aims to **execute promptly** as a market order.
- A market order seeks **best available price now**, not “$95.”

If the next available prices are **$92 / $91 / $90**, that is where trades can clear.

References:

- [SEC — Stop orders (trigger vs guaranteed price)](https://www.sec.gov/resources-for-investors/investor-alerts-bulletins/ib_stoporders)
- [Robinhood — Stop order (volatility / far from stop)](https://robinhood.com/us/en/support/articles/stop-order/)

## 2) Gaps: price can “jump over” your stop level

Stocks do not trade continuously through every cent at every instant across all time.

- **Overnight news** can make the next session open **below** your stop.
- **Opening auctions** can print a price that never “visits” your stop in a negotiable way during regular hours the way you imagine.

In a gap, your stop may still **trigger**, but only once the market is trading again — and the first tradeable prices may already be near **$90**.

## 3) Slippage: liquidity and speed matter

Even intraday, “price” is not one magical number; it is an **order book** and a stream of trades.

If sellers overwhelm buyers around the stop:

- You may get filled **through** multiple price levels.
- **Spreads widen**; **depth thins**; **volatility bursts**.

That is classic **slippage**: executed price differs from the “headline” price you had in mind.

## 4) Halts: time passes, information changes

If trading halts, your stop generally does not “freeze the world.” When trading resumes, prices can **reopen** at very different levels, and queued liquidity can change.

## 5) Volatility feedback: stops can cluster

Robinhood’s documentation notes an important market-structure angle: in extreme moves, **many sell stops** can activate and add **downward pressure**, increasing the chance of execution **well below** the stop price during a cascade. [Robinhood — Stop order](https://robinhood.com/us/en/support/articles/stop-order/)

This is not unique to Robinhood; it is a general concern during disorderly markets.

## 6) Trigger conventions: “touched” vs “printed” vs quotes

The SEC notes brokers can differ in whether stop triggers rely on **last sale** vs **quotation** conventions. That can matter around rapid prints and flickering quotes. [SEC bulletin](https://www.sec.gov/resources-for-investors/investor-alerts-bulletins/ib_stoporders)

## 7) Stop-limit: different failure mode

If someone uses **stop-limit** hoping to cap price:

- You might avoid a catastrophic fill **or**
- You might **not sell at all** if price blows through your limit without resting there — which can produce **even larger** losses than a bad stop-market fill.

So “more control” trades off against **non-exit risk**.

## Summary table

| Mechanism | Typical effect vs a $95 stop-market |
|----------|--------------------------------------|
| Gap down at open | Fill can be **far below** $95 |
| Thin book / fast tape | Slippage **below** $95 |
| Halt / reopen | Large discontinuity |
| Clustered stops | Worse prices during cascades |

## What this implies for risk budgeting

If your true constraint is “**I cannot lose more than X%**,” a retail stop-market order is often **the wrong abstraction** unless position sizing, instrument choice, and options/hedging strategies are aligned — because **tail execution** can exceed X% even when the order “worked as designed.”
