# XYZ Bank transaction testing
**Bhoomika K · Manual QA portfolio**

A customer has 700 in a demo account. Withdrawing 701 should leave the balance alone. Withdrawing 700 should leave a zero balance and a debit in history. This project follows both actions, then checks what happens when the customer filters or resets that history.

## What the retest found

| Check | Observed on account 1006 |
|---|---|
| Balance | A deposit of 1,000 and a withdrawal of 300 left 700. The app rejected 701 and accepted exactly 700. A separate before-and-after history check found no visible debit after rejection. |
| Transaction history | The first view was empty. Reopening it showed all three entries with the same date bounds. |
| Invalid amounts | Deposit and Withdraw both kept the balance at 78 when given 0 or −1. Neither form explained the rejection. |
| Reset | One click cleared four transactions and returned the balance to zero. No confirmation appeared. |

[Retest results and screenshots](docs/retest.md) · [28 desktop test cases](test-cases/transaction-test-cases.csv) · [Test plan](docs/test-plan.md) · [Earlier results](runs/earlier/results.csv)

The results above come from an assistant-run review of the public practice app. The desktop sheet is available for an independent run. All accounts and amounts are simulated.

![History after reopening, showing one credit and two debits](evidence/retest/BT-04b-reopen.jpg)
