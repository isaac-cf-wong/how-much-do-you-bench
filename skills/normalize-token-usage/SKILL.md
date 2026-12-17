---
name: normalize-token-usage
description: Normalize heterogeneous AI usage exports into the exact internal daily report schema.
---

For a usage-normalization task:

1. Read `docs/`, the target module, the sample exports, and the local tests.
2. Detect the format explicitly from content or file structure; do not depend only on the extension.
3. Map every vendor field according to the local documentation, and use zero for an absent numeric value.
4. Aggregate all records by normalized date rather than retaining vendor rows.
5. Preserve exact internal field names and source labels.
6. Sort output by date.
7. Round or convert costs only when the local conventions require it.
8. Do not mutate input files.
9. Run the task-specific tests and inspect the normalized rows if a test fails.
