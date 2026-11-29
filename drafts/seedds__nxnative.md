<!-- dark-draft: seedds/nxnative -->
<!-- draft-state: ready -->
# Upstream issue draft: seedds/nxnative

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/seedds/nxnative/issues/new
- **Stars:** 16957 · **Generated:** 2026-11-29T12:39:53.262Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("lint-c", "tests")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### lint-c (`.github/workflows/lint-c.yml`)

- Latest run on `main`: https://github.com/seedds/nxnative/actions/runs/46258698632 — dark (conclusion: `failure`), 2026-11-29 11:44 UTC
- Dark since: 2026-11-29 10:26 UTC (first run of the current streak)
- Job / step: `clang-tidy (ratchet)` → `clang-tidy against the baseline`
- Likely cause: nil passed to a callee that requires a non-null 1st parameter [clang-analyzer-nullability.NullPassedToNonnull] (1 in this file, the baseline has 0) (dm/gfx/nvn/nvn_mtl.m:8868)

<details><summary>End of the job log</summary>

```
[428/432] dm/host/tests/t_watch_sample.c: 0 findings
[429/432] dm/host/tests/t_web_apple.m: 0 findings
[430/432] dm/host/tests/t_web_stack.c: 0 findings
[431/432] dm/host/thread.c: 1 findings
[432/432] dm/host/web_apple.m: 0 findings
LLVM 23.1.4: 168 findings in 63 files, 99 file/check pairs
dm/gfx/nvn/nvn_mtl.m: clang-analyzer-nullability.NullPassedToNonnull: 1 findings, the baseline has 0
##[error]nil passed to a callee that requires a non-null 1st parameter [clang-analyzer-nullability.NullPassedToNonnull] (1 in this file, the baseline has 0)
```

</details>

### tests (`.github/workflows/tests.yml`)

- Latest run on `main`: https://github.com/seedds/nxnative/actions/runs/46262944681 — dark (conclusion: `cancelled`), 2026-11-29 12:34 UTC
- Dark since: 2026-11-29 11:43 UTC (first run of the current streak)
- Likely cause: run cancelled

If this is already known or expected, feel free to close. Thanks for maintaining nxnative!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
