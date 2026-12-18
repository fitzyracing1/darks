<!-- dark-draft: beenuar/AiSOC -->
<!-- draft-state: ready -->
# Upstream issue draft: beenuar/AiSOC

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/beenuar/AiSOC/issues/new
- **Stars:** 9092 · **Generated:** 2026-12-18T06:41:44.184Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 3 workflows dark on main ("Publish Images", "Grading integrity", "Integration")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### Publish Images (`.github/workflows/publish-images.yml`)

- Latest run on `main`: https://github.com/beenuar/AiSOC/actions/runs/50233964772 — dark (conclusion: `failure`), 2026-12-18 05:40 UTC
- Dark since: 2026-12-16 20:48 UTC (first run of the current streak)
- Likely cause: no cause found in annotations

### Grading integrity (`.github/workflows/grading-integrity.yml`)

- Latest run on `main`: https://github.com/beenuar/AiSOC/actions/runs/50233964420 — dark (conclusion: `failure`), 2026-12-18 05:40 UTC
- Dark since: 2026-12-16 20:48 UTC (first run of the current streak)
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

### Integration (`.github/workflows/integration.yml`)

- Latest run on `main`: https://github.com/beenuar/AiSOC/actions/runs/50233964946 — dark (conclusion: `failure`), 2026-12-18 05:40 UTC
- Dark since: 2026-12-16 20:49 UTC (first run of the current streak)
- Job / step: `Migrations (fresh apply, idempotent re-run, alembic round-trip)` → `BYOK gate rejects the former probe credential mismatch`
- Likely cause: AssertionError: probe credential guard changed; update the negative control

<details><summary>End of the job log</summary>

```
tests/test_sandbox_consent_live.py::test_enabling_uploads_records_who_agreed_to_which_text PASSED [ 33%]
tests/test_sandbox_consent_live.py::test_withdrawing_consent_clears_the_attribution PASSED [ 66%]
tests/test_sandbox_consent_live.py::test_the_provider_list_reflects_the_recorded_consent PASSED [100%]
============================== 3 passed in 1.26s ===============================
Traceback (most recent call last):
  File "<stdin>", line 5, in <module>
AssertionError: probe credential guard changed; update the negative control
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining AiSOC!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
