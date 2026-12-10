# Transaction retest · 10 December 2026

Hosted Chrome, Harry Potter, demo account 1006 (Rupee). The starting balance and history were both empty. This targeted run checked four balance results, the first history view, four invalid submissions and Reset. The input and Reset checks used the same account with a balance of 78. The desktop suite specifies different setup amounts. The OS and browser build were not recorded.

| Case | Action | Observed | Verdict |
|---|---|---|---|
| BT-01 | Deposit 1,000 | [Success and balance 1,000](../evidence/retest/BT-01.jpg) | Pass |
| BT-02 | Withdraw 300 | [Success and balance 700](../evidence/retest/BT-02.jpg) | Pass |
| BT-03 | Try 701 | [Refused at balance 700](../evidence/retest/BT-03.jpg) | Pass |
| BT-04a | Withdraw exactly 700 | [Success and balance 0](../evidence/retest/BT-04a.jpg) | Pass |
| BT-04b | Open history, then reopen | [Empty first view](../evidence/retest/BT-04b.jpg), [three rows on reopening](../evidence/retest/BT-04b-reopen.jpg) | Fail against A5 |
| W1 / W2 | Submit 0 and −1 separately | [Zero](../evidence/retest/W1.jpg) and [negative](../evidence/retest/W2.jpg) stayed in the form. No explanation. Balance 78. | Both fail against A3 |
| D1 / D2 | Repeat on Deposit | [Zero](../evidence/retest/D1.jpg) and [negative](../evidence/retest/D2.jpg) stayed in the form. No explanation. Balance 78. | Both fail against A3 |
| UI-07 | Click Reset once | [Four rows before](../evidence/retest/reset-before.jpg), [empty table after](../evidence/retest/reset-after.jpg), [closing balance 0](../evidence/retest/reset-closing-balance.jpg). No prompt was observed. | Fail against A4 |

Both history views displayed bounds of 2026-12-10T17:21:30.109 through 2026-12-10T17:21:34.191. The displayed bounds stayed fixed. The cause remains open. This was one untimed follow-up to the [seven earlier openings](../runs/earlier/history-trials.csv).

The final credit of 78 funded the invalid-input and Reset checks. The invalid attempts added no rows. The final two failures concern usability assumptions: a reason for rejecting an amount and a warning before clearing a funded account. Whether Reset is intended to erase demo data remains a product question. The screenshots show the states before and after. The absence of a prompt was observed during the click.

Network and storage were not inspected in this pass. Visual pagination and independent desktop execution remain open.

## Isolated overdraft check · 10 December 2026

In a separate assistant-run Chrome session, demo account 1006 (Rupee) opened at zero with empty history. A single deposit of 700 established the baseline. Two attempts to withdraw 701 were rejected. History was checked directly after each attempt, before any successful transaction. Both times it contained the same single credit of 700 at 7:52:21 PM. The balance remained 700.

| Baseline | Rejection on repeat attempt | History immediately after repeat |
|---|---|---|
| [One credit](../evidence/overdraft/before.jpg) | [Error and balance 700](../evidence/overdraft/repeat-rejected.jpg) | [Same single credit](../evidence/overdraft/repeat-after.jpg) |

The default date bounds matched on both sides. An additional full-day filter check returned an empty view, including the known credit. Reopening restored the credit. The comparison verifies the customer-facing balance and default history. Backend posting remains unverified.
