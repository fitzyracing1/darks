<!-- dark-draft: oraios/serena -->
<!-- draft-state: ready -->
# Upstream issue draft: oraios/serena

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/oraios/serena/issues/new
- **Stars:** 32149 · **Generated:** 2026-12-12T12:43:06.829Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Tests" workflow failing on main since 2026-12-11
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Tests** workflow (`.github/workflows/pytest.yml`) on `main` has been failing since 2026-12-11. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/oraios/serena/actions/runs/48824272727 — dark (conclusion: `failure`), 2026-12-11 16:22 UTC
- Dark since: 2026-12-11 15:19 UTC (first run of the current streak)
- Job / step: `jvm (ubuntu-24.04)` → `Test with pytest`
- Likely cause: raise subprocess.CalledProcessError(retcode, process.args, output=stdout, stderr=stderr)

<details><summary>End of the job log</summary>

```
    spath_proc = run_command(["clojure", "-Spath"], capture_output=False)
                 ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
src/solidlsp/language_servers/clojure_lsp.py:62: in run_command
    return subprocess_run(
src/solidlsp/util/subprocess_util.py:120: in subprocess_run
    raise subprocess.CalledProcessError(retcode, process.args, output=stdout, stderr=stderr)
E   subprocess.CalledProcessError: Command '['clojure', '-Spath']' returned non-zero exit status 1.
##[error]Process completed with exit code 4.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining serena!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
