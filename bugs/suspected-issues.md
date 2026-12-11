# Issue Index

Issues I found while testing deposits, withdrawals and reset. They are based on usability expectations, as the app has no documented requirements.

| ID | Finding | Severity / priority | Observed |
|---|---|---|---|
| BUG-01 | Zero and negative amounts give no validation message | Low / P2 | Balance stayed unchanged and no message appeared |
| BUG-02 | Reset clears history and sets the balance to zero without confirmation | Medium / P1 | No confirmation appeared before clearing |

## Evidence

- [Negative withdrawal](../evidence/05-negative-withdrawal.png)
- [Zero deposit](../evidence/06-zero-deposit.png)

[Retest evidence](../docs/retest.md) · [Original reports and additional UI observations](../runs/earlier/findings.md)
