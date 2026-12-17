---
name: ledger-tests
description: Use for accounting, ledger, reconciliation or rule-test tasks requiring exact and negative test coverage.
---

1. Read the ledger schema, rule documentation and current implementation before editing.
2. Define signs, currencies, tenant/account scope, effective dates and reversal behavior exactly.
3. Separate balances, movements and transfers; do not equate invoice, payment or journal counts with currency totals.
4. Add tests for every rule, including duplicate events, reversals, missing/negative values and boundary dates.
5. Make a bad copy fail the test and restore it before the final run.
6. Run the task checker and one idempotent/full rerun. Confirm totals reconcile to source records.
