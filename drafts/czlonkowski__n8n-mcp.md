<!-- dark-draft: czlonkowski/n8n-mcp -->
<!-- draft-state: ready -->
# Upstream issue draft: czlonkowski/n8n-mcp

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/czlonkowski/n8n-mcp/issues/new
- **Stars:** 23374 · **Generated:** 2026-12-12T12:43:06.829Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Automated Release" workflow failing on main since 2026-12-11
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Automated Release** workflow (`.github/workflows/release.yml`) on `main` has been failing since 2026-12-11. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/czlonkowski/n8n-mcp/actions/runs/48860031196 — dark (conclusion: `failure`), 2026-12-11 19:36 UTC
- Dark since: 2026-12-11 19:36 UTC (first run of the current streak)
- Job / step: `Release Provenance / final` → `Final outcome`
- Likely cause: continue-on-error: false

<details><summary>End of the job log</summary>

```
  upload-tag-name: v2.107.0
  provenance-name: n8n-mcp-2.107.0.intoto.jsonl
  compile-generator: false
  private-repository: false
  continue-on-error: false
  draft-release:
Complete job name: Release Provenance / final
##[error]Process completed with exit code 27.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining n8n-mcp!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
