<!-- dark-draft: firecrawl/firecrawl -->
<!-- draft-state: ready -->
# Upstream issue draft: firecrawl/firecrawl

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/firecrawl/firecrawl/issues/new
- **Stars:** 218388 · **Generated:** 2026-12-09T00:54:53.033Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 3 workflows dark on main ("API Core Unit Tests", "Deploy Images to GHCR", "Warm CI caches")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### API Core Unit Tests (`.github/workflows/test-api-core.yml`)

- Latest run on `main`: https://github.com/firecrawl/firecrawl/actions/runs/48189392465 — dark (conclusion: `failure`), 2026-12-08 23:43 UTC
- Dark since: 2026-12-08 22:25 UTC (first run of the current streak)
- Job / step: `Core unit tests` → `Build native lib`
- Likely cause: Internal Error: Build failed with exit code 101

<details><summary>End of the job log</summary>

```
error: could not compile `firecrawl-core` (lib) due to 2 previous errors
warning: build failed, waiting for other jobs to finish...
Internal Error: Build failed with exit code 101
    at ChildProcess.<anonymous> (file:///home/runner/_work/firecrawl/firecrawl/apps/api/node_modules/.pnpm/@napi-rs+cli@3.7.3_@emnapi+core@1.11.2_@emnapi+runtime@1.5.0_@types+node@24.10.1/node_modules/@napi-rs/cli/dist/…
    at Object.onceWrapper (node:events:634:26)
    at ChildProcess.emit (node:events:531:35)
    at ChildProcess._handle.onexit (node:internal/child_process:293:12)
##[error]Process completed with exit code 1.
```

</details>

### Deploy Images to GHCR (`.github/workflows/deploy-image.yml`)

- Latest run on `main`: https://github.com/firecrawl/firecrawl/actions/runs/48176229120 — dark (conclusion: `failure`), 2026-12-08 22:25 UTC
- Dark since: 2026-12-08 22:25 UTC (first run of the current streak)
- Job / step: `build (linux/amd64, linux-amd64, blacksmith-4vcpu-ubuntu-2404)` → `Build and Push Image`
- Likely cause: buildx failed with: /src/solver/jobs.go:1182

<details><summary>End of the job log</summary>

```
golang.org/x/sync/errgroup.(*Group).Go.func1
	golang.org/x/sync@v0.13.0/errgroup/errgroup.go:79
4592 v0.29.6-blacksmith buildkitd --debug --config=buildkitd.toml --allow-insecure-entitlement security.insecure --allow-insecure-entitlement network.host
github.com/moby/buildkit/solver/llbsolver/ops.(*ExecOp).Exec
	/src/solver/llbsolver/ops/exec.go:519
github.com/moby/buildkit/solver.(*sharedOp).Exec.func2
	/src/solver/jobs.go:1182
##[error]buildx failed with: /src/solver/jobs.go:1182
```

</details>

### Warm CI caches (`.github/workflows/warm-ci-cache.yml`)

- Latest run on `main`: https://github.com/firecrawl/firecrawl/actions/runs/48176229269 — dark (conclusion: `failure`), 2026-12-08 22:25 UTC
- Dark since: 2026-12-08 22:25 UTC (first run of the current streak)
- Job / step: `Warm Server Test Suite caches` → `Build native lib`
- Likely cause: . install: Failed

<details><summary>End of the job log</summary>

```
. install:     at ChildProcess.<anonymous> (file:///home/runner/_work/firecrawl/firecrawl/apps/api/node_modules/.pnpm/@napi-rs+cli@3.7.3_@emnapi+core@1.11.2_@emnapi+runtime@1.5.0_@types+node@24.10.1/node_modules/@napi-r…
. install:     at Object.onceWrapper (node:events:634:26)
. install:     at ChildProcess.emit (node:events:531:35)
. install:     at ChildProcess._handle.onexit (node:internal/child_process:293:12)
. install: [ELIFECYCLE] Command failed with exit code 1.
. install: Failed
[ELIFECYCLE] Command failed with exit code 1.
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining firecrawl!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
