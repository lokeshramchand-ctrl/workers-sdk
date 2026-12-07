---
"@cloudflare/workers-utils": patch
"wrangler": patch
---

Fix the startup sweep keeping stale temp directories when their owner's process ID was reused

Wrangler could leave temp directories in `.wrangler/tmp` for as long as an unrelated process kept the process ID of a crashed wrangler session. Those directories are now removed once their owner has stopped running for a week, even if the process ID has been reused. Running wrangler sessions, including ones suspended for less than a week, keep their directories.
