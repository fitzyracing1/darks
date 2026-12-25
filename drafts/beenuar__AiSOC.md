<!-- dark-draft: beenuar/AiSOC -->
<!-- draft-state: ready -->
# Upstream issue draft: beenuar/AiSOC

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/beenuar/AiSOC/issues/new
- **Stars:** 9542 · **Generated:** 2026-12-25T06:43:14.180Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Suggested title

<!-- BEGIN TITLE -->
CI: 3 workflows dark on main ("Grading integrity", "Publish Images", "CodeQL alert gate")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### Grading integrity (`.github/workflows/grading-integrity.yml`)

- Latest run on `main`: https://github.com/beenuar/AiSOC/actions/runs/51738765379 — dark (conclusion: `failure`), 2026-12-25 06:21 UTC
- Dark since: 2026-12-23 23:01 UTC (first run of the current streak)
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

### Publish Images (`.github/workflows/publish-images.yml`)

- Latest run on `main`: https://github.com/beenuar/AiSOC/actions/runs/51738844830 — dark (conclusion: `cancelled`), 2026-12-25 06:21 UTC
- Dark since: 2026-12-25 06:21 UTC (first run of the current streak)
- Likely cause: run cancelled

### CodeQL alert gate (`.github/workflows/codeql-alert-gate.yml`)

- Latest run on `main`: https://github.com/beenuar/AiSOC/actions/runs/51738790063 — dark (conclusion: `failure`), 2026-12-25 06:21 UTC
- Dark since: 2026-12-25 06:21 UTC (first run of the current streak)
- Job / step: `Zero open CodeQL alerts` → `Gate — main`
- Likely cause: http.client.IncompleteRead: IncompleteRead(678006 bytes read, 24120 more expected)

<details><summary>End of the job log</summary>

```
                         ^^^^^^^^^^^^^^^
  File "/opt/hostedtoolcache/Python/3.11.18/x64/lib/python3.11/http/client.py", line 504, in read
    s = self._safe_read(self.length)
        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/opt/hostedtoolcache/Python/3.11.18/x64/lib/python3.11/http/client.py", line 667, in _safe_read
    raise IncompleteRead(data, amt - len(data))
http.client.IncompleteRead: IncompleteRead(678006 bytes read, 24120 more expected)
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining AiSOC!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
