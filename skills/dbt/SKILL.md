---
name: dbt
description: Use for any task in a dbt project (dbt_project.yml, models/, schema.yml): wrong or duplicated rows, incremental models, data tests.
---

1. Read `dbt_project.yml`, the model SQL, its `schema.yml` and the source data before editing. Count rows per key in the source and in the model.
2. Duplicates: find the key that should be unique and why it repeats (a reloaded feed, an update to an old row, a join that fans out). Fix the cause in the model, not with a final DISTINCT.
3. Non-SCD2 incremental models: set `unique_key` so a changed row replaces the old one, and keep the `is_incremental()` filter from skipping late or corrected rows.
4. Keep the latest version of a row with `row_number() over (partition by key order by updated_at desc) = 1`.
5. Data tests for schema and prose rules (use only installed dbt — no extra packages):
   - Read every model and column `description:` in `schema.yml` and `sources.yml`, plus any docs/READMEs; turn every stated invariant into a test.
   - Use built-in generic tests in `schema.yml` for single-column and FK rules: `unique`, `not_null`, `relationships`, `accepted_values` (list ALL values allowed by the prose, even if some do not appear in today's sample data).
   - Use singular SQL tests in `tests/<rule_name>.sql` (a `SELECT` returning failing rows; 0 rows = pass) for every rule built-ins cannot express: numeric bounds (check inclusive vs strict, e.g. `amount < 0` when 0 is valid), cross-column rules, cross-row/group invariants (e.g. double-entry balance `sum(debit) != sum(credit)` or `abs(sum(amount)) > 0` per entry, totals matching across tables), composite uniqueness (`group by k1, k2 having count(*) > 1`), and date-continuity/completeness (missing calendar days between `min(date)` and `max(date)` via `generate_series` or recursive CTE).
   - Never hardcode today's row counts, specific dates, or sample IDs in tests; tests must pass on any future valid dataset that obeys the rules.
   - Keep existing model SQL outputs unchanged unless the task asks to change them. Run `dbt build` to confirm all tests pass on the valid data (only run a quick negative check in `/tmp` if unsure about a subtle SQL test).
6. Run `dbt build`, then run it again, then `dbt build --full-refresh`. All three must give the same rows.
7. SCD Type 2: preserve each prior version; do not deduplicate to only the latest row or merge versions on the business key alone. Identify the version key and validity columns, close the previous version and insert the changed version using the task's timestamp and boundary semantics. Ensure only the current version is open-ended, validity intervals do not overlap, and repeated builds do not create duplicate history. Test that a source change retains the old values with a closed interval and creates exactly one current version.
