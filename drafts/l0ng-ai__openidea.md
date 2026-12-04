<!-- dark-draft: l0ng-ai/openidea -->
<!-- draft-state: ready -->
# Upstream issue draft: l0ng-ai/openidea

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/l0ng-ai/openidea/issues/new
- **Stars:** 12497 · **Generated:** 2026-12-04T06:48:52.586Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("CI", "Language smoke")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### CI (`.github/workflows/ci.yml`)

- Latest run on `main`: https://github.com/l0ng-ai/openidea/actions/runs/47278448973 — dark (conclusion: `cancelled`), 2026-12-04 06:04 UTC
- Dark since: 2026-12-01 23:27 UTC (first run of the current streak)
- Likely cause: run cancelled

### Language smoke (`.github/workflows/language-smoke.yml`)

- Latest run on `main`: https://github.com/l0ng-ai/openidea/actions/runs/47277889736 — dark (conclusion: `failure`), 2026-12-04 05:59 UTC
- Dark since: 2026-12-03 06:19 UTC (first run of the current streak)
- Job / step: `Language smoke (kotlin)` → `Run ../../smoke-bin/language_smoke --ignored --exact kotlin`
- Likely cause: test result: FAILED. 0 passed; 1 failed; 0 ignored; 0 measured; 8 filtered out; finished in 420.52s

<details><summary>End of the job log</summary>

```
thread 'kotlin' (2780) panicked at crates/ide-host/tests/language_smoke.rs:206:9:
kotlin — go to definition: timed out after 420s; last answer: Err(IdeError { kind: Unavailable, message: "no running language server supports go to definition", data: None })
servers: ["kotlin-lsp (Crashed)", "kotlin-language-server (Missing)", "kmp-lsp (Missing)", "jdtls (Missing)"]
note: run with `RUST_BACKTRACE=1` environment variable to display a backtrace
failures:
    kotlin
test result: FAILED. 0 passed; 1 failed; 0 ignored; 0 measured; 8 filtered out; finished in 420.52s
##[error]Process completed with exit code 101.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining openidea!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
