# Sync check

Edit the line below and push to `main` to trigger a sync. The article should show the new value a few minutes later.

**Last edit:** 2026-12-10, run 3 (region key deleted first)

| Run | What was changed | Expected in Document360 |
|---|---|---|
| 1 | First push of this file | New article "sync-check" |
| 2 | Edited the "Last edit" line | Article shows "run 2" |
| 3 | Key deleted in Redis, then pushed | Article shows "run 3"; key back as "00" with TTL -1 |
