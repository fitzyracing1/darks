<!-- dark-draft: ChromeDevTools/chrome-devtools-mcp -->
<!-- draft-state: ready -->
# Upstream issue draft: ChromeDevTools/chrome-devtools-mcp

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/ChromeDevTools/chrome-devtools-mcp/issues/new
- **Stars:** 63123 · **Generated:** 2026-12-10T06:53:06.895Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("Compile and run tests", "Memory leak tests")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### Compile and run tests (`.github/workflows/run-tests.yml`)

- Latest run on `main`: https://github.com/ChromeDevTools/chrome-devtools-mcp/actions/runs/48401574001 — dark (conclusion: `failure`), 2026-12-09 20:46 UTC
- Dark since: 2026-12-09 18:50 UTC (first run of the current streak)
- Job / step: `Tests on ubuntu-latest with node 22` → `Run tests`
- Likely cause: ✔ returns false for remote and invalid endpoints (0.772369ms)

<details><summary>End of the job log</summary>

```
▶ isLocalBrowserEndpoint
  ✔ returns true for loopback endpoints (0.908185ms)
  ✔ returns true for unspecified address endpoints (0.301556ms)
  ✔ returns false for remote and invalid endpoints (0.772369ms)
  ✔ returns true for endpoints on a local network interface address (1.553031ms)
  ✔ returns true for endpoints on the local host name (0.75979ms)
  ✔ treats an endpoint as remote when network interfaces
##[error]Process completed with exit code 1.
```

</details>

### Memory leak tests (`.github/workflows/test-memory-leaks.yml`)

- Latest run on `main`: https://github.com/ChromeDevTools/chrome-devtools-mcp/actions/runs/48401574404 — dark (conclusion: `failure`), 2026-12-09 20:46 UTC
- Dark since: 2026-12-09 20:28 UTC (first run of the current streak)
- Job / step: `Check for memory leaks` → `Run memory leak tests`
- Likely cause: at ProtocolError.fromError (file:///home/runner/work/chrome-devtools-mcp/chrome-devtools-mcp/devtools-frontend/for_agents/node_modules/@modelcontextprotocol/client/dist/src-CeKsbNLO.mjs:3507:10)

<details><summary>End of the job log</summary>

```
    at Socket.emit (node:events:519:28)
    at addChunk (node:internal/streams/readable:561:12)
    at readableAddChunkPushByteMode (node:internal/streams/readable:512:3)
    at Readable.push (node:internal/streams/readable:392:5) {
  code: -32603,
  data: undefined
}
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining chrome-devtools-mcp!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
