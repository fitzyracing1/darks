<!-- dark-draft: anomalyco/opencode -->
<!-- draft-state: ready -->
# Upstream issue draft: anomalyco/opencode

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/anomalyco/opencode/issues/new
- **Stars:** 235955 · **Generated:** 2026-12-24T18:36:16.920Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Suggested title

<!-- BEGIN TITLE -->
CI: 3 workflows dark on dev ("bot-nix-hashes", "check-test", "release")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `dev` have been dark recently. Details below, in case they're useful:

### bot-nix-hashes (`.github/workflows/bot-nix-hashes.yml`)

- Latest run on `dev`: https://github.com/anomalyco/opencode/actions/runs/51453359234 — dark (conclusion: `cancelled`), 2026-12-23 22:28 UTC
- Dark since: 2026-12-23 17:41 UTC (first run of the current streak)
- Job / step: `hash-desktop` → `Compute desktop FOD hashes`
- Likely cause: The job has exceeded the maximum execution time of 15m0s

<details><summary>End of the job log</summary>

```
copying path '/nix/store/avadqw2dc2rp2jwrqaxzs6axpzbv161s-curl-8.23.0' from 'https://cache.nixos.org'...
copying path '/nix/store/j6qp3gawk6imbz7pb9gf8fpp567bwk4m-krb5-1.22.2' from 'https://cache.nixos.org'...
copying path '/nix/store/4q4a27ysx2hzsf2s087whf57jlwr5ki3-curl-8.23.0-bin' from 'https://cache.nixos.org'...
copying path '/nix/store/28vqrjzavcaqnfi4gqmlxf8z9ahsz7fj-libssh2-1.11.1-dev' from 'https://cache.nixos.org'...
copying path '/nix/store/pxkdrmcv58apapi0s5c9nkfff0bnqmp0-krb5-1.22.2-dev' from 'https://cache.nixos.org'...
copying path '/nix/store/h743c71ybic8af95jsd0kvch8k70ia31-curl-8.23.0-dev' from 'https://cache.nixos.org'...
building '/nix/store/7rja6wbs8r6r7ba8yqdsf77cgbqk12aa-zig-x86_64-linux-0.17.0.tar.xz.drv'...
##[error]The operation was canceled.
```

</details>

### check-test (`.github/workflows/check-test.yml`)

- Latest run on `dev`: https://github.com/anomalyco/opencode/actions/runs/51629187143 — dark (conclusion: `failure`), 2026-12-24 16:54 UTC
- Dark since: 2026-12-24 06:12 UTC (first run of the current streak)
- Job / step: `unit (windows)` → `Run unit tests`
- Likely cause: @opencode/core#test: command (C:\runner\_work\opencode\opencode\packages\core) C:\Users\runneradmin\.bun\bin\bun.exe run test exited (1)

<details><summary>End of the job log</summary>

```
  migration: "20260811161259_execution_claim_attempts",
}
[16:57:32.880] INFO (#84416): database migration completed {
  migration: "20260811161259_execution_claim_attempts",
  durationMs: 0,
}
[16:57:32.880] INFO (#84416): database migration started {
##[error]@opencode/core#test: command (C:\runner\_work\opencode\opencode\packages\core) C:\Users\runneradmin\.bun\bin\bun.exe run test exited (1)
```

</details>

### release (`.github/workflows/release.yml`)

- Latest run on `dev`: https://github.com/anomalyco/opencode/actions/runs/51584582927 — dark (conclusion: `failure`), 2026-12-24 12:25 UTC
- Dark since: 2026-12-24 12:25 UTC (first run of the current streak)
- Job / step: `build-web` → `Build Rune Web`
- Likely cause: | cargo build failed (101)

<details><summary>End of the job log</summary>

```
warning: `opencode-desktop` (lib) generated 14 warnings
error: could not compile `opencode-desktop` (lib) due to 2 previous errors; 14 warnings emitted
Exception: /home/runner/_work/opencode/opencode/packages/desktop/scripts/web.ps1:498
Line |
 498 |  … t:webCargoExit) { throw "cargo build failed ($script:webCargoExit)" }
     |                      ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
     | cargo build failed (101)
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining opencode!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
