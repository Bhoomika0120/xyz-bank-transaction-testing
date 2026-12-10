# Findings

## BT-F01 — First history view can open empty

**Severity** — Low

**Priority** — P2

**Status** — Open

**Reproducibility** — 2 of 7 first openings, including the untimed illustrated run. Among the six timed trials, 1/3 with no deliberate wait and 0/3 after ten seconds opened empty. This sample does not establish a timing effect.

**Environment** — Hosted Chrome, 1363 × 936. OS and Chrome build were not recorded for this run.

**App URL** — https://www.globalsqa.com/angularJs-protractor/BankingProject/#/login

**Precondition** — Fresh account with 0 and empty history.

**Steps** — Deposit 1000, withdraw 300, attempt 701, withdraw 700. On verified success, issue the Transactions click after 0 or 10 seconds.

**Expected** — Three posted entries on first opening.

**Actual** — Account 1009 showed zero rows on first opening and on one immediate reopen. Account 1005 recovered on reopening. On 1005 both views had identical bounds, 12:19:06.687 to 12:19:10.705. A change in the displayed filter window cannot explain the recovery. Internal filter handling is unverified. Low severity reflects a display discrepancy with no demonstrated loss of posted funds. P2 reflects the intermittent impact in this practice app.

**Attachments** — [Empty](evidence/BT-04b_history_first_view_empty.png) · [Same bounds, three rows](evidence/BT-04b_history_reopened_three_rows.png) · [Seven runs](history-trials.csv)

**Workaround** — Try Back and reopen after a delay. Recovery varies.

## BT-F02 — Withdrawal tab reads “Withdrawl”

**Severity** — Low

**Priority** — P2

**Status** — Open

**Reproducibility** — Visible on both inspected customer dashboards (1005 and 1013).

**Environment** — Hosted Chrome, 1363 × 936. OS and Chrome build were not recorded for this run.

**App URL** — https://www.globalsqa.com/angularJs-protractor/BankingProject/#/login

**Precondition** — Open a funded customer account.

**Steps** — Read the withdrawal tab label.

**Expected** — Withdraw or Withdrawal.

**Actual** — Withdrawl.

**Attachments** — [Screenshot](evidence/BT-01_deposit_1000.png)

**Workaround** — Use the tab labeled Withdrawl.

## BT-F03 — History omits a running balance

**Severity** — Low

**Priority** — P2

**Status** — Open

**Reproducibility** — The history header showed three columns in all seven first-view captures (one illustrated run and six timed trials).

**Environment** — Hosted Chrome, 1363 × 936. OS and Chrome build were not recorded for this run.

**App URL** — https://www.globalsqa.com/angularJs-protractor/BankingProject/#/login

**Precondition** — Account with posted entries.

**Steps** — Open Transactions and read the headers.

**Expected** — Suggested improvement: show balance after each entry.

**Actual** — Only date-time, amount and transaction type appear.

**Attachments** — [Screenshot](evidence/BT-04b_history_reopened_three_rows.png)

**Workaround** — Reconcile from the opening balance, credits and debits.

## BT-F04 — Withdrawal tab pointer overlaps rejection text

**Severity** — Low

**Priority** — P2

**Status** — Open

**Reproducibility** — One inspected rejection screenshot in this run. Other viewport sizes untested.

**Environment** — Hosted Chrome, 1363 × 936. OS and Chrome build were not recorded for this run.

**App URL** — https://www.globalsqa.com/angularJs-protractor/BankingProject/#/login

**Precondition** — 1005 with balance 700.

**Steps** — Open Withdrawl and submit 701. Inspect the sentence below the tab.

**Expected** — The pointer clears the message text.

**Actual** — The pointer crosses the word “amount” in the rejection message.

**Attachments** — [Screenshot](evidence/BT-03_reject_701.png)

**Workaround** — Use the balance and transaction history to verify rejection.


## BT-F05 — Reset beside the date filters clears visible history and sets the displayed balance to zero without confirmation

**Severity** — Medium. Product intent unconfirmed. A reset may be intentional in this practice app. A user trying to clear a date filter can unintentionally reset the displayed transactions and balance. Persistence in backend storage was not tested.

**Priority** — P1

**Status** — Open

**Reproducibility** — 1/1 observed attempt

**Environment** — Hosted Chrome, 1363 × 936. OS and Chrome build were not recorded for this run.

**App URL** — https://www.globalsqa.com/angularJs-protractor/BankingProject/#/login

**Precondition** — Disposable demo account with deposits 1 through 12 and a balance of 78.

**Steps** — Open Transactions. Click Reset once. Inspect history, then click Back.

**Expected** — Explain that Reset will erase transactions and reset the balance. Allow cancellation.

**Actual** — The click cleared the history. The account balance became 0. The placement makes Reset easy to mistake for a filter control.

**Attachments** — [Execution notes](evidence/run-notes.md)

**Workaround** — Change the date fields directly. Use Reset only on disposable test data.

## BT-F06 — Zero and negative amounts give no feedback

**Severity** — Low

**Priority** — P2

**Status** — Open

**Reproducibility** — 4/4 tested combinations, one attempt each

**Environment** — Hosted Chrome, 1363 × 936. OS and Chrome build were not recorded for this run.

**App URL** — https://www.globalsqa.com/angularJs-protractor/BankingProject/#/login

**Precondition** — Funded demo account.

**Steps** — Submit 0, then −1, in Deposit. Repeat in Withdrawl.

**Expected** — Keep the balance and show a positive-amount validation message.

**Actual** — Both forms retained the entered value without a message or a balance change.

**Attachments** — [Execution notes](evidence/run-notes.md)

**Workaround** — Enter a positive whole amount.
