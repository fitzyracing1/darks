<!-- dark-draft: anomalyco/opencode -->
<!-- draft-state: ready -->
# Upstream issue draft: anomalyco/opencode

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/anomalyco/opencode/issues/new
- **Stars:** 233214 · **Generated:** 2026-12-15T12:46:19.302Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Suggested title

<!-- BEGIN TITLE -->
CI: 3 workflows dark on dev ("deploy", "check-cli-rs", "check-test")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `dev` have been dark recently. Details below, in case they're useful:

### deploy (`.github/workflows/deploy.yml`)

- Latest run on `dev`: https://github.com/anomalyco/opencode/actions/runs/49540627707 — dark (conclusion: `failure`), 2026-12-15 12:31 UTC
- Dark since: 2026-12-15 06:23 UTC (first run of the current streak)
- Job / step: `data-deploy` → `Cloudflare token`
- Likely cause: curl: (22) The requested URL returned error: 429

<details><summary>End of the job log</summary>

```
##[end-action id=__self.__actions_download-artifact;outcome=success;conclusion=success;duration_ms=1859]
##[start-action display=Run bash "${GITHUB_ACTION_PATH//\\//}/../verify-artifacts.sh" "$RUNNER_TEMP/in";id=__self.__run]
verified data-dev (de34496484db1e837847cde3fa56977061c249a9ac9d32b63610117e2673f627)
##[end-action id=__self.__run;outcome=success;conclusion=success;duration_ms=26]
Assuming role with OIDC
Authenticated as assumedRoleId AROAYZO3B27FTPKUCQ7A2:opencode-49540627707
curl: (22) The requested URL returned error: 429
##[error]Process completed with exit code 22.
```

</details>

### check-cli-rs (`.github/workflows/check-cli-rs.yml`)

- Latest run on `dev`: https://github.com/anomalyco/opencode/actions/runs/49539580388 — dark (conclusion: `cancelled`), 2026-12-15 12:26 UTC
- Dark since: 2026-12-15 12:26 UTC (first run of the current streak)
- Likely cause: run cancelled

### check-test (`.github/workflows/check-test.yml`)

- Latest run on `dev`: https://github.com/anomalyco/opencode/actions/runs/49540627511 — dark (conclusion: `failure`), 2026-12-15 12:31 UTC
- Dark since: 2026-12-15 12:31 UTC (first run of the current streak)
- Job / step: `unit (windows)` → `Run unit tests`
- Likely cause: @opencode/core#test: command (C:\runner\_work\opencode\opencode\packages\core) C:\Users\runneradmin\.bun\bin\bun.exe run test exited (3)

<details><summary>End of the job log</summary>

```
  path: "C:\\Users\\runneradmin\\AppData\\Local\\Temp\\oc-s1-Xgeev2\\CLAUDE.md",
  type: "file",
  ignores: 0,
}
[12:33:43.897] INFO (#74070): watcher subscribe {
  path: "C:\\Users\\runneradmin\\AppData\\Local\\Temp\\oc-s1-Xgeev2\\tmp\\opencode-core-test-tZSI0v\\config\\skill",
  type: "file",
##[error]@opencode/core#test: command (C:\runner\_work\opencode\opencode\packages\core) C:\Users\runneradmin\.bun\bin\bun.exe run test exited (3)
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining opencode!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
