# XYZ Bank | Transaction testing

**Bhoomika K · Manual QA portfolio**

Can a customer trust the balance after a withdrawal fails? This case study follows a deposit through withdrawal, rejection and reconciliation against the transaction history of the [XYZ Bank practice application](https://www.globalsqa.com/angularJs-protractor/BankingProject/#/login). All accounts and funds are simulated.

## Results at a glance

| Execution | Coverage | Outcome |
|---|---|---|
| [11 December transaction walkthrough](runs/2026-12-11.md) | Four balance checks, history reconciliation and date sorting on account 1005 | All four balances matched. The three accepted transactions appeared on first opening. Both sort directions worked. |
| [10 December targeted retest](docs/retest.md) | Ten checks on account 1006 | Four passes and six failures against the stated expectations. The six failures map to three findings. |
| [Earlier execution](runs/earlier/results.csv) | 28 recorded cases | 19 passes, one gesture-only pass, six failures, one observation and one partial result. |

The strongest finding is intermittent. The history opened empty on account 1006 and showed the posted entries on reopening. On 11 December, account 1005 showed the new entries immediately alongside older entries. The accounts had different histories, so the second result does not establish a fix.

## Project materials

- [Test plan](docs/test-plan.md) — scope, risk, assumptions and test techniques.
- [28 reusable test cases](test-cases/transaction-test-cases.csv) — inputs, preconditions and expected results for a fresh run.
- [Issue index](bugs/suspected-issues.md) — severity, priority and supporting evidence.
- [Presentation walkthrough](docs/presentation.md) — a three-minute explanation with a ledger example.

The execution records document assistant-operated browser sessions. The reusable case sheet is blank for a personal rerun.
