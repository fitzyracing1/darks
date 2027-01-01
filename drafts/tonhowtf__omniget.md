<!-- dark-draft: tonhowtf/omniget -->
<!-- draft-state: ready -->
# Upstream issue draft: tonhowtf/omniget

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/tonhowtf/omniget/issues/new
- **Stars:** 15166 · **Generated:** 2027-01-01T00:52:52.184Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** cancelled by a concurrency group — likely noise

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("Security", "CodeQL")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### Security (`.github/workflows/security.yml`)

- Latest run on `main`: https://github.com/tonhowtf/omniget/actions/runs/52241102953 — dark (conclusion: `failure`), 2026-12-28 06:38 UTC
- Dark since: 2026-12-28 06:38 UTC (first run of the current streak)
- Job / step: `RustSec advisories (src-tauri)` → `Run EmbarkStudios/cargo-deny-action@bb119f768ea239e765aeaef5769558d4f21213aa`
- Likely cause: advisories FAILED

<details><summary>End of the job log</summary>

```
          │   ├── omniget v1.0.5 (*)
          │   ├── tauri v2.13.1 (*)
          │   ├── tauri-runtime v2.13.1 (*)
          │   ├── tauri-runtime-wry v2.14.0 (*)
          │   └── wry v0.58.2
          │       └── tauri-runtime-wry v2.14.0 (*)
          └── wry v0.58.2 (*)
advisories FAILED
```

</details>

### CodeQL (`.github/workflows/codeql.yml`)

- Latest run on `main`: https://github.com/tonhowtf/omniget/actions/runs/53059714705 — dark (conclusion: `cancelled`), 2027-01-01 00:06 UTC
- Dark since: 2027-01-01 00:06 UTC (first run of the current streak)
- Job / step: `Analyze (rust)` → `Run github/codeql-action/analyze@536ab0cf61cdc964bbc218ac93b5274e7c297b2c`
- Likely cause: Canceling since a higher priority waiting request for codeql-refs/heads/main exists

<details><summary>End of the job log</summary>

```
[6/38 eval 2m1s] Evaluation done; writing results to codeql/rust-queries/queries/summary/NumberOfSuccessfullyExtractedFiles.bqrs.
[7/38 eval 3m43s] Evaluation done; writing results to codeql/rust-queries/queries/summary/LinesOfCode.bqrs.
[8/38 eval 3m43s] Evaluation done; writing results to codeql/rust-queries/queries/summary/LinesOfUserCode.bqrs.
[9/38 eval 3m48s] Evaluation done; writing results to codeql/rust-queries/queries/diagnostics/UnresolvedMacroCalls.bqrs.
[10/38 eval 6m45s] Evaluation done; writing results to codeql/rust-queries/queries/diagnostics/AstConsistencyCounts.bqrs.
[11/38 eval 8m59s] Evaluation done; writing results to codeql/rust-queries/queries/diagnostics/CfgConsistencyCounts.bqrs.
[12/38 eval 9m10s] Evaluation done; writing results to codeql/rust-queries/queries/diagnostics/SsaConsistencyCounts.bqrs.
##[error]The operation was canceled.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining omniget!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
