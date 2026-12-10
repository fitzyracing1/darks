<!-- dark-draft: larpcity/larp -->
<!-- draft-state: ready -->
# Upstream issue draft: larpcity/larp

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/larpcity/larp/issues/new
- **Stars:** 15442 · **Generated:** 2026-12-10T18:47:19.002Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value
- **Note for Joshua:** cancelled by a concurrency group — likely noise

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("Radicle P2P Mirror", "CI")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### Radicle P2P Mirror (`.github/workflows/radicle-mirror.yml`)

- Latest run on `main`: https://github.com/larpcity/larp/actions/runs/48617274775 — dark (conclusion: `cancelled`), 2026-12-10 18:31 UTC
- Dark since: 2026-12-10 00:40 UTC (first run of the current streak)
- Likely cause: run cancelled

### CI (`.github/workflows/ci.yml`)

- Latest run on `main`: https://github.com/larpcity/larp/actions/runs/48617275070 — dark (conclusion: `cancelled`), 2026-12-10 18:31 UTC
- Dark since: 2026-12-10 17:44 UTC (first run of the current streak)
- Job / step: `Windows Build & Tests` → `Verify PR`
- Likely cause: Canceling since a higher priority waiting request for ci-CI-refs/heads/main exists

<details><summary>End of the job log</summary>

```
   Doc-tests larp_tracy
running 0 tests
test result: ok. 0 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in 0.00s
   Compiling larp-core v0.1.0 (D:\a\larp\larp\crates\larp-core)
   Compiling larp-shader v0.1.0 (D:\a\larp\larp\crates\larp-shader)
   Compiling larp-pipeline v0.1.0 (D:\a\larp\larp\crates\larp-pipeline)
   Compiling larp-gpu v0.1.0 (D:\a\larp\larp\crates\larp-gpu)
##[error]The operation was canceled.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining larp!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
