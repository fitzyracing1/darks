<!-- dark-draft: EL4CTEO/fast-anything -->
<!-- draft-state: ready -->
# Upstream issue draft: EL4CTEO/fast-anything

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/EL4CTEO/fast-anything/issues/new
- **Stars:** 8789 · **Generated:** 2027-01-01T12:38:51.375Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Suggested title

<!-- BEGIN TITLE -->
CI: "ci" workflow getting cancelled on main since 2026-12-30
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **ci** workflow (`.github/workflows/ci.yml`) on `main` has been getting cancelled since 2026-12-30. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/EL4CTEO/fast-anything/actions/runs/52986319028 — dark (conclusion: `cancelled`), 2026-12-31 14:59 UTC
- Dark since: 2026-12-30 21:03 UTC (first run of the current streak)
- Job / step: `verify (macos-26-intel)` → `Run npm test`
- Likely cause: run cancelled in job "verify (macos-26-intel)"

<details><summary>End of the job log</summary>

```
✔ only the selected workload supplies the internal warmup count (762.898348ms)
✔ Cargo paths win and identical outputs stay untouched, even when only one binary changes (353.3989ms)
✔ failed, incomplete or ambiguous Cargo output leaves both installed binaries intact (755.491137ms)
﹣ a worker exiting during preflight releases the pair without another build (0.494564ms) # SKIP
﹣ a running profiler blocks a changed pair but leaves an unchanged build usable (0.118509ms) # SKIP
✔ Python candidate survives held-out replay, CLI review, drift refusal, application and undo (19027.910475ms)
✔ a wrong result fails on replay, a cosmetic edit cannot clear an extreme gain threshold (40105.074062ms)
##[error]The operation was canceled.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining fast-anything!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
