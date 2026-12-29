# Send a delivery date with every order confirmation?

Invented example. 2026-03-05

**Verdict: Adapt.** Send the date only for plants that are in stock.

- **Claim:** adding a date to every confirmation raises orders answered within one working day
  from 171 to 190 of 200, without more than 9 wrong dates.
- **Marks set before the test:** adopt at 190 or more with 9 wrong dates or fewer. Reject below
  175.
- **Method:** replay of the 200 saved February orders, nothing sent.
- **Numbers:** 196 answered in time, but 31 wrong dates. All 22 extra errors were plants out of
  stock. With those held for a person: 191 answered in time, 9 wrong dates.
- **What would change it:** a stock count that is right for plants on back order.
