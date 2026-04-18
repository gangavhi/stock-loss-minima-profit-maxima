# Stop-Limit

Dual perspective: what traders *think* they bought vs the actual two-parameter contract.

---

## Layman’s perspective

A **stop-limit** is two numbers:

1. **Stop:** “Wake up the order when trouble (or opportunity) hits this level.”
2. **Limit:** “After I’m awake, I will **only** accept this good a price or better.”

For a **sell stop-limit** (protecting a long): you might say, “If it falls to **$95**, try to sell — but **not below $95**” (or not below whatever limit you set).

The catch: if the market **skips** from $96 to $88 without enough trading at $95, your order may **never fill** while you still own a crashing stock. You traded away **“I’m sure to exit”** for **“I’m sure not to sell too cheap”**—and “too cheap” might mean “no sale at all.”

---

## Technical perspective

**Structure:** Stop-limit = **stop trigger** + **limit order** that becomes active once triggered.

- **Sell stop-limit:** Trigger when last/quote convention crosses **at or below** stop (broker/venue rules apply). Once active, behave as a **sell limit** at the limit price: execute at **limit or higher** (better for seller), not lower.

- **Buy stop-limit:** Mirror logic for upside breaks.

**Execution outcome set:**

- If, after trigger, the book supports trading at or better than the limit, you can fill (possibly partial).
- If price **gaps through** the limit band, you may get **zero fill** while the market trades away.

**SEC:** A stop-limit includes a limit price; it may **not execute** if the stock’s price moves away from the limit in a fast-moving market.  
— [SEC Investor Bulletin](https://www.sec.gov/resources-for-investors/investor-alerts-bulletins/ib_stoporders)

**Design tension:** You are inserting a **price constraint** on top of a **conditional exit**. That constraint interacts with **auction dynamics**, **halt reopen prints**, and **thin books**.

**Stop vs limit distance:** The SEC gives an example where stop and limit differ (sell stop at $3.00, limit at $2.50): the order becomes an active limit at $3.00 but can only execute at **$2.50 or better**.  
— Same bulletin.

---

## Deeper understanding

1. **Non-monotonic “safety”:** Stop-limit can **reduce** worst-case sale price vs stop-market *if it fills*—but can **increase** portfolio risk if it **doesn’t fill** and you remain long through a larger decline.

2. **Trigger without meaningful liquidity:** Trigger can occur on a **print** that does not support resting size at the limit; you then join the queue as a limit seller in a falling tape.

3. **Reg NMS / regular hours:** Once active as a limit, standard limit order behavior and **protected quotations** concepts apply during the regular session (distinct from extended-hours fragmentation—see `extended-hours-vs-regular-session-stops.md`).

4. **Parameterization skill:** Advanced users sometimes set stop and limit **slightly apart** to allow *some* concession vs total gap-through—still a compromise, not a free lunch.

**Related concept docs:** `stop-to-market.md`, `stop-limit-non-fill-vs-stop-market-slippage.md`

---

*Educational content only; not investment advice.*
