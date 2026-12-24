<!-- dark-draft: NousResearch/hermes-agent -->
<!-- draft-state: ready -->
# Upstream issue draft: NousResearch/hermes-agent

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/NousResearch/hermes-agent/issues/new
- **Stars:** 275817 · **Generated:** 2026-12-24T06:43:42.451Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** cancelled by a concurrency group — likely noise
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("Desktop dependency cache warm", "Docs Search Monitor")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### Desktop dependency cache warm (`.github/workflows/desktop-deps-warm.yml`)

- Latest run on `main`: https://github.com/NousResearch/hermes-agent/actions/runs/51526126207 — dark (conclusion: `cancelled`), 2026-12-24 06:23 UTC
- Dark since: 2026-12-24 06:23 UTC (first run of the current streak)
- Job / step: `warm payload-test win32-arm64` → `Prepare dependencies`
- Likely cause: Canceling since a higher priority waiting request for desktop-deps-warm-refs/heads/main exists

<details><summary>End of the job log</summary>

```
✓ venv (all extras, on the staged interpreter)
✓ enabled-features.json (40 extras recorded)
  uv-cache: copying C:\a\_temp\payload-job\uv → payload...
✓ uv-cache (lock-scoped: pruned 23 stale entries; offline rebuilds resolve from shipped wheels)
✓ msix: dropped uv-cache/archive-v0/HkAJwfwKgThcrd3Q/docx/templates/default-docx-template (holds a package-reserved name, never read at runtime)
✓ msix: dropped venv/Lib/site-packages/docx/templates/default-docx-template (holds a package-reserved name, never read at runtime)
✓ uv-cache: packed 52255 entries into uv-cache.hpkg (ZIP_STORED)
##[error]The operation was canceled.
```

</details>

### Docs Search Monitor (`.github/workflows/docs-search-monitor.yml`)

- Latest run on `main`: https://github.com/NousResearch/hermes-agent/actions/runs/51526482099 — dark (conclusion: `cancelled`), 2026-12-24 06:25 UTC
- Dark since: 2026-12-24 06:25 UTC (first run of the current streak)
- Likely cause: run cancelled

If this is already known or expected, feel free to close. Thanks for maintaining hermes-agent!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
