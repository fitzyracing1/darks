<!-- dark-draft: activepieces/activepieces -->
<!-- draft-state: ready -->
# Upstream issue draft: activepieces/activepieces

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/activepieces/activepieces/issues/new
- **Stars:** 26349 · **Generated:** 2026-12-28T12:40:59.302Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("DAST (ZAP) — Staging", "Release Self-Hosted")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### DAST (ZAP) — Staging (`.github/workflows/dast.yml`)

- Latest run on `main`: https://github.com/activepieces/activepieces/actions/runs/52214543635 — dark (conclusion: `failure`), 2026-12-28 03:08 UTC
- Dark since: 2026-12-01 03:11 UTC (first run of the current streak)
- Job / step: `zap-dast` → `Acquire staging JWT`
- Likely cause: Sign-in to staging failed (no token returned).

<details><summary>End of the job log</summary>

```
Updating files:  98% (38680/39469)
Updating files:  99% (39075/39469)
Updating files: 100% (39469/39469)
Updating files: 100% (39469/39469), done.
Switched to a new branch 'main'
branch 'main' set up to track 'origin/main'.
3110ad21309bc4293b60fc7c438f7fd378cfd524
##[error]Sign-in to staging failed (no token returned).
```

</details>

### Release Self-Hosted (`.github/workflows/release-self-hosted.yml`)

- Latest run on `main`: https://github.com/activepieces/activepieces/actions/runs/50987560576 — dark (conclusion: `failure`), 2026-12-22 06:09 UTC
- Dark since: 2026-12-22 06:09 UTC (first run of the current streak)
- Job / step: `cut` → `Fail if the tag already exists`
- Likely cause: 0.95.0 is already released. A Cloud image carries the version of main when staging built it: merge the open sync PR that bumps main, or name a newer image.

<details><summary>End of the job log</summary>

```
 * [new ref]         c2a3d38e941483bbf8c26681023165d977f9ca06 -> origin/main
Switched to a new branch 'main'
branch 'main' set up to track 'origin/main'.
c2a3d38e941483bbf8c26681023165d977f9ca06
Prepare all required actions
##[start-action display=Run TAG_RE='[0-9%5D+\.[0-9%5D+\.[0-9%5D+\.[a-f0-9%5D{40}\.(beta|pick)';id=history.pick]
##[end-action id=history.pick;outcome=success;conclusion=success;duration_ms=98368]
##[error]0.95.0 is already released. A Cloud image carries the version of main when staging built it: merge the open sync PR that bumps main, or name a newer image.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining activepieces!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
