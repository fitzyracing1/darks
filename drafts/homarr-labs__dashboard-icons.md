<!-- dark-draft: homarr-labs/dashboard-icons -->
<!-- draft-state: ready -->
# Upstream issue draft: homarr-labs/dashboard-icons

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/homarr-labs/dashboard-icons/issues/new
- **Stars:** 9214 · **Generated:** 2026-12-05T06:43:45.518Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Main CI" workflow failing on main since 2026-12-01
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Main CI** workflow (`.github/workflows/docker.yml`) on `main` has been failing since 2026-12-01. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/homarr-labs/dashboard-icons/actions/runs/46941158988 — dark (conclusion: `failure`), 2026-12-02 18:31 UTC
- Dark since: 2026-12-01 19:45 UTC (first run of the current streak)
- Job / step: `build-images / merge` → `Run docker/login-action@v3`
- Likely cause: Error response from daemon: Get "https://ghcr.io/v2/": EOF

<details><summary>End of the job log</summary>

```
  "driver": "docker-container",
  "lastActivity": "2026-12-02T18:35:24.000Z"
}
builder-d5c723b7-df7f-4caa-aed2-21935762f1280: v0.35.1
Logging into ghcr.io...
(node:2515) [DEP0040] DeprecationWarning: The `punycode` module is deprecated. Please use a userland alternative instead.
(Use `node --trace-deprecation ...` to show where the warning was created)
##[error]Error response from daemon: Get "https://ghcr.io/v2/": EOF
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining dashboard-icons!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
