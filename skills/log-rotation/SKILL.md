---
name: log-rotation
description: Implement safe Bash log retention with exact age boundaries, filename-safe iteration, and idempotency.
---

For log-retention or archive-cleanup tasks:

1. Read the script, seed fixture, instruction, and verifier before editing.
2. Build an explicit exact policy: only the required direct files, required archive location, and required age boundaries.
3. Use `find -print0` and `while IFS= read -r -d ''` for filenames, including spaces and leading dashes.
4. Use `-mtime "+N"` only for files strictly older than N days; verify whether the task uses older-than or exact-age semantics.
5. Quote every path expansion and use `--` for destructive commands where supported.
6. Create the archive directory as needed and never recurse into subdirectories unless explicitly allowed.
7. Use gzip streams or files in a way that produces valid `.gz` content and avoid replacing a file twice.
8. Delete only the archive extension and age range specified by the policy.
9. Re-seed the fixture, run once, run again, and prove that the second run changes no state.
10. Keep the script POSIX-safe unless Bash features are required, and do not add stray temporary files.
