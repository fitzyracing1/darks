<!-- dark-draft: headroomlabs-ai/headroom -->
<!-- draft-state: ready -->
# Upstream issue draft: headroomlabs-ai/headroom

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/headroomlabs-ai/headroom/issues/new
- **Stars:** 82759 · **Generated:** 2026-12-30T00:49:43.865Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Skipped: upstream already tracking

- Docker (`.github/workflows/docker.yml`): [issue #5129](https://github.com/headroomlabs-ai/headroom/issues/5129) "BUG Persistent Docker removal and Antigravity MCP unregistration report success after cleanup errors"

These workflows are left out of the body below.

## Suggested title

<!-- BEGIN TITLE -->
CI: 3 workflows dark on main ("CI", "Init E2E", "Wrap E2E")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### CI (`.github/workflows/ci.yml`)

- Latest run on `main`: https://github.com/headroomlabs-ai/headroom/actions/runs/52647331720 — dark (conclusion: `cancelled`), 2026-12-30 00:37 UTC
- Dark since: 2026-12-29 16:30 UTC (first run of the current streak)
- Likely cause: run cancelled

### Init E2E (`.github/workflows/init-e2e.yml`)

- Latest run on `main`: https://github.com/headroomlabs-ai/headroom/actions/runs/52647332264 — dark (conclusion: `cancelled`), 2026-12-30 00:37 UTC
- Dark since: 2026-12-30 00:33 UTC (first run of the current streak)
- Likely cause: run cancelled

### Wrap E2E (`.github/workflows/wrap-e2e.yml`)

- Latest run on `main`: https://github.com/headroomlabs-ai/headroom/actions/runs/52647331611 — dark (conclusion: `cancelled`), 2026-12-30 00:37 UTC
- Dark since: 2026-12-30 00:33 UTC (first run of the current streak)
- Likely cause: run cancelled

If this is already known or expected, feel free to close. Thanks for maintaining headroom!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
