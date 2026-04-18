# Why Major Platforms Don’t “Adhere Strictly” to Stop-Loss: Technical and Market-Structure Reality

## Reframe the question

Major platforms generally **do not promise** “your maximum loss equals your stop percentage.”

They typically offer **order types defined by industry practice and regulation**, where:

- **Stop price** = **trigger**
- **Execution price** = **outcome of matching** under liquidity, volatility, halts, and time

So the platform is often **adhering strictly to what a stop order is** — while the user is **adhering strictly to a different mental contract** (“hard loss cap”).

Robinhood explicitly warns the execution may be **very different** from the stop price. [Robinhood — Stop order](https://robinhood.com/us/en/support/articles/stop-order/)

## Technical challenges (why “hard floor at $95” is not trivial)

### 1) No central “true price” at all times

Markets are **distributed** across venues and liquidity pools. Consolidated tapes summarize activity, but executable prices depend on **where** your broker routes and **what** is resting in the book at that instant.

A stop cannot magically create buyers at $95.

### 2) Continuous trading is not continuous in practice

Even during “regular hours,” liquidity varies. In stress, the **next tradable price** can be several percent away.

### 3) Auction mechanics at the open/close

Opens (and sometimes closes) involve **auction** dynamics. Imbalances can produce prints that surprise retail intuition.

### 4) Halts and regulatory pauses

Trading halts break the assumption “if price hits X, I can trade near X.” After a halt, **price discovery** may restart far away.

### 5) Market-order obligations vs price guarantees

When a stop becomes a market order, the broker’s problem becomes “**best execution / prompt execution**” under rules and policies — not “**$95**.”

The SEC’s educational materials emphasize the **non-guaranteed** execution price for stop-market behavior. [SEC — Stop orders](https://www.sec.gov/resources-for-investors/investor-alerts-bulletins/ib_stoporders)

### 6) Trigger semantics and data feeds

Stops are implemented against **market data** and **venue rules**. Microstructure effects (prints, flicker, NBBO changes) can cause triggers at moments that feel “unfair” to a human watching a chart — even when the system is operating within defined rules.

SEC notes firms can differ on **last sale vs quotations** for triggers. [SEC bulletin](https://www.sec.gov/resources-for-investors/investor-alerts-bulletins/ib_stoporders)

### 7) Extended hours complexity

Retail platforms differ in what is allowed **pre/post market**. Even when extended trading exists, liquidity can be thinner, increasing tail outcomes.

Robinhood’s stop article ties stop-market activation to **market hours** behavior in its framing (and retail market-order constraints in extended hours are a common industry limitation). [Robinhood — Stop order](https://robinhood.com/us/en/support/articles/stop-order/)

### 8) “Protective” features can change outcomes

Some brokers apply **collars**, **price checks**, **auction-only** behaviors, or other **risk controls** during extreme conditions. These can help or hurt depending on the scenario — but they underscore that execution is a **pipeline**, not a single slider labeled “max loss.”

## Why this is not usually “Robinhood-specific”

The phenomenon is **general**: it follows from **liquidity + order type + volatility**.

Retail apps differ in **UX naming**, **defaults**, **extended hours**, and **routing**, but the core tension remains:

- **Certainty of exiting** vs **certainty of exit price**

Pick one (and even then, tail risks remain: halts, delisting, etc.).

## If a product truly promised “max loss = stop%”

That would be closer to **insurance** or a **structured payoff** than a standard exchange order. It would require explicit contractual payoff engineering (and usually someone else bearing tail risk).

Standard stops are **not** that product.
