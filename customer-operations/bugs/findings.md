# Findings from Chrome

**Environment for all findings:** XYZ Bank practice app, Chrome, 11 December 2026. Executed by the AI assistant. The expectations below are assumptions for product review.

## B01 · Deposit gives no guidance for zero or negative amounts

**Severity:** Low. **Cases:** D01, D02. **Steps:** Open Deposit at balance 0. Submit 0, then submit -1. **Expected:** Keep the balance and explain that a positive amount is required. **Actual:** The balance stayed zero. Each amount remained visible without an explanation. Observed for both inputs. [Zero](../evidence/deposit-zero.jpg) and [negative](../evidence/deposit-negative.jpg).

## B02 · An old overdraft warning remains after invalid withdrawals

**Severity:** Low. **Cases:** W01, W02. **Steps:** With balance 999, submit 1000 in Withdraw. On the same form submit 0, then -1. **Expected:** Feedback should describe the current input. **Actual:** Both submissions retained the previous message saying the amount exceeded the balance. Balance stayed 999. [Original refusal](../evidence/one-above.jpg), [zero](../evidence/withdraw-zero.jpg) and [negative](../evidence/withdraw-negative.jpg).

## B03 · History opened empty after the exact-balance debit

**Severity:** Medium. An empty statement makes it hard to verify a successful withdrawal. **Case:** H01. **Steps:** On the test account post the five entries listed in the plan. Open Transactions directly after the final debit. Refresh, select Back, then reopen Transactions. **Expected:** The five posted entries appear on first opening. **Actual:** The first view had zero rows. Refresh still showed zero. Reopening showed five rows and the same date bounds. Observed once in this sequence. Cause and frequency are unknown. [First view](../evidence/ledger-final.jpg), [after refresh](../evidence/refresh.jpg) and [reopened](../evidence/history-reopened.jpg).
