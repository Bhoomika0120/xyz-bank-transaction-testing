# Execution notes · 10 December 2026

These are observations from the saved run. The case sheet records the action, expected result and verdict for each check.

| Demo account | Action | What appeared |
|---|---|---|
| 1013 | Submit 0 or −1 on either amount form | Value stayed in the field. No message appeared. Withdrawal balance stayed at 1,001 and deposit balance at 994. |
| 1013 | Submit a fraction or leave the field empty | Chrome reported the nearest whole amounts for fractions and requested a value for a blank field. |
| 1013 | Enter 0007 | Withdrawal deducted 7. Deposit added 7. |
| 1013 | Deposit 999,999,999,999 into 1,001 | Success message and closing balance 1,000,000,001,000. No upper limit established. |
| 1014 | Double-click Withdraw for 7 against 20 | One debit and a closing balance of 13. |
| 1014 | Switch accounts, refresh, and sign in again | 1015 showed 0. Returning to 1014 showed 13. Its credit of 20 and debit of 7 were present after sign-in. |
| 1014 | Toggle date sort, then move the start time between the two rows | Sort reversed and restored the entries. The narrower window retained only the debit. |
| 1015 | Click Reset beside the date fields | History cleared on the click. Returning to the account showed 0, down from 78. |
| 1015 | Click > with 12 distinct deposits | The accessibility tree listed the same amounts. Visual pagination remains open. |

The Reset and validation observations have no contemporaneous screenshots. The [rejection](BT-03_reject_701.png), [zero balance](BT-04a_balance_zero.png) and [reopened history](BT-04b_history_reopened_three_rows.png) images document the separate withdrawal scenario.
