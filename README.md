# XYZ Bank transaction testing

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
