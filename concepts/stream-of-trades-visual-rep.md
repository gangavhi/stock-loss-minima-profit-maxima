# Stream of Trades & Order Book: Why a $95 Stop Can Fill Near $90

**Core idea:** The chart line you see is a *summary*. A **stop at $95** does not create buyers at $95. Once triggered, your sell becomes **liquidity-taking**: it walks down the **bid side of the book** and prints a **stream of trades** at whatever prices clear next—often **below** $95 in a fast move.

---

## 1. “One price” vs what actually exists

```
CHART (last trade or mid)          REALITY AT ONE INSTANT
        │                          ┌─────────────────────────────┐
        │  "$96"  ← headline       │  ASK (sellers)              │
        │                          │    $97.10  │ 400 sh         │
        │                          │    $97.00  │ 1,200 sh       │
        │                          ├────────────┴──────────────────┤ ← spread
        │                          │  BID (buyers willing to pay)  │
        │                          │    $96.80  │ 300 sh         │
        │                          │    $96.70  │ 500 sh         │
        │                          └─────────────────────────────┘
```

The “price” on TV is **one coordinate**; execution for an aggressive seller depends on **how deep** those bids are and **who else** is selling at the same time.

---

## 2. Order book snapshot: bids stacked below the “best” bid

Imagine **last sale** was **$96.00**. Your **sell stop** is at **$95.00**.  
Below the touch, the book might look like this (simplified—only **bid** depth shown):

```
  PRICE    SIZE (sh)    CUMULATIVE BUY INTEREST AT OR ABOVE THIS LEVEL
  ─────    ─────────    ─────────────────────────────────────────────
  $96.00      200                    (best bid — small)
  $95.50      300
  $95.00      400      ← your stop TRIGGERS when trade/quote rules say "$95 touched"
  $94.50      600
  $94.00      900
  $93.00    1,500
  $92.00    2,000
  $91.00    2,500
  $90.50    3,000      ← by here, a large exit can be fully worked
```

**Layman read:** There is **no single $95** where unlimited stock can sell. There are **stacks of orders**. A big exit **eats through** the stack.

**Technical read:** Your triggered **market(-like) sell** matches against **price-time priority** on the opposite side; large **notional** consumes multiple **price levels**—**walk the book** → **slippage** vs the stop *trigger* level.

---

## 3. Same moment, many sellers: the “stream of trades”

When fear hits, **many** stop and market sells arrive together. The **next trades** are not “at $95”—they are whatever clears **now**:

```
  TIME →
  trade#   price    size    note
  ──────   ─────    ────    ─────────────────────────────────────
    t1     $95.80   100     last print before cascade ends
    t2     $95.20   400
    t3     $94.50   800     book thinning
    t4     $93.10  1,200
    t5     $91.00  2,000
    t6     $90.20  1,500     your fills may span t3–t6
    ...
```

Your **average fill** might land near **$90** even though the **condition** that fired the exit was tied to **$95**. The stop fixed **when** the exit *started*, not **where** every share *cleared*.

---

## 4. Mermaid: trigger vs child order consuming depth

```mermaid
flowchart LR
  subgraph trigger["Stop logic"]
    S["Stop price $95"]
    T["Condition met → release sell"]
  end

  subgraph book["Bid side of book (simplified)"]
    B1["$95 × 400"]
    B2["$94.5 × 600"]
    B3["$93 × 1500"]
    B4["$90.5 × 3000"]
  end

  subgraph prints["Stream of trades (fills)"]
    F1["Fill @ ~$95"]
    F2["Fill @ ~$94.5"]
    F3["Fill @ ~$93"]
    F4["Fill @ ~$90"]
  end

  S --> T
  T --> B1
  B1 --> F1
  B1 --> B2
  B2 --> F2
  B2 --> B3
  B3 --> F3
  B3 --> B4
  B4 --> F4
```

Reading left to right: **trigger** is one event; **fills** are many events at **descending** prices as depth is consumed.

---

## 5. Mermaid sequence: why “$95” and “fill @ $90” coexist

```mermaid
sequenceDiagram
  participant Chart as Chart / Last sale
  participant Stop as Your stop @ $95
  participant Book as Order book
  participant You as Your sell order

  Chart->>Stop: Price touches $95 (trigger rules)
  Stop->>You: Become aggressive sell (market-like)
  You->>Book: Hit best bids in sequence
  Book-->>You: Partial fill @ $95.xx
  Book-->>You: Partial fill @ $94.xx
  Book-->>You: Partial fill @ $93.xx
  Book-->>You: Partial fill @ $90.xx
  Note over You: Volume-weighted avg ≈ $90
```

---

## 6. One picture: gap vs continuous walk

Two different ways you end up **far** from $95:

| Mechanism | Visual intuition |
|-----------|------------------|
| **Gap** | Price **jumps** from one cell to a lower cell; no trades in between. |
| **Slippage (intraday)** | Price **walks** down: many trades, each clearing the next **slice** of the book. |

```
  GAP (overnight / halt reopen)          SLIPPAGE (same session, fast tape)

  $96  ●                                $96  ●──┐
       │                                     │  │ many small trades
  $95  │  (no prints here)                  $95  ○──┘
       │                                     │
  $90  ●  next print                        $90  ●  ← your average here
```

Both can make a **$95 stop** result in **$90-ish** economics; the **order book + trade stream** story is mainly the **right-hand** path.

---

## Takeaway

- **Stop $95** ≈ **when** to join the **exit queue** with an aggressive order.
- **Fills ~$90** ≈ **where** the **bid stack** and **competing sells** allowed the **stream of trades** to clear your size.

For regulatory wording on trigger vs execution price, see the [SEC stop order bulletin](https://www.sec.gov/resources-for-investors/investor-alerts-bulletins/ib_stoporders). For broker-side disclosure on stops becoming market orders, see [Robinhood — Stop order](https://robinhood.com/us/en/support/articles/stop-order/).

---

*Educational visualization only; not investment advice.*
