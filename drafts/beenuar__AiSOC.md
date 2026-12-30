<!-- dark-draft: beenuar/AiSOC -->
<!-- draft-state: ready -->
# Upstream issue draft: beenuar/AiSOC

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/beenuar/AiSOC/issues/new
- **Stars:** 9948 · **Generated:** 2026-12-30T18:37:12.663Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 3 workflows dark on main ("Grading integrity", "CodeQL alert gate", "Agent service auth and closure grants (live)")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### Grading integrity (`.github/workflows/grading-integrity.yml`)

- Latest run on `main`: https://github.com/beenuar/AiSOC/actions/runs/52796101577 — dark (conclusion: `failure`), 2026-12-30 16:52 UTC
- Dark since: 2026-12-28 14:43 UTC (first run of the current streak)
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

### CodeQL alert gate (`.github/workflows/codeql-alert-gate.yml`)

- Latest run on `main`: https://github.com/beenuar/AiSOC/actions/runs/52796101537 — dark (conclusion: `failure`), 2026-12-30 16:52 UTC
- Dark since: 2026-12-30 11:06 UTC (first run of the current streak)
- Job / step: `Zero open CodeQL alerts` → `Gate — main`
- Likely cause: [open-alert] #1232 py/log-injection [error] services/api/app/services/audit.py:429

<details><summary>End of the job log</summary>

```
  analysed       go                       2026-12-30T16:54:14+00:00  (0d ago)
  analysed       javascript-typescript    2026-12-30T16:54:33+00:00  (0d ago)
  analysed       python                   2026-12-30T16:59:35+00:00  (0d ago)
open CodeQL alerts   1 (every severity, `note` included)
dismissed        72 — audited accepted risk, not gated here
FAIL — 1 finding(s):
  [open-alert] #1232 py/log-injection [error] services/api/app/services/audit.py:429
##[error]Process completed with exit code 1.
```

</details>

### Agent service auth and closure grants (live) (`.github/workflows/agent-auth-live.yml`)

- Latest run on `main`: https://github.com/beenuar/AiSOC/actions/runs/52796101464 — dark (conclusion: `failure`), 2026-12-30 16:52 UTC
- Dark since: 2026-12-30 16:52 UTC (first run of the current streak)
- Job / step: `A service credential reaches the API and is scoped to one tenant` → `A tenant can opt itself into retro-hunts`
- Likely cause: ========================= 4 failed, 5 passed in 0.83s ==========================

<details><summary>End of the job log</summary>

```
_ TestIsolationAndBounds.test_the_budget_is_not_writable_through_this_surface __
../../tests/isolation/test_retro_hunt_settings_live.py:165: in test_the_budget_is_not_writable_through_this_surface
    await _put(engine, a, enabled=True)
../../tests/isolation/test_retro_hunt_settings_live.py:100: in _put
    return await put_retro_hunt_settings(
E   TypeError: put_retro_hunt_settings() missing 1 required positional argument: 'request'
========================= 4 failed, 5 passed in 0.83s ==========================
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining AiSOC!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
