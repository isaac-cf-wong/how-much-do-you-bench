---
name: data-engineering
description: Use for SQL, Python, DuckDB, and other data-engineering tasks involving reports, transformations, temporal data, aggregation, or data quality.
---

# Reliable data-task workflow

1. Read the task instructions first. Record the exact input and output paths,
   output schema/order, required grain, and any explicit constraints. Do not
   modify input data, graders, runners, or other protected files.
2. Inspect the existing implementation and the closest relevant documentation.
   Verify table/column names, types, nullability, timestamp conventions, and
   data shape from the source rather than guessing. Keep the change limited to
   the requested implementation.
3. State the invariants before changing logic: which records must be included,
   how often each is counted, how dates or versions are selected, and how
   missing values behave. Check that joins and grouping preserve those
   invariants.
4. Pay particular attention to common data semantics:
   - Group by the complete reporting period (for example, year and month), not
     a partial key such as month number.
   - Use a NULL-safe anti-join such as `NOT EXISTS` when excluding matches;
     `NOT IN` can return no rows if its input contains NULL.
   - For effective-dated values, choose the latest version whose start is not
     after the event. Treat interval boundaries consistently (start inclusive,
     next start exclusive), and do not assume an open-ended end marker is
     reliable when source records can be inconsistent. Ensure each fact row
     still matches exactly one version.
   - Preserve decimal precision when calculating money and apply the required
     rounding at the reporting boundary.
   - For timestamps, establish the source timezone and convert to the relevant
     local timezone before deriving local dates or hours. Use timezone-aware
     conversions that account for daylight-saving changes, not fixed offsets.
5. Implement the smallest fix that satisfies the stated behavior across the
   described inputs. Avoid relying on seeded row counts, fixed dates, current
   fixture contents, or edits to generated data.
6. Run the task's own prescribed check, then compare the actual output with the
   required columns, ordering, row grain, totals, and edge cases. If it fails,
   use the failure details to refine the implementation and rerun the check.
   Report only checks that were actually run.
