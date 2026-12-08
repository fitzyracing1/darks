<!-- dark-draft: microsoft/TypeScript -->
<!-- draft-state: ready -->
# Upstream issue draft: microsoft/TypeScript

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/microsoft/TypeScript/issues/new
- **Stars:** 112031 · **Generated:** 2026-12-08T18:40:28.576Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "CI" workflow failing on main since 2026-12-08
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **CI** workflow (`.github/workflows/ci.yml`) on `main` has been failing since 2026-12-08. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/microsoft/TypeScript/actions/runs/48120690083 — dark (conclusion: `failure`), 2026-12-08 17:38 UTC
- Dark since: 2026-12-08 17:38 UTC (first run of the current streak)
- Job / step: `test (macos-latest)` → `Run ./.github/actions/setup-go`
- Likely cause: Failed to download Go 1.27 for platform darwin/arm64 from https://aka.ms/golang/release/latest/go1.27.darwin-arm64.tar.gz: Error: The process '/usr/bin/tar' failed with exit code 1

<details><summary>End of the job log</summary>

```
Skipping version listing for known direct-download URL. Constructing download URL directly.
Constructed direct download URL: https://aka.ms/golang/release/latest/go1.27.darwin-arm64.tar.gz
Install from custom download URL
Acquiring 1.27 from https://aka.ms/golang/release/latest/go1.27.darwin-arm64.tar.gz
Extracting Go...
[command]/usr/bin/tar xz -C /Users/runner/work/_temp/ea10d707-5e4a-4b7c-af38-831767fa2e7b -f /Users/runner/work/_temp/962ea9bd-f287-4c95-b97c-22e907cb8bf4
tar: Error opening archive: Unrecognized archive format
##[error]Failed to download Go 1.27 for platform darwin/arm64 from https://aka.ms/golang/release/latest/go1.27.darwin-arm64.tar.gz: Error: The process '/usr/bin/tar' failed with exit code 1
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining TypeScript!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
