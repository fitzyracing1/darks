<!-- dark-draft: larpcity/larp -->
<!-- draft-state: ready -->
# Upstream issue draft: larpcity/larp

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/larpcity/larp/issues/new
- **Stars:** 13764 · **Generated:** 2026-12-09T18:39:51.195Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** cancelled by a concurrency group — likely noise

## Suggested title

<!-- BEGIN TITLE -->
CI: "CI" workflow getting cancelled on main since 2026-12-09
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **CI** workflow (`.github/workflows/ci.yml`) on `main` has been getting cancelled since 2026-12-09. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/larpcity/larp/actions/runs/48372576290 — dark (conclusion: `cancelled`), 2026-12-09 18:20 UTC
- Dark since: 2026-12-09 18:14 UTC (first run of the current streak)
- Job / step: `Windows Build & Tests` → `Run shader tests with diagnostics`
- Likely cause: Canceling since a higher priority waiting request for ci-CI-refs/heads/main exists

<details><summary>End of the job log</summary>

```
   Compiling windows-sys v0.61.2
   Compiling larp-shader v0.1.0 (D:\a\larp\larp\crates\larp-shader)
   Compiling windows-interface v0.59.3
   Compiling windows-implement v0.60.2
   Compiling windows-core v0.62.2
   Compiling windows-collections v0.3.2
   Compiling windows-future v0.3.2
##[error]The operation was canceled.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining larp!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
