<!-- dark-draft: t8y2/dbx -->
<!-- draft-state: ready -->
# Upstream issue draft: t8y2/dbx

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/t8y2/dbx/issues/new
- **Stars:** 31946 · **Generated:** 2026-11-30T18:42:55.068Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("Sync Mirrors", "Deploy Docs")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### Sync Mirrors (`.github/workflows/sync-mirrors.yml`)

- Latest run on `main`: https://github.com/t8y2/dbx/actions/runs/46381698352 — dark (conclusion: `failure`), 2026-11-30 08:26 UTC
- Dark since: 2026-11-30 08:26 UTC (first run of the current streak)
- Job / step: `Sync to Gitee` → `Push to Gitee`
- Likely cause: fatal: unable to access 'https://gitee.com/codetty/dbx.git/': Recv failure: Connection reset by peer

<details><summary>End of the job log</summary>

```
Updating files:  99% (8548/8634)
Updating files: 100% (8634/8634)
Updating files: 100% (8634/8634), done.
Switched to a new branch 'main'
branch 'main' set up to track 'origin/main'.
a9c497363f19bcd77a458d5149248e92f4b5a14a
fatal: unable to access 'https://gitee.com/codetty/dbx.git/': Recv failure: Connection reset by peer
##[error]Process completed with exit code 128.
```

</details>

### Deploy Docs (`.github/workflows/docs.yml`)

- Latest run on `main`: https://github.com/t8y2/dbx/actions/runs/46447409296 — dark (conclusion: `failure`), 2026-11-30 15:11 UTC
- Dark since: 2026-11-30 14:09 UTC (first run of the current streak)
- Job / step: `build` → `Run cd docs && pnpm install --frozen-lockfile && pnpm build`
- Likely cause: Documentation content verification failed:

<details><summary>End of the job log</summary>

```
# cancelled 0
# skipped 0
# todo 0
# duration_ms 63.888858
Documentation content verification failed:
- databaseSupport.ts: missing connection option cnosdb
 ELIFECYCLE  Command failed with exit code 1.
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining dbx!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
