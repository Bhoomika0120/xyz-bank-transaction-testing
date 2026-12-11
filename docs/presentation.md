# Three-minute project walkthrough

**Opening · 30 seconds.** “My portfolio project examines a customer’s deposit, withdrawal and transaction history. The question behind it is simple. If a withdrawal is refused, can the customer still trust both the available balance and the statement?”

**Demonstrate the boundary · 60 seconds.** Open the [11 December run](../runs/2026-12-11.md). Start at zero, add 1,000 and withdraw 300. With 700 available, explain why 701 and 700 make a useful pair. The first input should leave the balance and ledger untouched. The second should post one debit and take the balance to zero. Point to the three dated entries and reconcile the amounts aloud.

**Show the finding · 60 seconds.** Open the [10 December screenshots](retest.md). Compare the first history view with the reopened view. Both displayed the same date bounds, yet the second contained the three expected rows. Explain the customer impact: a correct balance alongside an empty statement makes it difficult to confirm a payment. On 11 December the rows appeared immediately on a different account with existing history. The trigger remains unresolved.

**Close · 30 seconds.** Distinguish balance integrity from usability. The recorded zero and negative input attempts kept the money safe but gave the customer no guidance. Reset cleared a funded demo account in one click. A confirmation is a proposed requirement to discuss with the product owner. For a follow-up, compare fresh and previously used accounts with measured waits before first opening history.

**If asked about execution:** The portfolio contains recorded assistant-operated runs. Describe the design, evidence and interpretation. Use a dated copy of the case sheet to document any checks you personally repeat.
