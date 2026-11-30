<!-- dark-draft: seedds/nxnative -->
<!-- draft-state: ready -->
# Upstream issue draft: seedds/nxnative

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/seedds/nxnative/issues/new
- **Stars:** 17059 · **Generated:** 2026-11-30T18:42:55.068Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Suggested title

<!-- BEGIN TITLE -->
CI: 3 workflows dark on main ("lint-c", "tests", "lint-python")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### lint-c (`.github/workflows/lint-c.yml`)

- Latest run on `main`: https://github.com/seedds/nxnative/actions/runs/46470562423 — dark (conclusion: `failure`), 2026-11-30 17:11 UTC
- Dark since: 2026-11-29 10:26 UTC (first run of the current streak)
- Job / step: `clang-tidy (ratchet)` → `clang-tidy against the baseline`
- Likely cause: Nullable pointer is passed to a callee that requires a non-null 6th parameter [clang-analyzer-nullability.NullablePassedToNonnull] (15 in this file, the baseline has 14) (dm/gfx/nvn/nvn_mtl.m:22741)

<details><summary>End of the job log</summary>

```
[432/436] dm/host/tests/t_watch_sample.c: 0 findings
[433/436] dm/host/tests/t_web_apple.m: 0 findings
[434/436] dm/host/tests/t_web_stack.c: 0 findings
[435/436] dm/host/thread.c: 1 findings
[436/436] dm/host/web_apple.m: 0 findings
LLVM 23.1.4: 172 findings in 65 files, 100 file/check pairs
dm/gfx/nvn/nvn_mtl.m: clang-analyzer-nullability.NullablePassedToNonnull: 15 findings, the baseline has 14
##[error]Nullable pointer is passed to a callee that requires a non-null 1st parameter [clang-analyzer-nullability.NullablePassedToNonnull] (15 in this file, the baseline has 14)
```

</details>

### tests (`.github/workflows/tests.yml`)

- Latest run on `main`: https://github.com/seedds/nxnative/actions/runs/46467223331 — dark (conclusion: `cancelled`), 2026-11-30 16:54 UTC
- Dark since: 2026-11-29 23:11 UTC (first run of the current streak)
- Likely cause: run cancelled

### lint-python (`.github/workflows/lint-python.yml`)

- Latest run on `main`: https://github.com/seedds/nxnative/actions/runs/46470562386 — dark (conclusion: `failure`), 2026-11-30 17:11 UTC
- Dark since: 2026-11-30 13:41 UTC (first run of the current streak)
- Job / step: `ruff and pyright (ratchet)` → `ruff and pyright against the baseline`
- Likely cause: Argument of type "str | None" cannot be assigned to parameter "args" of type "StrPath" in function "__init__" Type "str | None" is not assignable to type "StrPath" Type "None" is not assignable to type "StrPath" "None" is not assignable to  (scripts/build_ipa_from_nsp.py:1713)

<details><summary>End of the job log</summary>

```
Using cached lz4-4.4.5-cp314-cp314-manylinux2014_x86_64.manylinux_2_17_x86_64.manylinux_2_28_x86_64.whl (1.4 MB)
Using cached capstone-5.0.9-py3-none-manylinux_2_17_x86_64.manylinux2014_x86_64.whl (1.5 MB)
Using cached fonttools-4.67.0-cp314-cp314-manylinux2014_x86_64.manylinux_2_17_x86_64.whl (5.3 MB)
Using cached nodeenv-1.12.0-py3-none-any.whl (39 kB)
Using cached typing_extensions-4.16.0-py3-none-any.whl (45 kB)
Installing collected packages: typing-extensions, ruff, nodeenv, lz4, fonttools, capstone, pyright
Successfully installed capstone-5.0.9 fonttools-4.67.0 lz4-4.4.5 nodeenv-1.12.0 pyright-1.1.414 ruff-0.17.2 typing-extensions-4.16.0
##[error]Argument of type "str | None" cannot be assigned to parameter "args" of type "StrPath" in function "__new__" Type "str | None" is not assignable to type "StrPath" Type "None" is not assignable to type "StrPath"…
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining nxnative!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
