<!-- dark-draft: PrefectHQ/fastmcp -->
<!-- draft-state: ready -->
# Upstream issue draft: PrefectHQ/fastmcp

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/PrefectHQ/fastmcp/issues/new
- **Stars:** 29144 · **Generated:** 2026-12-27T18:35:37.214Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Downstream smoke" workflow failing on main since 2026-12-27
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Downstream smoke** workflow (`.github/workflows/run-downstream-smoke.yml`) on `main` has been failing since 2026-12-27. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/PrefectHQ/fastmcp/actions/runs/52044817025 — dark (conclusion: `failure`), 2026-12-27 02:31 UTC
- Dark since: 2026-12-27 02:31 UTC (first run of the current streak)
- Job / step: `pydantic-ai test suite` → `Check the build under test is installed`
- Likely cause: hint: While the active Python version is 3.13, the resolution failed for other Python versions supported by your project. Consider limiting your project's supported Python versions using 'requires-python'.

<details><summary>End of the job log</summary>

```
[command]/usr/bin/tar -xf /home/runner/work/_temp/a914223f-cecf-424a-9e33-eb2493ba4596/cache.tzst -P -C /home/runner/work/fastmcp/fastmcp --use-compress-program unzstd
Cache restored successfully
cache restored from GitHub Actions cache with key: setup-uv-2-x86_64-unknown-linux-gnu-ubuntu-26.04-3.13-86d1b51cfae16bbfcd8d0677d18b3eaabd8e5c7c0bee03242d4ed037f54b8470
error: No solution found when resolving dependencies for split (markers: python_full_version == '3.14.*' and platform_python_implementation == 'CPython' and sys_platform != 'emscripten')
  cause: Because only boxlite{python_full_version < '3.15' and ((platform_machine == 'arm64' and platform_python_implementation == 'CPython' and sys_platform == 'darwin') or (platform_machine == 'aarch64' and platform_p…
         And because your workspace requires pydantic-ai-harness[boxlite], we can conclude that your workspace's requirements are unsatisfiable.
hint: While the active Python version is 3.13, the resolution failed for other Python versions supported by your project. Consider limiting your project's supported Python versions using `requires-python`.
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining fastmcp!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
