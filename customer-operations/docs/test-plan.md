# Test plan

Check whether a manager can maintain the right customer record and whether the customer's balance agrees with posted transactions.

**Scope.** Customer and manager entry, customer creation, duplicates, required fields, name punctuation, account opening, search, deletion, deposits, withdrawals, history and refresh.

**Out of scope.** Real payments, production authentication, security attacks, performance, mobile screens and backend investigation. The two login buttons are role selectors for a public demo.

**Environment.** AI assistant operating the Chrome UI, 11 December 2026. Browser build and OS were not recorded. Fictional data only. [Practice app](https://www.globalsqa.com/angularJs-protractor/BankingProject/#/login).

**Approach.** Test normal operations first, then empty, invalid, fractional and large inputs. Compare one unit above the balance with exactly the balance. Treat all expected outcomes as assumptions because no written requirements were supplied. Decimal and large-amount checks assess posting integrity without assuming a product limit.

**Fixtures and order.** Use a new demo customer for each repeat. Record its generated account number. This run used Demo LedgerCheck, rupee account 1016, opening balance 0. The punctuation and deletion checks used a separate customer with postcode QA77. Create it before attempting the duplicate, and delete it last.

**Ledger walkthrough.** The accepted entries before the refresh were +1000, −701, +1000, −300 and −999. The first attempted 300 around the change of tabs produced no verified debit, so the 701 was accepted against 1000. The AI assistant repeated 300 after verifying the form, this time from 1299. The actual overdraft check used 1000 against 999. The data sheet records the verified sequence. Afterwards, one trillion was credited and debited. Check the history to verify those amounts.

**Completion.** Start when the role screens load and the fixture is identified. Record an actual and executor for each completed check. Keep an unexecuted case open. Each reported issue needs a screenshot and its reproduction context.
