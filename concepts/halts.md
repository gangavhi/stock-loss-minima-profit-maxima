# Halts

Dual perspective: “the stock froze” vs regulatory and exchange mechanisms that suspend matching.

---

## Layman’s perspective

A **halt** means trading **pauses** for that stock (or market-wide). Your app might show “halted” or no updates. You usually **cannot** rely on getting in or out **during** the halt at a predictable price.

When trading **resumes**, the price can **reopen** somewhere very different from where it paused—especially if news changed while everyone was waiting.

So halts add **time risk**: your information and other people’s information evolve while you are **stuck** in a position.

---

## Technical perspective

**Categories (high level):**

- **Regulatory halts** (e.g., SEC T12 / news-pending situations—terminology and procedures evolve; verify current rule text).
- **Exchange / LULD-related** trading pauses for listed equities when price moves exceed **band** parameters within a time window (Limit Up–Limit Down framework—details are rulebook-heavy and symbol/state dependent).
- **Corporate / administrative** halts around certain corporate actions (less common vocabulary for retail).

**Mechanism:** Matching engines stop printing trades in the halted symbol (subject to venue rules). **Open orders** may be handled per venue/broker policy (cancel, rest, reprice—**not universal**).

**Interaction with stops:**

- A resting stop does not “execute at the last pre-halt price” magically when the halt begins.
- On resume, **auction** / reopen process can produce a **discontinuous** print; a **stop → market** can then trigger and fill against **post-halt** liquidity.

**Why halts exist:** To dampen disorderly markets, allow information dissemination, and reduce erroneous / destabilizing cascades—tradeoffs vs **continuous liquidity**.

---

## Deeper understanding

1. **Halt ≠ predictable reopen:** Reopen price is an **equilibrium** outcome of accumulated orders and updated beliefs—not “last price + epsilon.”

2. **Order state machines:** From a systems view, halts are **global barriers** in the matching graph; client-side risk engines must model **non-tradable intervals**.

3. **Cross-market effects:** Related instruments (options, ADRs, ETFs) may keep trading, shifting **implied fair value** while the stock is halted—when the stock returns, it may **snap** toward that implied value.

4. **Operational UX risk:** Retail users sometimes confuse **app lag**, **Wi‑Fi issues**, or **broker outages** with halts—use **official exchange status** feeds when investigating.

**Related concept docs:** `gap-risk.md`, `slippage.md`, `extended-hours-vs-regular-session-stops.md`

---

*Educational content only; not investment advice.*
