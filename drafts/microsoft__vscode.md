<!-- dark-draft: microsoft/vscode -->
<!-- draft-state: ready -->
# Upstream issue draft: microsoft/vscode

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/microsoft/vscode/issues/new
- **Stars:** 194574 · **Generated:** 2026-12-19T18:34:09.980Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "CSS Cascade-Order Scan" workflow failing on main since 2026-12-19
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **CSS Cascade-Order Scan** workflow (`.github/workflows/css-order-scan.yml`) on `main` has been failing since 2026-12-19. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/microsoft/vscode/actions/runs/50448115054 — dark (conclusion: `failure`), 2026-12-19 05:18 UTC
- Dark since: 2026-12-19 05:18 UTC (first run of the current streak)
- Job / step: `Scan CSS cascade-order dependencies` → `Run CSS order scan`
- Likely cause: at wrappedFn (node:internal/errors:540:14)

<details><summary>End of the job log</summary>

```
Error: Command failed: /opt/hostedtoolcache/node/24.23.0/x64/bin/node /home/runner/work/vscode/vscode/node_modules/@vscode/component-explorer-cli/dist/index.js render -p /home/runner/work/vscode/vscode/test/componentFix…
    at genericNodeError (node:internal/errors:986:15)
    at wrappedFn (node:internal/errors:540:14)
    at ChildProcess.exithandler (node:child_process:422:12)
    at ChildProcess.emit (node:events:514:28)
    at maybeClose (node:internal/child_process:1172:16)
    at ChildProcess._handle.onexit (node:internal/child_process:335:5)
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining vscode!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
