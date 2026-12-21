<!-- dark-draft: awslabs/mcp -->
<!-- draft-state: ready -->
# Upstream issue draft: awslabs/mcp

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/awslabs/mcp/issues/new
- **Stars:** 10047 · **Generated:** 2026-12-21T06:50:21.259Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "trivy" workflow failing on main since 2026-12-18
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **trivy** workflow (`.github/workflows/trivy.yml`) on `main` has been failing since 2026-12-18. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/awslabs/mcp/actions/runs/50387687817 — dark (conclusion: `failure`), 2026-12-18 21:02 UTC
- Dark since: 2026-12-18 21:02 UTC (first run of the current streak)
- Job / step: `Build src/memcached-mcp-server` → `Checkout code`
- Likely cause: The process '/usr/bin/git' failed with exit code 128

<details><summary>End of the job log</summary>

```
::group::Determining the checkout info
::endgroup::
::group::Setting up sparse checkout
##[debug]0
##[debug]
::endgroup::
::group::Checking out the ref
##[error]fatal: unable to access 'https://github.com/awslabs/mcp/': Connection timed out after 300022 milliseconds
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining mcp!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
