<!-- dark-draft: rocketride-org/rocketride-server -->
<!-- draft-state: ready -->
# Upstream issue draft: rocketride-org/rocketride-server

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/rocketride-org/rocketride-server/issues/new
- **Stars:** 19804 · **Generated:** 2026-12-23T18:36:51.411Z
- Nothing in this file has been sent anywhere.

## Skipped: upstream already tracking

- check-externals (`.github/workflows/check-externals.yml`): [issue #4699](https://github.com/rocketride-org/rocketride-server/issues/4699) "check-externals CI lane: the job token reaches the step that runs third-party packages, and a result row can start a line with ::", [issue #4534](https://github.com/rocketride-org/rocketride-server/issues/4534) "check-externals: read client-python's run-time dependencies from pyproject.toml, not a copied file", [issue #4553](https://github.com/rocketride-org/rocketride-server/issues/4553) "check-externals own-folder: a process of its own can install into the engine's packages when its compile succeeds"

These workflows are left out of the body below.

## Suggested title

<!-- BEGIN TITLE -->
CI: "CI" workflow failing on develop since 2026-12-23
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **CI** workflow (`.github/workflows/ci.yml`) on `develop` has been failing since 2026-12-23. Here is what I saw, in case it's useful:

- Latest run on `develop`: https://github.com/rocketride-org/rocketride-server/actions/runs/51385775341 — dark (conclusion: `failure`), 2026-12-23 16:46 UTC
- Dark since: 2026-12-23 16:41 UTC (first run of the current streak)
- Job / step: `Build / Ubuntu 22.04` → `Start Postgres (pgvector + AGE) for tests / Linux`
- Likely cause: docker: Error response from daemon: failed to set up container networking: driver failed programming external connectivity on endpoint rr-age-1-6 (1f81b73b00031f2a7e8c26f531bbcf2af36f511565f5261f653bf85a8bfeeb65): faile…

<details><summary>End of the job log</summary>

```
ca0b3672117b: Pull complete
0a79a87c0608: Pull complete
Digest: sha256:16aa423d20a31aed36a3313244bf7aa00731325862f20ed584510e381f2feaed
Status: Downloaded newer image for apache/age:release_PG16_1.6.0
f9e9d1e30c3658aac6169ec6b1ca78cb258a68474e048c5cf5b2d294aa0a99c3
docker: Error response from daemon: failed to set up container networking: driver failed programming external connectivity on endpoint rr-age-1-6 (1f81b73b00031f2a7e8c26f531bbcf2af36f511565f5261f653bf85a8bfeeb65): faile…
Run 'docker run --help' for more information
##[error]Process completed with exit code 125.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining rocketride-server!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
