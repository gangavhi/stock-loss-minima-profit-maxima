# Extended Hours vs Regular Session: Behavior for Stops

Dual perspective: “I thought my stop worked 24/7” vs sessions, NBBO, and broker policy.

---

## Layman’s perspective

**Regular session** (roughly **9:30 a.m.–4:00 p.m. ET** for U.S. listed stocks) is when most people think “the market is open.” Liquidity is usually **deepest**, and the ecosystem around **stops + market orders** is what retail help docs most often describe.

**Extended hours** (pre-market / after-hours, and in some offerings **overnight** windows for certain names) is **not** the same product wearing a night mask:

- Fewer participants → **thinner** books, **wider** swings.
- Your broker may **not offer** the same order types outside regular hours, or may **restrict** you to limits.
- Prices you see after hours may **not** match what the next regular session **opens** at.

So a protective stop is not a universal “always-on fuse” across all clocks unless your broker explicitly implements that—and even then, liquidity differs.

**FINRA:** Extended-hours trading can be less liquid, more volatile; NBBO-linked best-price obligations for regular hours **do not** apply the same way outside regular hours; firms may impose limits on order types and venues.  
— [FINRA — Extended-Hours Trading: Know the Risks](https://www.finra.org/investors/insights/extended-hours-trading)

**Robinhood (example):** Stop order help text states the stop triggers a market order executed during **market hours** only (read together with their market-order / session disclosures).  
— [Robinhood — Stop order](https://robinhood.com/us/en/support/articles/stop-order/)

---

## Technical perspective

**Regular trading hours (RTH):** For NMS stocks, **Reg NMS** concepts like protected quotations / trade-through rules apply in defined ways during **regular session** trading—this shapes how **market orders** interact with the **National Market System**.

**Extended hours (ETH):**

- Fragmentation: multiple ETH venues; **NBBO is not published** on the same RTH schedule—FINRA explicitly notes you can get **different prices** on different ETH systems vs what RTH NBBO would imply.
- Liquidity: lower participation → higher **volatility** and higher **partial-fill / non-fill** rates for certain order styles.
- **Order-type matrix** is **broker-specific**: many firms allow **limit** orders in ETH but disallow or reshape **market** and **stop-market** behavior.

**Stop order lifecycle nuance:**

- If a stop **cannot** legally / operationally become an ETH market order at your broker, then overnight price moves may **accumulate** into the **next RTH** open before a **stop → market** can express—this can **feel** like “the stop failed,” but it can be **session + product design**.

**Policy homework:** Read your firm’s **Extended Hours** disclosure, **order types** page, and **market order** update (some brokers moved to **collared market** / **auction-only** behaviors during certain conditions).

---

## Deeper understanding

1. **Two different liquidity universes:** RTH and ETH are not a single continuous liquidity pool; treating them as one chart is a **modeling error**.

2. **Opening auction as bridge:** Overnight ETH can influence **imbalance** messages and **indicative opens**, but the **official close** and **opening process** have their own mechanics—FINRA notes ETH does not determine official close and may diverge from next-day opens.

3. **24-hour retail products:** Newer “trade overnight” offerings change **availability** but not the **law of thin books**—tail risk remains.

4. **Testing mindset:** If you rely on protective orders, simulate **“halt through close + gap + ETH headline + RTH reopen”** paths, not only intraday RTH charts.

**Related concept docs:** `stop-to-market.md`, `gap-risk.md`, `halts.md`

---

*Educational content only; not investment advice.*
