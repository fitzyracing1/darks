<!-- dark-draft: larpcity/larp -->
<!-- draft-state: ready -->
# Upstream issue draft: larpcity/larp

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/larpcity/larp/issues/new
- **Stars:** 14639 · **Generated:** 2026-12-10T06:53:06.895Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** cancelled by a concurrency group — likely noise

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("CI", "Radicle P2P Mirror")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### CI (`.github/workflows/ci.yml`)

- Latest run on `main`: https://github.com/larpcity/larp/actions/runs/48489237349 — dark (conclusion: `cancelled`), 2026-12-10 06:40 UTC
- Dark since: 2026-12-09 18:14 UTC (first run of the current streak)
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

### Radicle P2P Mirror (`.github/workflows/radicle-mirror.yml`)

- Latest run on `main`: https://github.com/larpcity/larp/actions/runs/48484948357 — dark (conclusion: `failure`), 2026-12-10 06:08 UTC
- Dark since: 2026-12-10 00:40 UTC (first run of the current streak)
- Job / step: `mirror` → `Mirror branches and tags to Radicle`
- Likely cause: rad sync reached no seeds after 4 attempts

<details><summary>End of the job log</summary>

```
✓ Connecting to z6Mkjk1…BC5ZtBG@185.60.46.239:8776…
✓ Connecting to z6MkrLM…ocNYPm7@iris.radicle.network:8776…
✓ Connecting to z6Mkmqo…4ebScxo@rosa.radicle.network:8776…
✓ Connecting to z6MktgS…VZfU81Z@radicle.liw.fi:8776…
✓ Connecting to z6MkwVc…xcBvA22@bravo.seed.edwardh.dev:8776…
✓ Synced with 0 seed(s)
✗ Error: All seeds timed out, use `rad sync -v` to see the list of seeds
##[error]rad sync reached no seeds after 4 attempts
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining larp!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
