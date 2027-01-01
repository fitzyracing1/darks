<!-- dark-draft: ReactiveX/rxjs -->
<!-- draft-state: ready -->
# Upstream issue draft: ReactiveX/rxjs

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/ReactiveX/rxjs/issues/new
- **Stars:** 31748 · **Generated:** 2027-01-01T18:36:02.392Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on master ("Extended property fuzzing", "OSV vulnerability policy")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `master` have been dark recently. Details below, in case they're useful:

### Extended property fuzzing (`.github/workflows/fuzz.yml`)

- Latest run on `master`: https://github.com/ReactiveX/rxjs/actions/runs/52695605072 — dark (conclusion: `failure`), 2026-12-30 06:33 UTC
- Dark since: 2026-09-16 06:45 UTC (first run of the current streak)
- Job / step: `Observable and release-policy properties` → `Run extended properties; fast-check reports the reproduction seed on failure`
- Likely cause: Could not find 'scripts/release/authorize-stage.test.mjs, scripts/release/install-pinned-npm.test.mjs, scripts/release/release-policy.test.mjs, scripts/release/release-candidate.test.mjs, scripts/release/stage-release.t…
- A change that makes this workflow lit on a fork: https://github.com/fitzyracing1/rxjs/tree/try%2Ffix-rxjs (lit run: https://github.com/fitzyracing1/rxjs/actions/runs/38199675723) — happy to open a PR if that helps.

<details><summary>End of the job log</summary>

```
 ✓ src/lifecycle.fuzz.spec.ts (1 test) 534ms
     ✓ preserves sharing, ref-count, restart, terminal, abort, and teardown invariants  533ms
 Test Files  1 passed (1)
      Tests  1 passed (1)
   Start at  06:34:12
   Duration  694ms (transform 59ms, setup 0ms, import 78ms, tests 534ms, environment 0ms)
Could not find 'scripts/release/authorize-stage.test.mjs, scripts/release/install-pinned-npm.test.mjs, scripts/release/release-policy.test.mjs, scripts/release/release-candidate.test.mjs, scripts/release/stage-release.t…
##[error]Process completed with exit code 1.
```

</details>

### OSV vulnerability policy (`.github/workflows/osv.yml`)

- Latest run on `master`: https://github.com/ReactiveX/rxjs/actions/runs/52249966524 — dark (conclusion: `failure`), 2026-12-28 07:41 UTC
- Dark since: 2026-12-28 07:41 UTC (first run of the current streak)
- Job / step: `No unreviewed release-reachable vulnerabilities` → `Run full OSV scan with only reviewed docs-tooling exceptions`
- Likely cause: - GHSA-c6wh-w8c3-cv3g

<details><summary>End of the job log</summary>

```
GHSA-96hv-2xvq-fx4p and 1 alias have been filtered out because: workspace=apps/rxjs.dev; owner=benlesh; tracking=docs/security/LEGACY_DOCS_VULNERABILITIES.md; reviewed=2026-12-19; unreachable=apps/rxjs.dev is excluded f…
GHSA-776f-qx25-q3cc and 1 alias have been filtered out because: workspace=apps/rxjs.dev; owner=benlesh; tracking=docs/security/LEGACY_DOCS_VULNERABILITIES.md; reviewed=2026-12-19; unreachable=apps/rxjs.dev is excluded f…
Filtered 440 vulnerabilities from output
osv-scanner.toml has unused ignores:
 - GHSA-9wv6-86v2-598j
 - GHSA-c6wh-w8c3-cv3g
Exit code: 1
##[warning]No files were found with the provided path: .security. No artifacts will be uploaded.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining rxjs!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
