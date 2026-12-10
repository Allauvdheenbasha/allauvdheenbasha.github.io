# Sync check

Edit the line below and push to `main` to trigger a sync. The article should show the new value a few minutes later.

**Last edit:** 2026-12-10, run 6 (installation 191225325 key deleted)

| Run | What was changed | Expected in Document360 |
|---|---|---|
| 1 | First push of this file | New article "sync-check" |
| 2 | Edited the "Last edit" line | Article shows "run 2" |
| 3 | Key deleted in Redis, then pushed | Article shows "run 3"; key back as "00" with TTL -1 |
| 4 | Key confirmed missing (TTL -2), then pushed | Article shows "run 4"; key back as "00" with TTL -1 |
| 5 | Key missing, Redis MONITOR running | Relay GET seen 4 times, finder SET "00" |
| 6 | Key for 191225325 deleted, Redis watched | Relay reads 4 times, finder writes "00", article shows "run 6" |
