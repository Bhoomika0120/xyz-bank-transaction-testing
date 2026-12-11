# XYZ Bank Transaction Testing

Manual testing of deposits, withdrawals, transaction history and reset on the public [XYZ Bank practice app](https://www.globalsqa.com/angularJs-protractor/BankingProject/).

![Manual Testing](https://img.shields.io/badge/Testing-Manual-blue)
![Passed](https://img.shields.io/badge/Passed-5-brightgreen)
![Failed](https://img.shields.io/badge/Failed-2-red)

## Test environment

| Item | Details |
|---|---|
| Tester | Bhoomika K |
| Browser | Microsoft Edge |
| Operating system | Windows |
| Test date | 11 December 2026 |
| Test user | Harry Potter (demo accounts) |

## Test results

| # | Scenario | Expected result | Actual result | Status |
|---|---|---|---|---|
| 1 | Deposit 1,000, then withdraw 300 (account 1006, starting at 0) | Balance is 700 | Balance was 700 | ✅ Pass |
| 2 | Withdraw 701 with a balance of 700 | Rejected, balance unchanged | Error message shown, balance stayed 700 | ✅ Pass |
| 3 | View history, then reopen it | Only successful transactions are listed and remain after reopening | 1,000 credit and 300 debit listed, no 701 entry, entries remained | ✅ Pass |
| 4 | Deposit or withdraw 0 or -1 | Rejected with a validation message | Balance unchanged, no message | ❌ Fail |
| 5 | Reset transaction history | Asks for confirmation first | No confirmation, balance went to zero | ❌ Fail |
| 6 | Withdraw exactly 700 | Balance is 0, debit appears in history | Balance was 0, debit appeared in history | ✅ Pass |
| 7 | Enter non-numeric characters in the amount field | Input is not accepted | The field did not accept non-numeric input | ✅ Pass |

> **Note:** The expected results for scenarios 4 and 5 are my usability expectations, not documented requirements of the app.

## Suggested improvements

1. Show a validation message for zero and negative amounts.
2. Ask for confirmation before resetting transaction history.

## Evidence

![Transaction history showing a 1,000 credit and a 300 debit](evidence/history.png)

## Project files

- [28 desktop test cases](test-cases/transaction-test-cases.csv)
- [Test plan](docs/test-plan.md)
- [Suspected issues](bugs/suspected-issues.md)

## Earlier assistant-run review

These were produced by an AI assistant, separately from the results above.

- [Retest results and screenshots](docs/retest.md)
- [Earlier results](runs/earlier/results.csv)

---

*Test cases and documentation prepared with AI assistance. All accounts and amounts are simulated.*

Manual testing of deposits, withdrawals, transaction history and reset on the public XYZ Bank practice app.

Tester: Bhoomika K

Environment
Browser: Chrome
OS: Windows
Date: 10 December 2026
Test user: Harry Potter (demo accounts)
Scope
Deposit and withdrawal balance updates
Withdrawal above the available balance
Transaction history
Zero and negative amounts
Reset
Results
Check	Expected	Observed	Status
Deposit 1,000, then withdraw 300 (account 1006, starting at 0)	Balance is 700	Balance was 700	Pass
Withdraw 701 with a balance of 700	Rejected, balance unchanged	Error message shown, balance stayed 700	Pass
View history, then reopen it	Successful transactions remain listed, rejected ones are absent	1,000 credit and 300 debit listed, no 701 entry, entries remained after reopening	Pass
Deposit or withdraw 0 or -1	Rejected with a validation message	Balance unchanged, no message	Fail
Reset transaction history	Asks for confirmation first	No confirmation, balance went to zero	Fail
Withdraw exactly 700	Balance is 0, debit appears in history		Not run

The expected results for validation messages and reset confirmation are my usability expectations, not documented requirements of the app.

Suggested improvements
Show a validation message for zero and negative amounts.
Ask for confirmation before resetting transaction history.
Note

All accounts and amounts are simulated.

[Retest results and screenshots](docs/retest.md) · [28 desktop test cases](test-cases/transaction-test-cases.csv) · [Test plan](docs/test-plan.md) · [Earlier results](runs/earlier/results.csv)

The results above come from an assistant-run review of the public practice app. The desktop sheet is available for an independent run. All accounts and amounts are simulated.

![History after reopening, showing one credit and two debits](evidence/retest/BT-04b-reopen.jpg)
