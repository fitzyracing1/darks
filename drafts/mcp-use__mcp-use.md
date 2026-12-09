<!-- dark-draft: mcp-use/mcp-use -->
<!-- draft-state: ready -->
# Upstream issue draft: mcp-use/mcp-use

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/mcp-use/mcp-use/issues/new
- **Stars:** 11066 · **Generated:** 2026-12-09T12:47:44.899Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Sync inspector subfolder to mcp-use/inspector" workflow failing on main since 2026-12-02
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Sync inspector subfolder to mcp-use/inspector** workflow (`.github/workflows/sync-inspector.yml`) on `main` has been failing since 2026-12-02. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/mcp-use/mcp-use/actions/runs/48178594724 — dark (conclusion: `failure`), 2026-12-08 22:38 UTC
- Dark since: 2026-12-02 15:49 UTC (first run of the current streak)
- Job / step: `sync-inspector` → `Commit and push to mirror repo`
- Likely cause: fatal: Authentication failed for 'https://github.com/mcp-use/inspector.git/'

<details><summary>End of the job log</summary>

```
 create mode 100644 src/server/events-inbox.ts
 create mode 100644 tests/e2e/events.test.ts
 create mode 100644 tests/e2e/fixtures/events-server.ts
 create mode 100644 tests/unit/eventsProtocol.test.ts
 create mode 100644 tests/unit/eventsSubscriptions.test.ts
remote: Invalid username or token. Password authentication is not supported for Git operations.
fatal: Authentication failed for 'https://github.com/mcp-use/inspector.git/'
##[error]Process completed with exit code 128.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining mcp-use!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
