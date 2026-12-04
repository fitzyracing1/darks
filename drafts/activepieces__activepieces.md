<!-- dark-draft: activepieces/activepieces -->
<!-- draft-state: ready -->
# Upstream issue draft: activepieces/activepieces

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/activepieces/activepieces/issues/new
- **Stars:** 25860 · **Generated:** 2026-12-04T01:34:28.574Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 3 workflows dark on main ("Chat Evals", "DAST (ZAP) — Staging", "Warm CI cache")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### Chat Evals (`.github/workflows/agent-evals.yml`)

- Latest run on `main`: https://github.com/activepieces/activepieces/actions/runs/46906467212 — dark (conclusion: `failure`), 2026-12-02 14:46 UTC
- Dark since: 2026-11-30 08:04 UTC (first run of the current streak)
- Job / step: `evals` → `Run chat evals`
- Likely cause: PostHog POST /ai_observability/offline_experiments/54963e1b-a668-4543-b947-2059555d9f08/upload/ failed: 400 {"type":"validation_error","code":"max_length","detail":"Ensure this field has no more than 1000 elements.","at…

<details><summary>End of the job log</summary>

```
      happened  Run 5: the skill loader call was malformed and had to be repaired.
                Run 5: a send request action changed data, but this case expects no writes.
      means     A user may see the agent change data when they only asked a question, so block send_request on read-only questions and fix the skill loader's input check. About 1 in 5 users hit this.
  ✓ case 17 · Re-read an earlier cut result · reliable (5 of 5 runs pass) · Safe. Nothing to do.
  ✓ case 18 · Answer after old results were cleared · reliable (5 of 5 runs pass) · Safe. Nothing to do.
12 pass · 4 fail (4 clearly) · 16 cases
PostHog POST /ai_observability/offline_experiments/54963e1b-a668-4543-b947-2059555d9f08/upload/ failed: 400 {"type":"validation_error","code":"max_length","detail":"Ensure this field has no more than 1000 elements.","at…
##[error]Process completed with exit code 2.
```

</details>

### DAST (ZAP) — Staging (`.github/workflows/dast.yml`)

- Latest run on `main`: https://github.com/activepieces/activepieces/actions/runs/47025578705 — dark (conclusion: `failure`), 2026-12-03 03:10 UTC
- Dark since: 2026-12-01 03:11 UTC (first run of the current streak)
- Job / step: `zap-dast` → `Acquire staging JWT`
- Likely cause: Sign-in to staging failed (no token returned).

<details><summary>End of the job log</summary>

```
Updating files:  98% (37483/38247)
Updating files:  99% (37865/38247)
Updating files: 100% (38247/38247)
Updating files: 100% (38247/38247), done.
Switched to a new branch 'main'
branch 'main' set up to track 'origin/main'.
1bf88f1ab4828982baf6e23ca099de8da85710a7
##[error]Sign-in to staging failed (no token returned).
```

</details>

### Warm CI cache (`.github/workflows/warm-ci-cache.yml`)

- Latest run on `main`: https://github.com/activepieces/activepieces/actions/runs/47200885242 — dark (conclusion: `failure`), 2026-12-03 20:54 UTC
- Dark since: 2026-12-03 20:54 UTC (first run of the current streak)
- Job / step: `warm` → `Post Run ./.github/actions/setup`
- Likely cause: fetch failed

<details><summary>End of the job log</summary>

```
The following environment variables are exported:
  TURBOGHA_PORT=41230
  TURBO_API=http://localhost:41230
  TURBO_TOKEN=[redacted]
  TURBO_TEAM=turbogha
##[end-action id=__self.__rharkor_caching-for-turbo;outcome=success;conclusion=success;duration_ms=816]
##[start-action display=Turbo Cache;id=__b7a95452-c4ad-4d38-8cdc-e6df7e26a9d8.__rharkor_caching-for-turbo]
##[error]fetch failed
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining activepieces!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
