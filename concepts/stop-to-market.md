# Stop → Market

Dual perspective: everyday intuition vs how exchanges and brokers actually treat the order.

---

## Layman’s perspective

You set a **tripwire price**. Nothing happens until the market **touches or crosses** that level (per your broker’s rules). Then your instruction changes instantly to: **“Get me out now at whatever the market will pay.”**

So the stop number is **when to panic-exit**, not **the price you will get**. If the world is falling apart, “whatever the market will pay” can be a lot worse than the tripwire.

**Analogy:** Fire alarm rings → you run outside. The “alarm” is not the temperature outside; it’s **when you start running**.

---

## Technical perspective

**Definition (typical U.S. equity retail):** A **stop order** (sell stop below market, buy stop above) is a **conditional order**. Until triggered, it is not an active bid/offer in the book in the same way as a native limit.

**Trigger:** When the stop condition is satisfied (implementation detail: often last sale and/or NBBO vs **last sale** conventions—firms can differ per SEC guidance), the order **transforms** into a **market order** (or equivalent aggressive execution instruction).

**Post-trigger behavior:** A market order seeks **prompt execution** at **prevailing prices** across protected venues / routing logic (Reg NMS context for NMS stocks during regular hours). There is **no contractual guarantee** that any fill equals the stop price.

**Key regulatory framing:** The SEC states the stop price is **not** the guaranteed execution price; in fast markets the market order can fill **far** from the stop.  
— [SEC Investor Bulletin: Stop, Stop-Limit, and Trailing Stop Orders](https://www.sec.gov/resources-for-investors/investor-alerts-bulletins/ib_stoporders)

**Broker disclosure example:** Robinhood states a stop triggers a market order and execution may be **very different** from the stop, especially at the open or in volatility.  
— [Robinhood — Stop order](https://robinhood.com/us/en/support/articles/stop-order/)

---

## Deeper understanding

1. **Two-stage mental model:** (A) *state machine*: resting stop → triggered → child market order; (B) *liquidity*: the child order consumes the order book until filled or end of instruction.

2. **Why slippage is “allowed”:** After trigger, you are no longer asking “trade at $X”; you are asking “**cross the spread and keep taking liquidity** until flat.” The stop was only permission to enter that mode.

3. **Clustered stops:** Many participants place stops near the same levels. Triggers can **accelerate** price movement, worsening fills for late sellers in the cascade (market-structure feedback).

4. **Not a substitute for a hard loss cap:** Maximum loss is bounded by **path dependence** (gaps, halts, liquidity), not by the stop **numeric** alone.

**Related concept docs:** `stop-limit.md`, `gap-risk.md`, `slippage.md`, `stop-limit-non-fill-vs-stop-market-slippage.md`

---

*Educational content only; not investment advice.*
