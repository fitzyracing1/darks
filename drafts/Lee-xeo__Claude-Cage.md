<!-- dark-draft: Lee-xeo/Claude-Cage -->
<!-- draft-state: ready -->
# Upstream issue draft: Lee-xeo/Claude-Cage

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/Lee-xeo/Claude-Cage/issues/new
- **Stars:** 9747 · **Generated:** 2026-12-01T07:00:37.107Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Three-platform checks and test packages" workflow failing on main since 2026-11-30
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Three-platform checks and test packages** workflow (`.github/workflows/ci.yml`) on `main` has been failing since 2026-11-30. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/Lee-xeo/Claude-Cage/actions/runs/46422673178 — dark (conclusion: `failure`), 2026-11-30 12:51 UTC
- Dark since: 2026-11-30 12:08 UTC (first run of the current streak)
- Job / step: `linux / debian` → `Install build and test dependencies`
- Likely cause: E: Some index files failed to download. They have been ignored, or old ones used instead.

<details><summary>End of the job log</summary>

```
  Could not connect to archive.ubuntu.com:80 (91.189.91.82), connection timed out Could not connect to archive.ubuntu.com:80 (91.189.91.81), connection timed out Could not connect to archive.ubuntu.com:80 (91.189.91.83)…
Reading package lists...
E: Failed to fetch http://archive.ubuntu.com/ubuntu/dists/jammy/InRelease  Connection failed [IP: 91.189.91.83 80]
E: Failed to fetch http://archive.ubuntu.com/ubuntu/dists/jammy-updates/InRelease  Connection failed [IP: 185.125.190.83 80]
E: Failed to fetch http://archive.ubuntu.com/ubuntu/dists/jammy-backports/InRelease  Could not connect to archive.ubuntu.com:80 (91.189.91.82), connection timed out Could not connect to archive.ubuntu.com:80 (91.189.91.…
E: Failed to fetch http://security.ubuntu.com/ubuntu/dists/jammy-security/InRelease  Could not connect to security.ubuntu.com:80 (91.189.92.23), connection timed out Could not connect to security.ubuntu.com:80 (185.125.…
E: Some index files failed to download. They have been ignored, or old ones used instead.
##[error]Process completed with exit code 100.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining Claude-Cage!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
