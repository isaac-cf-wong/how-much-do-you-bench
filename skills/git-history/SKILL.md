---
name: git-history
description: Use when a secret, key, password or large file must be removed from a git repository's history, or history must be rewritten.
---

1. Find every place first: `git log --all -p -S'<secret>' --oneline` and `git grep '<secret>' $(git rev-list --all)`. Check all branches and tags, not only the current one.
2. Remove it from the whole history, not only the latest commit: `git filter-repo --replace-text replacements.txt --force` (line `<secret>==>REDACTED`) or `--invert-paths --path <file>`. Without filter-repo: `git filter-branch --index-filter ... -- --all`.
3. Filter-repo drops the `origin` remote; add it back if the task needs it.
4. Clean what is left: `git reflog expire --expire=now --all && git gc --prune=now --aggressive`. Delete `refs/original` after filter-branch.
5. Verify: `git log --all -p | grep -c '<secret>'` must print 0, and the files at HEAD must still be right (only the secret removed).
6. Keep the secret out of the future: add the file to `.gitignore` and read the value from an environment variable.
