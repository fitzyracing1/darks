<!-- dark-draft: jestjs/jest -->
<!-- draft-state: ready -->
# Upstream issue draft: jestjs/jest

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/jestjs/jest/issues/new
- **Stars:** 45462 · **Generated:** 2027-01-01T06:43:25.223Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("Node CI", "Publish Any Commit")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### Node CI (`.github/workflows/nodejs.yml`)

- Latest run on `main`: https://github.com/jestjs/jest/actions/runs/53064013797 — dark (conclusion: `failure`), 2027-01-01 00:43 UTC
- Dark since: 2027-01-01 00:36 UTC (first run of the current streak)
- Job / step: `TypeScript Compatibility` → `build`
- Likely cause: Property 'status' does not exist on type 'Module | InitialModule'. (packages/jest-runtime/src/internals/EsmLoader.ts:794)

<details><summary>End of the job log</summary>

```
➤ YN0007: │ @parcel/watcher@npm:2.6.0 must be built because it never has been before or the last one failed
➤ YN0007: │ esbuild@npm:0.28.2 must be built because it never has been before or the last one failed
➤ YN0000: └ Completed in 15s 55ms
➤ YN0000: · Done with warnings in 16s 205ms
 Bundling packages
 DONE
 Building TypeScript definition files
##[error]packages/jest-runtime/src/internals/EsmLoader.ts(794,16): error TS2339: Property 'status' does not exist on type 'Module | InitialModule'.
```

</details>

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
