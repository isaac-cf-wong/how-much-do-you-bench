---
name: dbt
description: Use for any task in a dbt project (dbt_project.yml, models/, schema.yml): wrong or duplicated rows, incremental models, data tests.
---

1. Read `dbt_project.yml`, the model SQL, its `schema.yml` and the source data before editing. Count rows per key in the source and in the model.
2. Duplicates: find the key that should be unique and why it repeats (a reloaded feed, an update to an old row, a join that fans out). Fix the cause in the model, not with a final DISTINCT.
3. Non-SCD2 incremental models: set `unique_key` so a changed row replaces the old one, and keep the `is_incremental()` filter from skipping late or corrected rows.
4. Keep the latest version of a row with `row_number() over (partition by key order by updated_at desc) = 1`.
5. Tests in `schema.yml`: `unique` and `not_null` on keys, `relationships` for foreign keys, `accepted_values` for status columns. A test must fail on the bad data and pass after your fix.
6. Run `dbt build`, then run it again, then `dbt build --full-refresh`. All three must give the same rows.
7. SCD Type 2: preserve each prior version; do not deduplicate to only the latest row or merge versions on the business key alone. Identify the version key and validity columns, close the previous version and insert the changed version using the task's timestamp and boundary semantics. Ensure only the current version is open-ended, validity intervals do not overlap, and repeated builds do not create duplicate history. Test that a source change retains the old values with a closed interval and creates exactly one current version.
