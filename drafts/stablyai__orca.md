<!-- dark-draft: stablyai/orca -->
<!-- draft-state: ready -->
# Upstream issue draft: stablyai/orca

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/stablyai/orca/issues/new
- **Stars:** 213880 · **Generated:** 2026-12-26T06:41:59.733Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("Sweep idle branch caches", "Hourly macOS Dev Build")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### Sweep idle branch caches (`.github/workflows/ci-branch-cache-sweep.yml`)

- Latest run on `main`: https://github.com/stablyai/orca/actions/runs/51909764858 — dark (conclusion: `failure`), 2026-12-26 06:33 UTC
- Dark since: 2026-12-25 06:34 UTC (first run of the current streak)
- Job / step: `sweep` → `Run actions/github-script@v8`
- Likely cause: Actions cache usage 7.98 GB exceeds the 7 GB budget

<details><summary>End of the job log</summary>

```
Deleting closed PR #83603 pnpm-lockfile-verified-Linux-x64-0eed97147c97433cfc91c4d7acb5b23872f6d2043d2b0d2fdb605b9eeb77448d (633 B)
Deleting closed PR #83449 native-modules-Linux-ubuntu-24.04-ARM64-node-nodev24.24.0-pnpm12.18.0-93d95b2a02be046044557d9d966f13c0b9cc0cff6dfff158763022aba9eed752-f51a1d44fa63281a0d1e638287bb301aace7bd6836ca06b567fb1f034b…
Deleting closed PR #83471 pnpm-lockfile-verified-Linux-x64-29f2c904dc6c5dc391c879432bb06e2a8059121887535a838b35648f789c596d (633 B)
Removed 50 closed PR caches (0.00 GB)
##[warning]13 live main caches (0.56 GB) share family unit-transforms
##[warning]17 live main caches (0.27 GB) share family bun-check-v1-Linux-ARM64-4
Cache usage after sweep: 7.98 GB
##[error]Actions cache usage 7.98 GB exceeds the 7 GB budget
```

</details>

### Hourly macOS Dev Build (`.github/workflows/hourly-mac-build.yml`)

- Latest run on `main`: https://github.com/stablyai/orca/actions/runs/51906445389 — dark (conclusion: `failure`), 2026-12-26 06:01 UTC
- Dark since: 2026-12-26 06:01 UTC (first run of the current streak)
- Job / step: `orcad-template / qualify / persistence (macos-15-intel)` → `Complete Intel Mac server checkout`
- Likely cause: fatal: could not fetch de1531091cf5113fb43de111ee3a4a0ee793705d from promisor remote

<details><summary>End of the job log</summary>

```
[WARN] GET https://registry.npmjs.org/monaco-editor/-/monaco-editor-0.55.1.tgz error (Failed to fetch https://registry.npmjs.org/monaco-editor/-/monaco-editor-0.55.1.tgz: error decoding response body: request or respons…
Will retry in 10s. 1 retries left.
Progress: resolved 1126, reused 0, downloaded 691, added 698
Progress: resolved 1126, reused 0, downloaded 704, added 710
Progress: resolved 1126, reused 0, downloaded 802, added 735
Progress: resolved 1126, reused 0, downloaded 893, added 793
fatal: could not fetch de1531091cf5113fb43de111ee3a4a0ee793705d from promisor remote
##[error]Process completed with exit code 128.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining orca!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
