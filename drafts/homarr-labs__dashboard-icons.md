<!-- dark-draft: homarr-labs/dashboard-icons -->
<!-- draft-state: ready -->
# Upstream issue draft: homarr-labs/dashboard-icons

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/homarr-labs/dashboard-icons/issues/new
- **Stars:** 9202 · **Generated:** 2026-12-02T18:51:00.767Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Main CI" workflow failing on main since 2026-12-01
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Main CI** workflow (`.github/workflows/docker.yml`) on `main` has been failing since 2026-12-01. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/homarr-labs/dashboard-icons/actions/runs/46729911897 — dark (conclusion: `failure`), 2026-12-01 19:45 UTC
- Dark since: 2026-12-01 19:45 UTC (first run of the current streak)
- Job / step: `build-and-push` → `Verify the public frontend release`
- Likely cause: Frontend rollout completed, but the new release could not be verified through both public hostnames. Check public routing and caching.

<details><summary>End of the job log</summary>

```
Attempt 7/12: dashboardicons.com /.well-known/dashboard-icons-build/527ed65bfe15b7a7f762c55740714dd14e0625c1-46729911897-1.txt (Cloudflare DYNAMIC): HTTP 404 | dashboardicons.com /icons (Cloudflare DYNAMIC): served rele…
Attempt 8/12: dashboardicons.com /.well-known/dashboard-icons-build/527ed65bfe15b7a7f762c55740714dd14e0625c1-46729911897-1.txt (Cloudflare DYNAMIC): HTTP 404 | dashboardicons.com /icons (Cloudflare DYNAMIC): served rele…
Attempt 9/12: dashboardicons.com /.well-known/dashboard-icons-build/527ed65bfe15b7a7f762c55740714dd14e0625c1-46729911897-1.txt (Cloudflare DYNAMIC): HTTP 404 | dashboardicons.com /icons (Cloudflare DYNAMIC): served rele…
Attempt 10/12: dashboardicons.com /.well-known/dashboard-icons-build/527ed65bfe15b7a7f762c55740714dd14e0625c1-46729911897-1.txt (Cloudflare DYNAMIC): HTTP 404 | dashboardicons.com /icons (Cloudflare DYNAMIC): served rel…
Attempt 11/12: dashboardicons.com /.well-known/dashboard-icons-build/527ed65bfe15b7a7f762c55740714dd14e0625c1-46729911897-1.txt (Cloudflare DYNAMIC): HTTP 404 | dashboardicons.com /icons (Cloudflare DYNAMIC): served rel…
Attempt 12/12: dashboardicons.com /.well-known/dashboard-icons-build/527ed65bfe15b7a7f762c55740714dd14e0625c1-46729911897-1.txt (Cloudflare DYNAMIC): HTTP 404 | dashboardicons.com /icons (Cloudflare DYNAMIC): served rel…
The expected frontend release is not publicly verified
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining dashboard-icons!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
