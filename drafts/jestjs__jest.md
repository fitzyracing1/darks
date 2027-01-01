<!-- dark-draft: jestjs/jest -->
<!-- draft-state: ready -->
# Upstream issue draft: jestjs/jest

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/jestjs/jest/issues/new
- **Stars:** 45463 · **Generated:** 2027-01-01T00:52:52.184Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("Node CI", "Publish Any Commit")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### Node CI (`.github/workflows/nodejs.yml`)

- Latest run on `main`: https://github.com/jestjs/jest/actions/runs/53063291516 — dark (conclusion: `cancelled`), 2027-01-01 00:36 UTC
- Dark since: 2027-01-01 00:36 UTC (first run of the current streak)
- Job / step: `prepare-yarn-cache-ubuntu / Prepare yarn cache for ubuntu-latest`
- Likely cause: The run was canceled by @SimenB.

### Publish Any Commit (`.github/workflows/pkg-pr-new.yml`)

- Latest run on `main`: https://github.com/jestjs/jest/actions/runs/53064013820 — dark (conclusion: `failure`), 2027-01-01 00:43 UTC
- Dark since: 2027-01-01 00:36 UTC (first run of the current streak)
- Job / step: `publish` → `Build`
- Likely cause: Property 'status' does not exist on type 'Module | InitialModule'. (packages/jest-runtime/src/internals/EsmLoader.ts:794)

<details><summary>End of the job log</summary>

```
➤ YN0007: │ @parcel/watcher@npm:2.6.0 must be built because it never has been before or the last one failed
➤ YN0007: │ esbuild@npm:0.28.2 must be built because it never has been before or the last one failed
➤ YN0000: └ Completed in 7s 246ms
➤ YN0000: · Done with warnings in 8s 19ms
 Bundling packages
 DONE
 Building TypeScript definition files
##[error]packages/jest-runtime/src/internals/EsmLoader.ts(794,16): error TS2339: Property 'status' does not exist on type 'Module | InitialModule'.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining jest!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
