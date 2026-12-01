<!-- dark-draft: awslabs/mcp -->
<!-- draft-state: ready -->
# Upstream issue draft: awslabs/mcp

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/awslabs/mcp/issues/new
- **Stars:** 9978 · **Generated:** 2026-12-01T18:49:02.622Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "trivy" workflow failing on main since 2026-12-01
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **trivy** workflow (`.github/workflows/trivy.yml`) on `main` has been failing since 2026-12-01. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/awslabs/mcp/actions/runs/46547909565 — dark (conclusion: `failure`), 2026-12-01 00:46 UTC
- Dark since: 2026-12-01 00:46 UTC (first run of the current streak)
- Job / step: `Build src/amazon-neptune-mcp-server` → `Generate Container Software Bill of Materials and Vulnerabilities`
- Likely cause: [error] failed to install grype

<details><summary>End of the job log</summary>

```
[info] checking github for release tag='v0.104.3'
[info] fetching release script for tag='v0.104.3'
[info] checking github for release tag='v0.104.3'
[info] using release tag='v0.104.3' version='0.104.3' os='linux' arch='amd64'
[error] received HTTP status=618 for url='https://github.com/anchore/grype/releases/download/v0.104.3/grype_0.104.3_checksums.txt'
[error] could not download asset for os='linux' arch='amd64' format='tar.gz'
[error] failed to install grype
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining mcp!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
