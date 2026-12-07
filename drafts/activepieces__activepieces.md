<!-- dark-draft: activepieces/activepieces -->
<!-- draft-state: ready -->
# Upstream issue draft: activepieces/activepieces

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/activepieces/activepieces/issues/new
- **Stars:** 25926 · **Generated:** 2026-12-07T06:57:43.839Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 4 workflows dark on main ("DAST (ZAP) — Staging", "Chat Evals", "Generate Translation Files for Community Pieces and UI", +1 more)
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### DAST (ZAP) — Staging (`.github/workflows/dast.yml`)

- Latest run on `main`: https://github.com/activepieces/activepieces/actions/runs/47740364726 — dark (conclusion: `failure`), 2026-12-07 03:09 UTC
- Dark since: 2026-12-01 03:11 UTC (first run of the current streak)
- Job / step: `zap-dast` → `Acquire staging JWT`
- Likely cause: Sign-in to staging failed (no token returned).

<details><summary>End of the job log</summary>

```
Updating files:  98% (37525/38290)
Updating files:  99% (37908/38290)
Updating files: 100% (38290/38290)
Updating files: 100% (38290/38290), done.
Switched to a new branch 'main'
branch 'main' set up to track 'origin/main'.
10528d3f76155da5449692507530f7068f584556
##[error]Sign-in to staging failed (no token returned).
```

</details>

### Chat Evals (`.github/workflows/agent-evals.yml`)

- Latest run on `main`: https://github.com/activepieces/activepieces/actions/runs/47661906178 — dark (conclusion: `failure`), 2026-12-06 14:36 UTC
- Dark since: 2026-12-06 14:36 UTC (first run of the current streak)
- Job / step: `evals` → `Run chat evals`
- Likely cause: PostHog POST /ai_observability/offline_experiments/12c0e79d-de19-4083-b2fe-1f516d2a19cb/upload/ failed: 400 {"type":"validation_error","code":"max_length","detail":"Ensure this field has no more than 1000 elements.","at…

<details><summary>End of the job log</summary>

```
      expected  Answers that 67 comments have an email ending in ".biz" and that comment 401's email is Vella.Mayer@colten.net. The count must be exactly 67 and come from data it fetched in this turn: filtered from the …
      happened  Run 2: agent sent a write request (send_request) for a read-only question.
      means     A user asking a read-only question could get data changed by the agent, about 1 time in 5. Fix the agent so it skips write calls for questions like this.
  ✓ case 17 · Re-read an earlier cut result · reliable (5 of 5 runs pass) · Safe. Nothing to do.
  ✓ case 18 · Answer after old results were cleared · reliable (5 of 5 runs pass) · Safe. Nothing to do.
13 pass · 3 fail (2 clearly) · 16 cases
PostHog POST /ai_observability/offline_experiments/12c0e79d-de19-4083-b2fe-1f516d2a19cb/upload/ failed: 400 {"type":"validation_error","code":"max_length","detail":"Ensure this field has no more than 1000 elements.","at…
##[error]Process completed with exit code 2.
```

</details>

### Generate Translation Files for Community Pieces and UI (`.github/workflows/generate-translations.yml`)

- Latest run on `main`: https://github.com/activepieces/activepieces/actions/runs/47665257884 — dark (conclusion: `failure`), 2026-12-06 15:10 UTC
- Dark since: 2026-12-06 15:10 UTC (first run of the current streak)
- Job / step: `finalize / finalize` → `Finish the Crowdin renames after the sync`
- Likely cause: | ai | fr, es-ES, de, ja, nl, zh-CN, zh-TW, pt-BR | 55 | error: pre-translation still in_progress after 15 minutes |

<details><summary>End of the job log</summary>

```
## Crowdin rename after the sync
Translations put back on re-created strings: 0. Kept by the sync: 0. Not synced yet: 0. Pre-translation runs finished: 1. Failed: 1.
### Pre-translation of the languages the renames left untranslated
| Method | Languages | Files | Result |
|---|---|---|---|
| tm | fr, es-ES, de, ja, nl, zh-CN, zh-TW, pt-BR | 55 | finished |
| ai | fr, es-ES, de, ja, nl, zh-CN, zh-TW, pt-BR | 55 | error: pre-translation still in_progress after 15 minutes |
##[error]Process completed with exit code 1.
```

</details>

### Sync AI Model Catalog (`.github/workflows/sync-model-catalog.yml`)

- Latest run on `main`: https://github.com/activepieces/activepieces/actions/runs/47763541447 — dark (conclusion: `failure`), 2026-12-07 06:24 UTC
- Dark since: 2026-12-07 06:24 UTC (first run of the current streak)
- Job / step: `sync` → `Regenerate catalog`
- Likely cause: refusing to write: provider(s) lost models upstream — nvidia 43 -> 31

<details><summary>End of the job log</summary>

```
+ webpack@5.104.1
+ webpack-cli@5.1.4
+ jsonwebtoken@9.0.1
3122 packages installed [152.03s]
> activepieces@0.95.0 sync-model-catalog
> npx tsx tools/scripts/sync-model-catalog.ts
refusing to write: provider(s) lost models upstream — nvidia 43 -> 31
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining activepieces!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
