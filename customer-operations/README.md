# XYZ Bank | Customer Operations and Transaction Integrity

A manual QA case study of two connected journeys in the public banking demo. The manager creates a customer and opens an account. The customer posts transactions and checks the statement. All funds are simulated.

## Chrome run · 11 December 2026

| Designed | Passed | Failed | Not run |
|---:|---:|---:|---:|
| 27 | 19 | 5 | 3 |

The AI assistant performed this Chrome run. Bhoomika’s earlier Edge results belong to a separate run. The case sheet explains why each check matters and labels each expected result as an assumption.

**Interview walkthrough.** With 999 rupees available, withdrawing 1,000 produced an error and preserved the balance. Withdrawing exactly 999 succeeded and took the balance to zero. On first opening, the history was empty. After reopening, five entries reconciled to zero. Compare the [refusal](evidence/one-above.jpg), [successful withdrawal](evidence/exact-999.jpg), [first view](evidence/ledger-final.jpg) and [reopened statement](evidence/history-reopened.jpg).

**Other findings.** Zero and negative deposits gave no guidance. On the withdrawal form, an earlier overdraft message remained visible for both invalid inputs. Five failed cases map to three findings.

## Project guide

- [Test plan and fixture sequence](docs/test-plan.md)
- [Manual test cases](test-cases/cases.csv)
- [Executor and screenshot index](docs/execution.md)
- [Bug reports](bugs/findings.md)
- [Original Chrome screenshots](evidence/)
