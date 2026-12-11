# XYZ Bank Transaction Testing

Manual testing of deposits, withdrawals, transaction history and reset on the public [XYZ Bank practice app](https://www.globalsqa.com/angularJs-protractor/BankingProject/).

![Manual Testing](https://img.shields.io/badge/Testing-Manual-blue)
![Passed](https://img.shields.io/badge/Passed-5-brightgreen)
![Failed](https://img.shields.io/badge/Failed-2-red)

## Test environment

| Item | Details |
|---|---|
| Tester | Bhoomika K |
| Browser | Google Chrome |
| Operating system | Windows |
| Test date | 10 December 2026 |
| Test user | Harry Potter (demo accounts) |

## Results summary

| ID | Scenario | Expected result | Actual result | Status |
|---|---|---|---|---|
| TC01 | Deposit and withdrawal | Balance is 700 | Balance was 700 | ✅ Pass |
| TC02 | Withdraw above balance | Withdrawal rejected, balance stays 700, no 701 entry | Error message shown, balance stayed 700, no 701 entry | ✅ Pass |
| TC03 | Reopen transaction history | Entries remain listed | Entries remained listed | ✅ Pass |
| TC04 | Zero and negative amounts | Rejected with a validation message, balance unchanged | Balance unchanged, no validation message | ❌ Fail |
| TC05 | Reset transaction history | Confirmation is asked before clearing | No confirmation, balance went to zero | ❌ Fail |
| TC06 | Withdraw exact balance | Balance is 0 and debit appears in history | Balance was 0, debit appeared in history | ✅ Pass |
| TC07 | Non-numeric amount | Input is not accepted | Input was not accepted | ✅ Pass |

## Key findings

1. Zero and negative amounts are ignored without a validation message.
2. Reset clears the history without asking for confirmation.

## Project documents

- [Test plan](docs/test-plan.md)
- [Test cases](test-cases/transaction-test-cases.csv)
- [Test results](runs/test-results.md)
- [Bug reports](bugs/bug-reports.md)
- [Screenshots](evidence/)

## Screenshot

![Transaction history](evidence/04-transaction-history.png)

*All accounts and amounts are simulated.*

[Retest results and screenshots](docs/retest.md) · [28 desktop test cases](test-cases/transaction-test-cases.csv) · [Test plan](docs/test-plan.md) · [Earlier results](runs/earlier/results.csv)

The results above come from an assistant-run review of the public practice app. The desktop sheet is available for an independent run. All accounts and amounts are simulated.

![History after reopening, showing one credit and two debits](evidence/retest/BT-04b-reopen.jpg)
