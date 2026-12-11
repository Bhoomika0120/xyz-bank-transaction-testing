# Issue Index

Issues I found while testing deposits, withdrawals, history and reset. They are based on usability expectations, as the app has no documented requirements.

| ID | Finding | Severity / priority | Observed |
|---|---|---|---|
| BUG-01 | Zero and negative amounts give no validation message | Low / P2 | Balance stayed unchanged and no message appeared |
| BUG-02 | Reset clears history and sets the balance to zero without confirmation | Medium / P1 | No confirmation appeared before clearing |
| BUG-03 | History can open empty even though transactions exist | Low / P2 | History was empty at first and showed the entries after reopening |

## Evidence

- [Deposit zero](../evidence/retest/D1.jpg)
- [Deposit negative](../evidence/retest/D2.jpg)
- [Withdrawal zero](../evidence/retest/W1.jpg)
- [Withdrawal negative](../evidence/retest/W2.jpg)
- [History empty on first view](../evidence/retest/H1.jpg)
- [History entries after reopening](../evidence/retest/H2.jpg)

· [Original reports and additional UI observations](../runs/earlier/findings.md)
