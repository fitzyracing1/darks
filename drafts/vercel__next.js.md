<!-- dark-draft: vercel/next.js -->
<!-- draft-state: ready -->
# Upstream issue draft: vercel/next.js

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/vercel/next.js/issues/new
- **Stars:** 143830 · **Generated:** 2026-11-29T12:39:53.262Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 4 workflows dark on canary ("build-and-test", "Rspack Next.js production integration tests", "Rspack Next.js development integration tests", +1 more)
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `canary` have been dark recently. Details below, in case they're useful:

### build-and-test (`.github/workflows/build_and_test.yml`)

- Latest run on `canary`: https://github.com/vercel/next.js/actions/runs/46241918247 — dark (conclusion: `failure`), 2026-11-29 08:17 UTC
- Dark since: 2026-11-28 23:17 UTC (first run of the current streak)
- Job / step: `Wait for preview tarball` → `Wait for preview tarball`
- Likely cause: Preview tarball for commit 5b4dd059cf1bcb92c89f504398ae71b40d2269b7 was not published within 30m 0s (last response: not published yet). The tarball is published by the "upload-preview-tarballs" workflow once "build-and-…

<details><summary>End of the job log</summary>

```
Still waiting after 24m 25s (last response: not published yet)
Still waiting after 25m 26s (last response: not published yet)
Still waiting after 26m 27s (last response: not published yet)
Still waiting after 27m 28s (last response: not published yet)
Still waiting after 28m 29s (last response: not published yet)
Still waiting after 29m 30s (last response: not published yet)
Preview tarball for commit 5b4dd059cf1bcb92c89f504398ae71b40d2269b7 was not published within 30m 0s (last response: not published yet). The tarball is published by the "upload-preview-tarballs" workflow once "build-and-…
##[error]Process completed with exit code 1.
```

</details>

### Rspack Next.js production integration tests (`.github/workflows/rspack-nextjs-build-integration-tests.yml`)

- Latest run on `canary`: https://github.com/vercel/next.js/actions/runs/46227405646 — dark (conclusion: `failure`), 2026-11-29 05:02 UTC
- Dark since: 2026-11-29 05:02 UTC (first run of the current streak)
- Job / step: `Rspack integration tests / Next.js integration test (Integration) (5/12) / build` → `Run # legacy integration tests with `node run-tests.js``
- Likely cause: Unable to download artifact(s): Artifact not found for name: next-swc-aarch64-unknown-linux-gnu

<details><summary>End of the job log</summary>

```
/etc/profile.d/apps-bin-path.sh: line 10: XDG_DATA_DIRS: unbound variable
/etc/profile.d/apps-bin-path.sh: line 10: XDG_DATA_DIRS: unbound variable
/etc/profile.d/apps-bin-path.sh: line 10: XDG_DATA_DIRS: unbound variable
Waiting for background step(s) to complete: install-rust
Finished waiting for background step(s).
/etc/profile.d/apps-bin-path.sh: line 10: XDG_DATA_DIRS: unbound variable
Downloading single artifact
##[error]Unable to download artifact(s): Artifact not found for name: next-swc-aarch64-unknown-linux-gnu
```

</details>

### Rspack Next.js development integration tests (`.github/workflows/rspack-nextjs-dev-integration-tests.yml`)

- Latest run on `canary`: https://github.com/vercel/next.js/actions/runs/46227670479 — dark (conclusion: `failure`), 2026-11-29 05:06 UTC
- Dark since: 2026-11-29 05:06 UTC (first run of the current streak)
- Job / step: `Rspack integration tests / Next.js integration test (Integration) (5/16) / build` → `Run # legacy integration tests with `node run-tests.js``
- Likely cause: Unable to download artifact(s): Artifact not found for name: next-swc-aarch64-unknown-linux-gnu

<details><summary>End of the job log</summary>

```
/etc/profile.d/apps-bin-path.sh: line 10: XDG_DATA_DIRS: unbound variable
/etc/profile.d/apps-bin-path.sh: line 10: XDG_DATA_DIRS: unbound variable
/etc/profile.d/apps-bin-path.sh: line 10: XDG_DATA_DIRS: unbound variable
Waiting for background step(s) to complete: install-rust
Finished waiting for background step(s).
/etc/profile.d/apps-bin-path.sh: line 10: XDG_DATA_DIRS: unbound variable
Downloading single artifact
##[error]Unable to download artifact(s): Artifact not found for name: next-swc-aarch64-unknown-linux-gnu
```

</details>

### build-and-deploy (`.github/workflows/build_and_deploy.yml`)

- Latest run on `canary`: https://github.com/vercel/next.js/actions/runs/46241917849 — dark (conclusion: `failure`), 2026-11-29 08:17 UTC
- Dark since: 2026-11-29 08:17 UTC (first run of the current streak)
- Job / step: `stable - aarch64-unknown-linux-gnu - node@20` → `Build Docker builder image`
- Likely cause: ERROR: failed to build: failed to solve: process "/bin/sh -c apt-get update && apt-get install -y --no-install-recommends     curl ca-certificates     clang lld llvm pkg-config wget git xz-utils libssl-dev     crossbuil…

<details><summary>End of the job log</summary>

```
  53 | >>>     curl ca-certificates \
  54 | >>>     clang lld llvm pkg-config wget git xz-utils libssl-dev \
  55 | >>>     crossbuild-essential-amd64 crossbuild-essential-arm64 \
  56 | >>>     && rm -rf /var/lib/apt/lists/*
  57 |
--------------------
ERROR: failed to build: failed to solve: process "/bin/sh -c apt-get update && apt-get install -y --no-install-recommends     curl ca-certificates     clang lld llvm pkg-config wget git xz-utils libssl-dev     crossbuil…
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining next.js!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
