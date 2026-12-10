# Test plan

## Scope

XYZ Bank is a public practice app, so all funds are simulated. I am testing the **Customer Login** side: deposits, withdrawals, the balance, and the transaction history with its date filter, sorting, paging and Reset.

Out of scope: the Bank Manager side (add customer, open account, delete customer), other browsers, mobile screens, accessibility checks, performance, and anything behind the app such as real settlement or two users acting at once.

## Approach

I design cases with equivalence partitioning (valid, zero, negative, fractional, empty and very large amounts), boundary value analysis (one below, equal to and one above the balance), state transitions (switching account, refreshing, logging out and in) and error guessing. Reset is explored on a disposable account.

There is no product specification. I therefore write down the behaviour I expect as numbered assumptions, and each case points to one.

| ID | Assumption |
|---|---|
| A1 | An accepted transaction posts once and changes the balance by exactly the amount. |
| A2 | A refused transaction leaves the balance unchanged and says why. |
| A3 | A zero or negative amount is refused with a message that it must be positive. |
| A4 | An action that erases account data warns the user first and lets them cancel. |
| A5 | The history lists every posted transaction on first opening, and its date filter and sorting behave as labelled. |
| A7 | Fraction support is unspecified for each demo currency. Check the actual posting and balance if accepted, or feedback and unchanged account state if refused. |
| A6 | Balances and history survive switching account, refreshing and logging in again. |

A3 and A4 are usability expectations I chose myself, not facts from a spec. A case that fails only against A3 or A4 is reported as a failure against an assumed requirement, and the bug report says so.

## Terms

- **Account S1** is a fresh Harry Potter account with balance 0 and empty history. BT-01 to BT-04b run on it in order.
- Customers and accounts in the app, as shown in its login list: Hermoine Granger 1001 to 1003, Harry Potter 1004 to 1006, Ron Weasly 1007 to 1009, Albus Dumbledore 1010 to 1012, Neville Longbottom 1013 to 1015. Each customer has three accounts, in the currencies Dollar, Pound and Rupee. Use the login list to switch customers.
- **Case priority:** P0 balance integrity, P1 important customer workflow, P2 lower-impact behaviour.
- **Bug severity:** how much it harms the user (Low, Medium, High). **Bug priority:** how soon it should be fixed (P1 to P3).
- **Common setup:** open the app, click Customer Login, choose the customer from the list, click Login, then pick the account from the account dropdown. The tab for withdrawing is spelled "Withdrawl" in the app.
- **Verdicts:** Pass, Fail (against an assumption number), Observation (behaviour recorded with no expectation to judge it by), Partial (part of the check could not be completed), Blocked, Not run.

## Desktop procedure

Use the case sheet in sequence. Keep a dated copy of the expected results before the first action. Record the actual account and opening balance, then the result and evidence for each case.

Run BT-01 through BT-04b together. W and D cases can run individually. Use a fresh profile or an unused demo account of the same currency and seed the stated balance. Capture its history before submitting. If setup fails, record Blocked, preserve the evidence, and prepare an independent account for the next case. For UI checks, recreate the listed history when needed: a deposit of 20 followed by a withdrawal of 7 gives two rows and a balance of 13. Confirm all prerequisites before assigning a verdict. For the history controls, restore the two-row view after filtering and before sorting. Test paging before Reset. If extra deposits are needed to reach another page, use the resulting balance when testing Reset.

For history timing, start each trial with a fresh empty account. Alternate opening history at normal working speed and waiting ten seconds. Record the measured wait, both field values and the first and reopened row counts. For diagnostics, inspect Network and local/session storage before and after opening history. Record observable changes and keep causal explanations separate.

Use Partial for a check that still lacks evidence, such as paging without a visible page transition. A completed run includes a verdict for each case and an evidence reference for each reported failure. Record environment details in [the desktop run note](run-note.md).
