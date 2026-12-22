<!-- dark-draft: l0ng-ai/openidea -->
<!-- draft-state: ready -->
# Upstream issue draft: l0ng-ai/openidea

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/l0ng-ai/openidea/issues/new
- **Stars:** 16178 · **Generated:** 2026-12-22T00:48:04.744Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("CI", "Nightly")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### CI (`.github/workflows/ci.yml`)

- Latest run on `main`: https://github.com/l0ng-ai/openidea/actions/runs/50884850459 — dark (conclusion: `failure`), 2026-12-21 19:50 UTC
- Dark since: 2026-12-01 23:27 UTC (first run of the current streak)
- Job / step: `Frontend` → `Run pnpm lint`
- Likely cause: src/features/settings/components/settingFocus.ts:20:10: Cannot access refs during render (src/features/settings/components/settingFocus.ts:20)

<details><summary>End of the job log</summary>

```
+ vite 8.3.4
+ vitest 5.0.5
+ yaml 2.9.1
Done in 3.6s using pnpm v11.29.1
$ tsrs --noEmit && tsrs -p tsconfig.node.json --noEmit && tsrs -p perf --noEmit && tsrs -p evals --noEmit && tsrs -p scripts --noEmit && tsrs -p smoke --noEmit && tsrs -p e2e --noEmit
$ oxlint
##[warning]src/ui/useConsoleVirtualizer.ts:8:23: Use of incompatible library
##[error]src/features/settings/components/settingFocus.ts:20:10: Cannot access refs during render
```

</details>

### Nightly (`.github/workflows/nightly.yml`)

- Latest run on `main`: https://github.com/l0ng-ai/openidea/actions/runs/50866356653 — dark (conclusion: `failure`), 2026-12-21 18:11 UTC
- Dark since: 2026-12-21 18:11 UTC (first run of the current streak)
- Job / step: `release / binaries / Build (Linux x64)` → `Compile for signing`
- Likely cause: Error beforeBuildCommand 'pnpm build' failed with exit code 134

<details><summary>End of the job log</summary>

```
 6: 0x147546a  [node]
 7: 0x1478638  [node]
 8: 0x1ce0ff1  [node]
Aborted (core dumped)
[ELIFECYCLE] Command failed with exit code 134.
beforeBuildCommand `pnpm build` failed with exit code 134
       Error beforeBuildCommand `pnpm build` failed with exit code 134
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining openidea!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
