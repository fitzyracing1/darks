<!-- dark-draft: prisma/prisma-cli -->
<!-- draft-state: ready -->
# Upstream issue draft: prisma/prisma-cli

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/prisma/prisma-cli/issues/new
- **Stars:** 26 · **Generated:** 2026-12-02T06:59:43.589Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("Publish to npm", "Test")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### Publish to npm (`.github/workflows/publish.yml`)

- Latest run on `main`: https://github.com/prisma/prisma-cli/actions/runs/46820786080 — dark (conclusion: `failure`), 2026-12-02 05:56 UTC
- Dark since: 2026-11-27 08:09 UTC (first run of the current streak)
- Job / step: `Publish packages to npm` → `Check the dev version`
- Likely cause: AssertionError: expected [ 'migration ref policy delete', …(2) ] to deeply equal [] (packages/cli/tests/mount-coverage.test.ts:197)

<details><summary>End of the job log</summary>

```
ℹ dist/payload-B88Qvzxk-CrtTXSOe.js    1.60 kB │ gzip:   0.76 kB
ℹ 3 files, total: 634.72 kB
✔ Build complete in 159ms
@prisma/cli:check:grammar
cache bypass, force executing 9d5a19035bedd279
$ vitest run tests/mount-coverage.test.ts
 RUN  v4.1.8 /home/runner/work/prisma-cli/prisma-cli/packages/cli
##[error]command (/home/runner/work/prisma-cli/prisma-cli/packages/cli) /home/runner/setup-pnpm/node_modules/.bin/bin/pnpm run check:grammar exited (1)
```

</details>

### Test (`.github/workflows/test.yml`)

- Latest run on `main`: https://github.com/prisma/prisma-cli/actions/runs/46820786051 — dark (conclusion: `failure`), 2026-12-02 05:56 UTC
- Dark since: 2026-12-02 05:56 UTC (first run of the current streak)
- Job / step: `test (windows-latest)` → `Enable pnpm`
- Likely cause: [cause]: Error: read ECONNRESET

<details><summary>End of the job log</summary>

```
      at TLSWrap.onStreamRead (node:internal/stream_base_commons:221:20) {
    errno: -4077,
    code: 'ECONNRESET',
    syscall: 'read'
  }
}
Node.js v24.22.3
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining prisma-cli!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
