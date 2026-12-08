<!-- dark-draft: anomalyco/opencode -->
<!-- draft-state: ready -->
# Upstream issue draft: anomalyco/opencode

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/anomalyco/opencode/issues/new
- **Stars:** 231828 · **Generated:** 2026-12-08T18:40:28.576Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on dev ("check-test", "deploy-site")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `dev` have been dark recently. Details below, in case they're useful:

### check-test (`.github/workflows/check-test.yml`)

- Latest run on `dev`: https://github.com/anomalyco/opencode/actions/runs/48127836610 — dark (conclusion: `failure`), 2026-12-08 18:14 UTC
- Dark since: 2026-12-08 17:56 UTC (first run of the current streak)
- Job / step: `unit (windows)` → `Run unit tests`
- Likely cause: @opencode/sdk#test: command (C:\runner\_work\opencode\opencode\packages\sdk) C:\Users\runneradmin\.bun\bin\bun.exe run test exited (1)

<details><summary>End of the job log</summary>

```
(pass) who asks > keeps the end of a long host, where its own domain is [0.06ms]
(pass) who asks > marks a frame of another origin as embedded, and names files and pages without a host [0.07ms]
(pass) who asks > names a dialog's real origin: a blob's creator, or an embedded page when the origin is opaque [0.07ms]
(pass) who asks > drops controls that reorder or hide page text, and bounds it [0.13ms]
src\browser\refs.test.ts:
(pass) a long-lived document evicts its oldest refs from both lookups [16.70ms]
(pass) element refs stay unique when the pane's main entry reloads over the same storage [1.10ms]
##[error]@opencode/sdk#test: command (C:\runner\_work\opencode\opencode\packages\sdk) C:\Users\runneradmin\.bun\bin\bun.exe run test exited (1)
```

</details>

### deploy-site (`.github/workflows/deploy-site.yml`)

- Latest run on `dev`: https://github.com/anomalyco/opencode/actions/runs/48130798953 — dark (conclusion: `cancelled`), 2026-12-08 18:29 UTC
- Dark since: 2026-12-08 18:29 UTC (first run of the current streak)
- Likely cause: run cancelled

If this is already known or expected, feel free to close. Thanks for maintaining opencode!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
