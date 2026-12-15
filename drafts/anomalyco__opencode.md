<!-- dark-draft: anomalyco/opencode -->
<!-- draft-state: ready -->
# Upstream issue draft: anomalyco/opencode

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/anomalyco/opencode/issues/new
- **Stars:** 233148 · **Generated:** 2026-12-15T06:52:27.288Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "deploy" workflow failing on dev since 2026-12-15
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **deploy** workflow (`.github/workflows/deploy.yml`) on `dev` has been failing since 2026-12-15. Here is what I saw, in case it's useful:

- Latest run on `dev`: https://github.com/anomalyco/opencode/actions/runs/49478905209 — dark (conclusion: `failure`), 2026-12-15 06:23 UTC
- Dark since: 2026-12-15 06:23 UTC (first run of the current streak)
- Job / step: `data-deploy` → `Deploy`
- Likely cause: │ [10000] Authentication error [code: 10000]

<details><summary>End of the job log</summary>

```
◆  Deploy complete
├  Deploy
┌ APIError
│ [10000] Authentication error [code: 10000]
│ 401 Unauthorized
└
→ Try running: cf auth login
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining opencode!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
