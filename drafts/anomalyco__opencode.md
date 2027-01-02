<!-- dark-draft: anomalyco/opencode -->
<!-- draft-state: ready -->
# Upstream issue draft: anomalyco/opencode

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/anomalyco/opencode/issues/new
- **Stars:** 238708 · **Generated:** 2027-01-02T00:47:09.018Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 3 workflows dark on dev ("bot-catalog-refresh", "release", "check-cli-rs")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `dev` have been dark recently. Details below, in case they're useful:

### bot-catalog-refresh (`.github/workflows/bot-catalog-refresh.yml`)

- Latest run on `dev`: https://github.com/anomalyco/opencode/actions/runs/53113148791 — dark (conclusion: `failure`), 2027-01-01 08:28 UTC
- Dark since: 2027-01-01 08:28 UTC (first run of the current streak)
- Job / step: `generate` → `Refresh models.dev catalogs`
- Likely cause: at /home/runner/work/opencode/opencode/packages/ai/script/catalog.ts:594:36 (packages/ai/script/catalog.ts:594)

<details><summary>End of the job log</summary>

```
591 |       groups.set(api.name, [...(groups.get(api.name) ?? []), line])
592 |     }
593 |   }
594 |   if (groups.size === 0) throw new Error(`Generated empty catalog for "${provider}" from ${source}`)
                                         ^
error: Generated empty catalog for "elevenlabs" from https://models.dev/experimental/v2.0/api.json
      at /home/runner/work/opencode/opencode/packages/ai/script/catalog.ts:594:36
##[error]
```

</details>

### release (`.github/workflows/release.yml`)

- Latest run on `dev`: https://github.com/anomalyco/opencode/actions/runs/53179890492 — dark (conclusion: `failure`), 2027-01-01 18:22 UTC
- Dark since: 2027-01-01 12:25 UTC (first run of the current streak)
- Job / step: `build-desktop-windows / build (arm64)` → `Build unsigned Windows desktop stage`
- Likely cause: | cargo build --profile release-thin failed

<details><summary>End of the job log</summary>

```
error: could not compile `opencode-p2p` (lib) due to 2 previous errors; 1 warning emitted
warning: build failed, waiting for other jobs to finish...
Exception: C:\runner\_work\opencode\opencode\packages\desktop\apps\desktop\scripts\release.ps1:602
Line |
 602 |  … TCODE -ne 0) { throw "cargo build $($profileArgs -join ' ') failed" }
     |                   ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
     | cargo build --profile release-thin failed
##[error]Process completed with exit code 1.
```

</details>

### check-cli-rs (`.github/workflows/check-cli-rs.yml`)

- Latest run on `dev`: https://github.com/anomalyco/opencode/actions/runs/53220049746 — dark (conclusion: `failure`), 2027-01-02 00:01 UTC
- Dark since: 2027-01-02 00:01 UTC (first run of the current streak)
- Job / step: `check (windows)` → `Run tests`
- Likely cause: error: 1 target failed:

<details><summary>End of the job log</summary>

```
all doctests ran in 0.15s; merged doctests compilation took 0.15s
   Doc-tests opencode_util
running 0 tests
test result: ok. 0 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in 0.00s
error: 1 target failed:
    `-p opencode-tui --test all`
error: script "cargo" exited with code 101
##[error]Process completed with exit code 101.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining opencode!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
