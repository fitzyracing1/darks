<!-- dark-draft: oraios/serena -->
<!-- draft-state: ready -->
# Upstream issue draft: oraios/serena

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/oraios/serena/issues/new
- **Stars:** 32114 · **Generated:** 2026-12-11T06:53:18.257Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Tests" workflow failing on main since 2026-12-10
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Tests** workflow (`.github/workflows/pytest.yml`) on `main` has been failing since 2026-12-10. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/oraios/serena/actions/runs/48535936609 — dark (conclusion: `failure`), 2026-12-10 11:29 UTC
- Dark since: 2026-12-10 11:29 UTC (first run of the current streak)
- Job / step: `jvm (ubuntu-24.04)` → `Test with pytest`
- Likely cause: ==== 1 failed, 186 passed, 28 skipped, 2673 deselected in 198.30s (0:03:18) ====

<details><summary>End of the job log</summary>

```
INFO     solidlsp.language_servers.csharp_language_server:csharp_language_server.py:439 Downloading roslyn-language-server.linux-x64 version 5.5.0-2.26078.4 from NuGet.org...
DEBUG    solidlsp.language_servers.csharp_language_server:csharp_language_server.py:498 Downloading package from: https://www.nuget.org/api/v2/package/roslyn-language-server.linux-x64/5.5.0-2.26078.4
ERROR    solidlsp.ls_utils:ls_utils.py:565 Error downloading file 'https://www.nuget.org/api/v2/package/roslyn-language-server.linux-x64/5.5.0-2.26078.4': ('Connection aborted.', ConnectionResetError(104, 'Connection re…
ERROR    solidlsp.ls_utils:ls_utils.py:630 Error extracting archive obtained from 'https://www.nuget.org/api/v2/package/roslyn-language-server.linux-x64/5.5.0-2.26078.4': Error downloading file.
=========================== short test summary info ============================
FAILED test/solidlsp/csharp/test_csharp_nuget_download.py::TestNuGetOrgDownload::test_download_nuget_package_uses_direct_url - solidlsp.ls_exceptions.SolidLSPException: Failed to download package roslyn-language-server.…
==== 1 failed, 186 passed, 28 skipped, 2673 deselected in 198.30s (0:03:18) ====
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining serena!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
