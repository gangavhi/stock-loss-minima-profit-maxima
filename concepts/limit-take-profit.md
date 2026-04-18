# Limit Take-Profit

Dual perspective: locking in a target sale vs the exchange’s actual matching constraints.

---

## Layman’s perspective

**Take-profit** usually means: “If someone will pay **at least my target**, sell my shares.” On most apps that is implemented as a plain **sell limit** at or above the current market (for a long): **“Sell at $110 or better.”**

You are **not** guaranteed the stock will ever hit $110. You *are* saying: “I refuse to sell below $110 (for that order).” If the price peaks at $109 and reverses, you may **never** sell—**even if** you would have been happy with $108 in hindsight.

So take-profit is about **price discipline**, not **timing certainty**.

---

## Technical perspective

**Order type:** Typically a **limit order** to sell (long exit) at price \(P\) where \(P\) is above the prevailing bid (for a profit target).

**Matching logic (simplified):** A sell limit at \(P\) rests in the book (or in broker internalization logic) and can execute when **aggressive buy interest** crosses at \(\ge P\) (or equivalent trade reporting / price improvement paths).

**Partial fills:** Large size may fill across multiple trades/prices \(\ge P\).

**Time in force:** `DAY`, `GTC`, etc. change whether the order survives the session.

**Not a “stop”:** A pure limit take-profit does **not** have a stop trigger unless you combine products (brackets, OCO, algorithmic wrappers—availability varies by broker).

**Distinction from stop-limit take-profit:** Some strategies use **buy/sell stop-limits** for breakout entries or structured exits; a simple “sell at $110 limit” while price is $100 is just a **limit**, not a stop-triggered state machine.

---

## Deeper understanding

1. **Opportunity cost vs regret:** Limit take-profit optimizes for **minimum acceptable exit price** per share, not for **capturing the top** or **never giving back gains**.

2. **Path dependence:** In continuous trading, whether your limit trades depends on whether **order flow** actually trades through your price level with enough size **before** the trend reverses.

3. **Queue position:** If many sellers are lined at $110, you may fill late or partially during a brief spike—microstructure matters for large orders.

4. **Corporate actions / splits:** Target prices must be mentally adjusted if the share count or price series changes.

5. **Pairing with risk orders:** Some platforms offer **bracket** / **OCO** (one-cancels-other) constructs: take-profit limit + protective stop. Behavior is **broker-specific**; read the disclosure: each leg still carries its own gap/slippage/non-fill economics.

**Related concept docs:** `stop-to-market.md`, `stop-limit.md`, `gap-risk.md`

---

*Educational content only; not investment advice.*
