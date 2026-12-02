<!-- dark-draft: casdoor/casdoor -->
<!-- draft-state: ready -->
# Upstream issue draft: casdoor/casdoor

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/casdoor/casdoor/issues/new
- **Stars:** 15012 · **Generated:** 2026-12-02T12:54:34.382Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Build" workflow failing on master since 2026-12-02
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Build** workflow (`.github/workflows/build.yml`) on `master` has been failing since 2026-12-02. Here is what I saw, in case it's useful:

- Latest run on `master`: https://github.com/casdoor/casdoor/actions/runs/46881118394 — dark (conclusion: `failure`), 2026-12-02 12:26 UTC
- Dark since: 2026-12-02 12:26 UTC (first run of the current streak)
- Job / step: `e2e-test` → `Initialize containers`
- Likely cause: One or more containers failed to start.

<details><summary>End of the job log</summary>

```
 2026-12-02T12:29:14.647081Z 0 [Warning] A deprecated TLS version TLSv1 is enabled. Please use TLSv1.2 or higher.
 2026-12-02T12:29:14.647097Z 0 [Warning] A deprecated TLS version TLSv1.1 is enabled. Please use TLSv1.2 or higher.
 2026-12-02T12:29:14.647506Z 0 [Warning] CA certificate ca.pem is self signed.
 2026-12-02T12:29:14.659917Z 1 [Warning] root@localhost is created with an empty password ! Please consider switching off the --initialize-insecure option.
 2026-12-02 12:29:00+00:00 [Note] [Entrypoint]: Switching to dedicated user 'mysql'
 2026-12-02 12:29:00+00:00 [Note] [Entrypoint]: Entrypoint script for MySQL Server 5.7.44-1.el7 started.
 2026-12-02 12:29:01+00:00 [Note] [Entrypoint]: Initializing database files
##[error]Failed to initialize container mysql:5.7
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining casdoor!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
