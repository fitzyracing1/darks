<!-- dark-draft: mcp-use/mcp-use -->
<!-- draft-state: ready -->
# Upstream issue draft: mcp-use/mcp-use

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/mcp-use/mcp-use/issues/new
- **Stars:** 11070 · **Generated:** 2026-12-12T00:59:08.209Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("Sync inspector subfolder to mcp-use/inspector", "Documentation")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### Sync inspector subfolder to mcp-use/inspector (`.github/workflows/sync-inspector.yml`)

- Latest run on `main`: https://github.com/mcp-use/mcp-use/actions/runs/48877398344 — dark (conclusion: `failure`), 2026-12-11 21:16 UTC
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

### Documentation (`.github/workflows/docs.yml`)

- Latest run on `main`: https://github.com/mcp-use/mcp-use/actions/runs/48877398372 — dark (conclusion: `failure`), 2026-12-11 21:16 UTC
- Dark since: 2026-12-11 21:12 UTC (first run of the current streak)
- Job / step: `Generate and validate API documentation` → `Generate TypeScript API documentation`
- Likely cause: TypeError: mini.matchOne is not a function

<details><summary>End of the job log</summary>

```
    at discoverFiles (file:///home/runner/work/mcp-use/mcp-use/libraries/typescript/node_modules/.pnpm/typedoc@0.28.20_typescript@5.9.3/node_modules/typedoc/dist/node-utils.js:308:9)
    at glob (file:///home/runner/work/mcp-use/mcp-use/libraries/typescript/node_modules/.pnpm/typedoc@0.28.20_typescript@5.9.3/node_modules/typedoc/dist/node-utils.js:338:10)
    at file:///home/runner/work/mcp-use/mcp-use/libraries/typescript/node_modules/.pnpm/typedoc@0.28.20_typescript@5.9.3/node_modules/typedoc/dist/node-utils.js:1523:38
    at Array.flatMap (<anonymous>)
    at expandPackages (file:///home/runner/work/mcp-use/mcp-use/libraries/typescript/node_modules/.pnpm/typedoc@0.28.20_typescript@5.9.3/node_modules/typedoc/dist/node-utils.js:1522:21)
    at getPackageDirectories (file:///home/runner/work/mcp-use/mcp-use/libraries/typescript/node_modules/.pnpm/typedoc@0.28.20_typescript@5.9.3/node_modules/typedoc/dist/node-utils.js:1747:10)
[ELIFECYCLE] Command failed with exit code 6.
##[error]Process completed with exit code 6.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining mcp-use!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
