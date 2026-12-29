# Send a delivery date with every order confirmation?

Invented example. In a project, this file would be `docs/research/2026-03-05-delivery-date.md`.

**Verdict: Adapt.** Send the date only for plants that are in stock, and hold the rest for a person.

## Saved before the test (2026-03-05)
- **Claim:** a date in every confirmation raises orders answered within one working day from 171 to
  190 of 200, with no more than 9 wrong dates and no more than 20 emails held for a person.
- **Has to beat:** today's confirmation, which has no date.
- **Adopt:** 190 or more answered in time, and both limits hold.
- **Reject:** fewer than 175 answered in time, or more than 20 wrong dates.
- **Ask:** anything between.

## Result
Replays of saved orders. Nothing was sent.

| Trial | Orders | Answered in time | Wrong dates | Held for a person |
|---|---|---|---|---|
| Today's way | 200 from February | 171 | 9 | 14 |
| 1. Date in every email | 200 from February | 196 | 31 | 0 |
| Today's way | 200 from January | 168 | 8 | 15 |
| 2. Date only when in stock | 200 from January | 191 | 6 | 19 |

- **Trial 1 hit the reject mark.** All 22 extra wrong dates were for plants that were out of stock.
- **Trial 2 tested the changed idea on orders it hadn't seen.** It reached the adopt mark.
- **Weakest point:** January is a quiet month. In spring, more plants are out of stock, so more emails
  may be held.
- **What would change the verdict:** more than 20 held emails in 200 spring orders, or a stock count
  that is also right for plants on back order.

The goal for right dates is still open: 6 wrong dates, and the target is 0. The verdict means worth
building. The owner still decides when customers get the new email.
