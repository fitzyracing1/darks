<!-- dark-draft: anomalyco/opencode -->
<!-- draft-state: ready -->
# Upstream issue draft: anomalyco/opencode

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/anomalyco/opencode/issues/new
- **Stars:** 233357 · **Generated:** 2026-12-16T00:52:06.672Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on dev ("check-test", "bot-nix-hashes")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `dev` have been dark recently. Details below, in case they're useful:

### check-test (`.github/workflows/check-test.yml`)

- Latest run on `dev`: https://github.com/anomalyco/opencode/actions/runs/49680150989 — dark (conclusion: `failure`), 2026-12-16 00:06 UTC
- Dark since: 2026-12-15 12:31 UTC (first run of the current streak)
- Job / step: `build web` → `Build Rune Web`
- Likely cause: 611 |        throw ("Web bundle size budget exceeded: " + ($budgetFailures - …

<details><summary>End of the job log</summary>

```
Exception: /home/runner/_work/opencode/opencode/packages/desktop/scripts/web.ps1:611
Line |
 611 |        throw ("Web bundle size budget exceeded: " + ($budgetFailures - …
     |        ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
     | Web bundle size budget exceeded: app_bg.wasm raw size 33.60 MiB
     | (35,236,700 B) exceeded WASM_BUDGET_RAW_MB=33.50 MiB; app_bg.wasm.br
     | size 10.03 MiB (10,518,886 B) exceeded WASM_BUDGET_BR_MB=10.00 MiB
##[error]Process completed with exit code 1.
```

</details>

### bot-nix-hashes (`.github/workflows/bot-nix-hashes.yml`)

- Latest run on `dev`: https://github.com/anomalyco/opencode/actions/runs/49636810271 — dark (conclusion: `cancelled`), 2026-12-15 20:13 UTC
- Dark since: 2026-12-15 20:13 UTC (first run of the current streak)
- Job / step: `hash-desktop` → `Compute desktop FOD hashes`
- Likely cause: The job has exceeded the maximum execution time of 15m0s

<details><summary>End of the job log</summary>

```
this derivation will be built:
  /nix/store/rvaa770zsachwd7p1qf67b7j6a22aw0q-zig-aarch64-linux-0.17.0.tar.xz.drv
building '/nix/store/rvaa770zsachwd7p1qf67b7j6a22aw0q-zig-aarch64-linux-0.17.0.tar.xz.drv'...
warning: Git tree '/home/runner/_work/opencode/opencode' is dirty
this derivation will be built:
  /nix/store/6dia7sha9c13hj92k817bmz7kfhyfjs0-zig-aarch64-macos-0.17.0.tar.xz.drv
building '/nix/store/6dia7sha9c13hj92k817bmz7kfhyfjs0-zig-aarch64-macos-0.17.0.tar.xz.drv'...
##[error]The operation was canceled.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining opencode!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
