<!-- dark-draft: socketio/socket.io -->
<!-- draft-state: ready -->
# Upstream issue draft: socketio/socket.io

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/socketio/socket.io/issues/new
- **Stars:** 63265 · **Generated:** 2026-12-02T01:08:21.090Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "CI (socket.io-client))" workflow failing on main since 2026-12-01
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **CI (socket.io-client))** workflow (`.github/workflows/ci-socket.io-client.yml`) on `main` has been failing since 2026-12-01. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/socketio/socket.io/actions/runs/46667445804 — dark (conclusion: `failure`), 2026-12-01 14:26 UTC
- Dark since: 2026-12-01 14:26 UTC (first run of the current streak)
- Job / step: `test` → `Run browser tests`
- Likely cause: npm error command sh -c npm run format:check && npm run compile && if test "$BROWSERS" = "1" ; then npm run test:browser; else npm run test:node; fi

<details><summary>End of the job log</summary>

```
npm error Lifecycle script `test` failed with error:
npm error code 1
npm error path /home/runner/work/***.io/***.io/packages/***.io-client
npm error workspace ***.io-client@4.8.4
npm error location /home/runner/work/***.io/***.io/packages/***.io-client
npm error command failed
npm error command sh -c npm run format:check && npm run compile && if test "$BROWSERS" = "1" ; then npm run test:browser; else npm run test:node; fi
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining socket.io!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
