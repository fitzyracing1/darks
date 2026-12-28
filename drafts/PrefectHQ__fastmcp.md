<!-- dark-draft: PrefectHQ/fastmcp -->
<!-- draft-state: ready -->
# Upstream issue draft: PrefectHQ/fastmcp

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/PrefectHQ/fastmcp/issues/new
- **Stars:** 29160 · **Generated:** 2026-12-28T18:38:22.469Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Conformance pin check" workflow failing on main since 2026-12-28
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Conformance pin check** workflow (`.github/workflows/check-conformance-pin.yml`) on `main` has been failing since 2026-12-28. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/PrefectHQ/fastmcp/actions/runs/52214669895 — dark (conclusion: `failure`), 2026-12-28 03:09 UTC
- Dark since: 2026-12-28 03:09 UTC (first run of the current streak)
- Job / step: `Check conformance pin` → `Compare pin with newest published version`
- Likely cause: @modelcontextprotocol/conformance 0.2.0 is published; tests/conformance pins 0.2.0-alpha.12. Bump CONFORMANCE_VERSION (or unpin if 0.2.0 is stable).

<details><summary>End of the job log</summary>

```
/home/runner/work/_temp/git-credentials-bde81c44-4fb0-4c17-8f28-b92c57835c20.config
/home/runner/work/_temp/git-credentials-bde81c44-4fb0-4c17-8f28-b92c57835c20.config
/github/runner_temp/git-credentials-bde81c44-4fb0-4c17-8f28-b92c57835c20.config
/github/runner_temp/git-credentials-bde81c44-4fb0-4c17-8f28-b92c57835c20.config
Removing credentials config '/home/runner/work/_temp/git-credentials-bde81c44-4fb0-4c17-8f28-b92c57835c20.config'
Pinned: 0.2.0-alpha.12
Newest: 0.2.0
##[error]@modelcontextprotocol/conformance 0.2.0 is published; tests/conformance pins 0.2.0-alpha.12. Bump CONFORMANCE_VERSION (or unpin if 0.2.0 is stable).
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining fastmcp!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
