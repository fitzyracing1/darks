<!-- dark-draft: beenuar/AiSOC -->
<!-- draft-state: ready -->
# Upstream issue draft: beenuar/AiSOC

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/beenuar/AiSOC/issues/new
- **Stars:** 9300 · **Generated:** 2026-12-22T00:48:04.744Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("Grading integrity", "Security Audit")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### Grading integrity (`.github/workflows/grading-integrity.yml`)

- Latest run on `main`: https://github.com/beenuar/AiSOC/actions/runs/50923240528 — dark (conclusion: `failure`), 2026-12-21 23:16 UTC
- Dark since: 2026-12-21 15:47 UTC (first run of the current streak)
- Job / step: `No run on main ended cancelled` → `Ask the Actions API what actually ran`
- Likely cause: the cancellation is correct, record it in that gate's EXCEPTIONS with the

<details><summary>End of the job log</summary>

```
Find out why it was cancelled. If a concurrency group did it,
scripts/check_workflow_concurrency.py explains the shape and the fix. If
the cancellation is correct, record it in that gate's EXCEPTIONS with the
reason and what is lost.
Re-run it rather than excusing it, and do so now: the window above is the
whole of what this gate can see, so once the run ages out of it this
report goes green with nothing fixed.
##[error]Process completed with exit code 1.
```

</details>

### Security Audit (`.github/workflows/security-audit.yml`)

- Latest run on `main`: https://github.com/beenuar/AiSOC/actions/runs/50923240870 — dark (conclusion: `failure`), 2026-12-21 23:16 UTC
- Dark since: 2026-12-21 20:33 UTC (first run of the current streak)
- Job / step: `security-audit` → `Enforce staged policy`
- Likely cause: High/critical dependency vulnerabilities found — see annotations above

<details><summary>End of the job log</summary>

```
+ turbo 2.11.13
+ typescript 6.0.3
Done in 8.3s
##[warning]pnpm moderate: GHSA-4x64-245j-54h4 in css-what
##[warning]pnpm moderate: GHSA-2xp8-p559-r942 in css-what
##[warning]pnpm moderate: GHSA-9j36-46c5-8qff in css-what
pnpm: 3 findings (0 high/critical, 3 moderate, 0 low/info), 24 ignored
##[error]python high: CVE-2026-92786 in lightgbm==4.7.0
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining AiSOC!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
