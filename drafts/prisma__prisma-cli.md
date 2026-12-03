<!-- dark-draft: prisma/prisma-cli -->
<!-- draft-state: ready -->
# Upstream issue draft: prisma/prisma-cli

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/prisma/prisma-cli/issues/new
- **Stars:** 26 · **Generated:** 2026-12-03T18:47:38.098Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("Publish to npm", "Test")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### Publish to npm (`.github/workflows/publish.yml`)

- Latest run on `main`: https://github.com/prisma/prisma-cli/actions/runs/47112861370 — dark (conclusion: `failure`), 2026-12-03 13:09 UTC
- Dark since: 2026-11-27 08:09 UTC (first run of the current streak)
- Job / step: `Publish the dev build` → `Check the dev version`
- Likely cause: command (/home/runner/work/prisma-cli/prisma-cli/packages/cli) /home/runner/setup-pnpm/node_modules/.bin/bin/pnpm run conformance exited (1)

<details><summary>End of the job log</summary>

```
  ✔ bumps the minor for `minor`, zeroing the patch — the pre-1.0 breaking bump (0.85601ms)
  ✔ bumps the patch for `patch` — the pre-1.0 compatible bump (0.117457ms)
  ✔ accepts an explicit version that moves forward (0.140051ms)
  ✔ refuses an explicit version that goes backward or nowhere — npm versions are immutable (0.424249ms)
  ✔ refuses anything that is not patch, minor, or an exact X.Y.Z (0.226441ms)
  ✔ refuses a current version that is not an exact X.Y.Z — the engine's line has no pre-releases (0.194544ms)
✔ computeNextEngineVersion (2.984188ms)
##[error]The check could not run: Error: boom
```

</details>

### Test (`.github/workflows/test.yml`)

- Latest run on `main`: https://github.com/prisma/prisma-cli/actions/runs/47112861567 — dark (conclusion: `failure`), 2026-12-03 13:09 UTC
- Dark since: 2026-12-03 13:09 UTC (first run of the current streak)
- Job / step: `test (windows-latest)` → `Run CLI tests`
- Likely cause: AssertionError: expected 2 to be less than or equal to 1 (packages/cli/tests/credential-manager.test.ts:394)

<details><summary>End of the job log</summary>

```
    395|     const state = await readCredentialState(stateFilePath);
    396|     expect(
⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯[1/1]⎯
 Test Files  1 failed | 75 passed | 1 skipped (77)
      Tests  1 failed | 1509 passed | 12 skipped (1522)
   Start at  13:11:12
   Duration  34.81s (transform 3.16s, setup 0ms, import 45.72s, tests 44.14s, environment 6ms)
##[error]AssertionError: expected 2 to be less than or equal to 1
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining prisma-cli!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
